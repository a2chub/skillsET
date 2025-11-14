# Code Review 例

## 例1: セキュリティ脆弱性の検出

### レビュー対象コード (JavaScript)

```javascript
app.get('/user/:id', (req, res) => {
  const userId = req.params.id;
  const query = `SELECT * FROM users WHERE id = ${userId}`;
  db.query(query, (err, results) => {
    res.json(results);
  });
});
```

### レビュー結果

**問題点:**
- 重要度: **Critical**
- カテゴリ: **Security**
- 場所: `api/users.js:15`

**問題:**
SQLインジェクションの脆弱性

**理由:**
ユーザー入力を直接SQLクエリに埋め込んでいるため、悪意のある入力により任意のSQLが実行される可能性があります。

**推奨修正:**
プリペアドステートメントを使用:

```javascript
app.get('/user/:id', (req, res) => {
  const userId = req.params.id;
  const query = 'SELECT * FROM users WHERE id = ?';
  db.query(query, [userId], (err, results) => {
    if (err) {
      return res.status(500).json({ error: 'Database error' });
    }
    res.json(results);
  });
});
```

## 例2: パフォーマンス改善

### レビュー対象コード (Python)

```python
def find_duplicates(items):
    duplicates = []
    for i in range(len(items)):
        for j in range(i + 1, len(items)):
            if items[i] == items[j] and items[i] not in duplicates:
                duplicates.append(items[i])
    return duplicates
```

### レビュー結果

**問題点:**
- 重要度: **High**
- カテゴリ: **Performance**

**問題:**
O(n²) の計算量

**理由:**
ネストしたループにより、大きなリストで非常に遅くなります。

**推奨修正:**
セットを使用した O(n) アルゴリズム:

```python
def find_duplicates(items):
    seen = set()
    duplicates = set()
    for item in items:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)
    return list(duplicates)
```

## 例3: コード品質改善

### レビュー対象コード (TypeScript)

```typescript
function processData(d: any): any {
  if (d) {
    const r = d.x * 2 + d.y;
    return r;
  }
}
```

### レビュー結果

**問題点:**
- 重要度: **Medium**
- カテゴリ: **Code Quality**

**問題:**
1. 型が `any` で型安全性がない
2. 変数名が不明瞭
3. エラーハンドリングが不十分

**推奨修正:**

```typescript
interface DataPoint {
  x: number;
  y: number;
}

function processData(data: DataPoint | null): number {
  if (!data) {
    throw new Error('Data cannot be null');
  }

  const result = data.x * 2 + data.y;
  return result;
}
```

**改善点:**
- 明確な型定義
- わかりやすい変数名
- 適切なエラーハンドリング
