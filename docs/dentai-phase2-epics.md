# DentAI Phase 2 Epics

## Overview
This document defines the high-level epics for DentAI Phase 2, organized around the product’s core capabilities from the pitch deck: predictive scheduling, revenue recovery, financial visibility, inventory intelligence, reporting, and AI-assisted communication.

## Epics

### Epic 1: Predictive Scheduling and No-Show Management
**Goal:** Reduce missed appointments and improve chair-time utilization by identifying high-risk bookings and triggering targeted engagement.

- **Story 1.1:** As a clinic manager, I want DentAI to score appointments by no-show risk so I can focus outreach on the patients most likely to miss their visit.
- **Story 1.2:** As a receptionist, I want to receive alerts for appointments classified as high-risk so I can prioritize reminders and reduce missed chair time.
- **Story 1.3:** As a clinic owner, I want DentAI to automatically send WhatsApp reminders to high-risk patients so I can reduce the manual work of calling every patient.

### Epic 2: Appointment Recovery and Waitlist Outreach
**Goal:** Recover revenue from cancellations by autonomously matching cancelled slots to waitlisted patients and automating outreach.

- **Story 2.1:** As a clinic manager, I want DentAI to identify waitlist patients who match a cancelled appointment so I can fill the slot quickly.
- **Story 2.2:** As a receptionist, I want DentAI to send automated outreach to waitlisted patients after a cancellation so I can recover revenue without manual follow-up.
- **Story 2.3:** As a clinic manager, I want to see the status of outreach campaigns so I can know whether a recovered appointment is confirmed or still pending.

### Epic 3: Procedure Profitability and Financial Visibility
**Goal:** Deliver real-time cost analysis so clinic owners can understand profitability at the procedure level and take action on margin erosion.

- **Story 3.1:** As a dentist, I want to see profitability by procedure category so I can understand which cases are truly profitable.
- **Story 3.2:** As a clinic owner, I want DentAI to break down procedure costs into materials, consumables, and staff time so I can identify the drivers of low margins.
- **Story 3.3:** As a business owner, I want alerts when procedure margins drop below a threshold so I can act before losses widen.

### Epic 4: Inventory Intelligence
**Goal:** Prevent stockouts and waste by monitoring inventory levels, tracking expirations, and tying material consumption to procedures.

- **Story 4.1:** As a supply manager, I want DentAI to monitor inventory levels and alert me when stock is low so I can reorder before a stockout.
- **Story 4.2:** As a clinic manager, I want DentAI to flag expiring materials so I can use them before they become waste.
- **Story 4.3:** As a finance lead, I want inventory usage tied to procedures so I can see which treatments consume the most materials.

### Epic 5: Clinic Health Reporting
**Goal:** Provide clinic owners and managers with actionable reports that compare projected vs. actual performance and highlight operational risks.

- **Story 5.1:** As a clinic owner, I want DentAI to generate monthly health reports so I can review revenue performance and operational risks without manually compiling data.
- **Story 5.2:** As a manager, I want the report to show revenue recovered through appointment recovery and reduced no-shows so I can quantify DentAI’s impact.
- **Story 5.3:** As a clinic owner, I want to receive reports by email or access them in the dashboard so I can review them in my preferred workflow.

### Epic 6: LLM-Assisted Patient Communication
**Goal:** Improve patient communication quality by generating treatment summaries and suggested FAQ responses in Arabic and English.

- **Story 6.1:** As a receptionist, I want DentAI to generate patient-friendly treatment summaries so I can explain procedures clearly without writing each message from scratch.
- **Story 6.2:** As clinic staff, I want DentAI to suggest answers to common patient questions so I can respond quickly and consistently.

## Notes
- These epics are derived from the pitch deck’s core problem, solution, and AI strategy.
- Each epic can be decomposed further into implementation-level stories and tasks once integration, messaging, and data sources are validated.
