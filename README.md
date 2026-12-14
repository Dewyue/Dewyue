<p>
  <a href="https://www.dewyue.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img src="./assets/hero-light.svg" alt="王悦.Dewy — FDE · AI · 产品 · 设计 · 工程师" width="100%" />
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

> I work directly with real teams to separate genuine operational bottlenecks from surface wishes, lock clear non-goals, and build calm, tested AI tools people actually rely on every day — grounded in field discovery, decoupled evals, fail-closed guardrails, and honest scoping.

<sub>[dewyue.com/en ↗](https://www.dewyue.com/en) &nbsp;·&nbsp; [intro.dewyue.com ↗](https://intro.dewyue.com/) &nbsp;·&nbsp; [Engineering Overview ↗](https://www.dewyue.com/en/overview) &nbsp;·&nbsp; [Online Resume ↗](https://www.dewyue.com/en/resume) &nbsp;·&nbsp; [Selected Work ↗](https://www.dewyue.com/en/projects)</sub>

</details>

---

<details>
<summary><strong>核心系统与代表产品</strong> &nbsp;<sub>01 · 4 个系统</sub></summary>

<br/>

| 系统 / 产品 | 业务架构、工程深度与实测成果 | 技术栈与状态 |
| :--- | :--- | :--- |
| **学服工作台 & 跨部门 RAG / BI MCP**<br/><sub>独立 FDE · 四仓隔离端到端交付</sub> | 教育 toB 企微生产级 AI 协同体系（工作台 + 独立公司级多部门 RAG + 独立只读 BI MCP + 知识库四仓严格隔离，前后端三角色 RBAC 强隔离 + 多业务线工作区 + 单自然人多工作号池解耦）：① **教务与通知主线** — 6 所合作高校官网通知自动抓取解读与日历筛选、多来源云端在线名单实时合表、并行 LLM 双任务 + 名单词表锚定结构化圈人（按年级正负向缴费过滤）、实网联调存量 CRM 4 条主链路、轻量跨班授权与逐人排除留痕；② **班主任全流程协同** — 企微免密扫码/侧边栏、扫全群防漏 `@`、本地零出域 RapidOCR 识图圈人（空载 0 MB）、7 阶段报考进度跟进、自考科目折抵分析、AI 回复助手（一键/批量已回复 + 接入独立 RAG 熔断与引用守卫）及站内全员建议反馈闭环。<br/><sub><strong>实测证据</strong> · 200 题脱敏多轮评测 Dev +32.5 pp / Holdout +20.0 pp（P50 0.59s）；58 题解耦 RAG 归因后拆出独立 RAG 服务（四层 <code>PrivacyGate</code> 物理零准入 A 类名单、双层 ACL、FTS5 P50 0.42ms、25 项单测 + 10/10 脱敏评测）与独立只读 BI MCP（零 PII、AEAD 对齐、7 项单测）；工作台落地四道自动化机械门禁、AEAD 令牌加密、83 项自动化单测与一键 SSH <code>flock</code> 零中断热更新。</sub> | <sub>Python 3.12 · FastAPI<br/>SQLite WAL · FTS5 RAG<br/>Read-Only MCP · AEAD<br/><strong>内部生产运行</strong></sub> |
| **销冠大脑（销售 AI 提效）**<br/><sub>独立 FDE · 产品提案与数据飞轮</sub> | 面向高客单教育销售的实时辅助与话术飞轮，覆盖销冠话术、相似成交案例、权威政策出处三大模块。跟岗第 2 天即基于合规与渠道事实否决「强接企微侧边栏 / 监听个人微信」误判，收敛为零侵入旁路助手；针对「AI 话术太官方」核心痛点，设计覆盖 10 个转化卡点（`K01–K10`）的五字段多气泡脱敏偏好 Schema（`Rejected` 官方稿 vs `Chosen` 真人 2–4 条短气泡连发 + 配图动作）、去官话规范、30–60 秒未采纳被动回流机制（反哺 Few-Shot / DPO），以及 1–3 分制销冠盲测与报考政策冲突校验。 | <sub>现场调研 · EDD<br/>偏好 Schema / DPO<br/>销冠盲测 A/B<br/><strong>一线试点回流</strong></sub> |
| **企业经营参谋 Agent 与中台**<br/><sub>驻场 FDE · 产品与设计系统</sub> | 教育 toB 数字化中台 + 权限受控智能问数：将分散的人事/财务表格汇总入库，推进兼职教师多模板合同标准化与可封表、可审计财务流水线；落地角色权限受控的智能问数 / 经营参谋 Agent（数据层鉴权 → 查真实业务数据 → 局势判断 → 人工确认后拟派督办）。统一多品牌 Soft Bento 工作台，并将视觉与验收口径沉淀进 Figma 组件 + Cursor Skills。 | <sub>FastAPI · RBAC Agent<br/>Figma 设计系统<br/>Cursor Skills<br/><strong>内部生产运行</strong></sub> |
| **书中人（Book Personae）**<br/><sub>独立 AI 产品</sub> | 上传 PDF / EPUB / TXT / MD，自动识别作者与主要角色并蒸馏为可对话的 AI 分身，按原著声口流式回答并展开原文引用；按账号隔离书架、自带密钥。日常直接拿它把正在精读的长篇技术书（如李博杰《深入理解 AI Agent》）蒸馏成可随时追问的作者分身辅助深读。 | <sub>全栈 Web · RAG<br/>角色分身蒸馏<br/>[在线体验 ↗](https://bookpersonae.dewyue.com) · [仓库 ↗](https://github.com/Dewyue/book-personae)</sub> |

</details>
<details>
<summary><sub>EN · Flagship Systems &amp; Products &nbsp;·&nbsp; 4 Systems</sub></summary>

<br/>

| System / Product | Architecture, Engineering Depth &amp; Verified Outcomes | Stack &amp; Status |
| :--- | :--- | :--- |
| **Student Ops AI Workbench, RAG &amp; BI MCP**<br/><sub>Solo FDE · 4-Repo End-to-End</sub> | Enterprise-IM B2B EdTech production AI suite (strict 4-repo isolation across Workbench, standalone Multi-Dept RAG, Read-Only BI MCP, and Knowledge Base; 3-role RBAC + multi-track workspaces + per-person multi-account pool switching): ① **Academic Ops &amp; Broadcasts** — automated official notice crawler/interpreter across 6 partner universities with calendar filtering, multi-source live roster merging, parallel dual-LLM tasks grounded in live roster vocabulary (grade-scoped tuition filtering), 4 live legacy-CRM pipelines, lightweight cross-class permissions, and per-student exclusion audits; ② **Advisor End-to-End Workflows** — passwordless enterprise-IM QR login &amp; sidebar JS-SDK, missed-mention scans, local zero-egress RapidOCR subprocesses (0 MB idle), 7-stage enrollment tracking, self-study course offset analysis, AI reply assistant (batch mark-replied + circuit-broken RAG citations), and an in-product feedback/upvote loop.<br/><sub><strong>Verified</strong> · +32.5 pp Dev / +20.0 pp locked Holdout routing (200 cases, 0.59s P50); decoupled 58-case RAG attribution led to a standalone RAG service (4-layer <code>PrivacyGate</code> with zero PII admission, dual ACL, FTS5 P50 0.42ms, 25 tests + 10/10 evals) and a standalone zero-PII BI MCP server (aligned AEAD, 7 tests); workbench runs 4 automated quality gates, 83 automated tests, AEAD token encryption, and one-command SSH <code>flock</code> zero-downtime deploys.</sub> | <sub>Python 3.12 · FastAPI<br/>SQLite WAL · FTS5 RAG<br/>Read-Only MCP · AEAD<br/><strong>Live in Production</strong></sub> |
| **Top-Sales AI Brain**<br/><sub>Solo FDE · Product &amp; Data Flywheel</sub> | Real-time conversion co-pilot &amp; preference flywheel for high-ticket education sales across three modules: *Reply Suggestions*, *Similar Deal Cases*, and *Verified Official Policy Citations*. Killed non-compliant IM-wiretapping proposals early via field shadowing; designed a 5-field anonymized bubble-split schema (`Rejected` corporate AI draft vs. `Chosen` 2–4 natural human bubbles + media action) across 10 conversion bottlenecks (`K01–K10`), a zero-corporate-speak spec, a passive 30–60s non-adoption capture flywheel for Few-Shot / DPO tuning, and blind 1–3 top-rep evaluations with policy-conflict verification guards. | <sub>Field Discovery · EDD<br/>Preference Schema / DPO<br/>Blind A/B Eval<br/><strong>Frontline Rollout</strong></sub> |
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

1. **四仓严格隔离 + 零侵入实网闭环 + 工程门禁体系，拒绝过早重耦合与重复造轮子**
   > 面对 46 模块存量 Java/Spring CRM，以 `FastAPI + SQLite WAL` 模块化独立部署、零写入旧生产库并保留 5 分钟总闸回退，同时实网打通存量 CRM 4 条主链路与独立企微自建应用，并对内部已有打通的业务线显式提示「不重复造轮子」。随着多部门协作扩展，将**工作台、公司级多部门 RAG、跨部门只读 BI MCP、知识库**拆为四仓严格隔离（纯 HTTP JSON 契约、零共享业务库），并建立四道自动化机械门禁（零未用导入 / 密钥防漏 / 前端大白话与 DOM-JS 校验 / 路由权限覆盖率棘轮）、`--auto` 增量挑测与一键 SSH `flock` 零中断发布流水线。
2. **坚持两层意图架构（5 类动作路由 × 14 个诊断切片）与词表锚定并行 LLM 拆任务**
   > 明确拒绝把前端电销 70+ 细分意图树照搬到后端学服，顶层路由收敛为 5 个可执行动作（`knowledge / crm / clarify / human / direct`），下挂 14 个业务二级切片仅作评测归因与精排，80 题锁闭 Holdout 主标签提升 +20.0 pp 至 71.2%（P50 0.59s）。在通知精准圈人上，将「目标对象/缴费过滤」与「学生文案拟稿」拆为并行双 LLM 任务，并把合并名单真实词表（年级/院校/专业/缴费状态）注入结构化约束，彻底消除跨年级缴费子句串扰。
3. **解耦检验 RAG 检索层与生成层，并沉淀为独立公司级多部门只读 RAG 服务**
   > 在 58 道真实脱敏 `knowledge` 题上，表面命中率高达 `87.9%`，但「实时检索 vs Oracle 知识库」解耦实测证明：找对文档与零命中拒答时模型幻觉率均为 0%，真正症结是 65.5% 噪声污染引发的 26.3% 张冠李戴。据此除交付 8 篇 P0/P1 填空式知识库补缺模板外，进一步将检索独立建仓落地为公司级多部门 RAG：强制四层 `PrivacyGate`（A 类学员名单物理零准入）、双层租户/角色 ACL、多格式解析（`.docx/.pdf/.pptx/.md/.xlsx` 列白名单）与目录差量对账，FTS5 词法基线 `P50 0.42ms`（25 项单测 + 10/10 脱敏评测 + 2/2 隐私陷阱拦截），以超时熔断与出处守卫接入工作台。
4. **零出域本地 OCR、一人多号权限解耦与安全评审级纵深防护**
   > 在 ~1.74 GiB 轻量主机以短生命周期子进程部署本地 `RapidOCR`（空载 0 MB 内存、名单原图零出域），强制隔离点名名单图并仅抽无隐私特征路由；否决「全员开主管权」，拆为多业务线共享工作区 + 单自然人多工作号池免验证码切换 + 轻量跨班发通知权限开关。按企业安全评审标准落地 `SecretStr` 阅后即焚密码、跨仓对齐的 `enc:v1` AEAD 令牌落盘加密、`__Host-` 哈希会话、禁重定向防 SSRF、双层真实 IP 限流、全写 CSRF 与严格 CSP、SHA-256 确认防篡改门禁（`409`）、双人复核拦截自审、7 类故障降级与 **115 项跨仓自动化单测**（工作台 83 + RAG 25 + BI MCP 7）。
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

1. **Strict 4-Repo Isolation, Zero-Intrusion Pipelines &amp; Automated Release Gates**
   > Modularized the workbench as an independent `FastAPI + SQLite WAL` service with zero writes in the 46-module legacy Java/Spring CRM and a 5-minute full killswitch rollback, closing 4 live legacy-CRM pipelines and an independent enterprise-IM app while explicitly refusing to rebuild tracks already automated internally. As cross-department scope grew, isolated **Workbench, Multi-Dept RAG, Read-Only BI MCP, and Knowledge Base** into 4 separate repos (HTTP JSON contracts only, zero shared business DBs), backed by 4 mechanical quality gates (AST import lint, secret scanner, UI/DOM/JS checks, route-auth coverage ratchet), `--auto` selective testing, and one-command SSH `flock` zero-downtime hot-reload deploys.
2. **2-Tier Intent Taxonomy (5 × 14) &amp; Vocabulary-Grounded Parallel LLM Splitting**
   > Explicitly refused to mirror sales' 70+ intent tree in post-sales ops; locked top-level routing to 5 operational actions (`knowledge / crm / clarify / human / direct`) with 14 diagnostic slices, boosting locked Holdout accuracy +20.0 pp (71.2%, ~0.59s P50). For precision audience targeting, split notice parsing into parallel dual-LLM tasks (structured targeting/tuition filtering vs. student copy drafting) grounded in the merged roster's live vocabulary to eliminate cross-grade clause spillover.
3. **Decoupled RAG Attribution → Standalone Company-Wide Multi-Department RAG Service**
   > On 58 de-identified knowledge queries, decoupled live-vs-Oracle testing proved 0% LLM hallucination on grounded hits and safe abstentions while exposing 65.5% noisy retrieval hits as the root cause. Beyond shipping 8 P0/P1 fill-in-the-blank KB templates, extracted retrieval into a standalone multi-department RAG service featuring a mandatory 4-layer `PrivacyGate` (physical zero admission for PII rosters), pre/post dual tenant &amp; role ACL, multi-format parsing (`.docx/.pdf/.pptx/.md/.xlsx` column allowlists) with folder reconciliation, and an FTS5 lexical baseline at `0.42ms P50` (25 tests + 10/10 evals + 2/2 privacy-trap blocks), wired into the workbench with circuit-breaker fallback &amp; citation guards.
4. **Zero-Egress Local OCR, Permission Decoupling &amp; Security-Review Hardening**
   > Deployed local `RapidOCR` via short-lived subprocesses on a ~1.74 GiB host (0 MB idle, zero third-party cloud OCR) to force-isolate roster screenshots; rejected blanket admin grants in favor of multi-track shared views + per-person multi-account switching + lightweight cross-class notice toggles. Hardened to enterprise IT review standards: `SecretStr` zero-disk passwords, cross-repo aligned `enc:v1` AEAD encrypted tokens at rest, `__Host-` hashed sessions, no-redirect SSRF lock, dual-layer real-IP rate limits, write-method CSRF &amp; strict CSP, SHA-256 tamper-evident confirmation gates (`409`), dual-review self-approval blocks, 7 fallback modes, and **115 cross-repo automated tests** (83 Workbench + 25 RAG + 7 BI MCP).
5. **Channel Reality &amp; Bubble-Split Preference Engineering in Sales AI**
   > Caught during field shadowing that real reps call first and message on personal IM — avoiding wasted months on mismatched sidebar integrations. Turned the top complaint (*"AI sounds too corporate"*) into a structured `(Context, Rejected AI, Chosen Human Bubbles)` schema with passive 30–60s capture, driving immediate prompt gains and long-term Few-Shot / DPO assets.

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

---

<sub>© 2026 王悦 · Dewy &nbsp;·&nbsp; 上海，中国 &nbsp;·&nbsp; Just do it, Just Dewy &nbsp;·&nbsp; [intro.dewyue.com ↗](https://intro.dewyue.com/)</sub>
