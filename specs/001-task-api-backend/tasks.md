# Tasks: Task API Backend

**Input**: Design documents from `/specs/001-task-api-backend/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are OPTIONAL and not included in this task breakdown as they were not explicitly requested in the feature specification.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Web app**: `backend/src/`, `backend/tests/`
- Paths shown below follow backend structure from plan.md

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

**Independent Test**: Backend directory structure exists with all required files and dependencies installed.

- [x] T001 Create backend directory structure per implementation plan (backend/src/{models,api,core}, backend/tests/)
- [x] T002 Create requirements.txt with dependencies: FastAPI 0.100+, SQLModel 0.0.14+, PyJWT 2.8+, bcrypt 4.1+, psycopg2-binary 2.9+, python-dotenv 1.0+, uvicorn 0.24+
- [x] T003 Create .env.example file with DATABASE_URL, BETTER_AUTH_SECRET, CORS_ORIGINS placeholders
- [x] T004 Create .gitignore file (include .env, __pycache__, venv/, .pytest_cache/)
- [x] T005 Create backend/README.md with setup instructions and architecture overview
- [x] T006 [P] Create backend/src/__init__.py (empty marker file)
- [x] T007 [P] Create backend/src/models/__init__.py (empty marker file)
- [x] T008 [P] Create backend/src/api/__init__.py (empty marker file)
- [x] T009 [P] Create backend/src/core/__init__.py (empty marker file)
- [x] T010 [P] Create backend/tests/__init__.py (empty marker file)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure needed by all user stories

**Independent Test**: Database connection works, configuration loads from environment, security utilities function correctly.

### Database & Configuration

- [x] T011 Implement configuration loader in backend/src/core/config.py (load DATABASE_URL, BETTER_AUTH_SECRET, CORS_ORIGINS from env)
- [x] T012 Implement database engine and session in backend/src/core/database.py (SQLModel engine with connection pooling, get_session dependency)
- [x] T013 Create SQL schema script in backend/schema.sql (users and tasks tables per data-model.md)

### Security Infrastructure

- [x] T014 Implement password hashing utilities in backend/src/core/security.py (hash_password and verify_password using bcrypt with 12 rounds)
- [x] T015 Implement JWT utilities in backend/src/core/security.py (create_access_token and decode_access_token using PyJWT with HS256)
- [x] T016 Implement JWT authentication dependency in backend/src/api/deps.py (get_current_user extracts user_id from Authorization header, verifies JWT)

### FastAPI Application

- [x] T017 Create FastAPI app instance in backend/src/main.py (include CORS middleware with env-configured origins)
- [x] T018 Add health check endpoint in backend/src/main.py (GET /health returns {"status": "ok"})

---

## Phase 3: User Story 1 - User Registration and Authentication (Priority: P1)

**Purpose**: Foundation for identity and security - users can create accounts and sign in

**Why P1**: Without authentication, no way to identify users or enforce data isolation

**Independent Test**:
1. Signup with valid email/password returns 201 and JWT token
2. Signin with correct credentials returns 200 and JWT token
3. Invalid credentials return 401
4. JWT token can be verified and user_id extracted

**Delivers**: Ability to establish user identity and secure access

### Data Model

- [x] T019 [US1] Create User model in backend/src/models/user.py (SQLModel with id, email, password_hash, created_at, updated_at per data-model.md)

### API Endpoints

- [x] T020 [US1] Implement signup endpoint in backend/src/api/auth.py (POST /api/auth/signup - validate email/password, hash password, create user, return JWT per contracts/auth-endpoints.md)
- [x] T021 [US1] Implement signin endpoint in backend/src/api/auth.py (POST /api/auth/signin - verify credentials, return JWT per contracts/auth-endpoints.md)
- [x] T022 [US1] Register auth router in backend/src/main.py (include /api/auth routes)

### Validation & Error Handling

- [x] T023 [US1] Add Pydantic models for auth requests/responses in backend/src/api/auth.py (SignupRequest, SigninRequest, AuthResponse)
- [x] T024 [US1] Implement error handlers in backend/src/main.py (custom exception handlers for 400, 401, 422, 500 with structured JSON response)

---

## Phase 4: User Story 2 - Create and List Tasks (Priority: P2)

**Purpose**: Core MVP - users can create tasks and view their task list

**Why P2**: After authentication, this delivers the core value proposition of task management

**Independent Test**:
1. Authenticate as user
2. Create task via POST /api/users/:user_id/tasks
3. List tasks via GET /api/users/:user_id/tasks
4. Verify only authenticated user's tasks returned (data isolation)

**Delivers**: Core task management capability

**Dependencies**: Requires Phase 3 (User Story 1) complete - needs authentication working

### Data Model

- [x] T025 [US2] Create Task model in backend/src/models/task.py (SQLModel with id, user_id, title, description, completed, created_at, updated_at per data-model.md)

### API Endpoints

- [x] T026 [US2] Implement create task endpoint in backend/src/api/tasks.py (POST /api/users/:user_id/tasks - validate ownership, create task with user_id from JWT per contracts/task-endpoints.md)
- [x] T027 [US2] Implement list tasks endpoint in backend/src/api/tasks.py (GET /api/users/:user_id/tasks - filter by authenticated user_id, return sorted by created_at DESC per contracts/task-endpoints.md)
- [x] T028 [US2] Register tasks router in backend/src/main.py (include /api/users/:user_id/tasks routes)

### Authorization

- [x] T029 [US2] Implement user_id validation middleware in backend/src/api/tasks.py (verify URL user_id matches JWT user_id, return 403 if mismatch)

### Pydantic Models

- [x] T030 [P] [US2] Add Pydantic models for task requests/responses in backend/src/api/tasks.py (TaskCreate, TaskResponse, TaskListResponse)

---

## Phase 5: User Story 3 - Update Task Status (Priority: P3)

**Purpose**: Task state management - users can mark tasks complete and update details

**Why P3**: Essential for tracking progress, but app still useful without it

**Independent Test**:
1. Create task as authenticated user
2. Update task completed status via PUT /api/users/:user_id/tasks/:task_id
3. Update task title/description
4. Verify unauthorized user cannot update (403 Forbidden)

**Delivers**: Task state management and editing capability

**Dependencies**: Requires Phase 4 (User Story 2) complete - needs tasks to exist

### API Endpoints

- [x] T031 [US3] Implement get single task endpoint in backend/src/api/tasks.py (GET /api/users/:user_id/tasks/:task_id - verify ownership, return task or 404 per contracts/task-endpoints.md)
- [x] T032 [US3] Implement update task endpoint in backend/src/api/tasks.py (PUT /api/users/:user_id/tasks/:task_id - verify ownership, update fields, return updated task or 403/404 per contracts/task-endpoints.md)

### Pydantic Models

- [x] T033 [P] [US3] Add Pydantic model for task update in backend/src/api/tasks.py (TaskUpdate with optional title, description, completed fields)

---

## Phase 6: User Story 4 - Delete Tasks (Priority: P4)

**Purpose**: Task cleanup - users can permanently remove tasks

**Why P4**: Useful but not essential for initial value delivery

**Independent Test**:
1. Create task as authenticated user
2. Delete task via DELETE /api/users/:user_id/tasks/:task_id
3. Verify task no longer in list
4. Verify unauthorized user cannot delete (403 Forbidden)

**Delivers**: Task cleanup capability

**Dependencies**: Requires Phase 4 (User Story 2) complete - needs tasks to exist

### API Endpoints

- [x] T034 [US4] Implement delete task endpoint in backend/src/api/tasks.py (DELETE /api/users/:user_id/tasks/:task_id - verify ownership, delete task, return 204 or 403/404 per contracts/task-endpoints.md)

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Production readiness and developer experience

**Independent Test**: All endpoints return consistent error formats, API documentation accessible, deployment-ready.

### Documentation

- [x] T035 [P] Update backend/README.md with API documentation links and endpoint summary
- [x] T036 [P] Verify FastAPI auto-generated docs accessible at /docs and /redoc

### Environment & Deployment

- [x] T037 [P] Create Dockerfile in backend/ directory (Python 3.11 base, install deps, expose port 8000, run uvicorn)
- [x] T038 [P] Update .env.example with complete environment variable documentation and example values

---

## Dependency Graph

```
Phase 1 (Setup)
    ↓
Phase 2 (Foundational)
    ↓
Phase 3 (US1: Auth) ← BLOCKING for all subsequent phases
    ↓
Phase 4 (US2: Create/List Tasks) ← BLOCKING for US3, US4
    ↓
Phase 5 (US3: Update Tasks) ← Independent from US4
    ↓
Phase 6 (US4: Delete Tasks) ← Independent from US3
    ↓
Phase 7 (Polish)
```

**Critical Path**: Phase 1 → Phase 2 → Phase 3 (US1) → Phase 4 (US2) → Phase 7

**MVP Scope**: Phase 1 + Phase 2 + Phase 3 (US1) only = Authentication working

**Incremental Delivery**:
- **v0.1 (MVP)**: Phase 1-3 (Auth only) - Users can signup/signin
- **v0.2**: + Phase 4 (US2) - Users can create and list tasks
- **v0.3**: + Phase 5 (US3) - Users can update tasks
- **v1.0**: + Phase 6 (US4) + Phase 7 - Full feature set with polish

---

## Parallel Execution Opportunities

### Phase 1 (Setup)
Can run in parallel after T005:
- T006, T007, T008, T009, T010 (all __init__.py files)

### Phase 2 (Foundational)
Can run in parallel after T013:
- T014, T015 (both in security.py, but different functions)

### Phase 4 (US2)
Can run in parallel after T028:
- T030 (Pydantic models - independent from endpoints)

### Phase 5 (US3)
Can run in parallel after T032:
- T033 (Pydantic model - independent from endpoint)

### Phase 7 (Polish)
All tasks can run in parallel:
- T035, T036, T037, T038

---

## Implementation Strategy

### Agent Assignments

**Phase 2 (Foundational)**:
- T011-T013: `neon-database-architect` (database setup)
- T014-T016: `auth-security-engineer` (security infrastructure)
- T017-T018: `fastapi-backend` (FastAPI app)

**Phase 3 (US1: Auth)**:
- T019: `neon-database-architect` (User model)
- T020-T024: `auth-security-engineer` (authentication endpoints)

**Phase 4 (US2: Create/List)**:
- T025: `neon-database-architect` (Task model)
- T026-T030: `fastapi-backend` (task endpoints)

**Phase 5 (US3: Update)**:
- T031-T033: `fastapi-backend` (update endpoint)

**Phase 6 (US4: Delete)**:
- T034: `fastapi-backend` (delete endpoint)

**Phase 7 (Polish)**:
- T035-T038: `fastapi-backend` (documentation and deployment)

### Story-Based Development

Each user story phase is **independently testable**:

1. **US1 (Auth)**: Test with curl/httpie
   ```bash
   curl -X POST localhost:8000/api/auth/signup -d '{"email":"test@test.com","password":"testpass"}'
   ```

2. **US2 (Create/List)**: Test with authenticated requests
   ```bash
   curl -X POST localhost:8000/api/users/{id}/tasks -H "Authorization: Bearer {token}" -d '{"title":"Test"}'
   curl -X GET localhost:8000/api/users/{id}/tasks -H "Authorization: Bearer {token}"
   ```

3. **US3 (Update)**: Test updates
   ```bash
   curl -X PUT localhost:8000/api/users/{id}/tasks/{task_id} -H "Authorization: Bearer {token}" -d '{"completed":true}'
   ```

4. **US4 (Delete)**: Test deletion
   ```bash
   curl -X DELETE localhost:8000/api/users/{id}/tasks/{task_id} -H "Authorization: Bearer {token}"
   ```

### Development Workflow

1. **Phase 1-2**: Setup infrastructure (all agents)
2. **Phase 3 (US1)**: Build authentication (MVP: signup/signin working)
3. **Phase 4 (US2)**: Add task creation/listing (MVP: users can manage tasks)
4. **Phase 5 (US3)**: Add task updates (enhancement: task state management)
5. **Phase 6 (US4)**: Add task deletion (enhancement: cleanup)
6. **Phase 7**: Polish for production

**Daily Demos**: After each phase, demonstrate working functionality to stakeholders.

---

## Task Summary

**Total Tasks**: 38

**By Phase**:
- Phase 1 (Setup): 10 tasks
- Phase 2 (Foundational): 8 tasks
- Phase 3 (US1: Auth): 6 tasks
- Phase 4 (US2: Create/List): 6 tasks
- Phase 5 (US3: Update): 3 tasks
- Phase 6 (US4: Delete): 1 task
- Phase 7 (Polish): 4 tasks

**By User Story**:
- US1 (Auth): 6 tasks
- US2 (Create/List): 6 tasks
- US3 (Update): 3 tasks
- US4 (Delete): 1 task
- Shared Infrastructure: 22 tasks

**Parallelizable Tasks**: 11 tasks marked with [P]

**Estimated Completion**:
- MVP (US1 only): 24 tasks (Phases 1-3)
- Core Feature (US1+US2): 30 tasks (Phases 1-4)
- Full Feature Set: 38 tasks (All phases)

---

## Acceptance Criteria

### Phase 3 (US1) Complete When:
- [ ] User can signup with email/password and receive JWT
- [ ] User can signin with credentials and receive JWT
- [ ] Invalid credentials return 401
- [ ] JWT can be verified and user_id extracted
- [ ] All auth endpoints follow contracts/auth-endpoints.md

### Phase 4 (US2) Complete When:
- [x] Authenticated user can create task
- [x] Authenticated user can list their tasks
- [x] User A cannot see User B's tasks (data isolation verified)
- [x] Tasks sorted by created_at DESC
- [x] All task endpoints follow contracts/task-endpoints.md

### Phase 5 (US3) Complete When:
- [x] User can update task completed status
- [x] User can update task title/description
- [x] User cannot update another user's task (403)
- [x] Updating non-existent task returns 404

### Phase 6 (US4) Complete When:
- [x] User can delete their own task
- [x] User cannot delete another user's task (403)
- [x] Deleted task no longer appears in list
- [x] Deleting non-existent task returns 404

### Phase 7 (Polish) Complete When:
- [x] API documentation accessible at /docs
- [x] Dockerfile builds successfully
- [x] Environment variables documented
- [x] README complete with setup instructions

---

## Next Steps

1. **Review Tasks**: Validate task breakdown covers all 30 functional requirements from spec.md
2. **Provision Database**: Create Neon PostgreSQL database and get connection string
3. **Set Environment Variables**: Configure DATABASE_URL and BETTER_AUTH_SECRET
4. **Execute Tasks**: Run `/sp.implement` to execute tasks via specialized agents
5. **Test Each Phase**: Verify acceptance criteria after each user story phase
6. **Deploy**: Use Dockerfile for containerized deployment after Phase 7

---

## Notes

- **No Tests Included**: Tests not explicitly requested in specification, focusing on implementation only
- **Story Independence**: Each user story phase (3-6) is independently testable
- **Security-First**: User_id validation enforced at every task endpoint (T029)
- **Data Isolation**: Enforced through JWT verification (T016) and ownership checks (T029)
- **Constitution Aligned**: All tasks follow constitution principles (stateless, secure, simple)
