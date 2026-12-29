# Info Services — PostgreSQL Schema (`pgvector`) & ER Diagram
**Made by:** Mohammad Vohra

> [!NOTE]
> **Database Architecture:** Designed for **Amazon RDS PostgreSQL 16 + `pgvector`**. Every operational table is scoped by `department_id` (for Info Services' department-wise multi-tenancy) and tracks full auditability across **Approvals (7h/24h SLAs), 6-Month Passport Buffers, Vision AI Document Checks (+ Human Disclaimer), Bookings/Bleisure, Forex Guardrails (`T-12h` to `T+24h`), and Midnight Disruptions**.

---

## 1. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : "belongs to"
    DEPARTMENTS ||--o{ POLICY_DOCUMENTS : "owns policies"
    DEPARTMENTS ||--o{ TRAVEL_REQUESTS : "scopes budget"

    EMPLOYEES ||--o{ TRAVEL_REQUESTS : "travels on"
    EMPLOYEES ||--o{ TRAVEL_REQUESTS : "initiates for"
    EMPLOYEES ||--o{ EMPLOYEE_DOCUMENTS : "uploads to vault"
    EMPLOYEES ||--o{ APPROVALS : "approves or escalates"

    TRAVEL_REQUESTS ||--o{ APPROVALS : "requires"
    TRAVEL_REQUESTS ||--o{ TRIP_DOCUMENTS : "attaches"
    TRAVEL_REQUESTS ||--o{ BOOKINGS : "contains"
    TRAVEL_REQUESTS ||--o{ FOREX_ALLOWANCES : "funds"
    TRAVEL_REQUESTS ||--o{ DISRUPTION_EVENTS : "handles"
    TRAVEL_REQUESTS ||--o{ NOTIFICATION_LOGS : "triggers"

    EMPLOYEE_DOCUMENTS ||--o{ TRIP_DOCUMENTS : "referenced in"
    FOREX_ALLOWANCES ||--o{ EXPENSE_RECEIPTS : "reconciles"

    DEPARTMENTS {
        uuid id PK
        varchar code "ENG, SALES, HR, FIN, MGMT"
        varchar name
        numeric annual_travel_budget
        numeric flight_cap_inr
        numeric hotel_cap_per_night
        numeric default_per_diem
        timestamptz created_at
    }

    EMPLOYEES {
        uuid id PK
        uuid department_id FK
        varchar emp_code UK
        varchar full_name
        varchar email UK
        varchar whatsapp_number
        varchar role "EMPLOYEE, PROJECT_HEAD, MGMT, HR, FINANCE"
        varchar grade
        uuid manager_id FK
        boolean is_active
    }

    TRAVEL_REQUESTS {
        uuid id PK
        varchar trip_code UK "IS-2027-041"
        uuid department_id FK
        uuid employee_id FK
        uuid initiated_by_id FK
        varchar origin_iata
        varchar destination_iata
        date departure_date
        date return_date
        varchar purpose
        varchar cost_center
        varchar status "DRAFT, PENDING_APPROVAL, DOCS_PENDING, BOOKED, ACTIVE, COMPLETED, BLOCKED"
        numeric estimated_cost
        numeric policy_fit_score
        varchar langgraph_thread_id
        timestamptz created_at
    }

    APPROVALS {
        uuid id PK
        uuid trip_id FK
        uuid approver_id FK
        uuid backup_approver_id FK
        varchar stage "PROJECT_HEAD, MANAGEMENT, HR_DOCS, FINANCE_FOREX"
        varchar decision "PENDING, APPROVED, REJECTED, ESCALATED"
        int nudge_count
        timestamptz last_nudged_at
        timestamptz escalate_at
        timestamptz decided_at
        text comments
    }

    EMPLOYEE_DOCUMENTS {
        uuid id PK
        uuid employee_id FK
        varchar doc_type "PASSPORT, VISA, BANK_STATEMENT, INVITATION, NOC"
        text s3_object_key
        date issue_date
        date expiry_date
        int blank_pages
        boolean is_verified
        timestamptz updated_at
    }

    TRIP_DOCUMENTS {
        uuid id PK
        uuid trip_id FK
        uuid employee_doc_id FK
        varchar ai_check_status "PENDING, PASSED, ADJUSTMENT_NEEDED"
        numeric ai_clarity_score
        text ai_feedback
        boolean ai_disclaimer_shown
        uuid hr_reviewed_by FK
        timestamptz hr_reviewed_at
    }

    BOOKINGS {
        uuid id PK
        uuid trip_id FK
        varchar booking_type "FLIGHT, HOTEL, INSURANCE"
        varchar provider_ref
        boolean is_fare_hold
        timestamptz fare_hold_expires_at
        boolean transit_visa_safe
        boolean is_bleisure_personal
        numeric corporate_amount
        numeric personal_amount
        varchar currency
        varchar status "HELD, CONFIRMED, CANCELLED, REBOOKED"
    }

    FOREX_ALLOWANCES {
        uuid id PK
        uuid trip_id FK
        uuid approved_by_finance_id FK
        varchar currency
        numeric daily_per_diem
        numeric transit_buffer
        numeric total_allowance
        numeric card_load_amount
        numeric cash_pickup_amount
        varchar card_last4
        timestamptz card_active_from "T-12h"
        timestamptz card_active_until "T+24h"
        jsonb blocked_mccs
        numeric unused_swept_amount
        varchar status "PENDING, LOADED, ACTIVE, LOCKED, RECONCILED"
    }

    EXPENSE_RECEIPTS {
        uuid id PK
        uuid forex_id FK
        numeric amount
        varchar currency
        varchar merchant_name
        varchar mcc_code
        text s3_receipt_key
        boolean ocr_matched
        timestamptz transacted_at
    }

    DISRUPTION_EVENTS {
        uuid id PK
        uuid trip_id FK
        varchar event_type "FLIGHT_CANCELLED, DELAYED"
        varchar original_flight_ref
        varchar rebooked_flight_ref
        boolean hotel_extended
        boolean forex_extended
        varchar employee_confirm_status "PENDING, CONFIRMED"
        timestamptz detected_at
    }

    NOTIFICATION_LOGS {
        uuid id PK
        uuid trip_id FK
        uuid recipient_id FK
        varchar channel "WHATSAPP, EMAIL, WEB"
        varchar event_key "APPROVAL_NUDGE_7H, ESCALATE_24H, DOC_BLURRY, RECEIPT_PROMPT"
        text deep_link_url
        varchar delivery_status
        timestamptz sent_at
    }

    POLICY_DOCUMENTS {
        uuid id PK
        uuid department_id FK
        varchar title
        text chunk_text
        vector embedding "pgvector 1536 dims"
        timestamptz updated_at
    }
```

---

## 2. Production PostgreSQL SQL Schema (`schema.sql`)

```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "vector";

-- ============================================================
-- 1. DEPARTMENT MULTI-TENANCY & EMPLOYEES
-- ============================================================

CREATE TABLE departments (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code                    VARCHAR(20) UNIQUE NOT NULL, -- ENG, SALES, HR, FIN, MGMT
    name                    VARCHAR(100) NOT NULL,
    annual_travel_budget    NUMERIC(14, 2) NOT NULL DEFAULT 0,
    flight_cap_inr          NUMERIC(12, 2) NOT NULL DEFAULT 85000,
    hotel_cap_per_night     NUMERIC(10, 2) NOT NULL DEFAULT 180,
    default_per_diem        NUMERIC(10, 2) NOT NULL DEFAULT 90,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE employees (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    department_id           UUID NOT NULL REFERENCES departments(id),
    emp_code                VARCHAR(30) UNIQUE NOT NULL,
    full_name               VARCHAR(150) NOT NULL,
    email                   VARCHAR(180) UNIQUE NOT NULL,
    whatsapp_number         VARCHAR(25) NOT NULL,
    role                    VARCHAR(30) NOT NULL CHECK (
                                role IN ('EMPLOYEE', 'PROJECT_HEAD', 'MANAGEMENT', 'HR', 'FINANCE', 'ADMIN')
                            ),
    grade                   VARCHAR(30) NOT NULL,
    manager_id              UUID REFERENCES employees(id),
    is_active               BOOLEAN NOT NULL DEFAULT TRUE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 2. TRAVEL REQUESTS & LANGGRAPH STATE LINK
-- ============================================================

CREATE TABLE travel_requests (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_code               VARCHAR(30) UNIQUE NOT NULL, -- e.g. IS-2027-041
    department_id           UUID NOT NULL REFERENCES departments(id),
    employee_id             UUID NOT NULL REFERENCES employees(id),
    initiated_by_id         UUID NOT NULL REFERENCES employees(id), -- Employee or Coordinator/Project Head
    origin_iata             CHAR(3) NOT NULL,
    destination_iata        CHAR(3) NOT NULL,
    departure_date          DATE NOT NULL,
    return_date             DATE NOT NULL,
    purpose                 VARCHAR(255) NOT NULL,
    cost_center             VARCHAR(50) NOT NULL,
    status                  VARCHAR(35) NOT NULL DEFAULT 'DRAFT' CHECK (
                                status IN (
                                    'DRAFT', 'PENDING_APPROVAL', 'PASSPORT_BLOCKED',
                                    'DOCS_PENDING', 'HR_REVIEW', 'BOOKED',
                                    'ACTIVE', 'COMPLETED', 'CANCELLED'
                                )
                            ),
    estimated_cost          NUMERIC(12, 2),
    policy_fit_score        NUMERIC(5, 2),
    langgraph_thread_id     VARCHAR(100) UNIQUE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT chk_trip_dates CHECK (return_date >= departure_date)
);

-- ============================================================
-- 3. APPROVALS & 7H / 24H SLA ESCALATION ENGINE
-- ============================================================

CREATE TABLE approvals (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    approver_id             UUID NOT NULL REFERENCES employees(id),
    backup_approver_id      UUID REFERENCES employees(id),
    stage                   VARCHAR(30) NOT NULL CHECK (
                                stage IN ('PROJECT_HEAD', 'MANAGEMENT', 'HR_DOCS', 'FINANCE_FOREX')
                            ),
    decision                VARCHAR(20) NOT NULL DEFAULT 'PENDING' CHECK (
                                decision IN ('PENDING', 'APPROVED', 'REJECTED', 'ESCALATED')
                            ),
    nudge_count             INT NOT NULL DEFAULT 0,
    last_nudged_at          TIMESTAMPTZ,
    escalate_at             TIMESTAMPTZ, -- T+24h target
    decided_at              TIMESTAMPTZ,
    comments                TEXT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 4. DOCUMENT VAULT, 6-MONTH BUFFER & VISION AI VERIFICATION
-- ============================================================

CREATE TABLE employee_documents (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id             UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    doc_type                VARCHAR(35) NOT NULL CHECK (
                                doc_type IN ('PASSPORT', 'VISA', 'BANK_STATEMENT', 'INVITATION', 'NOC', 'OTHER')
                            ),
    s3_object_key           TEXT NOT NULL, -- Encrypted via AWS KMS
    issue_date              DATE,
    expiry_date             DATE,          -- Checked against return_date + 6 months for PASSPORT
    blank_pages             INT DEFAULT 0,
    is_verified             BOOLEAN NOT NULL DEFAULT FALSE,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE trip_documents (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    employee_doc_id         UUID NOT NULL REFERENCES employee_documents(id),
    ai_check_status         VARCHAR(30) NOT NULL DEFAULT 'PENDING' CHECK (
                                ai_check_status IN ('PENDING', 'PASSED', 'ADJUSTMENT_NEEDED')
                            ),
    ai_clarity_score        NUMERIC(5, 2),
    ai_feedback             TEXT,          -- e.g. "Page 2 blurry/cropped; please re-upload"
    ai_disclaimer_shown     BOOLEAN NOT NULL DEFAULT TRUE, -- Mandatory human-review notice
    hr_reviewed_by          UUID REFERENCES employees(id),
    hr_reviewed_at          TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 5. BOOKINGS, 24H FARE-HOLDS, TRANSIT-VISA & BLEISURE SPLIT
-- ============================================================

CREATE TABLE bookings (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    booking_type            VARCHAR(20) NOT NULL CHECK (
                                booking_type IN ('FLIGHT', 'HOTEL', 'INSURANCE_CORP', 'INSURANCE_PERSONAL')
                            ),
    provider_ref            VARCHAR(100),
    is_fare_hold            BOOLEAN NOT NULL DEFAULT FALSE,
    fare_hold_expires_at    TIMESTAMPTZ,
    transit_visa_safe       BOOLEAN NOT NULL DEFAULT TRUE,
    is_bleisure_personal    BOOLEAN NOT NULL DEFAULT FALSE,
    corporate_amount        NUMERIC(12, 2) NOT NULL DEFAULT 0,
    personal_amount         NUMERIC(12, 2) NOT NULL DEFAULT 0,
    currency                CHAR(3) NOT NULL DEFAULT 'INR',
    status                  VARCHAR(20) NOT NULL DEFAULT 'HELD' CHECK (
                                status IN ('HELD', 'CONFIRMED', 'CANCELLED', 'REBOOKED')
                            ),
    metadata                JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 6. FOREX ALLOWANCES, T-12H / T+24H LOCKS & RECEIPT OCR
-- ============================================================

CREATE TABLE forex_allowances (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    approved_by_finance_id  UUID REFERENCES employees(id),
    currency                CHAR(3) NOT NULL DEFAULT 'GBP',
    daily_per_diem          NUMERIC(10, 2) NOT NULL,
    transit_buffer          NUMERIC(10, 2) NOT NULL DEFAULT 0,
    total_allowance         NUMERIC(12, 2) NOT NULL,
    card_load_amount        NUMERIC(12, 2) NOT NULL, -- e.g. 85%
    cash_pickup_amount      NUMERIC(12, 2) NOT NULL, -- e.g. 15%
    card_last4              CHAR(4),
    card_active_from        TIMESTAMPTZ NOT NULL,    -- Departure - 12h
    card_active_until       TIMESTAMPTZ NOT NULL,    -- Return + 24h
    blocked_mccs            JSONB NOT NULL DEFAULT '["5944","7995"]'::jsonb,
    unused_swept_amount     NUMERIC(12, 2) NOT NULL DEFAULT 0,
    status                  VARCHAR(20) NOT NULL DEFAULT 'PENDING' CHECK (
                                status IN ('PENDING', 'LOADED', 'ACTIVE', 'LOCKED', 'RECONCILED')
                            ),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE expense_receipts (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    forex_id                UUID NOT NULL REFERENCES forex_allowances(id) ON DELETE CASCADE,
    amount                  NUMERIC(10, 2) NOT NULL,
    currency                CHAR(3) NOT NULL,
    merchant_name           VARCHAR(150),
    mcc_code                VARCHAR(10),
    s3_receipt_key          TEXT NOT NULL,
    ocr_matched             BOOLEAN NOT NULL DEFAULT FALSE,
    transacted_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 7. 24/7 DISRUPTIONS, WHATSAPP LOGS & POLICY RAG (pgvector)
-- ============================================================

CREATE TABLE disruption_events (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    event_type              VARCHAR(30) NOT NULL, -- FLIGHT_CANCELLED, DELAYED
    original_flight_ref     VARCHAR(50) NOT NULL,
    rebooked_flight_ref     VARCHAR(50),
    hotel_extended          BOOLEAN NOT NULL DEFAULT FALSE,
    forex_extended          BOOLEAN NOT NULL DEFAULT FALSE,
    employee_confirm_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    detected_at             TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE notification_logs (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id                 UUID NOT NULL REFERENCES travel_requests(id) ON DELETE CASCADE,
    recipient_id            UUID NOT NULL REFERENCES employees(id),
    channel                 VARCHAR(20) NOT NULL CHECK (channel IN ('WHATSAPP', 'EMAIL', 'WEB')),
    event_key               VARCHAR(50) NOT NULL,
    deep_link_url           TEXT, -- Direct link to Web UI upload/approval page
    delivery_status         VARCHAR(20) NOT NULL DEFAULT 'SENT',
    sent_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE policy_documents (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    department_id           UUID REFERENCES departments(id), -- NULL = Global Info Services Policy
    title                   VARCHAR(200) NOT NULL,
    chunk_text              TEXT NOT NULL,
    embedding               vector(1536) NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- 8. PERFORMANCE INDEXES
-- ============================================================

CREATE INDEX idx_trips_dept_status ON travel_requests(department_id, status);
CREATE INDEX idx_approvals_pending_sla ON approvals(decision, escalate_at) WHERE decision = 'PENDING';
CREATE INDEX idx_emp_docs_passport_expiry ON employee_documents(employee_id, expiry_date) WHERE doc_type = 'PASSPORT';
CREATE INDEX idx_policy_embedding ON policy_documents USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
```
