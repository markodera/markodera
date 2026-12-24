# Hi, I'm Mark Odera 👋

**Full-stack & backend developer (Django · FastAPI · React / Next.js)** based in Nigeria (UTC+1).
I design and ship production systems end-to-end — multi-tenant auth platforms, marketplace escrow & payments, UK/global client backends, and WhatsApp/AI automation tools.

> **Open to remote contract, part-time, or full-time backend / full-stack roles** (flexible hours, UTC±3 overlap friendly).
> Reach out: **[oderamark120@gmail.com](mailto:oderamark120@gmail.com)** · [Hashnode](https://hashnode.com/@markodera) · [DEV.to](https://dev.to/markodera) · [X](https://x.com/the_guy777)

---

## Featured Work

### [HVT](https://github.com/markodera/hvt) — Creator & Full-Stack Developer *(Open Source · Apache-2.0)*
Self-hostable multi-tenant identity & access platform (Auth0/Clerk alternative) with strict **Control Plane vs. Runtime Plane** separation.
- **Live:** [hvts.app](https://hvts.app) · **Docs:** [docs.hvts.app](https://docs.hvts.app) · **Packages:** `@hvt/sdk`, `@hvt/cli`, 5-tool MCP server
- **Highlights:** 26 models & 99 API routes · RS256 JWT / JWKS zero-DB authorization · WebAuthn/FIDO2 passkeys, TOTP 2FA, magic links, 6 OAuth providers · ACID transactional outbox & SSRF-hardened HMAC webhooks · live-environment locks
- **Stack:** Django 5 / DRF · PostgreSQL · Redis · React · TypeScript · Vite · Docker · Caddy

### [Shopping Angel](https://shoppingangel.app) — Founder & Full-Stack Developer
Trust-native social commerce platform for Nigeria & Africa: social feed, in-chat negotiation, escrow buyer protection, and merchant storefronts.
- **Staging:** [staging.shoppingangel.app](https://staging.shoppingangel.app)
- **Highlights:** Dual escrow pipelines (7-day standard hold + Day-8 auto-release; 45-min dispatch / 60-min dispute window for food & perishables) · Dual payment rails (Paystack + Lenco dynamic virtual accounts / NIP payouts) with HMAC webhook verification, idempotency keys & `select_for_update` locking · NIBSS fuzzy bank-name matching + 3-stage Seller Trust Ladder · 10 Django apps, 66 migrations, 400+ backend tests, 40 frontend tests
- **Stack:** Django 4 / DRF · PostgreSQL · Celery · Redis · Next.js 16 · TypeScript · TanStack Query · Cloudinary · Nginx · GitHub Actions

### Project Posh — Backend Developer *(UK Client · Posh Brand Snacks & Foods Ltd, Huddersfield)*
Production ordering & catering backend for a UK food brand (cooked foods, groceries, party trays, pre-booked dining).
- **Highlights:** Modern ASGI architecture with PostgreSQL-backed task queue (zero Redis dependency), S3-compatible object storage, custom admin dashboard, and generated OpenAPI 3 contract
- **Stack:** Django 5.2 LTS · DRF 3.15 · PostgreSQL 17 · `uv` · ASGI (Uvicorn / Granian) · Procrastinate · MinIO / AWS S3 · Django Unfold · `drf-spectacular`

### IntelliMerge / Bill-AM — Full-Stack Developer *(Client Project)*
WhatsApp bot letting small businesses generate branded PDF invoices and track payments through natural-language chat.
- **Highlights:** Meta WhatsApp Cloud API + Gemini request parsing with deterministic Python calculations (never delegating totals to the LLM) · Deployed via Docker Compose + Nginx + GitHub Actions
- **Stack:** FastAPI · PostgreSQL · Redis · React · TypeScript · Docker · Meta WhatsApp Cloud API · Gemini

### Hermes v2 (MailMan) — Creator
Mobile-first custom-domain business email platform with inbound webhook signature verification.
- **Stack:** Vercel Serverless Functions · Express.js · MongoDB · Resend · Svix

### Codeplay 72 — Platform Developer & Workshop Team Member
Helped build the educational web platform and customized Scratch/TurboWarp-based visual coding editor, and help run in-person coding and AI workshops for children and new builders.
- **Stack:** Next.js 15 · React 19 · TypeScript · Tailwind CSS · Framer Motion · TurboWarp / Scratch GUI

---

## Competitions & Recognition

- **Ready Player 50 (2023)** — Winner, Harvard CS50 × Lakera.ai international prompt-injection & AI security competition
- **CS50 Puzzle Day (2024)** — International team collaborator, Harvard CS50 annual logic puzzle event

---

## Core Stack

**Backend:** Python · Django · Django REST Framework · FastAPI · OpenAPI 3 (`drf-spectacular`)
**Frontend:** TypeScript · React · Next.js · Vite · TanStack Query · Tailwind CSS
**Data & Infra:** PostgreSQL · Redis · Celery · Procrastinate · MongoDB · Docker · Nginx · Caddy · AWS S3 / MinIO · GitHub Actions · Vercel
**Payments & Auth:** Paystack · Lenco BaaS · WebAuthn/FIDO2 · RS256 JWT / JWKS · OAuth · TOTP · Svix / HMAC Webhooks
**Other:** Meta WhatsApp Cloud API · Gemini / LLM Workflows · MCP Servers · PDF Generation · Web Push PWA · Unit Testing

---

## Writing & Links

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:oderamark120@gmail.com)
[![Hashnode](https://img.shields.io/badge/Hashnode-2962FF?style=flat-square&logo=hashnode&logoColor=white)](https://hashnode.com/@markodera)
[![DEV.to](https://img.shields.io/badge/DEV.to-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/markodera)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/the_guy777)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/markodera)

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=markodera&theme=dark&hide_border=true&count_private=false)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=markodera&theme=dark&hide_border=true&layout=compact&count_private=false)
