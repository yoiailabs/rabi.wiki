# AI統合

このガイドでは、Model Context Protocol（MCP）を使用してPhantomをAIアシスタントと統合し、開発ワークフローを強化する方法を説明します。

## 目次

- [概要](#概要)
- [MCPとは？](#mcpとは)
- [サポートするAIアシスタント](#サポートするaiアシスタント)
- [利用可能なツール](#利用可能なツール)
- [セットアップ](#セットアップ)
- [使用例](#使用例)
- [高度なワークフロー](#高度なワークフロー)
- [トラブルシューティング](#トラブルシューティング)

## 概要

Phantom v2.0は、MCP（Model Context Protocol）を通じてAIアシスタント統合を提供し、AIアシスタントがphantom worktreeと開発ワークフローを直接管理できるようにします。

### 主な利点

- **直接Phantom管理**: AIがphantomの作成、リスト、削除を実行
- **GitHub統合**: AIが自動的にPRやissueをチェックアウト  
- **シームレスなワークフロー**: 複雑な操作を自然言語コマンドで実行
- **安全な環境**: MCPプロトコルによる制御された操作
- **複数AI対応**: Claude Desktop、Cursor、その他MCPクライアントで動作

## MCPとは？

Model Context Protocol（MCP）は、AIアシスタントがローカルツールやリソースに安全にアクセスするための標準化された方法です。

### MCPの利点

1. **セキュリティ**: 明示的な権限管理
2. **標準化**: AIアシスタント間での統一されたツールインターフェース
3. **拡張性**: 新機能の簡単な追加
4. **透明性**: すべての操作がログ化され追跡可能

## サポートするAIアシスタント

### Claude Desktop
- **状況**: 完全サポート
- **セットアップ**: `claude_desktop_config.json`による設定
- **機能**: すべてのphantomツールが利用可能

### Cursor
- **状況**: 完全サポート  
- **セットアップ**: 設定による構成
- **機能**: phantom管理統合開発環境

### その他のMCPクライアント
- **状況**: 任意のMCPクライアントと互換
- **セットアップ**: 標準MCPサーバー設定
- **機能**: MCPプロトコル経由ですべてのツールが利用可能

## 利用可能なツール

PhantomのMCPサーバーは、AIアシスタント向けに4つのツールを提供します：

### 1. phantom_create_worktree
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

### 2. phantom_list_worktrees
既存のすべてのphantom worktreeをリストします。

**パラメータ**: なし

**戻り値**: すべてのphantom情報（名前、ブランチ、パス）

### 3. phantom_delete_worktree
指定されたphantom worktreeを削除します。

**パラメータ**:
- `name` (string, 必須): 削除するPhantom名
- `force` (boolean, オプション): 強制削除

**例**:
```json
{
  "name": "phantom_delete_worktree",
  "arguments": {
    "name": "completed-feature",
    "force": false
  }
}
```

### 4. phantom_github_checkout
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

### Claude Desktopセットアップ

#### macOS設定
設定ファイルを編集：
```bash
~/Library/Application Support/Claude/claude_desktop_config.json
```

#### Windows設定  
設定ファイルを編集：
```bash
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

### Cursorセットアップ

Cursor設定に追加：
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

### 確認

MCPサーバーを手動でテスト：
```bash
# MCPサーバーを起動
phantom mcp start

# 別のターミナルでphantomが動作することを確認
phantom list
```

## 使用例

### 基本的なPhantom管理

```
ユーザー: 機能開発用の新しいphantomを作成してください

AI: 機能開発用の新しいphantom worktreeを作成します。

[phantom_create_worktreeを実行]
- 名前: "feature-development"
- ベース: 現在のブランチ

Phantom worktree "feature-development" が正常に作成されました。
```

### GitHub PRレビュー

```
ユーザー: PR #456をレビューしたいです

AI: PR #456をレビュー用phantom worktreeにチェックアウトします。

[phantom_github_checkoutを実行]
- PR番号: "456"

Phantom "pulls/456" がPRコードと共に作成されました。
変更をレビューできます。
```

### ワークフロー自動化

```
ユーザー: 最優先の3つのバグ用にphantomをセットアップしてください

AI: イシュートラッカーを確認して、トップバグ用のphantomをセットアップします。

[複数のphantom_github_checkoutを実行]
1. issue #789（高優先度メモリリーク）用phantomを作成
2. issue #790（重要セキュリティバグ）用phantomを作成 
3. issue #791（パフォーマンス回帰）用phantomを作成

3つのバグphantomがすべて調査準備完了です。
```

### クリーンアップ管理

```
ユーザー: 完了したphantomをクリーンアップしてください

AI: 現在のphantomを確認して、完了したものをクリーンアップします。

[phantom_list_worktreesを実行]
[phantom状況を分析]
[完了したphantom用にphantom_delete_worktreeを実行]

3つの完了したphantomをクリーンアップしました：
- "feature-auth"（mainにマージ済み）
- "bugfix-login"（プロダクションにデプロイ済み）
- "experiment-cache"（不要になりました）
```

## 高度なワークフロー

### AIペアプログラミング

```
ユーザー: 適切なテスト付きユーザー認証を実装するのを手伝ってください

AI: 開発環境をセットアップして、認証実装をガイドします。

[認証機能用phantomを作成]
[テスト環境をセットアップ]  
[実装をガイド]
[テスト作成を手伝い]
[コードレビューを支援]

包括的な認証システムを実装しました：
- 安全なログイン/ログアウト
- パスワードハッシュ化
- セッション管理
- 包括的テスト
```

### マルチ機能開発

```
ユーザー: フロントエンド、バックエンド、モバイルを同時に作業する必要があります

AI: 並行開発を可能にするため、各プラットフォーム用に別々のphantomを作成します。

[phantom "frontend-updates"を作成]
[phantom "backend-api"を作成]
[phantom "mobile-features"を作成]

3つの開発環境の準備完了：
- React dev server付きフロントエンドphantom
- API server付きバックエンドphantom
- React Nativeセットアップ付きモバイルphantom

3つのプラットフォームすべてを並行して開発できます。
```

### リリース準備

```
ユーザー: v2.1.0リリースの準備をしてください

AI: テストと検証環境をセットアップして、リリース準備を手伝います。

[phantom "release-v2.1.0"を作成]
[統合テストをセットアップ]
[完全テストスイートを実行]
[ドキュメントを検証]
[変更ログを準備]

リリースv2.1.0準備完了：
- すべてのテストが合格
- ドキュメント更新済み
- 変更ログ生成済み
- デプロイ準備完了
```

## 高度な設定

### プロジェクト固有のAIワークフロー

`phantom.config.json`を使用してAI支援開発をカスタマイズ：

```json
{
  "worktreesDirectory": "../ai-phantoms",
  "postCreate": {
    "copyFiles": [".env.ai", "ai-config.json"],
    "commands": [
      "npm install",
      "npm run setup:ai",
      "echo 'AIphantom準備完了！'"
    ]
  },
  "preDelete": {
    "commands": [
      "npm run ai:cleanup",
      "docker-compose down"
    ]
  }
}
```

### AIアシスタント統合

自動phantom管理を設定：
```json
{
  "ai": {
    "autoCleanup": true,
    "maxPhantoms": 10,
    "defaultBaseBranch": "develop",
    "experimentalFeatures": true
  }
}
```

## トラブルシューティング

### よくある問題

#### MCPサーバーが起動しない
```bash
# phantomインストールを確認
phantom --version

# MCPコマンドを確認
phantom mcp start --debug

# ログを確認
tail -f ~/.local/share/phantom/mcp.log
```

#### AIアシスタントがツールを認識しない
1. AIアシスタントアプリケーションを再起動
2. 設定ファイルの構文を確認
3. ファイルパスが正しいことを確認
4. MCPサーバーを手動でテスト

#### 権限エラー
```bash
# phantom権限を確認
ls -la $(which phantom)

# リポジトリアクセスを確認
git status
phantom list
```

### デバッグモード

デバッグログを有効化：
```bash
phantom mcp start --debug
```

設定を確認：
```bash
# Claude Desktop
cat ~/Library/Application\ Support/Claude/claude_desktop_config.json

# Cursor  
cat ~/.cursor/mcp-config.json
```

## ベストプラクティス

### セキュリティ考慮事項
1. **限定範囲**: MCPツールは安全なphantom操作のみ実行
2. **リモート変更なし**: ローカルworktree管理のみ
3. **明示的確認**: 破壊的操作には確認が必要
4. **監査証跡**: すべての操作がログ化

### ワークフロー最適化
1. **明確な指示**: AIに具体的で実行可能なリクエストを提供
2. **コンテキスト共有**: 関連するプロジェクトコンテキストを提供
3. **定期的クリーンアップ**: AIに未使用phantomのクリーンアップを依頼
4. **バッチ操作**: 関連リクエストを効率的にグループ化

### 統合のヒント
1. **シンプルに始める**: 基本的なphantom操作から開始
2. **段階的構築**: 慣れてきたら複雑さを追加
3. **ワークフローを文書化**: 成功したAIインタラクションパターンを保存
4. **チーム標準**: 共通のAIワークフロープラクティスを確立

## 次のステップ

- **GitHub統合を探索**: [GitHub統合](https://github.com/aku11i/phantom/wiki/JA-GitHub-Integration)をAIと併用
- **高度な設定**: プロジェクト固有のAIワークフローをセットアップ
- **チーム採用**: AI統合パターンをチームと共有
- **フィードバック**: AIツール改善のためのAI統合体験を報告

AI統合により、phantom worktreeでの作業方法が変革され、複雑な開発ワークフローが会話的インターフェースを通じて自然で効率的に感じられるようになります。