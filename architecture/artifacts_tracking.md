# Architectural Artifacts Tracking

This document serves as a master list of all architectural artifacts required to engineer **MediScribe AI**. These documents and diagrams ensure a robust, scalable, and secure system before implementation begins.

## Status Legend
- [ ] **Pending:** Not yet started.
- [~] **In Progress:** Currently being drafted.
- [x] **Complete:** Finalized and approved.

---

## 1. System & Architecture Design
*High-level view of the system's structure and its place in the ecosystem.*

- [x] **System Context Diagram (C4 - Level 1)**
    *   **Why:** Defines the system's boundaries.
    *   **What for:** Shows how MediScribe interacts with external actors (Doctors, Patients) and systems (OpenAI, EHRs).
- [x] **Container Diagram (C4 - Level 2)**
    *   **Why:** Decisions on high-level technology choices.
    *   **What for:** detailed view of the assignable software units (Next.js App, Database, API Services).
- [ ] **Architecture Decision Records (ADRs)**
    *   **Why:** Avoids re-litigating past decisions and provides context for future maintainers.
    *   **What for:** Documenting key choices like "Why Next.js?", "SQLite vs. Postgres", "OpenAI vs. Local LLM".

## 2. Data & Logic Engineering
*The blueprints for data structure and business logic flow.*

- [ ] **Entity Relationship Diagram (ERD)**
    *   **Why:** Data integrity is paramount in healthcare.
    *   **What for:** Visualizing the database schema (Users, Sessions, Recordings, Transcripts, SOAP Notes) to inform the Prisma setup.
- [x] **Core Pipeline Sequence Diagram**
    *   **Why:** This is the complex heart of the app (Audio -> AI -> Text).
    *   **What for:** Mapping the exact request/response lifecycle, error handling, and latency expectations for the transcription pipeline.
- [ ] **API Interface Definitions (TypeScript Interfaces)**
    *   **Why:** Ensures type safety and clear contracts between frontend and backend.
    *   **What for:** Defining the shape of data objects (e.g., `ISOAPNote`, `ITranscript`) before coding logic.

## 3. User Experience (UX) & Workflow
*Mapping the user's journey and interface behavior.*

- [ ] **User Flow Diagram**
    *   **Why:** Identifies friction points in the user journey.
    *   **What for:** Visualizing paths for "Login -> Record -> Review -> Export", including error states.
- [ ] **Component Hierarchy / Wireframes**
    *   **Why:** React component reusability and state management planning.
    *   **What for:** Breaking down the UI into atomic components (e.g., `<RecorderControl />`, `<SOAPEditor />`) to plan the frontend architecture.
- [ ] **Client-Side State Machine**
    *   **Why:** The recorder is a complex stateful element (Idle -> Recording -> Paused -> Processing).
    *   **What for:** Modeling the valid transitions to prevent bugs like "saving while pausing".

## 4. Security, Compliance & Infrastructure
*Critical for HIPAA compliance and system reliability.*

- [ ] **Data Flow Diagram (DFD) - PII/PHI Focus**
    *   **Why:** Mandatory for HIPAA/GDPR compliance analysis.
    *   **What for:** Tracing the lifecycle of sensitive patient data (voice & text) to ensure encryption at rest and in transit.
- [ ] **Infrastructure / Deployment Diagram**
    *   **Why:** Planning for production scalability and environment separation.
    *   **What for:** Mapping how the code deploys to Vercel/AWS, where the DB lives, and how secrets are managed.
- [ ] **Threat Model**
    *   **Why:** Proactively identifying security risks.
    *   **What for:** Analyzing potential attack vectors (e.g., "Malicious audio upload", "Prompt injection") and mitigation strategies.

## 5. Testing & Quality Assurance
*Defining how we verify the system works.*

- [ ] **Test Strategy Document**
    *   **Why:** Ensures comprehensive coverage without redundant tests.
    *   **What for:** Defining the scope of Unit Tests (Jest), Integration Tests, and E2E Tests (Playwright).
- [ ] **AI Evaluation Metrics**
    *   **Why:** LLMs can hallucinate. We need to measure quality.
    *   **What for:** Defining how we measure the accuracy of transcripts and the medical relevance of SOAP notes.
