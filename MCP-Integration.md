# MCP Integration

This guide explains how to use Phantom with AI assistants through the Model Context Protocol (MCP) integration.

## Table of Contents

- [Overview](#overview)
- [What is MCP?](#what-is-mcp)
- [Getting Started](#getting-started)
- [Available Tools](#available-tools)
- [Setup Instructions](#setup-instructions)
  - [Claude Desktop](#claude-desktop)
  - [Cursor](#cursor)
  - [Other MCP Clients](#other-mcp-clients)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

Phantom includes a built-in MCP server that allows AI assistants to create and manage Git worktrees autonomously. This enables powerful workflows where AI can work on multiple features or experiments in isolated environments.

## What is MCP?

Model Context Protocol (MCP) is an open standard that enables AI assistants to interact with external tools and systems. Through MCP, AI assistants can:

- Execute specific actions (tools)
- Access external data (resources)
- Receive updates (notifications)

Phantom implements MCP tools that allow AI assistants to manage worktrees just like a human developer would.

## Getting Started

### Quick Start

1. Start the MCP server:
   ```bash
   phantom mcp start
   ```

2. The server will display connection instructions for your AI assistant

3. Configure your AI assistant with the provided settings

4. The AI can now use commands like:
   - "Create a phantom for the new feature"
   - "List all current phantoms"
   - "Delete the test phantom"
   - "Checkout PR #123 as a phantom"

## Available Tools

The Phantom MCP server provides the following tools to AI assistants:

### phantom_create_worktree

Creates a new Git worktree (phantom).

**Parameters:**
- `name` (required): Name for the worktree
- `baseBranch` (optional): Base branch to create from

**Example AI Usage:**
> "Create a phantom named 'feature-auth' based on the main branch"

### phantom_list_worktrees

Lists all Git worktrees in the repository.

**Parameters:** None

**Example AI Usage:**
> "Show me all the current phantoms"

### phantom_delete_worktree

Deletes a Git worktree.

**Parameters:**
- `name` (required): Name of the worktree to delete
- `force` (optional): Force deletion even with uncommitted changes

**Example AI Usage:**
> "Delete the phantom named 'old-experiment'"

### phantom_github_checkout

Checkout a GitHub PR or issue as a new worktree.

**Parameters:**
- `number` (required): PR or issue number
- `base` (optional): Base branch for issues

**Example AI Usage:**
> "Checkout pull request #456 as a phantom"

## Setup Instructions

### Claude Desktop

1. Start the MCP server:
   ```bash
   phantom mcp start
   ```

2. Open Claude Desktop settings

3. Navigate to "Developer" → "Model Context Protocol"

4. Add a new MCP server with:
   ```json
   {
     "name": "phantom",
     "command": "phantom",
     "args": ["mcp", "start"],
     "cwd": "/path/to/your/repo"
   }
   ```

5. Restart Claude Desktop

6. Verify by asking Claude: "Can you list my phantoms?"

### Cursor

1. Get the MCP configuration:
   ```bash
   phantom mcp config
   ```

2. In Cursor, go to Settings → Features → MCP

3. Add the Phantom server configuration

4. Restart Cursor

5. The AI assistant can now manage phantoms

### Other MCP Clients

For other MCP-compatible clients:

1. Get the server startup command:
   ```bash
   phantom mcp start --stdio
   ```

2. Configure your client to run this command in your repository directory

3. The server communicates via stdin/stdout using the MCP protocol

## Usage Examples

### AI-Driven Feature Development

**Human**: "I need to implement user authentication. Create a phantom for this feature and set up the basic structure."

**AI Assistant**: "I'll create a phantom for the authentication feature and set up the basic structure."
```
[Uses phantom_create_worktree tool with name="feature-user-auth"]
```
"I've created a phantom named 'feature-user-auth'. Now I'll create the basic authentication structure..."

### Parallel Experimentation

**Human**: "I want to try three different approaches to optimize our database queries. Set up separate environments for each."

**AI Assistant**: "I'll create three separate phantoms for testing different optimization approaches."
```
[Uses phantom_create_worktree tool three times]
- phantom_create_worktree(name="optimize-indexed-queries")
- phantom_create_worktree(name="optimize-caching-layer")  
- phantom_create_worktree(name="optimize-query-batching")
```

### Code Review Workflow

**Human**: "Can you review PR #789 and test if the changes work correctly?"

**AI Assistant**: "I'll checkout PR #789 and review the changes."
```
[Uses phantom_github_checkout tool with number="789"]
```
"I've checked out PR #789 as a phantom. Let me analyze the changes and run tests..."

### Cleanup Workflow

**Human**: "List all phantoms and clean up any that are no longer needed."

**AI Assistant**: "I'll list all current phantoms and help you identify which ones to clean up."
```
[Uses phantom_list_worktrees tool]
```
"Here are the current phantoms:
- feature-user-auth (2 days old)
- bugfix-memory-leak (5 days old)
- experiment-old-api (2 weeks old)

The 'experiment-old-api' phantom seems old. Should I delete it?"

## Best Practices

### 1. Clear Naming Conventions

Encourage AI to use descriptive names:
- ✅ "Create a phantom named 'feature-payment-integration'"
- ❌ "Create a phantom named 'test'"

### 2. Regular Cleanup

Ask AI to periodically review and clean up phantoms:
> "List all phantoms and suggest which ones we should delete"

### 3. Isolated Experiments

Use phantoms for AI experiments:
> "Create a phantom to test a new algorithm approach without affecting the main branch"

### 4. Parallel Development

Leverage AI's ability to work in multiple phantoms:
> "Create phantoms for the three bugs in our issue tracker and start fixing them"

### 5. Configuration Awareness

Make sure AI knows about your phantom configuration:
> "Create a new phantom - remember to wait for the post-create commands to finish"

## Advanced Workflows

### Multi-Stage Development

```
Human: "Implement a new API endpoint with tests"

AI: [Creates phantom "feature-api-endpoint"]
    [Implements the endpoint]
    [Creates phantom "test-api-endpoint"]  
    [Writes comprehensive tests]
    [Suggests merging both phantoms]
```

### A/B Implementation Testing

```
Human: "Implement the search feature in two different ways so we can compare performance"

AI: [Creates phantom "search-elasticsearch"]
    [Implements using Elasticsearch]
    [Creates phantom "search-postgres-fts"]
    [Implements using PostgreSQL full-text search]
    [Provides performance comparison]
```

### Automated PR Reviews

```
Human: "Review all open PRs and test them locally"

AI: [Lists PRs from GitHub]
    [For each PR:
     - Creates phantom using phantom_github_checkout
     - Runs tests
     - Analyzes code changes
     - Provides feedback]
```

## Troubleshooting

### MCP Server Won't Start

1. Check you're in a Git repository:
   ```bash
   git status
   ```

2. Verify phantom is installed:
   ```bash
   phantom version
   ```

3. Check for port conflicts (if using HTTP mode)

### AI Can't Access Phantom Tools

1. Verify MCP server is running:
   ```bash
   phantom mcp start
   ```

2. Check AI assistant's MCP configuration

3. Restart the AI assistant application

4. Test with a simple command:
   > "Can you list phantoms using the phantom tools?"

### Commands Fail in AI

1. Check phantom permissions:
   ```bash
   ls -la .git/phantom/worktrees
   ```

2. Verify Git configuration:
   ```bash
   git worktree list
   ```

3. Check for uncommitted changes blocking operations

### Performance Issues

If MCP operations are slow:

1. Check `phantom.config.json` for heavy post-create commands
2. Consider using faster storage for worktrees
3. Limit concurrent phantom operations

## Security Considerations

### Safe Operations

The MCP integration only exposes safe phantom operations:
- ✅ Creating worktrees
- ✅ Listing worktrees  
- ✅ Deleting worktrees
- ✅ Checking out PRs

### Restricted Operations

The following are NOT exposed via MCP:
- ❌ Direct Git operations (commit, push, etc.)
- ❌ File system access outside worktrees
- ❌ Credential or secret access
- ❌ System command execution

### Best Practices

1. Only use MCP in trusted environments
2. Review AI-generated changes before committing
3. Use phantom's built-in safety features
4. Keep the MCP server updated

## Summary

Phantom's MCP integration enables powerful AI-assisted development workflows:

- **Autonomous Development**: AI can create and manage its own workspaces
- **Parallel Processing**: Work on multiple features simultaneously  
- **Safe Isolation**: Each phantom is isolated from others
- **GitHub Integration**: Direct PR and issue checkout
- **Standard Protocol**: Works with any MCP-compatible AI assistant

This integration transforms AI from a code generator into a true development partner that can manage complex, multi-branch workflows.