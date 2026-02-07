# Data Model: Task API Backend

**Feature**: Task API Backend
**Date**: 2026-02-04
**Purpose**: Define database schema and entity relationships

## Overview

This document defines the data model for the task management backend. The model enforces strict user data isolation through foreign key relationships and supports all CRUD operations defined in the specification.

## Technology

- **Database**: Neon PostgreSQL (serverless)
- **ORM**: SQLModel 0.0.14+
- **Schema Management**: SQL DDL scripts (manual migrations)
- **Naming Convention**: snake_case (PostgreSQL standard)

## Entities

### User

**Purpose**: Represents an authenticated user account

**Attributes**:
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Unique user identifier |
| email | VARCHAR(255) | NOT NULL, UNIQUE | User's email address (used for login) |
| password_hash | VARCHAR(255) | NOT NULL | Bcrypt hashed password (never store plain-text) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Account creation timestamp (UTC) |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last modification timestamp (UTC) |

**Indexes**:
- PRIMARY KEY on `id` (automatic)
- UNIQUE INDEX on `email` (enforces one account per email)

**Validation Rules**:
- Email must be valid format (validated at API layer)
- Password must be 8+ characters before hashing (validated at API layer)
- password_hash length fixed by bcrypt (60 characters)

**SQLModel Definition** (backend/src/models/user.py):
```python
from sqlmodel import SQLModel, Field
from datetime import datetime
from uuid import UUID, uuid4
from typing import Optional

class User(SQLModel, table=True):
    __tablename__ = "users"

    id: UUID = Field(default_factory=uuid4, primary_key=True)
    email: str = Field(unique=True, index=True, max_length=255)
    password_hash: str = Field(max_length=255)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
```

**Relationships**:
- One-to-Many with Task (one user owns many tasks)

---

### Task

**Purpose**: Represents a single todo item belonging to a user

**Attributes**:
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Unique task identifier |
| user_id | UUID | NOT NULL, FOREIGN KEY (users.id) | Owner of this task |
| title | VARCHAR(500) | NOT NULL | Task title (required) |
| description | TEXT | NULL | Optional task description |
| completed | BOOLEAN | NOT NULL, DEFAULT FALSE | Completion status |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Task creation timestamp (UTC) |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Last modification timestamp (UTC) |

**Indexes**:
- PRIMARY KEY on `id` (automatic)
- INDEX on `user_id` (for efficient filtering by owner)
- COMPOSITE INDEX on `(user_id, created_at)` (for paginated list queries)

**Foreign Keys**:
- `user_id` REFERENCES `users(id)` ON DELETE CASCADE
  - Cascade deletion ensures tasks are removed when user is deleted
  - Enforces referential integrity

**Validation Rules**:
- title: non-empty, max 500 characters
- description: max 5000 characters, nullable
- completed: boolean only (true/false)

**SQLModel Definition** (backend/src/models/task.py):
```python
from sqlmodel import SQLModel, Field
from datetime import datetime
from uuid import UUID, uuid4
from typing import Optional

class Task(SQLModel, table=True):
    __tablename__ = "tasks"

    id: UUID = Field(default_factory=uuid4, primary_key=True)
    user_id: UUID = Field(foreign_key="users.id", index=True)
    title: str = Field(max_length=500, min_length=1)
    description: Optional[str] = Field(default=None, max_length=5000)
    completed: bool = Field(default=False)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
```

**Relationships**:
- Many-to-One with User (many tasks belong to one user)

---

## Relationships Diagram

```
┌─────────────────────┐
│ User                │
│─────────────────────│
│ id (PK)             │───┐
│ email (UNIQUE)      │   │
│ password_hash       │   │
│ created_at          │   │
│ updated_at          │   │
└─────────────────────┘   │
                          │ 1:N
                          │
                          ▼
                  ┌─────────────────────┐
                  │ Task                │
                  │─────────────────────│
                  │ id (PK)             │
                  │ user_id (FK)        │───references─→ User.id
                  │ title               │
                  │ description         │
                  │ completed           │
                  │ created_at          │
                  │ updated_at          │
                  └─────────────────────┘
```

**Cardinality**:
- One User has zero or more Tasks
- One Task belongs to exactly one User

**Referential Integrity**:
- Foreign key constraint prevents orphaned tasks
- CASCADE DELETE removes tasks when user is deleted
- Cannot create task with non-existent user_id

---

## Database Schema (SQL DDL)

**Create Tables**:
```sql
-- Create users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Create index on email for fast lookups
CREATE UNIQUE INDEX idx_users_email ON users(email);

-- Create tasks table
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes for efficient queries
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_user_id_created_at ON tasks(user_id, created_at DESC);
```

**Update Timestamp Trigger** (optional, for automatic updated_at):
```sql
-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger for users table
CREATE TRIGGER update_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();

-- Trigger for tasks table
CREATE TRIGGER update_tasks_updated_at
BEFORE UPDATE ON tasks
FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();
```

---

## Query Patterns

### User Queries

**Create User**:
```sql
INSERT INTO users (email, password_hash)
VALUES ($1, $2)
RETURNING id, email, created_at;
```

**Find User by Email**:
```sql
SELECT id, email, password_hash, created_at, updated_at
FROM users
WHERE email = $1;
```

**Find User by ID**:
```sql
SELECT id, email, created_at, updated_at
FROM users
WHERE id = $1;
```

### Task Queries

**List User's Tasks**:
```sql
SELECT id, user_id, title, description, completed, created_at, updated_at
FROM tasks
WHERE user_id = $1
ORDER BY created_at DESC;
```

**Create Task**:
```sql
INSERT INTO tasks (user_id, title, description, completed)
VALUES ($1, $2, $3, $4)
RETURNING id, user_id, title, description, completed, created_at, updated_at;
```

**Get Single Task** (with ownership check):
```sql
SELECT id, user_id, title, description, completed, created_at, updated_at
FROM tasks
WHERE id = $1 AND user_id = $2;
```

**Update Task** (with ownership check):
```sql
UPDATE tasks
SET title = $1, description = $2, completed = $3, updated_at = CURRENT_TIMESTAMP
WHERE id = $4 AND user_id = $5
RETURNING id, user_id, title, description, completed, created_at, updated_at;
```

**Delete Task** (with ownership check):
```sql
DELETE FROM tasks
WHERE id = $1 AND user_id = $2
RETURNING id;
```

---

## Data Isolation Strategy

**Authorization at Database Level**:
1. **All task queries include user_id filter**: `WHERE user_id = $1`
2. **Foreign key constraint**: Prevents referencing non-existent users
3. **No global queries**: Never `SELECT * FROM tasks` without user filter

**Authorization at API Level**:
1. **JWT user_id extraction**: Get authenticated user from token
2. **URL validation**: Ensure URL user_id matches JWT user_id
3. **Query filtering**: Pass JWT user_id to database queries
4. **Result verification**: Check returned rows belong to authenticated user

**Example Flow** (List Tasks):
```
1. Request: GET /api/users/123/tasks
   Header: Authorization: Bearer <token>

2. JWT Middleware:
   - Decode token → user_id = "123"
   - Validate user_id in URL matches JWT user_id
   - Raise 403 if mismatch

3. Database Query:
   SELECT * FROM tasks WHERE user_id = '123'

4. Response:
   Only returns tasks where user_id = '123'
```

---

## Edge Cases & Constraints

**Email Uniqueness**:
- Database enforces with UNIQUE constraint
- API returns 422 if duplicate email on signup
- Case-insensitive comparison recommended (lowercase before insert)

**Concurrent Updates**:
- No row-level locking in v1
- Last write wins (acceptable for task updates)
- updated_at timestamp tracks last modification

**Cascade Deletion**:
- Deleting user removes all their tasks automatically
- No orphaned tasks possible
- Consider soft delete for user accounts in future

**NULL Handling**:
- description can be NULL (optional field)
- All other fields are NOT NULL
- Database enforces NULL constraints

**String Length Limits**:
- Email: 255 characters (standard for emails)
- Title: 500 characters (prevents abuse)
- Description: 5000 characters (TEXT type)
- Password hash: 255 characters (bcrypt output ~60 chars)

---

## Migration Strategy

**Initial Schema Setup**:
1. Connect to Neon PostgreSQL with admin credentials
2. Run SQL DDL script to create tables
3. Verify tables created: `\dt` in psql
4. Insert test user to verify schema

**Future Migrations**:
- Manual SQL scripts for schema changes
- Version migrations in `backend/migrations/` directory
- Apply in order (001_initial.sql, 002_add_column.sql, etc.)
- Document each migration with comment header

**No Automated Migration Tool**:
- SQLModel doesn't include migration framework
- Alembic is alternative but adds complexity
- Manual migrations acceptable for hackathon scope

---

## Performance Considerations

**Indexes**:
- Primary keys indexed automatically (fast lookups by ID)
- Email index for fast login queries
- user_id index for fast task filtering
- Composite index (user_id, created_at) for sorted lists

**Connection Pooling**:
- SQLModel engine uses connection pool (5-10 connections)
- Reuses connections across requests
- Reduces latency vs. connection-per-request

**Query Optimization**:
- Always filter by indexed columns (id, user_id, email)
- Avoid SELECT * (specify columns explicitly)
- Use LIMIT for paginated queries (future enhancement)

**Scaling**:
- Neon handles database scaling automatically
- Add read replicas if needed (Neon feature)
- Backend scales horizontally (stateless design)

---

## Security Considerations

**Password Storage**:
- NEVER store plain-text passwords
- Use bcrypt with 12+ salt rounds
- password_hash column stores bcrypt output only

**Data Isolation**:
- Every task query filters by user_id
- Foreign key prevents invalid user_id
- API validates JWT user_id matches URL user_id

**SQL Injection Prevention**:
- SQLModel uses parameterized queries ($1, $2 placeholders)
- Never concatenate user input into SQL strings
- Database drivers handle escaping automatically

**Audit Trail**:
- created_at and updated_at provide basic audit
- No soft delete in v1 (consider for compliance)
- Log authentication failures (not database responsibility)

---

## Alignment with Specification

**Entity Mapping**:
- ✅ User entity matches spec Key Entities section
- ✅ Task entity matches spec Key Entities section
- ✅ Relationships support all CRUD operations (FR-008 to FR-015)

**Functional Requirements**:
- ✅ FR-021: Users table with required fields
- ✅ FR-022: Tasks table with required fields
- ✅ FR-023: Foreign key constraint user_id → users.id
- ✅ FR-024: created_at set on insert
- ✅ FR-025: updated_at set on update

**Data Validation**:
- ✅ FR-018: Title max 500 characters, non-empty
- ✅ FR-019: Description max 5000 characters, nullable
- ✅ FR-020: Completed boolean only

---

## Next Steps

1. Create database in Neon console
2. Run SQL DDL script to create schema
3. Implement SQLModel classes in backend/src/models/
4. Test CRUD operations with sample data
5. Implement API endpoints that use these models
