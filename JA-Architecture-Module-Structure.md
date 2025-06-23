# モジュール構造

[English](./Architecture-Module-Structure.md) | **日本語**

このドキュメントでは、Phantomのコード編成、モジュール依存関係、アーキテクチャ境界について詳しく説明します。

## ディレクトリ構造の概要

Phantomはpnpmワークスペースを使用したmonorepoとして構成されています。これにより、より良いモジュール性と関心の分離が提供されます。

```
phantom/
├── packages/              # Monorepoパッケージ
│   ├── cli/              # メインCLIパッケージ (@aku11i/phantom-cli)
│   │   ├── src/
│   │   │   ├── bin/      # エントリーポイント
│   │   │   ├── handlers/ # コマンド実装
│   │   │   └── help/     # コマンドヘルプテキスト
│   │   └── package.json
│   ├── core/             # コアビジネスロジック (@aku11i/phantom-core)
│   │   ├── src/
│   │   │   ├── worktree/ # Worktree操作
│   │   │   ├── config/   # 設定管理
│   │   │   └── types/    # コア型定義
│   │   └── package.json
│   ├── git/              # Git操作 (@aku11i/phantom-git)
│   │   ├── src/
│   │   │   ├── executor.ts
│   │   │   └── libs/     # Gitコマンドラッパー
│   │   └── package.json
│   ├── github/           # GitHub統合 (@aku11i/phantom-github)
│   │   ├── src/
│   │   │   └── client.ts # GitHub APIクライアント
│   │   └── package.json
│   ├── mcp/              # MCPサーバー (@aku11i/phantom-mcp)
│   │   ├── src/
│   │   │   ├── server.ts # MCPサーバー実装
│   │   │   └── tools/    # MCPツール
│   │   └── package.json
│   ├── process/          # プロセス管理 (@aku11i/phantom-process)
│   │   └── src/
│   └── shared/           # 共有ユーティリティ (@aku11i/phantom-shared)
│       └── src/
├── docs/                  # ドキュメント
├── .github/
│   └── wiki/             # GitHub Wikiコンテンツ
├── package.json          # ルートpackage.json
├── pnpm-workspace.yaml   # pnpmワークスペース設定
└── phantom.config.json   # 設定例
```

## モジュール依存関係グラフ

```mermaid
graph TB
    subgraph "CLIパッケージ"
        cli["@aku11i/phantom-cli"]
        handlers[handlers/*]
        help[help/*]
    end
    
    subgraph "コアパッケージ"
        core["@aku11i/phantom-core"]
        git["@aku11i/phantom-git"]
        process["@aku11i/phantom-process"]
        shared["@aku11i/phantom-shared"]
    end
    
    subgraph "統合パッケージ"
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

## レイヤーアーキテクチャ

### 1. CLIパッケージ（`packages/cli/`）

**目的**: コマンドラインインターフェースとユーザーインタラクション

**主要コンポーネント**:
- `src/bin/phantom.ts` - メインCLIエントリーポイント
- `src/handlers/` - コマンド実装
- `src/help/` - コマンドヘルプテキスト

**責任**:
- コマンドライン引数の解析
- 適切なハンドラーへのルーティング
- ユーザー向け出力のフォーマット
- シェル補完の処理

**依存関係**:
- すべての他のphantomパッケージ
- ランタイム依存関係ゼロ

### 2. コアパッケージ（`packages/core/`）

**目的**: ビジネスロジックとドメイン操作

**主要コンポーネント**:
- `src/worktree/` - Worktreeライフサイクル管理
- `src/config/` - 設定管理
- `src/types/` - コア型定義

**責任**:
- コアphantom操作の実装
- 設定管理（phantom.config.json）
- ドメイン型とインターフェースの定義
- ビジネスルールの検証

**主要型**:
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

### 3. Gitパッケージ（`packages/git/`）

**目的**: Gitコマンド実行と抽象化

**主要コンポーネント**:
- `src/executor.ts` - メインGitコマンドエグゼキュータ
- `src/libs/` - 個別のGit操作ラッパー
  - `add-worktree.ts`
  - `attach-worktree.ts`
  - `branch-exists.ts`
  - `get-current-branch.ts`
  - `get-git-root.ts`
  - `list-worktrees.ts`
  - `remove-worktree.ts`

**Gitエグゼキュータ**:
```typescript
class GitExecutor {
  execute(args: string[]): Result<string>;
  executeJson<T>(args: string[]): Result<T>;
}
```

**責任**:
- Gitコマンドの安全な実行
- Git出力の解析
- Gitエラーの処理
- 型安全なGit操作の提供

### 4. パッケージ統合

統合パッケージ（GitHub、MCP）の役割：

```typescript
// @aku11i/phantom-github
export async function githubCheckout(options: {
  number: string;
  base?: string;
}): Result<CheckoutResult>

// @aku11i/phantom-mcp
export function createMcpServer(): McpServer
```

### 5. 共有ユーティリティ

`@aku11i/phantom-shared`パッケージ：
- Result型（エラーハンドリング）
- 共通のユーティリティ関数
- 共有型定義

## モジュール通信パターン

### 1. コマンドフロー

```mermaid
sequenceDiagram
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    CLI->>Handler: コマンド + 引数
    Handler->>Core: ビジネス操作
    Core->>Git: Gitコマンド
    Git-->>Core: Result<Data>
    Core-->>Handler: Result<DomainObject>
    Handler->>CLI: 出力をフォーマット
```

### 2. エラーフロー

```mermaid
graph LR
    A[Gitエラー] --> B[Result.error]
    B --> C[コアレイヤー]
    C --> D[ドメインエラー]
    D --> E[ハンドラー]
    E --> F[ユーザーメッセージ]
    
    style A fill:#f99
    style F fill:#9f9
```

### 3. データ変換

各レイヤーはデータを適切に変換します：

1. **Gitレイヤー**: 生の文字列 → 解析されたデータ
2. **コアレイヤー**: 解析されたデータ → ドメインオブジェクト
3. **CLIレイヤー**: ドメインオブジェクト → ユーザー出力

## パッケージ境界とルール

### 1. 依存関係ルール

- **パッケージ間の明確な境界**: 各パッケージは独立した責任を持つ
- **依存関係の方向**: CLI → コア/統合パッケージ → 共有パッケージ
- **循環依存の禁止**: pnpmワークスペースが強制
- **ランタイム依存の最小化**: コアパッケージはゼロ依存

### 2. インターフェース境界

各パッケージは明確なパブリックAPIを公開します：

```typescript
// 良い: 明確なパッケージインターフェース
// @aku11i/phantom-core
export function createWorktree(
  name: string, 
  branch?: string
): Result<WorktreeInfo>

// 悪い: 内部実装を公開
export function executeGitCommand(
  args: string[]
): ChildProcess  // 内部実装の詳細を公開しない
```

### 3. 型境界

- 各パッケージが独自の型を定義
- 共有型は`@aku11i/phantom-shared`に配置
- パッケージ間の型の依存関係を最小化

## テスト構造

テストファイルは各パッケージ内のソースファイルと同じ場所に配置されます：

```
packages/
├── core/
│   └── src/
│       ├── worktree/
│       │   ├── create.ts
│       │   ├── create.test.ts    # ユニットテスト
│       │   ├── delete.ts
│       │   └── delete.test.ts
├── git/
│   └── src/
│       ├── executor.ts
│       └── executor.test.ts
└── cli/
    └── src/
        └── handlers/
            ├── create.ts
            └── create.test.ts
```

**テストパターン**:
- Node.jsのネイティブテストランナーを使用
- 外部依存関係をモック
- 各パッケージを独立してテスト
- E2Eテストは最小限に

## パッケージの責任

### 明確な分離

| パッケージ | 責任 | 責任ではない |
|--------|----------------|-------------------|
| @aku11i/phantom-cli | CLIインターフェース、コマンドハンドリング | ビジネスロジック |
| @aku11i/phantom-core | コアビジネスロジック、設定管理 | 外部API呼び出し |
| @aku11i/phantom-git | Git操作の抽象化 | ビジネスルール |
| @aku11i/phantom-github | GitHub API統合 | 汎用Git操作 |
| @aku11i/phantom-mcp | MCPサーバー実装 | CLIロジック |
| @aku11i/phantom-process | プロセス管理 | アプリケーションロジック |
| @aku11i/phantom-shared | 共有ユーティリティ、型 | 具体的な実装 |

### 単一責任の例

**良い - パッケージごとの単一責任**:
```typescript
// @aku11i/phantom-core - ビジネスロジックのみ
export function validateWorktreeName(name: string): Result<void>

// @aku11i/phantom-git - Git操作のみ
export function addWorktree(path: string, branch?: string): Result<void>

// @aku11i/phantom-cli - UI処理のみ
export function formatWorktreeList(worktrees: WorktreeInfo[]): string
```

**悪い - 責任の混在**:
```typescript
// コアパッケージにUI関心事を混ぜない
export function createWorktreeWithProgress(
  name: string,
  onProgress: (msg: string) => void  // UI関心事！
): Result<WorktreeInfo>
```

## インポートガイドライン

### 1. パッケージ間のインポート

```typescript
// 1. Node.js組み込み
import { spawn } from "node:child_process";
import { existsSync } from "node:fs";

// 2. 外部パッケージ（統合パッケージのみ）
import { Octokit } from "@octokit/rest";

// 3. Phantomパッケージ
import { createWorktree } from "@aku11i/phantom-core";
import { executeGit } from "@aku11i/phantom-git";
import { Result, isErr } from "@aku11i/phantom-shared";

// 4. 内部 - 相対パス
import { formatOutput } from "./format.js";
```

### 2. パッケージエクスポート

各パッケージは`package.json`の`exports`フィールドで明示的にエクスポート：
```json
{
  "exports": {
    ".": "./dist/index.js",
    "./worktree": "./dist/worktree/index.js"
  }
}
```

### 3. ファイル拡張子

TypeScriptでも常に`.js`拡張子を使用（ESM要件）：
```typescript
// 正しい - TypeScriptでも.js拡張子
import { createWorktree } from "./create.js";

// 間違い - ビルド後に失敗する
import { createWorktree } from "./create.ts";
```

## 将来のパッケージに関する考慮事項

### 潜在的な新しいパッケージ

1. **@aku11i/phantom-plugin**
   - プラグインシステム
   - フック管理
   - APIサーフェス

2. **@aku11i/phantom-telemetry**
   - 使用状況メトリクス
   - パフォーマンストラッキング
   - エラーレポート

3. **@aku11i/phantom-ui**
   - インタラクティブUI
   - プログレスバー
   - カラー出力

### パッケージ作成原則

新しいパッケージを追加する際：

1. **独立性**: 他のパッケージから独立して機能
2. **単一責任**: 明確に定義された1つの目的
3. **ゼロ依存**: 可能な限り外部依存を避ける
4. **型安全**: TypeScriptで完全に型付け
5. **テスト**: 包括的なユニットテスト
6. **ドキュメント**: 明確なREADMEとAPI文書

## まとめ

Phantomのmonorepo構造は以下を提供します：

1. **パッケージの独立性**: 各パッケージが独立してテスト・公開可能
2. **明確な境界**: パッケージ間の依存関係が明示的
3. **保守性**: 責任が明確に分離されたコードベース
4. **スケーラビリティ**: 新パッケージの追加が容易
5. **パフォーマンス**: 最小限の依存関係で高速な実行
6. **型安全性**: TypeScriptによる完全な型サポート

このアーキテクチャにより、Phantomは成長と進化を続けながら、クリーンで理解しやすく、高性能なツールであり続けることができます。