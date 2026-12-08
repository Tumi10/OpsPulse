# Architecture

## Log ingestion flow

```mermaid
flowchart TD
    A[POST /api/logs] --> B{Valid request?}
    B -- No --> C[400 Bad Request]
    B -- Yes --> D[Pick LogParser: JSON or syslog]
    D --> E[Normalise to LogEntry]
    E --> F[Save LogEntry]
    F --> G{Level WARN or higher?}
    G -- No --> H[Store only, no incident]
    G -- Yes --> I[Call TriagePort]
    I --> J{AI responded within 5s?}
    J -- No --> K[Rule-based fallback]
    J -- Yes --> L{Confidence at least 0.7?}
    K --> M[Create incident P1-P4]
    L -- Yes --> M
    L -- No --> N[Create incident, needsReview = true]
```