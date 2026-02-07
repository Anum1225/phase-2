# Quickstart Guide: Task API Backend

**Feature**: Task API Backend
**Date**: 2026-02-04
**Purpose**: Get the backend API running locally for development and testing

## Prerequisites

**Required**:
- Python 3.11 or higher
- pip or uv package manager
- Git
- Text editor or IDE (VS Code recommended)

**Recommended**:
- httpie or curl for API testing
- Postman or similar API client
- PostgreSQL client (psql) for database inspection

**External Services**:
- Neon PostgreSQL database account (free tier available)

---

## Quick Start (5 Minutes)

### 1. Clone and Setup

```bash
# Clone repository (if not already)
cd D:\hackathon-II\phase-2

# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Configure Environment

Create `.env` file in `backend/` directory:

```bash
# Copy example file
cp .env.example .env

# Edit .env with your values
notepad .env  # or use your preferred editor
```

**Required Environment Variables**:
```
DATABASE_URL=postgresql://user:password@ep-xxx.neon.tech/dbname?sslmode=require
BETTER_AUTH_SECRET=your-secret-key-minimum-32-characters-long
CORS_ORIGINS=http://localhost:3000
```

### 3. Initialize Database

```bash
# Connect to Neon PostgreSQL
psql "<DATABASE_URL>"

# Run schema creation script
\i schema.sql

# Verify tables created
\dt

# Exit psql
\q
```

### 4. Run Development Server

```bash
# Start FastAPI development server
uvicorn src.main:app --reload --port 8000

# Server running at: http://localhost:8000
# API docs available at: http://localhost:8000/docs
```

### 5. Test Authentication

```bash
# Signup new user
curl -X POST http://localhost:8000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"testpass123"}'

# Response includes JWT token:
# {"user_id":"...","email":"...","token":"eyJhbGci...","created_at":"..."}

# Save token for subsequent requests
export TOKEN="<token-from-response>"

# Test protected endpoint
curl -X GET http://localhost:8000/api/users/<user_id>/tasks \
  -H "Authorization: Bearer $TOKEN"
```

---

## Detailed Setup

### Python Environment

**Check Python Version**:
```bash
python --version
# Should output: Python 3.11.x or higher
```

**Create Virtual Environment**:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate

# Verify activation
which python  # Should point to venv/bin/python
```

**Install Dependencies**:
```bash
# Install all required packages
pip install -r requirements.txt

# Verify installation
pip list | grep fastapi
pip list | grep sqlmodel
```

### Neon PostgreSQL Setup

**Create Database**:
1. Sign up at https://neon.tech (free tier available)
2. Create new project: "todo-backend"
3. Create database: "tasks_db"
4. Copy connection string from dashboard

**Connection String Format**:
```
postgresql://[user]:[password]@[host]/[database]?sslmode=require
```

**Test Connection**:
```bash
# Install psql client if needed
# Windows: Download from PostgreSQL website
# Mac: brew install postgresql
# Linux: sudo apt install postgresql-client

# Connect to database
psql "postgresql://user:pass@ep-xxx.neon.tech/dbname?sslmode=require"

# Test query
SELECT version();
```

**Create Schema**:
```sql
-- Create users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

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

-- Create indexes
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_user_id_created_at ON tasks(user_id, created_at DESC);

-- Verify schema
\dt
\d users
\d tasks
```

### Environment Configuration

**Create .env File**:
```bash
# Navigate to backend directory
cd backend

# Copy example file
cp .env.example .env
```

**Edit .env**:
```
# Database connection (from Neon dashboard)
DATABASE_URL=postgresql://user:password@ep-xxx.neon.tech/dbname?sslmode=require

# JWT secret (generate strong random string)
# Generate with: python -c "import secrets; print(secrets.token_urlsafe(32))"
BETTER_AUTH_SECRET=your-secret-key-minimum-32-characters-long

# CORS origins (frontend URL)
CORS_ORIGINS=http://localhost:3000,http://localhost:3001

# Optional: Enable SQL query logging for debugging
SQL_ECHO=false
```

**Generate Strong Secret**:
```bash
# Python method
python -c "import secrets; print(secrets.token_urlsafe(32))"

# OpenSSL method
openssl rand -base64 32
```

**Validate Configuration**:
```python
# Test script: test_config.py
from dotenv import load_dotenv
import os

load_dotenv()

required = ["DATABASE_URL", "BETTER_AUTH_SECRET", "CORS_ORIGINS"]
for var in required:
    value = os.getenv(var)
    if not value:
        print(f"❌ Missing: {var}")
    else:
        print(f"✅ Found: {var}")

# Check secret length
secret = os.getenv("BETTER_AUTH_SECRET")
if len(secret) < 32:
    print(f"⚠️  Warning: BETTER_AUTH_SECRET too short ({len(secret)} chars, need 32+)")
```

---

## Running the Server

### Development Mode

**Start Server** (with auto-reload):
```bash
# From backend/ directory
uvicorn src.main:app --reload --port 8000 --host 127.0.0.1

# Options:
# --reload: Auto-restart on code changes
# --port: Port number (default 8000)
# --host: Bind address (127.0.0.1 = localhost only)
```

**Server Output**:
```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

**Access Points**:
- API Base URL: http://localhost:8000
- Interactive Docs (Swagger): http://localhost:8000/docs
- Alternative Docs (ReDoc): http://localhost:8000/redoc
- OpenAPI Schema: http://localhost:8000/openapi.json

### Production Mode

```bash
# Install production server
pip install gunicorn

# Run with gunicorn (Linux/Mac)
gunicorn src.main:app \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:8000 \
  --access-logfile - \
  --error-logfile -

# Windows (use uvicorn directly)
uvicorn src.main:app --host 0.0.0.0 --port 8000 --workers 4
```

---

## Testing the API

### Using cURL

**Signup**:
```bash
curl -X POST http://localhost:8000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "password": "alicepass123"
  }'

# Save token from response
# {"user_id":"abc-123","email":"alice@example.com","token":"eyJhbGci...","created_at":"..."}
```

**Signin**:
```bash
curl -X POST http://localhost:8000/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "password": "alicepass123"
  }'
```

**Create Task**:
```bash
# Set token variable
TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
USER_ID="abc-123"

curl -X POST http://localhost:8000/api/users/$USER_ID/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Buy groceries",
    "description": "Milk, eggs, bread"
  }'
```

**List Tasks**:
```bash
curl -X GET http://localhost:8000/api/users/$USER_ID/tasks \
  -H "Authorization: Bearer $TOKEN"
```

**Update Task**:
```bash
TASK_ID="task-456"

curl -X PUT http://localhost:8000/api/users/$USER_ID/tasks/$TASK_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "completed": true
  }'
```

**Delete Task**:
```bash
curl -X DELETE http://localhost:8000/api/users/$USER_ID/tasks/$TASK_ID \
  -H "Authorization: Bearer $TOKEN"
```

### Using HTTPie

```bash
# Install httpie
pip install httpie

# Signup
http POST localhost:8000/api/auth/signup \
  email=alice@example.com \
  password=alicepass123

# Signin
http POST localhost:8000/api/auth/signin \
  email=alice@example.com \
  password=alicepass123

# Create task (with auth header)
http POST localhost:8000/api/users/abc-123/tasks \
  Authorization:"Bearer $TOKEN" \
  title="Buy groceries" \
  description="Milk, eggs, bread"

# List tasks
http GET localhost:8000/api/users/abc-123/tasks \
  Authorization:"Bearer $TOKEN"
```

### Using Python (httpx)

```python
import httpx

BASE_URL = "http://localhost:8000"

# Signup
response = httpx.post(f"{BASE_URL}/api/auth/signup", json={
    "email": "alice@example.com",
    "password": "alicepass123"
})
data = response.json()
token = data["token"]
user_id = data["user_id"]

# Create task
headers = {"Authorization": f"Bearer {token}"}
response = httpx.post(
    f"{BASE_URL}/api/users/{user_id}/tasks",
    json={"title": "Buy groceries", "description": "Milk, eggs"},
    headers=headers
)
task = response.json()

# List tasks
response = httpx.get(f"{BASE_URL}/api/users/{user_id}/tasks", headers=headers)
tasks = response.json()["tasks"]
print(f"Found {len(tasks)} tasks")
```

---

## Development Workflow

### Typical Development Cycle

1. **Update Code**: Edit files in `backend/src/`
2. **Auto-Reload**: Server detects changes and restarts automatically
3. **Test Endpoint**: Use curl/httpie to test new endpoint
4. **Check Logs**: Review server output for errors
5. **Inspect Database**: Use psql to verify data changes
6. **Iterate**: Repeat until feature works correctly

### Debugging Tips

**Enable SQL Logging**:
```python
# In src/core/database.py
engine = create_engine(DATABASE_URL, echo=True)  # Logs all SQL queries
```

**Check Database State**:
```bash
psql "$DATABASE_URL"

# List all users
SELECT id, email, created_at FROM users;

# List all tasks
SELECT id, user_id, title, completed FROM tasks;

# Check task ownership
SELECT t.title, u.email
FROM tasks t
JOIN users u ON t.user_id = u.id;
```

**Test JWT Decoding**:
```python
import jwt

token = "eyJhbGci..."
secret = "your-secret"

# Decode without verification (for debugging)
payload = jwt.decode(token, options={"verify_signature": False})
print(payload)

# Decode with verification
payload = jwt.decode(token, secret, algorithms=["HS256"])
print(f"User ID: {payload['sub']}")
```

**Common Issues**:

1. **"Module not found" error**:
   - Ensure virtual environment activated
   - Run `pip install -r requirements.txt`

2. **Database connection error**:
   - Verify DATABASE_URL in .env
   - Check Neon database is running
   - Test connection with psql

3. **JWT signature error**:
   - Ensure BETTER_AUTH_SECRET matches between frontend/backend
   - Check secret has no trailing whitespace

4. **CORS error in browser**:
   - Add frontend URL to CORS_ORIGINS in .env
   - Restart server after changing .env

5. **403 Forbidden on task operations**:
   - Verify user_id in URL matches JWT sub claim
   - Check token hasn't expired

---

## Testing

### Run Tests

```bash
# Install test dependencies
pip install pytest pytest-asyncio httpx

# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/test_auth.py

# Run specific test function
pytest tests/test_auth.py::test_signup
```

### Test Database

Use separate test database to avoid corrupting development data:

```python
# tests/conftest.py
import pytest
from sqlmodel import create_engine, Session

TEST_DATABASE_URL = "postgresql://...test_db"

@pytest.fixture
def session():
    engine = create_engine(TEST_DATABASE_URL)
    with Session(engine) as session:
        yield session
        session.rollback()  # Rollback after each test
```

---

## Troubleshooting

### Port Already in Use

```bash
# Find process using port 8000 (Windows)
netstat -ano | findstr :8000

# Kill process by PID
taskkill /PID <PID> /F

# Find process using port 8000 (Mac/Linux)
lsof -i :8000

# Kill process
kill -9 <PID>
```

### Virtual Environment Issues

```bash
# Deactivate current environment
deactivate

# Remove old environment
rm -rf venv

# Create new environment
python -m venv venv

# Activate and reinstall
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### Database Migration Errors

```bash
# Drop all tables (⚠️ destroys data!)
psql "$DATABASE_URL" -c "DROP TABLE tasks, users CASCADE;"

# Recreate schema
psql "$DATABASE_URL" -f schema.sql
```

---

## Next Steps

1. **Implement Backend**:
   - Run `/sp.tasks` to generate implementation tasks
   - Execute tasks via specialized agents

2. **Build Frontend**:
   - Create Next.js frontend that consumes this API
   - Store JWT token in secure storage
   - Implement task UI components

3. **Deploy**:
   - Containerize backend with Docker
   - Deploy to cloud platform (Railway, Render, Fly.io)
   - Configure production environment variables
   - Point frontend to production API URL

---

## Useful Commands Reference

```bash
# Start dev server
uvicorn src.main:app --reload

# Run tests
pytest

# Check code style
black src/
flake8 src/

# Database connection
psql "$DATABASE_URL"

# Generate secret
python -c "import secrets; print(secrets.token_urlsafe(32))"

# View logs (if using systemd)
journalctl -u todo-backend -f

# Docker build
docker build -t todo-backend .

# Docker run
docker run -p 8000:8000 --env-file .env todo-backend
```

---

## API Documentation

Once server is running, visit:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

These provide interactive API documentation where you can test endpoints directly in the browser.

---

## Support Resources

- **FastAPI Docs**: https://fastapi.tiangolo.com/
- **SQLModel Docs**: https://sqlmodel.tiangolo.com/
- **Neon Docs**: https://neon.tech/docs/
- **PyJWT Docs**: https://pyjwt.readthedocs.io/

---

## Change Log

| Date | Version | Changes |
|------|---------|---------|
| 2026-02-04 | 1.0 | Initial quickstart guide |
