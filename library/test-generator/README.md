# Test Generator Skill

テストコード生成と テスト戦略を支援するスキルです。

## 概要

既存のコードを分析し、包括的なテストコードを自動生成します。テスト駆動開発(TDD)もサポートします。

## 機能

### 1. ユニットテスト生成

関数やクラス単位のテストを生成:

```javascript
// 対象コード
function add(a, b) {
  return a + b;
}

// 生成されるテスト
describe('add', () => {
  test('should add two positive numbers', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('should handle negative numbers', () => {
    expect(add(-2, 3)).toBe(1);
  });

  test('should handle zero', () => {
    expect(add(0, 5)).toBe(5);
  });
});
```

### 2. 統合テスト生成

システム全体やコンポーネント間のテスト:

- RESTful APIのテスト
- GraphQL クエリのテスト
- データベース操作のテスト
- Webページのテスト(E2E)

### 3. テストデータ生成

リアルなテストデータとモック:

```javascript
// ユーザーモックデータ
const mockUser = {
  id: 1,
  name: 'Test User',
  email: 'test@example.com',
  createdAt: '2024-01-01T00:00:00Z'
};

// API レスポンスモック
const mockApiResponse = {
  status: 200,
  data: { success: true, user: mockUser }
};
```

### 4. テストケース設計

機能に対する網羅的なテストケース一覧:

- 正常系シナリオ
- 異常系シナリオ
- 境界値テスト
- セキュリティテスト

## 使用方法

### 基本的な使い方

```
"この関数のテストを書いて"
"users.ts のテストコードを生成して"
```

### テストフレームワーク指定

```
"Jest を使ってこの関数のテストを書いて"
"pytest でテストケースを作成して"
```

### TDD モード

```
"calculateDiscount 関数を実装したい。まずテストを書いて"
```

## テストの種類

### ユニットテスト
- 対象: 個別の関数やメソッド
- 速度: 非常に高速
- 依存: モック/スタブで分離

### 統合テスト
- 対象: コンポーネント間の連携
- 速度: 中程度
- 依存: 一部実物を使用

### E2Eテスト
- 対象: アプリケーション全体
- 速度: 低速
- 依存: 実環境に近い構成

## テストカバレッジ

目指すべきカバレッジ:
- **クリティカル部分**: 100%
- **ビジネスロジック**: 80-90%
- **UIコード**: 60-70%
- **設定ファイル等**: カバレッジ不要

## ベストプラクティス

### 1. テストの構造

```
describe('機能名', () => {
  // 共通のセットアップ
  beforeEach(() => {
    // 初期化処理
  });

  describe('特定の条件', () => {
    test('期待される動作', () => {
      // テストコード
    });
  });
});
```

### 2. 良いテストの特徴

- **F.I.R.S.T 原則**
  - Fast: 高速
  - Independent: 独立
  - Repeatable: 再現可能
  - Self-validating: 自己検証
  - Timely: タイムリー

### 3. テスト命名

わかりやすく具体的に:

```
✅ Good: test_withdraw_withInsufficientFunds_throwsError
❌ Bad: test_withdraw_error
```

## Tips

### モックの使い分け

- **Stub**: 決まった値を返す
- **Mock**: 呼び出しを検証
- **Spy**: 実装を保持しつつ監視
- **Fake**: 簡易実装

### テストの保守

- DRY原則をテストにも適用
- ヘルパー関数で共通処理を抽出
- テストデータは fixtures に分離
- 定期的にテストをリファクタリング

## サンプル

詳細な使用例は `examples/` ディレクトリを参照:
- `unit-test-examples.md`: ユニットテストの例
- `integration-test-examples.md`: 統合テストの例
- `mock-data-examples.md`: モックデータの例
