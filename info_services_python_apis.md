# Info Services — Python (FastAPI) API Specification
**Made by:** Mohammad Vohra

> [!NOTE]
> **Architecture Alignment:** Every endpoint below maps directly to the **PostgreSQL + `pgvector` ER Schema**, **LangGraph + AWS Bedrock** agentic workflows, **S3 Pre-Signed Web UI Uploads**, and **WhatsApp Business 24/7 Webhooks**.

---

## 1. Recommended Python Project Structure

```text
api/
├── app/
│   ├── main.py                  # FastAPI app, CORS, Caddy/Nginx proxy headers, routers
│   ├── core/
│   │   ├── config.py            # Pydantic Settings (RDS, Redis, S3, Bedrock, WhatsApp)
│   │   ├── security.py          # OIDC/SSO JWT validation, RBAC & dept tenant isolation
│   │   └── db.py                # Async SQLAlchemy + asyncpg pool
│   ├── routers/
│   │   ├── auth_departments.py  # SSO, dept budgets, policy RAG ingestion
│   │   ├── trips.py             # Trip lifecycle & LangGraph thread triggers
│   │   ├── approvals.py         # 1-tap decisions & 7h/24h SLA escalations
│   │   ├── documents.py         # S3 pre-sign, 6m passport check, Bedrock Vision AI, HR sign-off
│   │   ├── bookings.py          # Transit-safe search, 24h fare-hold, insurance & bleisure split
│   │   ├── forex.py             # Per-diem math, T-12h/T+24h locks, receipt OCR, sweep
│   │   ├── webhooks.py          # WhatsApp Business, flight disruption, card swipe webhooks
│   │   └── analytics.py         # Executive ROI & compliance metrics
│   ├── agents/
│   │   ├── graph.py             # LangGraph Supervisor + PostgresSaver checkpointer
│   │   └── bedrock_client.py    # boto3 Converse & Vision API (IAM Role auth)
│   └── workers/
│       └── sla_tasks.py         # Celery/Redis tasks (7h nudges, 24h escalations, T-12h/T+24h)
└── Dockerfile
```

---

## 2. API Endpoints by Module

### Module 1: Auth, RBAC & Department Multi-Tenancy
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/sso-login` | Public | Exchanges corporate SSO token for scoped JWT (`employee_id`, `department_id`, `role`). |
| `GET` | `/api/v1/auth/me` | All Authenticated | Returns logged-in user profile, grade, and department caps. |
| `GET` | `/api/v1/departments` | Admin, Finance, HR | Lists all department tenants (`ENG`, `SALES`, `HR`, `FIN`, `MGMT`) and budgets. |
| `PATCH` | `/api/v1/departments/{dept_id}/policies` | Admin, Finance | Updates `flight_cap_inr`, `hotel_cap_per_night`, `default_per_diem`, and budget. |
| `POST` | `/api/v1/departments/{dept_id}/policy-docs` | Admin, HR | Uploads travel policy PDF → chunks & embeds via AWS Bedrock into `policy_documents` (`pgvector`). |

---

### Module 2: Travel Requests & LangGraph Orchestrator
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/trips` | Employee, Project Head | Creates trip (`travel_requests`), checks dept budget, starts LangGraph thread, triggers 24h fare-hold + approval. |
| `GET` | `/api/v1/trips` | All (Scoped by RBAC) | Lists trips (Employee = own; Project Head = team; Mgmt/HR/Finance = dept or org). |
| `GET` | `/api/v1/trips/{trip_id}` | Scoped by Trip/Dept | Full trip state: approvals, passport status, docs, bookings, forex, and disruptions. |
| `GET` | `/api/v1/trips/{trip_id}/timeline` | Scoped by Trip/Dept | Chronological audit log of agent actions and `notification_logs`. |
| `POST` | `/api/v1/trips/{trip_id}/cancel` | Employee, Mgmt, Admin | Cancels trip, releases GDS fare-holds, and closes LangGraph thread. |

**Example Request (`POST /api/v1/trips`):**
```json
{
  "employee_id": "emp-uuid-10942",
  "origin_iata": "BLR",
  "destination_iata": "LHR",
  "departure_date": "2027-01-11",
  "return_date": "2027-01-15",
  "purpose": "Client AI Workshop",
  "cost_center": "ENG-UK-09"
}
```
**Example Response (`201 Created`):**
```json
{
  "trip_id": "trip-uuid-041",
  "trip_code": "IS-2027-041",
  "status": "PENDING_APPROVAL",
  "policy_fit_score": 96.0,
  "fare_hold": { "flight": "BA118", "amount_inr": 68500, "expires_at": "2026-12-25T11:55:00Z" }
}
```

---

### Module 3: Approvals & 7h / 24h SLA Engine
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/approvals/pending` | Project Head, Mgmt, HR, Finance | Lists pending approvals for the logged-in approver. |
| `POST` | `/api/v1/approvals/{approval_id}/decide` | Assigned Approver | Submits `APPROVED` or `REJECTED`; resumes LangGraph `interrupt()` and cancels pending SLA timers. |
| `POST` | `/api/v1/internal/sla/run-escalations` | Internal Worker Only | Scans `approvals` for `T+7h` WhatsApp nudges and `T+24h` backup approver escalations. |

**Example Request (`POST /api/v1/approvals/{approval_id}/decide`):**
```json
{
  "decision": "APPROVED",
  "comments": "Approved within Engineering Q1 budget."
}
```

---

### Module 4: Web UI Document Upload, 6-Month Passport Buffer & Vision AI
> Primary flow for the **Web UI** where the traveling employee uploads/updates documents, with **WhatsApp** sending deep-links back to this screen.

| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/documents/presign-upload` | Employee, HR | Returns an **AWS S3 KMS pre-signed PUT URL** for direct browser-to-S3 upload. |
| `POST` | `/api/v1/trips/{trip_id}/documents/verify` | Employee | Registers S3 key, runs **6-month post-return passport check** + **AWS Bedrock Vision** clarity/crop/date check. |
| `GET` | `/api/v1/trips/{trip_id}/documents` | Employee, HR | Lists uploaded docs, AI feedback, and short-lived S3 GET URLs for review. |
| `POST` | `/api/v1/trips/{trip_id}/documents/hr-signoff` | HR | Records HR sign-off (`ai_disclaimer_shown=true`), triggers NOC e-signature, and resumes LangGraph. |

**Example Response (`POST /api/v1/trips/{trip_id}/documents/verify`):**
```json
{
  "passport_buffer_check": {
    "required_min_expiry": "2027-07-15",
    "actual_expiry": "2029-12-12",
    "blank_pages": 4,
    "status": "PASSED"
  },
  "vision_ai_check": {
    "ai_check_status": "ADJUSTMENT_NEEDED",
    "clarity_score": 0.42,
    "ai_feedback": "Page 2 of your bank statement is blurry and the bottom corner is cropped. Please re-upload a clear PDF.",
    "disclaimer": "Note: This verification is AI-generated and may make mistakes. Human review is required before final approval."
  }
}
```

---

### Module 5: Travel Search, Transit-Visa Filter, Insurance & Bleisure Split
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/trips/{trip_id}/options` | Employee | Queries GDS flights/hotels + **Timatic/Sherpa transit-visa filter** + corporate insurance quotes. |
| `POST` | `/api/v1/trips/{trip_id}/bookings/hold` | Employee, Agent Worker | Places 24h GDS fare-hold on selected flight. |
| `POST` | `/api/v1/trips/{trip_id}/bookings/confirm` | Employee | Books corporate flight/hotel/insurance; if personal bleisure weekend is toggled, splits billing and returns personal payment link. |

**Example Request (`POST /api/v1/trips/{trip_id}/bookings/confirm`):**
```json
{
  "flight_offer_id": "BA118-BLR-LHR",
  "hotel_offer_id": "HILTON-CANARY-WHARF",
  "include_corp_insurance": true,
  "bleisure_extension": {
    "enabled": true,
    "personal_checkout_date": "2027-01-17",
    "include_personal_insurance": true
  }
}
```

---

### Module 6: Forex, Per-Diem, Card Guardrails & Receipt OCR
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/trips/{trip_id}/forex/calculate` | Finance, Agent Worker | Computes `(daily_per_diem * days) + transit_buffer` and 85/15 Card/Cash split. |
| `POST` | `/api/v1/trips/{trip_id}/forex/confirm` | Finance | Approves disbursement, loads Forex card, and schedules `T-12h` unlock & `T+24h` auto-lock + MCC blocks. |
| `POST` | `/api/v1/forex/{forex_id}/receipts/presign` | Employee | Generates S3 pre-signed URL for receipt photo upload. |
| `POST` | `/api/v1/forex/{forex_id}/receipts` | Employee | Runs **Bedrock Vision OCR** on uploaded receipt and matches it to card transaction. |
| `POST` | `/api/v1/forex/{forex_id}/reconcile` | Finance, Scheduler | Locks card at `T+24h`, tallies OCR receipts, and triggers unused balance sweep to Treasury. |

---

### Module 7: 24/7 Webhooks (WhatsApp, Flight Disruptions, Card Swipes)
| Method | Endpoint | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/webhooks/whatsapp` | Meta Verify Token | WhatsApp Business Cloud API webhook verification challenge. |
| `POST` | `/webhooks/whatsapp` | X-Hub-Signature-256 | Receives employee messages & 1-tap button replies (`Approve`, `Reject`, `Confirm Rebook`); resumes LangGraph. |
| `POST` | `/webhooks/flight-disruption` | Airline/GDS HMAC | Detects flight cancellation/delay (e.g., 11:30 PM); auto-holds next flight, extends hotel & Forex card, and sends 1-tap WhatsApp confirm. |
| `POST` | `/webhooks/card-transaction` | Card Issuer HMAC | Fires on every Forex card swipe → sends instant WhatsApp prompt with Web UI receipt-upload deep-link. |

---

### Module 8: Health & Executive Analytics
| Method | Endpoint | Roles Allowed | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public (ALB/Caddy) | Lightweight container liveness probe. |
| `GET` | `/ready` | Internal | Verifies RDS PostgreSQL, Redis, S3, and AWS Bedrock connectivity. |
| `GET` | `/api/v1/analytics/summary` | Management, Finance, HR | Returns KPIs: `denied_boardings_prevented`, `fare_hold_savings_inr`, `avg_approval_hours`, and `forex_recovery_pct`. |
