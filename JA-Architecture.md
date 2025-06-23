# アーキテクチャ

このドキュメントでは、技術スタック、モジュール構造、設計原則を含む、Phantomのアーキテクチャの包括的な概要を提供します。

## 目次

- [システム概要](#システム概要)
- [技術スタック](#技術スタック)
- [Monorepo構造](#monorepo構造)
- [モジュール依存関係](#モジュール依存関係)
- [設計原則](#設計原則)
- [パッケージ詳細](#パッケージ詳細)
- [パフォーマンス特性](#パフォーマンス特性)

## システム概要

PhantomはTypeScriptとNode.jsで構築されたモダンなCLIツールで、Git worktreeを効率的に管理するよう設計されています。アーキテクチャはモジュラリティ、最小依存関係、明確な関心の分離を重視しています。

### 主要なアーキテクチャ特徴

- **Monorepo設計**: 明確な境界を持つ7つの焦点を絞ったパッケージ
- **最小依存関係**: コアパッケージはランタイム依存関係ゼロ
- **モジュラー統合**: 別パッケージによるオプション機能
- **型安全性**: 厳格モードでの完全なTypeScriptカバレッジ
- **モダンNode.js**: 最新のNode.js機能を活用（v22+）

## 技術スタック

### コア技術

#### TypeScript
- **バージョン**: 5.8.3
- **ターゲット**: ES2023
- **モジュールシステム**: ES Modules（ESM）
- **機能**: 厳格な型チェック、`--experimental-strip-types`によるネイティブ実行

#### Node.js
- **最小バージョン**: v22.0.0
- **使用機能**:
  - ネイティブESモジュール
  - 組み込みテストランナー
  - ネイティブモジュールモッキング
  - 子プロセス管理

### ランタイム依存関係

**コアパッケージ**（依存関係ゼロ）:
- `@aku11i/phantom-cli`
- `@aku11i/phantom-core` 
- `@aku11i/phantom-git`
- `@aku11i/phantom-process`
- `@aku11i/phantom-shared`

**統合パッケージ**（最小必要依存関係）:
- `@aku11i/phantom-github`: `@octokit/rest`、`zod`
- `@aku11i/phantom-mcp`: `@modelcontextprotocol/sdk`、`zod`

### ビルド・開発ツール

#### esbuild
- CLI配布用の高速バンドリング
- Node.js 22をターゲットとするESモジュール出力
- デバッグ用ソースマップサポート

#### Biome
- **バージョン**: 1.9.4
- 統合リンティング・フォーマット（ESLint + Prettierを置換）
- 従来ツールより10-20倍高速
- パフォーマンス重視のRust製

#### pnpm
- **バージョン**: 10.8.1+
- Monorepoワークスペース管理
- 効率的な依存関係ストレージ
- 厳格な依存関係解決

## Monorepo構造

```
phantom/
├── packages/           # 7つの焦点を絞ったパッケージ
│   ├── cli/           # CLIインターフェース（@aku11i/phantom-cli）
│   ├── core/          # ビジネスロジック（@aku11i/phantom-core）
│   ├── git/           # Git操作（@aku11i/phantom-git）
│   ├── github/        # GitHub統合（@aku11i/phantom-github）
│   ├── mcp/           # MCPサーバー（@aku11i/phantom-mcp）
│   ├── process/       # プロセスユーティリティ（@aku11i/phantom-process）
│   └── shared/        # 共有ユーティリティ（@aku11i/phantom-shared）
├── package.json       # ルート設定
├── pnpm-workspace.yaml # ワークスペースセットアップ
└── pnpm-lock.yaml     # 依存関係ロック
```

## モジュール依存関係

```mermaid
graph TB
    subgraph "CLIレイヤー"
        cli["@aku11i/phantom-cli<br/>コマンドハンドラー"]
    end
    
    subgraph "統合レイヤー"
        github["@aku11i/phantom-github<br/>GitHub API"]
        mcp["@aku11i/phantom-mcp<br/>AIアシスタント"]
    end
    
    subgraph "コアレイヤー"
        core["@aku11i/phantom-core<br/>ビジネスロジック"]
        git["@aku11i/phantom-git<br/>Git操作"]
        process["@aku11i/phantom-process<br/>システムプロセス"]
    end
    
    subgraph "基盤"
        shared["@aku11i/phantom-shared<br/>共通ユーティリティ"]
    end
    
    cli --> github
    cli --> mcp
    cli --> core
    cli --> git
    cli --> process
    cli --> shared
    
    github --> core
    github --> git
    github --> process
    github --> shared
    
    mcp --> github
    mcp --> core
    mcp --> git
    mcp --> process
    mcp --> shared
    
    core --> git
    core --> process
    core --> shared
    
    git --> shared
    process --> shared
    
    classDef cli fill:#ff9,stroke:#333,stroke-width:2px
    classDef integration fill:#9ff,stroke:#333,stroke-width:2px
    classDef core fill:#9f9,stroke:#333,stroke-width:2px
    classDef foundation fill:#f9f,stroke:#333,stroke-width:2px
    
    class cli cli
    class github,mcp integration
    class core,git,process core
    class shared foundation
```

## 設計原則

### 1. 単一責任
各パッケージには1つの明確で焦点を絞った目的があります：
- **CLI**: ユーザーインターフェースとコマンドルーティング
- **Core**: Phantomライフサイクルと設定
- **Git**: Gitコマンド抽象化
- **GitHub**: GitHub API統合
- **MCP**: AIアシスタントツール
- **Process**: システムプロセス管理
- **Shared**: 共通ユーティリティと型

### 2. 依存関係の方向
依存関係は高レベルパッケージから低レベルパッケージに流れます：
- CLIパッケージは下位すべてに依存
- 統合パッケージはコアパッケージに依存
- コアパッケージは共有ユーティリティのみに依存
- 共有ユーティリティは依存関係なし

### 3. ランタイム依存関係ゼロ（コア）
コア機能はランタイム依存関係ゼロを維持：
- より高速なインストール
- より小さなパッケージサイズ
- より良いセキュリティ姿勢
- 依存関係競合の削減

### 4. オプション統合
高度な機能は別パッケージに：
- GitHub統合はオプション
- MCPサーバーはオプション
- コア機能は単体で動作

## パッケージ詳細

### @aku11i/phantom-cli
**目的**: コマンドラインインターフェースとユーザーインタラクション
- エントリーポイント（`bin/`）
- コマンドハンドラー（`handlers/`）
- ヘルプテキストとCLIロジック
- **依存関係**: 他のすべてのphantomパッケージ

### @aku11i/phantom-core
**目的**: コアビジネスロジックとphantom管理
- Worktreeライフサイクル管理
- 設定システム（`phantom.config.json`）
- バリデーションとエラーハンドリング
- **依存関係**: git、process、shared

### @aku11i/phantom-git
**目的**: Gitコマンド抽象化と実行
- Resultパターンを使ったGitエグゼキューター
- コマンドライブラリ（`libs/`）
- Git操作ラッパー
- **依存関係**: sharedのみ

### @aku11i/phantom-github
**目的**: REST API経由のGitHub統合
- PRとissueのチェックアウト
- GitHub APIクライアント
- 認証処理
- **依存関係**: core、git、process、shared、@octokit/rest、zod

### @aku11i/phantom-mcp
**目的**: AIアシスタント用Model Context Protocolサーバー
- MCPサーバー実装
- AIアシスタント用ツール定義
- Claude Desktop/Cursor統合
- **依存関係**: すべてのphantomパッケージ、@modelcontextprotocol/sdk、zod

### @aku11i/phantom-process
**目的**: システムプロセス管理と実行
- 安全なプロセス生成
- コマンド実行ユーティリティ
- クロスプラットフォーム互換性
- **依存関係**: sharedのみ

### @aku11i/phantom-shared
**目的**: 共通ユーティリティと型定義
- エラーハンドリング用Resultタイプ
- 共有インターフェースと型
- ユーティリティ関数
- **依存関係**: なし

## パフォーマンス特性

### 起動パフォーマンス
- **コールドスタート**: ~50ms
- **要因**: コア依存関係ゼロ、バンドルされた実行可能ファイル、最小初期化

### メモリ使用量
- **ベースメモリ**: ~30MB
- **スケーリング**: phantom数に対して線形
- **バックグラウンドプロセスなし**: アイドル時メモリゼロ

### ビルドパフォーマンス
- **フルビルド**: <5秒（esbuild + TypeScript）
- **型チェック**: ~2秒
- **テストスイート**: ~1秒（ネイティブNode.jsランナー）

### パッケージインストール
- **コアCLI**: 高速インストール用最小依存関係
- **統合込み**: オンデマンドで追加依存関係を読み込み
- **開発**: pnpmワークスペースでの完全monorepoセットアップ

## アーキテクチャの利点

### 保守性
- 明確なパッケージ境界が結合を防ぐ
- 単一責任により推論が容易
- 型安全性がランタイムエラーを防ぐ
- 包括的なテストカバレッジ

### パフォーマンス
- 高速起動のための依存関係ゼロコア
- 素早い反復のためのモダンビルドツール
- 効率性のためのネイティブNode.js機能
- 最小オーバーヘッド設計

### 拡張性
- Monorepo構造が新パッケージをサポート
- 統合ポイントの明確なインターフェース
- オプション機能パッケージ
- プラグイン対応アーキテクチャ

### 開発者体験
- 開発でのネイティブTypeScript実行
- モダンツールでの高速フィードバックループ
- 包括的なエラーメッセージ
- 型による自己文書化コード

このアーキテクチャにより、Phantomは軽量で高速を維持しながら、オプション統合を通じて強力な機能を提供し、シンプルから複雑まで様々な開発ワークフローに適応できます。