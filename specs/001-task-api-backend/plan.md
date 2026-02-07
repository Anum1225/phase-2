# Implementation Plan: Task API Backend

**Branch**: `001-task-api-backend` | **Date**: 2026-02-04 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-task-api-backend/spec.md`

## Summary

Build a secure, stateless REST API backend for a multi-user todo application. The backend provides user authentication via JWT tokens, enforces strict data isolation, and exposes CRUD endpoints for task management. Built with Python FastAPI and SQLModel ORM, connecting to Neon PostgreSQL database. All endpoints require JWT authentication and validate user ownership before any data operations.

**Technical Approach**: FastAPI application with JWT middleware for authentication, SQLModel for database operations, and Neon PostgreSQL for persistence. Passwords hashed with bcrypt. All API responses use structured JSON with consistent error handling. Backend deployed independently from Next.js frontend.

## Technical Context

**Language/Version**: Python 3.11+
**Primary Dependencies**: FastAPI 0.100+, SQLModel 0.0.14+, PyJWT 2.8+, bcrypt 4.1+, psycopg2-binary 2.9+, python-dotenv 1.0+
**Storage**: Neon PostgreSQL (serverless) with SQLModel ORM
**Testing**: pytest 7.4+, pytest-asyncio 0.21+, httpx 0.25+ (for API testing)
**Target Platform**: Linux/Windows server, containerized deployment (Docker)
**Project Type**: Web application backend (FastAPI REST API)
**Performance Goals**: <2 seconds per API operation, support 100+ concurrent users
**Constraints**: <200ms p95 latency for task operations, stateless design for horizontal scaling
**Scale/Scope**: Initial target 1000+ users, 10000+ tasks, single backend service

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### ✅ Principle I: Spec-Driven Development
- Specification approved in spec.md
- All 30 functional requirements mapped to implementation
- No implementation before spec completion

### ✅ Principle II: Security-First Architecture
- JWT authentication on all protected endpoints (FR-004, FR-006)
- User ID extracted from verified JWT payload (FR-005)
- URL user_id validated against JWT (FR-007)
- Database queries filtered by authenticated user_id (FR-010, FR-011, FR-012, FR-013)
- Password hashing with bcrypt (FR-001)
- No cross-user data leakage (FR-015)

### ✅ Principle III: Deterministic Behavior
- All configuration via environment variables (DATABASE_URL, BETTER_AUTH_SECRET)
- No environment-specific code paths
- Consistent error responses for same inputs

### ✅ Principle IV: Separation of Concerns
- Backend only: business logic and data access
- No UI rendering or frontend logic
- Clear API contracts for frontend integration
- Database access only through SQLModel ORM

### ✅ Principle V: Production Realism
- Real Neon PostgreSQL database (no in-memory DB)
- Real JWT tokens with signature verification
- Real bcrypt password hashing
- HTTP requests/responses match production patterns

### ✅ Principle VI: Explicit API Contracts
- All endpoints documented in contracts/ directory
- Request/response schemas defined with Pydantic models
- Authentication requirements explicit for each endpoint
- Standard HTTP status codes (200, 201, 204, 400, 401, 403, 404, 422)

### ✅ Principle VII: Stateless Backend
- No server-side session storage
- All state in JWT tokens or database
- Horizontally scalable design

### ✅ Principle VIII: No Hard-Coded Secrets
- DATABASE_URL from environment
- BETTER_AUTH_SECRET from environment
- .env file for local development (gitignored)

### ✅ Principle IX: Simplicity and YAGNI
- Direct SQLModel queries (no repository abstraction)
- Minimal middleware (JWT verification only)
- No premature optimization or unused features

**Gate Status**: ✅ PASSED - All constitution principles satisfied

## Project Structure

### Documentation (this feature)

```text
specs/001-task-api-backend/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
│   ├── auth-endpoints.md
│   └── task-endpoints.md
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
backend/
├── src/
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py          # User SQLModel
│   │   └── task.py          # Task SQLModel
│   ├── api/
│   │   ├── __init__.py
│   │   ├── auth.py          # Signup/signin endpoints
│   │   ├── tasks.py         # Task CRUD endpoints
│   │   └── deps.py          # JWT dependency injection
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py        # Environment config
│   │   ├── security.py      # JWT + password utilities
│   │   └── database.py      # DB engine and session
│   └── main.py              # FastAPI app instance
├── tests/
│   ├── __init__.py
│   ├── test_auth.py         # Auth endpoint tests
│   └── test_tasks.py        # Task endpoint tests
├── .env.example             # Example environment variables
├── requirements.txt         # Python dependencies
└── README.md                # Setup instructions
```

**Structure Decision**: Web application backend structure selected. Backend is standalone FastAPI service that exposes REST API consumed by separate Next.js frontend. No frontend code in this repository. Backend deployed independently with containerization support.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

No violations - all constitution principles satisfied without exceptions.

## Phase 0: Research

See [research.md](./research.md) for:
- FastAPI project structure best practices
- SQLModel with asyncio patterns
- JWT authentication middleware implementation
- Neon PostgreSQL connection pooling configuration
- Password hashing with bcrypt
- CORS configuration for cross-origin requests
- Error handling and validation patterns

## Phase 1: Design

### Data Model

See [data-model.md](./data-model.md) for complete entity definitions.

**Entities**:
- User: id, email (unique), password_hash, created_at, updated_at
- Task: id, user_id (FK), title, description, completed, created_at, updated_at

**Relationships**:
- User 1:N Task (one user owns many tasks)
- Foreign key constraint enforces referential integrity

### API Contracts

See [contracts/](./contracts/) directory for detailed endpoint specifications.

**Authentication Endpoints** (contracts/auth-endpoints.md):
- POST /api/auth/signup - Create account and return JWT
- POST /api/auth/signin - Verify credentials and return JWT

**Task Endpoints** (contracts/task-endpoints.md):
- GET /api/users/:user_id/tasks - List user's tasks
- POST /api/users/:user_id/tasks - Create new task
- GET /api/users/:user_id/tasks/:task_id - Get single task
- PUT /api/users/:user_id/tasks/:task_id - Update task
- DELETE /api/users/:user_id/tasks/:task_id - Delete task

**Shared Patterns**:
- All task endpoints require JWT in Authorization header
- All task endpoints validate user_id in URL matches JWT
- Structured error responses with detail, error_code, status

### Development Quickstart

See [quickstart.md](./quickstart.md) for:
- Local development setup
- Environment variable configuration
- Database initialization
- Running the development server
- Testing endpoints with curl/httpx
- Common troubleshooting

## Phase 2: Task Breakdown

Task breakdown will be generated by `/sp.tasks` command after this planning phase completes. Tasks will implement:
1. Database models and migrations
2. JWT authentication middleware
3. Auth endpoints (signup/signin)
4. Task CRUD endpoints with authorization
5. Error handling and validation
6. Integration tests

## Dependencies & Prerequisites

**External Services**:
- Neon PostgreSQL database (provision before implementation)
- DATABASE_URL connection string
- BETTER_AUTH_SECRET environment variable (shared with frontend)

**Development Tools**:
- Python 3.11+ runtime
- pip or uv for package management
- Docker (optional, for containerized deployment)
- pytest for testing

**Integration Points**:
- Frontend will call these API endpoints
- Frontend will provide JWT in Authorization header
- Frontend responsible for token storage and refresh

## Security Considerations

1. **Password Security**: Bcrypt with salt rounds ≥12
2. **JWT Validation**: Verify signature with BETTER_AUTH_SECRET on every request
3. **Authorization**: Always check JWT user_id matches URL user_id
4. **SQL Injection**: SQLModel parameterized queries prevent injection
5. **CORS**: Restrict origins to known frontend domains in production
6. **Error Messages**: Never expose sensitive data (hashes, stack traces) in API responses
7. **Rate Limiting**: Not implemented in v1 (add if abuse detected)

## Non-Functional Requirements

**Performance**:
- Target <200ms p95 latency for task operations
- Support 100+ concurrent users
- Database connection pooling (5-10 connections)

**Reliability**:
- Graceful error handling for DB connection failures
- Transaction rollback on errors
- 99.9% API availability target

**Scalability**:
- Stateless design enables horizontal scaling
- Database is bottleneck (Neon handles scaling)
- Add read replicas if needed

**Observability**:
- Structured logging for auth failures
- Request/response logging (excluding sensitive data)
- Health check endpoint for monitoring

## Deployment Notes

1. **Environment Variables** (required):
   - DATABASE_URL=postgresql://...
   - BETTER_AUTH_SECRET=<shared-secret>
   - CORS_ORIGINS=http://localhost:3000 (comma-separated)

2. **Database Setup**:
   - Run SQL schema creation script
   - Verify connection with test query
   - Enable connection pooling

3. **Container Deployment**:
   - Dockerfile included in backend/
   - Expose port 8000
   - Health check on GET /health

4. **Production Checklist**:
   - Set CORS_ORIGINS to actual frontend domain
   - Use strong BETTER_AUTH_SECRET (32+ characters)
   - Enable HTTPS only in production
   - Configure database connection pooling
   - Set up logging and monitoring

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| JWT secret mismatch between frontend/backend | Medium | High | Document secret sharing process, validate on startup |
| Database connection pool exhaustion | Low | High | Configure reasonable pool size, monitor connections |
| Cross-user data leakage bug | Low | Critical | Comprehensive authorization tests, code review |
| Password hash algorithm weak | Low | High | Use bcrypt with ≥12 rounds, document in security.py |
| CORS misconfiguration blocking frontend | Medium | Medium | Test cross-origin requests in development |

## Success Metrics

Aligned with spec.md Success Criteria:
- SC-001: Signup completes in <30s ✅
- SC-002: Task creation + list in <5s ✅
- SC-003: Zero cross-user data leakage ✅ (enforced by tests)
- SC-004: 100% invalid token rejection ✅ (JWT middleware)
- SC-005: 100+ concurrent users ✅ (async FastAPI)
- SC-006: <2s per operation ✅ (target <200ms p95)
- SC-007: 99.9% availability ✅ (stateless design)

## Next Steps

1. Review this plan for completeness
2. Run `/sp.tasks` to generate actionable task breakdown
3. Assign tasks to specialized agents:
   - `auth-security-engineer` for authentication implementation
   - `fastapi-backend` for API endpoints
   - `neon-database-architect` for database schema
4. Execute tasks in dependency order
5. Validate against constitution and spec requirements
