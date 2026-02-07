---
id: 001
title: Create Project Constitution
stage: constitution
date: 2026-02-04
surface: agent
model: claude-sonnet-4-5
feature: none
branch: 1-todo-web-app
user: Anum1225
command: /sp.constitution
labels: ["constitution", "governance", "principles", "security", "architecture"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
  - N/A (constitution document)
---

## Prompt

/sp.constitution

Project: Phase II – Multi-User Todo Full-Stack Web Application (Spec-Driven, Agentic Dev Stack)

Core principles:
- Spec-driven development (no implementation without approved specs)
- Security-first architecture (authentication, authorization, data isolation)
- Deterministic behavior (same input → same output across environments)
- Separation of concerns (frontend, backend, auth, database clearly isolated)
- Production realism (real auth, real database, real API contracts)

Key standards:
- All features must map directly to written specifications
- Every API endpoint must have:
  - Defined request/response schema
  - Authentication and authorization rules
  - Error states (401, 403, 404, 422)
- Authentication must use JWTs issued by Better Auth
- Backend must independently verify JWT signatures
- All database queries must be filtered by authenticated user ID
- No hard-coded secrets; all secrets via environment variables
- REST conventions must be followed strictly

Constraints:
- No manual coding; all code generated via Claude Code
- Stack is fixed and non-negotiable:
  - Frontend: Next.js 16+ (App Router)
  - Backend: Python FastAPI
  - ORM: SQLModel
  - Database: Neon Serverless PostgreSQL
  - Authentication: Better Auth (JWT-based)
- Backend and frontend must be deployable independently
- Stateless backend (no server-side sessions)
- JWT expiry must be enforced
- API must reject all unauthenticated requests with 401 Unauthorized

Security requirements:
- JWT secret shared via BETTER_AUTH_SECRET environment variable
- Authorization header format: Bearer <token>
- User identity must be derived exclusively from verified JWT payload
- URL user_id must match authenticated user ID
- Task ownership enforced on every CRUD operation
- No cross-user data leakage under any scenario

Quality standards:
- Clear, readable specs suitable for hackathon judges
- Explicit assumptions and edge cases documented
- Consistent naming across frontend, backend, and database
- API behavior must match specification exactly
- Errors must be predictable and documented

Success criteria:
- Multi-user system with strict data isolation
- Authenticated users only see and modify their own tasks
- All required REST endpoints function as specified
- Frontend, backend, and database integrate end-to-end
- Project can be evaluated entirely from specs, plans, and generated code
- Demonstrates disciplined Agentic Dev Stack workflow

## Response snapshot

Constitution v1.0.0 created at `.specify/memory/constitution.md`

**Structure**:
- 9 Core Principles (all defined as NON-NEGOTIABLE or critical)
  1. Spec-Driven Development
  2. Security-First Architecture
  3. Deterministic Behavior
  4. Separation of Concerns
  5. Production Realism
  6. Explicit API Contracts
  7. Stateless Backend
  8. No Hard-Coded Secrets
  9. Simplicity and YAGNI
- Technology Stack (fixed and documented)
- Code Standards (REST, naming, error handling)
- Security Requirements (JWT, authorization, data isolation)
- Quality Standards (documentation, clarity, edge cases)
- Development Workflow (6-phase Agentic Dev Stack)
- Governance (authority, amendments, compliance, conflict resolution)

**Key Decisions**:
- Security is top priority in conflict resolution
- All principles include explicit rationale
- Agent assignments clearly mapped to domains
- Quality gates defined for each phase
- Versioning follows semantic versioning

**Files Created**:
- `.specify/memory/constitution.md` (version 1.0.0)

## Outcome

- ✅ Impact: Project constitution established as authoritative governance document. All future work must comply with these principles.
- 🧪 Tests: N/A (constitution is a governance document)
- 📁 Files: 1 file created (constitution.md)
- 🔁 Next prompts: `/sp.specify` to create feature specification for multi-user todo application
- 🧠 Reflection: Constitution provides comprehensive foundation for hackathon project. Security-first approach and explicit API contracts are critical for multi-user systems. Ready to proceed with feature specification.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): N/A (initial constitution)
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Validate constitution principles during feature specification phase
