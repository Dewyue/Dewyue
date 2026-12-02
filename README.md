# Dewy · dewyue.com

[![Website](https://img.shields.io/badge/Website-dewyue.com-0a4fd8?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/en)
[![Start Here](https://img.shields.io/badge/Start_Here-Engineering_Overview_%26_Methodology-1e4b8f?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/en/overview)
[![Projects](https://img.shields.io/badge/Projects-Selected_Work-3b5370?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/en/projects)
[![Resume](https://img.shields.io/badge/Resume-Online_CV-48484a?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/en/resume)
[![中文](https://img.shields.io/badge/语言-简体中文_%E2%86%92-2c2c2e?style=flat-square&labelColor=1d1d1f)](./README.zh-CN.md)

**FDE · AI · Product · Design · Engineer**

> I work on-site with real teams to separate genuine operational bottlenecks from surface wishes, lock clear non-goals, and build calm, tested AI tools people actually rely on every day — grounded in field discovery, decoupled evals, fail-closed guardrails, and honest scoping.

- 🌐 Website: [https://www.dewyue.com/en](https://www.dewyue.com/en)
- 📖 Engineering Overview: [Meet Dewy: On-Site FDE Architecture, Key Decisions & Playbook](https://www.dewyue.com/en/overview)
- 📄 Online Resume: [https://www.dewyue.com/en/resume](https://www.dewyue.com/en/resume) · [![Email](https://img.shields.io/badge/Email-iKevinAyuso%40163.com-e8effc?style=flat-square&labelColor=0a4fd8)](mailto:iKevinAyuso@163.com)

---

### Flagship Systems & Products

| System / Product | Architecture, Engineering Depth & Verified Outcomes | Stack & Status |
| :--- | :--- | :--- |
| **Student Ops AI Workbench**<br/><sub>On-Site FDE · End-to-End</sub> | **Dual-track B2B EdTech production workbench** (strict 3-role RBAC + horizontal advisor isolation): ① **Academic Ops Broadcasts** — live cloud roster sync with `modifyTime` staleness locks, de-identified LLM drafting, deterministic eligibility filtering & multi-attachment CRM dispatch bundles; ② **Advisor 1-on-1 AI Reply Assistant & `@me` Triage** — idempotent IM webhook ingestion (`message_id` dedup), sub-second **2-stage pipeline (5-class intent router + deterministic guardrails → allowlisted enterprise KB search → grounded LLM drafting)**, and IM chat sidebar 1-click fill.<br/>**Verified**: **+32.5 pp Dev / +20.0 pp locked Holdout** primary routing accuracy (200 de-identified multi-turn cases, 0.59s P50), **100% media-check & compliance escalation**, **0% PII/privilege leakage across 58 decoupled RAG evals**, **7 automatic fallback modes**, 19 automated tests. | `Python 3.12 · FastAPI`<br/>`SQLite · OAuth CLI`<br/>`PBKDF2 · REST / Webhook`<br/>`Live in Production` |
| **Top-Sales AI Brain**<br/><sub>On-Site FDE · Product & Data Flywheel</sub> | **Real-time conversion co-pilot & preference flywheel** for high-ticket education sales across three modules: *Reply Suggestions*, *Similar Deal Cases*, and *Verified Official Policy Citations*. Killed non-compliant IM-wiretapping proposals early via field shadowing; designed a **5-field anonymized bubble-split schema (`Rejected` corporate AI draft vs. `Chosen` 2–4 natural human bubbles + media action)** across 10 conversion bottlenecks (`K01–K10`), a zero-corporate-speak spec, a passive 30–60s non-adoption capture flywheel for Few-Shot / DPO tuning, and blind 1–3 top-rep evaluations with policy-conflict verification guards. | `Field Discovery · EDD`<br/>`Preference Schema / DPO`<br/>`Blind A/B Eval`<br/>`On-Site Rollout` |
| **Enterprise Ops Advisor & Back-Office**<br/><sub>On-Site FDE · Product & Design Systems</sub> | **B2B operational digitization + permissioned AI advisor**: consolidated fragmented HR/finance spreadsheets into structured records, standardized multi-template part-time instructor contracts and auditable payroll/commission pipelines, and shipped a **role-permissioned natural-language Ops Advisor Agent** (data-layer RBAC → live query → situation brief → human-confirmed task dispatch). Unified multi-brand Soft Bento workspaces and codified visual & acceptance specs into **Figma components + Cursor Skills**. | `FastAPI · RBAC Agent`<br/>`Figma Design Systems`<br/>`Cursor Skills`<br/>`Live in Production` |
| **Book Personae**<br/><sub>Independent AI Product</sub> | Upload **PDF / EPUB / TXT / MD** to distill author & main character AI personas that converse in authentic voice with **expandable grounded citations**; per-account isolated bookshelves and BYOK privacy. Dogfooded daily to interrogate long-form technical books I am reading (such as Bojie Li's *AI Agents in Depth*). | `Full-Stack Web · RAG`<br/>`Persona Distillation`<br/>[Live App](https://bookpersonae.dewyue.com) · [Repo](https://github.com/Dewyue/book-personae) |

---

### Key Engineering Decisions (Where Humans Matter Most)

![Architecture](https://img.shields.io/badge/Architecture-Independent_Service_%2F_Zero_CRM_Lock--In-0a4fd8?style=flat-square&labelColor=1d1d1f)
![Evals](https://img.shields.io/badge/Decoupled_Evals-Dev_%2F_Holdout_%2F_Oracle_RAG-1e4b8f?style=flat-square&labelColor=1d1d1f)
![Safety](https://img.shields.io/badge/Safety_%26_HITL-Fail--Closed_%2F_Per--User_OAuth_%2F_5--Min_Rollback-3b5370?style=flat-square&labelColor=1d1d1f)
![Flywheel](https://img.shields.io/badge/Data_Flywheel-Bubble--Split_Rejected_vs_Chosen-48484a?style=flat-square&labelColor=1d1d1f)

1. **Decoupled Service & Plain Deterministic Code Over Premature Orchestration**
   - Built the workbench as an independent `FastAPI + SQLite` service with explicit DB transactions and composite idempotency keys (`batch + version + student + task`) rather than coupling directly to a 46-module legacy Java/Spring CRM or forcing heavy agent frameworks before branching complexity required it. Verified legacy CRM task APIs locally against H2 first, then authored a clean read-only SSO & IM integration contract — keeping zero writes in core legacy databases and guaranteeing a **5-minute full killswitch rollback**.
2. **2-Tier Intent Taxonomy (5 Action Routes × 14 Diagnostic Slices) vs. Over-Fragmented Trees**
   - Explicitly refused to mirror sales' 70+ intent tree in post-sales ops. Locked top-level routing to **5 operational actions** (`knowledge / crm / clarify / human / direct`) while keeping 14 secondary slices strictly for eval attribution and retrieval ranking — boosting locked Holdout primary accuracy by **+20.0 pp** (71.2%) with sub-second P50 latency (~0.59s) and **0 false positives** across deterministic guardrail overrides.
3. **Decoupling Retrieval from Generation in RAG (Exposing "False Prosperity")**
   - On 58 real de-identified knowledge queries, raw hit rate looked high (`87.9%`), yet decoupled live-vs-Oracle testing proved **0% LLM hallucination on grounded hits (90% directly usable) and 0% on zero-hit abstentions (100% safe abstain)** — while **65.5% noisy retrieval hits** (mixed exam PDFs polluting the policy space + missing domain keywords) caused **26.3% misattribution hallucinations**. Fixed the true bottleneck via query denoising, exclusion filters, and 8 fill-in-the-blank P0/P1 KB templates that go live in 1 minute without code changes.
4. **Fail-Closed Security, Per-User OAuth Isolation & 7-Mode Degradation**
   - Zero student PII leaves the boundary to external LLMs; permissions live in code/tool layers (never prompt-only). Each teacher binds their own cloud workspace via isolated per-account OAuth device-flow directories (zero shared god-token). Stale roster `modifyTime` changes or unverified rows force HTTP `409`; ambiguous bulk-send receipts lock as `unknown_receipt` (never blind retry); 7 failure classes automatically degrade to local deterministic templates or raw KB excerpts.
5. **Channel Reality & Bubble-Split Preference Engineering in Sales AI**
   - Caught during on-site shadowing that real reps call first and message on personal IM — avoiding wasted months on mismatched sidebar integrations. Turned the top complaint (*"AI sounds too corporate"*) into a structured **`(Context, Rejected AI, Chosen Human Bubbles)`** schema with passive 30–60s capture, driving immediate prompt gains and long-term Few-Shot / DPO assets.

---

### My FDE Delivery Methodology & Technical Foundations

- **1. Shadow Real Cases, Never Ask "What's Your SOP?"** — Run a **5-Question Pre-Architecture Audit** over 10–20 real recent cases (*Trigger → Read Tools/Tables → Write Schema → Stalling/Escalation → Tool-Layer RBAC & HITL*). Produces both the real system boundary and the first Eval set in 3–5 days.
- **2. Separate Process, Digitization, and AI** — Classify every pain point into *Process / Digitization / Model*. Push back on "AI-first" when three underlying tables don't align; lock an explicit **Non-Goals list** and slice a 2-week verifiable vertical MVP.
- **3. Evaluation-Driven Development (EDD) & Honest Net-ROI Ledger** — Lock zero-tolerance safety gates before launch (0% privilege leak, 0% unauthorized external send, 0% critical policy fabrication); measure **net minutes saved** after subtracting review, edit, fallback, and rework overhead.
- **4. Relational Roots (MySQL First) & Reviewed Full-Stack Delivery** — Started my engineering transition by studying an entire **MySQL** textbook cover-to-cover and completing the full problem set to build genuine relational data fluency, then expanded into `Python / FastAPI / TypeScript / React / Astro / SQLite` with manual code review over AI-assisted code, automated tests, and a *local-preview-before-ship* discipline.
- **5. Foundation Model & Data Experience** — Contributed to multimodal Prompt Engineering for **ByteDance's Jimeng AI Seedance 2.0** video model (which drew widespread domestic and international acclaim upon release), and worked on LLM corpus guidelines and badcase triage at **Xiaohongshu**.

---

### Currently Reading & Beyond Code

- **📚 Currently Reading**: Bojie Li, *AI Agents in Depth: Design Principles and Engineering Practices* (*深入理解 AI Agent：设计原理与工程实践*) — cross-checking **Harness engineering, observation/action space boundaries, and guardrail orchestration** directly against production FDE systems, and dogfooding it inside [Book Personae](https://bookpersonae.dewyue.com) as a citation-backed study companion.
- **🌊 Beyond Code**: [Online Resume](https://www.dewyue.com/en/resume) · [Full Portfolio](https://www.dewyue.com/en/projects) · [Scuba/Free Diving · Street Dance · Climbing · Cinema & Coffee](https://www.dewyue.com/en/interests) — *Just do it, Just Dewy.*
