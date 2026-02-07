# API Contract: Authentication Endpoints

**Feature**: Task API Backend
**Date**: 2026-02-04
**Base URL**: `http://localhost:8000` (development)

## Overview

Authentication endpoints handle user signup and signin, issuing JWT tokens for subsequent API requests. All responses are JSON. Passwords are hashed with bcrypt before storage.

## Common Headers

**Request Headers**:
```
Content-Type: application/json
```

**Response Headers**:
```
Content-Type: application/json
```

---

## POST /api/auth/signup

**Purpose**: Create new user account and return JWT token

**Authentication**: None required (public endpoint)

### Request

**HTTP Method**: POST

**URL**: `/api/auth/signup`

**Headers**:
```
Content-Type: application/json
```

**Body** (JSON):
```json
{
  "email": "user@example.com",
  "password": "securepass123"
}
```

**Body Schema**:
| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| email | string | Yes | Valid email format, max 255 chars | User's email address |
| password | string | Yes | Min 8 characters | Plain-text password (will be hashed) |

### Response

**Success** - 201 Created:
```json
{
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "user@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "created_at": "2026-02-04T12:34:56.789Z"
}
```

**Response Schema** (201):
| Field | Type | Description |
|-------|------|-------------|
| user_id | string (UUID) | Unique user identifier |
| email | string | User's email address |
| token | string | JWT token for authentication |
| created_at | string (ISO 8601) | Account creation timestamp (UTC) |

**JWT Token Claims**:
```json
{
  "sub": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "user@example.com",
  "iat": 1707050096,
  "exp": 1707136496
}
```

### Error Responses

**400 Bad Request** - Malformed JSON:
```json
{
  "detail": "Invalid JSON format",
  "error_code": "BAD_REQUEST",
  "status": 400
}
```

**422 Unprocessable Entity** - Validation errors:
```json
{
  "detail": "Email already exists",
  "error_code": "EMAIL_EXISTS",
  "status": 422
}
```

**422 Unprocessable Entity** - Password too short:
```json
{
  "detail": "Password must be at least 8 characters",
  "error_code": "PASSWORD_TOO_SHORT",
  "status": 422
}
```

**422 Unprocessable Entity** - Invalid email format:
```json
{
  "detail": "Invalid email format",
  "error_code": "INVALID_EMAIL",
  "status": 422
}
```

### Business Rules

1. **Email Uniqueness**: Each email can only be registered once
2. **Password Hashing**: Password hashed with bcrypt (12 rounds) before storage
3. **Token Expiry**: JWT expires after 24 hours
4. **Case Sensitivity**: Email stored as provided (recommend lowercase normalization)
5. **No Email Verification**: Account active immediately (no confirmation email)

### Functional Requirements Mapping

- FR-001: Accepts email/password, validates, hashes, stores, returns JWT
- FR-003: JWT contains sub (user_id), iat, exp claims
- FR-016: Email format validation
- FR-017: Password minimum 8 characters

### Example Requests

**cURL**:
```bash
curl -X POST http://localhost:8000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"testpass123"}'
```

**HTTPie**:
```bash
http POST localhost:8000/api/auth/signup \
  email=test@example.com \
  password=testpass123
```

**Python (httpx)**:
```python
import httpx

response = httpx.post("http://localhost:8000/api/auth/signup", json={
    "email": "test@example.com",
    "password": "testpass123"
})
print(response.status_code, response.json())
```

---

## POST /api/auth/signin

**Purpose**: Verify credentials and return JWT token for existing user

**Authentication**: None required (public endpoint)

### Request

**HTTP Method**: POST

**URL**: `/api/auth/signin`

**Headers**:
```
Content-Type: application/json
```

**Body** (JSON):
```json
{
  "email": "user@example.com",
  "password": "securepass123"
}
```

**Body Schema**:
| Field | Type | Required | Constraints | Description |
|-------|------|----------|-------------|-------------|
| email | string | Yes | Valid email format | User's registered email |
| password | string | Yes | Any length | Plain-text password to verify |

### Response

**Success** - 200 OK:
```json
{
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "user@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "created_at": "2026-02-04T12:34:56.789Z"
}
```

**Response Schema** (200):
| Field | Type | Description |
|-------|------|-------------|
| user_id | string (UUID) | Unique user identifier |
| email | string | User's email address |
| token | string | New JWT token for authentication |
| created_at | string (ISO 8601) | Original account creation timestamp |

**JWT Token Claims** (same as signup):
```json
{
  "sub": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "user@example.com",
  "iat": 1707050196,
  "exp": 1707136596
}
```

### Error Responses

**400 Bad Request** - Malformed JSON:
```json
{
  "detail": "Invalid JSON format",
  "error_code": "BAD_REQUEST",
  "status": 400
}
```

**401 Unauthorized** - Invalid credentials:
```json
{
  "detail": "Invalid email or password",
  "error_code": "INVALID_CREDENTIALS",
  "status": 401
}
```

**Note**: Return same error message for both "email not found" and "wrong password" to prevent email enumeration attacks.

### Business Rules

1. **Timing-Safe Comparison**: Use bcrypt.checkpw to prevent timing attacks
2. **Failed Login Logging**: Log failed attempts with email and timestamp (no password)
3. **No Account Lockout**: No rate limiting or lockout in v1 (add if needed)
4. **New Token Each Signin**: Always generate fresh JWT (no token reuse)
5. **Password Never Logged**: Never log plain-text or hashed passwords

### Functional Requirements Mapping

- FR-002: Accepts email/password, verifies hash, returns JWT on success
- FR-003: JWT contains sub, iat, exp claims
- FR-029: Log authentication failures

### Example Requests

**cURL**:
```bash
curl -X POST http://localhost:8000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"testpass123"}'
```

**HTTPie**:
```bash
http POST localhost:8000/api/auth/signin \
  email=test@example.com \
  password=testpass123
```

**Python (httpx)**:
```python
import httpx

response = httpx.post("http://localhost:8000/api/auth/signin", json={
    "email": "test@example.com",
    "password": "testpass123"
})
token = response.json()["token"]
```

---

## JWT Token Specification

**Algorithm**: HS256 (HMAC with SHA-256)

**Secret**: From `BETTER_AUTH_SECRET` environment variable

**Token Lifetime**: 24 hours (86400 seconds)

**Claims**:
| Claim | Type | Description |
|-------|------|-------------|
| sub | string (UUID) | User ID (subject) |
| email | string | User's email address |
| iat | integer (Unix timestamp) | Issued at time |
| exp | integer (Unix timestamp) | Expiration time |

**Example Token Payload**:
```json
{
  "sub": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "user@example.com",
  "iat": 1707050096,
  "exp": 1707136496
}
```

**Token Format**:
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhMWIyYzNkNC1lNWY2LTc4OTAtYWJjZC1lZjEyMzQ1Njc4OTAiLCJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJpYXQiOjE3MDcwNTAwOTYsImV4cCI6MTcwNzEzNjQ5Nn0.signature
```

**Usage in Subsequent Requests**:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Security Considerations

1. **Secret Management**:
   - BETTER_AUTH_SECRET must be 32+ characters
   - Never commit secret to git
   - Share secret securely between frontend/backend

2. **Password Security**:
   - Bcrypt with 12+ salt rounds
   - Never log passwords (plain or hashed)
   - Never return password_hash in responses

3. **Token Security**:
   - Verify signature on every protected endpoint
   - Reject expired tokens (401 Unauthorized)
   - Frontend should handle token refresh before expiry

4. **Email Enumeration**:
   - Return same error for "email not found" and "wrong password"
   - Don't reveal which email addresses are registered

5. **CORS**:
   - Configure allowed origins for cross-domain requests
   - Enable credentials for cookie-based sessions (if added later)

---

## Testing Checklist

- [ ] Signup with valid email/password returns 201 and JWT
- [ ] Signup with duplicate email returns 422
- [ ] Signup with short password (<8 chars) returns 422
- [ ] Signup with invalid email format returns 422
- [ ] Signin with correct credentials returns 200 and JWT
- [ ] Signin with wrong password returns 401
- [ ] Signin with non-existent email returns 401
- [ ] JWT token can be decoded and contains correct claims
- [ ] JWT token expires after 24 hours
- [ ] Malformed JSON returns 400

---

## Open API Schema

**OpenAPI 3.0 Excerpt**:
```yaml
paths:
  /api/auth/signup:
    post:
      summary: Create new user account
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  minLength: 8
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  user_id:
                    type: string
                    format: uuid
                  email:
                    type: string
                  token:
                    type: string
                  created_at:
                    type: string
                    format: date-time

  /api/auth/signin:
    post:
      summary: Authenticate existing user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: Authentication successful
          content:
            application/json:
              schema:
                type: object
                properties:
                  user_id:
                    type: string
                    format: uuid
                  email:
                    type: string
                  token:
                    type: string
                  created_at:
                    type: string
                    format: date-time
```

---

## Change Log

| Date | Version | Changes |
|------|---------|---------|
| 2026-02-04 | 1.0 | Initial contract definition |
