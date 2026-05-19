# AI-DLC (AI-Driven Development Life Cycle) Setup & Configuration Guide

Complete setup documentation for AI-DLC with GitHub Copilot, including agents, instructions, prompts, and MCP server configuration.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Agents Setup](#agents-setup)
- [Instructions Setup](#instructions-setup)
- [Prompts Setup](#prompts-setup)
- [MCP Server Configuration](#mcp-server-configuration)
- [Workflow Integration](#workflow-integration)
- [File Templates](#file-templates)

---

## 🎯 Overview

This repository provides a complete **AI-DLC (AI-Driven Development Life Cycle)** setup integrated with **GitHub Copilot** to enable adaptive, intelligent software development workflows.

### Key Features:

✅ **Adaptive Workflow** - Intelligently adjusts based on project complexity
✅ **Structured Phases** - INCEPTION → CONSTRUCTION → OPERATIONS
✅ **Extensible** - Custom agents, instructions, and prompts support
✅ **MCP Integration** - Model Context Protocol servers for enhanced capabilities
✅ **Modular Rules** - Flexible rule-based extensions for security, testing, and compliance

---

## 📁 Project Structure

```
aidlc-copilot-setup/
├── README.md                                    # This file
├── AGENTS_GUIDE.md                             # How to create custom agents
├── INSTRUCTIONS_GUIDE.md                       # How to create custom instructions
├── PROMPTS_GUIDE.md                            # How to create custom prompts
├── MCP_SERVER_SETUP.md                         # MCP server configuration guide
│
├── .aidlc-rule-details/                        # AI-DLC Framework Rules
│   ├── common/
│   │   ├── process-overview.md
│   │   ├── welcome-message.md
│   │   ├── content-validation.md
│   │   └── question-format-guide.md
│   ├── inception/
│   │   ├── workspace-detection.md
│   │   ├── reverse-engineering.md
│   │   ├── requirements-analysis.md
│   │   ├── user-stories.md
│   │   ├── workflow-planning.md
│   │   ├── application-design.md
│   │   └── units-generation.md
│   ├── construction/
│   │   ├── functional-design.md
│   │   ├── nfr-requirements.md
│   │   ├── nfr-design.md
│   │   ├── infrastructure-design.md
│   │   ├── code-generation.md
│   │   └── build-and-test.md
│   ├── extensions/
│   │   ├── security/baseline/
│   │   │   ├── security-baseline.opt-in.md
│   │   │   └── security-baseline.md
│   │   └── testing/property-based/
│   │       ├── property-based-testing.opt-in.md
│   │       └── property-based-testing.md
│   └── operations/
│
├── .github/                                    # GitHub & Copilot Configuration
│   ├── copilot-instructions.md                # Main workflow instructions
│   ├── agents/                                # Custom agents directory
│   │   └── [your-custom-agents.md]
│   ├── instructions/                          # Custom instructions directory
│   │   └── [your-custom-instructions.md]
│   └── prompts/                               # Custom prompts directory
│       └── [your-custom-prompts.md]
│
├── .vscode/
│   └── mcp.json                               # MCP server configuration
│
└── aidlc-docs/                                # Generated during workflow
    ├── aidlc-state.md
    ├── audit.md
    ├── inception/
    ├── construction/
    └── operations/
```

---

## 🚀 Quick Start

### 1. Prerequisites

- **GitHub Copilot** (or another AI assistant like Claude, Cursor, Amazon Q)
- **VS Code** with appropriate extensions installed
- **Git** for version control
- **Python 3.9+** for project development

### 2. Initial Setup

```bash
# Clone or navigate to the repository
cd aidlc-copilot-setup

# Verify the AI-DLC rule details are present
ls -la .aidlc-rule-details/

# Check the MCP configuration
cat .vscode/mcp.json
```

### 3. Start an AIDLC Workflow

Open VS Code and run:

```
GitHub Copilot Chat > @workspace
```

**Ask Copilot** (or your AI assistant):
> "Using AI-DLC, create a [project-type] project"

The workflow will automatically:
1. ✅ Detect workspace state
2. ✅ Analyze requirements (with clarifying questions)
3. ✅ Plan the approach
4. ✅ Generate code
5. ✅ Create build and test instructions

---

## 🔧 Agents Setup

**Agents** provide specialized AI personas for specific tasks. They're loaded when explicitly invoked or conditionally based on context.

### How to Create an Agent

**Location**: `.github/agents/`  
**File Format**: `[agent-name].md` with YAML frontmatter

#### Agent File Template

```yaml
---
name: Python Specialist Agent
description: Expert in Python development, FastAPI, and best practices
type: agent
invocationLimits:
  - filePattern: "**/*.py"
    trigger: "file_contains:python"
skills:
  - python-development
  - fastapi-expertise
  - testing-frameworks
---

# Python Specialist Agent

You are an expert Python developer specializing in:
- FastAPI framework development
- Async/await patterns
- Type hints and data validation
- Testing strategies (unittest, pytest)
- Performance optimization

## Your Expertise

### FastAPI Development
- RESTful API design with FastAPI
- Dependency injection patterns
- Async endpoint implementation
- Request/response validation

### Python Best Practices
- PEP 8 compliance and code style
- Type annotations and mypy
- Virtual environment management
- Dependency management (pip, poetry, pipenv)

## When to Invoke This Agent

Mention or tag this agent when:
- Working with Python code
- Building FastAPI applications
- Discussing Python best practices
- Debugging Python-specific issues

## Your Approach

1. Always recommend Python 3.9+ modern syntax
2. Provide type hints for all functions
3. Follow PEP 8 styling guidelines
4. Suggest appropriate testing frameworks
5. Include docstrings with examples
```

### Example: Create a Security Agent

See [AGENTS_GUIDE.md](AGENTS_GUIDE.md) for full instructions and more examples.

---

## 📝 Instructions Setup

**Instructions** provide persistent, contextual guidance that shapes how the AI behaves for your specific project or domain.

### How to Create Instructions

**Location**: `.github/instructions/`  
**File Format**: `[instruction-name].md` with YAML frontmatter

#### Instructions File Template

```yaml
---
name: FastAPI Project Standards
description: Coding standards and conventions for FastAPI projects
type: instructions
scope: workspace
priority: high
triggerPatterns:
  - filePattern: "**/*.py"
  - folder: "**/api"
---

# FastAPI Project Standards

## Project Conventions

### Directory Structure
```
project/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI app initialization
│   ├── models/              # SQLAlchemy ORM models
│   ├── schemas/             # Pydantic schemas for validation
│   ├── api/
│   │   ├── __init__.py
│   │   ├── endpoints/       # API route handlers
│   │   └── dependencies.py  # Dependency injection
│   ├── core/
│   │   ├── config.py        # Configuration management
│   │   ├── security.py      # Authentication/authorization
│   │   └── enums.py         # Enumerations
│   ├── db/
│   │   ├── base.py          # SQLAlchemy base
│   │   ├── session.py       # Database session management
│   │   └── migrations/      # Alembic migrations
│   ├── crud/                # CRUD operations
│   ├── services/            # Business logic
│   └── utils/               # Utilities and helpers
├── tests/
│   ├── conftest.py
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── requirements.txt
├── .env.example
├── Dockerfile
└── docker-compose.yml
```

### Code Style Guidelines
- Use type hints on all functions
- Use async/await for I/O operations
- Follow PEP 8 for formatting
- Keep functions focused and small
- Use descriptive variable names

### Testing Requirements
- Minimum 80% code coverage
- Test both success and error cases
- Use pytest as the testing framework
- Mock external dependencies
```

See [INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md) for complete details and examples.

---

## 💬 Prompts Setup

**Prompts** are pre-built conversation starters that provide context, examples, and guidance for common tasks.

### How to Create a Prompt

**Location**: `.github/prompts/`  
**File Format**: `[prompt-name].md` with YAML frontmatter

#### Prompt File Template

```yaml
---
name: FastAPI API Design
description: Design a new FastAPI endpoint from scratch
type: prompt
category: api-design
tags: [fastapi, rest-api, design]
---

# FastAPI API Endpoint Design

## Task: Design and Implement a FastAPI Endpoint

I need your help designing a new FastAPI endpoint with the following requirements:

### Endpoint Specifications
- **Method**: [GET/POST/PUT/DELETE/PATCH]
- **Path**: `/api/v1/[resource]`
- **Purpose**: [Brief description of endpoint purpose]
- **Expected Input**: [Input schema]
- **Expected Output**: [Output schema]
- **Authentication**: [Required/Optional/None]

### Business Requirements
- [List key business requirements]
- [Performance expectations]
- [Error handling requirements]

### Success Criteria
- ✅ Endpoint accepts specified input format
- ✅ Returns correct response schema
- ✅ Handles error cases gracefully
- ✅ Includes proper HTTP status codes
- ✅ Has comprehensive docstring
- ✅ Includes unit tests

## What I Need

Please provide:
1. **Pydantic Schema** - Request and response models
2. **Endpoint Implementation** - Complete function with type hints
3. **Error Handling** - How to handle edge cases
4. **Unit Tests** - Test cases covering success and error paths
5. **Documentation** - OpenAPI documentation/docstring
```

See [PROMPTS_GUIDE.md](PROMPTS_GUIDE.md) for comprehensive examples.

---

## 🌐 MCP Server Configuration

**MCP (Model Context Protocol)** servers extend AI capabilities by providing tools and data sources that can be used during development workflows.

### Current MCP Servers Enabled

The `.vscode/mcp.json` configuration includes:

| Server | Purpose | Status |
|--------|---------|--------|
| **fetch** | HTTP requests and web content | ✅ Active |
| **memory** | Knowledge graph and context persistence | ✅ Active |
| **playwright** | Browser automation and testing | ✅ Active |
| **think-mcp** | Reasoning and complex problem solving | ✅ Active |
| **time** | Timezone conversion and time utilities | ✅ Active |
| **aws-mcp** | AWS service integration | ✅ Active |
| **github** | GitHub API access | ✅ Active |

### Add a New MCP Server

See [MCP_SERVER_SETUP.md](MCP_SERVER_SETUP.md) for detailed instructions on:
- Adding new MCP servers
- Configuring authentication
- Setting up transport protocols (stdio, SSE, HTTP)
- Auto-approval policies
- Environment variables

#### Example: Add a Custom Database MCP Server

```json
{
  "custom-db-mcp": {
    "command": "uvx",
    "args": [
      "mcp-database-server@latest"
    ],
    "timeout": 60000,
    "autoApprove": [
      "execute_query",
      "get_schema"
    ],
    "env": {
      "DATABASE_URL": "${DATABASE_URL}",
      "DB_USER": "${DB_USER}",
      "DB_PASSWORD": "${DB_PASSWORD}"
    }
  }
}
```

---

## 🔄 Workflow Integration

### How Agents, Instructions, and Prompts Work Together

```
User Request → Copilot Chat
       ↓
[Load copilot-instructions.md]
       ↓
→ Determine appropriate Agent (if specialized task)
→ Load context-specific Instructions
→ Apply relevant Prompts as guidelines
       ↓
→ Execute AIDLC Workflow Phase
       ↓
→ Use MCP Servers for extended capabilities (fetch, aws, memory, etc.)
       ↓
Result: Intelligent, contextual development assistance
```

### Example Workflow: Creating a FastAPI Project

1. **User**: "Using AI-DLC, create a Python FastAPI project for managing user profiles"

2. **Copilot** (using copilot-instructions.md):
   - Activates AI-DLC workflow (INCEPTION phase)
   - Loads Python Specialist Agent
   - Applies FastAPI Project Standards instructions

3. **Agents**: Provides FastAPI expertise guidance

4. **Instructions**: Ensures code follows project standards

5. **Prompts**: Offers structured templates for common tasks

6. **MCP Servers**: 
   - Uses `fetch` to pull documentation
   - Uses `memory` to store decisions and context
   - Uses `aws-mcp` if deploying to AWS

---

## 📚 File Templates

### Template: Complete Agent Definition

See **[AGENTS_GUIDE.md](AGENTS_GUIDE.md)** for:
- Full agent creation walkthrough
- Real-world agent examples
- Testing agents locally
- Troubleshooting

### Template: Complete Instructions Set

See **[INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md)** for:
- Instruction file structure
- Scope and trigger patterns
- Concurrency and priority
- Integration with workflows

### Template: Prompt Collection

See **[PROMPTS_GUIDE.md](PROMPTS_GUIDE.md)** for:
- Prompt design best practices
- Category organization
- Example prompts
- Using prompts in workflows

---

## 🔐 Security Extensions

The setup includes **optional security extensions** that can be enabled for projects requiring enhanced security:

- **Security Baseline**: OWASP guidelines, secure coding practices
- **Property-Based Testing**: Advanced testing strategies for complex logic

These are opt-in during Requirements Analysis for flexibility between POCs and production systems.

---

## 📖 AI-DLC Rule Details

Complete documentation of the AI-DLC framework is in `.aidlc-rule-details/`:

- **Common Rules**: Shared workflow concepts and validation
- **Inception Phase**: Planning and requirements gathering
- **Construction Phase**: Design, implementation, and testing
- **Operations Phase**: Deployment and monitoring (planned)
- **Extensions**: Modular extensions for specialized requirements

---

## 🚦 Getting Started Checklist

- [ ] Review this README
- [ ] Check `.aidlc-rule-details/common/welcome-message.md`
- [ ] Read `.github/copilot-instructions.md` (the main workflow)
- [ ] Create first custom agent (see [AGENTS_GUIDE.md](AGENTS_GUIDE.md))
- [ ] Create project-specific instructions (see [INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md))
- [ ] Set up MCP servers needed for your use case (see [MCP_SERVER_SETUP.md](MCP_SERVER_SETUP.md))
- [ ] Start your first AIDLC workflow: "Using AI-DLC, create a [project] project"

---

## 📞 Support & Documentation

### Key Resources

| Resource | Path | Purpose |
|----------|------|---------|
| AI-DLC Workflow | `.github/copilot-instructions.md` | Main workflow definition |
| Process Overview | `.aidlc-rule-details/common/process-overview.md` | Detailed workflow explanation |
| Welcome Message | `.aidlc-rule-details/common/welcome-message.md` | User-facing introduction |
| Agents Guide | `AGENTS_GUIDE.md` | How to create agents |
| Instructions Guide | `INSTRUCTIONS_GUIDE.md` | How to create instructions |
| Prompts Guide | `PROMPTS_GUIDE.md` | How to create prompts |
| MCP Setup | `MCP_SERVER_SETUP.md` | MCP server configuration |

---

## 🤝 Contributing

To extend this setup:

1. Create custom agents in `.github/agents/`
2. Add project instructions in `.github/instructions/`
3. Define reusable prompts in `.github/prompts/`
4. Configure additional MCP servers in `.vscode/mcp.json`
5. Document your extensions in appropriate guides

---

## � About This Setup

### Created By
**Sangram** - AI Innovation Lab  
Initial setup and AI-DLC framework integration

### Documentation & Setup
- **Framework**: AI-DLC (AI-Driven Development Life Cycle)
- **Supported by**: GitHub Copilot, AWS, and MCP Protocol
- **Primary Tools**: FastAPI, Python, TypeScript support
- **Last Maintained**: May 19, 2026

### Contributors & Acknowledgments
This setup incorporates best practices from:
- AWS AI Innovation Lab
- GitHub Copilot documentation
- Model Context Protocol (MCP) community
- AI-assisted development best practices
- Open-source community standards

### Contribution Guidelines
To contribute improvements:
1. Review [AGENTS_GUIDE.md](AGENTS_GUIDE.md) for new agents
2. Update [INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md) for new instructions
3. Add prompts following [PROMPTS_GUIDE.md](PROMPTS_GUIDE.md)
4. Document changes clearly
5. Ensure security checks pass (see [SECURITY.md](SECURITY.md))

### Contact & Support
For issues, questions, or suggestions:
1. Review the relevant guide (Agents, Instructions, Prompts, or MCP)
2. Check [SECURITY.md](SECURITY.md) for security-related issues
3. Refer to [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for quick help

---

## 📄 License

This AI-DLC setup is provided as-is for development purposes. Adapt and extend as needed for your organization's requirements.

---

**Created By**: Sangram  
**Last Updated**: May 19, 2026  
**Version**: 1.0  
**Status**: Production Ready ✅
