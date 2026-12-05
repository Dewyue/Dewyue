<p>
  <a href="https://www.dewyue.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-light.svg" alt="王悦.Dewy — 驻场 FDE · AI · 产品 · 设计 · 工程师" width="100%" />
    </picture>
  </a>
</p>

<p>
  <a href="https://www.dewyue.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-site-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-site-light.svg" /><img src="./assets/pill-site-light.svg" height="34" alt="By dewyue.com" /></picture></a>&nbsp;
  <a href="https://intro.dewyue.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-intro-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-intro-light.svg" /><img src="./assets/pill-intro-light.svg" height="34" alt="名片 · intro.dewyue.com" /></picture></a>&nbsp;
  <a href="https://www.dewyue.com/overview"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-overview-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-overview-light.svg" /><img src="./assets/pill-overview-light.svg" height="34" alt="工程综述" /></picture></a>&nbsp;
  <a href="https://www.dewyue.com/resume"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-resume-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-resume-light.svg" /><img src="./assets/pill-resume-light.svg" height="34" alt="在线简历" /></picture></a>&nbsp;
  <a href="mailto:iKevinAyuso@163.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/pill-email-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="./assets/pill-email-light.svg" /><img src="./assets/pill-email-light.svg" height="34" alt="iKevinAyuso@163.com" /></picture></a>
</p>

<details>
<summary><sub>EN · Intro &amp; Links</sub></summary>

> I work on-site with real teams to separate genuine operational bottlenecks from surface wishes, lock clear non-goals, and build calm, tested AI tools people actually rely on every day — grounded in field discovery, decoupled evals, fail-closed guardrails, and honest scoping.

<sub>[dewyue.com/en ↗](https://www.dewyue.com/en) &nbsp;·&nbsp; [intro.dewyue.com ↗](https://intro.dewyue.com/) &nbsp;·&nbsp; [Engineering Overview ↗](https://www.dewyue.com/en/overview) &nbsp;·&nbsp; [Online Resume ↗](https://www.dewyue.com/en/resume) &nbsp;·&nbsp; [Selected Work ↗](https://www.dewyue.com/en/projects)</sub>

</details>

---

<details>
<summary><strong>核心系统与代表产品</strong> &nbsp;<sub>01 · 4 个系统</sub></summary>

<br/>

| 系统 / 产品 | 业务架构、工程深度与实测成果 | 技术栈与状态 |
| :--- | :--- | :--- |
| **学服工作台**<br/><sub>驻场 FDE · 端到端独立交付</sub> | 教育 toB 教务与班主任双主线 AI 协同工作台（前后端三角色 RBAC 强隔离 + 班主任横向严格隔离）：① **教务通知直达学生** — 实时检录云端在线表格并强校验 `modifyTime` 防过期误发、去敏拟稿、确定性退费/异常学籍拦截与最多 9 附件群发素材包；② **班主任 1 对 1 AI 回复助手与 `@我` 待办** — 幂等进站 Webhook（按 `message_id` 去重）、亚秒级两段式双模型流水线（5 类意图分流 + 确定性护栏 → 白名单企业知识库实时检索 → 有据拟稿），配套企微聊天侧边栏一键填入与改写率留痕。<br/><sub><strong>实测证据</strong> · 200 题脱敏多轮评测 Dev +32.5 pp / 锁闭 Holdout +20.0 pp（P50 约 0.59s），看图与合规红线 100% 拦截，58 题解耦 RAG 评测 0% 越权/PII 泄露，落地 7 类故障自动降级与 19 项自动化测试。</sub> | <sub>Python 3.12 · FastAPI<br/>SQLite · OAuth CLI<br/>PBKDF2 · REST / Webhook<br/><strong>内部生产运行</strong></sub> |
| **销冠大脑（销售 AI 提效）**<br/><sub>驻场 FDE · 产品提案与数据飞轮</sub> | 面向高客单教育销售的实时辅助与话术飞轮，覆盖销冠话术、相似成交案例、权威政策出处三大模块。驻场跟岗第 2 天即基于合规与渠道事实否决「强接企微侧边栏 / 监听个人微信」误判，收敛为零侵入旁路助手；针对「AI 话术太官方」核心痛点，设计覆盖 10 个转化卡点（`K01–K10`）的五字段多气泡脱敏偏好 Schema（`Rejected` 官方稿 vs `Chosen` 真人 2–4 条短气泡连发 + 配图动作）、去官话规范、30–60 秒未采纳被动回流机制（反哺 Few-Shot / DPO），以及 1–3 分制销冠盲测与报考政策冲突校验。 | <sub>现场调研 · EDD<br/>偏好 Schema / DPO<br/>销冠盲测 A/B<br/><strong>一线试点回流</strong></sub> |
| **企业经营参谋 Agent 与中台**<br/><sub>驻场 FDE · 产品与设计系统</sub> | 教育 toB 数字化中台 + 权限受控智能问数：将分散的人事/财务表格汇总入库，推进兼职教师多模板合同标准化与可封表、可审计财务流水线；落地角色权限受控的智能问数 / 经营参谋 Agent（数据层鉴权 → 查真实业务数据 → 局势判断 → 人工确认后拟派督办）。统一多品牌 Soft Bento 工作台，并将视觉与验收口径沉淀进 Figma 组件 + Cursor Skills。 | <sub>FastAPI · RBAC Agent<br/>Figma 设计系统<br/>Cursor Skills<br/><strong>内部生产运行</strong></sub> |
| **书中人（Book Personae）**<br/><sub>独立 AI 产品</sub> | 上传 PDF / EPUB / TXT / MD，自动识别作者与主要角色并蒸馏为可对话的 AI 分身，按原著声口流式回答并展开原文引用；按账号隔离书架、自带密钥。日常直接拿它把正在精读的长篇技术书（如李博杰《深入理解 AI Agent》）蒸馏成可随时追问的作者分身辅助深读。 | <sub>全栈 Web · RAG<br/>角色分身蒸馏<br/>[在线体验 ↗](https://bookpersonae.dewyue.com) · [仓库 ↗](https://github.com/Dewyue/book-personae)</sub> |

</details>
<details>
<summary><sub>EN · Flagship Systems &amp; Products &nbsp;·&nbsp; 4 Systems</sub></summary>

<br/>

| System / Product | Architecture, Engineering Depth &amp; Verified Outcomes | Stack &amp; Status |
| :--- | :--- | :--- |
| **Student Ops AI Workbench**<br/><sub>On-Site FDE · End-to-End</sub> | Dual-track B2B EdTech production workbench (strict 3-role RBAC + horizontal advisor isolation): ① **Academic Ops Broadcasts** — live cloud roster sync with `modifyTime` staleness locks, de-identified LLM drafting, deterministic eligibility filtering &amp; multi-attachment CRM dispatch bundles; ② **Advisor 1-on-1 AI Reply Assistant &amp; `@me` Triage** — idempotent IM webhook ingestion (`message_id` dedup), sub-second 2-stage pipeline (5-class intent router + deterministic guardrails → allowlisted enterprise KB search → grounded LLM drafting), and IM chat sidebar 1-click fill.<br/><sub><strong>Verified</strong> · +32.5 pp Dev / +20.0 pp locked Holdout primary routing accuracy (200 de-identified multi-turn cases, 0.59s P50), 100% media-check &amp; compliance escalation, 0% PII/privilege leakage across 58 decoupled RAG evals, 7 automatic fallback modes, 19 automated tests.</sub> | <sub>Python 3.12 · FastAPI<br/>SQLite · OAuth CLI<br/>PBKDF2 · REST / Webhook<br/><strong>Live in Production</strong></sub> |
| **Top-Sales AI Brain**<br/><sub>On-Site FDE · Product &amp; Data Flywheel</sub> | Real-time conversion co-pilot &amp; preference flywheel for high-ticket education sales across three modules: *Reply Suggestions*, *Similar Deal Cases*, and *Verified Official Policy Citations*. Killed non-compliant IM-wiretapping proposals early via field shadowing; designed a 5-field anonymized bubble-split schema (`Rejected` corporate AI draft vs. `Chosen` 2–4 natural human bubbles + media action) across 10 conversion bottlenecks (`K01–K10`), a zero-corporate-speak spec, a passive 30–60s non-adoption capture flywheel for Few-Shot / DPO tuning, and blind 1–3 top-rep evaluations with policy-conflict verification guards. | <sub>Field Discovery · EDD<br/>Preference Schema / DPO<br/>Blind A/B Eval<br/><strong>On-Site Rollout</strong></sub> |
| **Enterprise Ops Advisor &amp; Back-Office**<br/><sub>On-Site FDE · Product &amp; Design Systems</sub> | B2B operational digitization + permissioned AI advisor: consolidated fragmented HR/finance spreadsheets into structured records, standardized multi-template part-time instructor contracts and auditable payroll/commission pipelines, and shipped a role-permissioned natural-language Ops Advisor Agent (data-layer RBAC → live query → situation brief → human-confirmed task dispatch). Unified multi-brand Soft Bento workspaces and codified visual &amp; acceptance specs into Figma components + Cursor Skills. | <sub>FastAPI · RBAC Agent<br/>Figma Design Systems<br/>Cursor Skills<br/><strong>Live in Production</strong></sub> |
| **Book Personae**<br/><sub>Independent AI Product</sub> | Upload PDF / EPUB / TXT / MD to distill author &amp; main character AI personas that converse in authentic voice with expandable grounded citations; per-account isolated bookshelves and BYOK privacy. Dogfooded daily to interrogate long-form technical books I am reading (such as Bojie Li's *AI Agents in Depth*). | <sub>Full-Stack Web · RAG<br/>Persona Distillation<br/>[Live App ↗](https://bookpersonae.dewyue.com) · [Repo ↗](https://github.com/Dewyue/book-personae)</sub> |

</details>

<details>
<summary><strong>关键工程决策（人真正拉开差距的地方）</strong> &nbsp;<sub>02 · 5 个取舍</sub></summary>

<br/>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/decisions-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/decisions-zh-light.svg" />
    <img src="./assets/decisions-zh-light.svg" alt="架构取舍 / 解耦评测 / 安全兜底 / 数据飞轮" width="100%" />
  </picture>
</p>

1. **独立轻服务 + 确定性事务代码，拒绝过早重耦合与框架堆砌**
   > 面对 46 模块存量 Java/Spring CRM，没有盲目重写旧系统，也没有在流程可控阶段硬上重型编排框架，而是选择 `FastAPI + SQLite` 独立部署，用显式数据库事务 + 复合幂等键（`批次 + 版本 + 学员 + 事项`）控状态。同时本机编译并用 H2 实测了存量 CRM 任务接口，据此写出零侵入的 SSO 与企微对接契约——确保主业务数据零锁死，故障时 5 分钟一键总闸回退。
2. **坚持两层意图架构（5 类动作路由 × 14 个诊断切片），拒绝盲目照搬 70+ 意图树**
   > 明确拒绝把前端电销 70+ 细分意图树照搬到后端学服，顶层路由收敛为 5 个可执行动作（`knowledge / crm / clarify / human / direct`），下挂 14 个业务二级切片仅作评测归因与精排。在全程锁闭的 80 题 Holdout 盲测上，5 类 F1 全面提升（主标签 +20.0 pp 至 71.2%，P50 延迟 0.59s），确定性护栏 5/5 命中、0 次误伤。
3. **解耦检验 RAG 检索层与生成层，戳破「高命中率」虚假繁荣**
   > 在 58 道真实脱敏 `knowledge` 题上，表面命中率高达 `87.9%`，但通过「实时检索 vs Oracle 知识库」解耦对照实测证明：大模型在找对文档（直接可用率 90%）和零命中拒答（100% 稳妥）时幻觉率均为 0%；真正导致 20.7% 不可用的是 65.5% 的噪声文档污染（试题 PDF 混放政策空间 + 检索词漏词/标点污染）引发的 26.3% 张冠李戴。据此把问题从「盲调 Prompt」转化为检索降噪 + 8 篇 P0/P1 填空式知识库补缺模板（业务填完传云端文档 1 分钟实时生效，无需改代码）。
4. **Fail-Closed 安全底线、按人隔离 OAuth 与 7 类故障降级**
   > 学员 PII 严禁外发外部大模型；权限校验下沉代码与工具层，不靠 Prompt 劝说。每位老师通过 OAuth 设备流独立绑定本人云端权限目录（无共享超级 Token）。名单 `modifyTime` 变更或含异常学籍强制返回 `409`；群发回执不明锁定为 `unknown_receipt` 严禁盲重试；7 类外部依赖故障全部预置本地确定性降级方案，并配合防公式注入 CSV 导出与全链路操作审计。
5. **用现场渠道事实纠偏方案，用「多气泡偏好对」解决话术机器味**
   > 销冠大脑项目中，蹲点发现一线真实动作是「先电话、后个人微信跟进」，及时叫停了与业务错配的企微监听方向；并把「AI 话术太官方」转化为可训练的 `(脱敏上下文, AI 官方稿 Rejected, 真人多气泡连发 Chosen)` 对照飞轮（客户端 30–60 秒未采纳自动脱敏捕获 + 销冠盲测验收），打通从短期 Prompt 规范到长期 Few-Shot / DPO 的演进路径。

<sub>完整架构与工程复盘见 [工程综述 · dewyue.com/overview ↗](https://www.dewyue.com/overview)</sub>

</details>
<details>
<summary><sub>EN · Key Engineering Decisions (Where Humans Matter Most) &nbsp;·&nbsp; 5 Decisions</sub></summary>

<br/>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/decisions-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/decisions-en-light.svg" />
    <img src="./assets/decisions-en-light.svg" alt="Architecture / Evals / Safety / Flywheel" width="100%" />
  </picture>
</p>

1. **Decoupled Service &amp; Plain Deterministic Code Over Premature Orchestration**
   > Built the workbench as an independent `FastAPI + SQLite` service with explicit DB transactions and composite idempotency keys (`batch + version + student + task`) rather than coupling directly to a 46-module legacy Java/Spring CRM or forcing heavy agent frameworks before branching complexity required it. Verified legacy CRM task APIs locally against H2 first, then authored a clean read-only SSO &amp; IM integration contract — keeping zero writes in core legacy databases and guaranteeing a 5-minute full killswitch rollback.
2. **2-Tier Intent Taxonomy (5 Action Routes × 14 Diagnostic Slices) vs. Over-Fragmented Trees**
   > Explicitly refused to mirror sales' 70+ intent tree in post-sales ops. Locked top-level routing to 5 operational actions (`knowledge / crm / clarify / human / direct`) while keeping 14 secondary slices strictly for eval attribution and retrieval ranking — boosting locked Holdout primary accuracy by +20.0 pp (71.2%) with sub-second P50 latency (~0.59s) and 0 false positives across deterministic guardrail overrides.
3. **Decoupling Retrieval from Generation in RAG (Exposing "False Prosperity")**
   > On 58 real de-identified knowledge queries, raw hit rate looked high (`87.9%`), yet decoupled live-vs-Oracle testing proved 0% LLM hallucination on grounded hits (90% directly usable) and 0% on zero-hit abstentions (100% safe abstain) — while 65.5% noisy retrieval hits (mixed exam PDFs polluting the policy space + missing domain keywords) caused 26.3% misattribution hallucinations. Fixed the true bottleneck via query denoising, exclusion filters, and 8 fill-in-the-blank P0/P1 KB templates that go live in 1 minute without code changes.
4. **Fail-Closed Security, Per-User OAuth Isolation &amp; 7-Mode Degradation**
   > Zero student PII leaves the boundary to external LLMs; permissions live in code/tool layers (never prompt-only). Each teacher binds their own cloud workspace via isolated per-account OAuth device-flow directories (zero shared god-token). Stale roster `modifyTime` changes or unverified rows force HTTP `409`; ambiguous bulk-send receipts lock as `unknown_receipt` (never blind retry); 7 failure classes automatically degrade to local deterministic templates or raw KB excerpts.
5. **Channel Reality &amp; Bubble-Split Preference Engineering in Sales AI**
   > Caught during on-site shadowing that real reps call first and message on personal IM — avoiding wasted months on mismatched sidebar integrations. Turned the top complaint (*"AI sounds too corporate"*) into a structured `(Context, Rejected AI, Chosen Human Bubbles)` schema with passive 30–60s capture, driving immediate prompt gains and long-term Few-Shot / DPO assets.

<sub>Full architecture notes at [Engineering Overview · dewyue.com/en/overview ↗](https://www.dewyue.com/en/overview)</sub>

</details>

<details>
<summary><strong>我的 FDE 交付方法论与技术底座</strong> &nbsp;<sub>03 · MySQL · Seedance 2.0 · 小红书</sub></summary>

<br/>

1. **蹲点翻真单，绝不问「你们 SOP 是什么」**
   > 用自建的<strong>《摸业务 SOP 五问清单》</strong>带主管 30 分钟过 10–20 个近期真单（触发入口 → Read Tools → Write Tool Schema → 升级路由 → 工具层 RBAC 与人工确认红线），3–5 天同步产出真实架构与首批 Eval 测试集。
2. **拆分「流程 / 数字化 / 模型」，数据没打通前敢于说「先不做 AI」**
   > 绝不在三张对不齐的表上面硬套智能体；先收口数据源与单一事实源，划死<strong>「不做清单」</strong>，选一条两周可验证的垂直主线打穿 MVP。
3. **评测驱动开发（EDD）与诚实净工时 ROI 台账**
   > 上线前先锁定硬门槛（零越权、零未经授权外发、零关键政策编造），走「离线盲测 → 旁路对照 → 小范围人工确认试点」三步；算收益时扣除审核、改稿、转人工、返工与运维工时，只认真实净节省工时。
4. **以 MySQL 为转型第一站 + 人工 Code Review**
   > 系统学完整本 **MySQL** 教材并刷完整套习题打下扎实的关系型数据建模底子，进而拓展至 `Python / FastAPI / TypeScript / React / Astro / SQLite` 实战交付，坚持对 AI 生成代码做独立架构与安全审查、配齐自动化测试，严守「先本地预览、确认后再上线」。
5. **大模型一线实践底子**
   > 在**字节跳动**深度参与**即梦 AI 视频大模型（Seedance 2.0）**的多模态 Prompt Engineering（该模型训练发布后因强悍能力引发国内外广泛热议），在**小红书**负责大模型语料标注体系搭建与 badcase 治理。

</details>
<details>
<summary><sub>EN · My FDE Delivery Methodology &amp; Technical Foundations &nbsp;·&nbsp; MySQL · Seedance 2.0 · Xiaohongshu</sub></summary>

<br/>

1. **Shadow Real Cases, Never Ask "What's Your SOP?"**
   > Run a 5-Question Pre-Architecture Audit over 10–20 real recent cases (*Trigger → Read Tools/Tables → Write Schema → Stalling/Escalation → Tool-Layer RBAC &amp; HITL*). Produces both the real system boundary and the first Eval set in 3–5 days.
2. **Separate Process, Digitization, and AI**
   > Classify every pain point into *Process / Digitization / Model*. Push back on "AI-first" when three underlying tables don't align; lock an explicit Non-Goals list and slice a 2-week verifiable vertical MVP.
3. **Evaluation-Driven Development (EDD) &amp; Honest Net-ROI Ledger**
   > Lock zero-tolerance safety gates before launch (0% privilege leak, 0% unauthorized external send, 0% critical policy fabrication); measure net minutes saved after subtracting review, edit, fallback, and rework overhead.
4. **Relational Roots (MySQL First) &amp; Reviewed Full-Stack Delivery**
   > Started my engineering transition by studying an entire **MySQL** textbook cover-to-cover and completing the full problem set to build genuine relational data fluency, then expanded into `Python / FastAPI / TypeScript / React / Astro / SQLite` with manual code review over AI-assisted code, automated tests, and a *local-preview-before-ship* discipline.
5. **Foundation Model &amp; Data Experience**
   > Contributed to multimodal Prompt Engineering for **ByteDance's Jimeng AI Seedance 2.0** video model (which drew widespread domestic and international acclaim upon release), and worked on LLM corpus guidelines and badcase triage at **Xiaohongshu**.

</details>

<details>
<summary><strong>正在精读与代码之外</strong> &nbsp;<sub>04 · 深入理解 AI Agent · 书中人</sub></summary>

<br/>

- **正在精读**
  > 李博杰《深入理解 AI Agent：设计原理与工程实践》——重点把书里的 Harness 工程（模型之外的竞争力）、观察/动作空间边界与护栏编排对照印证到一线 FDE 生产系统里，也顺手丢进了自己做的 [书中人 ↗](https://bookpersonae.dewyue.com) 里边问边读。
- **代码之外**
  > [个人名片 ↗](https://intro.dewyue.com/) &nbsp;·&nbsp; [在线简历 ↗](https://www.dewyue.com/resume) &nbsp;·&nbsp; [完整作品 ↗](https://www.dewyue.com/projects) &nbsp;·&nbsp; [潜水 · 街舞 · 攀岩 · 观影与咖啡 ↗](https://www.dewyue.com/interests) — *Just do it, Just Dewy.*

</details>
<details>
<summary><sub>EN · Currently Reading &amp; Beyond Code &nbsp;·&nbsp; AI Agents in Depth · Book Personae</sub></summary>

<br/>

- **Currently Reading**
  > Bojie Li, *AI Agents in Depth: Design Principles and Engineering Practices* (*深入理解 AI Agent：设计原理与工程实践*) — cross-checking Harness engineering, observation/action space boundaries, and guardrail orchestration directly against production FDE systems, and dogfooding it inside [Book Personae ↗](https://bookpersonae.dewyue.com) as a citation-backed study companion.
- **Beyond Code**
  > [Card · intro.dewyue.com ↗](https://intro.dewyue.com/) &nbsp;·&nbsp; [Online Resume ↗](https://www.dewyue.com/en/resume) &nbsp;·&nbsp; [Full Portfolio ↗](https://www.dewyue.com/en/projects) &nbsp;·&nbsp; [Scuba/Free Diving · Street Dance · Climbing · Cinema &amp; Coffee ↗](https://www.dewyue.com/en/interests) — *Just do it, Just Dewy.*

</details>

<p>
  <a href="https://intro.dewyue.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/topo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/topo-light.svg" />
      <img src="./assets/topo-light.svg" alt="© 2026 王悦 · Dewy — 上海，中国 · Just do it, Just Dewy · dewyue.com" width="100%" />
    </picture>
  </a>
</p>
