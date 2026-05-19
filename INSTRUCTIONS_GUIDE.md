# 📋 Instructions Guide: Creating Project-Specific Instructions for AI-DLC

Learn how to create persistent, contextual instructions that shape how AI behaves for your specific project and domain.

## 📋 Table of Contents

- [What are Instructions?](#what-are-instructions)
- [Instructions vs Agents](#instructions-vs-agents)
- [File Structure](#file-structure)
- [Creating Your First Instruction Set](#creating-your-first-instruction-set)
- [YAML Frontmatter Reference](#yaml-frontmatter-reference)
- [Instruction Examples](#instruction-examples)
- [Best Practices](#best-practices)

---

## 🎯 What are Instructions?

**Instructions** are persistent, contextual guidelines that shape how AI behaves for your specific project. They:

- ✅ Define coding standards and conventions
- ✅ Enforce project-specific best practices
- ✅ Provide organizational guidelines
- ✅ Apply to relevant files automatically
- ✅ Persist across conversations

### Key Differences: Instructions vs Agents

| Aspect | Instructions | Agents |
|--------|--------------|--------|
| **Purpose** | Project standards & conventions | Domain expertise & specialty roles |
| **Scope** | Global (entire project) | Specific expertise area |
| **Application** | Automatic (based on file patterns) | Invoked explicitly or conditionally |
| **Lifespan** | Persistent across project | Invoked per task |
| **Focus** | "How we do things here" | "Expert guidance on topic X" |
| **Example** | "Use TypeScript, follow ESLint rules" | "@typescript-expert: Help with generics" |

### When to Create Instructions

Create instructions when you need to:
- Define coding standards across the project
- Enforce organizational best practices
- Specify project architecture patterns
- Document project conventions
- Maintain consistency in a team environment
- Apply standards to specific file types or folders

---

## 📁 File Structure

### Location
```
.github/instructions/
├── fastapi-standards.md
├── python-coding-standards.md
├── security-practices.md
├── testing-requirements.md
├── documentation-standards.md
└── deployment-guidelines.md
```

### File Format

Each instruction file is a Markdown document with **YAML frontmatter**:

```yaml
---
name: [Instruction Name]
description: [What these instructions enforce]
type: instructions
scope: [workspace/folder/filePattern]
priority: [high/medium/low]
triggerPatterns:
  - filePattern: "**/*.py"
  - folder: "src/"
---

# [Instruction Title]

## Overview
[What these instructions are for]

## Standards
[Specific standards and rules]

## Examples
[Concrete examples]
```

---

## 🚀 Creating Your First Instruction Set

### Step 1: Identify What Needs Standardization

Ask yourself:
- What coding standards does this project follow?
- What file structure/organization is required?
- What testing coverage is expected?
- What security practices must be followed?
- What documentation is required?

### Step 2: Create the File

Create a new Markdown file in `.github/instructions/`:

```bash
touch .github/instructions/[project-name]-standards.md
```

### Step 3: Add YAML Frontmatter

```yaml
---
name: FastAPI Project Standards
description: Coding standards and conventions for FastAPI projects
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "**/*.py"
  - folder: "app/"
  - folder: "tests/"
---
```

### Step 4: Write the Instruction Content

Structure your instructions with clear sections:

```markdown
# FastAPI Project Standards

## Overview
These instructions define the coding standards, project structure, 
and best practices for FastAPI development in this project.

## Project Structure
[Describe directory structure]

## Coding Standards
[Specific standards and rules]

## Examples
[Show examples of compliance]

## Validation
[How to check compliance]
```

### Step 5: Save and Apply

Save the file and it will automatically apply to matching files based on your trigger patterns.

---

## 🏷️ YAML Frontmatter Reference

### Required Fields

```yaml
name: String
  Display name of the instruction set (max 50 chars)
  Example: "FastAPI Project Standards"

description: String
  One-line description of the instruction set
  Example: "Coding standards and conventions for FastAPI projects"

type: "instructions"
  Must be 'instructions' to identify as instruction definition
```

### Scope & Application Fields

```yaml
scope: String
  Where to apply: workspace, folder, or specific pattern
  Options: "workspace" | "folder" | "filePattern"
  Example: "workspace"

priority: String
  Priority of enforcement: high, medium, low
  Example: "high"
  - high: Blocking issues (enforced strictly)
  - medium: Important guidelines (warn if violated)
  - low: Nice to have (informational)

triggerPatterns: [Object]
  When to apply these instructions
  
  File pattern example:
    - filePattern: "**/*.py"
    - filePattern: "src/**/*.py"
    - filePattern: "tests/**/*.test.py"
  
  Folder example:
    - folder: "app/"
    - folder: "src/api"
    
  Combined:
    - filePattern: "**/*.py"
      folder: "app/"
```

### Optional Fields

```yaml
version: String
  Version of the instruction set
  Example: "1.0"

author: String
  Who created/maintains these instructions
  Example: "Backend Team"

tags: [String]
  Search and categorization tags
  Example: [fastapi, python, api, backend]

keywords: [String]
  Keywords for finding this instruction set
  Example: [standards, conventions, coding-style]

relatedInstructions: [String]
  Other instruction sets this depends on
  Example: ["security-practices", "testing-requirements"]

lastUpdated: String
  ISO date of last update
  Example: "2026-05-19"

deprecated: Boolean
  Mark if instruction is outdated (default: false)
```

---

## 📚 Instruction Examples

### Example 1: FastAPI Project Standards

```yaml
---
name: FastAPI Project Standards
description: Coding standards and conventions for FastAPI projects
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "**/*.py"
  - folder: "app/"
  - folder: "tests/"
version: "1.0"
tags: [fastapi, python, api, standards]
author: Backend Team
---

# FastAPI Project Standards

## Overview

These instructions standardize FastAPI development for this project ensuring:
- Consistent code quality
- Best practices implementation
- Team collaboration efficiency
- Production-ready code

## Directory Structure

```
project/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI app initialization
│   ├── models/                  # SQLAlchemy ORM models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── base.py
│   ├── schemas/                 # Pydantic request/response models
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── common.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── endpoints/
│   │   │   │   ├── users.py
│   │   │   │   └── items.py
│   │   │   └── dependencies.py
│   │   └── v2/
│   ├── core/
│   │   ├── config.py            # Configuration management
│   │   ├── security.py          # Authentication/authorization
│   │   └── enums.py
│   ├── db/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── migrations/
│   ├── crud/                    # Database CRUD operations
│   │   ├── user.py
│   │   └── base.py
│   ├── services/                # Business logic
│   │   ├── user_service.py
│   │   └── email_service.py
│   └── utils/                   # Utility functions
│       ├── validators.py
│       └── helpers.py
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   ├── test_models.py
│   │   └── test_schemas.py
│   ├── integration/
│   │   └── test_api_endpoints.py
│   └── e2e/
│       └── test_workflows.py
├── requirements.txt
├── .env.example
├── docker-compose.yml
├── Dockerfile
└── README.md
```

## Coding Standards

### File Headers
Every Python file should start with docstring describing its purpose:

```python
\"\"\"
Module: app.api.v1.endpoints.users
Purpose: User management API endpoints
Author: [Team]
Created: [Date]
\"\"\"

from fastapi import APIRouter
```

### Imports Organization
Organize imports in this order:
1. Standard library
2. Third-party packages
3. Local application modules

```python
from datetime import datetime
from typing import List, Optional

from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session

from app.schemas.user import UserCreate
from app.crud import user as crud_user
```

### Type Hints
Use type hints on all functions:

```python
# ✅ GOOD
async def get_user(
    user_id: int,
    db: Session = Depends(get_db)
) -> UserResponse:
    user = crud_user.get(db, user_id)
    return user

# ❌ BAD
async def get_user(user_id, db=Depends(get_db)):
    user = crud_user.get(db, user_id)
    return user
```

### Async/Await
Use async for I/O operations:

```python
# ✅ GOOD - Async for database calls
@app.get("/users/{user_id}")
async def get_user(user_id: int, db: Session = Depends(get_db)):
    user = await crud_user.get_async(db, user_id)
    return user

# ✅ GOOD - Async for external API calls
async def call_external_service(url: str) -> dict:
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as response:
            return await response.json()
```

### Error Handling
Use FastAPI HTTPException for API errors:

```python
from fastapi import HTTPException, status

@app.get("/users/{user_id}")
async def get_user(user_id: int, db: Session = Depends(get_db)):
    user = crud_user.get(db, user_id)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="User not found"
        )
    return user
```

### Pydantic Schema Validation
Use Pydantic for request/response validation:

```python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    email: EmailStr
    full_name: str = Field(..., min_length=1, max_length=100)
    age: int = Field(..., gt=0, lt=150)

class UserResponse(BaseModel):
    id: int
    email: EmailStr
    full_name: str
    
    class Config:
        from_attributes = True
```

## Testing Requirements

### Minimum Coverage: 80%

- Unit tests for pure functions and business logic
- Integration tests for API endpoints
- Mocked external services
- Test database for isolation

### Testing Structure

```python
# tests/unit/test_schemas.py
from app.schemas.user import UserCreate

def test_user_create_valid():
    user = UserCreate(
        email="test@example.com",
        full_name="Test User",
        age=25
    )
    assert user.email == "test@example.com"

def test_user_create_invalid_email():
    with pytest.raises(ValidationError):
        UserCreate(
            email="invalid-email",
            full_name="Test User",
            age=25
        )
```

### API Endpoint Testing

```python
# tests/integration/test_api_endpoints.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_get_user_success():
    response = client.get("/api/v1/users/1")
    assert response.status_code == 200
    assert response.json()["email"] == "user@example.com"

def test_get_user_not_found():
    response = client.get("/api/v1/users/99999")
    assert response.status_code == 404
```

## Documentation Standards

### OpenAPI Documentation
Use FastAPI docstrings for OpenAPI generation:

```python
@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: int = Path(..., gt=0, description="The user ID"),
    db: Session = Depends(get_db)
) -> UserResponse:
    \"\"\"
    Get a user by ID.
    
    Returns user information including ID, email, and full name.
    
    **Path Parameters:**
    - **user_id**: The unique user identifier (must be > 0)
    
    **Response:**
    - 200: Successful retrieval of user
    - 404: User not found
    - 500: Internal server error
    \"\"\"
    user = crud_user.get(db, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user
```

### Code Comments
Add comments for complex logic:

```python
# Complex business logic - explain the logic
def calculate_discount(total: float, customer_type: str) -> float:
    # VIP customers get 15% discount, regular get 5%
    if customer_type == "VIP":
        discount_rate = 0.15
    else:
        discount_rate = 0.05
    return total * (1 - discount_rate)
```

## Environment Configuration

Use `.env` files for configuration:

```
# .env.example
DATABASE_URL=postgresql://user:password@localhost/dbname
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8000
```

Load with python-dotenv:

```python
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")
SECRET_KEY = os.getenv("SECRET_KEY", "default-secret-key")
```

## Validation Checklist

When completing FastAPI code, ensure:

- [ ] All functions have type hints
- [ ] Error handling includes appropriate HTTP status codes
- [ ] Async/await used for I/O operations
- [ ] Pydantic schemas validate input/output
- [ ] Test coverage is >80%
- [ ] OpenAPI docstrings included
- [ ] Environment variables used for configuration
- [ ] No hardcoded secrets or credentials
- [ ] Database queries optimized (no N+1)
- [ ] Code follows directory structure
```

### Example 2: Security Practices

```yaml
---
name: Security Practices Guidelines
description: Security standards and practices for all projects
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "**/*.py"
  - filePattern: "**/*.js"
  - filePattern: "**/*.ts"
version: "1.0"
tags: [security, practices, guidelines]
author: Security Team
---

# Security Practices Guidelines

## Overview

These instructions define mandatory security practices for all code in this project.

## Core Security Principles

### 1. Input Validation
Always validate and sanitize user input:

```python
# ✅ GOOD
from pydantic import BaseModel, EmailStr

class UserInput(BaseModel):
    email: EmailStr
    username: str = Field(..., min_length=3, max_length=20, regex="^[a-zA-Z0-9_]+$")

# ❌ BAD
def create_user(email, username):
    # No validation
    db.create(email, username)
```

### 2. No Hardcoded Secrets
Never commit secrets to version control:

```python
# ✅ GOOD
import os
from dotenv import load_dotenv

load_dotenv()
DATABASE_PASSWORD = os.getenv("DATABASE_PASSWORD")

# ❌ BAD
DATABASE_PASSWORD = "super-secret-password-123"
API_KEY = "sk_prod_1234567890abcdef"
```

### 3. SQL Injection Prevention
Always use parameterized queries:

```python
# ✅ GOOD - SQLAlchemy with parameters
result = db.query(User).filter(User.email == email).first()

# ❌ BAD - String concatenation
query = f"SELECT * FROM users WHERE email = '{email}'"
result = db.execute(query)
```

### 4. Authentication & Authorization
Implement proper access control:

```python
# ✅ GOOD
from fastapi import Depends, HTTPException
from app.core.security import get_current_user

@app.get("/users/me")
async def get_current_user_profile(
    current_user: User = Depends(get_current_user)
):
    return current_user

# ❌ BAD - No authentication check
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return db.get_user(user_id)
```

### 5. Secure Password Storage
Use industry-standard hashing:

```python
# ✅ GOOD
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

# ❌ BAD
import hashlib
hashed = hashlib.md5(password.encode()).hexdigest()  # MD5 is weak
```

## Validation Checklist

Security review checklist:

- [ ] All user inputs validated
- [ ] No hardcoded credentials in code
- [ ] Parameterized queries used
- [ ] Authentication implemented
- [ ] Authorization checks present
- [ ] Passwords hashed securely
- [ ] HTTPS enforced
- [ ] CORS properly configured
- [ ] Sensitive errors not exposed
- [ ] Audit logging implemented
```

### Example 3: Testing Requirements

```yaml
---
name: Testing Requirements
description: Testing standards and coverage requirements
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "tests/**/*.py"
  - filePattern: "**/*.test.py"
version: "1.0"
tags: [testing, requirements, coverage]
---

# Testing Requirements

## Overview

All code must include comprehensive tests meeting these requirements.

## Coverage Requirements

- **Minimum 80% code coverage** for all modules
- **100% coverage** for security-critical code
- **100% coverage** for business logic
- Excludes: scaffolding, migrations, configuration files

## Test Organization

```
tests/
├── conftest.py                      # Shared fixtures
├── unit/                            # Unit tests (no dependencies)
│   ├── test_schemas.py
│   ├── test_validators.py
│   └── test_utils.py
├── integration/                     # Integration tests (with services)
│   ├── test_database.py
│   ├── test_cache.py
│   └── test_api_endpoints.py
├── e2e/                             # End-to-end tests
│   └── test_user_workflows.py
└── fixtures/
    ├── database_fixtures.py
    ├── api_client_fixtures.py
    └── data_fixtures.py
```

## Testing Pattern: Unit Tests

```python
import pytest
from app.services.user_service import UserService

@pytest.fixture
def user_service():
    return UserService()

def test_get_user_success(user_service):
    # Arrange
    user_id = 1
    
    # Act
    user = user_service.get_user(user_id)
    
    # Assert
    assert user is not None
    assert user.id == user_id

def test_get_user_not_found(user_service):
    # Arrange
    user_id = 99999
    
    # Act & Assert
    with pytest.raises(UserNotFound):
        user_service.get_user(user_id)
```

## Testing Pattern: Integration Tests

```python
from fastapi.testclient import TestClient
import pytest

@pytest.fixture
def test_client():
    return TestClient(app)

def test_create_user_endpoint(test_client):
    # Arrange
    payload = {
        "email": "test@example.com",
        "username": "testuser"
    }
    
    # Act
    response = test_client.post("/api/users", json=payload)
    
    # Assert
    assert response.status_code == 201
    assert response.json()["email"] == payload["email"]
```

## Pre-commit Testing

Run tests before committing:

```bash
# Install pre-commit
pip install pre-commit

# Run all tests
pytest tests/ --cov=app --cov-report=html

# Check coverage
coverage report --fail-under=80
```
```

---

## ✅ Best Practices

### Do ✅

- ✅ Focus instructions on what, not how
- ✅ Use concrete examples for clarity
- ✅ Apply to specific file patterns
- ✅ Set appropriate priority levels
- ✅ Include validation checklists
- ✅ Update as project evolves
- ✅ Reference other instructions
- ✅ Keep instructions concise and clear

### Don't ❌

- ❌ Don't make instructions too broad
- ❌ Don't include temporary/project-specific hacks
- ❌ Don't conflict with other instructions
- ❌ Don't include implementation code (use agents for that)
- ❌ Don't forget to test instruction application
- ❌ Don't mix instructions for multiple roles
- ❌ Don't make it optional (instructions are standards)
- ❌ Don't reference external URLs (may change)

---

## 🔗 Quick Reference

### Standard Structure

```yaml
---
name: [Domain] Standards
description: [What these enforce]
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "**/*.py"
version: "1.0"
---

# [Title]

## Overview
[What these instructions are for]

## Standards
### Category 1
[Rules and examples]

### Category 2
[Rules and examples]

## Examples
[Show good/bad examples]

## Validation Checklist
- [ ] Item 1
- [ ] Item 2
```

---

## 🚀 Next Steps

1. Review example instruction sets above
2. Create instructions for your project domain
3. Apply to appropriate file patterns
4. Test with actual files
5. Gather feedback from team
6. Refine and iterate

**For more information**, see:
- [README.md](README.md) - Overview
- [AGENTS_GUIDE.md](AGENTS_GUIDE.md) - How to create agents
- [PROMPTS_GUIDE.md](PROMPTS_GUIDE.md) - How to create prompts

---

**Last Updated**: May 19, 2026  
**Instructions Guide Version**: 1.0  
**Status**: Ready to Use ✅
