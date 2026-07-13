# VerifAI — Trust your AI, prove it's safe.

Automated hallucination audits and continuous monitoring for RAG-based legal AI applications.

## What is VerifAI?

VerifAI is a trust and compliance platform that scores your LLM outputs for faithfulness, relevancy, and safety using [RAGAS](https://github.com/explodinggradients/ragas) metrics and a judge model. Paste a prompt template and sample outputs → get a scored PDF report in under 10 minutes, no signup required.

## Project Structure

```
verifai/
├── frontend/        # Next.js 14 (App Router) + Tailwind CSS + shadcn/ui
├── backend/         # FastAPI (Python 3.11+) evaluation pipeline
├── supabase/        # Database migrations & RLS policies
└── docs/            # PRD, claude.md, roadmap
```

## Tech Stack

| Layer | Technology |
|:---|:---|
| Frontend | Next.js 14 + Tailwind CSS + shadcn/ui |
| Backend | FastAPI (Python 3.11+) |
| Eval Engine | LangChain + RAGAS |
| Judge Model | Google Gemini (via Gemini API) |
| Database | Supabase (PostgreSQL) |
| PDF Reports | WeasyPrint |
| Email | Resend API |

## Quick Start

```bash
# Backend
cd backend
python -m venv venv
.\venv\Scripts\activate   # On macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend
cd frontend
npm install
npm run dev
```

## Documentation

- [PRD](docs/prd.md) — Product requirements and success metrics
- [Claude.md](docs/claude.md) — AI-assisted development guidelines
- [Roadmap](docs/roadmap.md) — Zero-to-100% build plan

## License

Proprietary — All rights reserved.
