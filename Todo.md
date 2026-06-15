# Project Plan: Responsible AI Framework & CivicTwin Demonstrator for Munich

## 🌟 Core Presentation Stance (最重要的汇报立场)
> ❌ **Do NOT say:** "We built an AI agent that solves Munich bureaucracy."
> ✅ **INSTEAD say:** "We designed a responsible AI evaluation framework for Munich citizen services and used CivicTwin as a demonstrator to test how such a framework handles a complex, personalized, citizen-facing AI scenario."

---

## 🎯 Friday Deliverables

| Deliverable | Priority | Content / Description |
| :--- | :--- | :--- |
| **Mission framing** | Must | 问题、目标群体、贡献、为什么不是单纯自动化 |
| **AI governance framework** | Must | 用于评估 Munich AI use cases 的矩阵 |
| **CivicTwin prototype** | Must | 可交互 demo：展示 citizen digital twin、任务分身、地图、官方来源、授权模式 |
| **Architecture diagram** | Must | 系统整体架构：用户层、agent 层、数据层、governance 层 |
| **Use case evaluation** | Must | 用 framework 评估 2-3 个 AI use cases，包括 CivicTwin |
| **Sustainability accounting** | Should | AI 成本 vs 减少出行、纸张、重复咨询 |
| **Risk & mitigation table** | Must | 法律、隐私、公平性、透明性、责任、生态风险 |
| **Final slide deck** | Must | 周五可讲的完整 PPT |
| **Speaking script** | Must | 每个人讲什么，Q&A 怎么答 |
| **Backup screenshots** | Should | 防止 demo 当场打不开的备选方案 |

---

## 1. Framework To-Do (Core of the Project)

### 1.1 Define Framework Purpose
明确 framework 不是为了“推广 AI”，而是为了帮助 Munich 判断：可以做什么 AI、只能辅助人类的 AI、暂时不应该做的 AI、必须有额外监督的 AI。

> **Mission Statement:**
> The framework helps Munich evaluate AI use cases in citizen services according to legal risk, public value, fairness, accountability, transparency, workflow impact, and sustainability.

### 1.2 Define Evaluation Dimensions (7 Dimensions)
*   **Legal Risk:** EU AI Act, GDPR, German administrative law, automated decision-making limits.
*   **Citizen Impact:** 是否影响公共服务获取？是否影响 vulnerable groups？是否可能造成 exclusion？
*   **Fairness & Accessibility:** 语言、国籍、数字能力、残障、移民身份。
*   **Accountability & Human Oversight:** 谁最终负责？AI 是否只是建议？是否有人工复核和申诉路径？
*   **Transparency:** 用户是否知道 AI 在参与？是否显示来源？是否解释推荐理由？
*   **Administrative Value:** 是否减少 caseworker workload？减少重复咨询？提升流程清晰度？
*   **Sustainability:** AI 推理成本、数据存储成本 vs. 减少出行、减少纸张、减少错误提交。

### 1.3 Build Decision Matrix
为每个维度设计 3-5 个 assessment questions（评分标准：Low/Medium/High Risk，或 1-5 分）。最终分类标准：
*   🟢 **Green:** Low-risk, deployable with normal safeguards
*   🟡 **Yellow:** Allowed only as human-assistance
*   🟠 **Orange:** Pilot only with strict monitoring
*   🔴 **Red:** Reject or postpone

> **Key Principle:**
> The higher the impact on legal rights or access to public services, the stronger the need for human oversight and official accountability.

### 1.4 Apply Framework to Use Cases (Evaluate 3 cases)
1.  **AI ticket routing:** Low-Medium risk (主要帮助行政内部分类).
2.  **AI response suggestion for caseworkers:** Medium risk (需要人工确认).
3.  **CivicTwin citizen-facing assistant:** Medium-High risk (涉及个人资料、移民身份、语言、任务推荐).
4.  *(Optional)* **Fully automated decision-making:** High risk/Reject (用来说明边界).

---

## 2. CivicTwin To-Do (The Demonstrator)

> **Positioning:**
> A future-facing demonstrator that tests the framework under a complex, citizen-facing, personalized AI scenario.

### 2.1 Prototype Must-Haves
*   **User Initialization:** 国籍、身份状态、主要行政任务、居住区域、偏好语言。
*   **Consent Modes:**
    *   *Ask-only:* 用户问才回答。
    *   *Proactive:* 授权后主动监测 deadline、官方更新、appointment。
*   **Mission Agents:** Registration agent, Residence permit agent, Tax ID agent, Health insurance / Student support agent, Mobility / Driver / Parking agent。
*   **GIS City Map:** My Needs, Citizen Services, Mobility, Government, Sustainability。
*   **Official Source Panel:** münchen.de links, official service pages, clear source display。
*   **Feedback Module:** Was this process accurate? Was information outdated? Was explanation unclear?

### 2.2 Prototype Honesty (For the Presentation)
汇报时需明确声明边界：
*   当前 demo 使用 static rules，没有真正连接 Munich backend。
*   没有自动预约或自动提交申请。
*   Demo 的核心价值是展示 interaction logic 和 governance risks。
*   真正部署需要：Official API, Identity system, RAG, Audit logs, Human oversight。

---

## 3. Architecture To-Do

建议分为 6 层架构：
1.  **Citizen Interface Layer:** CivicTwin UI, multilingual interface, map, task agents, feedback.
2.  **Consent & Identity Layer:** Profile data, consent mode, data minimization, local vs city-side data, withdrawal of consent.
3.  **AI Agent Layer:** Task classification, retrieval, recommendation, risk warning, explanation generation.
4.  **Official Source Layer:** münchen.de, Bürgerservice, appointment systems, service documents, internal knowledge bases.
5.  **Governance Layer:** Framework score, human oversight, audit logs, appeal path, model monitoring.
6.  **Sustainability Layer:** Energy estimation, reduced travel, reduced paper, reduced repeated visits, lifecycle monitoring.

---

## 4. Sustainability To-Do

区分 **AI for sustainability** 和 **Sustainability of AI**。

> **Principle:** CivicTwin should only be used where the social and administrative value justifies the ecological and governance cost.

| Potential Benefit | Potential Cost |
| :--- | :--- |
| Fewer unnecessary office visits | LLM inference energy |
| Less paper documentation | Server operation & Data storage |
| Fewer repeated applications | Risk of over-personalization |
| Better accessibility | Need for monitoring and audits |
| Reduced caseworker burden | |

---

## 5. Risk & Mitigation To-Do

| Risk | Example | Mitigation |
| :--- | :--- | :--- |
| **Wrong legal guidance** | Wrong residence permit advice | Official sources, disclaimer, human escalation |
| **Privacy risk** | Sensitive migration profile | Data minimization, consent, local storage |
| **Automation bias** | Citizen trusts AI too much | Explain AI limits, show sources |
| **Fairness risk** | Language minorities misunderstood | Multilingual review, simple-language mode |
| **Accountability gap** | Nobody responsible for AI answer | Clear ownership by city department |
| **Ecological cost** | Unnecessary LLM calls | Small models, caching, low-carbon operation |
| **Exclusion** | Digitally weak citizens left behind | Non-digital alternatives remain available |

---

## 6. Four-Day Workshop Plan

*   [ ] **Monday, June 15:** Align project story, finalize core message. Extract dimensions from mission statement. Decide 3 use cases. Check demo gaps. Draft architecture structure.
*   [ ] **Tuesday, June 16:** Build decision matrix. Fill questions. Apply matrix to 3 use cases. Improve demo screenshots. Prepare risk table. Start PPT structure.
*   [ ] **Wednesday, June 17:** Finalize CivicTwin storyline. Add framework results to slides. Create architecture & sustainability slides. Prepare script & assign roles.
*   [ ] **Thursday, June 18:** Full rehearsal. Fix slides. Prepare offline backup. Practice timing. Prepare a strong closing sentence.
*   [ ] **Friday, June 19:** Open demo before presentation. Present framework first -> Show CivicTwin as example -> End with Munich recommendations.

---

## 7. Suggested PPT Structure

1.  **Title:** CivicTwin & Responsible AI Framework for Munich Citizen Services
2.  **Problem:** AI ideas exist, but Munich needs a structured way to decide what should be implemented.
3.  **Mission:** Useful, legal, fair, accountable, transparent, sustainable AI.
4.  **Audience:** DAICE, it@M, decision-makers, caseworkers, citizens.
5.  **Framework Overview & Dimensions**
6.  **Decision Matrix & Use Case Comparison**
7.  **Why CivicTwin?** (As a demonstrator)
8.  **CivicTwin Demo Flow**
9.  **Architecture**
10. **Governance and Consent Model**
11. **Sustainability Assessment**
12. **Risks and Mitigations**
13. **Recommendations & Roadmap**
14. **Final Vision**