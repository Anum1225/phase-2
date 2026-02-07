# API Contract: Task Endpoints

**Feature**: Task API Backend
**Date**: 2026-02-04
**Base URL**: `http://localhost:8000` (development)

## Overview

Task endpoints provide CRUD operations for user tasks. All endpoints require JWT authentication. User can only access their own tasks (strict data isolation). URL user_id must match authenticated user ID from JWT.

## Common Requirements

**All Task Endpoints Require**:
1. Valid JWT token in Authorization header
2. URL user_id matches JWT sub claim
3. JSON request/response bodies

**Authentication Header**:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Authorization Flow**:
1. Extract JWT from Authorization header
2. Verify JWT signature with BETTER_AUTH_SECRET
3. Extract user_id from JWT sub claim
4. Validate URL user_id matches JWT user_id
5. Filter database queries by authenticated user_id

---

## GET /api/users/:user_id/tasks

**Purpose**: List all tasks belonging to authenticated user

**Authentication**: Required (JWT)

### Request

**HTTP Method**: GET

**URL**: `/api/users/{user_id}/tasks`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string (UUID) | User ID (must match JWT sub) |

**Headers**:
```
Authorization: Bearer <token>
```

**Query Parameters**: None

**Body**: None

### Response

**Success** - 200 OK:
```json
{
  "tasks": [
    {
      "id": "task-uuid-1",
      "user_id": "user-uuid",
      "title": "Buy groceries",
      "description": "Milk, eggs, bread",
      "completed": false,
      "created_at": "2026-02-04T10:00:00Z",
      "updated_at": "2026-02-04T10:00:00Z"
    },
    {
      "id": "task-uuid-2",
      "user_id": "user-uuid",
      "title": "Finish project",
      "description": null,
      "completed": true,
      "created_at": "2026-02-03T15:30:00Z",
      "updated_at": "2026-02-04T09:00:00Z"
    }
  ],
  "count": 2
}
```

**Response Schema** (200):
| Field | Type | Description |
|-------|------|-------------|
| tasks | array | Array of task objects |
| count | integer | Number of tasks returned |

**Task Object Schema**:
| Field | Type | Description |
|-------|------|-------------|
| id | string (UUID) | Unique task identifier |
| user_id | string (UUID) | Owner user ID |
| title | string | Task title |
| description | string \| null | Optional description |
| completed | boolean | Completion status |
| created_at | string (ISO 8601) | Creation timestamp (UTC) |
| updated_at | string (ISO 8601) | Last update timestamp (UTC) |

**Empty List** - 200 OK:
```json
{
  "tasks": [],
  "count": 0
}
```

### Error Responses

**401 Unauthorized** - Missing/invalid/expired token:
```json
{
  "detail": "Invalid or expired token",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**403 Forbidden** - URL user_id doesn't match JWT:
```json
{
  "detail": "Access denied: user_id mismatch",
  "error_code": "FORBIDDEN",
  "status": 403
}
```

### Business Rules

1. **Data Isolation**: Returns only tasks where task.user_id = authenticated user_id
2. **Ordering**: Tasks ordered by created_at DESC (newest first)
3. **Empty List**: Returns empty array if user has no tasks (not 404)
4. **Pagination**: Not implemented in v1 (returns all tasks)

### Functional Requirements Mapping

- FR-004: Verify JWT signature
- FR-005: Extract user_id from JWT
- FR-007: Validate URL user_id matches JWT
- FR-010: List tasks filtered by user_id

### Example Request

**cURL**:
```bash
curl -X GET http://localhost:8000/api/users/abc-123/tasks \
  -H "Authorization: Bearer eyJhbGci..."
```

---

## POST /api/users/:user_id/tasks

**Purpose**: Create new task for authenticated user

**Authentication**: Required (JWT)

### Request

**HTTP Method**: POST

**URL**: `/api/users/{user_id}/tasks`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string (UUID) | User ID (must match JWT sub) |

**Headers**:
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Body** (JSON):
```json
{
  "title": "Buy groceries",
  "description": "Milk, eggs, bread"
}
```

**Body Schema**:
| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| title | string | Yes | 1-500 chars, non-empty | Task title |
| description | string | No | Max 5000 chars | Optional description |

### Response

**Success** - 201 Created:
```json
{
  "id": "task-uuid",
  "user_id": "user-uuid",
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "completed": false,
  "created_at": "2026-02-04T12:00:00Z",
  "updated_at": "2026-02-04T12:00:00Z"
}
```

**Response Schema** (201):
Same as Task Object Schema above.

### Error Responses

**401 Unauthorized** - Missing/invalid/expired token:
```json
{
  "detail": "Invalid or expired token",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**403 Forbidden** - URL user_id doesn't match JWT:
```json
{
  "detail": "Access denied: user_id mismatch",
  "error_code": "FORBIDDEN",
  "status": 403
}
```

**422 Unprocessable Entity** - Title empty:
```json
{
  "detail": "Title cannot be empty",
  "error_code": "VALIDATION_ERROR",
  "status": 422
}
```

**422 Unprocessable Entity** - Title too long:
```json
{
  "detail": "Title must be 500 characters or less",
  "error_code": "VALIDATION_ERROR",
  "status": 422
}
```

### Business Rules

1. **Auto-Set user_id**: Backend sets user_id from JWT (ignore client-provided value)
2. **Default completed**: New tasks created with completed=false
3. **Optional description**: Description can be omitted or null
4. **Timestamps**: created_at and updated_at set automatically

### Functional Requirements Mapping

- FR-008: Create task with title (required) and description (optional)
- FR-009: Auto-set user_id from JWT
- FR-018: Title validation (non-empty, max 500 chars)
- FR-019: Description validation (max 5000 chars, nullable)

### Example Request

**cURL**:
```bash
curl -X POST http://localhost:8000/api/users/abc-123/tasks \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy groceries","description":"Milk, eggs"}'
```

---

## GET /api/users/:user_id/tasks/:task_id

**Purpose**: Get single task by ID (with ownership check)

**Authentication**: Required (JWT)

### Request

**HTTP Method**: GET

**URL**: `/api/users/{user_id}/tasks/{task_id}`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string (UUID) | User ID (must match JWT sub) |
| task_id | string (UUID) | Task ID to retrieve |

**Headers**:
```
Authorization: Bearer <token>
```

### Response

**Success** - 200 OK:
```json
{
  "id": "task-uuid",
  "user_id": "user-uuid",
  "title": "Buy groceries",
  "description": "Milk, eggs, bread",
  "completed": false,
  "created_at": "2026-02-04T12:00:00Z",
  "updated_at": "2026-02-04T12:00:00Z"
}
```

### Error Responses

**401 Unauthorized** - Missing/invalid token:
```json
{
  "detail": "Invalid or expired token",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**403 Forbidden** - Task belongs to different user:
```json
{
  "detail": "Access denied: task does not belong to user",
  "error_code": "FORBIDDEN",
  "status": 403
}
```

**404 Not Found** - Task doesn't exist:
```json
{
  "detail": "Task not found",
  "error_code": "NOT_FOUND",
  "status": 404
}
```

### Business Rules

1. **Ownership Check**: Query filters by both task_id AND user_id
2. **404 vs 403**: Return 404 if task doesn't exist, 403 if exists but wrong owner
3. **Single Query**: Use `WHERE id = ? AND user_id = ?` for efficiency

### Functional Requirements Mapping

- FR-011: Retrieve single task with ownership verification
- FR-014: Return 404 if task doesn't exist
- FR-015: Return 403 if task belongs to different user

### Example Request

**cURL**:
```bash
curl -X GET http://localhost:8000/api/users/abc-123/tasks/task-456 \
  -H "Authorization: Bearer eyJhbGci..."
```

---

## PUT /api/users/:user_id/tasks/:task_id

**Purpose**: Update task (title, description, or completed status)

**Authentication**: Required (JWT)

### Request

**HTTP Method**: PUT

**URL**: `/api/users/{user_id}/tasks/{task_id}`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string (UUID) | User ID (must match JWT sub) |
| task_id | string (UUID) | Task ID to update |

**Headers**:
```
Authorization: Bearer <token>
Content-Type: application/json
```

**Body** (JSON - all fields optional):
```json
{
  "title": "Buy groceries and snacks",
  "description": "Updated description",
  "completed": true
}
```

**Body Schema**:
| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| title | string | No | 1-500 chars if provided | Updated task title |
| description | string \| null | No | Max 5000 chars if provided | Updated description |
| completed | boolean | No | true/false | Updated completion status |

**Note**: Provide only fields to update (partial update supported).

### Response

**Success** - 200 OK:
```json
{
  "id": "task-uuid",
  "user_id": "user-uuid",
  "title": "Buy groceries and snacks",
  "description": "Updated description",
  "completed": true,
  "created_at": "2026-02-04T12:00:00Z",
  "updated_at": "2026-02-04T14:30:00Z"
}
```

### Error Responses

**401 Unauthorized** - Missing/invalid token:
```json
{
  "detail": "Invalid or expired token",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**403 Forbidden** - Task belongs to different user:
```json
{
  "detail": "Access denied: task does not belong to user",
  "error_code": "FORBIDDEN",
  "status": 403
}
```

**404 Not Found** - Task doesn't exist:
```json
{
  "detail": "Task not found",
  "error_code": "NOT_FOUND",
  "status": 404
}
```

**422 Unprocessable Entity** - Validation error:
```json
{
  "detail": "Title cannot be empty",
  "error_code": "VALIDATION_ERROR",
  "status": 422
}
```

### Business Rules

1. **Partial Update**: Only provided fields are updated
2. **Auto-Update Timestamp**: updated_at set automatically
3. **Ownership Check**: Update query includes `WHERE id = ? AND user_id = ?`
4. **Validation**: Same rules as create (title length, description length)

### Functional Requirements Mapping

- FR-012: Update task fields with ownership verification
- FR-020: Validate completed is boolean
- FR-025: Auto-update updated_at timestamp

### Example Request

**cURL** (mark as complete):
```bash
curl -X PUT http://localhost:8000/api/users/abc-123/tasks/task-456 \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

---

## DELETE /api/users/:user_id/tasks/:task_id

**Purpose**: Permanently delete task (hard delete)

**Authentication**: Required (JWT)

### Request

**HTTP Method**: DELETE

**URL**: `/api/users/{user_id}/tasks/{task_id}`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| user_id | string (UUID) | User ID (must match JWT sub) |
| task_id | string (UUID) | Task ID to delete |

**Headers**:
```
Authorization: Bearer <token>
```

**Body**: None

### Response

**Success** - 204 No Content:
```
(empty body)
```

**Note**: 204 status code indicates successful deletion with no response body.

### Error Responses

**401 Unauthorized** - Missing/invalid token:
```json
{
  "detail": "Invalid or expired token",
  "error_code": "UNAUTHORIZED",
  "status": 401
}
```

**403 Forbidden** - Task belongs to different user:
```json
{
  "detail": "Access denied: task does not belong to user",
  "error_code": "FORBIDDEN",
  "status": 403
}
```

**404 Not Found** - Task doesn't exist:
```json
{
  "detail": "Task not found",
  "error_code": "NOT_FOUND",
  "status": 404
}
```

### Business Rules

1. **Hard Delete**: Task permanently removed from database (no soft delete)
2. **Idempotent**: Second DELETE on same task returns 404 (not 204)
3. **Ownership Check**: Delete query includes `WHERE id = ? AND user_id = ?`
4. **No Recovery**: No undo or trash functionality in v1

### Functional Requirements Mapping

- FR-013: Delete task with ownership verification

### Example Request

**cURL**:
```bash
curl -X DELETE http://localhost:8000/api/users/abc-123/tasks/task-456 \
  -H "Authorization: Bearer eyJhbGci..."
```

---

## Common Error Format

All error responses follow this structure:

```json
{
  "detail": "Human-readable error message",
  "error_code": "ERROR_CODE_CONSTANT",
  "status": 400
}
```

**Error Codes**:
| Code | Status | Description |
|------|--------|-------------|
| UNAUTHORIZED | 401 | Missing, invalid, or expired JWT |
| FORBIDDEN | 403 | Valid JWT but insufficient permissions |
| NOT_FOUND | 404 | Resource does not exist |
| VALIDATION_ERROR | 422 | Input validation failed |
| BAD_REQUEST | 400 | Malformed request |
| INTERNAL_ERROR | 500 | Unexpected server error |

---

## Security Checklist

- [ ] All endpoints require valid JWT token
- [ ] JWT signature verified with BETTER_AUTH_SECRET
- [ ] URL user_id validated against JWT sub claim
- [ ] Database queries filter by authenticated user_id
- [ ] No cross-user data leakage possible
- [ ] Task ownership checked before update/delete
- [ ] Error messages don't expose sensitive data
- [ ] SQL injection prevented by parameterized queries

---

## Integration Testing Checklist

**List Tasks**:
- [ ] Authenticated user sees only their tasks
- [ ] User A cannot see user B's tasks
- [ ] Empty task list returns [] not 404
- [ ] Invalid token returns 401
- [ ] Mismatched user_id returns 403

**Create Task**:
- [ ] Task created with correct user_id from JWT
- [ ] Client-provided user_id ignored
- [ ] Title validation enforced
- [ ] Description optional and nullable
- [ ] created_at and updated_at set automatically

**Get Single Task**:
- [ ] Can retrieve own task by ID
- [ ] Cannot retrieve another user's task (403)
- [ ] Non-existent task returns 404

**Update Task**:
- [ ] Can update own task
- [ ] Cannot update another user's task (403)
- [ ] Partial updates work (only provided fields change)
- [ ] updated_at timestamp changes

**Delete Task**:
- [ ] Can delete own task
- [ ] Cannot delete another user's task (403)
- [ ] Deleted task no longer in list
- [ ] Second delete returns 404

---

## Open API Schema Excerpt

```yaml
paths:
  /api/users/{user_id}/tasks:
    get:
      summary: List user's tasks
      security:
        - BearerAuth: []
      parameters:
        - name: user_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Tasks retrieved successfully
        '401':
          description: Unauthorized
        '403':
          description: Forbidden

    post:
      summary: Create new task
      security:
        - BearerAuth: []
      parameters:
        - name: user_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [title]
              properties:
                title:
                  type: string
                  minLength: 1
                  maxLength: 500
                description:
                  type: string
                  maxLength: 5000
      responses:
        '201':
          description: Task created
        '422':
          description: Validation error

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

---

## Change Log

| Date | Version | Changes |
|------|---------|---------|
| 2026-02-04 | 1.0 | Initial contract definition |
