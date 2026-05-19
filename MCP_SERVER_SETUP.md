# 🌐 MCP Server Setup Guide

Complete guide to understanding, configuring, and extending Model Context Protocol (MCP) servers for AI-DLC.

## 📋 Table of Contents

- [What is MCP?](#what-is-mcp)
- [Current Setup](#current-setup)
- [MCP Configuration](#mcp-configuration)
- [Adding New MCP Servers](#adding-new-mcp-servers)
- [Server Examples](#server-examples)
- [Troubleshooting](#troubleshooting)

---

## 🎯 What is MCP?

**MCP (Model Context Protocol)** is an open protocol that allows AI models to interact with external tools, data sources, and services. It enables:

- ✅ Extended AI capabilities beyond base model
- ✅ Access to real-time data and tools
- ✅ Integration with external services
- ✅ Secure, controlled data access
- ✅ Standard interface across AI providers

### How MCP Works

```
┌─────────────────┐
│   AI Assistant  │
│  (GitHub        │
│   Copilot, etc) │
└────────┬────────┘
         │
    MCP Client
         │
    ┌────▼──────────────────────────────────┐
    │    MCP Configuration (.vscode/mcp.json)│
    └────┬──────────────────────────────────┘
         │
    ┌────▼─────────────────────────────────────┐
    │      MCP Servers Registry                │
    ├──────────────────────────────────────────┤
    │ • Fetch Server    (HTTP Requests)        │
    │ • Memory Server   (Context Persistence)  │
    │ • Playwright      (Browser Automation)   │
    │ • AWS MCP         (AWS Services)         │
    │ • GitHub MCP      (GitHub API)           │
    │ • Custom Servers  (Your integrations)    │
    └──────────────────────────────────────────┘
         │
    ┌────▼──────────────────────────────────────┐
    │    External Services & Data Sources       │
    ├───────────────────────────────────────────┤
    │ • Web Content (via fetch)                 │
    │ • AWS Resources (via AWS API)             │
    │ • GitHub Repos (via GitHub API)           │
    │ • Databases (via custom server)           │
    │ • Your own APIs                           │
    └──────────────────────────────────────────┘
```

### Benefits for AI-DLC Workflows

- **Fetch Server**: Pull documentation, research requirements
- **Memory Server**: Persist decisions, maintain context across sessions
- **AWS MCP**: Direct AWS service integration for cloud deployments
- **GitHub MCP**: Directly access repositories and pull requests
- **Playwright**: Automate browser tasks, test web interfaces
- **Custom Servers**: Integrate with your specific tools and services

---

## 📁 Current Setup

### Configuration File Location

```
.vscode/mcp.json
```

This file defines all available MCP servers and their configurations.

### Currently Enabled Servers

| Server | Type | Purpose | Status |
|--------|------|---------|--------|
| **fetch** | uvx command | HTTP requests, web content retrieval | ✅ Active |
| **memory** | npm package | Knowledge graph, context persistence | ✅ Active |
| **playwright** | npm package | Browser automation, web testing | ✅ Active |
| **think-mcp** | uvx command | Reasoning, complex problem solving | ✅ Active |
| **time** | uvx command | Timezone conversion, time utilities | ✅ Active |
| **aws-mcp** | uvx command | AWS service integration | ✅ Active |
| **github** | HTTP endpoint | GitHub API access | ✅ Active |

### Configuration Overview

```json
{
  "servers": {
    "server-name": {
      "type": "stdio|sse|http",
      "command": "uvx|npx|python|custom",
      "args": ["arg1", "arg2"],
      "env": {"VAR": "value"},
      "timeout": 60000,
      "autoApprove": ["capability1", "capability2"]
    }
  }
}
```

---

## ⚙️ MCP Configuration

### Configuration File (.vscode/mcp.json)

Your current configuration includes:

```json
{
  "servers": {
    "fetch": {
      "args": ["mcp-server-fetch"],
      "command": "uvx",
      "disabled": false,
      "timeout": 60000,
      "autoApprove": ["fetch"]
    },
    "memory": {
      "args": ["-y", "@modelcontextprotocol/server-memory"],
      "command": "npx"
    },
    "playwright": {
      "args": ["@playwright/mcp@latest"],
      "command": "npx",
      "autoApprove": ["browser_navigate"]
    },
    "think-mcp": {
      "args": ["think-mcp"],
      "command": "uvx",
      "enabled": true,
      "autoApprove": ["think"]
    },
    "time": {
      "args": ["mcp-server-time"],
      "command": "uvx"
    },
    "aws-mcp": {
      "command": "uvx",
      "timeout": 100000,
      "transport": "stdio",
      "env": {
        "AWS_PROFILE": "ai-innovation-lab-admin"
      },
      "args": [
        "mcp-proxy-for-aws@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata",
        "AWS_REGION=us-west-2"
      ],
      "autoApprove": [
        "aws___suggest_aws_commands",
        "aws___call_aws"
      ]
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      },
      "autoApprove": [
        "pull_request_read",
        "add_reply_to_pull_request_comment",
        "get_me",
        "list_pull_requests",
        "get_file_contents"
      ]
    }
  }
}
```

### Configuration Field Reference

#### Server Type and Transport

```json
"server-name": {
  "type": "stdio|sse|http",    // Communication protocol
  "command": "uvx|npx|python", // How to run the server
  "transport": "stdio|sse"      // Protocol type (stdio or streaming)
}
```

**Types:**
- `stdio`: Standard input/output, good for local commands
- `sse`: Server-Sent Events, good for long-lived connections
- `http`: Direct HTTP endpoint, good for cloud services

#### Command Execution

```json
{
  "command": "uvx",              // Tool to run with: uvx (Python), npx (Node), python, custom
  "args": ["package@version"],   // Arguments to pass
  "enabled": true|false,         // Enable/disable server
  "timeout": 60000               // Timeout in milliseconds
}
```

**Command Runners:**
- `uvx` - Python package runner (installs and runs)
- `npx` - Node package runner (installs and runs)
- `python` - Direct Python executable
- `custom` - Your own command

#### Environment Variables

```json
{
  "env": {
    "AWS_PROFILE": "my-profile",
    "DATABASE_URL": "${DATABASE_URL}",  // Reference from system env
    "API_KEY": "sk_live_xxxxx"
  }
}
```

**Best Practices:**
- Use `${VAR_NAME}` to reference system environment variables
- Never hardcode secrets (use environment variables)
- Document required variables

#### Auto-Approval

```json
{
  "autoApprove": [
    "capability_name",
    "aws___call_aws"
  ]
}
```

Allows certain operations to proceed without user approval for faster workflow.

---

## 🚀 Adding New MCP Servers

### Scenario 1: Add a New Public MCP Server

**Example: Database Query Server**

```json
{
  "servers": {
    "database": {
      "command": "npx",
      "args": ["@mcp/database-server@latest"],
      "timeout": 30000,
      "env": {
        "DATABASE_URL": "${DATABASE_URL}",
        "DATABASE_USER": "${DB_USER}",
        "DATABASE_PASSWORD": "${DB_PASSWORD}"
      },
      "autoApprove": [
        "execute_query",
        "get_schema",
        "list_tables"
      ]
    }
  }
}
```

### Scenario 2: Add a Local Custom MCP Server

**Template: Your Custom Service**

```json
{
  "servers": {
    "my-custom-service": {
      "command": "python",
      "args": ["./server/my_mcp_server.py"],
      "timeout": 10000,
      "transport": "stdio",
      "env": {
        "LOG_LEVEL": "DEBUG",
        "CONFIG_PATH": "./config"
      }
    }
  }
}
```

### Scenario 3: Add a Remote HTTP Server

**Example: External API Service**

```json
{
  "servers": {
    "external-api": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${API_TOKEN}",
        "X-Custom-Header": "value"
      },
      "timeout": 15000,
      "autoApprove": [
        "list_resources",
        "call_tool"
      ]
    }
  }
}
```

### Step-by-Step: Add a New Server

1. **Find the Server Package**
   ```bash
   # Search for MCP servers at https://smithery.ai
   # or your custom server repository
   ```

2. **Add to mcp.json**
   ```json
   {
     "servers": {
       "new-server": {
         "command": "uvx|npx|python|custom",
         "args": ["package-name"],
         "timeout": 60000,
         "autoApprove": ["capability"]
       }
     }
   }
   ```

3. **Configure Environment Variables (if needed)**
   ```json
   {
     "env": {
       "CONFIG_VAR": "${SYSTEM_ENV_VAR}"
     }
   }
   ```

4. **Test the Connection**
   - Restart VS Code or run: `Command Palette > MCP: Restart`
   - Try using the new server in Copilot Chat

5. **Document Usage**
   - Add docs about what the server provides
   - Document any required configuration

---

## 🎓 Server Examples

### Example 1: Fetch Server (Already Configured)

**Purpose**: HTTP requests and content retrieval

**What it provides:**
- Fetch web content
- Make HTTP requests
- Parse HTML/JSON responses

**Usage in workflow:**
```
@workspace
I need to understand what Pydantic v2 offers. Can you fetch the documentation?
```

**MCP Configuration:**
```json
{
  "fetch": {
    "args": ["mcp-server-fetch"],
    "command": "uvx",
    "disabled": false,
    "timeout": 60000,
    "autoApprove": ["fetch"]
  }
}
```

### Example 2: Memory Server (Context Persistence)

**Purpose**: Maintain context across conversations

**What it provides:**
- Knowledge graph storage
- Persistent notes
- Context maintenance
- Relationship tracking

**Usage in workflow:**
```
@workspace
Remember: This project uses FastAPI with async/await patterns.
Store this in memory for future reference.
```

**Configuration (Already in Place):**
```json
{
  "memory": {
    "args": ["-y", "@modelcontextprotocol/server-memory"],
    "command": "npx"
  }
}
```

### Example 3: AWS MCP Server

**Purpose**: Direct AWS service integration

**What it provides:**
- List AWS resources
- Execute AWS CLI commands
- Integrate with Lambda, S3, RDS, etc.
- Deploy infrastructure

**Setup Required:**
1. Configure AWS profile in environment
2. Set region and credentials
3. Grant appropriate IAM permissions

**Configuration (Already in Place):**
```json
{
  "aws-mcp": {
    "command": "uvx",
    "timeout": 100000,
    "transport": "stdio",
    "env": {
      "AWS_PROFILE": "ai-innovation-lab-admin"
    },
    "args": [
      "mcp-proxy-for-aws@latest",
      "https://aws-mcp.us-east-1.api.aws/mcp",
      "--metadata",
      "AWS_REGION=us-west-2"
    ],
    "autoApprove": [
      "aws___suggest_aws_commands",
      "aws___call_aws"
    ]
  }
}
```

**Usage Example:**
```
@workspace
Deploy this FastAPI app to AWS Lambda and set up an API Gateway endpoint.
What AWS resources do we have available?
```

### Example 4: Custom Database Server

**Template for Creating Your Own**

**Step 1: Create Python MCP Server**
```python
# server/db_mcp_server.py
from mcp.server import Server
from mcp.types import Tool

app = Server("database-server")

@app.call_tool()
async def query_database(tool_name: str, **kwargs):
    if tool_name == "execute_query":
        sql = kwargs.get("sql")
        # Execute query
        result = execute_sql(sql)
        return result
    elif tool_name == "get_schema":
        # Return database schema
        return get_db_schema()
    
if __name__ == "__main__":
    app.run()
```

**Step 2: Add to mcp.json**
```json
{
  "custom-db": {
    "command": "python",
    "args": ["./server/db_mcp_server.py"],
    "env": {
      "DATABASE_URL": "${DATABASE_URL}"
    },
    "autoApprove": ["execute_query", "get_schema"]
  }
}
```

**Step 3: Use in Workflow**
```
@workspace Get the schema for the users table
```

### Example 5: GitHub MCP Server

**Purpose**: GitHub API integration

**What it provides:**
- Read repository content
- Access pull requests
- List issues
- Retrieve file contents

**Configuration (Already in Place):**
```json
{
  "github": {
    "type": "http",
    "url": "https://api.githubcopilot.com/mcp/",
    "headers": {
      "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
    },
    "autoApprove": [
      "pull_request_read",
      "add_reply_to_pull_request_comment",
      "get_me",
      "list_pull_requests",
      "get_file_contents"
    ]
  }
}
```

**Setup Required:**
1. Generate GitHub Personal Access Token
2. Set `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable
3. Grant appropriate scopes (repo, pull requests)

**Usage Example:**
```
@workspace
List open pull requests and summarize the pending changes
```

---

## 🔧 Troubleshooting

### Common Issues

#### Issue 1: MCP Server Not Starting

**Symptoms**: Server appears in config but isn't available

**Solutions**:
1. Check if command runner is installed
   ```bash
   which uvx  # For Python
   which npx  # For Node
   ```

2. Verify configuration syntax (JSON/formatting)
   ```bash
   python -m json.tool .vscode/mcp.json
   ```

3. Check environment variables
   ```bash
   echo $DATABASE_URL
   echo $AWS_PROFILE
   ```

4. Increase timeout if server is slow
   ```json
   "timeout": 120000  // Increase to 2 minutes
   ```

#### Issue 2: Permission Denied

**Symptoms**: "Permission denied" or "unauthorized" errors

**Solutions**:
1. Check credentials/tokens
   ```bash
   echo $GITHUB_PERSONAL_ACCESS_TOKEN
   export AWS_PROFILE=your-profile
   ```

2. Verify IAM permissions (for AWS)
   - Check AWS profile has required permissions
   - Review IAM policies

3. Check file permissions (for local servers)
   ```bash
   chmod +x ./server/my_mcp_server.py
   ```

#### Issue 3: Server Timeout

**Symptoms**: Operations fail with "timeout" error

**Solutions**:
1. Increase timeout value
   ```json
   "timeout": 120000  // Increase from default
   ```

2. Optimize server performance
   - Check server logs
   - Look for slow operations
   - Add caching

3. Check network connectivity
   - Verify internet connection
   - Check firewall settings

#### Issue 4: Environment Variables Not Working

**Symptoms**: Variables like `${DATABASE_URL}` not substituted

**Solutions**:
1. Set environment variables in terminal
   ```bash
   export DATABASE_URL="postgresql://..."
   export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_..."
   ```

2. Restart VS Code
   - Close all instances
   - Reopen to pick up new environment

3. Verify variable format
   ```json
   "env": {
     "VAR": "${EXTERNAL_VAR}",  // Reference system env
     "LITERAL": "value"         // Literal value
   }
   ```

### Debug Mode

Enable debug logging:

```json
{
  "servers": {
    "my-server": {
      "env": {
        "DEBUG": "true",
        "LOG_LEVEL": "DEBUG"
      }
    }
  }
}
```

Check VS Code logs:
```
View > Output > MCP Server Logs
```

---

## 📚 Server Registry

### Public MCP Servers

Visit **[Smithery.ai](https://smithery.ai)** for:
- Curated list of public servers
- Installation instructions
- Usage examples
- Community servers

### Popular MCP Servers

- `@modelcontextprotocol/server-memory` - Context persistence
- `@playwright/mcp` - Browser automation
- `mcp-server-fetch` - HTTP requests
- `mcp-server-time` - Time utilities
- `mcp-proxy-for-aws` - AWS integration
- `@mcp/database-server` - Database queries
- `@mcp/slack-mcp-server` - Slack integration
- `@mcp/github-server` - GitHub integration

### Creating Your Own Server

**Resources:**
- [MCP Documentation](https://modelcontextprotocol.io)
- [Smithery Platform](https://smithery.ai)
- [MCP SDK (Python/JavaScript)](https://github.com/modelcontextprotocol)

**Recommended Framework:**
- Python: Use `mcp-python-sdk`
- JavaScript: Use `@modelcontextprotocol/sdk`

---

## 📊 Best Practices

### Configuration Best Practices

✅ **Do:**
- Use environment variables for sensitive data
- Set appropriate timeouts for your use case
- Enable auto-approval only for safe operations
- Document custom servers with examples
- Version your MCP configuration
- Test before deploying

❌ **Don't:**
- Hardcode secrets in mcp.json
- Set timeouts too aggressive
- Auto-approve dangerous operations
- Leave debugging enabled in production
- Mix multiple versions of same server
- Ignore errors and warnings

### Security Best Practices

1. **Credentials Management**
   ```bash
   # Use environment variables
   export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_..."
   export DATABASE_URL="postgresql://..."
   ```

2. **Access Control**
   - Limit auto-approve to safe operations
   - Use IAM roles for AWS access
   - Restrict API scopes (GitHub tokens)

3. **Audit Logging**
   - Enable server logging
   - Monitor MCP usage
   - Track executed operations

4. **Updates**
   - Keep servers updated
   - Subscribe to security notices
   - Test updates before deploying

---

## 🚀 Next Steps

1. **Review Current Setup**
   - Understand configured servers
   - Test each one in VS Code

2. **Customize Configuration**
   - Adjust timeouts as needed
   - Add environment variables
   - Enable/disable servers

3. **Add New Servers**
   - Identify needed integrations
   - Find appropriate server
   - Configure and test

4. **Create Custom Servers**
   - Identify use case
   - Build MCP server
   - Add to configuration

5. **Document Usage**
   - Create team guidelines
   - Document available tools
   - Share best practices

---

## 📞 Support & Resources

### Documentation
- [MCP Official Documentation](https://modelcontextprotocol.io)
- [Smithery Server Registry](https://smithery.ai)
- [VS Code MCP Support](https://github.com/microsoft/vscode-copilot)

### Debugging
- VS Code Output panel: View > Output > MCP Server Logs
- Enable DEBUG mode in server config
- Check environment variables: `env | grep VAR`

### Community
- MCP GitHub Discussions
- VS Code Copilot community forums
- Stack Overflow (tag: `model-context-protocol`)

---

**Last Updated**: May 19, 2026  
**MCP Setup Guide Version**: 1.0  
**Status**: Production Ready ✅
