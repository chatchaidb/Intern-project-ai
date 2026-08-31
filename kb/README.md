# Knowledge base source files

Ingestion-ready markdown for the agents' vector store, following the layered
design the Notion specs define: a shared company-fact layer plus role-specific
playbooks.

| Folder | Qdrant collection | Source of truth (Notion) |
|---|---|---|
| `shared/` | `nnpc_shared` | "MVP" page — NNPC Shared Corporate Knowledge Base |
| `sales/` (future) | `nnpc_sales` | "Sales AI Agent — MVP" playbook |
| `cs/` (future) | `nnpc_cs` | "Customer Service AI Agent — MVP" playbook + FAQs |

Formatting follows the team's AI-readiness SOP: `##`/`###` hierarchy, bullets,
bold key terms, no images, standalone files, nothing invented. **Notion is the
source of truth** — when a page changes, regenerate the file here; don't let
them drift.

## What belongs where

- `shared/` holds company facts every agent may cite: identity, positioning,
  solution areas, product family (RuuDee / RuuMak / RuuThan), industries,
  delivery process, POC principles, contact.
- Role playbooks (qualification logic, escalation rules, scripts) live in the
  agents' system prompts and their own collections — **not** in `shared/`.
- **Never** add prices, discounts, credentials, customer PII, or contract terms
  to any file here. Approved price lists are controlled sales data.

## How to ingest

Use `n8n/nnpc-ingestion-v2.json` (chunks 400/50, embeds with
`qwen3-embedding:latest`, inserts into Qdrant):

1. Point its Read Files node at this folder — the glob must include `*.md`
   (the workflow shipped reading `.txt` from an inbox folder).
2. Set the target collection (`nnpc_shared`) and tag `tenant: nnpc`.
3. Run once, then verify: `curl -s <qdrant>/collections/nnpc_shared` should
   report a non-zero points count, and a test query for "RuuDee" should return
   the product-family chunk.

Local Qdrant for dev: `docker compose up qdrant` (port 6333). For the AWS
instance, set `QDRANT_API_KEY` and put it behind Caddy before exposing it.
