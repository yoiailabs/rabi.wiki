# 設定ガイド

このガイドでは、`phantom.config.json`ファイルを使用してPhantomの動作をカスタマイズし、ワークフローを自動化する方法について説明します。

## 目次

- [概要](#概要)
- [設定ファイルの場所](#設定ファイルの場所)
- [設定オプション](#設定オプション)
  - [worktreesDirectory](#worktreesdirectory)
  - [postCreate.copyFiles](#postcreatecopyfiles)
  - [postCreate.commands](#postcreatecommands)
  - [preDelete.commands](#predeletecommands)
- [例](#例)
- [ベストプラクティス](#ベストプラクティス)
- [トラブルシューティング](#トラブルシューティング)

## 概要

Phantomは`phantom.config.json`ファイルを通じてプロジェクト固有の設定をサポートします。これにより以下が可能になります：

- worktreeの作成場所をカスタマイズ
- 新しいworktreeにファイルを自動的にコピー
- worktree作成後にコマンドを実行
- チームワークフローを標準化

## 設定ファイルの場所

`phantom.config.json`ファイルはリポジトリルートに配置する必要があります：

```
your-project/
├── .git/
├── phantom.config.json   # 設定ファイルをここに配置
├── package.json
└── src/
```

## 設定オプション

### 完全な設定スキーマ

```json
{
  "worktreesDirectory": "string (オプション)",
  "postCreate": {
    "copyFiles": ["ファイル", "パス", "の", "配列"],
    "commands": ["シェル", "コマンド", "の", "配列"]
  },
  "preDelete": {
    "commands": ["シェル", "コマンド", "の", "配列"]
  }
}
```

### worktreesDirectory

phantom worktreeが作成されるカスタムディレクトリを指定します。

**型**: `string`（オプション）

**デフォルト**: `.git/phantom/worktrees`

**説明**: デフォルトでは、PhantomはすべてのworktreeをGitディレクトリ内に作成します。このオプションを使用して、worktreeを別の場所に保存できます。

#### 相対パスの例

```json
{
  "worktreesDirectory": "../phantom-worktrees"
}
```

これにより以下の構造が作成されます：
```
parent-directory/
├── your-project/
│   ├── .git/
│   └── phantom.config.json
└── phantom-worktrees/
    ├── feature-1/
    ├── feature-2/
    └── bugfix-login/
```

#### 絶対パスの例

```json
{
  "worktreesDirectory": "/home/user/phantom-worktrees"
}
```

**使用例**：
- メインリポジトリの外部にworktreeを保持
- worktree用により高速なSSDを使用
- プロジェクト間でworktreeの場所を共有
- カスタム構造でworktreeを整理

### postCreate.copyFiles

現在のworktreeから新しく作成されたphantomにファイルを自動的にコピーします。

**型**: `string[]`（オプション）

**デフォルト**: `[]`

**説明**: 新しいphantomを作成する際にコピーするファイルのリスト。これは環境ファイル、ローカル設定、およびGitにコミットされていないその他のファイルに便利です。

#### 例

```json
{
  "postCreate": {
    "copyFiles": [
      ".env",
      ".env.local",
      "config/local.json",
      "certificates/dev.pem"
    ]
  }
}
```

**一般的な使用例**：
- 環境変数（`.env`ファイル）
- ローカル開発設定
- APIキーとシークレット
- SSL証明書
- データベース設定
- IDE設定

**注意事項**：
- パスはリポジトリルートからの相対パス
- 存在しないファイルは静かにスキップされます
- ディレクトリはサポートされていません（ファイルのみ）
- コマンドラインの`--copy-file`オプションを上書きします

### postCreate.commands

phantomを作成した後に自動的にシェルコマンドを実行します。

**型**: `string[]`（オプション）

**デフォルト**: `[]`

**説明**: 作成後に新しいphantomディレクトリで実行するコマンドのリスト。コマンドは順番に実行され、最初の失敗で停止します。

#### 例

```json
{
  "postCreate": {
    "commands": [
      "pnpm install",
      "pnpm build",
      "pnpm db:migrate",
      "echo 'Phantomの準備完了！'"
    ]
  }
}
```

**一般的な使用例**：
- 依存関係のインストール
- プロジェクトのビルド
- データベースマイグレーションの実行
- 設定ファイルの生成
- 開発環境のセットアップ
- バックグラウンドサービスの開始

**注意事項**：
- コマンドはphantomのディレクトリで実行されます
- 出力はリアルタイムで表示されます
- 最初のエラーで実行が停止します
- 依存するコマンドを連結するには`&&`を使用

### preDelete.commands

phantomを削除する前に自動的にシェルコマンドを実行します。

**型**: `string[]`（オプション）

**デフォルト**: `[]`

**説明**: 削除前にphantomディレクトリで実行するコマンドのリスト。これはサービスの停止、一時ファイルの削除、状態の保存などのクリーンアップ操作に便利です。

#### 例

```json
{
  "preDelete": {
    "commands": [
      "docker-compose down",
      "rm -rf temp",
      "echo 'phantomをクリーンアップ中...'"
    ]
  }
}
```

**一般的な使用例**：
- Dockerコンテナの停止
- 一時ファイルのクリーンアップ
- ログまたは状態の保存
- バックグラウンドプロセスの終了
- 生成されたファイルの削除
- ローカルデータのバックアップ

**注意事項**：
- コマンドはphantomのディレクトリで実行されます
- コマンドが失敗しても実行は継続されます
- 手動削除と強制削除の両方の前に実行されます
- 出力はリアルタイムで表示されます

## 例

### Web開発プロジェクト

```json
{
  "worktreesDirectory": "../phantoms",
  "postCreate": {
    "copyFiles": [
      ".env.local",
      ".env.development"
    ],
    "commands": [
      "npm install",
      "npm run build",
      "npm run db:setup"
    ]
  }
}
```

### Monorepoプロジェクト

```json
{
  "postCreate": {
    "copyFiles": [
      ".env",
      "packages/api/.env.local",
      "packages/web/.env.local"
    ],
    "commands": [
      "pnpm install",
      "pnpm -r build",
      "pnpm --filter api db:migrate"
    ]
  }
}
```

### 機械学習プロジェクト

```json
{
  "worktreesDirectory": "/mnt/fast-ssd/ml-phantoms",
  "postCreate": {
    "copyFiles": [
      "config/local.yaml",
      "credentials/gcp-key.json"
    ],
    "commands": [
      "python -m venv venv",
      "source venv/bin/activate && pip install -r requirements.txt",
      "source venv/bin/activate && python setup.py develop"
    ]
  }
}
```

### Dockerベースのプロジェクト

```json
{
  "postCreate": {
    "copyFiles": [
      ".env",
      "docker-compose.override.yml"
    ],
    "commands": [
      "docker-compose pull",
      "docker-compose build",
      "docker-compose run --rm app bundle install",
      "docker-compose run --rm app rails db:setup"
    ]
  },
  "preDelete": {
    "commands": [
      "docker-compose down -v",
      "docker system prune -f"
    ]
  }
}
```

### すべてのオプションを含む完全な例

```json
{
  "worktreesDirectory": "../phantoms",
  "postCreate": {
    "copyFiles": [
      ".env",
      ".env.local",
      "config/secrets.json"
    ],
    "commands": [
      "pnpm install",
      "pnpm build",
      "docker-compose up -d"
    ]
  },
  "preDelete": {
    "commands": [
      "docker-compose down",
      "rm -rf node_modules/.cache",
      "rm -rf tmp/*"
    ]
  }
}
```

## ベストプラクティス

### 1. バージョン管理

**推奨**: `phantom.config.json`をバージョン管理にコミット
```bash
git add phantom.config.json
git commit -m "Add phantom configuration"
```

**非推奨**: 設定に機密データを含める
```json
{
  "postCreate": {
    "commands": [
      "export API_KEY=secret123"  // これはしないでください！
    ]
  }
}
```

### 2. チームの標準化

すべてのチームメンバーで動作する設定を作成：

```json
{
  "postCreate": {
    "copyFiles": [
      ".env.example"  // コピー後に.envにリネーム
    ],
    "commands": [
      "cp .env.example .env",
      "npm install",
      "npm run setup"
    ]
  }
}
```

### 3. パフォーマンスの最適化

高速ストレージにworktreeを配置：

```json
{
  "worktreesDirectory": "/mnt/nvme/phantoms"
}
```

### 4. クロスプラットフォーム互換性

クロスプラットフォームコマンドを使用：

```json
{
  "postCreate": {
    "commands": [
      "npm install",         // どこでも動作
      "npm run build"        // npmにプラットフォームの違いを処理させる
    ]
  }
}
```

### 5. エラーハンドリング

コマンドにエラーチェックを追加：

```json
{
  "postCreate": {
    "commands": [
      "test -f .env || cp .env.example .env",
      "npm install || echo 'インストール失敗、続行します...'",
      "npm run build"
    ]
  }
}
```

## トラブルシューティング

### 設定が読み込まれない

1. ファイルの場所を確認（リポジトリルートにある必要があります）
2. JSON構文を検証：
   ```bash
   cat phantom.config.json | jq .
   ```
3. プロパティ名のタイプミスを確認

### コマンドが失敗する

1. まず手動でコマンドをテスト：
   ```bash
   phantom create test-phantom
   cd $(phantom where test-phantom)
   # ここでコマンドを実行
   ```

2. デバッグ出力を追加：
   ```json
   {
     "postCreate": {
       "commands": [
         "echo '現在のディレクトリ:' && pwd",
         "echo 'Nodeバージョン:' && node --version",
         "npm install"
       ]
     }
   }
   ```

### ファイルコピーの問題

1. ファイルパスがリポジトリルートからの相対パスであることを確認
2. ソースworktreeにファイルが存在することを確認
3. ファイルのパーミッションを確認

### パフォーマンスの問題

作成後のコマンドが遅い場合：

1. 重い操作をバックグラウンドに移動：
   ```json
   {
     "postCreate": {
       "commands": [
         "npm install",
         "nohup npm run build &"
       ]
     }
   }
   ```

2. より高速なパッケージマネージャーを使用：
   ```json
   {
     "postCreate": {
       "commands": [
         "pnpm install"  // npmより高速
       ]
     }
   }
   ```

## 高度なパターン

### 条件付きセットアップ

```json
{
  "postCreate": {
    "commands": [
      "[ -f package-lock.json ] && npm ci || npm install",
      "[ -f Gemfile.lock ] && bundle install || echo 'Gemfileなし'",
      "[ -d .git/hooks ] && npm run setup:hooks || true"
    ]
  }
}
```

### 環境固有の設定

phantom.config.jsonは環境変数を直接サポートしていませんが、コマンドを使用できます：

```json
{
  "postCreate": {
    "commands": [
      "[ \"$NODE_ENV\" = 'production' ] && npm run build:prod || npm run build:dev"
    ]
  }
}
```

### CI/CDとの統合

```json
{
  "worktreesDirectory": "../ci-phantoms",
  "postCreate": {
    "commands": [
      "npm ci",
      "npm run lint",
      "npm test"
    ]
  }
}
```

## まとめ

`phantom.config.json`ファイルは強力な自動化機能を提供します：

- **worktreesDirectory**: phantomの作成場所を制御
- **postCreate.copyFiles**: 環境セットアップを自動化
- **postCreate.commands**: セットアップコマンドを自動的に実行
- **preDelete.commands**: クリーンアップ操作を自動化

この設定システムは、チームが一貫した開発環境を維持し、新しいphantomを作成する際の手動セットアップ時間を削減するのに役立ちます。