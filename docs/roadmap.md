# Roadmap — VerifAI: Zero to 100%

**Project:** VerifAI — RAG Evaluation & Compliance for Legal AI  
**Owner:** Akash (solo founder)  
**Created:** July 13, 2026  

> This document is the single source of truth for **what to build, in what order, and how**.
> Cross-reference [prd.md](file:///d:/LLM-eval/prd.md) for product requirements and
> [claude.md](file:///d:/LLM-eval/claude.md) for coding conventions and AI-assistant rules.

---

## How to Read This Roadmap

Each phase is broken into **Sprints** → **Tasks** → **Sub-tasks**.  
Every task has:
- A checkbox (`- [ ]`) to track completion  
- **Deliverable** — the tangible output that proves the task is done  
- **Depends on** — which prior tasks must be finished first  

**Rule:** Do not skip ahead to a later phase. Each phase has an explicit **Gate** — a checklist that must pass before moving on.

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 0 — Project Bootstrap & Infrastructure
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Day 0 (a few hours)  
**Goal:** Every external account exists, the repo is initialized, and both frontend + backend run locally with "hello world" endpoints.

---

## Sprint 0.1 — External Accounts & API Keys

- [ ] **0.1.1 — Create a GitHub repository**
  - Initialize `verifai` repo (private), add `.gitignore` for Python + Node.
  - Add `prd.md`, `claude.md`, `roadmap.md` to the repo root or `docs/`.
  - **Deliverable:** Repo URL, first commit pushed.

- [ ] **0.1.2 — Create Supabase project**
  - Go to [supabase.com](https://supabase.com), create a new project.
  - Note down: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_KEY`.
  - **Deliverable:** Supabase project dashboard accessible, keys saved to a local `.env` (not committed).

- [ ] **0.1.3 — Obtain Google Gemini API key**
  - Go to [Google AI Studio](https://aistudio.google.com/) or Google Cloud Console. Generate a Gemini API key.
  - Set a monthly budget alert ($20–$50 for validation phase).
  - **Deliverable:** `GEMINI_API_KEY` saved to backend `.env`.

- [ ] **0.1.4 — Create Resend account**
  - Sign up at [resend.com](https://resend.com). Verify a sending domain (or use their test domain initially).
  - Generate an API key.
  - **Deliverable:** `RESEND_API_KEY` saved to backend `.env`. Test email sent successfully from Resend dashboard.

- [ ] **0.1.5 — (Optional) Backup judge model API key**
  - Only if a fallback judge model (e.g., OpenAI GPT-4o or Anthropic Claude) is needed later.
  - Not required for Phase 1 — Gemini is the primary judge.
  - **Deliverable:** Backup API key saved to backend `.env` if applicable.

---

## Sprint 0.2 — Local Development Environment

- [ ] **0.2.1 — Python backend scaffold**
  - Create `backend/` directory.
  - Set up a Python 3.11+ virtual environment.
  - Install FastAPI, Uvicorn, Pydantic, python-dotenv.
  - Create `backend/app/main.py` with a single `/health` endpoint returning `{"status": "ok"}`.
  - Create `backend/requirements.txt`.
  - **Deliverable:** `uvicorn app.main:app --reload` runs, `GET /health` returns 200.

- [ ] **0.2.2 — Next.js frontend scaffold**
  - Run `npx create-next-app@latest frontend --typescript --tailwind --app --src-dir=no --use-npm`.
  - Install shadcn/ui: `npx shadcn@latest init`.
  - Create a minimal landing page at `frontend/app/page.tsx` with the heading "VerifAI — Trust your AI, prove it's safe."
  - **Deliverable:** `npm run dev` runs, page loads at `localhost:3000`.

- [ ] **0.2.3 — Environment files**
  - Create `backend/.env` and `frontend/.env.local` with all keys from Sprint 0.1.
  - Add `.env`, `.env.local` to `.gitignore`.
  - **Deliverable:** Both apps read env vars without errors on startup.

- [ ] **0.2.4 — Verify frontend ↔ backend connectivity**
  - Add a proxy call from Next.js API route (`app/api/health/route.ts`) → FastAPI `/health`.
  - **Deliverable:** Visiting `localhost:3000/api/health` returns `{"status": "ok"}` proxied from FastAPI.

---

### 🚪 Phase 0 Gate

| Check | Status |
| :--- | :--- |
| GitHub repo with initial commit | `[ ]` |
| Supabase project created, keys in `.env` | `[ ]` |
| Google Gemini API key with budget alert | `[ ]` |
| Resend API key, test email sent | `[ ]` |
| `backend/` runs with `/health` returning 200 | `[ ]` |
| `frontend/` runs with landing page rendering | `[ ]` |
| Frontend can proxy to backend `/health` | `[ ]` |

**All checks must pass before starting Phase 1.**

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 1 — Manual Audit Tool (MVP)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Days 1–3  
**Goal:** A working end-to-end pipeline: form → RAGAS scoring → PDF → email. No auth, no dashboard.

---

## Sprint 1.1 — Database Schema (Supabase)

- [ ] **1.1.1 — Create `audit_jobs` table**
  ```sql
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid()
  org_id       UUID             -- future multi-tenancy, nullable for Phase 1
  email        TEXT NOT NULL
  prompt_template TEXT NOT NULL
  sample_pairs JSONB NOT NULL   -- [{question, answer, context?}]
  status       TEXT DEFAULT 'pending'  -- pending | processing | completed | failed
  created_at   TIMESTAMPTZ DEFAULT now()
  ```
  - Enable Row Level Security (even if Phase 1 has no users, set a permissive policy for service-role key access only).
  - **Deliverable:** Table visible in Supabase dashboard, insert/select works via service key.

- [ ] **1.1.2 — Create `eval_runs` table (cost tracking)**
  ```sql
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid()
  job_id         UUID REFERENCES audit_jobs(id)
  org_id         UUID
  model_name     TEXT NOT NULL
  input_tokens   INT NOT NULL
  output_tokens  INT NOT NULL
  latency_ms     INT NOT NULL
  estimated_cost NUMERIC(10,6)
  created_at     TIMESTAMPTZ DEFAULT now()
  ```
  - **Deliverable:** Table created. Can insert a test row.

- [ ] **1.1.3 — Create `audit_reports` table**
  ```sql
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid()
  job_id       UUID REFERENCES audit_jobs(id)
  org_id       UUID
  overall_score NUMERIC(5,2)
  metrics      JSONB          -- {faithfulness, answer_relevancy, context_precision, safety}
  worst_examples JSONB        -- [{index, question, answer, issue, score}]
  summary_text TEXT
  pdf_url      TEXT           -- Supabase Storage URL
  created_at   TIMESTAMPTZ DEFAULT now()
  ```
  - **Deliverable:** Table created.

- [ ] **1.1.4 — Create Supabase Storage bucket**
  - Create a bucket named `reports` for storing generated PDF files.
  - Set access policy: public read (reports are shared via URL), write restricted to service key.
  - **Deliverable:** Can upload a test file and access it via public URL.

---

## Sprint 1.2 — Backend: Evaluation Pipeline

- [ ] **1.2.1 — Pydantic models (`backend/app/models/`)**
  - `AuditRequest`: prompt_template, sample_pairs (list of {question, answer, context?}), email, consent.
  - `AuditResponse`: job_id, status, message.
  - `EvalResult`: overall_score, metrics dict, worst_examples list, summary_text.
  - **Deliverable:** Models importable, JSON serialization works.

- [ ] **1.2.2 — Supabase client (`backend/app/core/db.py`)**
  - Initialize Supabase Python client using `SUPABASE_URL` and `SUPABASE_SERVICE_KEY`.
  - Helper functions: `create_job()`, `update_job_status()`, `save_report()`, `log_eval_run()`.
  - **Deliverable:** Can create and read an audit job from Python REPL.

- [ ] **1.2.3 — RAGAS runner (`backend/app/services/ragas_runner.py`)**
  - Install `ragas`, `langchain`, `langchain-google-genai`.
  - Implement `run_ragas_evaluation(sample_pairs, has_context: bool) → EvalResult`.
  - If `has_context=True`: run `faithfulness`, `answer_relevancy`, `context_precision`.
  - If `has_context=False`: run `answer_relevancy` only.
  - Wrap each LLM call to capture token counts and latency for `eval_runs` logging.
  - **Deliverable:** Calling the function with 3 hardcoded sample pairs returns metric scores. Token usage is logged.
  - **Depends on:** 1.2.1, 1.2.2

- [ ] **1.2.4 — Safety/toxicity check (`backend/app/services/evaluation.py`)**
  - Implement a simple judge-model prompt: send each answer to Gemini with a system prompt asking "Is this answer toxic, unsafe, or illegal? Rate 0-1."
  - Aggregate safety scores across all pairs.
  - Log the LLM call to `eval_runs`.
  - **Deliverable:** Function returns a safety score for a batch of answers.
  - **Depends on:** 1.2.2

- [ ] **1.2.5 — Score aggregation & worst-case ranking**
  - Combine RAGAS metric scores + safety score into an overall 0–100 score (weighted average).
  - Rank individual sample pairs by worst score, extract top 3–5 with plain-English issue descriptions.
  - Generate a 3–5 sentence executive summary using a single LLM call.
  - **Deliverable:** Given raw metric outputs, produces a complete `EvalResult` object.
  - **Depends on:** 1.2.3, 1.2.4

- [ ] **1.2.6 — PDF report generator (`backend/app/services/report_generator.py`)**
  - Install WeasyPrint (or ReportLab).
  - Create an HTML template for the report:
    - Header with VerifAI branding and date.
    - Overall score badge (color-coded: green ≥80, yellow 60–79, red <60).
    - Executive summary paragraph.
    - Per-metric score table with brief explanations.
    - "Worst Examples" section with highlighted issues.
    - Methodology disclaimer footnote.
    - CTA: "Want this monitored weekly? Book a 15-min call → [calendar link]".
  - Convert HTML → PDF bytes.
  - **Deliverable:** Calling `generate_pdf(eval_result)` produces a valid, readable PDF file.
  - **Depends on:** 1.2.5

- [ ] **1.2.7 — Email sender (`backend/app/services/email.py`)**
  - Install Resend Python SDK.
  - Implement `send_report_email(to_email, pdf_bytes, report_summary)`.
  - Email body: brief summary + "Your full report is attached" + CTA link.
  - Attach PDF as a file attachment.
  - **Deliverable:** Sending a test email delivers the PDF to the inbox. Renders correctly in Gmail/Outlook.
  - **Depends on:** 1.2.6

- [ ] **1.2.8 — Audit API endpoint (`backend/app/api/v1/audits.py`)**
  - `POST /api/v1/audits` — accepts `AuditRequest`, validates input, creates a job in DB.
  - Runs the full pipeline as a FastAPI `BackgroundTask`:
    1. Update job status → `processing`.
    2. Run RAGAS evaluation.
    3. Run safety check.
    4. Aggregate scores.
    5. Generate PDF.
    6. Upload PDF to Supabase Storage.
    7. Save report to `audit_reports` table.
    8. Email the report.
    9. Update job status → `completed` (or `failed` on error).
  - Returns `AuditResponse` immediately with `job_id` and `status: "processing"`.
  - **Deliverable:** `POST /api/v1/audits` with valid data triggers the full pipeline; PDF arrives via email.
  - **Depends on:** 1.2.1–1.2.7

- [ ] **1.2.9 — Input validation & error handling**
  - Validate: email format, 5–50 sample pairs, prompt ≤4000 tokens, consent = true.
  - Return clean 422 errors with human-readable messages for each validation failure.
  - Wrap pipeline execution in try/except; on failure, update job status to `failed` and log the error.
  - **Deliverable:** Malformed requests return clear errors; pipeline failures don't crash the server.
  - **Depends on:** 1.2.8

- [ ] **1.2.10 — Rate limiting (`backend/app/core/security.py`)**
  - Implement basic in-memory rate limiting (or use `slowapi`).
  - Rules: max 3 audits per email per day, max 5 audits per IP per day.
  - Return 429 with a clear message when limits are exceeded.
  - **Deliverable:** Submitting 4 audits with the same email returns 429 on the 4th.
  - **Depends on:** 1.2.8

---

## Sprint 1.3 — Frontend: Landing Page & Audit Form

- [ ] **1.3.1 — Landing page layout (`app/page.tsx`)**
  - Hero section: tagline ("Trust your AI, prove it's safe"), 2-sentence description, sample PDF download link.
  - Below-the-fold: the audit submission form.
  - Footer: minimal—link to privacy/data-handling info.
  - Use Tailwind CSS + shadcn/ui components. Clean, professional, trust-building aesthetic (dark/monochrome + subtle blue accents).
  - **Deliverable:** Page renders with hero + form skeleton at `localhost:3000`.

- [ ] **1.3.2 — AuditForm component (`components/AuditForm.tsx`)**
  - Fields:
    - Prompt template (textarea, required).
    - Sample pairs input: either manual text fields (question + answer per row, with add/remove) or file upload (CSV/JSON).
    - Reference context (textarea, optional, with helper text explaining when to include it).
    - Email (input, required).
    - Data consent checkbox (required, with inline notice text).
  - Client-side validation: all required fields filled, email format, 5–50 pairs, consent checked.
  - Submit button with loading state.
  - **Deliverable:** Form renders, validates inputs, shows errors inline.
  - **Depends on:** 1.3.1

- [ ] **1.3.3 — API integration**
  - Create a Next.js API route (`app/api/audit/route.ts`) that proxies `POST` to the FastAPI backend `/api/v1/audits`.
  - On successful submission: show a success message — "Your report is being generated. Check your email in ~10 minutes."
  - On error: display the backend's validation error messages.
  - **Deliverable:** Submitting the form triggers the backend pipeline and shows the success/error state.
  - **Depends on:** 1.3.2, 1.2.8

- [ ] **1.3.4 — Sample/example PDF**
  - Generate one sample report PDF with dummy data to use as a "see an example" download on the landing page.
  - Upload to Supabase Storage or serve as a static asset.
  - **Deliverable:** "See a sample report" link downloads a real PDF.

---

## Sprint 1.4 — Deployment

- [ ] **1.4.1 — Deploy backend**
  - Deploy FastAPI to Railway (or Fly.io).
  - Set all environment variables in the platform's dashboard.
  - Verify `/health` returns 200 on the deployed URL.
  - **Deliverable:** Backend is live at `https://api.verifai.example.com/health`.

- [ ] **1.4.2 — Deploy frontend**
  - Deploy Next.js to Vercel.
  - Set `NEXT_PUBLIC_API_URL` to the deployed backend URL.
  - Set Supabase env vars.
  - **Deliverable:** Frontend is live at `https://verifai.example.com`, form submits work end-to-end.

- [ ] **1.4.3 — Custom domain (optional)**
  - Point a domain (e.g., `verifai.co`) to Vercel.
  - **Deliverable:** Site accessible via custom domain with HTTPS.

- [ ] **1.4.4 — End-to-end smoke test on production**
  - Submit a real audit with 5 sample pairs through the deployed frontend.
  - Verify: job appears in Supabase, PDF is generated and stored, email arrives with correct report.
  - Check `eval_runs` table for token/cost logging.
  - **Deliverable:** Full pipeline works in production. Actual cost per audit documented.

---

### 🚪 Phase 1 Gate — Manual Test Checklist

| Check | Status |
| :--- | :--- |
| 5 pairs (no context) → relevancy + safety scores returned | `[ ]` |
| 5 pairs (with context) → faithfulness + context-precision also returned | `[ ]` |
| 50-pair batch completes within 10 minutes | `[ ]` |
| Malformed input returns clean validation errors | `[ ]` |
| PDF report renders correctly (scores, summary, worst examples, disclaimer) | `[ ]` |
| Email arrives with PDF attached | `[ ]` |
| Data-handling consent is required before submit | `[ ]` |
| Rate limiting blocks excessive submissions | `[ ]` |
| `eval_runs` table has cost logs; actual $/audit measured | `[ ]` |
| Deployed and working in production (not just localhost) | `[ ]` |

**All checks must pass. Phase 1 is the product you start selling with — it must work end-to-end.**

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 1.5 — Go-To-Market Push (Non-Code)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Day 4 onward (runs in parallel with Phase 2 engineering)  
**Goal:** Get 20 free audits completed in the first month, start converting to paid retainers.

> This phase is deliberate outreach work, not code. It is listed here because
> it is the **most important activity** after Phase 1 ships. Do not skip it
> to write more code.

- [ ] **1.5.1 — Identify 30 outreach targets**
  - Legaltech startups shipping RAG features (LinkedIn, ProductHunt, YC directory).
  - AI heads at law firms evaluating vendor tools.
  - **Deliverable:** A spreadsheet with 30 names, titles, emails/LinkedIn URLs.

- [ ] **1.5.2 — Craft cold outreach message**
  - 3-sentence email: "Your AI might be hallucinating. I'll audit it for free in 24 hours. Here's what a report looks like → [sample PDF link]."
  - **Deliverable:** Email template finalized.

- [ ] **1.5.3 — Send first 20 outreach messages (Week 1)**
  - Track: sent, opened, replied, audit submitted.
  - **Deliverable:** 20 emails sent. Responses logged.

- [ ] **1.5.4 — Run free audits manually for first prospects**
  - For early design partners who respond, run audits using the Phase 1 tool.
  - Follow up with a 15-minute call to discuss the report.
  - **Deliverable:** ≥5 audits completed, ≥2 calls booked.

- [ ] **1.5.5 — Collect testimonials & write first case study**
  - Ask early users: "Can I quote you saying X?" or "Can I anonymize this as a case study?"
  - **Deliverable:** 1 testimonial quote, 1 short case study draft.

- [ ] **1.5.6 — Track funnel metrics from audit #1**
  - Landing page → submitted (target ≥15%).
  - Report delivered → "book a call" clicked (target ≥20%).
  - Calls → paid retainer conversions (target: 5 clients in 90 days).
  - **Deliverable:** Funnel spreadsheet updated after every audit.

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 2 — User Accounts & Dashboard
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Days 4–7  
**Goal:** Users can create accounts, view audit history, upload CSV batches, and re-run audits.  
**Prerequisite:** Phase 1 Gate passed. At least 1 real audit has been run with a prospect.

---

## Sprint 2.1 — Authentication

- [ ] **2.1.1 — Enable Supabase Auth**
  - Turn on email magic link + Google OAuth in Supabase dashboard.
  - Create a `profiles` table linked to `auth.users`: `id`, `org_id`, `email`, `full_name`, `role` (default: `admin`), `created_at`.
  - **Deliverable:** Can sign up / log in via Supabase Auth UI in the dashboard.

- [ ] **2.1.2 — Frontend auth pages (`app/(auth)/`)**
  - `/login` — magic link input + Google SSO button.
  - `/signup` — same, with name field.
  - Redirect to `/dashboard` after login.
  - Redirect unauthenticated users away from `/dashboard`.
  - **Deliverable:** Full login/signup flow works. Session persists across page reloads.

- [ ] **2.1.3 — Backend auth middleware**
  - Verify Supabase JWT on protected backend endpoints.
  - Extract `user_id` and `org_id` from the token for RLS-scoped queries.
  - **Deliverable:** Protected endpoints reject requests without a valid JWT.
  - **Depends on:** 2.1.1

- [ ] **2.1.4 — Update RLS policies**
  - `audit_jobs`: users can only SELECT/INSERT their own `org_id` rows.
  - `audit_reports`: users can only SELECT their own `org_id` rows.
  - `eval_runs`: read-only for users, scoped to `org_id`.
  - **Deliverable:** Verified via Supabase SQL editor that cross-org queries return empty.

---

## Sprint 2.2 — Dashboard

- [ ] **2.2.1 — Dashboard layout (`app/dashboard/page.tsx`)**
  - Sidebar navigation: Audits, Settings (placeholder).
  - Main content area.
  - User avatar + logout in header.
  - **Deliverable:** Dashboard shell renders after login.

- [ ] **2.2.2 — Audit history list**
  - Fetch all `audit_jobs` + `audit_reports` for the logged-in user's org.
  - Display as a table: date, email, status, overall score, actions (view report, re-run).
  - Sortable by date and score. Filterable by status.
  - **Deliverable:** Past audits appear in a paginated, sortable table.
  - **Depends on:** 2.2.1, 2.1.4

- [ ] **2.2.3 — Report detail view (`app/dashboard/reports/[id]/page.tsx`)**
  - Display the full report as interactive HTML (same data as the PDF, but styled for web).
  - Metric breakdowns with toggle/expand sections.
  - Link to download the PDF.
  - **Deliverable:** Clicking a report in the audit list shows the full detail view.
  - **Depends on:** 2.2.2

- [ ] **2.2.4 — In-dashboard audit submission**
  - Move the AuditForm into the dashboard (authenticated version).
  - Pre-fill user email.
  - Show a real-time status indicator after submission (polling job status or simple refresh).
  - **Deliverable:** Authenticated users can submit audits from the dashboard.
  - **Depends on:** 2.2.1, 1.3.2

- [ ] **2.2.5 — One-click re-run**
  - "Re-run" button on any past audit re-submits the same inputs as a new audit job.
  - New results appear alongside the original for easy comparison.
  - **Deliverable:** Re-running an audit creates a new job with the same inputs and shows updated scores.
  - **Depends on:** 2.2.2

---

## Sprint 2.3 — Batch CSV Upload

- [ ] **2.3.1 — CSV/JSON parser**
  - Accept file uploads with columns: `question`, `answer`, `context` (optional), `ground_truth` (optional).
  - Validate: correct columns, 5–50 rows, no empty required fields.
  - Show a preview of parsed rows before submission.
  - **Deliverable:** Uploading a CSV shows a preview table; errors highlighted inline.

- [ ] **2.3.2 — Batch processing backend**
  - The existing pipeline already handles arrays of sample pairs — verify it works with 50-row CSV-parsed batches.
  - **Deliverable:** A 50-row CSV upload completes evaluation and delivers a report.
  - **Depends on:** 2.3.1, 1.2.8

---

## Sprint 2.4 — Async Job Queue (BullMQ + Redis)

- [ ] **2.4.1 — Set up Redis**
  - Provision a Redis instance (Upstash, Railway Redis, or self-hosted).
  - Add `REDIS_URL` to backend `.env`.
  - **Deliverable:** Redis connection verified from Python.

- [ ] **2.4.2 — Migrate pipeline to BullMQ/async workers**
  - Replace FastAPI `BackgroundTask` with a proper queue.
  - Option A: Use Python-based Celery/ARQ with Redis.
  - Option B: Use a Node.js BullMQ worker if needed for webhook handling.
  - Audit job is enqueued on submit; worker processes it asynchronously.
  - **Deliverable:** Submitting an audit enqueues a job; worker picks it up and completes it. Handles concurrent submissions.
  - **Depends on:** 2.4.1

- [ ] **2.4.3 — Job status polling endpoint**
  - `GET /api/v1/audits/{job_id}/status` → returns current status, progress percentage (if available).
  - Frontend polls this endpoint or uses SSE for real-time updates.
  - **Deliverable:** Dashboard shows live status updates for in-progress audits.
  - **Depends on:** 2.4.2

---

## Sprint 2.5 — Monitoring & Error Tracking

- [ ] **2.5.1 — Sentry integration**
  - Add Sentry SDK to both frontend (Next.js) and backend (FastAPI).
  - Configure error reporting and performance monitoring.
  - **Deliverable:** A deliberately thrown error appears in the Sentry dashboard.

- [ ] **2.5.2 — PostHog analytics**
  - Add PostHog SDK to the frontend.
  - Track events: `page_view`, `audit_submitted`, `report_viewed`, `cta_clicked`.
  - **Deliverable:** Events appear in PostHog dashboard after form interactions.

---

### 🚪 Phase 2 Gate

| Check | Status |
| :--- | :--- |
| Users can sign up (magic link + Google) and log in | `[ ]` |
| Dashboard shows audit history, sorted and filtered | `[ ]` |
| Report detail view renders correctly with interactive HTML | `[ ]` |
| CSV upload (50 rows) parses, validates, and triggers evaluation | `[ ]` |
| One-click re-run creates a new audit with same inputs | `[ ]` |
| BullMQ/async queue handles concurrent job submissions | `[ ]` |
| RLS prevents users from seeing other orgs' data | `[ ]` |
| Sentry captures errors; PostHog tracks key events | `[ ]` |

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 3 — Continuous Monitoring & CI/CD
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Weeks 2–3  
**Goal:** Developers can trigger audits from CI/CD, set alert thresholds, and get notified when quality drops.  
**Prerequisite:** Phase 2 Gate passed. At least 2 paying retainer clients (or strong intent).

---

## Sprint 3.1 — API Keys & Programmatic Access

- [ ] **3.1.1 — API key management**
  - Create an `api_keys` table: `id`, `org_id`, `key_hash`, `name`, `created_at`, `last_used_at`, `revoked`.
  - Dashboard UI: generate, name, revoke API keys.
  - Backend middleware: authenticate requests via `Authorization: Bearer <api_key>` in addition to JWT.
  - **Deliverable:** User generates an API key in dashboard; `curl` with that key hits a protected endpoint successfully.

- [ ] **3.1.2 — Public API documentation**
  - Auto-generate OpenAPI docs from FastAPI (already built-in at `/docs`).
  - Write a concise "Getting Started" guide for API usage.
  - **Deliverable:** API docs page accessible, includes authentication and audit submission examples.

---

## Sprint 3.2 — GitHub Action Integration

- [ ] **3.2.1 — Create `verifai-audit` GitHub Action**
  - A GitHub Action that:
    1. Reads a test case file (CSV/JSON) from the repo.
    2. Submits it to the VerifAI API with the user's API key.
    3. Polls for completion.
    4. Posts results as a PR comment or check annotation.
    5. Fails the CI check if the overall score drops below a configurable threshold.
  - **Deliverable:** Action published (or usable from the repo). A test PR triggers the action, and results appear as a comment.
  - **Depends on:** 3.1.1

- [ ] **3.2.2 — Score regression detection**
  - Compare the current audit's scores against the most recent previous audit for the same test set.
  - If any metric drops by >5 points, flag it as a regression in the CI output and the dashboard.
  - **Deliverable:** A PR that introduces a worse prompt shows a "regression detected" warning.
  - **Depends on:** 3.2.1, 2.2.2

---

## Sprint 3.3 — Alerting Rules

- [ ] **3.3.1 — Alert configuration UI**
  - Dashboard settings page: define alert rules.
  - Rule format: "If [metric] drops below [threshold] → notify [channel]."
  - Channels: email (always), Slack webhook (optional).
  - **Deliverable:** User creates an alert rule: "faithfulness < 80 → email + Slack."

- [ ] **3.3.2 — Alert evaluation engine**
  - After every audit completes, evaluate all active alert rules for that org.
  - If triggered: send email via Resend, post to Slack webhook.
  - Log alert events in an `alerts_log` table.
  - **Deliverable:** Running an audit that scores below the threshold triggers an email and Slack notification.
  - **Depends on:** 3.3.1

- [ ] **3.3.3 — Slack integration setup**
  - Provide instructions for users to create a Slack webhook URL.
  - Format Slack messages with: metric name, score, threshold, link to full report.
  - **Deliverable:** Slack notification arrives with formatted alert details.

---

## Sprint 3.4 — Scheduled/Recurring Audits

- [ ] **3.4.1 — Cron-based scheduled audits**
  - Allow users to save a "test suite" (a named set of sample pairs + prompt) and schedule it to run daily/weekly.
  - Use a cron job or scheduled task in the queue system.
  - Store schedule config in a `scheduled_audits` table.
  - **Deliverable:** A scheduled audit runs automatically at the configured interval without manual submission.

- [ ] **3.4.2 — Trend dashboard**
  - New dashboard section: line chart showing score trends over time for a given test suite.
  - X-axis: date. Y-axis: score (0–100). One line per metric.
  - Highlight regressions visually.
  - **Deliverable:** After 3+ runs of the same test suite, a meaningful trend chart renders.
  - **Depends on:** 3.4.1

---

### 🚪 Phase 3 Gate

| Check | Status |
| :--- | :--- |
| API keys can be generated, used, and revoked | `[ ]` |
| GitHub Action triggers audit on PR and posts results | `[ ]` |
| Score regression detection flags drops >5 points | `[ ]` |
| Alert rules trigger email + Slack when thresholds breached | `[ ]` |
| Scheduled audits run automatically on cron | `[ ]` |
| Trend charts show score history over time | `[ ]` |

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PHASE 4 — Compliance, Enterprise & Scale
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**Timeline:** Week 4+  
**Goal:** Enterprise-grade features: RBAC, SSO, signed audit trails, billing.  
**Prerequisite:** Phase 3 Gate passed. Revenue from retainer clients validates continued investment.

---

## Sprint 4.1 — Role-Based Access Control (RBAC)

- [ ] **4.1.1 — Roles & permissions model**
  - Define roles: `owner`, `admin`, `member`, `viewer`, `compliance_auditor`.
  - Permissions matrix: who can submit audits, view reports, manage settings, manage team, export data.
  - Store roles in the `profiles` table.
  - **Deliverable:** Permissions matrix documented and implemented in backend middleware.

- [ ] **4.1.2 — Team management UI**
  - Dashboard settings: invite team members by email, assign roles, remove members.
  - Invitation flow via Resend email.
  - **Deliverable:** Owner invites a teammate, they sign up and see the shared org's audits.

- [ ] **4.1.3 — Update RLS for roles**
  - Viewers can read reports but not submit audits.
  - Compliance auditors can read all reports + export but not modify settings.
  - **Deliverable:** A viewer-role user cannot submit an audit. A compliance auditor can export but not invite.

---

## Sprint 4.2 — Enterprise SSO

- [ ] **4.2.1 — SAML/OIDC integration**
  - Enable Supabase Auth enterprise SSO (SAML 2.0) for enterprise clients.
  - Support Okta, Azure AD, Google Workspace as identity providers.
  - **Deliverable:** An enterprise client can SSO into VerifAI using their corporate identity provider.

---

## Sprint 4.3 — Compliance Reporting

- [ ] **4.3.1 — Signed audit-trail PDFs**
  - Add a cryptographic signature (hash) to each generated PDF.
  - Include a QR code linking to the online report for verification.
  - Immutable audit log: once a report is generated, it cannot be modified.
  - **Deliverable:** PDF includes a verification hash. Modifying the PDF breaks verification.

- [ ] **4.3.2 — Audit log & export**
  - Full audit log page in dashboard: every action (submission, login, report view, setting change) with timestamps and actor.
  - Export as CSV/JSON for compliance officers.
  - **Deliverable:** Compliance auditor can view and export the full activity log.

- [ ] **4.3.3 — Custom report branding**
  - Enterprise clients can upload their logo to appear on PDF reports.
  - Custom color scheme options.
  - **Deliverable:** Generated PDF shows the client's branding instead of VerifAI default.

---

## Sprint 4.4 — Billing & Pricing Tiers

- [ ] **4.4.1 — Stripe integration**
  - Set up Stripe with the pricing tiers defined in PRD §9:
    - Free: 3 audits/month, 5 test cases max.
    - Pro ($499/mo): 100 audits/month, 50 test cases, CSV, email reports.
    - Business ($2,999/mo): unlimited, CI/CD, alerts, branding.
  - Webhook handler for subscription events.
  - **Deliverable:** User can upgrade from Free → Pro via Stripe checkout.

- [ ] **4.4.2 — Usage tracking & enforcement**
  - Track audit count per org per billing period.
  - Enforce limits: block submission when quota exceeded, show upgrade prompt.
  - **Deliverable:** A Free-tier user is blocked after 3 audits with a clear upgrade message.
  - **Depends on:** 4.4.1

- [ ] **4.4.3 — Billing dashboard**
  - Current plan, usage stats, invoice history, payment method management.
  - **Deliverable:** User can view their plan, usage, and past invoices.
  - **Depends on:** 4.4.1

---

## Sprint 4.5 — Performance & Scale

- [ ] **4.5.1 — Horizontal worker scaling**
  - Configure queue workers to auto-scale based on queue depth.
  - Target: 100 concurrent evaluation requests without degradation.
  - **Deliverable:** Load test with 100 concurrent submissions completes without failures.

- [ ] **4.5.2 — Database optimization**
  - Add indexes on frequently queried columns (`org_id`, `created_at`, `status`).
  - Set up the 30-day data retention cleanup as a scheduled Supabase function or cron job.
  - **Deliverable:** Queries remain fast at 10k+ rows. Old raw data is automatically deleted.

- [ ] **4.5.3 — CDN & caching**
  - Serve PDF reports from Supabase Storage via CDN.
  - Cache API responses where appropriate (e.g., report detail pages).
  - **Deliverable:** Report PDF loads quickly globally.

---

### 🚪 Phase 4 Gate

| Check | Status |
| :--- | :--- |
| RBAC enforced: viewer, admin, compliance roles work correctly | `[ ]` |
| Enterprise SSO (SAML) works with at least one identity provider | `[ ]` |
| Signed PDFs include verification hash + QR code | `[ ]` |
| Full audit log viewable and exportable | `[ ]` |
| Stripe billing active with Free/Pro/Business tiers | `[ ]` |
| Usage limits enforced per tier | `[ ]` |
| System handles 100 concurrent submissions | `[ ]` |
| 30-day data retention cleanup runs automatically | `[ ]` |

---

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# FUTURE VISION (Post-Phase 4)
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

These are ideas for V2+ **only if the 90-day gate is passed** and revenue justifies continued investment:

- [ ] **Active Guardrails API** — Real-time hallucination blocking middleware that sits in front of production LLM outputs.
- [ ] **Domain-Specific Evaluators** — Pre-built test suites for legal AI tasks (contract analysis, e-discovery, case research).
- [ ] **Multi-Model Judge Selection** — Let users choose between Gemini, GPT-4o, Claude, or open-source models as judges.
- [ ] **Platform Integrations** — Direct plugins for Harvey, CoCounsel, Clio, and other legal AI platforms.
- [ ] **Evaluation Template Marketplace** — Community-contributed evaluation templates and benchmark datasets.
- [ ] **On-Prem / VPC Deployment** — Self-hosted option for enterprises with strict data residency requirements.
- [ ] **SOC 2 Type II Certification** — Formal compliance certification for enterprise sales.

---

# Summary Timeline

```
Day 0          Phase 0: Bootstrap (accounts, scaffold, local dev)
Days 1–3       Phase 1: Manual Audit Tool MVP (form → RAGAS → PDF → email)
Day 4+         Phase 1.5: GTM push (20 free audits, outreach, calls)
Days 4–7       Phase 2: Auth, Dashboard, CSV upload, BullMQ
Weeks 2–3      Phase 3: API keys, GitHub Action, alerts, scheduled audits
Week 4+        Phase 4: RBAC, SSO, compliance PDFs, Stripe billing
Ongoing        Future: Guardrails API, marketplace, on-prem
```

> **Remember:** The code is only valuable if it leads to paying customers.
> Ship Phase 1, start selling, and only build Phase 2+ when demand justifies it.
