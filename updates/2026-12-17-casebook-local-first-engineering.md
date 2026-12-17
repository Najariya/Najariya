# 2026-12-17: Casebook — Building a Local-First Surgical Workbench with Cross-Family AI

Over the past few months I have been building **Casebook** — a local-first clinical workbench designed for a paediatric surgical practice (currently in private active use, with an eye toward open-sourcing the core as surgeon's tech once hardened for general practices).

## Why Local-First

Most clinical software assumes a cloud database first and asks the doctor to trust a vendor with every patient record forever. Casebook flips that:

- Every record, attachment, sketch, and audio recording lives on the doctor's own Mac in a single SQLite database + encrypted offsite backups.
- Assistants and mobile devices connect over a private peer-to-peer network (Tailscale) — no central server.
- AI is strictly **bring-your-own-key (BYOK)** and **confirm-before-write**: it drafts, checks, and cites, but never mutates a patient record silently.

## The Honest Engineering Struggle — And What Changed

The hardest lesson was not writing features; it was **shipping safely without slowing down**.

- **Phase 1 (Oct–Nov 2026 · Single-model loops with Claude & Opus):** Gave Casebook a rock-solid foundation — SQLite schema evolution through Schema 48, strict Electron security fuses, hash-chained activity logs, and encrypted backups. But running one model sequentially created real friction: slow PR turnaround, accumulated monolith/prototype scripts, occasional post-push CLI hangs, and silent packaging debt (an isolated entry point accidentally bundled 3.7 MB of server code, and a build script re-compressed an already-compressed 5.1 MB font twice).
- **Phase 2 (Dec 2026+ · Parallel worktrees + Cross-Family Review):** Switching to a lean 4-step workflow changed the pace completely:
  1. Split each wave into **3 non-overlapping git worktree lanes** running in parallel.
  2. Enforce **fresh cross-family review** (`Gemini Neon ↔ Claude Opus`) on every frozen SHA — the builder *never* reviews its own code.
  3. Run automated CI on a self-hosted Mac mini (split `tsconfig` + APFS CoW `node_modules` cache) and verify every release with an authentic packaged upgrade drill before publishing.

```mermaid
flowchart LR
  A["Real Clinic Feedback"] --> B["3 Parallel Worktrees<br/>(isolated branches)"]
  B --> C["Cross-Family Review<br/>(Gemini Neon ↔ Claude Opus)"]
  C --> D["Self-Hosted Mac mini CI"]
  D --> E["Signed Mac Build +<br/>Packaged Upgrade Drill"]
  E --> F["Auto-Update Release<br/>(zero data loss)"]
```

Cross-family review repeatedly caught real runtime bugs before they ever touched `main` — including a React `<StrictMode>` Save deadlock, a missing dialog mount in an early-return branch, an SSRF IPv6 host-check edge case, and a reserved icon collision.

## Where It Stands Today (`v1.1.1`)

| Metric | Current State |
|---|---|
| **Signed Releases Live** | **16** (`v1.0.0-rc.97` → `v1.0.0` GA → `v1.1.0` → `v1.1.1`), **103 PRs merged**, **0 `main` regressions** |
| **Database Stability** | **Schema 48** (zero DB migrations across Waves 9–13.6); 2,500-patient / 12,500-note synthetic reads **≤ 63.8 ms** |
| **Static & Security Hygiene** | **0** `as any` casts across 291K LOC · **0** `@ts-ignore` · **0** high/critical prod CVEs · streaming `yauzl` archives |
| **Packaging & Speed** | `desktop/main.cjs` **3.7 MB → 27 KB (−99.3%)** · initial `index.js` **2.47 MB → 1.14 MB (−53.9%)** · `build:app` **4.2× faster** |

### Core Clinical Capabilities Shipped
- **1-Click Hero OT & Focus Mode:** Voice dictation, live on-device words, and guided theatre Q&A with strict laterality checks.
- **Paediatric Safety Helpers:** Doctor-confirmed `mg/kg` dosing (adult-max cap, stale-weight alerts) and EXIF-stripped photo-to-weight capture.
- **Disease Research Bench:** 100% local SQL cohort analytics (lifetime case counts, true median LOS, post-op SSI lifecycle, 30-day unplanned readmissions, zero-PHI CSV export, PubMed links).
- **2D Paediatric Anatomy Pre-Op Sketchpad:** 5 surgical outlines with mouse/touch/Apple Pencil saving print-safe PNGs straight into the encrypted chart.
- **Safe Agentic Pre-Op Brief:** Strictly read-only readiness card with deterministic offline safety checks + optional cited AI synthesis.
- **Privacy-Safe Follow-Ups & Doctor Help Hub:** 1-tap WhatsApp follow-up reminders (diagnosis excluded by default) and role-aware in-app guidance.

## What Comes Next
- Visual polish (native macOS app icon refresh + calm boot/route transition UI).
- Refining the companion mobile workflow for ward/OT capture.
- Gradually evolving the local research bench into a safe, citation-grounded surgeon's research OS — and preparing the core for an open-source release.
