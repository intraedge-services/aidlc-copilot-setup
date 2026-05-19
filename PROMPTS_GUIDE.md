# 💬 Prompts Guide: Creating Reusable Prompts for AI-DLC

Learn how to create structured, reusable prompts that provide consistent guidance and accelerate common development tasks.

## 📋 Table of Contents

- [What are Prompts?](#what-are-prompts)
- [File Structure](#file-structure)
- [Creating Your First Prompt](#creating-your-first-prompt)
- [YAML Frontmatter Reference](#yaml-frontmatter-reference)
- [Prompt Examples](#prompt-examples)
- [Best Practices](#best-practices)

---

## 🎯 What are Prompts?

**Prompts** are pre-built conversation starters that provide structure, context, and guidance for common development tasks. They:

- ✅ Provide consistent task frameworks
- ✅ Include examples and templates
- ✅ Guide reasoning and decision-making
- ✅ Accelerate task completion
- ✅ Ensure quality outcomes

### When to Create a Prompt

Create prompts when you have:
- Repeated tasks that follow a pattern
- Complex processes that need structure
- Common questions that recur
- Decision frameworks needed
- Templates that get reused

### Examples of Good Prompts

- API Endpoint Design
- Code Review Checklist
- Performance Optimization
- Debugging Strategy
- Security Assessment
- Test Case Generation

---

## 📁 File Structure

### Location
```
.github/prompts/
├── api-design.md
├── code-review.md
├── performance-optimization.md
├── debugging-strategy.md
├── security-assessment.md
└── test-generation.md
```

### File Format

Each prompt file is a Markdown document with **YAML frontmatter**:

```yaml
---
name: [Prompt Name]
description: [What this prompt helps with]
type: prompt
category: [Category]
tags: [Tags]
---

# [Prompt Title]

## Overview
[What this prompt is for]

## Context & Framework
[Structured guidance]

## Examples
[Show examples]
```

---

## 🚀 Creating Your First Prompt

### Step 1: Define the Task/Problem

Ask yourself:
- What task or problem does this prompt address?
- Who will use this prompt?
- What's the expected outcome?
- What decisions need to be made?

### Step 2: Create the File

```bash
touch .github/prompts/[task-name].md
```

### Step 3: Add YAML Frontmatter

```yaml
---
name: Your Prompt Name
description: Brief description of what this helps with
type: prompt
category: design
tags: [tag1, tag2]
---
```

### Step 4: Structure the Content

Create sections that guide through the task:
1. Overview - What is this prompt for
2. Framework - Step-by-step structure
3. Examples - Concrete examples
4. Output - What to produce

### Step 5: Write Rich, Structured Content

Use examples, templates, and checklists to guide the user.

---

## 🏷️ YAML Frontmatter Reference

### Required Fields

```yaml
name: String
  Display name of the prompt (max 50 chars)
  Example: "FastAPI API Endpoint Design"

description: String
  One-line description of the prompt
  Example: "Design and implement a new FastAPI endpoint"

type: "prompt"
  Must be 'prompt' to identify as a prompt
```

### Standard Fields

```yaml
category: String
  Category for organization
  Options: api-design, code-review, performance, debugging, 
           security, testing, documentation, architecture, 
           refactoring, optimization
  Example: "api-design"

tags: [String]
  Tags for searching and filtering
  Example: [fastapi, rest-api, endpoint, design]

keywords: [String]
  Keywords for discoverability
  Example: [api, design, rest, endpoint]
```

### Optional Fields

```yaml
difficulty: String
  Complexity level: beginner, intermediate, advanced
  Example: "intermediate"

estimatedTime: String
  How long the prompted task typically takes
  Example: "30 minutes"

relatedPrompts: [String]
  Other prompts this relates to
  Example: ["code-review", "testing-api"]

author: String
  Who created this prompt
  Example: "Backend Team"

version: String
  Version of the prompt
  Example: "1.0"

dateCreated: String
  ISO date of creation
  Example: "2026-05-19"

deprecated: Boolean
  Is this prompt no longer recommended
  Example: false
```

---

## 💡 Prompt Examples

### Example 1: API Endpoint Design Prompt

```yaml
---
name: FastAPI API Endpoint Design
description: Design and implement a new FastAPI endpoint from scratch
type: prompt
category: api-design
tags: [fastapi, rest-api, endpoint, design]
difficulty: intermediate
estimatedTime: "30 minutes"
keywords: [api, endpoint, rest, design, fastapi]
version: "1.0"
---

# FastAPI API Endpoint Design Prompt

## Overview

This prompt guides you through designing and implementing a new FastAPI endpoint following our project standards and best practices.

## Design Framework

### Step 1: Define Endpoint Specification

Start by clearly defining what your endpoint needs to do:

**Endpoint Details:**
- **Method**: GET / POST / PUT / DELETE / PATCH
- **Path**: `/api/v1/[resource]`
- **Purpose**: [Brief description]
- **URL Parameters**: [List any path/query parameters]
- **Request Body**: [Describe input if applicable]
- **Response Body**: [Describe output]
- **Success Status Code**: [e.g., 200 OK, 201 Created]
- **Error Status Codes**: [List potential errors]

**Example:**
```
- Method: POST
- Path: /api/v1/users
- Purpose: Create a new user
- Request Body: { email, full_name, age }
- Response: { id, email, full_name, age, created_at }
- Success: 201 Created
- Errors: 400 Bad Request, 409 Conflict (email exists)
```

### Step 2: Design Request/Response Schemas

Create Pydantic models for validation:

**Request Schema** (Input validation):
```python
from pydantic import BaseModel, EmailStr, Field

class UserCreate(BaseModel):
    email: EmailStr
    full_name: str = Field(..., min_length=1, max_length=100)
    age: int = Field(..., gt=0, lt=150)
```

**Response Schema** (Output format):
```python
from datetime import datetime

class UserResponse(BaseModel):
    id: int
    email: EmailStr
    full_name: str
    age: int
    created_at: datetime
    
    class Config:
        from_attributes = True
```

### Step 3: Plan Error Handling

List potential error conditions:

```python
# Validation errors (Pydantic handles automatically)
# - Invalid email format
# - Age out of valid range
# - Missing required fields

# Business logic errors
# - Email already exists (409)
# - Database connection fails (500)
# - User not authorized (403)
```

### Step 4: Implement the Endpoint

Follow our FastAPI standards:

```python
from fastapi import APIRouter, HTTPException, status, Depends
from sqlalchemy.orm import Session
from app.schemas.user import UserCreate, UserResponse
from app import crud
from app.db.session import get_db

router = APIRouter(prefix="/users", tags=["users"])

@router.post(
    "", 
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create a new user",
    description="Create a new user with the provided information"
)
async def create_user(
    user_in: UserCreate,
    db: Session = Depends(get_db),
) -> UserResponse:
    """
    Create a new user.
    
    **Request body:**
    - email: Valid email address
    - full_name: User's full name (1-100 chars)
    - age: User's age (1-150)
    
    **Response:**
    - Returns the created user with ID and timestamp
    
    **Possible errors:**
    - 400: Invalid input data
    - 409: Email already exists
    - 500: Server error
    """
    # Check if user already exists
    existing_user = crud.user.get_by_email(db, email=user_in.email)
    if existing_user:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Email already registered"
        )
    
    # Create the user
    db_user = crud.user.create(db, obj_in=user_in)
    return db_user
```

### Step 5: Test the Endpoint

Create comprehensive tests:

```python
from fastapi.testclient import TestClient
import pytest

@pytest.fixture
def client():
    return TestClient(app)

def test_create_user_success(client):
    payload = {
        "email": "newuser@example.com",
        "full_name": "New User",
        "age": 25
    }
    response = client.post("/api/v1/users", json=payload)
    
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == payload["email"]
    assert data["full_name"] == payload["full_name"]
    assert "id" in data
    assert "created_at" in data

def test_create_user_invalid_email(client):
    payload = {
        "email": "invalid-email",
        "full_name": "Test User",
        "age": 25
    }
    response = client.post("/api/v1/users", json=payload)
    assert response.status_code == 422  # Validation error

def test_create_user_duplicate_email(client):
    payload = {
        "email": "existing@example.com",
        "full_name": "Test User",
        "age": 25
    }
    # First request should succeed
    response1 = client.post("/api/v1/users", json=payload)
    assert response1.status_code == 201
    
    # Same email should fail
    response2 = client.post("/api/v1/users", json=payload)
    assert response2.status_code == 409
```

## Validation Checklist

Ensure your endpoint meets all standards:

- [ ] Request schema validates with Pydantic
- [ ] Response schema matches specification
- [ ] Type hints on all function parameters
- [ ] Async function (if making I/O calls)
- [ ] Error handling with HTTPException
- [ ] Appropriate HTTP status codes
- [ ] Comprehensive docstring
- [ ] OpenAPI documentation
- [ ] Unit tests for success case
- [ ] Unit tests for error cases
- [ ] Integration tests included
- [ ] >80% code coverage
- [ ] No hardcoded values
- [ ] Environment variables for config
```

### Example 2: Code Review Checklist Prompt

```yaml
---
name: Code Review Checklist
description: Systematic code review for quality and standards compliance
type: prompt
category: code-review
tags: [review, quality, standards, checklist]
difficulty: beginner
estimatedTime: "20 minutes"
---

# Code Review Checklist Prompt

## Overview

Use this checklist to systematically review code for correctness, quality, and standards compliance.

## Review Categories

### Functionality & Logic
- [ ] Code does what it's supposed to do
- [ ] All requirements are met
- [ ] Edge cases are handled
- [ ] Error cases are handled gracefully
- [ ] No infinite loops or recursion issues
- [ ] Performance is acceptable
- [ ] No obvious bugs or issues

### Code Quality
- [ ] Code is readable and self-documenting
- [ ] Variable names are descriptive
- [ ] Functions are small and focused
- [ ] DRY principle followed (no duplication)
- [ ] Complexity is reasonable
- [ ] Comments explain why, not what
- [ ] Consistent formatting and style

### Standards Compliance
- [ ] Follows project coding standards
- [ ] Follows language best practices
- [ ] Type hints present (where applicable)
- [ ] Proper error handling
- [ ] Follows namespace/import conventions
- [ ] Configuration is externalizable

### Testing
- [ ] Unit tests included
- [ ] Tests cover main paths
- [ ] Edge cases tested
- [ ] Error cases tested
- [ ] >80% code coverage
- [ ] Tests are clear and maintainable

### Security
- [ ] No hardcoded secrets
- [ ] Input validation present
- [ ] Output encoding done
- [ ] SQL injection prevented
- [ ] XSS prevention (if applicable)
- [ ] Authentication/authorization enforced
- [ ] No sensitive data logged

### Documentation
- [ ] Functions have docstrings
- [ ] Complex logic is explained
- [ ] API documentation updated
- [ ] README updated (if needed)

## Feedback Structure

When providing feedback:

**Good:** ✅ Compliment good code decisions
```
This is a clean separation of concerns. The async handling is well done.
```

**Constructive:** 🔧 Provide specific improvement suggestions
```
Consider extracting the validation logic to a separate function
for better reusability. Here's an example:
```

**Question:** ❓ Ask clarifying questions
```
What's the expected performance for this operation?
Have you considered caching?
```

## Common Issues to Watch For

- Tight coupling between modules
- Untested code paths
- Missing error handling
- Performance issues
- Security vulnerabilities
- Inconsistent formatting
- Poor naming conventions
```

### Example 3: Performance Optimization Prompt

```yaml
---
name: Performance Optimization Strategy
description: Systematic approach to identifying and fixing performance issues
type: prompt
category: performance
tags: [performance, optimization, debugging, profiling]
difficulty: advanced
estimatedTime: "2 hours"
---

# Performance Optimization Strategy

## Overview

This prompt guides you through identifying, analyzing, and fixing performance issues.

## Optimization Framework

### Step 1: Identify Performance Issues

**Measurement:**
- User-reported slowness or timeouts
- Monitoring alerts (response time, throughput)
- Load testing results
- Profiling data

**Key Metrics:**
- Response time (p50, p95, p99)
- Throughput (requests/second)
- Resource usage (CPU, memory)
- Database query performance

### Step 2: Profile and Measure

```python
# Python profiling example
import cProfile
from pstats import Stats

profiler = cProfile.Profile()
profiler.enable()

# Run your code
perform_expensive_operation()

profiler.disable()
stats = Stats(profiler)
stats.print_stats()
```

### Step 3: Analyze Bottlenecks

Find the slowest parts:
- Database queries (N+1 problems, missing indexes)
- Algorithm complexity (nested loops, exponential)
- I/O operations (waiting for network/disk)
- Memory usage (caching, garbage collection)

### Step 4: Implement Solutions

#### Database Optimization
- Add indexes
- Use SELECT with specific columns
- Avoid N+1 queries
- Use query caching

#### Algorithm Optimization
- Reduce time complexity
- Add early exit conditions
- Use data structures efficiently
- Cache intermediate results

#### I/O Optimization
- Use connection pooling
- Add caching layers
- Make parallel requests (async)
- Batch operations

#### Memory Optimization
- Release unused objects
- Optimize data structures
- Reduce object copying
- Stream large data

### Step 5: Verify Improvements

- Measure before and after
- Document the improvement (%)
- Add monitoring for regression
- Test under load

## Optimization Checklist

- [ ] Measured and quantified the problem
- [ ] Profiled to find bottlenecks
- [ ] Identified root causes
- [ ] Implemented focused solution
- [ ] Verified improvement with metrics
- [ ] Tested under realistic load
- [ ] Added monitoring/alerts
- [ ] Documented changes
```

---

## ✅ Best Practices

### Do ✅

- ✅ Provide clear step-by-step frameworks
- ✅ Include concrete examples
- ✅ Use templates that can be copied
- ✅ Show both good and bad patterns
- ✅ Include checklists for validation
- ✅ Explain the "why" behind recommendations
- ✅ Reference related resources
- ✅ Keep prompts focused and concise

### Don't ❌

- ❌ Don't make prompts too long or complex
- ❌ Don't assume advanced knowledge
- ❌ Don't use external links exclusively
- ❌ Don't mix multiple unrelated tasks
- ❌ Don't include outdated technologies
- ❌ Don't skip examples
- ❌ Don't make prompts ambiguous
- ❌ Don't duplicate existing prompts

### Tips for Great Prompts

1. **Structure Matters**: Use clear sections and headings
2. **Show Examples**: Code examples are powerful teachers
3. **Make it Actionable**: Provide specific steps, not vague guidance
4. **Include Validation**: Checklists help ensure completeness
5. **Be Specific**: "Design an API" vs "Design a user creation REST API"
6. **Explain Decisions**: Help users understand the why
7. **Cover Edge Cases**: Include what NOT to do
8. **Keep It Current**: Update as practices evolve

---

## 🔗 Quick Reference

### Prompt Template

```yaml
---
name: [Specific Task Name]
description: [What this prompt helps achieve]
type: prompt
category: [api-design|code-review|performance|debugging|security|testing|documentation|architecture|refactoring]
tags: [relevant, tags, here]
difficulty: beginner|intermediate|advanced
estimatedTime: "time estimate"
---

# [Prompt Title]

## Overview
[What this is for and when to use it]

## Framework / Steps
[Step-by-step process]

## Examples
[Concrete examples showing the process]

## Validation Checklist
- [ ] Item 1
- [ ] Item 2

## Related Resources
[Links to related prompts or docs]
```

### File Naming Conventions

- Use lowercase with hyphens: `api-design.md`
- Be descriptive: `performance-optimization.md` not `perf.md`
- Avoid redundancy: `api-design.md` not `prompt-api-design.md`
- Use consistent categories: design, review, optimization etc.

---

## 🚀 Next Steps

1. Review the examples above
2. Identify 2-3 common tasks in your project
3. Create prompts for those tasks
4. Test them with team members
5. Refine based on feedback
6. Share with the team

**For more information**, see:
- [README.md](README.md) - Overview
- [AGENTS_GUIDE.md](AGENTS_GUIDE.md) - How to create agents
- [INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md) - How to create instructions

---

**Last Updated**: May 19, 2026  
**Prompts Guide Version**: 1.0  
**Status**: Ready to Use ✅
