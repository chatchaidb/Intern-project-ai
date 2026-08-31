# Enterprise AI and Private AI

## Enterprise AI

NNPC's Enterprise AI offering is not limited to chatbots. The goal is an **AI
Working Environment** that can understand and interact with internal business
information.

Potential knowledge and data sources: SOPs, manuals, policies, product
knowledge, QC records, HR information, operational records, financial records,
customer information, ERP data, MES data, WMS data.

AI can progressively support: search, Q&A, summarization, comparison, analysis,
exception detection, report generation, training, reminders, workflow
execution, system interaction.

## Enterprise AI capability levels

- **Level 1 — Knowledge:** retrieve and explain enterprise knowledge (SOP Q&A,
  document search, HR policy Q&A, product knowledge).
- **Level 2 — Analysis:** compare, summarize, analyze, detect exceptions,
  generate reports.
- **Level 3 — Workflow:** interact with workflows and systems (send
  notifications, create tasks, trigger workflows, query ERP data, generate
  operational reports).
- **Level 4 — Agent:** execute authorized multi-step tasks. Example: detect
  abnormal event -> retrieve related data -> compare SOP -> generate
  recommendation -> create task -> notify responsible person.

## Deployment models for AI

- **Cloud AI:** the model runs through external cloud services or APIs.
- **Private AI:** the model and enterprise data run on the customer's own
  server or workstation environment.
- **Hybrid AI:** sensitive or high-frequency workloads remain local; selected
  capabilities use external cloud APIs.

## Why Private AI

Private AI addresses four major enterprise concerns:

1. **Data ownership** — does sensitive enterprise information need to leave the company?
2. **Privacy & security** — should SOPs, financial data, HR information,
   customer records, or operational data be sent to external APIs?
3. **Cost** — how do subscription and token costs change as usage grows?
4. **Integration** — can AI only answer questions, or can it connect with
   enterprise systems and workflows?

Beyond token cost, Private AI supports: data ownership, model control, access
control, internal knowledge management, auditability, integration capability,
and AI workflow development.

## AI infrastructure selection principle

Hardware must match the use case — a larger GPU is not always better.
Evaluation factors: model size, quantization, VRAM, system RAM, context window,
concurrent users, RAG workload, embedding workload, database requirements,
inference speed, AI compute performance, storage, power consumption, upgrade
path.

Deployment options: AI workstation, compact AI server, GPU server, edge AI,
hybrid cloud. POC and production environments do not need the same hardware
configuration.
