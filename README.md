# AI Customer Support & Ticket Triage Assistant (Guardrails & Safe Escalation)

## Overview
A Product Operations and AI Guardrails project designing a customer support triage assistant that resolves routine, grounded inquiries while enforcing strict escalation rules for angry customers, high-urgency issues, security/billing disputes, out-of-scope questions, and prompt injections.

## Artifacts in This Repo
- [`PRD.md`](PRD.md) — Problem statement, personas, end-to-end triage workflow, functional requirements, guardrails, and success metrics.
- [`kb_and_prompt.md`](kb_and_prompt.md) — Approved mock knowledge base (`[KB-101]`–`[KB-105]`), grounded system prompt, and JSON output schema.
- [`eval_test_matrix.csv`](eval_test_matrix.csv) — 20-case evaluation suite covering happy paths, policy edge cases, angry escalations, out-of-scope queries, and prompt injections.
- [`workflow_diagram.md`](workflow_diagram.md) — End-to-end Mermaid workflow diagram for classification, guardrail checks, and human handoff.

## Workflow & Prototype
*(Optional: Add `![Prototype](prototype_mockup.png)` or `![Workflow](prototype_flow.png)` here if you uploaded an image.)*

## Key Design Principles & Guardrails
- **Zero-Guessing & Citations:** Answers only from approved KB entries with `[KB-XXX]` references rather than inventing features, timelines, or policies.
- **Safety-First Escalation:** Automatically routes angry sentiment, high urgency, security/billing disputes, low-confidence outputs (`< 0.80`), or prompt-injection attempts to human agents with a structured handoff summary.
- **Structured JSON Output:** Produces consistent fields (`category`, `urgency`, `sentiment`, `confidence_score`, `escalation_required`, `customer_reply`, `agent_handoff_brief`) for helpdesk/CRM routing.
