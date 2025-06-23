# テクノロジースタック

[English](./Architecture-Technology-Stack.md) | **日本語**

このドキュメントでは、Phantomで使用されている言語、フレームワーク、ツール、テクノロジーについて詳しく説明します。

## コアテクノロジー

### 言語とランタイム

#### TypeScript

- **バージョン**: 5.8.3
- **ターゲット**: ES2023
- **モジュールシステム**: ESモジュール（ESM）
- **型チェック**: Strictモード有効

使用している主なTypeScript機能：
- 厳密なnullチェック
- 型推論
- Resultパターン用のユニオン型
- テスト用のモジュール拡張

#### Node.js

ソース: [package.json#L36](https://github.com/aku11i/phantom/blob/main/package.json#L36)

- **最小バージョン**: v22.0.0
- **使用機能**:
  - ネイティブESモジュール
  - 組み込みテストランナー
  - ネイティブモジュールモッキング
  - 子プロセス管理

### ランタイム依存関係

Phantomのコアパッケージは**ランタイム依存関係ゼロ**を維持しています。ただし、統合パッケージには必要最小限の依存関係があります：

#### コアパッケージ（ゼロ依存）
- `@aku11i/phantom-cli`
- `@aku11i/phantom-core`
- `@aku11i/phantom-git`
- `@aku11i/phantom-process`
- `@aku11i/phantom-shared`

#### 統合パッケージ
- `@aku11i/phantom-github`:
  - `@octokit/rest`: GitHub API統合
- `@aku11i/phantom-mcp`:
  - `@modelcontextprotocol/sdk`: MCP実装
  - `zod`: スキーマ検証

このアプローチにより：
- コア機能は高速でセキュア
- オプション機能は必要に応じて有効化
- 最小限の攻撃面

## ビルドツール

### tsup

- **目的**: TypeScriptバンドラー（esbuildベース）
- **バージョン**: 8.3.5
- **用途**: 各パッケージのビルド

ビルド設定：
```typescript
{
  entry: ["src/index.ts"],
  format: ["esm"],
  platform: "node",
  target: "node22",
  sourcemap: true,
  clean: true,
  dts: true  // 型定義ファイルを生成
}
```

### pnpm workspaces

- **目的**: Monorepo管理
- **設定**: `pnpm-workspace.yaml`
- **パッケージ**:
  ```yaml
  packages:
    - "packages/*"
  ```

## コード品質ツール

### Biome

ソース: [biome.json](https://github.com/aku11i/phantom/blob/main/biome.json)

- **バージョン**: 1.9.4
- **目的**: 高速フォーマッターとリンター
- **置き換え**: ESLint + Prettier

設定のハイライト：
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

従来のツールに対する利点：
- ESLintより10-20倍高速
- フォーマットとリンティングの単一ツール
- パフォーマンスのためRustで記述
- 優れたTypeScriptサポート

## パッケージ管理

### pnpm

- **バージョン**: 10.8.1以上
- **目的**: Monorepoパッケージ管理

#### Monorepo構造
```
phantom/
├── packages/
│   ├── cli/
│   ├── core/
│   ├── git/
│   ├── github/
│   ├── mcp/
│   ├── process/
│   └── shared/
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

利点：
- ワークスペース間の自動リンク
- 共有依存関係の最適化
- 並列ビルドサポート
- 厳密な依存関係バージョン管理

## 開発依存関係

### 型定義

- **@types/node**: v22.10.7
  - Node.js API型定義
  - TypeScript IntelliSenseを有効化

### テストツール

組み込みNode.jsテストランナー：
- 外部テストフレームワークなし
- ネイティブモジュールモッキング
- 組み込みアサーション
- 並列テスト実行

### 追加の開発ツール

- **concurrently**: 並列タスク実行
- **tsx**: TypeScript実行（開発時）
- **terser**: ビルド最適化

## バージョン管理とコラボレーション

### Git

- **バージョン**: 2.5.0+（worktreeサポート用）
- **用途**: コア機能はGit CLIに依存
- **使用機能**:
  - Worktree管理
  - ブランチ操作
  - リポジトリ情報

### GitHub

- **課題追跡**: GitHub Issues
- **コードレビュー**: GitHub Pull Requests
- **CI/CD**: GitHub Actions
- **パッケージレジストリ**: GitHub経由のnpm

## CI/CDパイプライン

### GitHub Actions

ワークフロー：
- **Node.jsバージョン**: v22、v24
- **オペレーティングシステム**: Linux、macOS、Windows

#### ビルドプロセス
```yaml
- pnpm install
- pnpm build        # 全パッケージをビルド
- pnpm typecheck   # 型チェック
- pnpm lint        # Biome lint
- pnpm test        # 全テストを実行
```

#### リリースプロセス
- 自動バージョニング
- npm公開（全パッケージ）
- GitHub Releasesへの公開

## アーキテクチャパターン

### 関数型プログラミング

- エラーハンドリング用のResult型
- 可能な限り純粋関数
- 不変データ構造
- 関数合成

### オブジェクト指向設計

- SOLID原則
- モジュールごとの単一責任
- 依存性注入パターン
- インターフェース分離

### 使用されているデザインパターン

1. **Resultパターン**: 明示的なエラーハンドリング
2. **Builderパターン**: コマンド構築
3. **Strategyパターン**: コマンドハンドラー
4. **Facadeパターン**: Git操作ラッパー

## ファイルシステム構造

### パッケージ編成

```
packages/
├── cli/              # @aku11i/phantom-cli
│   ├── src/
│   │   ├── bin/      # CLIエントリーポイント
│   │   └── handlers/ # コマンドハンドラー
│   └── dist/
├── core/             # @aku11i/phantom-core
│   ├── src/
│   │   ├── worktree/ # Worktree管理
│   │   └── config/   # 設定管理
│   └── dist/
├── git/              # @aku11i/phantom-git
│   ├── src/
│   │   └── libs/     # Git操作
│   └── dist/
├── github/           # @aku11i/phantom-github
├── mcp/              # @aku11i/phantom-mcp
├── process/          # @aku11i/phantom-process
└── shared/           # @aku11i/phantom-shared
```

### ビルド出力

各パッケージは独自の`dist/`ディレクトリを持ちます：
```
packages/cli/dist/
├── index.js          # メインエクスポート
├── index.d.ts        # 型定義
└── index.js.map      # ソースマップ
```

## パフォーマンス特性

### 起動パフォーマンス

- **コールドスタート**: ~50ms
- **要因**:
  - 依存関係ゼロ
  - バンドルされた実行可能ファイル
  - 最小限の初期化

### メモリ使用量

- **基本メモリ**: ~30MB
- **スケーラビリティ**: worktree数に対して線形
- **バックグラウンドプロセスなし**: アイドル時メモリゼロ

### ビルドパフォーマンス

- **フルビルド**: <1秒（esbuild）
- **型チェック**: ~2秒
- **テストスイート**: ~1秒

## セキュリティに関する考慮事項

### 入力検証

- コマンド引数のサニタイズ
- パストラバーサル防止
- シェルインジェクション保護

### プロセス分離

- 制御された環境変数
- 明示的なシェル呼び出し
- evalや動的実行なし

### 依存関係のセキュリティ

- ランタイム依存関係ゼロ = 最小限の攻撃面
- 開発依存関係は定期的に更新
- CIパイプラインでnpm audit

## プラットフォームサポート

### オペレーティングシステム

- **macOS**: フルサポート
- **Linux**: フルサポート
- **Windows**: フルサポート（Git Bash使用）

### シェルサポート

- **bash**: プライマリサポート
- **zsh**: 完全互換性
- **fish**: 完全互換性
- **PowerShell**: 基本的な互換性

## 将来のテクノロジーに関する考慮事項

### 実装済み機能

1. **設定管理** ✅
   - `phantom.config.json`サポート
   - Zodによるスキーマ検証
   - 型安全な設定

2. **AI統合** ✅
   - MCP（Model Context Protocol）サポート
   - AIアシスタント向けツール

3. **GitHub統合** ✅
   - PR/Issueの直接チェックアウト
   - GitHub API統合

### 潜在的な追加機能

1. **プラグインシステム**
   - 動的パッケージローディング
   - サードパーティ拡張

2. **パフォーマンス監視**
   - OpenTelemetry統合
   - 使用状況メトリクス

3. **追加の統合**
   - GitLab API
   - Bitbucket API
   - その他のVCSプラットフォーム

### テクノロジー原則

1. **依存関係を最小限に**: すべての依存関係は負債
2. **パフォーマンス優先**: 高速なツールを選択
3. **開発者体験**: 優れたツーリング
4. **型安全性**: TypeScriptを最大限活用
5. **モダン標準**: 最新の安定機能を使用

## 代替案との比較

### vs. Git Worktree直接使用

| 機能 | Git Worktree | Phantom |
|---------|--------------|---------|
| 学習曲線 | 急 | 緩やか |
| コマンド | 複雑 | シンプル |
| 命名 | パス | 名前 |
| 統合 | 手動 | 自動化 |

### vs. Git Clone

| 側面 | Git Clone | Phantom |
|--------|-----------|---------|
| ディスク使用量 | 高 | 低 |
| セットアップ時間 | 遅い | 高速 |
| 共有履歴 | なし | あり |
| コンテキスト切り替え | 手動 | 即座 |

## まとめ

Phantom v2.0のテクノロジースタックは以下を提供するよう設計されています：

1. **モジュラー性**: Monorepoによる明確なパッケージ分離
2. **パフォーマンス**: コアパッケージのゼロ依存による高速実行
3. **拡張性**: 統合パッケージによる機能追加
4. **型安全性**: TypeScriptとZodによる堅牢な型システム
5. **開発者体験**: モダンなツーリングとワークフロー
6. **保守性**: 明確な責任分離とテスト可能性

Monorepoアーキテクチャ、TypeScript、pnpmワークスペースの組み合わせにより、拡張可能で保守しやすく、高性能なGit worktree管理ツールが実現されています。