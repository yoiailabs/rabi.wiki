# コアコンセプト

[English](./Getting-Started-Core-Concepts.md) | **日本語**

このガイドでは、Phantomで使用される重要な概念と用語について説明します。

## Git Worktree

### Git Worktreeとは？

Git worktreeは、単一のGitリポジトリに複数の作業ディレクトリを接続できる機能です。各worktreeには独自の作業ディレクトリがあり、異なるブランチをチェックアウトできます。

```
メインリポジトリ (.git)
├── main worktree (デフォルト)
├── feature-a worktree
├── bugfix-b worktree
└── review-c worktree
```

### Worktreeの利点

1. **並行開発**: 複数のブランチで同時に作業
2. **コンテキストの保持**: WIPをstashやコミットする必要なし
3. **高速な切り替え**: タスク間の即座のコンテキストスイッチ
4. **分離**: 1つのworktreeの変更は他に影響しない
5. **共有リポジトリ**: すべてのworktreeは同じGit履歴を共有

## Phantomの概念

### Phantomとは？

「phantom」は、Git worktreeに対するPhantomのユーザーフレンドリーな用語です。以下のことができる隔離された作業ディレクトリを表します：

- 特定の機能やバグ修正の作業
- プルリクエストのレビュー
- 異なるバージョンのテスト
- 複数の開発サーバーの実行

### Phantomのライフサイクル

```mermaid
graph LR
    A[Phantomを作成] --> B[Phantomで作業]
    B --> C[変更をコミット]
    C --> D[リモートにプッシュ]
    D --> E[Phantomを削除]
    
    B --> F[コマンドを実行]
    B --> G[シェルに入る]
    
    style A fill:#9f9,stroke:#333
    style E fill:#f99,stroke:#333
```

### Phantomの保存場所

デフォルトでは、phantomは以下に保存されます：
- **デフォルト**: `.git/phantom/worktrees/<phantom-name>`
- **カスタム**: `phantom.config.json`の`worktreesDirectory`で設定可能

例：
```
your-project/
├── .git/
│   └── phantom/
│       └── worktrees/
│           ├── feature-1/
│           ├── bugfix-2/
│           └── review-pr-3/
├── src/
└── phantom.config.json
```

## コマンドの概念

### Createコマンド

新しいphantom（Git worktree）を作成：

```bash
phantom create <name> [branch]
```

- **name**: phantomのユニークな識別子
- **branch**: phantomのベースとなるオプションのブランチ
  - 省略した場合、現在のブランチを使用
  - ローカルまたはリモートブランチ可能

オプション：
- `--copy-file <file>`: ファイルを新しいphantomにコピー
- `--run <command>`: phantom作成後にコマンドを実行

### Attachコマンド

既存のブランチに新しいphantomを作成：

```bash
phantom attach <name> <branch>
```

- **name**: phantomのユニークな識別子
- **branch**: アタッチする既存のブランチ

`create`との違い：
- `create`: 新しいブランチを作成する可能性がある
- `attach`: 常に既存のブランチを使用

### Deleteコマンド

phantomとその作業ディレクトリを削除：

```bash
phantom delete <name>
```

- worktreeのみを削除し、ブランチは削除しない
- ディスクスペースをクリーンアップ
- コミットされていない変更がある場合は削除できない

### Listコマンド

現在のリポジトリ内のすべてのphantomを表示：

```bash
phantom list
```

表示内容：
- Phantom名
- 関連するブランチ
- ファイルシステムパス

### Execコマンド

phantom内でコマンドを実行：

```bash
phantom exec <name> <command>
```

- phantomの作業ディレクトリで実行
- 現在の環境を継承
- コマンドの終了コードを返す

### Shellコマンド

phantom内でインタラクティブシェルを開く：

```bash
phantom shell <name>
```

- phantomディレクトリに変更
- ユーザーのデフォルトシェルを開始
- 完全なインタラクティブ環境

### Whereコマンド

phantomのファイルシステムパスを取得：

```bash
phantom where <name>
```

- 絶対パスを返す
- スクリプティングに便利
- 他のツールと一緒に使用可能

### GitHubコマンド

GitHubのPRやissueを直接チェックアウト：

```bash
phantom github checkout <pr-or-issue-number>
```

- GitHub CLI（`gh`）が必要
- PRの場合、ブランチを取得
- issueの場合、新しいブランチを作成

### MCPコマンド

AIアシスタント向けMCPサーバーを管理：

```bash
phantom mcp start    # MCPサーバーを起動
phantom mcp stop     # MCPサーバーを停止
phantom mcp restart  # MCPサーバーを再起動
```

- Model Context Protocolサポート
- Claude DesktopやCursorと統合
- AIがphantomを管理できるように

## アーキテクチャの概念

### Result型パターン

Phantomは関数型エラーハンドリングパターンを使用：

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E }
```

利点：
- 明示的なエラーハンドリング
- 型安全なエラー伝播
- 予期しない例外なし
- 明確な成功/失敗パス

### Monorepoアーキテクチャ

Phantomはpnpmワークスペースを使用した7つのパッケージから構成されています：

1. **@aku11i/phantom-cli**: CLIインターフェース
2. **@aku11i/phantom-core**: コアビジネスロジック
3. **@aku11i/phantom-git**: Git操作
4. **@aku11i/phantom-github**: GitHub統合
5. **@aku11i/phantom-mcp**: MCPサーバー
6. **@aku11i/phantom-process**: プロセス管理
7. **@aku11i/phantom-shared**: 共有ユーティリティ

### パッケージの責任

各パッケージには明確な責任があります：

- **cli**: コマンドハンドリングとユーザーI/O
- **core**: Phantomライフサイクルと設定管理
- **git**: Gitコマンドの実行と解析
- **github**: GitHub APIとのインタラクション
- **mcp**: AIアシスタントツールの提供
- **process**: 子プロセスの管理
- **shared**: 共通型とユーティリティ

## エラーハンドリング

### エラーの種類

1. **検証エラー**: 無効なphantom名または引数
2. **Gitエラー**: Git操作の失敗
3. **システムエラー**: ファイルシステムまたは権限の問題
4. **プロセスエラー**: コマンド実行の失敗

### エラーリカバリー

- Phantomはステートレス - 必要に応じて再作成可能
- Git操作はアトミック
- 失敗した操作はリポジトリの状態を破損しない

## ベストプラクティス

### Phantomの命名

説明的で一貫性のある名前を使用：

```bash
# 良いphantom名
phantom create feature-user-auth
phantom create bugfix-memory-leak
phantom create review-pr-123
phantom create experiment-new-api

# 汎用的な名前は避ける
phantom create test     # 汎用的すぎる
phantom create temp     # 説明的でない
phantom create foo      # 意味がない
```

### Phantomの衛生管理

1. **定期的なクリーンアップ**: 完了したらphantomを削除
2. **頻繁にコミット**: コミットされていない作業を残さない
3. **ブランチを使用**: phantom内でフィーチャーブランチを作成
4. **目的を文書化**: 明確な命名を使用

### Gitワークフローとの統合

#### フィーチャーブランチワークフロー

```bash
# フィーチャー用のphantomを作成
phantom create feature-xyz

# phantomで作業
phantom shell feature-xyz
git checkout -b feature/xyz
# ... 変更を加える ...
git commit -m "Add feature XYZ"
git push origin feature/xyz
exit

# PRマージ後にクリーンアップ
phantom delete feature-xyz
```

#### ホットフィックスワークフロー

```bash
# プロダクションからphantomを作成
phantom create hotfix origin/production

# 修正とテスト
phantom exec hotfix "git checkout -b hotfix/1.2.1"
phantom exec hotfix "npm test"

# phantomからデプロイ
phantom exec hotfix "npm run deploy"

# クリーンアップ
phantom delete hotfix
```

## 高度な概念

### 設定システム

`phantom.config.json`を使用してPhantomの動作をカスタマイズ：

```json
{
  "worktreesDirectory": "../phantoms",
  "postCreate": {
    "copyFiles": [".env", ".env.local"],
    "commands": ["npm install", "npm run build"]
  },
  "preDelete": {
    "commands": ["docker-compose down"]
  }
}
```

設定オプション：
- **worktreesDirectory**: phantomの保存先をカスタマイズ
- **postCreate.copyFiles**: phantom作成時に自動コピーするファイル
- **postCreate.commands**: phantom作成後に実行するコマンド
- **preDelete.commands**: phantom削除前に実行するコマンド

### 並列実行

複数のphantomで同時にコマンドを実行：

```bash
# バックグラウンド実行
phantom exec feat-a "npm test" &
phantom exec feat-b "npm test" &
wait

# 並列ビルド
for p in $(phantom list | tail -n +2 | cut -f1); do
    phantom exec "$p" "npm run build" &
done
wait
```

### Phantomを使ったスクリプティング

```bash
#!/bin/bash
# すべてのphantomをテストするスクリプト

phantom list | tail -n +2 | while read name branch path; do
    echo "Testing phantom: $name"
    if phantom exec "$name" "npm test"; then
        echo "✓ $name passed"
    else
        echo "✗ $name failed"
    fi
done
```

### 環境の分離

各phantomは分離されています：
- 個別のnode_modules
- 独立したビルド成果物
- 分離されたGitインデックス
- 個別のブランチ状態

これにより以下が可能になります：
- 異なる依存関係バージョンのテスト
- 複数の開発サーバーの実行
- 並列CI/CDパイプライン
- 安全な実験

## 一般的なパターン

### マルチバージョンテスト

```bash
# 複数のNodeバージョンに対してテスト
phantom create test-node-20
phantom create test-node-22

phantom exec test-node-20 "nvm use 20 && npm test"
phantom exec test-node-22 "nvm use 22 && npm test"
```

### AIエージェント統合

MCPサーバーを使用してAIアシスタントがphantomを管理：

```bash
# MCPサーバーを起動
phantom mcp start

# AIアシスタントが使用できるツール：
# - phantom_create_worktree
# - phantom_list_worktrees
# - phantom_delete_worktree
# - phantom_github_checkout
```

Claude DesktopやCursorでの設定：
```json
{
  "mcpServers": {
    "phantom": {
      "command": "phantom",
      "args": ["mcp", "start"]
    }
  }
}
```

### レビューワークフロー

GitHub統合を使用したレビュー：

```bash
# GitHub PRを直接チェックアウト
phantom github checkout 123
phantom github checkout 124
phantom github checkout 125

# 各PRをテスト
phantom exec phantom-pr-123 "npm test"
phantom shell phantom-pr-124  # インタラクティブレビュー
```

古い方法（手動）：
```bash
# 複数のPRを同時にレビュー
for pr in 123 124 125; do
    phantom create "review-pr-$pr" "origin/pr/$pr"
done
```

## まとめ

Phantom v2.0は以下によりGit worktree管理を革新します：

1. **直感的なコマンド**: 複雑なGit操作をシンプルに
2. **Monorepoアーキテクチャ**: モジュラーで拡張可能
3. **AI統合**: MCPを通じたAIアシスタントサポート
4. **GitHub統合**: PRやissueの直接チェックアウト
5. **柔軟な設定**: プロジェクト固有のワークフローをサポート
6. **ゼロ依存**: 高速でセキュアな実行

これらのコアコンセプトを理解することで、モダンな開発ワークフローでPhantomを最大限に活用できます。