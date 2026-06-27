# DentAI Phase 2 Sprint Plan

## Overview
This sprint plan sequences the DentAI Phase 2 work into focused increments from infrastructure and core scheduling through outreach automation, profitability analytics, inventory intelligence, and reporting. It is designed to deliver a usable MVP quickly while preserving the ability to iterate on integration and AI value.

## Sprint Cadence and Assumptions
- Sprint length: 2 weeks
- Team: assumed 3-5 engineers plus product/designer support
- Goal: deliver a minimal working clinic operating system with early validation on appointment risk, recovery, and financial visibility
- Implementation assumption: single-clinic deployment in MVP, with integration adapters for appointment and inventory data sources

## Sprint 0: Foundation and Platform Setup
**Goal:** Establish the architecture, infrastructure, and data model needed for DentAI Phase 2.

### Outcomes
- Project repository scaffolding for backend, frontend, and data storage
- FastAPI backend and React/Tailwind frontend boilerplate
- PostgreSQL schema for appointments, patients, procedures, inventory, and engagement logs
- Vector store integration plan with a prototype RAG pipeline
- Authentication and RBAC scaffolding
- Secure API gateway and environment configuration for secrets

### Primary work items
- Setup backend project and API patterns
- Define relational data model for clinic operations
- Create frontend skeleton and auth flows
- Build basic integration points for external data ingest
- Document security and compliance guardrails

## Sprint 1: Predictive Scheduling and No-Show Management
**Goal:** Deliver appointment risk scoring and make high-risk bookings visible to clinic staff.

### Outcomes
- Appointment import/sync pipeline working for test data
- No-show risk model scoring upcoming appointments
- Schedule view showing risk scores and filters for high-risk bookings
- Dashboard alerts for flagged appointments
- Basic reminder workflow placeholder for high-risk appointments

### Epics and stories
- Epic 1: Predictive Scheduling and No-Show Management
  - Story 1.1: Appointment no-show risk scoring
  - Story 1.2: High-risk appointment alerts
  - Story 1.3: High-risk WhatsApp reminder automation (POC)

### Acceptance criteria
- Risk % is computed and stored for each appointment
- Staff can view and sort appointments by risk
- The system flags and surfaces high-risk items in the dashboard
- Reminder messages can be sent through the messaging integration layer

## Sprint 2: Appointment Recovery and Waitlist Outreach
**Goal:** Close the gap from cancellations to recovered appointments using waitlist matching and automated outreach.

### Outcomes
- Cancellation detection and waitlist matching engine
- Waitlist management interface with matching score
- Automated outreach workflow to WhatsApp for available slots
- Campaign status tracking for outreach responses
- Manual approval flow for recovery outreach in MVP

### Epics and stories
- Epic 2: Appointment Recovery and Waitlist Outreach
  - Story 2.1: Waitlist match for cancelled slots
  - Story 2.2: Automated waitlist outreach
  - Story 2.3: Outreach campaign status view

### Acceptance criteria
- Cancelled appointments trigger candidate selection from waitlist
- Staff can review and approve outreach before execution
- WhatsApp messages are sent and responses are recorded
- Outreach status is visible in the UI

## Sprint 3: Procedure Profitability and Inventory Intelligence
**Goal:** Add granular financial visibility and inventory alerts so clinics understand procedure margins and material risk.

### Outcomes
- Procedure profitability dashboard with cost and revenue breakdowns
- Material/consumable usage tied to procedures
- Low-stock and expiration alerting for inventory items
- Procurement alert generation for low or expiring inventory

### Epics and stories
- Epic 3: Procedure Profitability and Financial Visibility
  - Story 3.1: Profitability by procedure category
  - Story 3.2: Procedure cost breakdown
  - Story 3.3: Margin erosion alerts
- Epic 4: Inventory Intelligence
  - Story 4.1: Inventory level monitoring
  - Story 4.2: Expiration alerts for materials
  - Story 4.3: Inventory usage by procedure

### Acceptance criteria
- Profitability metrics are displayed per procedure type
- Inventory is tracked with safety thresholds and expiry windows
- Alerts are generated for low stock and near-expiration items
- Reports link procedure usage to inventory consumption

## Sprint 4: Reporting, AI Communication, and Polish
**Goal:** Complete the MVP by delivering clinic health reporting, AI-generated communication, and product polish.

### Outcomes
- Monthly clinic health report generation and export/email workflow
- Recovered revenue and no-show impact metrics in reports
- AI-assisted treatment summaries and FAQ suggestions
- UI polish, bug fixes, and end-to-end validation

### Epics and stories
- Epic 5: Clinic Health Reporting
  - Story 5.1: Monthly health report generation
  - Story 5.2: Recovered revenue reporting
  - Story 5.3: Dashboard/email delivery of reports
- Epic 6: LLM-Assisted Patient Communication
  - Story 6.1: Patient-friendly treatment summaries
  - Story 6.2: Suggested patient FAQ responses

### Acceptance criteria
- Clinic health reports capture projected vs. actual revenue and recovery impact
- Reports are accessible from the dashboard and exportable
- AI-generated summaries are editable and available in Arabic and English
- FAQ suggestions are accessible to staff and labeled as AI-generated

## Stretch / Future Sprints
- Multi-channel messaging beyond WhatsApp
- Direct PMS integrations for popular dental systems
- Multi-location / multi-clinic tenant support
- Advanced autonomous agent booking without staff review
- HIPAA certification and formal compliance program

## Dependencies and Risks
- WhatsApp provider availability and integration readiness
- Data source consistency for appointment, procedure, and inventory data
- Patient consent and privacy requirements for messaging
- Accuracy of cost attribution for profitability analytics
- LLM prompt safety and exposure of protected health information

## Sprint Tracking
- Use the epic IDs and story IDs from the existing planning artifacts
- Mark epics as `in-progress` when the first story begins
- Keep stories in `backlog` until ready for development
- Review sprint progress at the end of each sprint and refine next sprint scope

## Recommended Initial Priorities
1. Sprint 0 infrastructure and data model
2. Sprint 1 predictive scheduling and risk visibility
3. Sprint 2 recovery automation and messaging
4. Sprint 3 profitability and inventory intelligence
5. Sprint 4 reporting, AI communication, and polish
