# Info Services — End-to-End Agentic AI Travel Blueprint
### Step-by-Step Feature Walkthrough, Real Example, Example APIs & Problems Solved
**Made by:** Mohammad Vohra

> [!NOTE]
> **Purpose of this Document:** A complete, end-to-end technical & functional walkthrough of the **Info Services Agentic AI Corporate Travel Platform**, tracing **one real trip** from initial request to post-trip treasury reconciliation—showing **every feature, the exact problem solved, the AI agents involved, and example APIs** at each step.

---

## 1. The Live End-to-End Case Study
To make every step concrete, we follow **one real Info Services trip** from start to finish:
- **Employee:** New Joiner (`EMP-10942`, AI Engineer, **Engineering Department**)
- **Trip:** Bengaluru (`BLR`) → London (`LHR`), **Jan 11 – Jan 15, 2027** (5 days, Client AI Workshop)
- **Trip ID:** `#IS-2027-041` | **Cost Center:** `ENG-UK-09`
- **Info Services Roles:**
  - **Project Head** (Initiation / Backup Escalation)
  - **Management Approver** (Budget & Trip Approval)
  - **HR Lead** (Document & Visa Sign-Off)
  - **Finance Head** (Forex & Allowance Confirmation)

---

## 2. Core Problems Solved (At a Glance)

| Real-World Problem | Traditional Portal Failure | How Info Services Agentic AI Solves It |
| :--- | :--- | :--- |
| **Buried Approval Emails & Fare Jumps** | Managers miss emails for 24–48h; airfare jumps 30–50%. | **24h GDS Fare-Hold** + **1-Tap WhatsApp Approval** + **T+7h Nudge / T+24h Escalation**. |
| **6-Month Passport Expiry Trap** | Employees check if passport is valid *today*, getting denied boarding at the airport. | Deterministic check: `Passport_Expiry >= Return_Date + 6 Months` (+ 2 blank pages), hard-blocking payments if failed. |
| **Blurry / Incomplete Visa Docs** | Employees upload cropped/blurry PDFs; HR discovers it days before visa appointment. | **Vision AI Clarity & Requirement Check** catches issues immediately and guides fixes before routing to HR (**with AI disclaimer**). |
| **Hidden Transit-Visa Traps** | Cheaper layover routes (e.g., via Frankfurt) cause denied boarding without an Airport Transit Visa. | **Visa + Booking Agents** cross-check `Nationality + Layover Country + Visas Held` and filter unsafe routes. |
| **Personal "Bleisure" Accounting Mess** | Adding a personal weekend breaks corporate expense policies. | **Auto-Split Billing:** Mon–Fri billed to Info Services; Sat–Sun + personal insurance billed to employee's personal card. |
| **Forex Leakage & Missing Receipts** | Untracked cash, post-trip card misuse, and missing paper receipts. | **T-12h to T+24h Card Lock**, MCC blocks, real-time **WhatsApp receipt snap**, and automated **unused forex sweep**. |
| **Midnight Flight Cancellations** | Employee stranded at 11:30 PM waiting for a 9 AM travel desk. | **24/7 Disruption Agent** auto-holds next flight + extends hotel + extends card window + sends 1-tap WhatsApp confirm. |

---

## 3. Department-Wise Multi-Tenancy (Single Org, Isolated Governance)
Before any step runs, the **Supervisor Orchestrator** loads the tenant configuration for **`Engineering`** (isolated from `Sales`, `HR`, `Finance`, and `Management`):
- **Flight Cap:** ₹85,000 (Economy) | **Hotel Cap:** £180/night | **Grade Per-Diem (London):** £90/day
- **Approval Chain:** Project Head → Management Approver → Backup Escalation (`VP Engineering`)

---

## 4. Step-by-Step End-to-End Walkthrough (With Example APIs)

### Step 1: Travel Initiation (Employee or Info Services Coordinator)
- **What Happens:**
  - *Option A:* The Employee (New Joiner) messages `Info Services Travel AI ✓` on WhatsApp: *"Need BLR to London, Jan 11–15, 2027 for Client AI Workshop."*
  - *Option B:* The **Project Head** opens the Info Services Web Portal and clicks **Initiate Travel for Employee → New Joiner (`EMP-10942`)**.
  - The **Supervisor Orchestrator Agent** creates Trip `#IS-2027-041`, tags Cost Center `ENG-UK-09`, and pulls the employee's grade and profile.
- **Problem Solved:** Eliminates multi-page static forms and supports both self-service and manager/coordinator-initiated travel for new joiners.
- **Example APIs Used:**
  - **WhatsApp Business Cloud API** (`POST /v19.0/{phone_number_id}/messages` & Webhook `/webhooks/whatsapp`) — receives natural-language request and replies with Trip ID.
  - **HRMS / SSO API** (e.g., Darwinbox / Workday / BambooHR `GET /api/v1/employees/EMP-10942`) — fetches department, grade, manager, and cost center.

---

### Step 2: Department Budget Check & 24-Hour Fare-Hold
- **What Happens:**
  - The **Approval & Booking Agents** verify `ENG-UK-09` has budget available and search policy-compliant flights.
  - They find **British Airways Direct (`BLR → LHR`) at ₹68,500** (under the ₹85,000 cap) and place a **24-hour fare-hold** before requesting approval.
- **Problem Solved:** Stops airfare from jumping while waiting for management approval.
- **Example APIs Used:**
  - **Amadeus / Sabre GDS Flight Offers & Hold API** (`POST /v2/shopping/flight-offers` + `POST /v1/booking/flight-orders` with `hold=true`) — locks the ₹68,500 fare for 24 hours.
  - **Internal Budget/ERP API** (e.g., SAP / NetSuite `GET /api/v1/cost-centers/ENG-UK-09/budget`) — verifies remaining department travel budget.

---

### Step 3: Management Approval & 24/7 WhatsApp SLA Escalations
- **What Happens:**
  - **Management Approver** receives a 1-tap WhatsApp Approval Card showing:
    `Employee EMP-10942 (AI Engineer) | BLR→LHR (Jan 11–15) | Est: ₹1,58,000 | Policy Fit: 96% | Fare Hold: 24h | [Approve] [Reject]`
  - **SLA Timer Engine (Temporal / Durable Workflow):**
    - **T+7 Hours:** If pending, sends automated WhatsApp nudge (*"Reminder: Fare hold for London trip #IS-2027-041 expires in 17h."*).
    - **T+24 Hours:** If still pending, auto-escalates to the designated backup approver and alerts the Travel Desk.
  - Management taps **[Approve]**.
- **Problem Solved:** Eliminates buried email approvals and 9-to-5 human follow-up bottlenecks.
- **Example APIs Used:**
  - **WhatsApp Business Interactive Message API** (`POST /v19.0/{phone_number_id}/messages` with `type: "interactive"`, `button_reply` for Approve/Reject).
  - **Workflow Timer / Scheduler** (Temporal / LangGraph Durable Timers) — manages 7h and 24h SLA state transitions.

---

### Step 4: Mandatory 6-Month Post-Return Passport Buffer Check
- **What Happens:**
  - The **Visa & Document Agent** checks the employee's passport in the encrypted HRMS Vault against the trip's **return date (`Jan 15, 2027`) + 6 months (`Jul 15, 2027`)** plus **2+ blank visa pages**.
  - *Failure Path (if expiry was `May 10, 2027`):* Hard-blocks ticket/visa fee payments, sends the employee a WhatsApp alert with a Tatkal renewal link, and alerts the **Project Head** to shift dates or assign a backup engineer.
  - *Passing Path:* Passport expires `Dec 12, 2029` with `4 blank pages` → **PASSED ✓**.
- **Problem Solved:** Prevents last-minute airport denied boardings and wasted non-refundable ticket/visa fees.
- **Example APIs Used:**
  - **HRMS Document Vault API** (`GET /api/v1/vault/EMP-10942/passport`) — retrieves encrypted passport metadata.
  - **Visa & Entry Requirements API** (e.g., Sherpa / IATA Timatic `POST /v1/requirements/entry`) — confirms destination country's exact passport buffer (6 months post-exit) and blank-page rules.

---

### Step 5: Employee Document Upload, AI Clarity Check & HR Finalization (With Disclaimer)
- **What Happens:**
  - Because the employee is a new joiner, the agent messages them on WhatsApp/Portal to upload their **3-Month Bank Statement** and **UK Client Invitation Letter**.
  - **Vision/Document AI Inspection:**
    - Checks **Requirement Match** (correct document type, matching name, valid date range).
    - Checks **Visual Clarity** (blur, glare, low resolution, cropped corners, readable text/MRZ).
    - *Adjustment Loop:* AI flags Page 2 of the Bank Statement as blurry/cropped → Employee re-uploads a crisp PDF → All checks pass.
  - **Finalization for HR:** Compiles `Verified Doc Packet #IS-2027-041` + auto-drafts the **Info Services NOC & Employment Letter** for the **HR Lead's** 1-click e-signature, displaying a mandatory notice:
    > *"⚠️ AI-Generated Verification: May make mistakes. Please review attached documents before giving final approval."*
- **Problem Solved:** Catches unreadable/wrong documents immediately instead of days later at the embassy, while keeping human legal accountability intact.
- **Example APIs Used:**
  - **Gemini Multimodal / Document AI OCR API** (`POST /v1/models/gemini:generateContent` with PDF/image + structured JSON schema for `clarity_score`, `is_cropped`, `expiry_valid`, `adjustment_needed`).
  - **E-Signature API** (e.g., DocuSign / Zoho Sign `POST /v2/envelopes`) — sends auto-drafted NOC letter to the HR Lead.

---

### Step 6: Transit-Visa Safe Booking, Insurance & Bleisure Split
- **What Happens:**
  - **Transit-Visa Filter:** The Booking Agent filters out a cheaper `Via Frankfurt (₹62,000)` flight because an Indian passport without a Schengen/UK visa would require an **Airport Transit Visa**. It confirms the direct `BLR → LHR (₹68,500)` flight.
  - **Hotel & Insurance:** Books **Hilton Canary Wharf** (`0.8 km` from client office, `£165/night`, under `£180` cap) and attaches **Info Services Corporate Travel Insurance**.
  - **Bleisure Split:** The employee adds `Sat–Sun (Jan 16–17)` as a personal weekend. The system splits billing:
    - `Mon–Fri (Info Services Corporate)`: **₹1,42,000**
    - `Sat–Sun Hotel + Personal Insurance Add-on (Employee's Personal Card)`: **₹28,000**
- **Problem Solved:** Prevents transit-visa denied boardings and eliminates accounting friction when employees extend trips for personal days.
- **Example APIs Used:**
  - **Sherpa / Timatic Transit API** (`POST /v1/requirements/transit`) — validates every layover airport against passport + held visas.
  - **Amadeus Flight & Hotel Booking APIs** (`POST /v1/booking/flight-orders`, `POST /v1/booking/hotel-bookings`).
  - **Corporate Insurance API** (e.g., Allianz / Chubb / ICICI Lombard `POST /v1/policies/quote-and-issue`).
  - **Payment Gateway API** (e.g., Stripe / Razorpay `POST /v1/payment_intents`) — collects personal bleisure split from employee card.

---

### Step 7: Financial Confirmation, Forex Calculation & Post-Issuance Controls
- **What Happens:**
  - **Finance Head** reviews/confirms the personalized allowance:
    $$\text{Total Allowance} = (\text{£90/day} \times 5\text{ days}) + \text{£50 Transit} = \text{£500}$$
  - **Disbursement (85/15 Split):**
    - **£425 (85%)** loaded onto the **Info Services Corporate Forex Card**
    - **£75 (15%)** scheduled for **Emergency Cash** pickup at the airport counter 48h prior
  - **Post-Currency Measures:**
    - **Time-Bound Window:** Card activates **Jan 10, 12:00 PM (`T-12h`)** and auto-locks **Jan 16, 11:00 PM (`T+24h`)**.
    - **MCC Controls:** Allows transit, dining, and client meals; blocks luxury retail and gambling.
    - **Real-Time WhatsApp Receipt Capture:** On a `£42` Heathrow Express swipe, WhatsApp pings the employee to snap the receipt; OCR reconciles it instantly.
    - **Unused Forex Sweep:** Remaining **£38** is automatically swept back to Info Services Treasury within 48h of return.
- **Problem Solved:** Eliminates guesswork on currency amounts, prevents post-trip card misuse, and achieves 100% receipt & forex reconciliation.
- **Example APIs Used:**
  - **Corporate Forex / Card Issuing API** (e.g., Nium / Wise Business / Stripe Issuing / RazorpayX `POST /v1/cards/{id}/load`, `PATCH /v1/cards/{id}/controls` for `active_from`, `active_until`, `blocked_mccs`).
  - **Card Transaction Webhook** (`POST /webhooks/card-transaction`) — triggers instant WhatsApp receipt prompt on each swipe.
  - **ERP / Expense API** (e.g., SAP Concur / Zoho Expense `POST /api/v1/expenses`) — posts OCR-matched receipts and triggers unused balance sweep.

---

### Step 8: 24/7 Midnight Disruption Recovery
- **What Happens:**
  - At **11:30 PM GMT** in London, return flight `BA-119` is cancelled.
  - The **24/7 Disruption Agent** receives the airline webhook and in parallel:
    1. Places a hold on the **7:15 AM** next-morning flight.
    2. Extends the **Hilton Canary Wharf** reservation by **+1 night**.
    3. Extends the **Info Services Forex Card** lock window by **+24 hours**.
  - Sends the employee one WhatsApp message: *"Your flight was cancelled. Tap [Confirm] to lock your 7:15 AM flight, extra hotel night, and extended card."*
- **Problem Solved:** Eliminates midnight travel emergencies when human travel desks are closed.
- **Example APIs Used:**
  - **Airline / GDS Disruption Webhook** (e.g., FlightAware / Cirium / Amadeus `POST /webhooks/flight-status`).
  - **GDS Rebooking + Hotel Extension + Card Window Update APIs** (automated parallel calls).

---

## 5. Summary API Catalog

| Layer / Feature | Example Providers / APIs | Purpose in Info Services Platform |
| :--- | :--- | :--- |
| **Omnichannel Bot** | **WhatsApp Business Cloud API**, Slack/Teams API | 24/7 employee requests, 1-tap approvals, 7h/24h nudges, receipt snaps |
| **Employee & Vault** | **Workday / Darwinbox / Zoho People API** | Department/grade lookup, encrypted passport & visa vault |
| **Flights & Hotels** | **Amadeus / Sabre / Travelport GDS APIs** | Search, 24h fare-hold, booking, midnight disruption rebooking |
| **Visa & Transit** | **Sherpa / IATA Timatic API** | 6-month post-return passport rules, embassy checklists, transit-visa filter |
| **Document AI** | **Gemini Multimodal / Google Document AI** | Blur/glare/crop checks, expiry validation, OCR receipt matching |
| **E-Signature** | **DocuSign / Zoho Sign API** | 1-click HR sign-off on NOC & invitation letters |
| **Insurance & Pay** | **Allianz / ICICI Lombard API**, **Stripe / Razorpay** | Corporate travel insurance + personal bleisure split payments |
| **Forex & Cards** | **Nium / Wise Business / Stripe Issuing API** | Card loads, `T-12h` to `T+24h` time locks, MCC blocks, transaction webhooks |
| **Workflow Engine** | **Temporal / LangGraph** | Durable state machine for 7h/24h SLA timers & multi-agent orchestration |

---

## 6. Bounded Autonomy & 16-Week Rollout Summary
- **Bounded Autonomy:** AI automates **7h/24h nudges, 24h fare-holds, 6-month passport math, document clarity checks, transit-visa filtering, receipt OCR, and midnight holds**. Humans retain final accountability for **out-of-policy overrides (Management Approver), legal document review (HR Lead with mandatory AI disclaimer), embassy biometrics, and regulated bank settlement (Finance Head)**.
- **16-Week Rollout:**
  - **Weeks 1–4:** Department Multi-Tenancy + Orchestrator + WhatsApp 7h/24h Approvals
  - **Weeks 5–8:** HRMS Vault + 6m Passport Guardrail + Vision AI Doc Check + GDS Fare-Holds/Transit Filter
  - **Weeks 9–12:** Personalized Forex + `T-12h`/`T+24h` Card Controls + Bleisure Split + WhatsApp Receipts
  - **Weeks 13–16:** 24/7 Disruption Recovery + Executive ROI & Compliance Dashboards
