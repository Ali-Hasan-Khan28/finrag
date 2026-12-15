# Finrag

Agentic RAG system over financial annual reports. Users upload or pick a
report, ask questions, and get answers with verified, highlighted citations.
Read docs/requirements.md before planning any feature.

## Stack
- Frontend: Next.js, TypeScript, Tailwind, shadcn/ui, Clerk auth
- Backend: FastAPI, Pydantic, SQLAlchemy 2, Alembic (Python, managed with uv)
- Jobs: Celery + Redis
- AI: LangGraph (agents), LlamaIndex (ingestion), OpenRouter (models), PaddleOCR API
- Data: Postgres + pgvector, S3
- Infra: Docker, Terraform, AWS, GitHub Actions

## Folder structure
- apps/web: Next.js frontend
- apps/api: FastAPI backend, agents, workers
- infra: Docker and Terraform
- evals: evaluation datasets and scripts
- docs: requirements and decision records

## Commands
(to be filled as the project grows)

## Rules
- Ask before adding any new library or dependency
- Ask before adding or changing any database table or column
- Every new feature comes with tests
- Never put secrets in code; use .env and keep .env.example updated
- Keep changes small: one feature per branch
- If a requirement is unclear, ask instead of guessing
- Frontend package manager: pnpm only.
- Python package manager: uv only.
