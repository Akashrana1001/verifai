# Claude.md — AI-Assisted Development Guidelines

## Project: VerifAI — RAG Evaluation & Compliance for Legal AI

This document contains instructions for Claude (or any AI coding assistant) working in this repository. Read this file before writing or changing any code. See [prd.md](file:///d:/LLM-eval/prd.md) for the full product scope and requirements.

---

## 1. Ground Rules — Read Before Touching Scope

- **Do Not Prematurely Implement:** In Phase 1, do not build user accounts, authentication, dashboards, BullMQ, or CI/CD integration. If asked to add these in Phase 1, stop and confirm with the user first.
- **Bias Toward Working Over Clean:** For the initial validation tool, functional, working code is better than complex abstractions. Avoid introducing config systems or multi-layered scaffolding unless strictly required by the phase.
- **Cost Awareness:** Running evaluations using LLM-as-a-judge models incurs real costs. Log all token usages and flag changes that significantly increase cost per run (such as repeating judge calls or removing test-size limits).
- **No Ground-Truth Claims:** The AI scoring pipeline carries uncertainty. Make sure all UI copy, reports, and comments reflect this probabilistic nature.

---

## 2. Tech Stack

| Component | Technology | Phase Added | Note |
| :--- | :--- | :--- | :--- |
| **Frontend** | Next.js 14 (App Router) + Tailwind CSS + shadcn/ui | Phase 1 | Single page for Phase 1; multiple routes in Phase 2+ |
| **Backend** | FastAPI (Python 3.11+) | Phase 1 | Core evaluation pipeline and REST endpoint |
| **Eval Engine** | LangChain + RAGAS | Phase 1 | Faithfulness, answer relevancy, context precision |
| **Judge Model** | Google Gemini (via Gemini API) | Phase 1 | Stick to one model for MVP; do not make configurable in Phase 1 |
| **Database** | Supabase (PostgreSQL) | Phase 1 | Stores jobs, logs, and reports; enforces Row Level Security (RLS) |
| **Authentication** | Supabase Auth | Phase 2 | Magic Link + Google SSO |
| **Queue** | BullMQ + Redis | Phase 2 | Handles async evaluations (Phase 1 uses simple FastAPI background tasks) |
| **PDF Library** | WeasyPrint or ReportLab | Phase 1 | Lightweight PDF creation in the Python backend |
| **Email** | Resend API | Phase 1 | Transactional email delivery |
| **Monitoring** | Sentry & PostHog | Phase 2+ | Error tracking and product usage analytics |

---

## 3. Directory & Repository Structure

The project code is organized under the `verifai/` workspace root:

```
verifai/
├── frontend/                  # Next.js 14 App Router application
│   ├── app/
│   │   ├── (auth)/            # Login, signup routes (Phase 2+)
│   │   ├── dashboard/         # User dashboard (Phase 2+)
│   │   ├── api/               # Next.js API route proxies to FastAPI
│   │   └── page.tsx           # Single landing page + audit form (Phase 1)
│   ├── components/
│   │   ├── ui/                # shadcn/ui components
│   │   ├── AuditForm.tsx      # Submission form
│   │   └── ReportView.tsx     # Inline HTML report view
│   └── lib/                   # Utils, supabase client, config
├── backend/                   # FastAPI Python service
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── audits.py  # Audit execution endpoint
│   │   │       └── reports.py # PDF report download endpoint
│   │   ├── core/
│   │   │   ├── config.py      # App configurations & settings
│   │   │   └── security.py    # Rate limiting & token verification
│   │   ├── services/
│   │   │   ├── evaluation.py     # High-level evaluation orchestration
│   │   │   ├── ragas_runner.py   # RAGAS metrics implementation
│   │   │   └── report_generator.py # PDF document generator
│   │   └── models/            # Pydantic schemas
│   └── tests/                 # Backend pytest suite
├── supabase/                  # Database migrations, seed data, and RLS policies
│   ├── migrations/
│   └── config.toml
└── docs/                      # Architectural specs, prd.md, claude.md
```

---

## 4. Coding Conventions

- **Frontend:**
  - Write all code in strict TypeScript.
  - Enforce standard component layout using React hooks and Tailwind CSS.
  - Avoid creating separate files for components unless they are reused.
- **Backend:**
  - Python 3.11+ using FastAPI.
  - Require type hints on all function signatures.
  - Use Pydantic models for request/response serialization and validation.
- **State Management & Patterns:**
  - Follow functional programming principles where possible; avoid mutable global state.
  - Ensure database queries are contextualized around the user.
- **Testing:**
  - Write unit tests for critical evaluation and scoring logic.
  - Use `pytest` for the Python backend and `vitest` for the Next.js frontend.
- **Git Commits:**
  - Use conventional commit messages: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.

---

## 5. Claude-Specific Instructions

- **Security & Secrets:**
  - Never expose API keys, database secrets, or service keys in client-side code. Use environment variables.
  - Do not commit `.env` or `.env.local` files to source control.
- **Supabase Row Level Security (RLS):**
  - All database tables must have Row Level Security enabled.
  - Verify user ID context before executing queries.
- **Multi-Tenant Architecture (`org_id`):**
  - Even though Phase 1 MVP is a single-user tool for the founder, **all database schemas must include an `org_id` column** to make scaling to multi-tenant structures in Phase 2+ seamless.
- **LLM Call & Cost Tracking:**
  - Every single external Judge LLM call must be logged for cost tracking.
  - Write records to the `eval_run` table, storing: `id`, `job_id`, `input_tokens`, `output_tokens`, `model_name`, `latency_ms`, and `timestamp`.
- **RAGAS Integration:**
  - Stick to standard RAGAS metrics: `faithfulness`, `answer_relevancy`, and `context_precision`. Do not construct custom evaluators for the MVP.

---

## 6. Environment Variables

Create `.env` (backend) and `.env.local` (frontend) files as follows:

### Frontend (`frontend/.env.local`)
```bash
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### Backend (`backend/.env`)
```bash
SUPABASE_URL=your-supabase-project-url
SUPABASE_SERVICE_KEY=your-supabase-service-role-key
GEMINI_API_KEY=your-google-gemini-api-key
# OPENAI_API_KEY=               # Optional fallback judge (not needed for Phase 1)
RESEND_API_KEY=your-resend-api-key
REDIS_URL=redis://localhost:6379         # Required starting in Phase 2
DATABASE_URL=postgres://...              # Required starting in Phase 2
```

---

## 7. Setup & Run Commands

### Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate
pip install -r requirements.txt --break-system-packages
uvicorn app.main:app --reload
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

## 8. Manual Test Checklist (Definition of Done for Phase 1)

- [ ] Submitting a prompt template + 5 sample input/output pairs (with no reference context) successfully returns relevancy and safety/toxicity scores.
- [ ] Submitting with reference contexts successfully executes and outputs faithfulness and context-precision scores.
- [ ] Submitting a 50-example batch runs and finishes within the 10-minute turnaround limit.
- [ ] Invalid, empty, or malformed input payloads are caught and returned with clean validation error messages (not database or app crashes).
- [ ] Transactional emails via Resend correctly deliver the generated report PDF, and it displays the correct layout.
- [ ] A data-handling consent notice is displayed on the main form, and the form cannot be submitted without acknowledging it.
- [ ] Rate limits prevent IP/email addresses from running unlimited free evaluations.
- [ ] Estimations of judge API costs are written to `eval_run` logs for cost auditing.

---

## 9. When to Stop and Ask the Human

- Before implementing user authentication, user dashboard interfaces, or job queues in Phase 1.
- Before changing the 30-day raw data retention policy.
- Before introducing multiple parallel Judge Models or switching from the primary Judge Model.
- If the logged cost per evaluation run is high enough to make the free tier unsustainable (e.g., > $0.15 per sample pair).
