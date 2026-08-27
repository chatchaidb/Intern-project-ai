# n8n workflows

n8n handles channel & tool integrations (LINE OA, email, Notion) and the
human-approval workflows. It calls the FastAPI backend for anything that needs
the LLM — n8n itself never talks to vLLM directly.

## Instances

- **Server-hosted** — the real instance with real credentials. Promotion target.
- **Local (Docker)** — each developer's sandbox: `docker compose up n8n`
  (port 5678). Setup details in [../docs/local-dev.md](../docs/local-dev.md).

## Workflow sync

The repo is the source of truth for workflow definitions:

1. Build and test on your local instance.
2. Export the workflow as JSON (Workflow menu → Download) into `workflows/`,
   named `<area>-<purpose>.json` (e.g. `cs-line-inbound.json`).
3. Commit. To promote, import that JSON into the server-hosted instance and
   re-attach server credentials.

**Never export credentials.** n8n exports reference credentials by name only —
keep it that way, and recreate credentials by hand on each instance.

## Conventions

- Every outbound send (LINE push, email) must pass through an explicit approval
  step during MVP — no workflow may go webhook → LLM → send directly.
- Call the local backend from the n8n container via
  `http://host.docker.internal:8000`.

## Current workflows (RAG prototype)

Two exported workflows live in this folder. They are the working CS prototype
and they call Ollama and Qdrant **directly**, not through the FastAPI backend —
so they do not follow the "n8n never talks to the model directly" convention
above. Treat that convention as describing the intended end state, not today.

- **`nnpc-ingestion-v2.json`** — manual trigger. Reads `.txt` files from an
  inbox folder, chunks them (400/50), embeds with `qwen3-embedding:latest`, and
  inserts into the Qdrant collection `nnpc_docs` tagged `tenant: nnpc`.
- **`nnpc-cs-v5.json`** — chat/webhook in → normalize → AI agent (Typhoon2,
  temperature 0.2) with `nnpc_docs` as a retrieval tool → escalation check →
  reply. Tenant is read from the request and used as a Qdrant filter.

### Credentials to create by hand

n8n exports reference credentials by name only, so on each instance create:
Ollama (chat + embeddings), Qdrant, and — only if you enable the disabled nodes
below — Postgres and Gmail.

### Nodes that ship disabled

`Gmail Approval`, `Log Approval`, and `Log Escalation` are exported with
`disabled: true`. **With them disabled, drafts flow straight to the reply
marked `status: approved` without any human seeing them.** Enable the Gmail node
and set a real approver address before this touches a customer. The approver
address is a placeholder in the export — replace it locally, never commit one.

## Finance workflow

- **`finance_agent.json`** — "NNPC Finance Agent (draft-only, never pays)".
  Webhook `finance-task` (or manual trigger) → normalize → **`Guard Input`**
  → per-task agent (Typhoon2) → per-task exit.

  Two tasks are live: `classify` (returns structured JSON, no email) and
  `ar_reminder` (creates a Gmail **draft** for a human to send). `digest` and
  `checklist` are deferred — they escalate as "unsupported task" rather than
  failing silently.

  The escalation decisions live in **code, not in the prompt**: `Guard Input`
  checks required fields and payment intent *before* the model is called, and
  `Validate Classify JSON` structurally parses the classifier's answer
  afterwards. Only a narrow output check remains on the reminder path (the
  model claiming money already moved). This is deliberate — see CLAUDE.md §5
  and the paraphrase bug in `nnpc-cs-v5.json`, where scanning model prose for
  keywords let unreviewed answers through.

  The workflow's safety guarantee is **capability restriction, not prompting**:
  no payment-, transfer-, or send-capable node is attached, so even a fully
  jailbroken model can only produce text. Keep it that way — only ever attach
  draft-creating integrations.

### Testing the finance guards

```bash
node n8n/tests/test_finance_guards.js
```

Reads the JS straight out of `finance_agent.json`, so it tests what actually
ships. No model or n8n instance needed. Re-run after editing and re-exporting
the workflow.

## Agent scaffolds (not yet tested)

Two further workflows scaffold the remaining MVP agents
(finance is covered by `finance_agent.json` above). They follow the CS
workflow's shape — trigger → normalize → AI agent → escalation check → human
gate — and reuse the same models (`scb10x/llama3.1-typhoon2-8b-instruct:latest`,
`qwen3-embedding:latest`). **None has been run against a live model.**

- **`nnpc-sales-v1.json`** — outreach / follow-up / pre-meeting brief drafts.
  Writes a Gmail **draft** rather than sending: the salesperson edits and sends.
  Style examples belong in the system prompt (`[EXAMPLE_N_PLACEHOLDER]`), not in
  Qdrant — Sales imitates a person's voice, it does not retrieve facts.
- **`nnpc-sales-v2.json`** — supersedes v1 per the "Sales AI Agent — MVP" Notion
  spec: a discovery & qualification assistant for the sales team (Path A/B
  classification, solution matching, POC assessment, opportunity summary,
  conversation memory). v1 kept for comparison.
- **`nnpc-marketing-v1.json`** — weekly schedule trigger → RSS trends → content
  planner (50% knowledge / 40% product / 10% engagement) → per-post creator with
  a visual brief → human review. Replace the placeholder feed URL before use.

Escalation checks match the literal keyword **plus** likely paraphrases, because
Typhoon-8B rewords refusals (see `docs/HANDOFF.md`). Gmail and Postgres nodes
ship `disabled: true`, as in the CS workflow.
