# Data Engineering Deep Dive — Embedded Invoice Financing Platform
## Senior Data Engineer's Technical Ownership Document
### ISB ALP | Team 5

---

## Table of Contents
1. [Data & Underwriting Layer](#1-data--underwriting-layer)
2. [Compliance & Financing Integration](#2-compliance--financing-integration)
3. [Payment & Repayment Layer](#3-payment--repayment-layer)
4. [Infrastructure & DevOps](#4-infrastructure--devops)
5. [Regulatory & Data-Privacy Compliance](#5-regulatory--data-privacy-compliance)
6. [End-to-End Data Flow Diagram](#6-end-to-end-data-flow)
7. [Professor Q&A Preparation](#7-professor-qa)

---

## 1. Data & Underwriting Layer

### 1.1 Data Storage Architecture

#### Primary Data Store: PostgreSQL

**Why PostgreSQL over MongoDB for this use case:**

| Factor | PostgreSQL | MongoDB |
|--------|-----------|---------|
| ACID transactions | Native, strong guarantees | Limited (multi-document since 4.0) |
| Financial data integrity | Required — invoice amounts, disbursement records cannot be eventually consistent | Eventual consistency is unacceptable for finance |
| Regulatory audit | Strict schema enforcement ensures data lineage | Schema-less creates audit gaps |
| Joins | Complex queries across invoices, buyers, suppliers, payments — relational is native | Requires $lookup (expensive) or denormalization |
| JSON support | JSONB columns for flexible metadata alongside structured columns | — |

**Decision:** PostgreSQL as primary OLTP store. MongoDB ONLY for unstructured document storage (scanned invoices, PDF uploads, OCR outputs).

#### Schema Design (Core Tables)

```sql
-- Core entity tables
CREATE TABLE msme_entities (
    entity_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type         VARCHAR(10) NOT NULL CHECK (entity_type IN ('supplier', 'buyer')),
    udyam_number        VARCHAR(30) UNIQUE,
    gstin               VARCHAR(15) UNIQUE,
    pan                 VARCHAR(10) NOT NULL,
    business_name       VARCHAR(255) NOT NULL,
    turnover_band       VARCHAR(20), -- 'micro_below_5cr', 'small_5_50cr', 'medium_50_250cr'
    state_code          VARCHAR(2),
    district            VARCHAR(100),
    bank_account_hash   VARCHAR(64), -- SHA-256 of verified account
    verification_status JSONB, -- {"udyam": true, "gst": true, "pan": true, "bank": true}
    onboarded_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_active_at      TIMESTAMPTZ,
    credit_score        DECIMAL(5,2), -- 0.00 to 100.00
    risk_tier           VARCHAR(10) -- 'A', 'B', 'C', 'D', 'unscored'
);

-- Invoice table (the core financial instrument)
CREATE TABLE invoices (
    invoice_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marketplace_order_id VARCHAR(50) NOT NULL, -- links to marketplace order
    supplier_id         UUID NOT NULL REFERENCES msme_entities(entity_id),
    buyer_id            UUID NOT NULL REFERENCES msme_entities(entity_id),
    invoice_number      VARCHAR(50) NOT NULL,
    invoice_date        DATE NOT NULL,
    due_date            DATE NOT NULL,
    amount              DECIMAL(12,2) NOT NULL CHECK (amount > 0),
    gst_amount          DECIMAL(12,2),
    currency            VARCHAR(3) DEFAULT 'INR',
    status              VARCHAR(20) NOT NULL DEFAULT 'raised',
    -- Status lifecycle: raised → accepted → financing_requested → financed → repaid / defaulted
    buyer_accepted_at   TIMESTAMPTZ,
    gstn_verified       BOOLEAN DEFAULT FALSE,
    gstn_verification_ts TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT unique_invoice UNIQUE (supplier_id, invoice_number) -- prevent duplicate invoices
);

-- Financing requests (when supplier clicks "Finance Invoice")
CREATE TABLE financing_requests (
    request_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id          UUID NOT NULL REFERENCES invoices(invoice_id),
    supplier_id         UUID NOT NULL REFERENCES msme_entities(entity_id),
    requested_amount    DECIMAL(12,2) NOT NULL, -- typically 80% of invoice
    financing_rate      DECIMAL(5,4), -- annual rate, e.g., 0.1500 = 15%
    financing_fee       DECIMAL(10,2), -- absolute fee charged
    lender_id           VARCHAR(50), -- which NBFC/bank approved
    status              VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- Status: pending → approved → disbursed → repaid → defaulted
    risk_score          DECIMAL(5,2), -- model output at time of request
    risk_factors        JSONB, -- top 3 contributing features for explainability
    disbursed_amount    DECIMAL(12,2),
    disbursed_at        TIMESTAMPTZ,
    repaid_amount       DECIMAL(12,2) DEFAULT 0,
    repaid_at           TIMESTAMPTZ,
    default_flagged_at  TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Payment events (buyer paying invoices)
CREATE TABLE payment_events (
    payment_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id          UUID NOT NULL REFERENCES invoices(invoice_id),
    buyer_id            UUID NOT NULL REFERENCES msme_entities(entity_id),
    amount_paid         DECIMAL(12,2) NOT NULL,
    payment_date        TIMESTAMPTZ NOT NULL,
    payment_method      VARCHAR(20), -- 'upi', 'neft', 'rtgs', 'escrow'
    days_from_due       INTEGER, -- negative = early, positive = late
    payment_reference   VARCHAR(100),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Credit score history (audit trail for RBI compliance)
CREATE TABLE credit_score_history (
    id                  BIGSERIAL PRIMARY KEY,
    entity_id           UUID NOT NULL REFERENCES msme_entities(entity_id),
    score               DECIMAL(5,2) NOT NULL,
    model_version       VARCHAR(20) NOT NULL, -- 'v1.0', 'v1.1', etc.
    component_scores    JSONB NOT NULL, -- {"identity": 100, "transaction": 68, "payment": 74}
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    eligible_products   JSONB -- ["working_capital_10L", "invoice_discounting"]
);

-- Indexes for performance
CREATE INDEX idx_invoices_supplier ON invoices(supplier_id, status);
CREATE INDEX idx_invoices_buyer ON invoices(buyer_id, status);
CREATE INDEX idx_invoices_due_date ON invoices(due_date) WHERE status IN ('accepted', 'financed');
CREATE INDEX idx_payment_events_buyer ON payment_events(buyer_id, payment_date);
CREATE INDEX idx_financing_status ON financing_requests(status, created_at);
```

#### Secondary Store: MongoDB (Document Storage)

```javascript
// Collection: invoice_documents
{
    _id: ObjectId,
    invoice_id: "uuid-reference",
    document_type: "invoice_pdf" | "delivery_challan" | "gst_return" | "bank_statement",
    file_path: "s3://bucket/path/to/file.pdf",
    ocr_extracted: {
        invoice_number: "INV-2026-001234",
        amount: 85000,
        date: "2026-07-01",
        gstin_seller: "24AABCK1234F1Z5",
        gstin_buyer: "27BBBCM5678G2Z1",
        confidence_score: 0.94
    },
    uploaded_at: ISODate("2026-07-01T10:30:00Z"),
    verified: false
}
```

---

### 1.2 Data Pipeline — Apache Kafka

#### Why Kafka (not AWS Kinesis for this project)

| Factor | Apache Kafka | AWS Kinesis |
|--------|-------------|-------------|
| Multi-cloud flexibility | Yes — runs on any cloud | AWS-only |
| Retention | Configurable (days to infinite) | Max 7 days (extended: 365 days at extra cost) |
| Consumer groups | True consumer groups with offset management | Limited to 5 consumers per shard |
| Cost at scale | Better at high throughput (>10K events/sec) | Cheaper at low volume |
| Ecosystem | Kafka Connect, ksqlDB, Schema Registry | Limited native ecosystem |
| India data residency | Deploy on any India-region server | AWS Mumbai only |

**Decision:** Self-managed Kafka on AWS/Azure India region (or Confluent Cloud India). Kinesis as fallback for low-volume prototype.

#### Topic Architecture

```
KAFKA TOPICS
─────────────────────────────────────────────────────────────

Topic: marketplace.orders
  Key: order_id
  Value: {order_id, buyer_id, supplier_id, items[], amount, status, timestamp}
  Partitions: 12 (by buyer_id hash)
  Retention: 90 days
  Consumers: [underwriting-service, analytics-service, credit-score-service]

Topic: marketplace.invoices
  Key: invoice_id
  Value: {invoice_id, supplier_id, buyer_id, amount, due_date, status, gstn_verified}
  Partitions: 12
  Retention: 365 days (regulatory requirement)
  Consumers: [financing-service, fraud-detection, payment-tracking]

Topic: marketplace.payments
  Key: invoice_id
  Value: {payment_id, invoice_id, buyer_id, amount_paid, payment_date, days_from_due}
  Partitions: 12
  Retention: 365 days
  Consumers: [credit-score-service, lender-reporting, analytics]

Topic: marketplace.financing
  Key: request_id
  Value: {request_id, invoice_id, status, lender_id, amount, rate, timestamp}
  Partitions: 6
  Retention: 365 days
  Consumers: [lender-notification, repayment-service, audit-service]

Topic: marketplace.fraud-alerts
  Key: entity_id
  Value: {alert_id, entity_id, alert_type, severity, evidence[], timestamp}
  Partitions: 3
  Retention: 730 days (2 years for regulatory)
  Consumers: [ops-dashboard, compliance-service, block-service]

Topic: marketplace.verification
  Key: entity_id
  Value: {entity_id, verification_type, result, provider, timestamp}
  Partitions: 6
  Retention: 365 days
  Consumers: [entity-service, credit-score-service]
```

#### Stream Processing (Kafka Streams / ksqlDB)

```sql
-- Real-time materialized view: buyer payment behaviour
CREATE TABLE buyer_payment_profile AS
SELECT
    buyer_id,
    COUNT(*) AS total_invoices_paid,
    AVG(days_from_due) AS avg_days_from_due,
    PERCENTILE(days_from_due, 0.9) AS p90_days_from_due,
    SUM(CASE WHEN days_from_due > 30 THEN 1 ELSE 0 END) AS severe_overdue_count,
    SUM(CASE WHEN days_from_due <= 0 THEN 1 ELSE 0 END) AS on_time_or_early_count,
    MAX(payment_date) AS last_payment_date
FROM marketplace_payments
GROUP BY buyer_id;

-- Real-time fraud signal: duplicate invoice detection
CREATE STREAM duplicate_invoice_alerts AS
SELECT
    i1.invoice_id AS original_invoice,
    i2.invoice_id AS duplicate_invoice,
    i1.supplier_id,
    i1.amount,
    'DUPLICATE_INVOICE' AS alert_type
FROM marketplace_invoices i1
JOIN marketplace_invoices i2
    WITHIN 30 DAYS
    ON i1.supplier_id = i2.supplier_id
    AND i1.amount = i2.amount
    AND i1.buyer_id = i2.buyer_id
    AND i1.invoice_id != i2.invoice_id
EMIT CHANGES;
```

---

### 1.3 Risk Engine — ML Models for Credit Decisioning

#### Model Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    RISK ENGINE PIPELINE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  [Feature Store]                                                  │
│   ├── Entity features (precomputed, daily batch)                 │
│   ├── Transaction features (streaming, near-real-time)           │
│   └── External features (weekly batch: GST filing, bureau)       │
│            │                                                      │
│            ▼                                                      │
│  [Model Serving Layer — FastAPI]                                  │
│   ├── /predict/credit_score    → Logistic Regression (primary)  │
│   ├── /predict/invoice_risk    → XGBoost (per-invoice risk)     │
│   ├── /predict/fraud_score     → Isolation Forest (anomaly)     │
│   └── /predict/buyer_default   → Survival model (time-to-pay)  │
│            │                                                      │
│            ▼                                                      │
│  [Decision Engine — rule layer on top of ML]                     │
│   ├── Hard rules (auto-reject/auto-approve)                     │
│   ├── ML score thresholds (configurable per lender)             │
│   └── Explainability output (SHAP values for top 3 factors)    │
│            │                                                      │
│            ▼                                                      │
│  [Output: financing_decision]                                     │
│   { approved: true/false, max_amount: ₹, rate: %, factors: [] } │
└─────────────────────────────────────────────────────────────────┘
```

#### Feature Engineering (Your Core Data Engineering Contribution)

```python
# Feature Store Schema — computed daily via Airflow DAG

# === SUPPLIER FEATURES (for credit scoring) ===
supplier_features = {
    # Identity
    "udyam_verified": bool,          # binary
    "gstin_verified": bool,
    "pan_verified": bool,
    "bank_account_verified": bool,
    "registration_age_days": int,    # days since Udyam registration
    "gst_filing_streak_months": int, # consecutive months of GST filing
    
    # Transaction history (from marketplace)
    "total_orders_received_90d": int,
    "total_gmv_received_90d": float,
    "unique_buyers_90d": int,
    "avg_order_value": float,
    "order_frequency_cv": float,     # coefficient of variation (consistency)
    "platform_tenure_days": int,
    "gmv_growth_rate_qoq": float,   # quarter-over-quarter
    
    # Delivery & quality
    "on_time_delivery_rate_90d": float,   # 0.0 to 1.0
    "order_acceptance_rate": float,
    "rejection_rate": float,
    "dispute_count_180d": int,
    "repeat_buyer_rate": float,     # % of buyers who re-order
    
    # Financing history (if any)
    "prev_financing_count": int,
    "prev_repayment_on_time_rate": float,
    "outstanding_financing_amount": float,
}

# === BUYER FEATURES (for invoice risk — will the buyer pay?) ===
buyer_features = {
    "avg_days_to_pay_all_invoices": float,
    "p90_days_to_pay": float,       # worst-case proxy
    "severe_overdue_count_180d": int, # invoices paid 30+ days late
    "on_time_payment_rate": float,
    "total_invoices_paid_on_platform": int,
    "unique_suppliers_paid": int,
    "dispute_filed_against_count": int,
    "buyer_gmv_90d": float,         # is buyer active?
    "buyer_platform_tenure_days": int,
}

# === INVOICE FEATURES (per-request) ===
invoice_features = {
    "invoice_amount": float,
    "days_until_due": int,
    "buyer_supplier_relationship_orders": int,  # how many prior orders
    "buyer_supplier_avg_payment_days": float,
    "invoice_to_buyer_gmv_ratio": float,  # is this invoice outsized vs buyer's usual?
    "gstn_verified": bool,
    "buyer_accepted": bool,
    "category": str,   # one-hot encoded
}
```

#### Model Training Pipeline (Airflow DAG)

```python
# DAG: credit_model_training (runs weekly)

from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data-engineering',
    'retries': 2,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'credit_model_training',
    default_args=default_args,
    schedule_interval='@weekly',
    start_date=datetime(2026, 1, 1),
    catchup=False,
)

# Step 1: Extract features from PostgreSQL + Kafka consumer offsets
extract_features = PythonOperator(
    task_id='extract_features',
    python_callable=extract_feature_store_snapshot,
    dag=dag,
)

# Step 2: Generate training labels
# Label = did the buyer pay within due_date + 15 days?
# 1 = paid on time (good), 0 = defaulted or severely late
generate_labels = PythonOperator(
    task_id='generate_labels',
    python_callable=generate_payment_labels,
    dag=dag,
)

# Step 3: Train XGBoost model for invoice risk
train_model = PythonOperator(
    task_id='train_invoice_risk_model',
    python_callable=train_xgboost_invoice_risk,
    op_kwargs={'model_version': '{{ ds }}'},
    dag=dag,
)

# Step 4: Evaluate on holdout set
evaluate_model = PythonOperator(
    task_id='evaluate_model',
    python_callable=evaluate_and_log_metrics,
    # Metrics: AUC-ROC, precision@10%, recall, KS statistic
    dag=dag,
)

# Step 5: If performance improved, deploy to model registry
deploy_model = PythonOperator(
    task_id='deploy_if_improved',
    python_callable=conditional_model_deploy,
    # Only deploys if AUC > previous version by >0.5%
    dag=dag,
)

# Step 6: Re-score all active entities with new model
rescore_entities = PythonOperator(
    task_id='rescore_all_entities',
    python_callable=batch_rescore_credit_scores,
    dag=dag,
)

extract_features >> generate_labels >> train_model >> evaluate_model >> deploy_model >> rescore_entities
```

#### Model Serving (FastAPI)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import joblib
import shap
import numpy as np

app = FastAPI(title="MSME Risk Engine", version="1.0")

# Load models at startup
credit_model = joblib.load("/models/credit_score_logistic_v1.pkl")
invoice_risk_model = joblib.load("/models/invoice_risk_xgb_v1.pkl")
fraud_model = joblib.load("/models/fraud_isolation_forest_v1.pkl")

class InvoiceRiskRequest(BaseModel):
    invoice_id: str
    supplier_id: str
    buyer_id: str
    amount: float
    days_until_due: int

class RiskResponse(BaseModel):
    approved: bool
    risk_score: float  # 0-100
    max_financing_amount: float
    suggested_rate: float  # annual %
    top_factors: list  # SHAP-based explainability
    model_version: str

@app.post("/predict/invoice_risk", response_model=RiskResponse)
async def predict_invoice_risk(req: InvoiceRiskRequest):
    # Fetch features from feature store
    supplier_feats = await get_supplier_features(req.supplier_id)
    buyer_feats = await get_buyer_features(req.buyer_id)
    invoice_feats = build_invoice_features(req, supplier_feats, buyer_feats)
    
    # Model prediction
    feature_vector = np.array([list(invoice_feats.values())])
    risk_prob = invoice_risk_model.predict_proba(feature_vector)[0][1]  # P(default)
    risk_score = round((1 - risk_prob) * 100, 2)  # higher = safer
    
    # SHAP explainability
    explainer = shap.TreeExplainer(invoice_risk_model)
    shap_values = explainer.shap_values(feature_vector)
    top_factors = get_top_3_shap_factors(shap_values, list(invoice_feats.keys()))
    
    # Decision rules
    approved = risk_score >= 55 and supplier_feats["platform_tenure_days"] >= 90
    max_amount = req.amount * 0.80 if risk_score >= 70 else req.amount * 0.60
    suggested_rate = calculate_risk_based_rate(risk_score)
    
    return RiskResponse(
        approved=approved,
        risk_score=risk_score,
        max_financing_amount=max_amount,
        suggested_rate=suggested_rate,
        top_factors=top_factors,
        model_version="xgb_invoice_risk_v1.2_2026-07-20"
    )

def calculate_risk_based_rate(score: float) -> float:
    """Risk-based pricing: lower risk = lower rate"""
    if score >= 80: return 12.0
    elif score >= 70: return 15.0
    elif score >= 60: return 18.0
    else: return 22.0
```

---

### 1.4 Fraud Detection — Neo4j Graph Database

#### Why Graph DB for Fraud

Traditional SQL can detect simple duplicates. But MSME invoice fraud involves **networks**:
- Same person owns 3 entities, invoices between them (circular trading)
- Buyer and supplier share the same bank account
- Same device/IP registering multiple entities
- Invoice chains: A invoices B, B invoices C, C invoices A

Graph databases excel at traversing these relationships in milliseconds.

#### Neo4j Schema

```cypher
// Node types
(:Entity {entity_id, name, gstin, pan, udyam, bank_hash, device_fingerprint})
(:Invoice {invoice_id, amount, date, status})
(:BankAccount {account_hash, ifsc})
(:Device {fingerprint, ip_range})
(:Address {normalized_address, pin_code})

// Relationships
(:Entity)-[:RAISED_INVOICE]->(:Invoice)
(:Entity)-[:RECEIVED_INVOICE]->(:Invoice)
(:Entity)-[:OWNS_ACCOUNT]->(:BankAccount)
(:Entity)-[:REGISTERED_FROM]->(:Device)
(:Entity)-[:LOCATED_AT]->(:Address)
(:Invoice)-[:FINANCED_BY]->(:Lender)
```

#### Fraud Detection Queries

```cypher
// QUERY 1: Circular trading detection
// Find entities that invoice each other (A→B and B→A)
MATCH (a:Entity)-[:RAISED_INVOICE]->(inv1:Invoice)-[:RECEIVED_BY]->(b:Entity),
      (b)-[:RAISED_INVOICE]->(inv2:Invoice)-[:RECEIVED_BY]->(a)
WHERE inv1.date > date() - duration({days: 180})
  AND inv2.date > date() - duration({days: 180})
RETURN a.entity_id, b.entity_id, 
       count(inv1) AS a_to_b_invoices,
       count(inv2) AS b_to_a_invoices,
       sum(inv1.amount) AS a_to_b_amount

// QUERY 2: Shared bank account (different entities, same bank)
MATCH (a:Entity)-[:OWNS_ACCOUNT]->(acc:BankAccount)<-[:OWNS_ACCOUNT]-(b:Entity)
WHERE a.entity_id <> b.entity_id
RETURN a.entity_id, b.entity_id, acc.account_hash
// Flag: if A is invoicing B but they share a bank account → likely fraud

// QUERY 3: Device/IP clustering (multiple registrations from same device)
MATCH (d:Device)<-[:REGISTERED_FROM]-(e:Entity)
WITH d, collect(e) AS entities, count(e) AS entity_count
WHERE entity_count > 2
RETURN d.fingerprint, entity_count, 
       [e IN entities | e.entity_id] AS suspicious_entities

// QUERY 4: Invoice amount anomaly within relationship
MATCH (s:Entity)-[:RAISED_INVOICE]->(inv:Invoice)-[:RECEIVED_BY]->(b:Entity)
WITH s, b, collect(inv.amount) AS amounts, avg(inv.amount) AS avg_amount
WHERE any(a IN amounts WHERE a > avg_amount * 3)
RETURN s.entity_id, b.entity_id, avg_amount, 
       [a IN amounts WHERE a > avg_amount * 3] AS anomalous_amounts
```

#### Fraud Alert Pipeline

```python
# Runs every 15 minutes via Airflow short-interval DAG

async def run_fraud_checks():
    """Execute all fraud detection queries and publish alerts"""
    
    checks = [
        ("circular_trading", CIRCULAR_TRADING_QUERY),
        ("shared_bank_account", SHARED_BANK_QUERY),
        ("device_clustering", DEVICE_CLUSTER_QUERY),
        ("amount_anomaly", AMOUNT_ANOMALY_QUERY),
    ]
    
    for check_name, query in checks:
        results = neo4j_driver.run(query)
        for record in results:
            alert = {
                "alert_id": str(uuid4()),
                "alert_type": check_name,
                "severity": calculate_severity(check_name, record),
                "entities_involved": record["suspicious_entities"],
                "evidence": dict(record),
                "timestamp": datetime.utcnow().isoformat(),
                "action_required": "human_review" if severity == "high" else "monitor"
            }
            # Publish to Kafka fraud-alerts topic
            kafka_producer.send("marketplace.fraud-alerts", value=alert)
            
            # If severity is critical, auto-block financing
            if alert["severity"] == "critical":
                await block_financing_for_entities(alert["entities_involved"])
```

---

## 2. Compliance & Financing Integration

### 2.1 KYC/KYB/AML Integration

#### Verification Flow

```
MSME Registration Flow
──────────────────────────────────────────────────────────

Step 1: Basic Registration
  Input: Mobile number + OTP
  Output: Temporary account (can browse, cannot transact)

Step 2: KYC (Know Your Customer)
  API: Signzy / HyperVerge
  ├── PAN verification → ITD database match
  ├── Aadhaar (optional, consent-based) → UIDAI
  └── Bank account → Penny drop verification (₹1 credit + name match)
  Output: identity_verified = true

Step 3: KYB (Know Your Business)
  APIs:
  ├── Udyam verification → MSME Ministry API
  │   Response: {udyam_number, enterprise_type, nic_code, date_of_registration}
  ├── GST verification → GSTN API
  │   Response: {gstin, status, filing_frequency, last_filed_date}
  └── Beneficial ownership declaration (self-attested, stored)
  Output: business_verified = true

Step 4: AML Screening
  API: Signzy Watchlist Screening
  ├── PEP (Politically Exposed Person) check
  ├── Sanctions list (OFAC, UN, India MHA)
  └── Adverse media screening
  Output: aml_clear = true / flagged_for_review

Step 5: Entity Activated
  Conditions: identity_verified AND business_verified AND aml_clear
  Output: Can transact, can request financing after 3 completed transactions
```

#### Implementation Code

```python
# Verification service (async, retries on API failure)

from tenacity import retry, stop_after_attempt, wait_exponential

class VerificationService:
    def __init__(self):
        self.signzy_client = SignzyClient(api_key=settings.SIGNZY_KEY)
        self.udyam_client = UdyamAPIClient(api_key=settings.UDYAM_KEY)
        self.gstn_client = GSTNClient(api_key=settings.GSTN_KEY)
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=2, max=30))
    async def verify_pan(self, pan: str, name: str) -> dict:
        """Verify PAN against ITD and match name"""
        result = await self.signzy_client.verify_pan(pan)
        name_match_score = fuzzy_match(result["registered_name"], name)
        return {
            "verified": result["valid"] and name_match_score > 0.85,
            "registered_name": result["registered_name"],
            "name_match_score": name_match_score,
            "verified_at": datetime.utcnow()
        }
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=2, max=30))
    async def verify_udyam(self, udyam_number: str) -> dict:
        """Verify Udyam registration against MSME Ministry"""
        result = await self.udyam_client.lookup(udyam_number)
        return {
            "verified": result["status"] == "active",
            "enterprise_type": result["type"],  # micro/small/medium
            "nic_code": result["nic_2_digit"],
            "date_of_registration": result["date_of_registration"],
            "state": result["state"],
            "district": result["district"],
            "verified_at": datetime.utcnow()
        }
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=2, max=30))
    async def verify_gstin(self, gstin: str) -> dict:
        """Verify GST registration and filing status"""
        result = await self.gstn_client.get_taxpayer_details(gstin)
        
        # Calculate filing streak
        returns = await self.gstn_client.get_filing_status(gstin, months=12)
        filing_streak = calculate_consecutive_filings(returns)
        
        return {
            "verified": result["status"] == "Active",
            "trade_name": result["trade_name"],
            "registration_date": result["registration_date"],
            "last_filed_return": result["last_filed_date"],
            "filing_streak_months": filing_streak,
            "state_code": gstin[:2],
            "verified_at": datetime.utcnow()
        }
    
    async def verify_bank_account(self, account_number: str, ifsc: str, expected_name: str) -> dict:
        """Penny drop + name match"""
        result = await self.signzy_client.penny_drop(account_number, ifsc)
        name_match = fuzzy_match(result["account_holder_name"], expected_name)
        return {
            "verified": result["status"] == "success" and name_match > 0.80,
            "account_holder_name": result["account_holder_name"],
            "name_match_score": name_match,
            "verified_at": datetime.utcnow()
        }
```

### 2.2 Financing Partner Integration (Open Banking APIs)

#### Lender Integration Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                LENDER INTEGRATION LAYER                        │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  [Our Platform] ──REST API──► [Lender Gateway]                │
│                                                                │
│  Endpoints exposed TO lenders:                                │
│  ├── POST /api/v1/financing/offers       (lender submits offer)
│  ├── GET  /api/v1/invoices/{id}/details  (lender views invoice)
│  ├── POST /api/v1/disbursement/confirm   (lender confirms payment)
│  └── GET  /api/v1/borrower/{id}/profile  (with AA consent)    │
│                                                                │
│  Endpoints we call ON lender:                                 │
│  ├── POST /lender/api/apply              (submit financing request)
│  ├── GET  /lender/api/status/{ref}       (check approval status)
│  └── POST /lender/api/repayment/notify   (we notify: buyer paid)
│                                                                │
│  Protocol: REST + OAuth 2.0 + mTLS (mutual TLS)              │
│  Data format: JSON with ISO 20022 field mappings              │
│  SLA: Response within 60 seconds for approval decision        │
│                                                                │
│  Multi-lender routing logic:                                  │
│  ├── If risk_score >= 80 → route to Bank partners (lower rate)│
│  ├── If risk_score 60-79 → route to NBFC partners             │
│  ├── If risk_score 50-59 → route to CGTMSE-eligible lenders  │
│  └── If risk_score < 50  → reject (suggest score improvement) │
└──────────────────────────────────────────────────────────────┘
```

### 2.3 Audit & Logging (ELK Stack)

#### Log Schema for Regulatory Compliance

```json
// Every financing decision MUST be logged with this schema (RBI requirement)
{
    "timestamp": "2026-07-22T14:30:00.000Z",
    "event_type": "financing_decision",
    "request_id": "uuid",
    "entity_id": "uuid",
    "invoice_id": "uuid",
    "decision": "approved",
    "amount_requested": 80000,
    "amount_approved": 64000,
    "interest_rate": 15.0,
    "lender_id": "NBFC_KINARA_001",
    "risk_score": 72.5,
    "model_version": "xgb_v1.2",
    "top_risk_factors": [
        {"factor": "buyer_payment_p90_days", "value": 45, "contribution": -0.12},
        {"factor": "supplier_tenure_days", "value": 95, "contribution": 0.08},
        {"factor": "invoice_amount", "value": 80000, "contribution": -0.03}
    ],
    "kyc_status": {"pan": true, "udyam": true, "gstin": true, "bank": true},
    "consent_reference": "AA_CONSENT_REF_12345",
    "processing_time_ms": 340,
    "ip_address": "masked",
    "user_agent": "MSME_ProCure_Android/2.1"
}
```

#### Elasticsearch Index Template

```json
PUT _index_template/financing-decisions
{
    "index_patterns": ["financing-decisions-*"],
    "template": {
        "settings": {
            "number_of_shards": 3,
            "number_of_replicas": 1,
            "index.lifecycle.name": "financing-retention-policy"
        },
        "mappings": {
            "properties": {
                "timestamp": {"type": "date"},
                "event_type": {"type": "keyword"},
                "decision": {"type": "keyword"},
                "amount_requested": {"type": "float"},
                "risk_score": {"type": "float"},
                "model_version": {"type": "keyword"},
                "lender_id": {"type": "keyword"},
                "entity_id": {"type": "keyword"},
                "processing_time_ms": {"type": "integer"}
            }
        }
    }
}
```

#### Retention Policy (ILM)

```json
// RBI requires 7+ years retention for financial decisions
{
    "policy": {
        "phases": {
            "hot": { "actions": { "rollover": { "max_size": "50GB", "max_age": "30d" }}},
            "warm": { "min_age": "30d", "actions": { "shrink": { "number_of_shards": 1 }}},
            "cold": { "min_age": "365d", "actions": { "freeze": {} }},
            "delete": { "min_age": "2555d" }  // 7 years
        }
    }
}
```

---

## 3. Payment & Repayment Layer

### 3.1 Payment Gateway Integration

```python
# Abstraction layer supporting multiple gateways

from abc import ABC, abstractmethod

class PaymentGateway(ABC):
    @abstractmethod
    async def create_payment_link(self, amount, buyer_id, invoice_id) -> str: ...
    
    @abstractmethod
    async def verify_payment(self, payment_reference) -> dict: ...
    
    @abstractmethod
    async def initiate_refund(self, payment_id, amount) -> dict: ...

class RazorpayGateway(PaymentGateway):
    async def create_payment_link(self, amount, buyer_id, invoice_id):
        return razorpay_client.payment_link.create({
            "amount": int(amount * 100),  # paise
            "currency": "INR",
            "description": f"Invoice {invoice_id}",
            "customer": {"contact": get_buyer_phone(buyer_id)},
            "notify": {"sms": True, "whatsapp": True},
            "callback_url": f"{BASE_URL}/webhooks/payment/{invoice_id}",
            "expire_by": int((datetime.now() + timedelta(days=7)).timestamp())
        })

class CashfreeGateway(PaymentGateway):
    # Fallback gateway
    ...

# Router: primary = Razorpay, fallback = Cashfree
payment_router = PaymentRouter(primary=RazorpayGateway(), fallback=CashfreeGateway())
```

### 3.2 Repayment Auto-Collection

```python
# When buyer pays invoice, auto-route repayment to lender

@app.post("/webhooks/payment/{invoice_id}")
async def handle_payment_webhook(invoice_id: str, payload: dict):
    """Triggered when buyer pays an invoice that was financed"""
    
    # Verify webhook signature (security)
    verify_razorpay_signature(payload)
    
    # Check if this invoice was financed
    financing = await db.get_active_financing(invoice_id)
    
    if financing:
        buyer_paid_amount = payload["amount"] / 100  # convert paise to rupees
        
        # Calculate settlement
        principal = financing.disbursed_amount
        fee = financing.financing_fee
        total_owed_to_lender = principal + fee
        supplier_remainder = buyer_paid_amount - total_owed_to_lender
        
        # Execute split settlement
        await payment_router.split_payment(
            total_amount=buyer_paid_amount,
            splits=[
                {"account": financing.lender_account, "amount": total_owed_to_lender},
                {"account": get_supplier_account(financing.supplier_id), "amount": supplier_remainder}
            ]
        )
        
        # Update financing status
        await db.update_financing_status(financing.request_id, "repaid", repaid_at=datetime.utcnow())
        
        # Update credit scores (buyer paid on time → positive signal)
        days_from_due = (datetime.utcnow().date() - financing.invoice_due_date).days
        await kafka_producer.send("marketplace.payments", {
            "invoice_id": invoice_id,
            "buyer_id": financing.buyer_id,
            "amount_paid": buyer_paid_amount,
            "days_from_due": days_from_due
        })
        
        # Notify supplier
        await notify_supplier(financing.supplier_id, 
            f"₹{supplier_remainder:.0f} settled to your account. Invoice {invoice_id} fully paid.")
    
    else:
        # Normal payment (not financed) — route entirely to supplier
        await payment_router.transfer(payload["amount"] / 100, get_supplier_account(invoice_id))
```

### 3.3 Analytics Dashboards

#### Metabase/Grafana Queries for Lender Dashboard

```sql
-- Dashboard: Lender Portfolio Health (refreshed every 15 min)

-- KPI 1: Total outstanding financing
SELECT 
    lender_id,
    COUNT(*) AS active_loans,
    SUM(disbursed_amount) AS total_outstanding,
    AVG(risk_score) AS avg_portfolio_risk_score
FROM financing_requests
WHERE status = 'disbursed'
GROUP BY lender_id;

-- KPI 2: Default rate (30+ DPD)
SELECT
    lender_id,
    COUNT(*) FILTER (WHERE status = 'defaulted') AS defaults,
    COUNT(*) AS total_financed,
    ROUND(COUNT(*) FILTER (WHERE status = 'defaulted')::decimal / COUNT(*) * 100, 2) AS default_rate_pct
FROM financing_requests
WHERE created_at > NOW() - INTERVAL '90 days'
GROUP BY lender_id;

-- KPI 3: Average days to repayment
SELECT
    lender_id,
    AVG(EXTRACT(EPOCH FROM (repaid_at - disbursed_at)) / 86400) AS avg_days_to_repay,
    PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY EXTRACT(EPOCH FROM (repaid_at - disbursed_at)) / 86400) AS p90_days
FROM financing_requests
WHERE status = 'repaid'
GROUP BY lender_id;

-- KPI 4: Revenue earned (marketplace share of fees)
SELECT
    DATE_TRUNC('month', created_at) AS month,
    SUM(financing_fee * 0.20) AS marketplace_revenue, -- 20% revenue share
    SUM(financing_fee) AS total_fees_generated,
    COUNT(*) AS invoices_financed
FROM financing_requests
WHERE status IN ('repaid', 'disbursed')
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month;
```

---

## 4. Infrastructure & DevOps

### 4.1 Cloud Architecture (AWS India — ap-south-1)

```
┌──────────────────────────────────────────────────────────────┐
│                 PRODUCTION ENVIRONMENT                         │
│                 Region: ap-south-1 (Mumbai)                   │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  [VPC — 10.0.0.0/16]                                         │
│  ├── Public Subnet (10.0.1.0/24)                             │
│  │   ├── ALB (Application Load Balancer)                     │
│  │   └── NAT Gateway                                         │
│  │                                                            │
│  ├── Private Subnet — App (10.0.10.0/24)                     │
│  │   ├── EKS Cluster (Kubernetes)                            │
│  │   │   ├── marketplace-api (3 pods, auto-scale 3-10)       │
│  │   │   ├── risk-engine (2 pods, GPU-optional)              │
│  │   │   ├── verification-service (2 pods)                   │
│  │   │   ├── payment-service (2 pods)                        │
│  │   │   └── notification-service (2 pods)                   │
│  │   └── MSK (Managed Kafka) — 3 brokers                    │
│  │                                                            │
│  ├── Private Subnet — Data (10.0.20.0/24)                    │
│  │   ├── RDS PostgreSQL (Multi-AZ, db.r6g.xlarge)           │
│  │   ├── DocumentDB (MongoDB-compatible)                     │
│  │   ├── ElastiCache Redis (session + feature cache)         │
│  │   └── OpenSearch (ELK — audit logs)                       │
│  │                                                            │
│  └── Private Subnet — Analytics (10.0.30.0/24)               │
│      ├── Neo4j (fraud detection — EC2 r6g.2xlarge)           │
│      ├── SageMaker endpoints (model serving)                 │
│      └── Redshift (data warehouse — analytics)               │
│                                                                │
│  [External Services]                                          │
│  ├── S3 (invoice documents, model artifacts)                 │
│  ├── CloudWatch (monitoring + alerting)                      │
│  ├── KMS (encryption key management)                         │
│  ├── Secrets Manager (API keys, DB credentials)              │
│  └── WAF (Web Application Firewall on ALB)                   │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 Kubernetes Deployment (Helm Charts)

```yaml
# deployment: risk-engine
apiVersion: apps/v1
kind: Deployment
metadata:
  name: risk-engine
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: risk-engine
  template:
    metadata:
      labels:
        app: risk-engine
    spec:
      containers:
      - name: risk-engine
        image: ecr.aws/msme-procure/risk-engine:v1.2.0
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: KAFKA_BROKERS
          value: "msk-broker-1:9092,msk-broker-2:9092,msk-broker-3:9092"
        - name: MODEL_PATH
          value: "/models"
        - name: LOG_LEVEL
          value: "INFO"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
        volumeMounts:
        - name: model-volume
          mountPath: /models
      volumes:
      - name: model-volume
        persistentVolumeClaim:
          claimName: model-artifacts-pvc
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: risk-engine-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: risk-engine
  minReplicas: 2
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
```

### 4.3 CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy-risk-engine.yml
name: Deploy Risk Engine

on:
  push:
    branches: [main]
    paths: ['services/risk-engine/**']

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r services/risk-engine/requirements.txt
      - run: pytest services/risk-engine/tests/ --cov=. --cov-report=xml
      - run: python -m mypy services/risk-engine/src/

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install bandit safety
      - run: bandit -r services/risk-engine/src/ -ll
      - run: safety check -r services/risk-engine/requirements.txt

  build-and-push:
    needs: [test, security-scan]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: ap-south-1
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE }}
      - uses: aws-actions/amazon-ecr-login@v2
      - run: |
          docker build -t risk-engine services/risk-engine/
          docker tag risk-engine:latest $ECR_REGISTRY/risk-engine:${{ github.sha }}
          docker push $ECR_REGISTRY/risk-engine:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          aws eks update-kubeconfig --name msme-procure-prod --region ap-south-1
          helm upgrade risk-engine ./helm/risk-engine \
            --set image.tag=${{ github.sha }} \
            --namespace production \
            --wait --timeout 300s
```

### 4.4 Security — Vault & KMS

```python
# Secrets management — never hardcode credentials

import hvac  # HashiCorp Vault client
import boto3

class SecretManager:
    def __init__(self):
        self.vault = hvac.Client(url=os.environ["VAULT_ADDR"], token=os.environ["VAULT_TOKEN"])
        self.kms = boto3.client('kms', region_name='ap-south-1')
    
    def get_db_credentials(self) -> dict:
        """Fetch database credentials from Vault (rotated every 24h)"""
        secret = self.vault.secrets.database.generate_credentials("risk-engine-db")
        return {"username": secret["data"]["username"], "password": secret["data"]["password"]}
    
    def encrypt_sensitive_field(self, plaintext: str) -> str:
        """Encrypt PAN, bank account numbers before storage"""
        response = self.kms.encrypt(
            KeyId='alias/msme-data-key',
            Plaintext=plaintext.encode(),
            EncryptionContext={'purpose': 'pii_encryption'}
        )
        return base64.b64encode(response['CiphertextBlob']).decode()
    
    def decrypt_sensitive_field(self, ciphertext: str) -> str:
        """Decrypt only when needed, with audit log"""
        response = self.kms.decrypt(
            CiphertextBlob=base64.b64decode(ciphertext),
            EncryptionContext={'purpose': 'pii_encryption'}
        )
        return response['Plaintext'].decode()
```

---

## 5. Regulatory & Data-Privacy Compliance

### 5.1 RBI Digital Lending Guidelines (2022) — Technical Implementation

| RBI Requirement | Technical Implementation |
|----------------|--------------------------|
| Loans must come from regulated entity only | Lender routing validates RBI license before API integration |
| Funds must flow lender → borrower directly (not via platform) | Payment split: lender disburses via their own payment rails; we never hold funds |
| All fees disclosed upfront to borrower | UI enforces mandatory fee display before "Accept" button is clickable |
| Borrower can access loan details anytime | `/api/v1/my-financing` endpoint returns all active and historical financing |
| Grievance redressal mechanism | In-app complaint flow + 30-day escalation to RBI ombudsman |
| Data collected with explicit consent | Consent screen with granular toggles; consent stored with timestamp |
| Cool-off period for loan cancellation | 3-day cancellation window enforced in backend — auto-reversal if invoked |

### 5.2 DPDP Act 2023 — Data Protection Implementation

```python
# Data classification and handling rules

DATA_CLASSIFICATION = {
    "public": {
        "fields": ["business_name", "state", "category"],
        "retention": "indefinite",
        "encryption": "none",
        "access": "any_authenticated_user"
    },
    "internal": {
        "fields": ["credit_score", "transaction_history", "order_count"],
        "retention": "7_years",
        "encryption": "at_rest_aes256",
        "access": "platform_services_only"
    },
    "sensitive_personal": {
        "fields": ["pan", "aadhaar_hash", "bank_account", "gstin"],
        "retention": "purpose_completion + 90_days",
        "encryption": "field_level_kms",
        "access": "explicit_consent_required",
        "right_to_erasure": True,
        "data_localization": "india_only"
    },
    "financial": {
        "fields": ["invoice_amounts", "payment_history", "loan_details"],
        "retention": "7_years_regulatory",
        "encryption": "at_rest_aes256",
        "access": "consent_based_via_aa",
        "audit_every_access": True
    }
}

# Consent management
class ConsentManager:
    async def record_consent(self, entity_id: str, purpose: str, scope: list, duration_days: int):
        """Store granular consent record"""
        consent = {
            "entity_id": entity_id,
            "purpose": purpose,  # e.g., "share_with_lenders"
            "scope": scope,      # e.g., ["credit_score", "transaction_summary"]
            "granted_at": datetime.utcnow(),
            "expires_at": datetime.utcnow() + timedelta(days=duration_days),
            "revocable": True,
            "consent_version": "v2.1"
        }
        await db.store_consent(consent)
        await audit_log("consent_granted", consent)
    
    async def check_consent(self, entity_id: str, purpose: str, field: str) -> bool:
        """Before sharing ANY data, verify active consent exists"""
        consent = await db.get_active_consent(entity_id, purpose)
        if not consent or field not in consent["scope"]:
            raise ConsentNotGrantedError(f"No active consent for {field} / {purpose}")
        if consent["expires_at"] < datetime.utcnow():
            raise ConsentExpiredError(f"Consent expired at {consent['expires_at']}")
        return True
    
    async def handle_erasure_request(self, entity_id: str):
        """DPDP Right to Erasure — delete all non-regulatory data"""
        # Cannot delete: financial records (7-year regulatory hold)
        # CAN delete: personal preferences, browsing history, non-transactional data
        await db.soft_delete_personal_data(entity_id)
        await audit_log("erasure_completed", {"entity_id": entity_id})
```

### 5.3 Data Localization

```yaml
# All Indian MSME data MUST reside in India
# Infrastructure config ensures no cross-border data flow

data_residency:
  primary_region: "ap-south-1"  # AWS Mumbai
  backup_region: "ap-south-2"   # AWS Hyderabad (when available)
  
  prohibited_regions:
    - "*"  # Block all non-India regions
  
  services_requiring_india_only:
    - postgresql (RDS)
    - documentdb
    - s3 (invoice documents)
    - opensearch (audit logs)
    - kafka (MSK)
    - neo4j
  
  exceptions:
    - github_actions: "code only, no customer data"
    - monitoring: "aggregated metrics only, no PII"
```

---

## 6. End-to-End Data Flow

```
[MSME Supplier] uploads invoice on mobile app
        │
        ▼
[API Gateway — Kong] ──── auth, rate-limit, WAF
        │
        ▼
[Marketplace Service] ──── creates order + invoice record in PostgreSQL
        │
        ├──► Kafka topic: marketplace.invoices
        │
        ▼
[Verification Service] ──── calls GSTN API to verify invoice
        │
        ├──► Kafka topic: marketplace.verification
        │
        ▼
[MSME clicks "Finance Invoice"]
        │
        ▼
[Risk Engine — FastAPI]
        │
        ├── Fetches features from Redis (cached) / PostgreSQL (cold)
        ├── Runs XGBoost model → risk_score
        ├── Runs Neo4j fraud checks → fraud_clear?
        ├── Applies decision rules → approved/rejected
        ├── Generates SHAP explanation → top_factors
        │
        ├──► Kafka topic: marketplace.financing (decision logged)
        ├──► ELK: financing decision audit log (7-year retention)
        │
        ▼
[Lender API] ──── submits request to matched NBFC
        │
        ├── Lender approves (< 60 sec SLA)
        │
        ▼
[Disbursement] ──── Lender transfers ₹ directly to supplier bank
        │
        ├──► Kafka topic: marketplace.financing (status: disbursed)
        ├──► Push notification to supplier: "₹64,000 credited"
        │
        ▼
[... 45-60 days later ...]
        │
[Buyer pays invoice via Razorpay]
        │
        ▼
[Payment Webhook] ──── auto-splits payment
        │
        ├── ₹66,000 to lender (principal + fee)
        ├── ₹14,000 to supplier (remainder)
        │
        ├──► Kafka topic: marketplace.payments
        ├──► Credit score update triggered
        ├──► Lender dashboard updated
        │
        ▼
[Credit Score Service] ──── batch re-scores supplier + buyer
        │
        ├── Buyer paid on time → payment_score improves
        ├── Supplier's next financing request will get better rate
        │
        ▼
[THE FLYWHEEL SPINS]
```

---

## 7. Professor Q&A — Data Engineering Questions

### Q: "What happens if Kafka goes down? Do you lose financing requests?"

**Answer:** "Three layers of protection: (1) Kafka itself is a 3-broker cluster with replication factor 3 — it survives 2 broker failures. (2) Before publishing to Kafka, the financing request is FIRST written to PostgreSQL (source of truth). Kafka is for async downstream processing, not the commit log. (3) If Kafka is completely unavailable, we fall back to synchronous processing — the API call blocks until the risk engine responds directly. Slower, but no data loss."

### Q: "How do you prevent the same invoice being financed twice?"

**Answer:** "Three controls: (1) Database: UNIQUE constraint on (supplier_id, invoice_number) prevents duplicate invoice creation. (2) Application: financing_requests table has a CHECK that only one active financing exists per invoice_id. (3) Neo4j: duplicate invoice detection query runs every 15 minutes, catching cases where slightly different invoice numbers reference the same underlying transaction (fuzzy matching on amount + date + buyer + supplier)."

### Q: "Your risk model needs data to train. What do you do in Month 1 with zero historical defaults?"

**Answer:** "Month 1-6: pure rule-based decisioning, no ML. Rules: (a) supplier tenure > 90 days on platform, (b) buyer has paid 3+ invoices on time, (c) invoice amount < 80% of buyer's average order value, (d) supplier's GST filing streak > 6 months. After 6 months with ~500-1000 financed invoices and observed repayment outcomes, we have enough labelled data (repaid vs. defaulted) to train the first ML model. Until then, rules + human review for edge cases."

### Q: "How do you handle data privacy when sharing MSME data with lenders?"

**Answer:** "We NEVER share raw data. What lenders receive: (1) Composite credit score (0-100), (2) Component breakdown (identity/transaction/payment), (3) 12-month transaction summary (aggregate: total orders, average value, on-time rate — no individual order details), (4) Invoice being financed (amount, buyer payment history for THAT buyer only). All sharing requires explicit consent via Account Aggregator framework. Consent is granular (can share score but not history), time-limited (expires after 90 days), and revocable. Every data access is logged in ELK with 7-year retention."

---

*This document represents the Data Engineer's complete technical ownership of Layers 3-7 of the platform architecture.*
