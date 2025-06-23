# Technology Stack

This document details the languages, frameworks, tools, and technologies used in Phantom.

## Core Technologies

### Language & Runtime

#### TypeScript

- **Version**: 5.8.3
- **Target**: ES2023
- **Module System**: ES Modules (ESM)
- **Type Checking**: Strict mode enabled
- **Experimental Features**: Native TypeScript execution via `--experimental-strip-types`

Key TypeScript features used:
- Strict null checks
- Type inference
- Union types for Result pattern
- Module augmentation for testing
- Zod integration for runtime validation

#### Node.js

Source: [package.json#L36](https://github.com/aku11i/phantom/blob/main/package.json#L36)

- **Minimum Version**: v22.0.0
- **Features Used**:
  - Native ES modules
  - Built-in test runner
  - Native module mocking
  - Child process management

### Minimal Runtime Dependencies

Phantom maintains minimal runtime dependencies:

**Core Packages**: Zero runtime dependencies
- `@aku11i/phantom-cli` - Zero deps
- `@aku11i/phantom-core` - Zero deps
- `@aku11i/phantom-git` - Zero deps
- `@aku11i/phantom-process` - Zero deps
- `@aku11i/phantom-shared` - Zero deps

**Integration Packages**: Minimal necessary dependencies
- `@aku11i/phantom-github` - `@octokit/rest`, `zod`
- `@aku11i/phantom-mcp` - `@modelcontextprotocol/sdk`, `zod`

This approach provides:
- Fast installation for core functionality
- Smaller base package size
- Better security posture
- Optional feature dependencies

## Build Tools

### esbuild

- **Purpose**: Fast JavaScript/TypeScript bundler
- **Version**: 0.25.5
- **Usage**: Building the CLI executable for distribution

Build configuration:
```typescript
{
  bundle: true,
  minify: false,  // Keep readable for debugging
  platform: "node",
  target: "node22",
  format: "esm",
  sourcemap: true,
  external: ["@aku11i/phantom-*"]  // Don't bundle workspace packages
}
```

### Native TypeScript Execution

- **Feature**: `--experimental-strip-types` flag
- **Purpose**: Run TypeScript directly without compilation
- **Benefits**: 
  - Faster development iteration
  - No build step for development
  - Direct source map support
  - Simplified debugging

## Code Quality Tools

### Biome

- **Version**: 1.9.4
- **Purpose**: Fast formatter and linter
- **Replaces**: ESLint + Prettier

Configuration highlights:
```json
{
  "formatter": {
    "indentStyle": "tab",
    "lineWidth": 100,
    "quoteStyle": "double"
  },
  "linter": {
    "rules": {
      "recommended": true,
      "noPrototypeBuiltins": "off",
      "noUselessElse": "off"
    }
  }
}
```

Benefits over traditional tools:
- 10-20x faster than ESLint
- Single tool for formatting and linting
- Written in Rust for performance
- Excellent TypeScript support
- Monorepo-aware configuration

## Package Management

### pnpm

- **Version**: 10.8.1
- **Purpose**: Fast, disk space efficient package manager
- **Workspace**: Monorepo management

Workspace configuration:
```yaml
# pnpm-workspace.yaml
packages:
  - "packages/*"
```

Benefits:
- Efficient dependency storage
- Strict dependency resolution
- Faster installations
- Native monorepo support
- Workspace protocol for internal deps

## Development Dependencies

### Type Definitions

- **@types/node**: v22.15.29
  - Node.js API type definitions
  - Enables TypeScript IntelliSense

### Testing Tools

Built-in Node.js test runner:
- No external test framework
- Native module mocking via `--experimental-test-module-mocks`
- Built-in assertions
- Parallel test execution
- Per-package test suites

### Additional Dependencies

**Integration Packages**:
- **@octokit/rest**: GitHub API client
- **@modelcontextprotocol/sdk**: MCP protocol implementation
- **zod**: Runtime type validation and schema definition

## Version Control & Collaboration

### Git

- **Version**: 2.5.0+ (for worktree support)
- **Usage**: Core functionality relies on Git CLI
- **Features Used**:
  - Worktree management
  - Branch operations
  - Repository information

### GitHub

- **Issue Tracking**: GitHub Issues
- **Code Review**: GitHub Pull Requests
- **CI/CD**: GitHub Actions
- **Package Registry**: npm via GitHub

## CI/CD Pipeline

### GitHub Actions

Source: [.github/workflows/](https://github.com/aku11i/phantom/blob/main/.github/workflows/)

Workflow configuration:
- **Node.js Versions**: v22, v24
- **Operating Systems**: Linux, macOS, Windows
- **Quality Checks**:
  - Linting (Biome)
  - Type checking (TypeScript)
  - Unit tests (Node.js test runner)

## Architecture Patterns

### Functional Programming

- Result type for error handling
- Pure functions where possible
- Immutable data structures
- Function composition
- Zod schemas for validation

### Object-Oriented Design

- SOLID principles
- Single responsibility per package
- Dependency injection patterns
- Interface segregation

### Design Patterns Used

1. **Result Pattern**: Explicit error handling
2. **Builder Pattern**: Command construction
3. **Strategy Pattern**: Command handlers
4. **Facade Pattern**: Git operations wrapper
5. **Adapter Pattern**: MCP tool adapters
6. **Factory Pattern**: Worktree creation

## File System Structure

### Monorepo Organization

```
phantom/
├── packages/
│   ├── cli/              # @aku11i/phantom-cli
│   ├── core/             # @aku11i/phantom-core
│   ├── git/              # @aku11i/phantom-git
│   ├── github/           # @aku11i/phantom-github
│   ├── mcp/              # @aku11i/phantom-mcp
│   ├── process/          # @aku11i/phantom-process
│   └── shared/           # @aku11i/phantom-shared
├── docs/
├── .github/
│   └── wiki/
├── package.json          # Root package.json
├── pnpm-workspace.yaml
└── phantom.config.json   # Example config
```

### Build Output

```
packages/cli/dist/
├── phantom.js            # Main executable
├── phantom.js.map        # Source maps
└── package.json          # Published package.json
```

## Performance Characteristics

### Startup Performance

- **Cold Start**: ~50ms
- **Factors**:
  - Zero dependencies
  - Bundled executable
  - Minimal initialization

### Memory Usage

- **Base Memory**: ~30MB
- **Scalability**: Linear with worktree count
- **No Background Processes**: Zero idle memory

### Build Performance

- **Full Build**: <1 second (esbuild)
- **Type Check**: ~2 seconds
- **Test Suite**: ~1 second

## Security Considerations

### Input Validation

- Command argument sanitization
- Path traversal prevention
- Shell injection protection

### Process Isolation

- Controlled environment variables
- Explicit shell invocation
- No eval or dynamic execution

### Dependency Security

- Zero runtime dependencies = minimal attack surface
- Development dependencies regularly updated
- npm audit on CI pipeline

## Platform Support

### Operating Systems

- **macOS**: Full support
- **Linux**: Full support
- **Windows**: Full support (with Git Bash)

### Shell Support

- **bash**: Primary support
- **zsh**: Full compatibility
- **fish**: Full compatibility
- **PowerShell**: Basic compatibility

## Integration Technologies

### GitHub Integration

- **@octokit/rest**: Official GitHub API client
- **Features**: PR/Issue checkout, API interactions
- **Authentication**: Token-based auth support

### MCP (Model Context Protocol)

- **@modelcontextprotocol/sdk**: Official MCP SDK
- **Purpose**: AI assistant integration
- **Features**: Expose phantom operations to AI tools
- **Compatible with**: Claude Desktop, Cursor, other MCP clients

### Configuration Management

- **File Format**: JSON (`phantom.config.json`)
- **Schema Validation**: Zod schemas
- **Features**:
  - Custom worktree directories
  - Post-create hooks
  - File copying automation

## Future Technology Considerations

### Potential Additions

1. **Alternative Config Formats**
   - TOML/YAML support
   - Schema validation

2. **Plugin System**
   - Dynamic loading
   - Hook-based architecture
   - TypeScript plugin API

3. **Performance Monitoring**
   - OpenTelemetry integration
   - Performance metrics

4. **UI Enhancements**
   - TUI (Terminal UI) mode
   - Interactive prompts
   - Progress indicators

### Technology Principles

1. **Minimize Core Dependencies**: Keep core packages dependency-free
2. **Performance First**: Choose fast tools and algorithms
3. **Developer Experience**: Excellent tooling and APIs
4. **Type Safety**: Leverage TypeScript and Zod
5. **Modern Standards**: Use latest stable Node.js features
6. **Progressive Enhancement**: Optional features via packages

## Comparison with Alternatives

### vs. Git Worktree Directly

| Feature | Git Worktree | Phantom |
|---------|--------------|---------|
| Learning Curve | Steep | Gentle |
| Commands | Complex | Simple |
| Naming | Paths | Names |
| Integration | Manual | Automated |

### vs. Git Clone

| Aspect | Git Clone | Phantom |
|--------|-----------|---------|
| Disk Usage | High | Low |
| Setup Time | Slow | Fast |
| Shared History | No | Yes |
| Context Switch | Manual | Instant |

## Summary

Phantom's technology stack is carefully chosen to provide:

1. **Performance**: Fast execution and minimal overhead
2. **Reliability**: Type safety and comprehensive testing
3. **Simplicity**: Zero runtime dependencies
4. **Developer Experience**: Modern tooling and practices
5. **Maintainability**: Clean architecture and code quality

The combination of TypeScript, Node.js, and modern build tools creates a robust, performant CLI tool that enhances Git workflow productivity.