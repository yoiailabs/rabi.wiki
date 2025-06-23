# MCP統合

このガイドでは、PhantomのMCP（Model Context Protocol）統合について説明します。この機能により、AIアシスタントがphantom worktreeを直接管理できるようになります。

## 目次

- [概要](#概要)
- [MCPとは](#mcpとは)
- [サポートするツール](#サポートするツール)
- [セットアップ](#セットアップ)
- [AIアシスタントでの使用法](#aiアシスタントでの使用法)
- [トラブルシューティング](#トラブルシューティング)
- [高度な使用法](#高度な使用法)

## 概要

Phantom v2.0では、MCP（Model Context Protocol）を通じてAIアシスタント統合を提供します。これにより：

- **AIがphantomを管理**: AIアシスタントが直接phantom worktreeを作成・削除
- **seamlessなワークフロー**: AIとのコーディングセッションがよりスムーズに
- **安全な操作**: MCPプロトコルによる制御された環境
- **複数AI対応**: Claude Desktop、Cursor、その他のMCP対応AIクライアント

## MCPとは

MCP（Model Context Protocol）は、AIアシスタントがローカルツールやリソースに安全にアクセスするためのプロトコルです。

### MCPの利点

1. **セキュリティ**: 明示的な権限管理
2. **標準化**: 統一されたツールインターフェース
3. **拡張性**: 新しいツールの簡単な追加
4. **透明性**: すべての操作が追跡可能

### Phantomでの活用

PhantomのMCPサーバーは、AIアシスタントに以下の能力を提供します：

- Git worktreeの理解と管理
- 開発環境の自動セットアップ
- 並列開発タスクの調整
- プロジェクト固有のワークフロー実行

## サポートするツール

Phantom MCPサーバーは以下の4つのツールを提供します：

### 1. `phantom_create_worktree`

新しいphantom worktreeを作成します。

**パラメータ**:
- `name` (string, 必須): Phantom名
- `baseBranch` (string, オプション): ベースブランチ

**例**:
```json
{
  "name": "phantom_create_worktree",
  "arguments": {
    "name": "feature-ai-integration",
    "baseBranch": "develop"
  }
}
```

### 2. `phantom_list_worktrees`

すべてのphantom worktreeを一覧表示します。

**パラメータ**: なし

**戻り値**: すべてのphantomの情報（名前、ブランチ、パス）

### 3. `phantom_delete_worktree`

指定されたphantom worktreeを削除します。

**パラメータ**:
- `name` (string, 必須): 削除するPhantom名
- `force` (boolean, オプション): 強制削除

**例**:
```json
{
  "name": "phantom_delete_worktree",
  "arguments": {
    "name": "feature-completed",
    "force": false
  }
}
```

### 4. `phantom_github_checkout`

GitHub PRまたはissueをphantom worktreeにチェックアウトします。

**パラメータ**:
- `number` (string, 必須): PRまたはissue番号
- `base` (string, オプション): issueのベースブランチ

**例**:
```json
{
  "name": "phantom_github_checkout",
  "arguments": {
    "number": "123",
    "base": "main"
  }
}
```

## セットアップ

### Claude Desktopでの設定

Claude Desktopの設定ファイルを編集します：

#### macOS

```bash
# 設定ファイルの場所
~/Library/Application Support/Claude/claude_desktop_config.json
```

#### Windows

```bash
# 設定ファイルの場所
%APPDATA%\Claude\claude_desktop_config.json
```

#### 設定内容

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

### Cursorでの設定

Cursorの設定でMCPサーバーを追加：

#### 設定ファイル

```json
{
  "mcp.servers": {
    "phantom": {
      "command": "phantom",
      "args": ["mcp", "start"]
    }
  }
}
```

### 設定の確認

MCPサーバーが正しく動作することを確認：

```bash
# MCPサーバーを手動で起動
phantom mcp start

# 別のターミナルでテスト
phantom list
```

## AIアシスタントでの使用法

### 基本的な会話例

```
ユーザー: 新しい機能のためのphantom worktreeを作成してください。

AI: 新しい機能開発のためのphantom worktreeを作成しますね。

[phantom_create_worktree を実行]
- 名前: "feature-new-functionality"
- ベース: 現在のブランチ

phantom worktree "feature-new-functionality" が正常に作成されました。
```

### GitHub統合の例

```
ユーザー: PR #456をレビューしたいです。

AI: PR #456をレビュー用のphantom worktreeにチェックアウトします。

[phantom_github_checkout を実行]
- PR番号: "456"

phantom "phantom-pr-456" が作成され、PR #456のコードが
チェックアウトされました。レビューを開始できます。
```

### 複数phantom管理

```
ユーザー: 現在のphantomの状況を教えてください。

AI: 現在のphantom worktreeの状況を確認します。

[phantom_list_worktrees を実行]

以下のphantom worktreeがあります：
1. feature-auth (ブランチ: feature/auth)
2. bugfix-login (ブランチ: fix/login-issue)
3. phantom-pr-456 (ブランチ: origin/feature/new-ui)

3つのphantomが現在アクティブです。
```

### クリーンアップ

```
ユーザー: 完了したphantomを削除してください。

AI: 完了したphantom worktreeを削除します。

[phantom_delete_worktree を実行]
- 名前: "feature-completed"

phantom "feature-completed" が正常に削除されました。
ディスクスペースがクリーンアップされました。
```

## トラブルシューティング

### 一般的な問題

#### 1. MCPサーバーが起動しない

**症状**: AIアシスタントがPhantomツールを認識しない

**解決方法**:
```bash
# Phantomがインストールされているか確認
phantom --version

# MCPサーバーを手動で起動してテスト
phantom mcp start

# 設定ファイルのパスを確認
cat ~/.config/claude/claude_desktop_config.json
```

#### 2. ツールの権限エラー

**症状**: "Permission denied" エラー

**解決方法**:
```bash
# Phantomの実行権限を確認
which phantom
ls -la $(which phantom)

# 現在のディレクトリがGitリポジトリか確認
git status
```

#### 3. 設定が反映されない

**症状**: 設定を変更しても認識されない

**解決方法**:
- AIアシスタントを再起動
- 設定ファイルのJSON構文を確認
- ファイルパスが正しいことを確認

### デバッグ方法

#### MCPサーバーのログ

```bash
# デバッグモードでMCPサーバーを起動
phantom mcp start --debug

# ログファイルの場所（設定により異なる）
tail -f ~/.local/share/phantom/mcp.log
```

#### AIアシスタントでのテスト

```
ユーザー: phantom_list_worktrees ツールをテストしてください。

AI: phantom_list_worktrees ツールをテストします。

[ツールの実行結果またはエラーメッセージが表示される]
```

## 高度な使用法

### カスタムワークフロー

AIアシスタントと協力して複雑なワークフローを実行：

```
ユーザー: バグ修正のための完全なワークフローを設定してください。

AI: バグ修正のための完全なワークフローを設定します：

1. [phantom_create_worktree] "bugfix-issue-123" を作成
2. 修正用のブランチを作成
3. 必要なファイルを特定
4. テスト環境をセットアップ
5. デバッグガイダンスを提供

各ステップを順番に実行していきます。
```

### プロジェクト固有の設定

`phantom.config.json`と組み合わせた自動化：

```
ユーザー: 新しい機能開発を始めたいです。

AI: 新しい機能開発用のphantomを作成し、プロジェクトの
設定に従って自動セットアップを実行します：

[phantom_create_worktree を実行]

設定ファイルに従って以下が自動実行されます：
- 依存関係のインストール
- 開発環境のセットアップ
- 必要なファイルのコピー

準備が完了しました！
```

### チーム開発支援

```
ユーザー: チーム用のレビュー環境を準備してください。

AI: チーム用のレビュー環境を準備します：

[複数のphantom_github_checkout を実行]
- PR #101: フロントエンド機能
- PR #102: バックエンドAPI
- PR #103: データベーススキーマ

3つのレビュー環境が準備できました。
各環境は独立してテストできます。
```

## 安全性とベストプラクティス

### セキュリティ考慮事項

1. **制限された操作**: MCPツールは安全な操作のみを提供
2. **明示的な確認**: 破壊的操作（削除など）は明示的に確認
3. **ローカル環境のみ**: リモートリポジトリへの直接変更なし
4. **監査ログ**: すべての操作がログに記録

### ベストプラクティス

1. **定期的なクリーンアップ**: 不要なphantomを定期削除
2. **明確な命名**: phantom名に目的を明確に記載
3. **設定の共有**: チーム共通の`phantom.config.json`を使用
4. **バックアップ**: 重要な作業前のバックアップ

## まとめ

Phantom v2.0のMCP統合により：

1. **AIペアプログラミング**: AIがワークフロー管理をサポート
2. **効率的な開発**: 手動操作の削減
3. **インテリジェントなタスク管理**: AIが最適なワークフローを提案
4. **seamlessな体験**: コーディングに集中できる環境
5. **将来の拡張性**: 新しいAIツールとの簡単な統合

この機能により、AI支援開発の新しい可能性が開かれます。