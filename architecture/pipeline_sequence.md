# Core Pipeline Sequence Diagram

This diagram illustrates the flow of data from the initial audio capture to the generation of a structured SOAP note.

```mermaid
sequenceDiagram
    autonumber
    participant Dr as Healthcare Provider
    participant UI as Web Application (Next.js)
    participant API as API Gateway (Node.js)
    participant STT as OpenAI Whisper
    participant LLM as OpenAI GPT-4o
    participant DB as SQLite (Prisma)

    Dr->>UI: Starts Recording
    UI->>UI: Captures Audio Stream (MediaRecorder)
    Dr->>UI: Stops Recording
    UI->>API: POST /api/process (FormData: Audio Blob)
    
    API->>API: Validate & Sanitize Input
    API->>STT: Upload Audio for Transcription
    STT-->>API: Return Raw Text Transcript
    
    API->>LLM: Send Transcript + SOAP Prompt
    Note over LLM: Entity Extraction & Clinical Structuring
    LLM-->>API: Return Structured JSON (SOAP)
    
    API->>DB: Save Session (Transcript + JSON)
    DB-->>API: Confirmation
    
    API-->>UI: Return Final SOAP Note + Transcript
    UI->>Dr: Display Note for Review & Edit
    
    Dr->>UI: Edits & Confirms Note
    UI->>API: PATCH /api/sessions/:id (Updated Note)
    API->>DB: Update Record
    
    Dr->>UI: Click "Copy to Clipboard"
    UI-->>Dr: Note copied (Ready for EHR Paste)
```
