# Dewy · dewyue.com

[![Website](https://img.shields.io/badge/Website-dewyue.com-0a4fd8?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com)
[![Start Here](https://img.shields.io/badge/Start_Here-工程综述与方法论-1e4b8f?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/overview)
[![Projects](https://img.shields.io/badge/Projects-代表实践与作品-3b5370?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/projects)
[![Resume](https://img.shields.io/badge/Resume-在线简历-48484a?style=flat-square&labelColor=1d1d1f)](https://www.dewyue.com/resume)

**驻场 FDE · AI · 产品 · 设计 · 工程师**

> 进到企业一线看真实流程，分清真需求和伪需求、先画好不做清单，再亲手把克制好用、经得起评测和故障考验的 AI 工具写出来，交到业务手里每天用起来。

🌐 [dewyue.com](https://www.dewyue.com) · [English Site](https://www.dewyue.com/en) · 📖 [工程综述与方法论](https://www.dewyue.com/overview) · 📄 [在线简历](https://www.dewyue.com/resume) · [![Email](https://img.shields.io/badge/Email-iKevinAyuso%40163.com-e8effc?style=flat-square&labelColor=0a4fd8)](mailto:iKevinAyuso@163.com)

---

### 核心系统与代表产品

| 系统 / 产品 | 一句话与核心实测成果 | 技术栈与状态 |
| :--- | :--- | :--- |
| **学服工作台**<br/><sub>驻场 FDE · 端到端交付</sub> | 教育 toB 教务与班主任双主线 AI 工作台（三角色 RBAC + 横向强隔离，两段式双模型流水线 + 7 类故障降级）。200 题脱敏盲测 **Dev +32.5 pp / Holdout +20.0 pp**（P50 0.59s），58 题解耦 RAG 评测 **0% 越权/PII 泄露**。 | `Python · FastAPI`<br/>`SQLite · OAuth CLI`<br/>`内部生产运行` |
| **销冠大脑**<br/><sub>驻场 FDE · 产品与数据飞轮</sub> | 高客单教育销售实时辅助（销冠话术 / 相似案例 / 权威政策）。跟岗纠偏放弃错配监听方案，落地 `K01–K10` **多气泡偏好飞轮（Rejected vs Chosen）**、30–60s 被动回流与 1–3 分制销冠盲测。 | `现场调研 · EDD`<br/>`偏好 Schema / DPO`<br/>`一线试点回流` |
| **企业经营参谋与中台**<br/><sub>驻场 FDE · 产品与设计系统</sub> | 教育 toB 人事/财务数字化中台 + **角色权限受控的智能问数 / 经营参谋 Agent**（鉴权查数 → 局势判断 → 人工确认督办），并将多品牌 Soft Bento 规范沉淀进 Figma 组件与 Cursor Skills。 | `FastAPI · RBAC Agent`<br/>`Figma · Cursor Skills`<br/>`内部生产运行` |
| **书中人（Book Personae）**<br/><sub>独立 AI 产品</sub> | 上传 PDF / EPUB / TXT / MD 蒸馏作者与主角 AI 分身，按原著声口流式对话并**展开原文引用**（账号隔离 + BYOK）。日常用来深读技术书。 | `全栈 Web · RAG`<br/>[在线体验](https://bookpersonae.dewyue.com) · [仓库](https://github.com/Dewyue/book-personae) |

---

<details>
<summary><strong>关键工程决策（5 个架构、评测与安全取舍）</strong> — 点击展开</summary>

<br/>

![Architecture](https://img.shields.io/badge/架构取舍-独立部署_%2F_零侵入旧_CRM-0a4fd8?style=flat-square&labelColor=1d1d1f)
![Evals](https://img.shields.io/badge/解耦评测-Dev_%2F_Holdout_%2F_Oracle_RAG-1e4b8f?style=flat-square&labelColor=1d1d1f)
![Safety](https://img.shields.io/badge/安全与兜底-Fail--Closed_%2F_个人_OAuth_%2F_5_分钟回退-3b5370?style=flat-square&labelColor=1d1d1f)
![Flywheel](https://img.shields.io/badge/数据飞轮-多气泡_Rejected_vs_Chosen-48484a?style=flat-square&labelColor=1d1d1f)

1. **独立轻服务 + 确定性事务代码，拒绝过早重耦合与框架堆砌** — 面对 46 模块存量 Java/Spring CRM，选择 `FastAPI + SQLite` 独立部署与复合幂等键控状态；本机 H2 实测存量接口后输出零侵入 SSO/企微契约，保证主库零写入与**5 分钟一键回退**。
2. **两层意图架构（5 类动作路由 × 14 个诊断切片）** — 拒绝照搬前端电销 70+ 意图树，顶层收敛为 5 个动作路由（`knowledge / crm / clarify / human / direct`）；锁闭 Holdout 主标签 **+20.0 pp** 至 71.2%（P50 0.59s），确定性护栏 **5/5 命中、0 误伤**。
3. **解耦检验 RAG 检索层与生成层，戳破「高命中率」虚假繁荣** — 58 题实时检索 vs Oracle 对照证明大模型在找对文档（直接可用率 90%）和零命中拒答时**幻觉率均为 0%**，真正根因是 **65.5% 噪声文档污染**导致的 26.3% 张冠李戴；通过检索降噪 + 8 篇填空式 P0/P1 补缺模板（上传云端 1 分钟生效）根治。
4. **Fail-Closed 安全底线、按人隔离 OAuth 与 7 类故障降级** — 学员 PII 严禁外发大模型；权限下沉代码与工具层；按老师独立 OAuth 设备流隔离权限（无超级 Token）；名单 `modifyTime` 变更强制返回 `409`；回执不明锁 `unknown_receipt` 严禁盲重试；7 类依赖故障全量自动降级。
5. **用现场渠道事实纠偏方案，用「多气泡偏好对」解决话术机器味** — 蹲点发现销售真实路径是「先电话、后个人微信」，及时叫停错配的企微监听方向；把「太官方」转化为 `(脱敏上下文, Rejected 官方稿, Chosen 2–4 条短气泡)` 飞轮与盲测验收。

> 完整架构图与细节见 [工程综述（dewyue.com/overview）](https://www.dewyue.com/overview)

</details>

<details>
<summary><strong>FDE 交付方法论、MySQL 底座与大模型经历（字节即梦 Seedance 2.0 / 小红书）</strong> — 点击展开</summary>

<br/>

- **1. 蹲点翻真单，绝不问「你们 SOP 是什么」**：用自建《摸业务 SOP 五问清单》带主管 30 分钟过 10–20 个近期真单（触发 → Read Tools → Write Schema → 升级路由 → 工具层 RBAC/HITL），3–5 天同步产出真实边界与首批 Eval 集。
- **2. 拆分「流程 / 数字化 / 模型」**：三张表没对齐前敢于先不做 AI；先收口单一事实源、划死「不做清单」，选一条两周可验证的垂直主线打穿 MVP。
- **3. 评测驱动开发（EDD）与诚实净工时 ROI 台账**：上线前先锁死安全红线（零越权、零未经授权外发、零关键政策编造）；算收益时扣除审核、改稿、转人工、返工与运维工时，只认**真实净节省工时**。
- **4. 以 MySQL 为转型第一站 + 人工 Code Review**：系统学完整本 **MySQL** 教材并刷完整套习题打下扎实的关系型数据建模底子，进而拓展至 `Python / FastAPI / TypeScript / React / Astro / SQLite` 实战交付，坚持人工审查代码、配齐自动化测试与先本地预览再上线。
- **5. 大模型一线经历**：在**字节跳动**深度参与**即梦 AI 视频大模型（Seedance 2.0）**的多模态 Prompt Engineering（该模型训练发布后凭借强悍能力引发国内外广泛热议），在**小红书**负责大模型语料标注体系搭建与 badcase 治理。

</details>

<details>
<summary><strong>🌐 English Version</strong> — click to expand on this page</summary>

<br/>

**FDE · AI · Product · Design · Engineer**

> I work on-site with real teams to separate genuine operational bottlenecks from surface wishes, lock clear non-goals, and build calm, tested AI tools people actually rely on every day — grounded in field discovery, decoupled evals, fail-closed guardrails, and honest scoping.

🌐 [dewyue.com/en](https://www.dewyue.com/en) · 📖 [Engineering Overview](https://www.dewyue.com/en/overview) · 📄 [Online Resume](https://www.dewyue.com/en/resume) · 🧩 [Selected Work](https://www.dewyue.com/en/projects)

| System / Product | Core Scope & Verified Outcomes | Stack & Status |
| :--- | :--- | :--- |
| **Student Ops AI Workbench**<br/><sub>On-Site FDE · End-to-End</sub> | Dual-track B2B EdTech production workbench (3-role RBAC + horizontal isolation, 2-stage dual-model pipeline, 7 fallback modes). **+32.5 pp Dev / +20.0 pp locked Holdout** routing accuracy (200 cases, 0.59s P50), **0% PII/privilege leakage** across 58 decoupled RAG evals. | `Python · FastAPI`<br/>`SQLite · OAuth CLI`<br/>`Live in Production` |
| **Top-Sales AI Brain**<br/><sub>On-Site FDE · Product & Data Flywheel</sub> | High-ticket education sales co-pilot (Reply Suggestions, Similar Deals, Policy Citations). Killed mismatched IM-wiretapping via shadowing; built `K01–K10` **bubble-split preference flywheel (`Rejected` vs `Chosen`)**, 30–60s passive capture, and blind top-rep evals. | `Field Discovery · EDD`<br/>`Preference Schema / DPO`<br/>`On-Site Rollout` |
| **Enterprise Ops Advisor & Back-Office**<br/><sub>On-Site FDE · Product & Design Systems</sub> | HR/finance digitization + **role-permissioned natural-language Ops Advisor Agent** (data-layer RBAC → live query → brief → human-confirmed dispatch). Unified multi-brand Soft Bento UI in Figma + Cursor Skills. | `FastAPI · RBAC Agent`<br/>`Figma · Cursor Skills`<br/>`Live in Production` |
| **Book Personae**<br/><sub>Independent AI Product</sub> | Upload PDF / EPUB / TXT / MD to distill author & character AI personas with **expandable grounded citations** and BYOK privacy. Dogfooded daily on technical books. | `Full-Stack Web · RAG`<br/>[Live App](https://bookpersonae.dewyue.com) · [Repo](https://github.com/Dewyue/book-personae) |

- **Key Decisions**: Independent `FastAPI + SQLite` service with 5-minute killswitch rollback over legacy CRM coupling; 2-tier intent taxonomy (5 action routes × 14 diagnostic slices); decoupled live-vs-Oracle RAG eval proving 0% LLM hallucination on grounded hits & fixing 65.5% noisy retrieval; fail-closed per-user OAuth & HTTP `409` staleness locks; bubble-split preference flywheel.
- **Foundations & Background**: Started my engineering transition by studying an entire **MySQL** textbook cover-to-cover with the full problem set; contributed multimodal Prompt Engineering to **ByteDance's Jimeng AI Seedance 2.0** video model (widely acclaimed domestically and internationally upon release) and LLM corpus/badcase workflows at **Xiaohongshu**.
- **Currently Reading**: Bojie Li, *AI Agents in Depth* (*深入理解 AI Agent：设计原理与工程实践*), dogfooded daily inside [Book Personae](https://bookpersonae.dewyue.com).

</details>

---

- **📚 正在精读**：李博杰《深入理解 AI Agent：设计原理与工程实践》——把 **Harness 工程与护栏编排**对照印证到生产交付里，顺手丢进 [书中人](https://bookpersonae.dewyue.com) 边问边读。
- **🌊 代码之外**：[在线简历](https://www.dewyue.com/resume) · [完整作品](https://www.dewyue.com/projects) · [潜水 · 街舞 · 攀岩 · 观影与咖啡](https://www.dewyue.com/interests) — *Just do it, Just Dewy.*
