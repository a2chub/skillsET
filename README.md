# skillsET - Claude Code スキルライブラリ

Claude Code用のスキルセット管理リポジトリです。様々なスキルを育成・保存し、必要に応じて個別プロジェクトにコピーして使用できます。

## 📁 ディレクトリ構造

```
skillsET/
├── README.md              # このファイル
├── docs/                  # 使用ガイドとドキュメント
│   └── usage-guide.md
├── .claude/
│   └── skills/           # すぐに試せるサンプルスキル
│       └── example-skill/
└── library/              # スキルライブラリ(詳細版)
    ├── data-analysis/    # データ分析スキル
    ├── documentation/    # ドキュメント作成スキル
    ├── code-review/      # コードレビュースキル
    └── test-generator/   # テスト生成スキル
```

## 🎯 スキル一覧

### すぐに使えるスキル (.claude/skills/)
- **example-skill** - スキル作成のサンプル実装

### スキルライブラリ (library/)

#### 📊 data-analysis
データ分析やデータ処理に特化したスキル
- CSV/JSON/Excelファイルの分析
- 統計情報の抽出と可視化

#### 📝 documentation
ドキュメント作成を支援するスキル
- API仕様書の生成
- README作成
- コードドキュメントの自動生成

#### 🔍 code-review
コードレビューを支援するスキル
- セキュリティチェック
- ベストプラクティスの確認
- パフォーマンス最適化の提案

#### 🧪 test-generator
テストコード生成スキル
- ユニットテストの生成
- テストケースの提案
- モックデータの作成

## 🚀 使い方

### 1. リポジトリ全体を使う場合
このリポジトリをクローンして、`.claude/skills/`内のスキルがすぐに使えます。

```bash
git clone <repository-url>
cd skillsET
# Claude Codeを起動すると自動的にスキルが認識されます
```

### 2. 個別プロジェクトにコピーして使う場合

必要なスキルを選んでプロジェクトにコピー:

```bash
# プロジェクトディレクトリに移動
cd your-project/

# スキルディレクトリを作成
mkdir -p .claude/skills/

# 必要なスキルをコピー
cp -r /path/to/skillsET/library/data-analysis .claude/skills/
```

### 3. 新しいスキルを作成する場合

テンプレートを使って新規スキルを作成できます:

```bash
# library/内にテンプレートがあります
cp -r library/_template library/your-new-skill
# SKILL.mdを編集してスキルをカスタマイズ
```

## 📚 詳細ドキュメント

- [使用ガイド](docs/usage-guide.md) - 詳しい使い方とベストプラクティス
- [スキルの作り方](docs/usage-guide.md#スキルの作成方法) - 新しいスキルの作成手順

## ⚙️ スキルの構造

各スキルは以下の構造を持ちます:

```
skill-name/
├── SKILL.md           # 必須: スキルの定義とメイン指示
├── README.md          # オプション: スキルの詳細説明
├── examples/          # オプション: 使用例
└── templates/         # オプション: テンプレートファイル
```

### SKILL.md の例

```markdown
---
name: skill-name
description: このスキルの説明と、どのような時に使うべきか
---

# スキルの詳細な指示

ここにClaudeに実行してほしい具体的な指示を書きます。
```

## 🤝 貢献

新しいスキルを追加したい場合は:

1. `library/`内に新しいスキルフォルダーを作成
2. 必須の`SKILL.md`ファイルを作成
3. 必要に応じてサポートファイルを追加
4. このREADMEのスキル一覧に追加

## 📄 ライセンス

このリポジトリのスキルは自由に使用・改変できます。

## 🔗 参考リンク

- [Claude Code Skills 公式ドキュメント](https://code.claude.com/docs/en/skills)
- [Claude Code ドキュメント](https://docs.claude.com/en/docs/claude-code)
