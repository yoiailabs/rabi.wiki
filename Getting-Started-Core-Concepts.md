# Core Concepts

This guide explains the essential concepts and terminology used in Phantom.

## Git Worktrees

### What is a Git Worktree?

A Git worktree is a feature that allows you to have multiple working directories attached to a single Git repository. Each worktree has its own working directory and can have a different branch checked out.

```
Main Repository (.git)
├── main worktree (default)
├── feature-a worktree
├── bugfix-b worktree
└── review-c worktree
```

### Benefits of Worktrees

1. **Parallel Development**: Work on multiple branches simultaneously
2. **Context Preservation**: No need to stash or commit WIP
3. **Fast Switching**: Instant context switches between tasks
4. **Isolation**: Changes in one worktree don't affect others
5. **Shared Repository**: All worktrees share the same Git history

## Phantom Concepts

### What is a Phantom?

A "phantom" is Phantom's user-friendly term for a Git worktree. It represents an isolated working directory where you can:

- Work on a specific feature or bug fix
- Review pull requests
- Test different versions
- Run multiple development servers

### Phantom Lifecycle

```mermaid
graph LR
    A[Create Phantom] --> B[Work in Phantom]
    B --> C[Commit Changes]
    C --> D[Push to Remote]
    D --> E[Delete Phantom]
    
    B --> F[Execute Commands]
    B --> G[Enter Shell]
    
    style A fill:#9f9,stroke:#333
    style E fill:#f99,stroke:#333
```

### Phantom Storage

By default, phantoms are stored in:
- **Default**: `.git/phantom/worktrees/<phantom-name>`
- **Custom**: Configurable via `phantom.config.json`

Example configuration:
```json
{
  "worktreesDirectory": "../phantom-worktrees"
}
```

This creates worktrees in a sibling directory to your repository.

## Command Concepts

### Create Command

Creates a new phantom (Git worktree):

```bash
phantom create <name> [branch]
```

- **name**: Unique identifier for the phantom
- **branch**: Optional branch to base the phantom on
  - If omitted, uses current branch
  - Can be local or remote branch

**Options**:
- `--shell` - Open shell in the new phantom immediately
- `--tmux-pane` - Open in a new tmux pane
- `--tmux-window` - Open in a new tmux window
- `--copy-file <file>` - Copy specific files to the new phantom

### Delete Command

Removes a phantom and its working directory:

```bash
phantom delete <name>
```

- Only removes the worktree, not the branch
- Cleans up disk space
- Cannot delete if there are uncommitted changes

**Options**:
- `--force` - Force deletion even with uncommitted changes

### List Command

Shows all phantoms in the current repository:

```bash
phantom list
```

Displays:
- Phantom name
- Associated branch
- File system path

### Exec Command

Executes a command inside a phantom:

```bash
phantom exec <name> <command>
```

- Runs in the phantom's working directory
- Inherits current environment
- Returns command exit code

### Shell Command

Opens an interactive shell in a phantom:

```bash
phantom shell <name>
```

- Changes to phantom directory
- Starts user's default shell
- Full interactive environment

**Options**:
- `--tmux-pane` - Open in a new tmux pane
- `--tmux-window` - Open in a new tmux window

### Where Command

Gets the file system path of a phantom:

```bash
phantom where <name>
```

- Returns absolute path
- Useful for scripting
- Can be used with other tools

### Attach Command

Attach to an existing branch by creating a new worktree:

```bash
phantom attach <name> <branch>
```

- **name**: Unique identifier for the phantom
- **branch**: Existing branch to attach to
- Useful for checking out remote branches

### GitHub Commands

Checkout GitHub PRs or issues:

```bash
# Checkout a pull request
phantom github checkout <pr-number>

# Checkout with custom name
phantom github checkout <pr-number> --name <custom-name>
```

- Automatically fetches PR branch
- Creates phantom with PR information
- For issues, creates from base branch

### MCP Command

Manage MCP server for AI assistants:

```bash
# Start MCP server
phantom mcp start

# Show MCP configuration
phantom mcp config
```

- Enables AI assistants to manage phantoms
- Compatible with Claude Desktop, Cursor, etc.

## Architecture Concepts

### Result Type Pattern

Phantom uses a functional error handling pattern:

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E }
```

Benefits:
- Explicit error handling
- Type-safe error propagation
- No unexpected exceptions
- Clear success/failure paths

### Monorepo Architecture

Phantom is organized as a monorepo with separate packages:

1. **@aku11i/phantom-cli**: User interface and commands
2. **@aku11i/phantom-core**: Business logic and configuration
3. **@aku11i/phantom-git**: Git operations
4. **@aku11i/phantom-github**: GitHub integration
5. **@aku11i/phantom-mcp**: MCP server for AI
6. **@aku11i/phantom-process**: Process management
7. **@aku11i/phantom-shared**: Common utilities

### Configuration System

Phantom supports project-specific configuration via `phantom.config.json`:

```json
{
  "worktreesDirectory": "../phantom-worktrees",
  "postCreate": {
    "copyFiles": [".env", ".env.local"],
    "commands": ["pnpm install", "pnpm build"]
  }
}
```

## Error Handling

### Error Types

1. **Validation Errors**: Invalid phantom names or arguments
2. **Git Errors**: Git operation failures
3. **System Errors**: File system or permission issues
4. **Process Errors**: Command execution failures

### Error Recovery

- Phantoms are stateless - can be recreated if needed
- Git operations are atomic
- Failed operations don't corrupt repository state

## Best Practices

### Naming Phantoms

Use descriptive, consistent names:

```bash
# Good phantom names
phantom create feature-user-auth
phantom create bugfix-memory-leak
phantom create review-pr-123
phantom create experiment-new-api

# Avoid generic names
phantom create test     # Too generic
phantom create temp     # Not descriptive
phantom create foo      # Meaningless
```

### Configuration Best Practices

1. **Project Setup**: Create `phantom.config.json` in repository root
2. **Environment Files**: Use `postCreate.copyFiles` for `.env` files
3. **Auto-setup**: Use `postCreate.commands` for dependency installation
4. **Custom Paths**: Use `worktreesDirectory` for specific locations

### Phantom Hygiene

1. **Regular Cleanup**: Delete phantoms when done
2. **Commit Often**: Don't leave uncommitted work
3. **Use Branches**: Create feature branches in phantoms
4. **Document Purpose**: Use clear naming

### Integration with Git Workflows

#### Feature Branch Workflow

```bash
# Create phantom for feature
phantom create feature-xyz

# Work in phantom
phantom shell feature-xyz
git checkout -b feature/xyz
# ... make changes ...
git commit -m "Add feature XYZ"
git push origin feature/xyz
exit

# Clean up after PR merge
phantom delete feature-xyz
```

#### Hotfix Workflow

```bash
# Create phantom from production
phantom create hotfix origin/production

# Fix and test
phantom exec hotfix "git checkout -b hotfix/1.2.1"
phantom exec hotfix "npm test"

# Deploy from phantom
phantom exec hotfix "npm run deploy"

# Clean up
phantom delete hotfix
```

## Advanced Concepts

### Parallel Execution

Run commands in multiple phantoms simultaneously:

```bash
# Background execution
phantom exec feat-a "npm test" &
phantom exec feat-b "npm test" &
wait

# Parallel builds
for p in $(phantom list | tail -n +2 | cut -f1); do
    phantom exec "$p" "npm run build" &
done
wait
```

### Scripting with Phantom

```bash
#!/bin/bash
# Script to test all phantoms

phantom list | tail -n +2 | while read name branch path; do
    echo "Testing phantom: $name"
    if phantom exec "$name" "npm test"; then
        echo "✓ $name passed"
    else
        echo "✗ $name failed"
    fi
done
```

### Environment Isolation

Each phantom is isolated:
- Separate node_modules
- Independent build artifacts
- Isolated Git index
- Separate branch state

This enables:
- Testing different dependency versions
- Running multiple dev servers
- Parallel CI/CD pipelines
- Safe experimentation

## Common Patterns

### Multi-Version Testing

```bash
# Test against multiple Node versions
phantom create test-node-20
phantom create test-node-22

phantom exec test-node-20 "nvm use 20 && npm test"
phantom exec test-node-22 "nvm use 22 && npm test"
```

### AI Agent Integration

```bash
# Start MCP server for AI assistants
phantom mcp start

# AI can now create/manage phantoms
# Example AI commands:
# - "Create a phantom for feature-xyz"
# - "List all phantoms"
# - "Delete phantom test-branch"
```

MCP integration allows AI assistants to:
- Create phantoms for different tasks
- Work in isolated environments
- Manage multiple work sessions
- Checkout GitHub PRs directly

### Review Workflow

```bash
# Review multiple PRs simultaneously
for pr in 123 124 125; do
    phantom create "review-pr-$pr" "origin/pr/$pr"
done

# Check each PR
phantom exec review-pr-123 "npm run lint"
phantom shell review-pr-124  # Interactive review
```

## Summary

Phantom v2.0 enhances Git worktree management with:

1. **Intuitive Commands**: Simple, memorable command structure
2. **Configuration Support**: Customizable via `phantom.config.json`
3. **GitHub Integration**: Direct PR/issue checkout
4. **AI Assistant Support**: MCP server for AI tools
5. **Monorepo Architecture**: Modular, maintainable codebase
6. **Automation**: Post-create hooks for setup
7. **tmux Integration**: Seamless terminal workflow

These features make Phantom a powerful tool for modern development workflows, especially when working with AI assistants or managing multiple parallel tasks.