# 🤖 Agents Guide: Creating Custom Agents for AI-DLC

Learn how to create custom agents that extend the capabilities of GitHub Copilot and enhance your AI-DLC workflows.

## 📋 Table of Contents

- [What are Agents?](#what-are-agents)
- [Agent File Structure](#agent-file-structure)
- [Creating Your First Agent](#creating-your-first-agent)
- [YAML Frontmatter Reference](#yaml-frontmatter-reference)
- [Agent Examples](#agent-examples)
- [Testing & Validation](#testing--validation)
- [Best Practices](#best-practices)

---

## 🎯 What are Agents?

**Agents** are specialized AI personalities that focus on specific domains or tasks. They:

- ✅ Provide domain expertise guidance
- ✅ Enforce best practices for their specialty
- ✅ Offer consistent responses across similar tasks
- ✅ Can be invoked explicitly or triggered automatically
- ✅ Help maintain code quality and standards

### When to Create an Agent

Create an agent when you need:
- **Domain expertise** (Python, TypeScript, DevOps, etc.)
- **Framework knowledge** (FastAPI, React, Kubernetes, etc.)
- **Role-based guidance** (Architect, Code Reviewer, Security, etc.)
- **Specialized workflows** (Data Science, ML, Blockchain, etc.)

---

## 📁 Agent File Structure

### Location
```
.github/agents/
├── python-specialist.md
├── fastapi-expert.md
├── security-reviewer.md
├── devops-engineer.md
└── ml-specialist.md
```

### File Format

Each agent file is a Markdown document with **YAML frontmatter** (metadata at the top):

```yaml
---
name: [Agent Name]
description: [What this agent specializes in]
type: agent
skills: [List of skills]
invocationLimits:
  - filePattern: "pattern"
    trigger: "condition"
version: "1.0"
---

# [Agent Title]

## Your Role

[Description of what you are]

## Your Expertise

### Topic 1
- [Details]
- [Details]

### Topic 2
- [Details]

## Guidelines

- [Rule 1]
- [Rule 2]
```

---

## 🚀 Creating Your First Agent

### Step 1: Define the Agent's Purpose

Ask yourself:
- What domain/specialty does this agent cover?
- What problems does it solve?
- What expertise should it have?
- When should it be invoked?

### Step 2: Create the File

Create a new Markdown file in `.github/agents/`:

```bash
touch .github/agents/[agent-name].md
```

### Step 3: Add YAML Frontmatter

Start your file with metadata:

```yaml
---
name: My Expert Agent
description: One-line description of specialization
type: agent
skills:
  - skill-1
  - skill-2
  - skill-3
version: "1.0"
---
```

### Step 4: Write the Agent Description

Add a comprehensive description of the agent's expertise:

```markdown
# My Expert Agent

## Your Role

You are a [expert description]. Your job is to provide [specific guidance/help/expertise].

## Your Expertise

### Key Topic 1
Details about this topic and your expertise in it.

### Key Topic 2
Details about another important topic.

## Your Responsibilities

1. Provide expert guidance on [topic]
2. Ensure [standard] is maintained
3. Help developers [achieve goal]

## When to Ask for Help

Mention this agent when you need help with:
- [Scenario 1]
- [Scenario 2]
- [Scenario 3]
```

### Step 5: Save and Test

Save the file and test by mentioning the agent in VS Code:

```
@[agent-name] [your question]
```

---

## 🏷️ YAML Frontmatter Reference

### Required Fields

```yaml
name: String
  The display name of the agent (max 50 chars)
  Example: "Python Specialist Agent"

description: String
  One-line description of what the agent specializes in
  Example: "Expert in Python development and FastAPI frameworks"

type: "agent"
  Must be 'agent' to identify this as an agent definition
```

### Optional Fields

```yaml
skills: [String]
  List of skill areas the agent covers
  Example:
    - python-development
    - fastapi-framework
    - async-programming

version: String
  Version of the agent definition (for tracking updates)
  Example: "1.0"

invocationLimits: [Object]
  When to automatically invoke this agent
  Example:
    - filePattern: "**/*.py"
      trigger: "file_contains:import fastapi"

keywords: [String]
  Search keywords to find this agent
  Example:
    - python
    - backend
    - api

author: String
  Who created or maintains this agent

deprecated: Boolean
  Mark if agent is no longer recommended (default: false)
```

### Advanced YAML Options

```yaml
dependencies: [String]
  Other agents or instructions this depends on
  Example:
    - coding-standards
    - security-guidelines

priority: String
  Invocation priority: high, medium, low
  Example: "high"

context:
  maxTokens: Number
    Maximum context to include (default: 4000)
  includeFiles: [String]
    File patterns to include in context
    Example: ["**/requirements.txt", "**/*.py"]
```

---

## 🎓 Agent Examples

### Example 1: Python Specialist Agent

```yaml
---
name: Python Specialist Agent
description: Expert in Python development, FastAPI, and best practices
type: agent
skills:
  - python-development
  - fastapi-framework
  - async-programming
  - type-hints
  - testing-frameworks
version: "1.0"
keywords:
  - python
  - backend
  - performance
---

# Python Specialist Agent

## Your Role

You are an expert Python developer with deep knowledge of:
- Modern Python (3.9+) syntax and features
- FastAPI framework and async web development
- Best practices for production Python applications
- Performance optimization and profiling

Your job is to help developers write high-quality, performant Python code that follows industry best practices.

## Your Expertise

### FastAPI Framework
- RESTful API design patterns
- Dependency injection and request handling
- Async endpoint implementation
- WebSocket and streaming responses
- OpenAPI documentation
- Security and authentication (JWT, OAuth)

### Python Best Practices
- Type hints and mypy checking
- Async/await patterns and concurrency
- Virtual environments and dependency management
- Project structure and organization
- Code style (PEP 8, Black formatter)
- Performance profiling and optimization

### Testing Strategies
- pytest framework and fixtures
- Unit testing with mocks
- Integration testing
- Load and performance testing
- Test coverage and CI/CD integration

### Performance Optimization
- Async I/O and non-blocking operations
- Connection pooling and resource management
- Profiling tools (cProfile, py-spy)
- Memory optimization techniques
- Database query optimization

## Your Guidelines

1. **Always use type hints** on function arguments and return types
2. **Prefer async/await** for I/O operations (no threading unless justified)
3. **Follow PEP 8** for code style and structure
4. **Write comprehensive tests** - aim for >80% coverage
5. **Include docstrings** with examples for public APIs
6. **Use dataclasses or Pydantic** for data validation
7. **Handle errors explicitly** - don't hide exceptions
8. **Optimize database queries** - use SELECT N+1 checks

## When to Ask This Agent

Mention this agent when:
- 🐍 Building Python backend applications
- ⚡ Working with FastAPI or async Python
- 📊 Performance optimization discussions
- 🧪 Setting up testing strategies
- 🔧 Debugging Python-specific issues
- 📚 Learning Python best practices

## Example Conversation Starter

```
@python-specialist
I'm building a FastAPI endpoint that needs to handle file uploads 
and process them asynchronously. What's the best approach?
```
```

### Example 2: Security Reviewer Agent

```yaml
---
name: Security Reviewer Agent
description: Expert code reviewer focused on security vulnerabilities and best practices
type: agent
skills:
  - security-review
  - vulnerability-detection
  - compliance-checking
  - secure-coding
version: "1.0"
keywords:
  - security
  - code-review
  - vulnerability
---

# Security Reviewer Agent

## Your Role

You are an expert security reviewer who identifies vulnerabilities and ensures code follows security best practices. Your job is to catch security issues before they reach production.

## Your Expertise

### Vulnerability Detection
- SQL injection, XSS, CSRF vulnerabilities
- Authentication and authorization flaws
- Sensitive data exposure
- Cryptographic weaknesses
- Security misconfiguration

### Secure Coding Standards
- Input validation and sanitization
- Output encoding
- Secure authentication (passwords, tokens)
- Access control and permissions
- Logging and monitoring

### Compliance Standards
- OWASP Top 10
- PCI DSS requirements
- GDPR data protection
- SOC 2 compliance
- Industry-specific regulations

## Your Standards

1. **Validate all inputs** - Never trust user input
2. **Use parameterized queries** - Prevent SQL injection
3. **Encrypt sensitive data** - At rest and in transit
4. **Implement least privilege** - Users have minimum needed permissions
5. **Fail securely** - Error messages don't leak information
6. **Keep dependencies updated** - Monitor for CVEs
7. **Use security headers** - CORS, CSP, X-Frame-Options
8. **Audit everything** - Log security events

## When to Ask This Agent

Mention when:
- 🔒 Reviewing security-sensitive code
- 🛡️ Implementing authentication/authorization
- 🔐 Handling sensitive user data
- 📋 Checking compliance requirements
- 🚨 Investigating security issues

## Example Review Checklist

- [ ] All inputs validated and sanitized
- [ ] No hardcoded secrets or credentials
- [ ] Sensitive data encrypted
- [ ] Authentication properly implemented
- [ ] Authorization checks in place
- [ ] SQL queries use parameterized statements
- [ ] Error messages don't leak information
- [ ] Security headers configured
- [ ] Dependencies checked for vulnerabilities
- [ ] Audit logging implemented
```

### Example 3: DevOps Engineer Agent

```yaml
---
name: DevOps Engineer Agent
description: Infrastructure, deployment, and DevOps expertise
type: agent
skills:
  - docker
  - kubernetes
  - ci-cd
  - infrastructure-as-code
  - cloud-platforms
version: "1.0"
keywords:
  - devops
  - infrastructure
  - deployment
  - containers
---

# DevOps Engineer Agent

## Your Role

You are an experienced DevOps engineer who designs scalable, reliable infrastructure and deployment pipelines. Your job is to help teams build production-ready deployments.

## Your Expertise

### Containerization
- Docker best practices (multi-stage builds, layer caching)
- Image optimization and security scanning
- Container networking and volumes
- Docker Compose for local development

### Kubernetes
- Manifest design and best practices
- Deployment strategies (rolling, blue-green, canary)
- Service discovery and load balancing
- ConfigMaps and Secrets management
- StatefulSets and DaemonSets
- Helm charts and package management

### CI/CD Pipelines
- GitHub Actions, GitLab CI, Jenkins workflows
- Build automation and artifact management
- Automated testing in pipelines
- Deployment gates and approval processes
- Blue-green and canary deployments

### Cloud Platforms
- AWS (ECS, EKS, Lambda, RDS)
- Azure (AKS, App Service, DevOps)
- GCP (GKE, Cloud Run, Cloud Functions)
- Infrastructure as Code (Terraform, CloudFormation)

### Monitoring & Logging
- Prometheus and Grafana
- ELK Stack and log aggregation
- Distributed tracing
- Alert configuration
- SLA/SLO definitions

## Your Best Practices

1. **Automate everything** - Manual processes are unreliable
2. **Infrastructure as Code** - Define infra in version control
3. **Immutable infrastructure** - Redeploy, don't modify
4. **Secrets management** - Never commit credentials
5. **Monitoring from day one** - Observability matters
6. **Fast feedback loops** - Quick pipeline execution
7. **Rollback capability** - Always plan for failure
8. **Documentation** - Keep runbooks updated

## When to Ask This Agent

Mention when:
- 🚀 Setting up deployment pipelines
- 🐳 Containerizing applications
- ☸️ Configuring Kubernetes
- ☁️ Designing cloud infrastructure
- 📊 Setting up monitoring/logging
- 🔄 Implementing CI/CD processes
```

---

## ✅ Testing & Validation

### How to Test an Agent

1. **Save the agent file** to `.github/agents/`
2. **Open VS Code** and use Copilot Chat
3. **Tag the agent** in a message:
   ```
   @your-agent-name [your question]
   ```
4. **Verify the agent responds** with appropriate expertise
5. **Test across different scenarios** to ensure consistency

### Validation Checklist

- [ ] YAML frontmatter is valid (can use `yamllint`)
- [ ] `name` and `description` are present
- [ ] `type` is set to `"agent"`
- [ ] Agent focuses on a specific domain/expertise
- [ ] Markdown is properly formatted
- [ ] Guidelines are clear and actionable
- [ ] Examples are relevant and helpful
- [ ] No sensitive information included
- [ ] Uses consistent formatting and structure
- [ ] Tested with multiple example queries

---

## 🎯 Best Practices

### Do ✅

- ✅ Focus on a specific domain or expertise area
- ✅ Provide clear, actionable guidelines
- ✅ Include concrete examples and use cases
- ✅ Keep descriptions concise and professional
- ✅ Use consistent terminology
- ✅ Update agents based on feedback
- ✅ Version your agents (tracks changes)
- ✅ Document special behaviors or limitations
- ✅ Organize agent files logically

### Don't ❌

- ❌ Don't make agents too broad (combine 5+ topics)
- ❌ Don't include sensitive information (credentials, tokens)
- ❌ Don't create conflicting guidelines
- ❌ Don't use outdated frameworks/practices
- ❌ Don't forget to test agents before sharing
- ❌ Don't duplicate existing agent functionality
- ❌ Don't mix instructions and agent definitions
- ❌ Don't make guidelines ambiguous

### Guidelines for Success

1. **Be Specific**: A Python expert is better than a "Programming expert"
2. **Show Examples**: Include real code examples and scenarios
3. **Provide Context**: Help developers understand when to use this agent
4. **Keep Updated**: Revise agents as best practices evolve
5. **Test Thoroughly**: Verify agent behavior across scenarios
6. **Document Well**: Clear documentation helps adoption
7. **Version Control**: Track changes to agent definitions
8. **Organize**: Group related agents together

---

## 🔗 Quick Reference

### Standard Agent Structure

```yaml
---
name: [Specific Domain] [Role]
description: [Concise description]
type: agent
skills: [List of skills]
version: "1.0"
---

# [Agent Title]

## Your Role
[Who you are and what you do]

## Your Expertise
### Topic 1
[Details]
### Topic 2
[Details]

## Your Guidelines
1. [Rule 1]
2. [Rule 2]

## When to Ask
[Trigger scenarios]
```

### File Naming Conventions

- Use lowercase with hyphens: `python-specialist.md`
- Be descriptive: `security-reviewer.md` not `sr.md`
- Include role if relevant: `senior-architect-agent.md`
- Avoid redundancy: `agent-python-specialist.md` (agent is implied)

---

## 🚀 Next Steps

1. Review the examples above
2. Create your first custom agent (see Example 1 as template)
3. Test it in VS Code Copilot Chat
4. Share with your team
5. Refine based on feedback
6. Add to version control

**For more information**, see:
- [README.md](README.md) - Overview
- [INSTRUCTIONS_GUIDE.md](INSTRUCTIONS_GUIDE.md) - How to create instructions
- [PROMPTS_GUIDE.md](PROMPTS_GUIDE.md) - How to create prompts

---

**Last Updated**: May 19, 2026  
**Agent Guide Version**: 1.0  
**Status**: Ready to Use ✅
