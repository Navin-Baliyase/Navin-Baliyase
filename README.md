# Hi, I'm Navin

Backend engineer focused on Ruby on Rails — API design, background job processing, third-party/webhook integrations, and multi-tenant SaaS architecture. I build on PostgreSQL, Redis, Docker, and AWS, and have recently been adding LLM/RAG features (Groq, Ollama, pgvector) directly into Rails apps.

Below are nine of my side projects — real recorded walkthroughs, not mockups. Each GIF clicks through 3-4 real screens of the running app.

---

## 🏥 [Curovia](https://curovia.life) — multi-tenant clinic management SaaS
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/curovia/demo.gif" width="100%" alt="Curovia walkthrough — dashboard, calendar, billing, analytics">

Branded per-organisation portals, role-based staff access with 2FA, invoicing with Razorpay + offline QR payments, a Groq/pgvector RAG chat assistant, an MCP/REST API for AI-agent integrations, and a WhatsApp booking + reminder flow in English and Hindi.

`Rails 8.1` `PostgreSQL` `pgvector` `Hotwire` `Groq` `WhatsApp Cloud API` `Razorpay` `Kamal`

🚀 **Live at [curovia.life](https://curovia.life)**

---

## 💬 DB Chat — talk to any PostgreSQL database in plain English
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/db-chat/demo.gif" width="100%" alt="DB Chat walkthrough — home, connections, a real conversation">

Retrieves the relevant tables via vector search (RAG), generates a read-only SQL query from a natural-language question, runs it, and explains the result. The GIF above walks through the home screen, the connection manager, then a real recorded conversation — note the read-only safety layer correctly deflecting a "delete posts table" request.

`Rails 8.1` `pgvector` `Groq` `Ollama`

📖 Technical case study — not deployed (no reason to run this publicly, but nothing stops it either)

---

## 🎯 RailShunt — embeddings-based job-matching platform
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/railshunt/demo.gif" width="100%" alt="RailShunt walkthrough — dashboard, applications pipeline, analytics">

Scores real scraped job postings against a resume across five weighted dimensions (semantic similarity, skills, experience, salary, location) and tracks applications through a full pipeline — the GIF above shows real scraped matches, the Kanban application pipeline, and the analytics view.

`Rails 7.2` `pgvector` `OpenAI` `Sidekiq-Cron` `ActionCable`

📖 Technical case study — the scraper runs against real job boards on a schedule, not something to leave running on a public demo

---

## 📈 FII Accumulation Tracker — scored investment-signal pipeline
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/fii-tracker/demo.gif" width="100%" alt="FII Accumulation Tracker walkthrough — dashboard, stock list, screener">

A scheduled scrape → score → rank pipeline tracking institutional-investor accumulation in Indian equities, with a composite scoring algorithm over shareholding trends and fundamentals — the GIF above shows the dashboard, stock list, and multi-factor screener.

`Rails 7.2` `Sidekiq` `Redis` `Pundit`

📖 Technical case study

---

## 🔌 [Creolane](https://creator.curovia.life) (formerly Creator Hub) — AI-powered creator monetization platform
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/creator-hub/demo.gif" width="100%" alt="Creolane walkthrough — dashboard, content studio, affiliate storefront, analytics">

Connect YouTube, Instagram, Twitter, LinkedIn, TikTok, and Facebook, then manage content and monetization from one dashboard. The Content Studio generates video captions/hashtags and drafts posts across platforms; beyond scheduling, creators now get a shoppable storefront with trackable affiliate links, a shareable Media Kit for brand pitches, Brand Deal tracking, and multi-user Workspaces — all backed by adapter-pattern platform integrations underneath.

`Rails 7.1` `PostgreSQL` `Redis` `Solid Queue` `Devise` `Google OAuth`

🚀 **Live at [creator.curovia.life](https://creator.curovia.life)**

---

## 🚚 Conveyor — config-driven multi-agent SDLC pipeline
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/conveyor/demo.gif" width="100%" alt="Conveyor walkthrough — add a project, Project Discovery's brief, a new ticket, the live 7-stage run">

Give it a ticket, get back a reviewed pull request: seven specialized agents (Requirement → Architecture → Coding → Testing → Code Review → Documentation → Deployment) run in sequence against an isolated git worktree, with human approval gates at the decisions that matter. Project Discovery reads a connected repo first and builds a grounded brief — tech stack, architecture, conventions, test command — that every later stage reuses instead of re-deriving context per ticket. Built stack-agnostic: every ticket tracker/VCS host is a pluggable connector.

`Node.js` `TypeScript` `Claude Agent SDK` `Express` `WebSocket`

📖 Technical case study — local-only tool (loopback-bound, no auth by design), runs real Claude agents against an isolated git worktree so nothing touches your actual checkout until Deployment is approved

---

## 🕸️ Engineering Context Intelligence Platform — unified graph over engineering data
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/engineering-context-platform/demo.gif" width="100%" alt="Engineering Context Platform walkthrough — dashboard, context graph, semantic search">

Connects GitHub (and, via connectors, Jira/PagerDuty/CI) into a single multi-tenant Context Graph — commits, PRs, builds, deployments, and incidents as nodes/edges — exposed through a traversal API, a Cytoscape.js graph visualizer, and Ollama-embeddings semantic search (a query like "payment charge reliability issue" correctly surfaces the one commit that fixed exactly that, ranked above everything else). Row-level tenant isolation and audit logging underneath; a GitHub-webhook ingestion pipeline turns real push/PR/workflow/deployment events into graph updates asynchronously via Sidekiq.

`Rails 8.1 (API-only)` `PostgreSQL` `pgvector` `Redis` `Sidekiq` `Next.js` `TypeScript` `Cytoscape.js` `Ollama`

📖 Technical case study — Docker Compose only, no hosted deploy

---

## 🤖 Slack Agent — auto-drafts your Slack replies, as you
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/slack-agent/demo.gif" width="100%" alt="Slack Agent walkthrough — stopped, running, and the live activity feed">

Watches every channel/DM you're in via a Slack *user* token (not a bot — no separate identity, nothing to invite) and drafts replies through Groq, posted under your own name. A single Start/Stop toggle is the master switch — fully idle otherwise — and a live ActionCable activity feed streams each message's filter/reply outcome. Also ships a "Clear Your Messages" tool that deletes your own sent messages across a channel/DM on Slack itself.

`Rails 7.0` `ActionCable` `Groq` `slack-ruby-client` `SQLite`

📖 Local prototype — verified end-to-end (webhook signature check, URL-verification handshake, dashboard, a 36-test Minitest suite) and has correctly filtered real live Slack traffic; the one thing not yet proven live is a qualifying message completing the full reply-and-post cycle

---

## 🎥 Interactive Virtual Background — cross-platform virtual camera
<img src="https://raw.githubusercontent.com/Navin-Baliyase/Navin-Baliyase/main/assets/background/architecture.png" width="100%" alt="Frame pipeline architecture">

A from-scratch system design and early POC for a desktop app that segments and composites a webcam feed in real time, then exposes it to Meet/Zoom/Teams as a virtual camera. Capture, MediaPipe segmentation, and a Linux virtual-camera bridge are working; Windows/macOS bridges are their own native workstreams, not yet built.

`Electron` `TypeScript` `Three.js` `MediaPipe`

📖 Early-stage POC + design doc

---

## 🛠️ Technical Skills

**Backend** Ruby · Ruby on Rails · Python
**Databases** PostgreSQL · pgvector · Redis
**Background processing** Sidekiq · Solid Queue · Sidekiq-Cron
**Frontend** Hotwire (Turbo + Stimulus) · Tailwind CSS · Next.js · TypeScript
**Cloud / infra** AWS · Docker · Kamal · Cloudflare
**Integrations** REST APIs · webhooks · WhatsApp Cloud API · Razorpay · OAuth
**AI / LLM** Groq · Ollama · OpenAI embeddings · RAG (pgvector) · Claude Agent SDK

## 🏗️ Engineering Areas

- Multi-tenant SaaS architecture — org/branch scoping, plan gating, RBAC
- API design — JSON-RPC + REST/OpenAPI, adapter patterns
- Background job design — scheduled pipelines, per-item failure isolation
- Query performance — N+1 elimination, HTTP caching, targeted indexing
- Third-party integrations — WhatsApp, payments, LLM providers
- RAG / vector search — pgvector, embedding pipelines
- Multi-agent AI pipelines — specialized agents with human approval gates, graph-based context modeling

## 📫 Contact

- Email — navinkumar2508@gmail.com
- LinkedIn — [linkedin.com/in/dynamicnavin](https://linkedin.com/in/dynamicnavin)
- Site — [rubyonrails.tech](https://rubyonrails.tech)
- Case studies — [actnavin.github.io](https://actnavin.github.io)
