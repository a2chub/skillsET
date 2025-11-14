# skillsET 使用ガイド

Claude Code スキルライブラリの詳細な使用方法とベストプラクティスガイドです。

## 目次

1. [スキルとは](#スキルとは)
2. [セットアップ](#セットアップ)
3. [スキルの使い方](#スキルの使い方)
4. [スキルの作成方法](#スキルの作成方法)
5. [ベストプラクティス](#ベストプラクティス)
6. [トラブルシューティング](#トラブルシューティング)

## スキルとは

**スキル**は、Claude Codeの機能を拡張するモジュール化されたパッケージです。

### スキルの特徴

- **モデル起動**: ユーザーではなく、Claudeが自動的に判断して使用
- **モジュール化**: 特定の機能に特化した独立したパッケージ
- **再利用可能**: 複数のプロジェクトで使い回せる
- **カスタマイズ可能**: プロジェクトに合わせて調整可能

### スキル vs スラッシュコマンド

| 項目 | スキル | スラッシュコマンド |
|------|--------|-------------------|
| 起動方法 | Claudeが自動判断 | ユーザーが明示的に実行 |
| 用途 | 継続的な支援機能 | 特定のワークフロー |
| 配置場所 | `.claude/skills/` | `.claude/commands/` |

## セットアップ

### 方法1: リポジトリ全体を使う

このリポジトリをクローンして使用:

```bash
# リポジトリをクローン
git clone https://github.com/yourusername/skillsET.git
cd skillsET

# Claude Codeを起動
# .claude/skills/ 内のスキルが自動的に認識されます
```

### 方法2: 個別プロジェクトにコピー

必要なスキルだけをプロジェクトにコピー:

```bash
# 自分のプロジェクトに移動
cd ~/your-project

# スキルディレクトリを作成
mkdir -p .claude/skills

# 必要なスキルをコピー
cp -r ~/skillsET/library/data-analysis .claude/skills/
cp -r ~/skillsET/library/code-review .claude/skills/
```

### 方法3: シンボリックリンク (上級者向け)

スキルライブラリを一箇所で管理:

```bash
# プロジェクトのスキルディレクトリからリンク
ln -s ~/skillsET/library/data-analysis ~/your-project/.claude/skills/data-analysis
```

## スキルの使い方

### 基本的な使用

スキルは自動的に起動されます。特別な操作は不要:

```
# 例: data-analysisスキルが起動される
"このsales.csvファイルを分析して"

# 例: code-reviewスキルが起動される
"このコードをレビューして"

# 例: documentationスキルが起動される
"このプロジェクトのREADMEを作って"
```

### スキルの確認

有効なスキルを確認:

```bash
# .claude/skills/ 内のスキルを確認
ls -la .claude/skills/

# 各スキルのSKILL.mdを確認
cat .claude/skills/data-analysis/SKILL.md
```

### スキルの無効化

スキルを一時的に無効にする:

```bash
# スキルフォルダーをリネーム(先頭に_をつける)
mv .claude/skills/data-analysis .claude/skills/_data-analysis

# または削除
rm -rf .claude/skills/data-analysis
```

## スキルの作成方法

### ステップ1: 基本構造の作成

```bash
# library/内に新しいスキルフォルダーを作成
mkdir -p library/my-skill

# テンプレートをコピー(テンプレートがある場合)
cp library/_template/SKILL.md library/my-skill/
```

### ステップ2: SKILL.md の作成

最小限の`SKILL.md`:

```markdown
---
name: my-skill
description: このスキルの簡潔な説明。どんな時に使うべきか。
---

# My Skill

## このスキルが実行すること

1. 機能1の説明
2. 機能2の説明
3. 機能3の説明

## 使用例

- "〜して" → このスキルが起動
- "〜を作って" → このスキルが起動
```

### ステップ3: YAMLフロントマター

必須項目:

- **name**: スキル名(小文字、英数字、ハイフン、最大64文字)
- **description**: スキルの説明(最大1024文字)

オプション項目:

- **allowed-tools**: 使用可能なツールのリスト

```yaml
---
name: my-skill
description: 具体的で明確な説明。トリガーワードを含める。
allowed-tools:
  - Read
  - Write
  - Bash
---
```

### ステップ4: 補助ファイルの追加(オプション)

```bash
# README.md: ユーザー向け詳細説明
touch library/my-skill/README.md

# examples/: 使用例
mkdir library/my-skill/examples
touch library/my-skill/examples/usage.md

# templates/: テンプレートファイル
mkdir library/my-skill/templates
```

### ステップ5: テストとデバッグ

```bash
# スキルを.claude/skills/にコピー
cp -r library/my-skill .claude/skills/

# Claude Codeを再起動
# スキルが期待通り動作するかテスト
```

## ベストプラクティス

### スキル設計

#### 1. 単一責任の原則
❌ 悪い例: `data-and-testing-skill` (複数の責任)
✅ 良い例: `data-analysis` と `test-generator` (個別のスキル)

#### 2. 明確なdescription

```yaml
# ❌ 悪い例
description: データを扱うスキル

# ✅ 良い例
description: CSV、JSON、Excelファイルの分析、統計情報の抽出、データ可視化の提案。ユーザーがデータを分析したい、統計を出したい時に使用。
```

トリガーワードを含める:
- "データを分析"
- "統計"
- "CSV"
- "Excel"

#### 3. 段階的情報開示

```markdown
---
name: my-skill
description: 簡潔な説明
---

# 基本的な指示

詳細な指示はここに...

## 補助ファイルの参照

さらに詳しい情報が必要な場合は、
`examples/advanced-usage.md` を参照してください。
```

### ファイル構成

推奨構造:

```
my-skill/
├── SKILL.md              # 必須: スキル定義
├── README.md             # 推奨: ユーザー向け説明
├── examples/             # オプション: 使用例
│   ├── basic.md
│   └── advanced.md
├── templates/            # オプション: テンプレート
│   └── output-template.md
└── resources/            # オプション: その他のリソース
    └── reference.md
```

### セキュリティ

#### ツール制限

セキュリティが重要なスキルでは、使用可能なツールを制限:

```yaml
---
name: secure-skill
description: セキュアな操作用スキル
allowed-tools:
  - Read
  - Grep
  # Write や Bash は含めない
---
```

#### 機密情報の扱い

- ❌ スキル内に機密情報をハードコードしない
- ✅ 環境変数や設定ファイルから読み込む
- ✅ `.gitignore` に機密ファイルを追加

### パフォーマンス

#### 1. 効率的なファイル読み込み

```markdown
# ❌ 悪い例: すべてを SKILL.md に記述
---
name: my-skill
---

# 5000行の詳細な指示...
```

```markdown
# ✅ 良い例: 必要に応じて参照
---
name: my-skill
---

# 基本指示

詳細は `detailed-instructions.md` を参照
```

#### 2. スキルの数

- プロジェクトあたり3-10個が適切
- 多すぎると起動判断が遅くなる可能性

## トラブルシューティング

### スキルが認識されない

**チェック項目:**

1. ディレクトリ構造を確認
   ```bash
   ls -la .claude/skills/my-skill/SKILL.md
   ```

2. YAML frontmatterの形式を確認
   ```yaml
   ---
   name: my-skill
   description: 説明
   ---
   ```
   - `---` で囲まれているか
   - インデントは正しいか
   - name と description があるか

3. Claude Code を再起動

### スキルが起動しない

**原因:**
- description が不明瞭
- トリガーワードが不足

**解決策:**
```yaml
# descriptionを具体的に
description: より具体的な説明。「データ分析」「CSV」「統計」などのキーワードを含む。ユーザーが〜したい時に使用。
```

### スキルが期待通り動作しない

**デバッグ方法:**

1. SKILL.md の指示を明確にする
2. 段階的にテスト
3. 例を豊富に含める

## 次のステップ

- [README](../README.md) でスキル一覧を確認
- [example-skill](../.claude/skills/example-skill/) でサンプルを確認
- [library/](../library/) で実用的なスキルを参照
- 自分のスキルを作成してこのリポジトリに貢献!

## 参考リンク

- [Claude Code Skills 公式ドキュメント](https://code.claude.com/docs/en/skills)
- [Claude Code 公式サイト](https://claude.com/code)
