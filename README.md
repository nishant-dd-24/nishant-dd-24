# Nishant Dwivedi

**Backend & Automation Engineer**

I build reliable two-way API integrations, n8n and Python workflow automations, and guarded AI systems.
Failure is handled by design: retries, idempotent writes, dead-letter queues, and human approval gates.

## Featured Systems

| Repository | What It Solves | Key Safeguards & Stack |
| --- | --- | --- |
| [order-sync-hub](https://github.com/nishant-dd-24/order-sync-hub) | Two-way Shopify-ERP sync that keeps orders through an outage and writes each one once | Postgres inbox, field ownership, dead-letter queue with n8n replay, 327 CI tests |
| [mcp-ops-gateway](https://github.com/nishant-dd-24/mcp-ops-gateway) | MCP server that lets an AI assistant query orders, tickets and payouts within each user's role | RBAC, server-side PII masking, human refund approvals, hash-chained audit log, 40-case eval |
| [support-triage-engine](https://github.com/nishant-dd-24/support-triage-engine) | AI ticket drafts that cite the SOP they came from, with risky tickets passed to a person | Deterministic escalation guardrails, never auto-sends, FastAPI + n8n |
| [lead-enricher-n8n](https://github.com/nishant-dd-24/lead-enricher-n8n) | Inbound lead enrichment and AI scoring, with hot leads posted to Slack | Idempotent CRM upsert, 3 tries per API call, error workflow to `#ops-alerts` |
| [invoice-pdf-guard](https://github.com/nishant-dd-24/invoice-pdf-guard) | PDF invoices to Google Sheets or Excel, with wrong totals and repeats stopped | Line-item math gate, composite duplicate guard, `Needs_Review` alerts |
| [competitor-price-tracker](https://github.com/nishant-dd-24/competitor-price-tracker) | JavaScript-rendered store monitoring that reports only what changed | Playwright, `robots.txt` compliance, alerts on drops of 5% or more and stock flips |

## Engineering Standards

- Idempotent writes and explicit retry/dead-letter handling
- Human-in-the-loop approvals before AI touches customers or money
- Deterministic offline mocks and automated `pytest` suites before handoff
- Clear runbooks and environment-swappable configs

## Core Stack

Python · FastAPI · PostgreSQL · n8n · Docker · Playwright · SQLite · GitHub Actions · REST APIs · MCP
