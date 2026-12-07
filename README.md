# OpsPulse
# OpsPulse

> Turn a flood of messy logs into a short, prioritised list of incidents, each with a clear to-do list.

![build](badge-here) ![coverage](badge-here) ![license](badge-here)

## The problem
Operations teams sift through millions of log lines in dozens of formats.
Real outages get buried, and nobody can quickly see what is urgent.

## The solution
OpsPulse ingests logs from multiple sources, normalises them, and asks an
AI triage service to classify severity (P1-P4) with a confidence score and
an action checklist. Low-confidence results are routed to human review.

## Architecture
(diagram goes here)

- **OpsPulse (Java 21, Spring Boot):** ingestion, storage, incident management
- **Triage Assistant (Python):** validation, LLM classification, checklists
- **Contract:** shared OpenAPI spec in `/contracts`

## Quick start
docker compose up

## Design decisions
Short list of "why X over Y" choices, linking to the ADRs in `/docs/adr`.

## Testing
How to run tests, plus coverage and AI accuracy numbers.

## Roadmap / what I'd do next
Queues, authentication, multi-tenancy.

## Status
🚧 In progress: Week 1 (project setup and contract)
