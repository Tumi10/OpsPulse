# OpsPulse Requirements

## 1. Purpose
OpsPulse ingests logs in multiple formats, classifies how urgent they are,
and presents on-call engineers with prioritised incidents and action checklists.

## 2. Users
- **On-call engineer (primary):** responds to incidents, often out of hours.
- **Service owner (secondary):** sends logs from their service into OpsPulse.

## 3. Functional requirements (user stories)

### US-1 Ingest logs
As a service owner, I can send logs in JSON or syslog-style format,
so incidents appear without me reformatting anything.
- Given a valid JSON log batch, when I POST to `/api/logs`, then I receive 202 Accepted.
- Given a valid syslog-style line, then it is parsed into the standard LogEntry shape.
- Given malformed input, then I receive 400 with a clear error message and nothing is stored.
- Given an unknown format, then I receive 415 or 400 naming the supported formats.

### US-2 Classify severity
As an on-call engineer, I want each suspicious log classified P1 to P4,
so I know how urgent it is.
- Given a log with level FATAL, then an incident is created with severity P1 (via fallback if AI is down).
- Given an INFO or DEBUG log, then no incident is created.
- Given the AI result, then it includes severity, confidence, summary and checklist.

### US-3 Work without the AI
As an on-call engineer, I want incidents to still be created when the AI service is down,
so an outage of the AI never hides a real outage.
- Given the triage service times out or errors, then the rule-based fallback classifies the log.
- Given a fallback result, then the incident is marked `source = RULES`.
- Given the AI recovers, then new logs use it again without a restart.

### US-4 View and filter incidents
As an on-call engineer, I can list open incidents sorted by severity (P1 first),
so I handle the worst first.
- Given incidents of mixed severity, `GET /api/incidents` returns P1 before P2, and newest first within a severity.
- Given `?severity=P1&status=OPEN&source=payment-service`, then only matching incidents are returned.
- Given many incidents, then results are paginated.

### US-5 Understand quickly
As an on-call engineer, I see a short summary and an action checklist on each incident,
so I know what to do first.
- Given an incident, then it has a summary of 200 characters or less and 1 to 7 checklist items.
- Each checklist item has an action, an owner role and a priority.

### US-6 Acknowledge and resolve
As an on-call engineer, I can acknowledge and resolve incidents,
so my team knows I am handling it and the open list stays accurate.
- Given an OPEN incident, when I acknowledge it, then status becomes ACKNOWLEDGED.
- Given an OPEN or ACKNOWLEDGED incident, when I resolve it, then status becomes RESOLVED.
- Given a RESOLVED incident, when I try to acknowledge or resolve it, then I receive 409 Conflict.

### US-7 Trust signal
As an on-call engineer, I can see when the system is unsure,
so I do not blindly follow a weak recommendation.
- Given a classification with confidence below the threshold (default 0.7), then the incident is flagged `needsReview = true`.
- Given `?needsReview=true`, then I can list only those incidents.

## 4. Non-functional requirements
| ID | Requirement | How we verify |
|----|-------------|---------------|
| NFR-1 | Triage call times out after 5 seconds, then falls back | Integration test with a slow mock |
| NFR-2 | Invalid input is rejected at the API edge (fail fast) | Validation tests |
| NFR-3 | No secrets in the repository | Config via environment variables, CI check |
| NFR-4 | Domain layer test coverage of 80% or more | Coverage report in CI |
| NFR-5 | Health endpoint available | `/actuator/health` |
| NFR-6 | Structured JSON logging with a correlation ID per request | Manual and test check |
| NFR-7 | Entire system starts with `docker compose up` | Documented quick start |

## 5. Out of scope (for now)
Authentication, multi-tenancy, plain-text log format, message queues,
real-time push notifications, UI beyond Swagger.

## 6. Definition of done
Code reviewed (by yourself via pull request), tests pass, docs updated, CI green.