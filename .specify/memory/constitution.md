<!--
Sync Impact Report:
Version: 0.0.0 → 1.0.0
Modified principles: Initial creation
Added sections: All sections created from scratch
  - Core Principles (9 principles)
  - Technology Stack
  - Code Standards
  - Security Requirements
  - Quality Standards
  - Development Workflow
  - Governance
Removed sections: N/A (initial version)
Templates status:
  ✅ plan-template.md - Constitution Check section will reference these principles
  ✅ spec-template.md - Requirements and scope align with principles
  ✅ tasks-template.md - Task categorization reflects principles
Follow-up TODOs: None
-->

# Phase II Multi-User Todo Full-Stack Application Constitution

## Core Principles

### I. Spec-Driven Development (NON-NEGOTIABLE)

**Rule**: No implementation without approved specifications.

- Every feature must have a written specification in `specs/<feature>/spec.md`
- Specifications must be reviewed and approved before implementation begins
- Changes to features require specification updates first
- All implementation must map directly to specification requirements

**Rationale**: Ensures clarity, prevents scope creep, enables hackathon judges to evaluate the disciplined development process, and creates an audit trail of all decisions.

### II. Security-First Architecture (NON-NEGOTIABLE)

**Rule**: Authentication, authorization, and data isolation are mandatory for all features.

- All API endpoints must verify JWT authentication
- User identity derived exclusively from verified JWT payload
- All database queries filtered by authenticated user ID
- No cross-user data leakage under any scenario
- Authorization header format: `Bearer <token>`
- Backend must independently verify JWT signatures

**Rationale**: Multi-user systems require strict data isolation. Security cannot be retrofitted—it must be built in from the start.

### III. Deterministic Behavior

**Rule**: Same input → same output across all environments.

- No environment-specific behavior in application logic
- All configuration via environment variables
- Reproducible builds and deployments
- Predictable error responses for same failure conditions

**Rationale**: Ensures reliability, simplifies debugging, and enables confident deployment across development, staging, and production.

### IV. Separation of Concerns

**Rule**: Frontend, backend, authentication, and database must be clearly isolated.

- Frontend: Next.js 16+ (App Router) - UI and user interaction only
- Backend: Python FastAPI - Business logic and data access only
- Authentication: Better Auth with JWT - Identity management only
- Database: Neon PostgreSQL with SQLModel - Data persistence only
- Each layer communicates through well-defined contracts
- No business logic in frontend; no UI logic in backend

**Rationale**: Clear boundaries enable independent development, testing, and deployment of each layer. Facilitates parallel work by specialized agents.

### V. Production Realism

**Rule**: Use real authentication, real database, and real API contracts—no mocks or shortcuts in core flows.

- Real JWT tokens issued and verified
- Real PostgreSQL database with Neon
- Real HTTP requests between frontend and backend
- No in-memory databases or mock auth in main paths
- Test doubles only in isolated unit tests

**Rationale**: Builds production-ready systems from day one. Exposes integration issues early rather than at deployment time.

### VI. Explicit API Contracts

**Rule**: Every API endpoint must have defined schema, auth rules, and error states.

Required for each endpoint:
- Request schema (parameters, body, headers)
- Response schema (success and error cases)
- Authentication requirements
- Authorization rules
- HTTP status codes: 200 (OK), 201 (Created), 401 (Unauthorized), 403 (Forbidden), 404 (Not Found), 422 (Validation Error)
- REST conventions followed strictly (GET/POST/PUT/DELETE semantics)

**Rationale**: Eliminates ambiguity between frontend and backend teams. Prevents integration failures and enables parallel development.

### VII. Stateless Backend

**Rule**: No server-side sessions; all state in JWT tokens or database.

- Backend services do not store user session state
- JWT tokens carry necessary identity claims
- Database is single source of truth for persistent state
- Horizontally scalable by design

**Rationale**: Enables true stateless horizontal scaling. Simplifies deployment and disaster recovery.

### VIII. No Hard-Coded Secrets

**Rule**: All secrets via environment variables; never committed to repository.

- JWT secrets in `BETTER_AUTH_SECRET` environment variable
- Database credentials in `DATABASE_URL` environment variable
- API keys and tokens externalized
- `.env` files for local development (gitignored)
- Documentation includes required environment variables

**Rationale**: Prevents credential leaks. Enables secure deployment across environments without code changes.

### IX. Simplicity and YAGNI (You Aren't Gonna Need It)

**Rule**: Build only what is specified; no premature abstractions or unused features.

- Implement requirements as stated
- No "future-proofing" unless explicitly required
- Prefer straightforward solutions over clever ones
- Refactor only when complexity is proven necessary

**Rationale**: Reduces development time, minimizes bugs, and keeps codebase maintainable. Particularly critical in time-constrained hackathon environment.

## Technology Stack

**Fixed and Non-Negotiable**:

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Frontend | Next.js | 16+ | React framework with App Router |
| Frontend Styling | Tailwind CSS | Latest | Utility-first CSS framework |
| Backend | Python FastAPI | Latest | High-performance API framework |
| ORM | SQLModel | Latest | Python SQL toolkit with Pydantic integration |
| Database | Neon PostgreSQL | Serverless | Production-grade PostgreSQL |
| Authentication | Better Auth | Latest | JWT-based authentication |
| Workflow | Spec-Kit Plus | Latest | Spec-Driven Development framework |

**Stack Constraints**:
- Backend and frontend must be independently deployable
- All components must support containerization
- Database must support connection pooling for serverless

## Code Standards

### REST API Conventions

**Endpoints must follow**:
- `GET /api/users/:user_id/tasks` - List user's tasks
- `POST /api/users/:user_id/tasks` - Create new task
- `GET /api/users/:user_id/tasks/:task_id` - Get single task
- `PUT /api/users/:user_id/tasks/:task_id` - Update task
- `DELETE /api/users/:user_id/tasks/:task_id` - Delete task

**Requirements**:
- URL `user_id` must match authenticated user ID (enforce in backend)
- All endpoints return JSON
- Errors include meaningful messages
- Standard HTTP status codes

### Naming Conventions

**Consistency across all layers**:
- Database: snake_case (e.g., `user_id`, `task_title`)
- Backend Python: snake_case (e.g., `user_id`, `task_title`)
- Frontend TypeScript: camelCase (e.g., `userId`, `taskTitle`)
- API endpoints: kebab-case with snake_case params (e.g., `/api/users/:user_id/tasks`)
- Environment variables: UPPER_SNAKE_CASE (e.g., `DATABASE_URL`)

### Error Handling

**Backend must return structured errors**:
```json
{
  "detail": "Human-readable error message",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**Status Codes**:
- 200 OK - Successful GET/PUT
- 201 Created - Successful POST
- 204 No Content - Successful DELETE
- 400 Bad Request - Invalid input
- 401 Unauthorized - Missing or invalid JWT
- 403 Forbidden - Valid JWT but insufficient permissions
- 404 Not Found - Resource does not exist
- 422 Unprocessable Entity - Validation error

### Testing Requirements

**When Explicitly Requested**:
- Unit tests for business logic
- Integration tests for API endpoints
- End-to-end tests for critical user flows
- Test coverage reported

**Always Required**:
- Manual testing of all user stories
- Verification of authentication and authorization
- Cross-user data isolation validation

## Security Requirements

### JWT Token Security

**Implementation**:
- JWT secret shared via `BETTER_AUTH_SECRET` environment variable
- Frontend stores JWT in secure, httpOnly cookies (Better Auth handles this)
- Backend verifies JWT signature on every request
- JWT expiry enforced (typical: 24 hours)
- Refresh token rotation supported

**Claims Required**:
- `sub` (subject) - User ID
- `exp` (expiration) - Token expiry timestamp
- `iat` (issued at) - Token issuance timestamp

### Authorization Enforcement

**Backend Must**:
1. Extract user ID from verified JWT
2. Validate URL `user_id` matches JWT `sub` claim
3. Filter all database queries by authenticated user ID
4. Reject mismatched requests with 403 Forbidden

**Frontend Should**:
- Include `Authorization: Bearer <token>` header on all API requests
- Redirect to login on 401 responses
- Display user-friendly error messages on 403

### Data Isolation

**Database Level**:
- All queries include `WHERE user_id = <authenticated_user_id>`
- No global queries that return cross-user data
- Foreign keys enforce referential integrity

**Application Level**:
- Task ownership validated on create, read, update, delete
- User cannot see, modify, or delete another user's tasks
- Admin endpoints (if any) have separate authorization

## Quality Standards

### Documentation

**Required**:
- Clear specifications readable by hackathon judges
- API endpoint documentation with examples
- Environment variable requirements
- Setup and deployment instructions

**Format**:
- Markdown for all documentation
- Code examples in fenced code blocks with language tags
- Inline comments only where logic is non-obvious

### Code Clarity

**Prefer**:
- Explicit over implicit
- Verbose over clever
- Self-documenting names over comments
- Small functions with single responsibilities

**Avoid**:
- Magic numbers or strings
- Deep nesting (max 3 levels)
- Side effects in functions marked as "getters"
- Global state

### Assumptions and Edge Cases

**Document**:
- Any assumptions about input data
- Handling of edge cases (empty lists, null values, etc.)
- Limitations and known issues
- Future considerations (without implementing them)

## Development Workflow

### Agentic Dev Stack Process

**Phase 0: Constitution** (this document)
- Define principles, standards, and constraints
- Establish technology stack
- Set quality and security requirements

**Phase 1: Specification** (`/sp.specify`)
- Write feature specification in `specs/<feature>/spec.md`
- Define user stories with acceptance criteria
- Document API contracts

**Phase 2: Planning** (`/sp.plan`)
- Architectural design in `specs/<feature>/plan.md`
- Data model design
- API endpoint details
- Integration approach

**Phase 3: Task Breakdown** (`/sp.tasks`)
- Generate actionable task list in `specs/<feature>/tasks.md`
- Dependency-ordered execution
- Testable units of work

**Phase 4: Implementation** (`/sp.implement`)
- Execute tasks via specialized agents:
  - `auth-security-engineer` - Authentication flows
  - `frontend-nextjs` - UI components and pages
  - `neon-database-architect` - Database schema and queries
  - `fastapi-backend` - API endpoints and business logic

**Phase 5: Verification**
- Manual testing against acceptance criteria
- Security validation (authentication, authorization, data isolation)
- Cross-user testing

**Phase 6: Documentation** (`/sp.phr`)
- Prompt History Records for traceability
- Architecture Decision Records for significant choices

### Agent Assignments

**Use specialized agents for domain-specific work**:

| Agent | Responsibility | Invocation |
|-------|----------------|------------|
| `auth-security-engineer` | Better Auth integration, JWT tokens, signup/signin flows | `/sp.implement` with auth tasks |
| `frontend-nextjs` | Next.js 16+ pages, React components, Tailwind CSS styling | `/sp.implement` with frontend tasks |
| `neon-database-architect` | PostgreSQL schema, SQLModel models, migrations, queries | `/sp.implement` with database tasks |
| `fastapi-backend` | REST endpoints, business logic, request/response validation | `/sp.implement` with backend tasks |

**Agent Handoffs**:
- Database agent completes schema → Backend agent implements endpoints
- Backend agent completes API → Frontend agent consumes endpoints
- Auth agent completes flows → All agents integrate authentication

### Git Workflow

**Branching**:
- Main branch: `main` (or default branch)
- Feature branches: `<issue-number>-<feature-name>` (e.g., `1-todo-web-app`)

**Commits**:
- Small, atomic commits
- Descriptive messages following conventional commits
- Co-authored by Claude Code: `Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>`

**Pull Requests**:
- Created via `/sp.git.commit_pr`
- Include summary and test plan
- Link to specifications and tasks

## Governance

### Constitution Authority

**This constitution supersedes all other practices**. When in doubt, refer to this document.

**Amendments**:
- Require documentation of rationale
- Must update version number (semantic versioning)
- Propagate changes to dependent templates
- Record decision in Architecture Decision Record (ADR)

**Versioning**:
- MAJOR: Backward-incompatible governance or principle changes
- MINOR: New principles or significant guidance additions
- PATCH: Clarifications, wording fixes, non-semantic refinements

### Compliance

**All work must verify**:
- Specifications exist and are approved
- Security requirements met (authentication, authorization, isolation)
- API contracts defined and followed
- No hard-coded secrets
- Naming conventions consistent
- Error handling comprehensive

**Quality Gates**:
- Spec review before implementation
- Code review before merge
- Security audit on authentication/authorization code
- Manual testing of all user stories

### Conflict Resolution

**Priority Order**:
1. Security requirements (non-negotiable)
2. Specification requirements (from approved spec)
3. Constitution principles
4. Best practices and conventions
5. Developer judgment

**When principles conflict**: Security wins, then specification requirements, then simplicity.

---

**Version**: 1.0.0
**Ratified**: 2026-02-04
**Last Amended**: 2026-02-04
