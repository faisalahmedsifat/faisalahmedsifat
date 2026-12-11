<div align="center">

# Faisal Ahmed Sifat

**AI Systems Engineer · Applied ML Researcher · Technical Builder**

Building MCP agent infrastructure, workflow compilers, and 3D medical AI.  
Based in Dhaka, Bangladesh · Open to remote engineering & AI systems roles (EU/US overlap).

[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white)](https://faisalahmedsifat.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/faisalahmedsifat)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=P10g-OQAAAAJ&hl=en)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-8196-9103)
[![X](https://img.shields.io/badge/@xyph3r__-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/xyph3r__)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:faisalahmed531@gmail.com)

</div>

---

## Flagship Systems

### [Flexx.dev](https://flexx.dev): Agent Infrastructure & Remote Machine Relay *(Solo-built)*
Connect AI agents (Claude, ChatGPT, Cursor, Gemini) to your dev machine, persistent graph memory, versioned deliverables, and external MCP connectors with zero inbound ports and one-command install.

- **Shipped:** Listed in the **Official MCP Registry** (`dev.flexx/flexx`), single-binary Go daemon + Desktop app (`v0.18.0`), OAuth 2.1 + PKCE auth, localhost tunneling, Globally Persisted Graph Memory, immutable versioned Artifacts with format-aware representations, and portable agent skills.
- **Stack:** Go · TypeScript · Next.js · PostgreSQL (Drizzle) · Cloudflare R2 · MCP (`streamable-http`)

### [Tensorify.io](https://tensorify.io): Visual Backend & AI Agent Compiler *(Co-founded)*
Design APIs, AI agents, and event-driven automations visually on a canvas or via MCP, then deploy to managed cloud or self-host. **Compiles to real Python** with zero lock-in.

- **Shipped:** Visual workflow editor and compiler, distributed Redis/BullMQ execution across CPU/GPU runners, 100+ first-party plugins (Google Drive/Sheets, Slack, GitHub, Linear, Gmail, Stripe, Postgres, and more), MCP platform and trigger servers, ReAct agent builder, OpenAI-compatible endpoints, and node-by-node visual debugging.
- **Stack:** TypeScript · Python · React · Node.js · Redis/BullMQ · k3s · gVisor

---

## Peer-Reviewed Research

**4 peer-reviewed publications** (1x First Author · 2x **Q1 journals** · 24+ citations) in **3D Medical Computer Vision, Explainable AI, and Clinical LLMs**, conducted across **North South University** and the **University of Adelaide / Flinders University**.

| Year | Publication | Role | Venue | Code / Impact |
|---|---|---|---|---|
| 2025 | [Unsupervised Tooth Segmentation via Synthetic-Data Domain Adaptation](https://doi.org/10.1016/j.ijmedinf.2024.105769) | 2nd Author | *Int. Journal of Medical Informatics* | **Q1** |
| 2025 | [3D Neural Networks & XAI for ICDAS Classification on Mandibular Molars](https://doi.org/10.1016/j.prosdent.2024.09.014) | 4th Author | *The Journal of Prosthetic Dentistry* | **Q1** |
| 2024 | [3D Vision Transformers and Explainable AI in Prosthetic Dentistry](https://doi.org/10.1002/ail2.101) | **1st Author** | *Applied AI Letters* (Wiley) | XAI + 3D ViT |
| 2024 | [Dental Loop Chatbot: Prototype LLM Framework for Dentistry](https://doi.org/10.3390/software3040029) | 2nd Author | *Software* (MDPI) | [Code](https://github.com/faisalahmedsifat/Dental-Loop-Chatbot) |

- **Research Tooling:** [`segment-3d`](https://github.com/faisalahmedsifat/segment-3d): Interactive multi-view 3D dental tooth segmentation tool combining VTK, SAM 2D masks, and raycasting to isolate and export individual tooth STL meshes.

---

## Open Source & Infrastructure Primitives

### Systems & AI Tools
- [**`nodebind11`**](https://github.com/faisalahmedsifat/nodebind11): Header-only C++17 library for Node.js native addons (`pybind11`-style API on N-API).
- [**`faultline`**](https://github.com/faisalahmedsifat/faultline): Lightweight, MIT-licensed self-hosted error tracking alternative to Sentry (Python + TypeScript).
- [**`reactor`**](https://github.com/faisalahmedsifat/reactor): LangGraph ReAct agent exploring agentic loop internals, tool dispatching, loop guards, and shell allowlists.
- [**`dictator`**](https://github.com/faisalahmedsifat/dictator): Privacy-first, fully offline voice assistant and global dictation tool for Linux (Python + Whisper).

### `@xyph3r`: Focused Node.js Primitives *(Published on npm)*
| Package | What it does |
|---|---|
| [`@xyph3r/backfup`](https://github.com/faisalahmedsifat/backfup) | Streaming gzipped database backups to S3-compatible storage (multipart + CLI) |
| [`@xyph3r/rate-limiter`](https://github.com/faisalahmedsifat/rate-limiter) | Redis-backed sliding window & token bucket rate limiting |
| [`@xyph3r/circuit-breaker`](https://github.com/faisalahmedsifat/circuit-breaker) | Resilience middleware for fault-tolerant external service calls |
| [`@xyph3r/idempotency`](https://github.com/faisalahmedsifat/idempotency) | Idempotency key middleware for safe HTTP retries |
| [`@xyph3r/envman`](https://github.com/faisalahmedsifat/envman) | Typed, zero-magic environment variable management for Node.js |

---

## Core Stack

- **Languages:** TypeScript, Python, Go, C++17, SQL
- **Systems & Infra:** Node.js, Next.js, PostgreSQL, Redis, Docker, k3s, gVisor, Cloudflare R2, MCP, OAuth 2.1
- **AI & Research:** PyTorch, 3D Vision / VTK, Explainable AI (XAI), LangGraph, RAG & QLoRA Fine-Tuning
