# DentAI Phase 2 Architecture

## Overview
This architecture document describes the system design for DentAI Phase 2: a dental clinic operating system that combines predictive scheduling, financial analytics, inventory intelligence, and AI-enabled patient engagement. It defines the system components, data flows, integration points, security controls, and non-functional requirements for the MVP.

## Architecture Goals
- Enable reliable predictive appointment risk scoring and recovery workflows.
- Support real-time procedure profitability and inventory intelligence.
- Deliver AI-assisted patient communication in Arabic and English.
- Minimize manual work for clinic staff while preserving control over patient interactions.
- Protect sensitive patient, clinical, and financial data with strong security and compliance controls.

## System Context
DentAI Phase 2 is a cloud-hosted SaaS-style system accessed by dental clinic staff through a web dashboard. It integrates with clinic appointment and procedure data sources and external messaging gateways to automate reminders and waitlist outreach.

### Primary actors
- Clinic manager / owner
- Receptionist / support staff
- Dentist / clinical staff
- DentAI system (automated agents and analytics)

### External systems
- Practice management system (PMS) or appointment source
- WhatsApp messaging provider / API gateway
- OpenAI or equivalent LLM provider
- Vector database service (Pinecone / Chroma / similar)
- Relational database service (PostgreSQL)

## Architecture Components

### 1. Frontend
- React web application with Tailwind CSS for dashboard UI.
- Authenticated staff access to schedules, alerts, financial dashboards, reports, and communication workflows.
- Interfaces:
  - Schedule view with appointment risk and recovery actions.
  - Profitability dashboard by procedure.
  - Inventory dashboard and alerts.
  - Health report center.
  - AI content editor for treatment summaries and FAQ suggestions.

### 2. Backend API
- Python-based API service (FastAPI recommended).
- Exposes secure REST or GraphQL endpoints for frontend and integration services.
- Handles authentication, authorization, data ingestion, analytics orchestration, and agent workflows.
- Responsible for request validation, business rules, and persistence.

### 3. Data Storage
- PostgreSQL for structured clinic data:
  - Appointments, patients, providers, procedures, inventory, financial transactions, engagement logs.
- Vector database for RAG context:
  - Patient histories, procedure logs, financial summaries, inventory context.
- Optional cache layer (Redis) for fast lookup of risk scores, alert state, and session data.

### 4. AI Services
- LLM service (OpenAI GPT-4o / GPT-3.5 or equivalent) for natural language generation and reasoning.
- RAG pipeline:
  - Embed clinic-specific documents and historic records into vector database.
  - Retrieve relevant context for AI-generated treatment summaries, FAQ answers, and management insights.
- AI components:
  - Treatment summary generation.
  - FAQ suggestion generation.
  - Clinic health commentary and recommendation synthesis.

### 5. Autonomous Agents
- Recovery Agent: identifies cancellation recovery opportunities, matches waitlist patients, and triggers outreach.
- Supply Agent: monitors inventory, detects low-stock and expiration risk, and raises procurement alerts.
- Finance Agent: aggregates revenue vs. actual performance, tracks recovery impact, and creates clinic health reports.
- Agents operate with human approval for external patient communications in MVP.

### 6. Messaging & Engagement
- WhatsApp gateway for patient reminders and waitlist outreach.
- Messaging service is integrated via a secure API connection.
- Engagement logs are stored in the backend and associated with appointments and patient records.

### 7. Reporting & Analytics
- Reporting service generates monthly clinic health reports and actionable insights.
- Includes projected vs. actual revenue, recovered revenue, no-show impact, procedure profitability, and inventory risk.
- Reports are available in dashboard, exportable, and optionally deliverable by email.

### 8. Security & Compliance
- Authentication and authorization for all users.
- Role-based access controls (RBAC) for clinic staff, managers, and admin users.
- Encryption in transit (TLS) for all external and internal communication.
- Encryption at rest for sensitive data, with AES-256 or equivalent.
- Audit logging for:
  - User actions in the dashboard.
  - Automated messaging events.
  - AI content generation requests and responses.
- Data minimization for AI prompts and RAG context: only necessary clinic data is sent to LLM APIs.
- Secure API handling for patient PII and clinical records.

## Data Flow
1. Appointment and patient data ingest from PMS, manual upload, or scheduled sync.
2. Backend stores structured records in PostgreSQL and updates vector store context as needed.
3. Predictive scoring service evaluates upcoming appointments and stores risk assignments.
4. Dashboard surfaces risk scores, profit analytics, inventory alerts, and report summaries.
5. Recovery Agent evaluates cancellations, matches waitlist patients, and prepares outreach campaigns.
6. WhatsApp gateway sends messages; engagement responses are written back to appointment history.
7. Finance Agent generates periodic health reports using stored data and analytics results.
8. AI service generates communication assets using RAG and LLM APIs on demand.

## Integration Patterns
- PMS Integration:
  - Batch upload or API-based sync of appointments, procedures, and inventory.
  - Normalized mapping for procedure codes, treatment categories, and patient identifiers.
- Messaging Integration:
  - Secure WhatsApp API provider supporting template-based reminders and conversational messages.
  - Consent flag handling for patient communications.
- LLM Integration:
  - Parameterized prompt templates for treatment summaries and FAQ responses.
  - Retrieval of clinic-specific context from vector database before generation.

## Non-Functional Requirements
- Availability: 99.5% uptime target for dashboard and analysis services.
- Performance:
  - Dashboard page load under 2 seconds for core views.
  - Risk scoring and analytics updates within 5 seconds after data changes.
- Scalability:
  - Support a small-to-medium clinic workload with room to grow to multiple clinics per tenant in later releases.
- Privacy:
  - Isolate each clinic’s data to prevent cross-tenant leakage.
- Observability:
  - Centralized logging, monitoring, and alerting for API errors, agent failures, and infrastructure health.

## Architecture Decisions
- Use FastAPI for the backend to support rapid development and ML integration.
- Use React and Tailwind CSS for a responsive, modern admin dashboard.
- Use PostgreSQL for structured clinic and financial data.
- Use a vector store such as Pinecone or Chroma for RAG knowledge retrieval.
- Use OpenAI GPT-4o / GPT-3.5 for AI generation, with prompt engineering to preserve clinic context and limit exposure of sensitive data.
- Keep external patient messaging human-approved in MVP and avoid fully autonomous outbound booking without explicit staff review.

## Risks and Mitigations
- Data privacy risk: Use encryption, strict access controls, and audit logs. Avoid sending unnecessary patient details to LLMs.
- Integration risk: Begin with a generic import adapter for appointment and inventory data, then prioritize one or two target PMS providers.
- Messaging risk: Choose a provider with proven WhatsApp business API support and fallback to manual outreach if automation is delayed.
- Compliance risk: Design for HIPAA-like controls without assuming legal certification; plan to consult legal/compliance specialists before production launch.

## Open Questions
- Which specific PMS systems or appointment data sources are required for MVP?
- Which WhatsApp gateway provider will be used for outbound messaging?
- What are the clinic’s data residency and retention requirements?
- How will user identity and authentication be provisioned across clinic staff?
- Is there a requirement for multi-clinic or multi-location support in the initial release?
- Should patient consent for messaging be captured at the record level or through appointment metadata?
