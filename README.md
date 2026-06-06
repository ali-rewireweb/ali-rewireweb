# Abdelrahman Ali — AI Automation Engineer

I build production AI agents and automation systems for founders and operators.

LangGraph · FastAPI · n8n · Self-Hosted Infrastructure · RAG Pipelines

---

### What I build

**AI agents** — Stateful LangGraph agents with multi-domain tool routing, per-user memory,
and full LLM observability via Langfuse. Production-deployed on self-hosted infrastructure.

**Automation workflows** — n8n pipelines for content repurposing, email infrastructure,
approval flows, and webhook-based system integrations across business operations.

**AI backends** — FastAPI services with zero-credential patterns. The agent holds no database
drivers or secrets. All data access goes through authenticated webhooks.

**RAG pipelines** — Document retrieval using Dify, pgvector, and Apache Tika over real
business document libraries. Semantic search with cosine similarity over 1536-dim embeddings.

**Self-hosted infrastructure** — Everything runs on Hetzner VPS via Coolify and Docker Compose.
Traefik for reverse proxy and SSL. No managed cloud dependencies.

---

### Stack

| Layer | Tools |
|---|---|
| Agent / orchestration | LangGraph, FastAPI, n8n, OpenRouter |
| LLMs | Claude (Haiku / Sonnet), Gemini, Whisper, Kokoro TTS |
| Memory / data | PostgreSQL, pgvector, Supabase, SQLite checkpointer |
| Infrastructure | Hetzner Cloud, Coolify, Docker Compose, Traefik |
| Observability | Langfuse (self-hosted) |
| Integrations | Telegram, Todoist, Twilio, WordPress, ZeptoMail |

---

### Live tools

| Tool | What it does | Stack |
|---|---|---|
| [Copywriting Agent](https://copywriting-agent.rewireweb.com) | Ad copy and cold email sequences in under 60 seconds | n8n + AI API + Supabase |
| [HookForge](https://hookforge.rewireweb.com) | Hook and headline generator for ads, emails, and social | n8n + Gemini + Supabase |
| [Social Post Generator](https://socialpost-generator.rewireweb.com) | 30-day content calendar automation | n8n + Gemini + Supabase |
| [NeuroBoost AI](https://neuroboostai.tech) | Productivity AI with session memory and TTS audio | Supabase + n8n + Kokoro TTS |

---

### Repos on this account

Reference implementations, agent templates, and automation workflow templates.
All repos are sanitized — no client data, no real credentials, all secrets in `.env` via `env.example`.

---

### Contact

[rewireweb.com](https://rewireweb.com) · aaly6422@gmail.com · [LinkedIn](https://linkedin.com/in/abdelrahmanalimohamed)
