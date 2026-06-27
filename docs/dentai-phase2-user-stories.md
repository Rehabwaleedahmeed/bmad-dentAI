# DentAI Phase 2 User Stories

## Overview
This document captures user stories derived from the DentAI Phase 2 pitch deck and the accompanying PRD. The stories are grouped by capability and reflect the product’s primary goals: reducing no-shows, recovering cancelled appointments, improving procedure profitability, automating patient engagement, and strengthening inventory intelligence.

## Stories

### 1. Predictive Scheduling & No-Show Management

- **Story 1.1:** As a clinic manager, I want DentAI to score appointments by no-show risk so I can focus outreach on the patients most likely to miss their visit.
  - Acceptance: High-risk appointments are visible in the schedule, and risk percentages are displayed for each appointment.

- **Story 1.2:** As a receptionist, I want to receive alerts for appointments classified as high-risk so I can prioritize reminders and reduce missed chair time.
  - Acceptance: Alert notifications appear in the dashboard for appointments exceeding the configured risk threshold.

- **Story 1.3:** As a clinic owner, I want DentAI to automatically send WhatsApp reminders to high-risk patients so I can reduce the manual work of calling every patient.
  - Acceptance: Reminder messages are sent automatically for high-risk appointments and engagement events are logged.

### 2. Appointment Recovery & Waitlist Outreach

- **Story 2.1:** As a clinic manager, I want DentAI to identify waitlist patients who match a cancelled appointment so I can fill the slot quickly.
  - Acceptance: The system recommends waitlisted patients with matching treatment needs when a cancellation occurs.

- **Story 2.2:** As a receptionist, I want DentAI to send automated outreach to waitlisted patients after a cancellation so I can recover revenue without manual follow-up.
  - Acceptance: Selected waitlist patients receive WhatsApp messages offering the available slot, and responses are recorded.

- **Story 2.3:** As a clinic manager, I want to see the status of outreach campaigns so I can know whether a recovered appointment is confirmed or still pending.
  - Acceptance: Campaign status is displayed in the waitlist management interface.

### 3. Smart Financials & Procedure Profitability

- **Story 3.1:** As a dentist, I want to see profitability by procedure category so I can understand which cases are truly profitable.
  - Acceptance: The dashboard shows revenue, cost, and margin for each procedure type.

- **Story 3.2:** As a clinic owner, I want DentAI to break down procedure costs into materials, consumables, and staff time so I can identify the drivers of low margins.
  - Acceptance: Users can inspect cost components for each procedure and compare them side by side.

- **Story 3.3:** As a business owner, I want alerts when procedure margins drop below a threshold so I can act before losses widen.
  - Acceptance: Margin erosion alerts appear in the financial dashboard with the primary cause.

### 4. Clinic Health Reporting

- **Story 4.1:** As a clinic owner, I want DentAI to generate monthly health reports so I can review revenue performance and operational risks without manually compiling data.
  - Acceptance: The system produces a monthly summary comparing projected vs. actual revenue and highlights key issues.

- **Story 4.2:** As a manager, I want the report to show revenue recovered through appointment recovery and reduced no-shows so I can quantify DentAI’s impact.
  - Acceptance: Recovered revenue metrics are included in the report.

- **Story 4.3:** As a clinic owner, I want to receive reports by email or access them in the dashboard so I can review them in my preferred workflow.
  - Acceptance: Reports are available via dashboard and export/email options.

### 5. Inventory Intelligence

- **Story 5.1:** As a supply manager, I want DentAI to monitor inventory levels and alert me when stock is low so I can reorder before a stockout.
  - Acceptance: Low-stock alerts trigger when inventory falls below configured safety levels.

- **Story 5.2:** As a clinic manager, I want DentAI to flag expiring materials so I can use them before they become waste.
  - Acceptance: Expiration alerts are generated within the configured lead time.

- **Story 5.3:** As a finance lead, I want inventory usage tied to procedures so I can see which treatments consume the most materials.
  - Acceptance: Usage reports show materials consumed by procedure category.

### 6. AI Reasoning and Patient Communication

- **Story 6.1:** As a receptionist, I want DentAI to generate patient-friendly treatment summaries so I can explain procedures clearly without writing each message from scratch.
  - Acceptance: The system generates editable summaries in Arabic and English.

- **Story 6.2:** As clinic staff, I want DentAI to suggest answers to common patient questions so I can respond quickly and consistently.
  - Acceptance: Suggested FAQ responses are available in the dashboard and labeled as AI-generated.

## Epics

- **Epic A: Predictive scheduling and appointment recovery**
  - Stories 1.1, 1.2, 1.3, 2.1, 2.2, 2.3

- **Epic B: Procedure profitability and financial visibility**
  - Stories 3.1, 3.2, 3.3

- **Epic C: Clinic health reporting**
  - Stories 4.1, 4.2, 4.3

- **Epic D: Inventory intelligence**
  - Stories 5.1, 5.2, 5.3

- **Epic E: LLM-assisted patient communication**
  - Stories 6.1, 6.2

## Notes
- These stories are derived directly from the pitch deck’s core problem, solution, and AI strategy.
- Further refinement should be completed after confirming integration details for appointment sources, WhatsApp messaging, and inventory cost data.
