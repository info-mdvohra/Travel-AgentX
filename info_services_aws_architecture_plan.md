# Info Services — Scalable AWS, Docker, LangGraph & Bedrock Implementation Plan
**Made by:** Mohammad Vohra

> [!NOTE]
> **Overview:** This document defines the complete **production tech stack, Docker container architecture, AWS Bedrock + LangGraph agentic setup, Caddy/Nginx HTTPS public configuration, and scalable AWS deployment plan** for the **Info Services Agentic AI Corporate Travel Platform**.

---

## 1. Recommended Production Tech Stack

| Layer | Technology | Why This Choice |
| :--- | :--- | :--- |
| **Agentic Orchestration** | **LangGraph (Python)** + **Postgres Checkpointer** | Stateful, cyclical multi-agent graphs with human-in-the-loop interrupts (`Approval`, `HR Doc Review`, `Finance Sign-Off`) and durable state across days/weeks. |
| **LLM & Vision AI** | **AWS Bedrock** (Claude / Nova via `boto3` Converse API) | Enterprise data privacy (data never leaves your AWS region/account), IAM role auth (zero static API keys), and multimodal vision for document blur/cropping checks. |
| **Backend API** | **FastAPI (Python 3.12)** + Uvicorn/Gunicorn | Async high-throughput REST APIs + WhatsApp Business Cloud API webhook handler + SSE/WebSocket live status updates. |
| **Async Workers & SLA Timers** | **Celery / Temporal + Redis (or AWS SQS)** | Runs `T+7h` nudges, `T+24h` escalations, `T-12h`/`T+24h` Forex card locks, and 24/7 airline disruption webhooks without blocking the API. |
| **Frontend Web UI** | **Next.js (React + TypeScript + Tailwind)** | **Primary user workspace:** Employee trip initiation, **document upload & updates** (via S3 pre-signed URLs) with live AI clarity feedback, plus role-based dashboards for Management, HR, and Finance. |
| **Communication Layer** | **WhatsApp Business Cloud API** | **Smooth 24/7 communication & nudges:** Sends missing-doc alerts with direct Web UI deep-links, `7h`/`24h` approval reminders, 1-tap approvals, and midnight disruption confirmations. |
| **Database & RAG** | **Amazon RDS PostgreSQL 16 + `pgvector`** | Stores trips, department tenant configs, audit logs, LangGraph checkpoints, and policy vector embeddings in one managed DB. |
| **Cache & Locking** | **Amazon ElastiCache (Redis)** | Distributed locks (preventing duplicate 24h fare-holds), rate limiting, and Celery task queue. |
| **Document Vault** | **Amazon S3 + AWS KMS** | Encrypted storage for passports, visas, bank statements, and receipts using short-lived pre-signed URLs. |
| **Containers** | **Docker & Docker Compose → Amazon ECR / ECS Fargate** | Identical environments from laptop to AWS; ECS Fargate auto-scales API and LangGraph workers independently. |
| **Public HTTPS & Proxy** | **Caddy** (or **Nginx + Certbot** / **AWS ALB + ACM**) | Automatic HTTPS/TLS, HTTP/2 & HTTP/3, reverse-proxying `/api` & `/webhooks` to FastAPI and `/` to Next.js. |

---

## 2. Scalable AWS Architecture

```mermaid
flowchart TB
    User["Employees / Managers / HR / Finance<br/>(Web UI Portal + WhatsApp Nudges)"] --> DNS["Route 53 DNS (travel.infoservices.com)"]
    DNS --> Edge["Public Subnet: Caddy / Nginx Reverse Proxy (HTTPS 443)<br/>or AWS ALB + WAF + ACM"]

    subgraph VPC["AWS VPC (Multi-AZ)"]
        subgraph AppSubnet["Private App Subnet (ECS Fargate / Docker Auto-Scaling)"]
            Web["Next.js Web UI (:3000)<br/>(Doc Upload/Update, Trip Tracking, HR/Finance Dashboards)"]
            API["FastAPI Gateway & Webhooks (:8000)"]
            Worker["LangGraph Agent Workers<br/>(Approval, Visa/Vision, Booking, Forex, Disruption)"]
            Scheduler["SLA & Timer Engine<br/>(7h/24h Nudges, T-12h/T+24h Card Locks)"]
        end

        subgraph DataSubnet["Private Data Subnet & AWS Managed Services"]
            RDS[("Amazon RDS PostgreSQL + pgvector<br/>(Tenants, Trips, Checkpoints, RAG)")]
            Redis[("ElastiCache Redis<br/>(Locks, Queue, Cache)")]
            S3[("Amazon S3 + KMS<br/>(Passports, Docs, Receipts)")]
            Bedrock["AWS Bedrock (VPC Endpoint)<br/>LLM Reasoning & Vision OCR"]
        end
    end

    Edge --> Web
    Edge --> API
    API --> Worker
    API --> Scheduler
    Worker --> Bedrock
    Worker --> RDS
    Worker --> Redis
    Worker --> S3
    Scheduler --> API
```

### Why This Scales Cleanly
- **Stateless API & Web Tiers:** `FastAPI` and `Next.js` hold zero local state; you can scale from 2 to 20 containers behind Caddy/ALB on CPU or request-count spikes.
- **Independent Agent Workers:** Heavy Vision AI document checks (`AWS Bedrock`) and GDS/Timatic API calls run in background `LangGraph` worker containers, keeping WhatsApp webhook responses under `200ms`.
- **Durable Checkpointing:** Because LangGraph persists state in **RDS PostgreSQL**, a trip can pause for 24 hours waiting for Management approval or 5 days waiting for a visa—even if containers restart or redeploy.

---

## 3. Docker Container Architecture (5 Core Services)

Whether running on a single **EC2 instance with Docker Compose** (Phase 1/MVP) or **Amazon ECS Fargate** (Production), the system splits into 5 clean containers:

1. **`proxy` (`caddy:2-alpine` or `nginx:alpine`):** Terminates HTTPS, enforces security headers, routes `/api/*` and `/webhooks/*` → `api:8000`, and `/*` → `web:3000`.
2. **`web` (Next.js Web UI):** The primary multi-tenant web application where traveling employees **upload and update required documents** (passport, bank statements, invitation letters, receipts) directly to S3 via pre-signed URLs, view real-time Vision AI clarity feedback, select travel/bleisure options, and where Management/HR/Finance review and approve. WhatsApp sends smooth 24/7 notifications with **one-click deep links** straight into the exact Web UI upload or approval page.
3. **`api` (FastAPI):** Auth (SSO/JWT), RBAC tenant middleware, WhatsApp webhook receiver, pre-signed S3 upload URLs, and LangGraph triggers.
4. **`agent-worker` (Python + LangGraph + Boto3):** Executes the Supervisor & 5 specialized agents, calls **AWS Bedrock**, enforces the `Return + 6 Months` passport rule, and runs external travel/forex APIs.
5. **`sla-scheduler` (Celery Beat / Temporal Worker):** Fires `T+7h` WhatsApp nudges, `T+24h` backup escalations, `T-12h` card activations, and `T+24h` card auto-locks.

---

## 4. Public HTTPS Configuration: Caddy vs. Nginx

### Option A: Caddy (Recommended for Speed & Zero-Maintenance Auto-HTTPS)
Caddy automatically provisions and renews Let's Encrypt SSL certificates with zero cron jobs.

```caddyfile
travel.infoservices.com {
    encode gzip zstd

    # Security Headers
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
    }

    # Backend API & WhatsApp Webhooks
    handle /api/* {
        reverse_proxy api:8000
    }
    handle /webhooks/* {
        reverse_proxy api:8000
    }

    # Frontend Next.js Portal
    handle {
        reverse_proxy web:3000
    }
}
```

### Option B: Nginx + Certbot (Classic Enterprise Control)
Use Nginx if Info Services' infra team prefers standard Nginx rate-limiting and custom TLS tuning.

```nginx
server {
    listen 443 ssl http2;
    server_name travel.infoservices.com;

    ssl_certificate     /etc/letsencrypt/live/travel.infoservices.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/travel.infoservices.com/privkey.pem;

    client_max_body_size 20M; # For passport/bank statement PDF uploads

    location /api/ {
        proxy_pass http://api:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /webhooks/ {
        proxy_pass http://api:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://web:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

---

## 5. LangGraph + AWS Bedrock Agentic Design

```mermaid
stateDiagram-v2
    [*] --> Intake_And_TenantLoad
    Intake_And_TenantLoad --> FareHold_And_Approval: Dept Policy Checked
    FareHold_And_Approval --> Wait_Management: 1-Tap WhatsApp + 7h/24h SLA
    Wait_Management --> Passport_6m_Check: Approved
    Passport_6m_Check --> HardBlock_Alert: Expiry < Return + 6m
    Passport_6m_Check --> Doc_Upload_VisionAI: Passed
    Doc_Upload_VisionAI --> Doc_Upload_VisionAI: Blurry/Cropped -> Ask Fix
    Doc_Upload_VisionAI --> HR_Review_Interrupt: Clear -> Add AI Disclaimer
    HR_Review_Interrupt --> TransitSafe_Booking: HR Signed Off
    TransitSafe_Booking --> Finance_Forex_Confirm: Flights/Hotel/Bleisure Split
    Finance_Forex_Confirm --> Active_Trip_Monitor: T-12h Card Active + Receipts
    Active_Trip_Monitor --> Disruption_Rescue: Flight Cancelled Webhook
    Disruption_Rescue --> Active_Trip_Monitor: 1-Tap Rebook Confirmed
    Active_Trip_Monitor --> PostTrip_Reconcile: T+24h Card Lock + Forex Sweep
    PostTrip_Reconcile --> [*]
```

### Key Implementation Details for Bedrock + LangGraph
- **Human-in-the-Loop (`interrupt()`):** LangGraph's native `interrupt()` pauses execution cleanly at **Management Approval**, **HR Document Review** (showing the mandatory *"AI-generated check — may make mistakes"* disclaimer), and **Finance Forex Confirmation**, resuming instantly when a webhook/button click arrives.
- **AWS Bedrock Integration:** Use `langchain-aws` (`ChatBedrockConverse`) with an **IAM Task Role** attached to the ECS/EC2 container—no hardcoded AWS keys in `.env`.
- **PII & Compliance:** Passports and bank statements go directly from the browser/WhatsApp to **S3 (KMS-encrypted)**; Bedrock receives temporary in-memory bytes only during the clarity check and never logs PII.

---

## 6. Step-by-Step Build & Deployment Plan

1. **Step 1 — Local Docker Foundation (Week 1)**
   - Set up monorepo (`/web`, `/api`, `/agents`, `/infra`) with `docker-compose.yml` (`postgres` with `pgvector`, `redis`, `api`, `agent-worker`, `web`, `caddy`).
2. **Step 2 — Database & Dept Multi-Tenancy (Week 2)**
   - Create PostgreSQL schemas with `tenant_id` (`Engineering`, `Sales`, `HR`, `Finance`, `Management`) + Row-Level Security (RLS) and `pgvector` for Info Services travel policies.
3. **Step 3 — LangGraph Core + AWS Bedrock (Weeks 3–4)**
   - Implement the Supervisor graph with `PostgresSaver` checkpoints, IAM-authenticated Bedrock Converse calls, and `interrupt()` nodes.
4. **Step 4 — WhatsApp Business & 7h/24h SLA Engine (Weeks 5–6)**
   - Connect WhatsApp Cloud API webhooks to FastAPI + Celery/Redis timers for 7h nudges and 24h escalations.
5. **Step 5 — Vision AI Docs, 6m Buffer & Travel/Forex APIs (Weeks 7–10)**
   - Add S3 pre-signed uploads, Bedrock Vision clarity checks (+ AI disclaimer), `Return + 6 Months` deterministic check, GDS fare-holds, Timatic transit-visa checks, and Forex card `T-12h`/`T+24h` controls.
6. **Step 6 — AWS Production Deployment & Public HTTPS (Weeks 11–12)**
   - Push images to **Amazon ECR**, deploy to **ECS Fargate** (or EC2 + Docker Compose for initial launch) inside a private VPC, enable **AWS WAF + Route 53 + Caddy/ALB HTTPS**, and configure CloudWatch alarms.
