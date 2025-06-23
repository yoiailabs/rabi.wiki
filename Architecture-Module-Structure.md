# Module Structure

This document details Phantom's code organization, module dependencies, and architectural boundaries.

## Directory Structure Overview

Phantom is organized as a monorepo using pnpm workspaces. This provides better modularity and separation of concerns.

```
phantom/
├── packages/              # Monorepo packages
│   ├── cli/              # Main CLI package (@aku11i/phantom-cli)
│   │   ├── src/
│   │   │   ├── bin/      # Entry points
│   │   │   ├── handlers/ # Command implementations
│   │   │   └── help/     # Command help texts
│   │   └── package.json
│   ├── core/             # Core business logic (@aku11i/phantom-core)
│   │   ├── src/
│   │   │   ├── worktree/ # Worktree operations
│   │   │   ├── config/   # Configuration management
│   │   │   └── types/    # Core type definitions
│   │   └── package.json
│   ├── git/              # Git operations (@aku11i/phantom-git)
│   │   ├── src/
│   │   │   ├── executor.ts
│   │   │   └── libs/     # Git command wrappers
│   │   └── package.json
│   ├── github/           # GitHub integration (@aku11i/phantom-github)
│   │   ├── src/
│   │   │   └── client.ts # GitHub API client
│   │   └── package.json
│   ├── mcp/              # MCP server (@aku11i/phantom-mcp)
│   │   ├── src/
│   │   │   ├── server.ts # MCP server implementation
│   │   │   └── tools/    # MCP tools
│   │   └── package.json
│   ├── process/          # Process management (@aku11i/phantom-process)
│   │   └── src/
│   └── shared/           # Shared utilities (@aku11i/phantom-shared)
│       └── src/
├── docs/                  # Documentation
├── .github/
│   └── wiki/             # GitHub Wiki content
├── package.json          # Root package.json
├── pnpm-workspace.yaml   # pnpm workspace configuration
└── phantom.config.json   # Example configuration
```

## Module Dependency Graph

```mermaid
graph TB
    subgraph "CLI Package"
        cli["@aku11i/phantom-cli"]
        handlers[handlers/*]
        help[help/*]
    end
    
    subgraph "Core Packages"
        core["@aku11i/phantom-core"]
        git["@aku11i/phantom-git"]
        process["@aku11i/phantom-process"]
        shared["@aku11i/phantom-shared"]
    end
    
    subgraph "Integration Packages"
        github["@aku11i/phantom-github"]
        mcp["@aku11i/phantom-mcp"]
    end
    
    cli --> core
    cli --> git
    cli --> process
    cli --> shared
    cli --> github
    cli --> mcp
    
    core --> git
    core --> shared
    
    github --> core
    github --> git
    github --> process
    github --> shared
    
    mcp --> core
    mcp --> git
    mcp --> github
    mcp --> process
    mcp --> shared
    
    git --> shared
    process --> shared
    
    classDef entry fill:#f9f,stroke:#333,stroke-width:2px
    classDef domain fill:#ff9,stroke:#333,stroke-width:2px
    classDef infra fill:#9f9,stroke:#333,stroke-width:2px
    classDef integration fill:#9ff,stroke:#333,stroke-width:2px
    
    class cli entry
    class core,shared domain
    class git,process infra
    class github,mcp integration
```

## Layer Architecture

### 1. CLI Package (`packages/cli/`)

**Purpose**: Command-line interface and user interaction

**Key Components**:
- `src/bin/phantom.ts` - Main CLI entry point
- `src/handlers/` - Command implementations
- `src/help/` - Command help texts

**Responsibilities**:
- Parse command-line arguments
- Route to appropriate handlers
- Format output for users
- Handle shell completions

**Dependencies**:
- All other phantom packages
- Zero runtime dependencies

### 2. Core Package (`packages/core/`)

**Purpose**: Business logic and domain operations

**Key Components**:
- `src/worktree/` - Worktree lifecycle management
- `src/config/` - Configuration management
- `src/types/` - Core type definitions

**Responsibilities**:
- Implement core phantom operations
- Manage configuration (phantom.config.json)
- Define domain types and interfaces
- Validate business rules

**Key Types**:
```typescript
interface WorktreeInfo {
  name: string;
  path: string;
  branch: string;
  isMain: boolean;
}

interface PhantomConfig {
  worktreesDirectory?: string;
  postCreate?: {
    copyFiles?: string[];
    commands?: string[];
  };
}
```

### 3. Git Package (`packages/git/`)

**Purpose**: Git command execution and abstractions

**Key Components**:
- `src/executor.ts` - Main Git command executor
- `src/libs/` - Individual Git operation wrappers
  - `add-worktree.ts`
  - `attach-worktree.ts`
  - `branch-exists.ts`
  - `get-current-branch.ts`
  - `get-git-root.ts`
  - `list-worktrees.ts`
  - `remove-worktree.ts`

**Git Executor**:
```typescript
class GitExecutor {
  execute(args: string[]): Result<string>;
  executeJson<T>(args: string[]): Result<T>;
}
```

**Responsibilities**:
- Execute Git commands safely
- Parse Git output
- Handle Git errors
- Provide type-safe Git operations

### 4. GitHub Package (`packages/github/`)

**Purpose**: GitHub API integration

**Key Components**:
- `src/client.ts` - GitHub API client using Octokit
- `src/checkout.ts` - PR/Issue checkout logic

**Features**:
- Checkout PRs and issues as worktrees
- Fetch PR information
- Handle GitHub authentication

**Dependencies**:
- `@octokit/rest` - GitHub API client
- Uses core and git packages

### 5. MCP Package (`packages/mcp/`)

**Purpose**: Model Context Protocol server for AI assistants

**Key Components**:
- `src/server.ts` - MCP server implementation
- `src/tools/` - MCP tool definitions
  - `phantom_create_worktree`
  - `phantom_list_worktrees`
  - `phantom_delete_worktree`
  - `phantom_github_checkout`

**Features**:
- Expose phantom operations to AI assistants
- Type-safe tool definitions using Zod
- Integration with Claude, Cursor, and other MCP clients

**Dependencies**:
- `@modelcontextprotocol/sdk` - MCP SDK
- `zod` - Schema validation

### 6. Process Package (`packages/process/`)

**Purpose**: Process execution and management

**Key Components**:
- `src/spawn.ts` - Core process spawning
- `src/exec.ts` - Command execution
- `src/shell.ts` - Interactive shells

**Key Types**:
```typescript
interface SpawnOptions {
  cwd?: string;
  env?: Record<string, string>;
  stdio?: StdioOptions;
}
```

**Responsibilities**:
- Safe process spawning
- I/O stream management
- Signal handling
- tmux integration

### 7. Shared Package (`packages/shared/`)

**Purpose**: Common utilities and types

**Key Components**:
- `src/result.ts` - Result type implementation
- `src/paths.ts` - Path utilities
- `src/version.ts` - Version information

**Result Type**:
```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E }

namespace Result {
  function ok<T>(value: T): Result<T>;
  function error<E>(error: E): Result<never, E>;
}
```

**Path Management**:
- Default: `.git/phantom/worktrees/`
- Configurable via `phantom.config.json`

## Package Architecture Principles

### Package Design

1. **Single Responsibility**: Each package has one clear purpose
2. **Minimal Dependencies**: Packages depend only on what they need
3. **Zero Runtime Dependencies**: Individual packages maintain zero runtime deps where possible
4. **Clear Interfaces**: Well-defined public APIs between packages
5. **Type Safety**: Strong typing across package boundaries

### Package Layers

1. **Entry Layer**: CLI package - user interface
2. **Domain Layer**: Core package - business logic
3. **Infrastructure Layer**: Git, Process packages - system interactions
4. **Integration Layer**: GitHub, MCP packages - external services
5. **Utility Layer**: Shared package - common utilities

## Module Communication Patterns

### 1. Command Flow

```mermaid
sequenceDiagram
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    CLI->>Handler: Command + Args
    Handler->>Core: Business Operation
    Core->>Git: Git Command
    Git-->>Core: Result<Data>
    Core-->>Handler: Result<DomainObject>
    Handler->>CLI: Format Output
```

### 2. Error Flow

```mermaid
graph LR
    A[Git Error] --> B[Result.error]
    B --> C[Core Layer]
    C --> D[Domain Error]
    D --> E[Handler]
    E --> F[User Message]
    
    style A fill:#f99
    style F fill:#9f9
```

### 3. Data Transformation

Each layer transforms data appropriately:

1. **Git Layer**: Raw strings → Parsed data
2. **Core Layer**: Parsed data → Domain objects
3. **CLI Layer**: Domain objects → User output

## Package Boundaries and Rules

### 1. Dependency Rules

- **Acyclic Dependencies**: No circular dependencies between packages
- **Layer Respect**: Higher layers depend on lower layers only
- **Interface Segregation**: Packages expose minimal, focused APIs
- **Workspace Protocol**: Use `workspace:*` for internal dependencies

### 2. Package Interfaces

Each package has a clear entry point:

```typescript
// packages/core/src/index.ts
export { createWorktree, deleteWorktree, listWorktrees } from "./worktree/index.js";
export { loadConfig, type PhantomConfig } from "./config/index.js";
export type { WorktreeInfo } from "./types/index.js";

// packages/git/src/index.ts
export { GitExecutor } from "./executor.js";
export * from "./libs/index.js";
```

### 3. Type Boundaries

- Core types in `@aku11i/phantom-core`
- Git types in `@aku11i/phantom-git`
- Shared utilities in `@aku11i/phantom-shared`
- Package-specific types stay internal

## Testing Structure

Each package has its own test suite:

```
packages/
├── core/
│   ├── src/
│   │   ├── worktree/
│   │   │   ├── create.ts
│   │   │   └── create.test.ts
│   │   └── config/
│   │       ├── loader.ts
│   │       └── loader.test.ts
│   └── package.json         # "test" script
├── git/
│   ├── src/
│   │   ├── executor.test.ts
│   │   └── libs/*.test.ts
│   └── package.json
```

**Test Commands**:
```bash
# Test all packages
pnpm test

# Test specific package
pnpm --filter @aku11i/phantom-core test

# Test with coverage
pnpm test -- --coverage
```

## Package Responsibilities

### Clear Separation

| Package | Responsible For | Not Responsible For |
|---------|----------------|-------------------|
| @aku11i/phantom-cli | User interface, command routing | Business logic, Git operations |
| @aku11i/phantom-core | Business logic, configuration | Direct Git execution, I/O |
| @aku11i/phantom-git | Git command execution | Business rules, user interaction |
| @aku11i/phantom-github | GitHub API integration | Core phantom operations |
| @aku11i/phantom-mcp | MCP server, AI tools | Direct command execution |
| @aku11i/phantom-process | Process management | Business logic |
| @aku11i/phantom-shared | Common utilities | Feature implementation |

### Package Responsibility Examples

**Good - Clear Package Boundaries**:
```typescript
// @aku11i/phantom-core - Pure business logic
export function createWorktree(
  name: string,
  branch?: string,
  config?: PhantomConfig
): Result<WorktreeInfo>

// @aku11i/phantom-cli - UI concerns only
function handleCreateCommand(args: string[]) {
  const result = createWorktree(args[0], args[1]);
  if (!result.ok) {
    console.error(formatError(result.error));
  }
}
```

**Bad - Mixed Concerns**:
```typescript
// Don't put UI in core packages
export function createWorktreeWithOutput(
  name: string,
  showProgress: boolean  // UI concern in core!
): Result<WorktreeInfo>
```

## Import Guidelines

### 1. Import Order

```typescript
// 1. Node.js built-ins
import { spawn } from "node:child_process";
import { existsSync } from "node:fs";

// 2. External dependencies
import { Octokit } from "@octokit/rest";
import { z } from "zod";

// 3. Internal packages
import { Result } from "@aku11i/phantom-shared";
import { GitExecutor } from "@aku11i/phantom-git";

// 4. Local imports
import { validateWorktreeName } from "./validate.js";
```

### 2. Package Exports

Each package has an explicit index.ts:
```typescript
// packages/core/src/index.ts
export * from "./worktree/index.js";
export * from "./config/index.js";
export type * from "./types/index.js";
```

### 3. File Extensions

Always include `.js` extension for local imports:
```typescript
// Correct - ESM requires extensions
import { createWorktree } from "./create.js";

// Correct - Package imports don't need extensions
import { Result } from "@aku11i/phantom-shared";
```

## Future Package Considerations

### Potential New Packages

1. **@aku11i/phantom-plugins**
   - Plugin system for extensions
   - Hook management
   - Dynamic loading

2. **@aku11i/phantom-telemetry**
   - Usage analytics
   - Performance metrics
   - Error tracking

3. **@aku11i/phantom-ui**
   - Terminal UI components
   - Interactive prompts
   - Progress indicators

### Package Creation Guidelines

When creating new packages:

1. **Justify the Package**: Clear, distinct responsibility
2. **Minimal Dependencies**: Only what's necessary
3. **Clear API**: Well-defined exports
4. **Full Testing**: Comprehensive test suite
5. **Documentation**: README and API docs
6. **Zero Runtime Deps**: Maintain the principle

## Summary

Phantom's monorepo architecture provides:

1. **Modularity**: Separate packages for distinct concerns
2. **Clear Boundaries**: Well-defined package interfaces
3. **Maintainability**: Easy to understand and modify
4. **Testability**: Package-level testing isolation
5. **Scalability**: New packages integrate naturally
6. **Type Safety**: Strong typing across package boundaries
7. **Zero Dependencies**: Maintains lightweight runtime

The monorepo structure with pnpm workspaces ensures:
- Fast installations with shared dependencies
- Easy cross-package development
- Consistent tooling and standards
- Independent package versioning (when needed)
- Clear separation of concerns