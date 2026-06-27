---
title: DentAI Phase 2: Full Clinic Operating System
created: 2026-06-17
updated: 2026-06-17
---

# PRD: DentAI Phase 2: Full Clinic Operating System
*Working title — confirm.*

## 0. Document Purpose
This PRD is for the DentAI product team, stakeholders, and implementation owners who will design, build, and launch the AI-enabled dental clinic operating system. It captures the product vision, target users, key journeys, glossary, feature requirements, MVP scope, success metrics, open questions, and assumptions based on the pitch deck for DentAI Phase 2.

## 1. Vision
DentAI Phase 2 transforms independent dental clinics from reactive practices into data-driven, intelligent operations. It blends predictive analytics, financial transparency, and automation to reduce revenue leakage caused by no-shows, maximize chair time, and surface true profitability by procedure.

For clinic owners and managers, DentAI converts appointment, billing, and inventory data into proactive actions: predicting patient attendance, filling cancellation slots with waitlisted patients, highlighting profit and loss at the procedure level, and automating engagement through WhatsApp. The result is a more efficient clinic with fewer wasted hours, fewer emergency supply costs, and clearer financial decisions.

## 2. Target User
DentAI Phase 2 is built for small-to-medium dental clinic operators who need clinical efficiency and financial clarity.

### 2.1 Jobs To Be Done
- Reduce no-shows and recover revenue from empty appointment slots.
- Understand which procedures and materials are truly profitable.
- Automate patient reminders and waitlist outreach without manual work.
- Detect low or expiring inventory before it causes emergency restocking.
- Generate actionable clinic health reports that compare actual to projected revenue.

### 2.2 Non-Users (v1)
- Enterprise dental chains requiring deep EMR/EHR integration and regulatory compliance beyond MVP.
- Clinics that only want standalone bookkeeping without appointment or inventory automation.
- Providers needing advanced diagnostic imaging or treatment planning outside administrative intelligence.

### 2.3 Key User Journeys
- **UJ-1. Clinic manager recovers a cancelled appointment within minutes.**
  - Persona + context: A busy clinic manager has one last opening from a cancellation and needs to fill it quickly.
  - Entry state: authenticated into the DentAI dashboard, viewing today’s schedule.
  - Path: the manager views the cancellation alert; DentAI recommends waitlisted patients with matching needs; the manager approves an automated WhatsApp outreach; DentAI sends the message and updates the schedule if a patient accepts.
  - Climax: a patient confirms the slot and the system logs the reschedule.
  - Resolution: the manager sees the filled appointment and chair-time recovery percentage improve.

- **UJ-2. Dentist reviews true procedure profitability before ordering supplies.**
  - Persona + context: A dentist reviews last month’s cases to understand whether implants or endodontics are the clinic’s strongest profit drivers.
  - Entry state: on the DentAI financial dashboard, looking at procedure performance.
  - Path: the user selects a procedure category; DentAI shows revenue, costs, material usage, and profit margin; the user compares procedures and identifies a margin gap due to material costs.
  - Climax: the dentist decides to negotiate material pricing or adjust case mix.
  - Resolution: the clinic has a prioritized action list for improving profit performance.

- **UJ-3. Receptionist uses WhatsApp automation to reduce no-show risk.**
  - Persona + context: Reception staff need a reliable reminder system for patients with scheduled appointments.
  - Entry state: incoming appointment schedule data flows into DentAI.
  - Path: DentAI scores appointments for no-show risk; it triggers personalized WhatsApp reminder sequences for high-risk patients; engagement status is logged.
  - Climax: patients acknowledge reminders or confirm attendance via message.
  - Resolution: the receptionist spends less time calling patients and receives a lower predicted no-show rate.

- **UJ-4. Clinic owner checks clinic health in one weekly report.**
  - Persona + context: The owner wants a single view of clinic performance without assembling spreadsheets.
  - Entry state: owner opens the monthly report email or dashboard summary.
  - Path: DentAI compiles projected vs. actual revenue, no-show impact, inventory risks, and procedure profitability; it highlights the top operational risks.
  - Climax: the owner reads the top three recommendations and understands the clinic’s health.
  - Resolution: the owner schedules a follow-up with staff to act on the recommendations.

## 3. Glossary
- **Appointment** — A scheduled patient visit to the clinic, including date/time, provider, procedure type, and status.
- **No-Show Risk** — A predicted probability that a patient will miss a scheduled appointment.
- **Chair Time** — The actual clinical time a treatment chair is occupied by a patient.
- **Procedure Profitability** — Revenue minus direct material and labor cost for a specific procedure type.
- **Waitlist** — A list of patients who can be contacted when an appointment becomes available.
- **Automated Engagement** — Scheduled and triggered communication sent to patients through WhatsApp or similar channels.
- **AI Receptionist** — The system component that uses LLM reasoning to generate patient-friendly treatment explanations and manage basic patient interactions.
- **Recovery Agent** — The autonomous agent that identifies cancellation recovery opportunities and contacts waitlist patients.
- **Supply Agent** — The autonomous agent that detects low inventory or expirations and generates procurement alerts.
- **Finance Agent** — The autonomous agent that creates clinic health and revenue comparison reports.
- **Vector Database** — A knowledge store for embedding patient history, clinic performance, and inventory context used in RAG queries.
- **RAG** — Retrieval-Augmented Generation, the pattern of combining vector search with LLM output for context-aware insight.
- **LLM** — Large Language Model, e.g. GPT-4o / GPT-3.5, used for reasoning and natural language generation.

## 4. Features

### 4.1 Predictive Scheduling and No-Show Scoring
**Description:** DentAI uses historical appointment data and patient behavior signals to score every upcoming appointment for no-show risk. The system surfaces high-risk appointments on the dashboard and enables automated engagement to reduce cancellations and missed chair time. Realizes UJ-1, UJ-3.

**Functional Requirements:**

#### FR-1: No-show risk scoring
- The system calculates a no-show probability for each scheduled appointment at least 24 hours before the appointment.
- Consequences:
  - The dashboard presents no-show risk as a percentage for each appointment.
  - The system flags appointments above a configurable risk threshold.
- Out of Scope:
  - Clinical diagnosis or medical outcome prediction.

#### FR-2: High-risk appointment notifications
- Clinic staff are notified when an appointment is classified as high-risk.
- Consequences:
  - A high-risk alert appears on the schedule view.
  - The owner can filter or sort appointments by risk score.

#### FR-3: Appointment risk-driven engagement trigger
- The system can trigger WhatsApp reminder sequences automatically for appointments with high no-show risk.
- Consequences:
  - Automated reminders are sent without requiring manual intervention.
  - Engagement history is recorded against the appointment.

**Feature-specific NFRs:**
- Prediction latency must be under 2 seconds per appointment in dashboard load scenarios.
- Risk scoring must be rerun when appointment data changes.

### 4.2 Smart Financials and Procedure Profitability
**Description:** DentAI surfaces granular profitability by procedure type and case, showing real-time cost-per-procedure analytics. This helps clinic owners compare revenue versus material and labor costs and identify loss-making workflows. Realizes UJ-2.

**Functional Requirements:**

#### FR-4: Procedure profitability dashboard
- The system shows revenue, direct costs, and margin for each procedure category.
- Consequences:
  - The dashboard displays a ranked list of procedures by profitability.
  - Users can compare profitability trends over time.

#### FR-5: Cost and revenue breakdown per procedure
- The system associates inventory usage and procedure charges to calculate true cost-per-procedure.
- Consequences:
  - Users can inspect a procedure’s revenue, materials cost, and estimated profit.
  - Reports show the contribution of materials, consumables, and staff time.

#### FR-6: Profitability alerts for margin erosion
- The system generates alerts if a procedure’s margin drops below a configured threshold.
- Consequences:
  - An alert appears in the financial dashboard.
  - The alert includes the primary driver (e.g., material cost rise, price discount).

**Feature-specific NFRs:**
- Financial calculations must be accurate to the clinic’s configured currency and cost model.

### 4.3 Automated Patient Engagement
**Description:** DentAI sends personalized WhatsApp reminders and waitlist outreach sequences to patients based on appointment status, no-show risk, and cancellations. It also logs engagement events in the clinic’s appointment history. Realizes UJ-1, UJ-3.

**Functional Requirements:**

#### FR-7: WhatsApp reminder sequences
- The system sends scheduled WhatsApp reminders for upcoming appointments, prioritized by risk score.
- Consequences:
  - Reminder messages are personalized with patient name, appointment details, and clinic instructions.
  - The system logs delivery and response status.

#### FR-8: Cancellation recovery outreach
- When an appointment is canceled, the system identifies waitlisted patients with matching treatment needs and sends outreach messages.
- Consequences:
  - Waitlisted patients receive a message offering the available slot.
  - If a patient accepts, the appointment is booked automatically or flagged for manual confirmation.

#### FR-9: Waitlist management interface
- The system provides a view of waitlisted patients and their treatment preferences.
- Consequences:
  - Clinic staff can approve or modify automated outreach campaigns.
  - Patients are prioritized by match quality and availability.

**Notes:**
- [ASSUMPTION: WhatsApp integration requires an external API or official messaging gateway.] 

### 4.4 Clinic Health Reporting
**Description:** DentAI generates operational reports comparing projected and actual revenue, no-show impact, inventory risk, and procedure performance. Reports are delivered to clinic owners as dashboards and periodic summaries. Realizes UJ-4.

**Functional Requirements:**

#### FR-10: Monthly clinic health report
- The system generates a monthly report summarizing revenue performance, appointment recovery, profitability, and inventory risk.
- Consequences:
  - Reports compare projected revenue to actual revenue.
  - Reports identify the clinic’s top operational risks and improvement opportunities.

#### FR-11: Revenue recovery calculation
- The system estimates revenue recovered through appointment recovery and no-show reduction.
- Consequences:
  - The report includes a metric for recovered chair time or recovered revenue.
  - Users can view the contribution of automated outreach.

#### FR-12: Report delivery channels
- Reports are available in the dashboard and can be emailed or exported.
- Consequences:
  - Owners can choose report frequency and delivery format.
  - Reports are archived for historical comparison.

### 4.5 Inventory Intelligence
**Description:** DentAI monitors inventory levels and expiration dates, links usage to procedures, and alerts the clinic before critical stockouts or waste occurs. Realizes UJ-2.

**Functional Requirements:**

#### FR-13: Inventory level monitoring
- The system tracks current stock and expiration dates for critical dental materials.
- Consequences:
  - Low-stock alerts trigger when inventory falls below the defined safety level.
  - Expiration alerts trigger within a configurable window before expiry.

#### FR-14: Inventory usage tied to procedures
- The system associates material consumption with completed procedures.
- Consequences:
  - Inventory reports show usage by procedure category.
  - Managers can see which procedures consume the most materials.

#### FR-15: Procurement alert generation
- The system generates procurement reports when stock is low or expiring.
- Consequences:
  - Reports include suggested reorder quantities and supplier notes.
  - Alerts are visible in the dashboard and optionally emailed.

### 4.6 AI Reasoning and Patient Communication
**Description:** DentAI uses LLM-based reasoning to generate patient-friendly treatment summaries and support basic receptionist tasks in Arabic and English. This feature enhances the clinic’s ability to communicate treatment plans and answer common questions. Realizes UJ-2, UJ-3.

**Functional Requirements:**

#### FR-16: Treatment plan summary generation
- The system generates a plain-language summary of a proposed procedure for patient communication.
- Consequences:
  - Summaries are available in both Arabic and English.
  - The user can review and edit the generated text before sending.

#### FR-17: Patient FAQ assistance
- The system can produce suggested answers to common patient questions related to appointments and procedures.
- Consequences:
  - The dashboard supplies suggested text for receptionist use.
  - Suggested answers are labeled as AI-generated.

**Out of Scope:**
- Full conversational AI receptionist that completes clinical triage autonomously.

**Feature-specific NFRs:**
- All AI-generated content must be tagged to indicate it is machine-generated.
- Sensitive patient data must never be exposed in generated text outside the clinic’s secure environment.

## 5. Non-Goals (Explicit)
- DentAI v1 will not become a full electronic health record (EHR) or patient clinical record system.
- DentAI v1 will not handle insurance claims adjudication.
- DentAI v1 will not perform medical diagnosis or radiographic imaging analysis.
- DentAI v1 will not provide a fully autonomous conversational receptionist capable of clinical triage.
- DentAI v1 will not certify HIPAA compliance; it will aim to support secure handling practices but not provide legal certification.
- DentAI v1 will not integrate with every possible dental practice management system.

## 6. MVP Scope

### 6.1 In Scope
- Predictive appointment no-show scoring and high-risk alerts.
- Automated WhatsApp reminders for high-risk appointments.
- Cancellation recovery outreach to waitlisted patients.
- Procedure-level profitability analytics and cost breakdown.
- Monthly clinic health reporting with project vs. actual revenue comparisons.
- Inventory monitoring with low-stock and expiration alerts.
- Basic AI-generated treatment summaries and patient FAQ suggestions.

### 6.2 Out of Scope for MVP
- Deep EMR/EHR integration and clinical diagnosis workflows.
- Full HIPAA certification or managed compliance program.
- Multi-channel messaging beyond WhatsApp in v1.
- Advanced autonomous agents that book appointments without staff review.
- A fully conversational Arabic/English receptionist that handles complex triage.
- Support for multiple clinic locations in v1.

## 7. Success Metrics

**Primary**
- **SM-1:** Appointment recovery rate — increase percentage of cancelled slots filled through recovery outreach by 20% within the first three months. Validates FR-8, FR-10.
- **SM-2:** No-show reduction impact — reduce high-risk appointment no-show rate by 15% via automated reminders. Validates FR-1, FR-7.
- **SM-3:** Profitability visibility adoption — at least 80% of clinic users view procedure profitability data in the first month. Validates FR-4, FR-5.
- **SM-4:** Inventory alert responsiveness — detect and alert on at least 90% of low-stock events before a stockout occurs. Validates FR-13, FR-15.

**Secondary**
- **SM-5:** Report engagement — clinic owners open or download at least one clinic health report per month. Validates FR-10.
- **SM-6:** AI-generated communication usage — at least 50% of eligible treatment cases use the generated treatment summary. Validates FR-16.

**Counter-metrics**
- **SM-C1:** Reminder fatigue — track patient opt-outs from WhatsApp reminders and keep opt-out rate below 5%.
- **SM-C2:** False positive alerts — keep inventory and profitability alert false-positive rate below 10%.

## 8. Open Questions
1. Which practice management systems or appointment sources are target integrations for v1? (manual upload, PMS API, calendar sync)
2. What is the exact WhatsApp messaging provider or API to be used for automated patient outreach?
3. How will the system ingest and store procedure cost data and inventory usage details from the clinic?
4. Will patient consent for automated WhatsApp messages be captured, and how is it stored?
5. What data residency or encryption requirements does the clinic expect for patient and financial records?
6. Which languages and dialects should the AI Receptionist support beyond standard Arabic and English?
7. What level of audit logging is required for patient communications and AI-generated recommendations?

## 9. Assumptions Index
- [ASSUMPTION: DentAI will use WhatsApp as the primary patient engagement channel.] (from §4.3)
- [ASSUMPTION: Inventory costs can be associated to procedures at the clinic level for profitability calculations.] (from §4.2)
- [ASSUMPTION: Clinic staff will review and approve recovery outreach before final booking in MVP.] (from §4.3)
- [ASSUMPTION: AI-generated content is limited to summaries and FAQ assistance in v1, not full autonomous triage.] (from §4.6)
- [ASSUMPTION: The first release targets single-location independent clinics rather than multi-branch deployments.] (from §6.2)
