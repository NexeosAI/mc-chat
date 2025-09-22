# mc-chat

> McCaigs Education & Professional AI Suite — Mobile App (React Native)

## Overview
`mc-chat` is a **local-first AI chat and workspace application** built on [Swift-Chat](https://github.com/aws-samples/swift-chat).  
It serves as the mobile foundation for the McCaigs brand ecosystem (StudentlyAI, StudentsAI, PupilsAI, TeachersAI, GraduatesAI, CareersAI).

- **Buy once, own forever** licensing (3 devices).
- **Local-first AI** using llama.cpp / MLC bindings for GGUF models.
- **Workspace + RAG** to ingest and query PDFs, DOCX, EPUB, TXT locally.
- **BrandConfig** system for theming, spelling, currency, and citation styles.
- **Marketplace** for add-ons (education, careers, professional tools).

---

## Folder Structure

- `apps/mobile` → React Native app (Swift-Chat extended).
- `packages/branding` → BrandConfig & theming.
- `packages/licensing` → Buy-once licence system.
- `packages/workspace` → File ingestion & study materials.
- `packages/rag` → Embedding + vector DB wrappers.
- `packages/tools` → Calculator, citation formatter, timetable, etc.
- `packages/marketplace` → Add-on packs.
- `packages/safeguarding` → Parental controls (PupilsAI).
- `backend/licence-server` → Node/Express backend for licences.
- `backend/marketplace` → Add-on catalogue and installs.

---

## Tech Stack

- **Mobile:** React Native (Swift-Chat), TypeScript
- **AI Runtime:** llama.cpp / MLC (GGUF models: Qwen3, Gemma3)
- **Databases:** Supabase/Postgres (licences/marketplace), SQLite + FAISS/LanceDB (local RAG)
- **Backend:** Node/Express
- **Payments:** Stripe + PayPal
- **CI/CD:** GitHub Actions + Fastlane/EAS

---

## Development Workflow

1. Clone Swift-Chat into `apps/mobile`.
2. Create `packages/*` modules for branding, licensing, workspace, etc.
3. Use Codex to:
   - Refactor Swift-Chat components to support BrandConfig.
   - Integrate licensing & secure storage.
   - Add workspace import & local RAG.
   - Wire up marketplace add-ons.
4. Configure CI/CD to build Android/iOS artefacts and deploy backend.

---

## Vision

> **AI in our DNA** — McCaigs delivers affordable, private, local-first AI.  
No subscriptions. Buy once, keep forever. Expand with add-ons across education and professional brands.

---
