# ユニットテスト生成例

## 例1: 基本的な関数のテスト

### 対象コード (TypeScript)

```typescript
export function calculateDiscount(
  price: number,
  discountPercent: number
): number {
  if (price < 0 || discountPercent < 0 || discountPercent > 100) {
    throw new Error('Invalid input');
  }
  return price * (1 - discountPercent / 100);
}
```

### 生成されるテスト (Jest)

```typescript
import { calculateDiscount } from './discount';

describe('calculateDiscount', () => {
  describe('正常系', () => {
    test('10%の割引を正しく計算', () => {
      expect(calculateDiscount(100, 10)).toBe(90);
    });

    test('50%の割引を正しく計算', () => {
      expect(calculateDiscount(200, 50)).toBe(100);
    });

    test('0%の割引を正しく計算', () => {
      expect(calculateDiscount(100, 0)).toBe(100);
    });

    test('100%の割引を正しく計算', () => {
      expect(calculateDiscount(100, 100)).toBe(0);
    });
  });

  describe('異常系', () => {
    test('負の価格でエラーをスロー', () => {
      expect(() => calculateDiscount(-10, 10)).toThrow('Invalid input');
    });

    test('負の割引率でエラーをスロー', () => {
      expect(() => calculateDiscount(100, -10)).toThrow('Invalid input');
    });

    test('100を超える割引率でエラーをスロー', () => {
      expect(() => calculateDiscount(100, 101)).toThrow('Invalid input');
    });
  });

  describe('境界値', () => {
    test('価格が0の場合', () => {
      expect(calculateDiscount(0, 10)).toBe(0);
    });

    test('非常に大きな金額', () => {
      expect(calculateDiscount(1000000, 10)).toBe(900000);
    });

    test('小数点を含む価格', () => {
      expect(calculateDiscount(99.99, 10)).toBeCloseTo(89.991, 2);
    });
  });
});
```

## 例2: クラスのテスト

### 対象コード (Python)

```python
class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, name: str, price: float, quantity: int = 1):
        self.items.append({
            'name': name,
            'price': price,
            'quantity': quantity
        })

    def get_total(self) -> float:
        return sum(item['price'] * item['quantity'] for item in self.items)

    def clear(self):
        self.items = []
```

### 生成されるテスト (pytest)

```python
import pytest
from shopping_cart import ShoppingCart

class TestShoppingCart:
    @pytest.fixture
    def cart(self):
        """各テストで新しいカートを作成"""
        return ShoppingCart()

    def test_new_cart_is_empty(self, cart):
        """新しいカートは空であること"""
        assert len(cart.items) == 0
        assert cart.get_total() == 0

    def test_add_single_item(self, cart):
        """単一アイテムを追加できること"""
        cart.add_item('Apple', 1.50)
        assert len(cart.items) == 1
        assert cart.get_total() == 1.50

    def test_add_multiple_items(self, cart):
        """複数アイテムを追加できること"""
        cart.add_item('Apple', 1.50, 2)
        cart.add_item('Banana', 0.80, 3)
        assert len(cart.items) == 2
        assert cart.get_total() == pytest.approx(5.40)

    def test_add_item_with_quantity(self, cart):
        """数量指定でアイテムを追加できること"""
        cart.add_item('Orange', 2.00, 5)
        assert cart.get_total() == 10.00

    def test_clear_cart(self, cart):
        """カートをクリアできること"""
        cart.add_item('Apple', 1.50)
        cart.add_item('Banana', 0.80)
        cart.clear()
        assert len(cart.items) == 0
        assert cart.get_total() == 0

    def test_get_total_empty_cart(self, cart):
        """空のカートの合計は0であること"""
        assert cart.get_total() == 0

    @pytest.mark.parametrize('name,price,quantity,expected', [
        ('Item1', 10.0, 1, 10.0),
        ('Item2', 5.5, 2, 11.0),
        ('Item3', 3.33, 3, 9.99),
    ])
    def test_various_prices_and_quantities(self, cart, name, price, quantity, expected):
        """様々な価格と数量の組み合わせをテスト"""
        cart.add_item(name, price, quantity)
        assert cart.get_total() == pytest.approx(expected)
```

## 例3: 非同期関数のテスト

### 対象コード (JavaScript)

```javascript
export async function fetchUserData(userId) {
  const response = await fetch(`/api/users/${userId}`);
  if (!response.ok) {
    throw new Error('User not found');
  }
  return response.json();
}
```

### 生成されるテスト (Jest with mocks)

```javascript
import { fetchUserData } from './api';

// グローバルfetchをモック
global.fetch = jest.fn();

describe('fetchUserData', () => {
  beforeEach(() => {
    // 各テスト前にモックをリセット
    fetch.mockClear();
  });

  test('should fetch user data successfully', async () => {
    const mockUser = { id: 1, name: 'John Doe' };

    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => mockUser,
    });

    const result = await fetchUserData(1);

    expect(fetch).toHaveBeenCalledWith('/api/users/1');
    expect(result).toEqual(mockUser);
  });

  test('should throw error when user not found', async () => {
    fetch.mockResolvedValueOnce({
      ok: false,
    });

    await expect(fetchUserData(999)).rejects.toThrow('User not found');
  });

  test('should handle network errors', async () => {
    fetch.mockRejectedValueOnce(new Error('Network error'));

    await expect(fetchUserData(1)).rejects.toThrow('Network error');
  });
});
```

## テストカバレッジの確認

```bash
# Jest
npm test -- --coverage

# pytest
pytest --cov=. --cov-report=html
```

カバレッジレポートで、テストされていない箇所を特定し、追加テストを作成します。
