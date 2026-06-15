# Project Plan: Responsible AI Framework & CivicTwin Demonstrator for Munich

## Core Presentation Stance
> **Do NOT say:** "We built an AI agent that solves Munich bureaucracy."
> **INSTEAD say:** "We designed a responsible AI evaluation framework for Munich citizen services and used CivicTwin as a demonstrator to test how such a framework handles a complex, personalized, citizen-facing AI scenario."

---

## Friday Deliverables

| Deliverable | Priority | Content / Description |
| :--- | :--- | :--- |
| **Mission framing** | Must | Problem, target audience, contribution, why it is not just basic automation. |
| **AI governance framework** | Must | Matrix for evaluating Munich AI use cases. |
| **CivicTwin prototype** | Must | Interactive demo: showing citizen digital twin, task agents, maps, official sources, and consent modes. |
| **Architecture diagram** | Must | Overall system architecture: user layer, agent layer, data layer, governance layer. |
| **Use case evaluation** | Must | Evaluate 2-3 AI use cases using the framework, including CivicTwin. |
| **Sustainability accounting** | Should | AI costs vs. reduced travel, paper, and repeated inquiries. |
| **Risk & mitigation table** | Must | Legal, privacy, fairness, transparency, accountability, and ecological risks. |
| **Final slide deck** | Must | Complete slide deck ready for the Friday presentation. |
| **Speaking script** | Must | Who presents what, how to handle Q&A. |
| **Backup screenshots** | Should | Fallback plan in case the live demo fails to open. |

---

## 1. Framework To-Do (Core of the Project)

### 1.1 Define Framework Purpose
Clarify that the framework is not meant to "promote AI," but to help Munich decide: what AI is acceptable, what AI should only assist humans, what AI should be avoided for now, and what AI requires extra supervision.

> **Mission Statement:**
> The framework helps Munich evaluate AI use cases in citizen services according to legal risk, public value, fairness, accountability, transparency, workflow impact, and sustainability.

### 1.2 Define Evaluation Dimensions (7 Dimensions)
*   **Legal Risk:** EU AI Act, GDPR, German administrative law, automated decision-making limits.
*   **Citizen Impact:** Does it affect access to public services? Does it affect vulnerable groups? Could it cause exclusion?
*   **Fairness & Accessibility:** Language, nationality, digital literacy, disability, immigration status.
*   **Accountability & Human Oversight:** Who is ultimately responsible? Is the AI merely suggesting? Is there a path for human review and appeal?
*   **Transparency:** Does the user know AI is involved? Are sources displayed? Are reasons for recommendations explained?
*   **Administrative Value:** Does it reduce caseworker workload? Does it reduce repeated inquiries? Does it improve process clarity?
*   **Sustainability:** AI inference costs and data storage costs vs. reduced travel, reduced paper, and reduced incorrect submissions.

### 1.3 Build Decision Matrix
Design 3-5 assessment questions for each dimension (scoring criteria: Low/Medium/High Risk, or 1-5 score). Final classification criteria:
*   **Green:** Low-risk, deployable with normal safeguards.
*   **Yellow:** Allowed only as human-assistance.
*   **Orange:** Pilot only with strict monitoring.
*   **Red:** Reject or postpone.

> **Key Principle:**
> The higher the impact on legal rights or access to public services, the stronger the need for human oversight and official accountability.

### 1.4 Apply Framework to Use Cases (Evaluate 3 cases)
1.  **AI ticket routing:** Low-Medium risk (Mainly helps with internal administrative routing).
2.  **AI response suggestion for caseworkers:** Medium risk (Requires human confirmation).
3.  **CivicTwin citizen-facing assistant:** Medium-High risk (Involves personal data, immigration status, language, and task recommendations).
4.  *(Optional)* **Fully automated decision-making:** High risk/Reject (Used to illustrate boundaries).

---

## 2. CivicTwin To-Do (The Demonstrator)

> **Positioning:**
> A future-facing demonstrator that tests the framework under a complex, citizen-facing, personalized AI scenario.

### 2.1 Prototype Must-Haves
*   **User Initialization:** Nationality, identity status, main administrative tasks, residential area, preferred language.
*   **Consent Modes:**
    *   *Ask-only:* Answers only when the user explicitly asks.
    *   *Proactive:* Actively monitors deadlines, official updates, and appointments after user authorization.
*   **Mission Agents:** Registration agent, Residence permit agent, Tax ID agent, Health insurance / Student support agent, Mobility / Driver / Parking agent.
*   **GIS City Map:** My Needs, Citizen Services, Mobility, Government, Sustainability.
*   **Official Source Panel:** münchen.de links, official service pages, clear source display.
*   **Feedback Module:** Was this process accurate? Was information outdated? Was explanation unclear?

### 2.2 Prototype Honesty (For the Presentation)
Explicitly declare boundaries during the presentation:
*   The current demo uses static rules and is not truly connected to the Munich backend.
*   There are no automated appointments or automated application submissions.
*   The core value of the demo is to showcase interaction logic and governance risks.
*   Actual deployment requires: Official API, Identity system, RAG, Audit logs, Human oversight.

---

## 3. Architecture To-Do

Suggested 6-layer architecture:
1.  **Citizen Interface Layer:** CivicTwin UI, multilingual interface, map, task agents, feedback.
2.  **Consent & Identity Layer:** Profile data, consent mode, data minimization, local vs city-side data, withdrawal of consent.
3.  **AI Agent Layer:** Task classification, retrieval, recommendation, risk warning, explanation generation.
4.  **Official Source Layer:** münchen.de, Bürgerservice, appointment systems, service documents, internal knowledge bases.
5.  **Governance Layer:** Framework score, human oversight, audit logs, appeal path, model monitoring.
6.  **Sustainability Layer:** Energy estimation, reduced travel, reduced paper, reduced repeated visits, lifecycle monitoring.

---

## 4. Sustainability To-Do

Distinguish between **AI for sustainability** and the **Sustainability of AI**.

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