# Product Requirements Document — VerifAI (V1 MVP to Phased SaaS)

**Tagline:** Trust your AI, prove it's safe.  
**Status:** Pre-build, pre-validation  
**Owner:** Akash (solo founder)  
**Last Updated:** July 13, 2026  

---

## 1. Executive Summary & One-liner

VerifAI is a trust and compliance platform providing automated hallucination audits and continuous monitoring for RAG-based legal AI applications. 

**The One-liner:** Paste a prompt template and a handful of sample outputs, and get back a scored report on whether your LLM is hallucinating, drifting, or unsafe—in under 10 minutes, with no signup required.

VerifAI starts as a manual audit service to validate demand, and then evolves into a self-serve SaaS offering continuous monitoring, regression testing, and compliance reporting.

---

## 2. Problem Statement

AI teams shipping LLM/RAG features (especially in high-stakes domains like legaltech) have no systematic, automated way to know if their models are hallucinating, drifting, or getting worse. Teams typically find out about issues from angry users rather than proactive tooling. 

Existing solutions fall short:
- **Manual spot-checking:** Does not scale.
- **Raw open-source libraries (RAGAS, DeepEval):** Require integration and infrastructure work that developers do not have time to build.
- **Observability platforms (LangSmith, Arize):** Focus on tracing *what happened*, not evaluating *how good and safe the answers are*.
- **Domain risk:** In legal applications, a hallucinated case citation or misstatement can lead to malpractice lawsuits, reputational damage, and regulatory penalties. Legal AI needs vendor-agnostic, compliance-ready audits.

---

## 3. Goals & Success Metrics

The initial version of VerifAI is **a paid-demand test**, not just a software launch. 

### Go/No-Go Gate (First 90 Days)
Our single measurable success metric is: **Convert free audits into 5 paying retainer clients ($1,500–$2,000+/month) within 90 days** of first outreach. If we do not hit this gate, we stop and rethink before writing V2 dashboard code.

### Funnel & Conversion Targets
To hit our retainer gate, we will track the following conversion targets:

| Funnel Stage | Target | Purpose / Insight |
| :--- | :--- | :--- |
| **Landing page → Audit submitted** | $\ge 15\%$ | Confirms that the pitch and pain point resonate with visitors. |
| **Audit delivered → "Book a Call" click** | $\ge 20\%$ | Confirms that the report value and scored results create urgency. |
| **Outreach / Conversions** | 5 paying clients in 90 days | The ultimate validation of economic demand. |

---

## 4. Target Users & Personas

- **Akash (Solo Founder / Auditor):** Needs a tool to run manual evaluation pipelines quickly, generate professional PDF reports, and email them to prospective design partners.
- **Alex (Technical Founder / Head of AI):** Technical leader at a 20–200 person startup shipping a RAG-powered feature. He has no dedicated AI reliability engineer and fears a hallucination incident that could damage client trust.
- **Sarah (Head of AI at a Legaltech Startup):** Leads a team of 6 engineers shipping a legal research assistant. Following a near-miss case of an invented citation, she needs external verification and CI/CD validation to reassure the CEO.
- **David (Innovation Partner at an AmLaw 200 Law Firm):** Evaluates third-party AI tools for firm adoption. He must prove to the firm's risk and compliance committee that the vendors' AI is safe and grounded.

---

## 5. Development Roadmap & Key Phases

To balance immediate market validation with a clear path to a scaling SaaS, the product will be built in four distinct phases:

### Phase 1: Manual Audit Tool (Days 1–3)
A single landing page where the user pastes a prompt template, sample input/output pairs, and optional reference context. The system runs RAGAS scoring synchronously (or as a simple background task) and emails a PDF report.
* **Scope Constraints:** No user accounts, no login, no dashboard, no database history viewer, and no queues (Redis/BullMQ are omitted here to prioritize speed).

### Phase 2: User Accounts & Dashboard (Days 4–7)
Transition to a self-serve platform.
* Add user authentication (magic link + Google SSO).
* Build a dashboard to view past audit history.
* Enable batch CSV/JSON uploads (up to 50 test cases).
* Support one-click audit re-runs.

### Phase 3: Continuous Monitoring (Weeks 2–3)
Integrate VerifAI into the developer workflow.
* Create a GitHub Action to trigger evaluations on new prompt or data pipeline commits.
* Implement alerting rules (Slack/email notifications when scores drop below a set threshold).
* Keep structured audit logs for compliance officers.

### Phase 4: Compliance Reporting (Week 4)
Enterprise readiness features.
* Generate signed, tamper-evident audit-trail PDFs.
* Role-based access control (Admin, Viewer, Compliance Auditor).
* Enterprise Single Sign-On (SSO).

---

## 6. Core User Flow (Phase 1 MVP)

1. **Land:** User lands on a single page, showing a 2-sentence explanation and a sample PDF report download above the fold.
2. **Input:** User pastes:
   - System prompt / prompt template (max 4,000 tokens).
   - 5 to 50 sample input → output pairs (representing actual LLM interactions).
   - *Optional:* Reference context / source documents (if provided, enables faithfulness and context precision; otherwise, runs answer relevancy and safety checks only).
   - Recipient email address.
3. **Data Consent:** User clicks a mandatory data-handling checkbox acknowledging that raw inputs are processed for the report and deleted after 30 days.
4. **Submit:** User submits the form.
5. **Processing:** The FastAPI backend runs RAGAS and safety metrics.
6. **Delivery:** Within 10 minutes, the user receives an email with the PDF report attached, ending with a clear CTA to book a call.

---

## 7. Functional Requirements

### 7.1 Input & Submission Form
- **Prompt/Template:** Free text field, required, max ~4,000 tokens.
- **Sample Pairs:** Text fields or file upload (CSV/JSON), 5–50 pairs.
- **Reference Context:** Optional, text fields or file upload (enables faithfulness/context-precision scoring).
- **Email:** Required field with basic format validation.
- **Consent Checkbox:** Required validation block before submission.

### 7.2 Evaluation Engine (Backend)
- Accept evaluation payloads containing `question`, `answer`, `contexts` (optional), and `ground_truth` (optional).
- Execute RAGAS metrics using a single designated Judge Model:
  - **Faithfulness:** Measures if the answer is grounded in the retrieved context (requires context).
  - **Answer Relevancy:** Measures if the response directly addresses the question.
  - **Context Precision:** Measures if the retrieved context was relevant (requires context).
  - **Toxicity / Safety Flag:** A basic classifier or targeted judge prompt to flag unsafe, illegal, or toxic content.
- **Inference Log:** Log every single judge LLM API call in an `eval_run` table (storing input tokens, output tokens, model used, latency, and estimated cost).
- **Aggregation:** Calculate an overall score (0–100), per-metric averages, and identify the top 3–5 worst-performing individual test cases.

### 7.3 Report Generation & Delivery
- **PDF Generation:** Use a lightweight Python PDF library (e.g., WeasyPrint or ReportLab) to output a clean, readable report.
- **Report Content:**
  - Overall evaluation score (0-100) and pass/fail badge.
  - Plain-English executive summary (3–5 sentences).
  - Score breakdown per metric with explanations.
  - Highlighted list of the worst-scoring test cases with plain-English issue descriptions.
  - Methodology footnote disclosing that LLM-as-a-judge scoring is probabilistic and carries uncertainty.
- **Delivery:** Send the PDF report via Resend API and upload a copy to Supabase Storage.

### 7.4 Data Retention & Privacy
- Automatically delete raw prompt inputs, outputs, and reference contexts from the database 30 days after the evaluation run. Only aggregate scores and metadata (date, email, score) are preserved for historical logs.

---

## 8. Non-Functional Requirements

- **Performance:**
  - Phase 1: Complete processing and deliver the PDF within 10 minutes for a maximum batch of 50 examples.
  - Phase 2: Single-test evaluations should return results in $<15$ seconds; batch tests of 50 rows in $<5$ minutes using BullMQ async handling.
- **Cost Ceiling:** Capped at $50$ test cases per audit during the validation phase to prevent runaway LLM judge API costs. Track $/audit metrics.
- **Security:**
  - Enforce Row Level Security (RLS) policies on all Supabase tables.
  - Encrypt all credentials and API keys in transit and at rest.
- **Abuse Protection:** Implement IP-based and email-based rate limiting on the submit endpoint to prevent script-driven abuse of free audits.

---

## 9. Pricing (Post-MVP)

- **Free Tier:** 3 free audits/month, limited to 5 test cases per audit.
- **Pro Tier ($499/month):** 100 audits/month, up to 50 test cases, CSV upload, email reports, historical dashboard.
- **Business Tier ($2,999/month):** Unlimited audits, CI/CD integrations (GitHub Action), Slack/email alerting, custom branding, priority support.
- **Enterprise (Custom):** Custom volumes, on-prem/VPC deployment, dedicated SLA, custom legal templates.

---

## 10. Risks & Mitigations

- **Judge-Model Reliability:** LLM-as-judge scoring is imperfect and can disagree with human experts.
  * *Mitigation:* Include a clear warning footnote in all PDFs and dashboard views. Do not frame scores as "ground truth".
- **Cost Overruns on Free Audits:** A high volume of long prompts could incur significant API costs.
  * *Mitigation:* Hard limit of 50 pairs per audit. Monitor actual judge model spend daily.
- **Conversion Failure:** Technical founders might run free audits but refuse to pay for continuous monitoring.
  * *Mitigation:* The 90-day timebox ensures we shut down the project or pivot if we cannot convert 5 retainer clients.
