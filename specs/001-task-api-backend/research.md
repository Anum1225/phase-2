# Research: Task API Backend

**Feature**: Task API Backend
**Date**: 2026-02-04
**Purpose**: Research technical decisions and best practices for implementation

## Overview

This document consolidates research findings for building a secure FastAPI backend with JWT authentication, SQLModel ORM, and Neon PostgreSQL database. All decisions align with constitution principles and specification requirements.

## 1. FastAPI Project Structure

**Decision**: Use layered architecture with core/, models/, and api/ directories

**Rationale**:
- Separates concerns (database, business logic, API routes)
- Easy to test individual layers
- Follows FastAPI community best practices
- Scales well as feature set grows

**Structure**:
```
backend/src/
├── core/        # Configuration, database, security utilities
├── models/      # SQLModel database models
├── api/         # API route handlers
└── main.py      # FastAPI app initialization
```

**Alternatives Considered**:
- Flat structure: Rejected due to poor separation of concerns
- Domain-driven design: Rejected as over-engineering for this scope
- Feature-based modules: Rejected as we only have one feature (tasks)

**References**:
- FastAPI docs: https://fastapi.tiangolo.com/tutorial/bigger-applications/
- SQLModel docs: https://sqlmodel.tiangolo.com/

---

## 2. SQLModel with Async Database Operations

**Decision**: Use synchronous SQLModel with sync database sessions

**Rationale**:
- SQLModel 0.0.14 has limited async support
- Sync operations sufficient for target load (100 concurrent users)
- FastAPI handles concurrency with thread pools for sync code
- Simpler code without async/await complexity
- Neon PostgreSQL supports standard psycopg2

**Implementation Pattern**:
```python
# Database session dependency
def get_session():
    with Session(engine) as session:
        yield session

# Usage in endpoint
@app.get("/tasks")
def list_tasks(session: Session = Depends(get_session)):
    tasks = session.exec(select(Task)).all()
    return tasks
```

**Alternatives Considered**:
- SQLAlchemy async with asyncpg: Rejected due to added complexity
- Raw SQL queries: Rejected as SQLModel provides type safety
- Async SQLModel: Rejected as not production-ready yet

**References**:
- SQLModel sync patterns: https://sqlmodel.tiangolo.com/tutorial/
- FastAPI thread pool handling: https://fastapi.tiangolo.com/async/

---

## 3. JWT Authentication Middleware

**Decision**: Implement JWT verification as FastAPI dependency

**Rationale**:
- FastAPI Depends() provides clean dependency injection
- Reusable across all protected endpoints
- Raises HTTPException automatically on failure
- Easy to test and mock

**Implementation Pattern**:
```python
from fastapi import Depends, HTTPException, Header
import jwt

def get_current_user(authorization: str = Header(None)):
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing or invalid token")

    token = authorization.replace("Bearer ", "")
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return payload["sub"]  # user_id
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Usage
@app.get("/tasks")
def list_tasks(user_id: str = Depends(get_current_user)):
    ...
```

**Alternatives Considered**:
- Middleware class: Rejected as less flexible than dependencies
- Third-party library (fastapi-jwt-auth): Rejected to minimize dependencies
- Manual header parsing in each endpoint: Rejected as violates DRY

**References**:
- PyJWT documentation: https://pyjwt.readthedocs.io/
- FastAPI security: https://fastapi.tiangolo.com/tutorial/security/

---

## 4. Password Hashing with Bcrypt

**Decision**: Use bcrypt with 12 salt rounds

**Rationale**:
- Industry standard for password hashing
- Adaptive algorithm (cost factor adjustable)
- Built-in salt generation
- Python bcrypt library well-maintained

**Implementation**:
```python
import bcrypt

def hash_password(password: str) -> str:
    salt = bcrypt.gensalt(rounds=12)
    return bcrypt.hashpw(password.encode(), salt).decode()

def verify_password(password: str, hashed: str) -> bool:
    return bcrypt.checkpw(password.encode(), hashed.encode())
```

**Security Considerations**:
- 12 rounds provides good security/performance balance
- Never store plain-text passwords
- Never log passwords (even hashed)
- Use timing-safe comparison (bcrypt.checkpw handles this)

**Alternatives Considered**:
- Argon2: Rejected as bcrypt sufficient for current needs
- PBKDF2: Rejected as bcrypt more secure
- Passlib wrapper: Rejected to minimize dependencies

**References**:
- Bcrypt Python: https://github.com/pyca/bcrypt/
- OWASP password storage: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

---

## 5. Neon PostgreSQL Connection Configuration

**Decision**: Use connection pooling with psycopg2 via SQLModel engine

**Rationale**:
- Neon supports standard PostgreSQL wire protocol
- Connection pooling reduces latency
- SQLModel creates engine from connection string
- Neon serverless auto-scales connections

**Configuration**:
```python
from sqlmodel import create_engine
import os

DATABASE_URL = os.getenv("DATABASE_URL")
engine = create_engine(
    DATABASE_URL,
    echo=False,  # Set True for SQL logging in development
    pool_size=5,
    max_overflow=10,
    pool_pre_ping=True  # Verify connections before use
)
```

**Connection String Format**:
```
postgresql://user:password@ep-xxx.neon.tech/dbname?sslmode=require
```

**Best Practices**:
- Always use SSL (sslmode=require)
- Pool size 5-10 for typical load
- Enable pool_pre_ping for connection health checks
- Close sessions properly (use context manager)

**Alternatives Considered**:
- Neon serverless driver: Rejected as still experimental
- Connection per request: Rejected due to poor performance
- External pooler (pgBouncer): Rejected as Neon handles this

**References**:
- Neon documentation: https://neon.tech/docs/
- SQLAlchemy pooling: https://docs.sqlalchemy.org/en/20/core/pooling.html

---

## 6. CORS Configuration

**Decision**: Configure CORS middleware with explicit origins

**Rationale**:
- FastAPI CORSMiddleware handles preflight requests
- Explicit origin whitelist for security
- Development and production origins configurable via environment

**Implementation**:
```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=os.getenv("CORS_ORIGINS", "http://localhost:3000").split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**Security Considerations**:
- Never use allow_origins=["*"] in production
- Whitelist only known frontend domains
- Enable allow_credentials for cookie-based auth
- Validate origin environment variable on startup

**Alternatives Considered**:
- No CORS (same-origin deployment): Rejected as frontend/backend separate
- Wildcard origins: Rejected due to security risks
- Per-endpoint CORS: Rejected as global middleware simpler

**References**:
- FastAPI CORS: https://fastapi.tiangolo.com/tutorial/cors/
- MDN CORS: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

---

## 7. Error Handling and Validation

**Decision**: Use Pydantic models for validation, custom exception handlers for errors

**Rationale**:
- Pydantic auto-validates request/response data
- FastAPI returns 422 for validation errors automatically
- Custom handlers provide consistent error format
- HTTPException for business logic errors

**Error Response Format**:
```json
{
  "detail": "Human-readable message",
  "error_code": "VALIDATION_ERROR",
  "status": 422
}
```

**Implementation**:
```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def generic_exception_handler(request: Request, exc: Exception):
    return JSONResponse(
        status_code=500,
        content={
            "detail": "Internal server error",
            "error_code": "INTERNAL_ERROR",
            "status": 500
        }
    )
```

**Status Code Strategy**:
- 400: Malformed request (invalid JSON)
- 401: Missing/invalid/expired JWT
- 403: Valid JWT but insufficient permissions
- 404: Resource not found
- 422: Validation error (Pydantic)
- 500: Unexpected server error

**Alternatives Considered**:
- Plain string errors: Rejected as not machine-readable
- Stack traces in responses: Rejected due to security
- Different error format per endpoint: Rejected for consistency

**References**:
- FastAPI error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Pydantic validation: https://docs.pydantic.dev/latest/concepts/validators/

---

## 8. Testing Strategy

**Decision**: Use pytest with httpx TestClient for integration tests

**Rationale**:
- httpx TestClient doesn't require running server
- Tests actual HTTP request/response flow
- Easy to test authentication with headers
- Fast execution for CI/CD

**Test Structure**:
```python
from fastapi.testclient import TestClient
from src.main import app

client = TestClient(app)

def test_signup():
    response = client.post("/api/auth/signup", json={
        "email": "test@example.com",
        "password": "testpass123"
    })
    assert response.status_code == 201
    assert "token" in response.json()
```

**Test Categories**:
1. **Unit tests**: Individual functions (password hashing, JWT utilities)
2. **Integration tests**: API endpoints with database
3. **Authorization tests**: Cross-user access prevention

**Alternatives Considered**:
- Manual testing only: Rejected as not scalable
- Mocking database: Rejected as real DB tests integration
- E2E tests with separate server: Rejected as TestClient sufficient

**References**:
- FastAPI testing: https://fastapi.tiangolo.com/tutorial/testing/
- pytest documentation: https://docs.pytest.org/

---

## 9. Environment Configuration

**Decision**: Use python-dotenv for local development, environment variables for production

**Rationale**:
- .env file simplifies local development
- Environment variables are deployment standard
- python-dotenv auto-loads .env if present
- Never commit .env to git

**.env.example**:
```
DATABASE_URL=postgresql://user:pass@host/dbname
BETTER_AUTH_SECRET=your-secret-key-min-32-chars
CORS_ORIGINS=http://localhost:3000
```

**Configuration Loading**:
```python
from dotenv import load_dotenv
import os

load_dotenv()  # Load .env if exists

DATABASE_URL = os.getenv("DATABASE_URL")
SECRET_KEY = os.getenv("BETTER_AUTH_SECRET")
CORS_ORIGINS = os.getenv("CORS_ORIGINS", "http://localhost:3000")
```

**Security**:
- Add .env to .gitignore
- Provide .env.example with dummy values
- Validate required variables on startup
- Never log secret values

**Alternatives Considered**:
- Config file (JSON/YAML): Rejected as environment variables are standard
- Hardcoded config: Rejected due to security and portability
- Cloud secret manager: Deferred to deployment phase

**References**:
- python-dotenv: https://github.com/theskumar/python-dotenv
- 12-factor app config: https://12factor.net/config

---

## Summary

All technical decisions support constitution principles:
- **Security-First**: JWT verification, password hashing, CORS configuration
- **Deterministic**: Environment-based configuration, no conditional logic
- **Stateless**: No session storage, JWT for identity
- **Separation of Concerns**: Layered architecture
- **Production Realism**: Real database, real auth, real HTTP
- **Simplicity**: Direct patterns, minimal abstractions

Next phase: Implement data models, API contracts, and quickstart guide based on these research findings.
