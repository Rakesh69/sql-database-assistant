# 05. AI SQL Database Assistant Using RAG

> Ask questions in plain English — get validated, read-only SQL, tables and charts.

![Level](https://img.shields.io/badge/level-Intermediate-blue) ![Estimated time](https://img.shields.io/badge/estimated%20time-7--8%20days-orange) ![Status](https://img.shields.io/badge/status-not%20started-lightgrey)

**Project 5 of 10** in the *RAG Learning Roadmap* — a series of practical Retrieval-Augmented Generation projects built on one consistent architecture, going from beginner to expert.

## Overview

An AI assistant that understands database schemas and answers natural-language questions, e.g. “Show me the top 10 customers by revenue this month.” It retrieves the relevant schema, generates SQL, validates it, executes it read-only, and displays results.

## Features

- [ ] Connect PostgreSQL databases
- [ ] Schema indexing
- [ ] Natural language to SQL
- [ ] SQL query validation
- [ ] Read-only execution
- [ ] Results in tables and charts
- [ ] Query explanations

## What you will learn

Schema-aware retrieval, text-to-SQL, structured outputs, query validation.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15/16, React, TypeScript |
| UI | Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI |
| LLM | OpenAI API, Gemini |
| Database | PostgreSQL |
| Auth | NextAuth / Auth.js |
| Deployment | Docker, AWS EC2 |
| Vector DB | pgvector (schema + example-query embeddings) |
| RAG | LangChain, structured outputs (Pydantic) |
| SQL safety | sqlglot, read-only DB role |

## Architecture

```
Next.js Frontend (React · TypeScript · Tailwind · shadcn/ui)
        │  REST / SSE
        ▼
FastAPI Backend (Auth · REST APIs · background jobs)
        │
        ▼
RAG Pipeline:  Document Loader → Chunking → Embeddings → Retrieval → Reranking → LLM
        │                                         │
        ▼                                         ▼
PostgreSQL (app data)              pgvector (vector storage)
                                   LLM providers: OpenAI · Gemini
```

Primary RAG framework for this project: **LangChain**.

## Suggested API endpoints

- POST /api/connections — add DB connection (encrypted)
- POST /api/connections/{id}/index-schema
- GET /api/connections/{id}/schema
- POST /api/query — NL question → SQL + explanation
- POST /api/query/execute — run approved SQL (read-only)
- GET /api/query/history
- POST /api/query/{id}/chart — chart spec

## Suggested database tables

- users
- connections (encrypted credentials)
- schema_chunks (table/column docs + embedding)
- example_queries (question, sql, embedding)
- query_history

## Suggested folder structure

```
rag-05-sql-database-assistant/
├── frontend/                # Next.js app
│   ├── app/
│   ├── components/
│   └── lib/
├── backend/                 # FastAPI app
│   ├── app/
│   │   ├── api/             # routers
│   │   ├── core/            # config, security
│   │   ├── models/          # SQLAlchemy models
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── services/        # business logic
│   │   └── rag/             # loaders, chunkers, embeddings, retrievers, prompts
│   ├── tests/
│   └── requirements.txt
├── docker-compose.yml
├── .env.example
└── README.md
```

## Implementation milestones

1. [ ] Introspect schema; build table/column descriptions
2. [ ] Embed schema chunks; retrieve only relevant tables per question
3. [ ] Text-to-SQL with structured output
4. [ ] Validation: parse with sqlglot, SELECT-only, deny list, LIMIT, timeout
5. [ ] Read-only execution via restricted role
6. [ ] Result table + chart (Recharts) + explanation
7. [ ] Human approval step before execution

## Stretch goals

- [ ] Self-correction loop on SQL errors
- [ ] Few-shot examples from query history
- [ ] Support MySQL

## Getting started

```bash
# 1. Clone
git clone https://github.com/Rakesh69/rag-05-sql-database-assistant.git
cd rag-05-sql-database-assistant

# 2. Configure environment
cp .env.example .env     # add OPENAI_API_KEY, GEMINI_API_KEY, DATABASE_URL, AUTH_SECRET

# 3. Run everything
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend API docs: http://localhost:8000/docs

## Environment variables

| Variable | Description |
| --- | --- |
| `OPENAI_API_KEY` | OpenAI API key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `DATABASE_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Auth.js secret |
| `NEXTAUTH_URL` | Frontend URL |

## Deployment (Docker + AWS EC2)

1. Launch an EC2 instance (Ubuntu) and install Docker + Docker Compose.
2. Clone the repo and create a production `.env`.
3. Run `docker compose -f docker-compose.prod.yml up -d --build`.
4. Put Nginx/Caddy in front for HTTPS and open ports 80/443 in the security group.

## Definition of done

- [ ] All features above are implemented and working end to end
- [ ] Authentication in place
- [ ] Dockerized (`docker compose up` works from a clean clone)
- [ ] Basic tests for the RAG pipeline and API
- [ ] README updated with screenshots/GIF demo and architecture notes
- [ ] Deployed (optional but recommended)

## RAG Learning Roadmap

| # | Project | Level | Estimated time | Link |
| --- | --- | --- | --- | --- |
| 1 | AI PDF Chat Application | Beginner | 4–5 days | [repo](https://github.com/Rakesh69/rag-01-pdf-chat) |
| 2 | AI Knowledge Base & Documentation Assistant | Beginner | 4–5 days | [repo](https://github.com/Rakesh69/rag-02-knowledge-base-assistant) |
| 3 | AI Website Chatbot Using RAG | Beginner | 5–6 days | [repo](https://github.com/Rakesh69/rag-03-website-chatbot) |
| 4 | AI Customer Support Agent Using RAG | Intermediate | 7–10 days | [repo](https://github.com/Rakesh69/rag-04-customer-support-agent) |
| 5 | **AI SQL Database Assistant Using RAG** | Intermediate | 7–8 days | [repo](https://github.com/Rakesh69/rag-05-sql-database-assistant) |
| 6 | AI Research Paper Assistant | Intermediate | 7–10 days | [repo](https://github.com/Rakesh69/rag-06-research-paper-assistant) |
| 7 | Multi-Tenant Enterprise RAG Platform | Advanced | 10–14 days | [repo](https://github.com/Rakesh69/rag-07-multi-tenant-enterprise-platform) |
| 8 | Agentic RAG Research Assistant | Advanced | 10–14 days | [repo](https://github.com/Rakesh69/rag-08-agentic-research-assistant) |
| 9 | Advanced RAG Evaluation & Optimization Platform | Advanced | 7–10 days | [repo](https://github.com/Rakesh69/rag-09-evaluation-optimization-platform) |
| 10 | Enterprise Multimodal RAG Platform | Expert | 15–20 days | [repo](https://github.com/Rakesh69/rag-10-multimodal-enterprise-platform) |

**Total estimated duration:** 76–102 days at ~2–3 hours/day.

⬅️ Previous: [04. AI Customer Support Agent Using RAG](https://github.com/Rakesh69/rag-04-customer-support-agent)  |  Next: [06. AI Research Paper Assistant](https://github.com/Rakesh69/rag-06-research-paper-assistant) ➡️
