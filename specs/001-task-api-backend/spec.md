# Feature Specification: Task API Backend

**Feature Branch**: `001-task-api-backend`
**Created**: 2026-02-04
**Status**: Draft
**Input**: User description: "Backend Core and Data layer for Todo full-stack web Application - This includes user authentication (signup/signin with Better Auth JWT), task CRUD operations (create, read, update, delete tasks), and database schema design with SQLModel for Neon PostgreSQL. The backend must enforce user data isolation, verify JWT tokens on all requests, and provide REST API endpoints that the Next.js frontend will consume."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - User Registration and Authentication (Priority: P1)

A new user needs to create an account and sign in to access their personal task list. The system must securely store credentials, issue JWT tokens, and verify those tokens on subsequent requests.

**Why this priority**: Without authentication, there is no way to identify users or enforce data isolation. This is the foundation for all other features.

**Independent Test**: Can be fully tested by registering a new user via signup endpoint, receiving a JWT token, and using that token to access a protected endpoint. Delivers ability to establish user identity and secure access.

**Acceptance Scenarios**:

1. **Given** no existing account, **When** user submits valid email and password to signup endpoint, **Then** system creates account, stores hashed password, and returns JWT token with user ID
2. **Given** existing account, **When** user submits correct credentials to signin endpoint, **Then** system verifies credentials and returns valid JWT token
3. **Given** existing account, **When** user submits incorrect password to signin endpoint, **Then** system returns 401 Unauthorized error
4. **Given** JWT token in Authorization header, **When** user makes request to protected endpoint, **Then** backend verifies token signature and extracts user ID from token payload
5. **Given** expired or invalid JWT token, **When** user makes request to protected endpoint, **Then** backend returns 401 Unauthorized error

---

### User Story 2 - Create and List Tasks (Priority: P2)

An authenticated user wants to create new tasks and view all their existing tasks. Each task belongs to exactly one user and cannot be seen by other users.

**Why this priority**: After authentication, the core value proposition is managing tasks. Creating and viewing tasks represents the minimum viable product for a todo application.

**Independent Test**: Can be fully tested by authenticating as a user, creating multiple tasks via POST endpoint, then retrieving the task list via GET endpoint. Delivers core task management capability.

**Acceptance Scenarios**:

1. **Given** authenticated user with valid JWT, **When** user submits task with title and description to create endpoint, **Then** system stores task with user_id from JWT and returns task with generated ID and timestamps
2. **Given** authenticated user with existing tasks, **When** user requests task list, **Then** system returns only tasks belonging to that user (filtered by user_id)
3. **Given** authenticated user, **When** user creates task with only title (no description), **Then** system accepts and stores task with null/empty description
4. **Given** user A with tasks and user B authenticated, **When** user B requests task list, **Then** user B sees zero tasks (strict data isolation)

---

### User Story 3 - Update Task Status (Priority: P3)

An authenticated user wants to mark tasks as complete or update task details. Changes must only apply to tasks owned by the authenticated user.

**Why this priority**: Updating task status (complete/incomplete) is essential for tracking progress, but the application is still useful without this if users can create and view tasks.

**Independent Test**: Can be fully tested by creating a task as authenticated user, then updating the task's completed status or details via PUT endpoint. Delivers task state management.

**Acceptance Scenarios**:

1. **Given** authenticated user with existing task, **When** user submits update with completed=true to task endpoint, **Then** system updates task status and returns updated task
2. **Given** authenticated user with existing task, **When** user submits update with new title/description, **Then** system updates task details and returns updated task
3. **Given** user A owns task X, **When** user B (authenticated) attempts to update task X, **Then** system returns 403 Forbidden (user_id in JWT does not match task owner)
4. **Given** authenticated user, **When** user attempts to update non-existent task ID, **Then** system returns 404 Not Found

---

### User Story 4 - Delete Tasks (Priority: P4)

An authenticated user wants to permanently remove tasks they no longer need. Deletion must only work for tasks owned by the authenticated user.

**Why this priority**: While useful, deletion is not essential for initial value delivery. Users can still create, view, and update tasks without deletion capability.

**Independent Test**: Can be fully tested by creating a task as authenticated user, deleting it via DELETE endpoint, then verifying it no longer appears in task list. Delivers task cleanup capability.

**Acceptance Scenarios**:

1. **Given** authenticated user with existing task, **When** user sends DELETE request to task endpoint, **Then** system removes task and returns 204 No Content
2. **Given** user A owns task X, **When** user B (authenticated) attempts to delete task X, **Then** system returns 403 Forbidden
3. **Given** authenticated user, **When** user attempts to delete non-existent task ID, **Then** system returns 404 Not Found
4. **Given** authenticated user deletes task, **When** user requests task list, **Then** deleted task does not appear in results

---

### Edge Cases

- What happens when user provides extremely long task title (10,000+ characters)?
- What happens when user submits duplicate signup with same email address?
- How does system handle concurrent updates to the same task by the same user?
- What happens when JWT token expires mid-session?
- How does system handle malformed JWT tokens or tokens signed with wrong secret?
- What happens when database connection is lost during request processing?
- How does system handle invalid user_id in URL that doesn't match authenticated user?

## Requirements *(mandatory)*

### Functional Requirements

#### Authentication & Authorization

- **FR-001**: System MUST provide signup endpoint that accepts email and password, validates input, hashes password securely, stores user in database, and returns JWT token
- **FR-002**: System MUST provide signin endpoint that accepts email and password, verifies credentials against stored hash, and returns JWT token on success
- **FR-003**: System MUST generate JWT tokens containing user ID (sub claim), issued-at timestamp (iat), and expiration timestamp (exp)
- **FR-004**: System MUST verify JWT signature on all protected endpoints using BETTER_AUTH_SECRET environment variable
- **FR-005**: System MUST extract user ID from verified JWT token payload and use it for all authorization decisions
- **FR-006**: System MUST reject requests with missing, expired, or invalid JWT tokens with 401 Unauthorized status
- **FR-007**: System MUST validate that user_id in request URL matches user ID from JWT token, returning 403 Forbidden if mismatch

#### Task CRUD Operations

- **FR-008**: System MUST provide endpoint to create task with title (required) and description (optional) for authenticated user
- **FR-009**: System MUST automatically set user_id to authenticated user's ID when creating task (never trust client-provided user_id)
- **FR-010**: System MUST provide endpoint to list all tasks belonging to authenticated user, filtered by user_id from JWT
- **FR-011**: System MUST provide endpoint to retrieve single task by ID, verifying task belongs to authenticated user
- **FR-012**: System MUST provide endpoint to update task fields (title, description, completed status), verifying task ownership
- **FR-013**: System MUST provide endpoint to delete task, verifying task ownership before deletion
- **FR-014**: System MUST return 404 Not Found when task ID does not exist in database
- **FR-015**: System MUST return 403 Forbidden when authenticated user attempts to access task owned by different user

#### Data Validation

- **FR-016**: System MUST validate email format on signup/signin (valid email structure)
- **FR-017**: System MUST enforce password minimum length of 8 characters on signup
- **FR-018**: System MUST validate task title is non-empty string (max length 500 characters)
- **FR-019**: System MUST validate task description is string (max length 5000 characters, nullable)
- **FR-020**: System MUST validate completed status is boolean value

#### Data Persistence

- **FR-021**: System MUST persist users with fields: id (primary key), email (unique), password_hash, created_at, updated_at
- **FR-022**: System MUST persist tasks with fields: id (primary key), user_id (foreign key), title, description, completed (boolean), created_at, updated_at
- **FR-023**: System MUST enforce foreign key constraint between tasks.user_id and users.id
- **FR-024**: System MUST set created_at timestamp automatically on record creation
- **FR-025**: System MUST update updated_at timestamp automatically on record modification

#### Error Handling

- **FR-026**: System MUST return structured error responses with detail message, error_code, and status fields
- **FR-027**: System MUST return 400 Bad Request for invalid input format (malformed JSON, wrong types)
- **FR-028**: System MUST return 422 Unprocessable Entity for validation errors (email already exists, password too short)
- **FR-029**: System MUST log all authentication failures with timestamp and attempted email (without password)
- **FR-030**: System MUST NOT expose sensitive information (password hashes, internal errors) in API responses

### Key Entities

- **User**: Represents an individual with an account in the system. Key attributes: unique identifier, email address (unique), hashed password, account creation timestamp. A user owns zero or more tasks.

- **Task**: Represents a single todo item belonging to one user. Key attributes: unique identifier, task title (required), optional description, completion status (boolean), timestamps for creation and last update. Each task belongs to exactly one user (owner).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: User can complete account registration and receive authentication token in under 30 seconds
- **SC-002**: User can create a new task and see it appear in their task list within 5 seconds
- **SC-003**: System enforces complete data isolation - users never see tasks belonging to other users under any circumstances
- **SC-004**: System successfully rejects 100% of requests with invalid or expired authentication tokens
- **SC-005**: System can support at least 100 concurrent authenticated users performing task operations
- **SC-006**: All task operations (create, read, update, delete) complete in under 2 seconds for typical payloads
- **SC-007**: System maintains 99.9% API availability during normal operation (excluding planned maintenance)

## Assumptions

1. **Email uniqueness**: Each email address can only be associated with one account. Duplicate signup attempts with existing email will fail with validation error.

2. **JWT token lifetime**: Tokens expire after 24 hours. Users must re-authenticate after expiration. (Frontend will handle token refresh if implemented)

3. **Password security**: Passwords are hashed using industry-standard bcrypt with appropriate salt rounds. Plain-text passwords are never stored or logged.

4. **Database connection**: Backend has reliable connection to Neon PostgreSQL database via DATABASE_URL environment variable with connection pooling configured.

5. **CORS configuration**: Backend allows cross-origin requests from frontend domain to support separate frontend/backend deployment.

6. **Task limits**: No explicit limit on number of tasks per user (database constraints will naturally limit scale).

7. **Soft delete**: Tasks are permanently deleted (hard delete). No soft delete or trash/recovery functionality in initial version.

8. **Timezone handling**: All timestamps stored in UTC. Timezone conversion is client responsibility if needed.

9. **Rate limiting**: No rate limiting in initial version (may be added later based on abuse patterns).

10. **User profile**: Minimal user profile (email only). No additional profile fields like name, avatar, preferences in initial version.

## Dependencies

- **Neon PostgreSQL Database**: Requires active Neon database instance with connection string in DATABASE_URL environment variable
- **Better Auth JWT Secret**: Requires shared secret in BETTER_AUTH_SECRET environment variable for JWT signing and verification
- **Frontend Application**: Backend API designed to be consumed by Next.js frontend (separate codebase)

## Constraints

- Backend must be stateless (no server-side sessions) to enable horizontal scaling
- All endpoints must return JSON responses (no HTML, XML, or other formats)
- Authentication is mandatory - no anonymous or guest access to task operations
- Database schema must use snake_case naming (user_id, created_at) to match PostgreSQL conventions
- API must follow REST conventions (proper HTTP verbs, status codes, resource naming)

## Out of Scope

The following are explicitly NOT included in this feature:

- Frontend user interface (separate feature)
- Password reset/recovery via email
- Email verification on signup
- OAuth/social login (Google, GitHub, etc.)
- Task sharing or collaboration between users
- Task categories, tags, or labels
- Task due dates or reminders
- Task attachments or file uploads
- User profile management (change password, update email, delete account)
- Task search or filtering
- Pagination for large task lists (will be added if needed)
- Real-time updates or WebSocket connections
- Admin dashboard or user management
- API rate limiting or throttling
- Logging and monitoring infrastructure (assumed to be provided by deployment platform)
- Database migrations tooling (manual SQL or migration framework setup is separate task)
