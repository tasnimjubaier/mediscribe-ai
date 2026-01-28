# MediScribe AI - C4 Architecture

## Level 1: System Context (The Ecosystem)

This view defines the boundaries of our system and its relationships with the outside world.

### Description
*   **Person: Healthcare Provider**
    *   **Role:** The primary user (MD, DO, NP, PA).
    *   **Actions:** Initiates recording, reviews transcripts, edits notes, copies to EHR.
    *   **Value:** Eliminates manual typing and "Pajama Time."
*   **Software System: MediScribe AI**
    *   **Boundary:** The application we are building.
    *   **Responsibilities:** Secure audio capture, AI orchestration, data formatting.
*   **External System: OpenAI API**
    *   **Role:** Intelligence Engine (Whisper for Audio->Text, GPT-4o for Text->Structure).
*   **External System: Legacy EHR**
    *   **Role:** The destination database (Epic, Cerner).
    *   **Interaction:** "Sidecar" approach (Copy/Paste from MediScribe).

### Diagram
```mermaid
C4Context
    title System Context Diagram for MediScribe AI

    Person(provider, "Healthcare Provider", "A doctor, nurse, or specialist logging patient visits.")
    System(mediscribe, "MediScribe AI", "Web application for recording and generating structured medical notes.")

    System_Ext(openai, "OpenAI Platform", "Provides Speech-to-Text (Whisper) and LLM (GPT-4o) services.")
    System_Ext(ehr, "Legacy EHR System", "Existing Electronic Health Record system (Epic, Cerner).")

    Rel(provider, mediscribe, "Records audio, reviews notes")
    Rel(mediscribe, openai, "Sends audio & prompts")
    Rel(openai, mediscribe, "Returns transcripts & JSON")
    Rel(provider, ehr, "Pastes finalized notes")
```

---

## Level 2: Container Architecture (The Tech Stack)

This view zooms into the **MediScribe AI** system to show the high-level technical building blocks.

### Description
*   **Web Application (Next.js Frontend)**
    *   **Tech:** React, Tailwind, TypeScript.
    *   **Role:** UI rendering, Microphone capture (MediaRecorder API).
*   **API Gateway (Next.js Server Actions)**
    *   **Tech:** Node.js.
    *   **Role:** Orchestrates the AI pipeline, validates data, handles auth.
*   **Primary Database**
    *   **Tech:** SQLite (Prisma).
    *   **Role:** Stores Users, Sessions, Transcripts, and SOAP Notes.
*   **Object Storage (Ephemeral)**
    *   **Tech:** Local FS / Tmp.
    *   **Role:** Temporarily holds audio files during processing.

### Diagram
```mermaid
C4Container
    title Container Diagram for MediScribe AI

    Person(provider, "Healthcare Provider", "Uses the web interface")

    System_Boundary(c1, "MediScribe AI") {
        Container(web_app, "Web Application", "Next.js (React)", "Provides the recording UI and dashboard.")
        Container(api, "API Gateway", "Next.js (Server Actions)", "Handles audio upload and AI orchestration.")
        ContainerDb(database, "Primary Database", "SQLite (Prisma)", "Stores sessions, transcripts, and notes.")
        Container(storage, "Audio Buffer", "Local/Tmp Storage", "Ephemeral storage for processing audio files.")
    }

    System_Ext(openai, "OpenAI API", "Whisper & GPT-4o")

    Rel(provider, web_app, "Interacts with UI")
    Rel(web_app, api, "Uploads audio (FormData)")
    Rel(api, openai, "POST Audio/Prompts")
    Rel(api, database, "Reads/Writes Data")
    Rel(api, storage, " buffers stream")
```
