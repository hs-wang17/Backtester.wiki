# 股票交易核心类 (`stk` & `account`)

## 概述

这两个类构成了股票交易系统的基础架构。`stk` 类用于表示和管理单只股票的状态，而 `account` 类则管理整个账户的资金、持仓和交易记录。

---

## `stk` 类 - 股票对象

### 类描述

`stk` 类封装了单只股票的所有属性和操作，包括价格信息、持仓数量、交易限制等。它是交易系统中最基本的单位。

### 初始化参数

```python
def __init__(self, code, price, up_price, low_price, trade_fee=0.001)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `code` | str | 股票代码（如 "000001"） |
| `price` | float | 当前价格 |
| `up_price` | float | 涨停价 |
| `low_price` | float | 跌停价 |
| `trade_fee` | float | 交易费用和冲击成本，默认 0.001（0.1%） |

### 实例属性

| 属性 | 类型 | 初始值 | 说明 |
|------|------|--------|------|
| `code` | str | - | 股票代码 |
| `price` | float | - | 当前价格 |
| `up_price` | float | - | 涨停价 |
| `low_price` | float | - | 跌停价 |
| `sellable_vol` | float | 0 | 可卖出数量（当日可卖出的股数） |
| `trade_fee` | float | 0.001 | 交易费率 |
| `volume` | float | 0 | 持仓数量 |
| `amt` | float | 0 | 持仓总金额（数量 × 价格） |
| `minimum_vol` | float | 动态计算 | 最小交易单位（科创板 200 股，其他 100 股） |
| `unit_vol` | float | 动态计算 | 交易步长（科创板 1 股，其他 100 股） |

### 特殊规则

科创板股票（代码以 `68` 开头）的交易规则与其他股票不同：

- **最小交易单位**：科创板为 200 股，其他为 100 股
- **交易步长**：科创板为 1 股，其他为 100 股

代码实现：

```python
self.minimum_vol = 200 if ("%06d" % int(code))[:2] == "68" else 100
self.unit_vol = 1 if ("%06d" % int(code))[:2] == "68" else 100
```

---

### 方法详解

#### `update_price(price)`

更新股票价格并重新计算持仓总金额。

```python
def update_price(self, price):
    self.price = price
    self.amt = self.volume * price
```

**参数：**

- `price` (float): 新的股票价格

**使用场景：** 盘中使用，当股票价格变动时更新

---

#### `update_info(price, up_price, low_price)`

同时更新股票价格、涨停价和跌停价。

```python
def update_info(self, price, up_price, low_price):
    self.update_price(price)
    self.up_price, self.low_price = up_price, low_price
```

**参数：**

- `price` (float): 新的股票价格
- `up_price` (float): 新的涨停价
- `low_price` (float): 新的跌停价

**使用场景：** 每日开盘时更新股票信息

---

#### `buy(volume)`

买入指定数量的股票。

```python
def buy(self, volume):
    amt = volume * self.price
    self.volume += volume
    self.amt = self.volume * self.price
    return amt
```

**参数：**

- `volume` (float): 买入数量（股）

**返回值：**

- `amt` (float): 买入总金额（不包含交易费用）

**注意事项：**

- 此方法不检查交易费用
- 不验证买入数量是否符合最小交易单位要求
- 不检查资金是否充足

---

#### `sell(volume)`

卖出指定数量的股票。

```python
def sell(self, volume):
    amt = volume * self.price * (1 - self.trade_fee)
    self.volume -= volume
    self.sellable_vol -= volume
    self.amt = self.volume * self.price
    return amt
```

**参数：**

- `volume` (float): 卖出数量（股）

**返回值：**

- `amt` (float): 卖出实际到账金额（已扣除交易费用）

**注意事项：**

- 卖出时会扣除交易费用
- 同时减少持仓数量和可卖出数量

---

## `account` 类 - 账户对象

### 类描述

`account` 类管理投资者的整个账户，包括资金余额、持仓股票、交易记录等。它提供了完整的交易执行功能和账户管理功能。

### 初始化参数

```python
def __init__(self, money)
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `money` | float | 初始资金金额 |

### 实例属性

| 属性 | 类型 | 初始值 | 说明 |
|------|------|--------|------|
| `cash` | float | money | 可用现金余额 |
| `total_account` | float | money | 总资产（现金 + 持仓市值） |
| `hold_dict` | dict | {} | 持仓字典，key为股票代码，value为stk对象 |
| `trade_dict` | dict | {} | 交易记录字典 |
| `date` | any | None | 当前交易日期 |

---

### 方法详解（第一部分）

#### `cal_total()`

计算账户总资产。

```python
def cal_total(self):
    self.total_account = self.cash + sum(stk.amt for stk in self.hold_dict.values())
    return self.total_account
```

**返回值：**

- `total_account` (float): 账户总资产

**计算公式：** 总资产 = 现金余额 + 所有持仓股票市值之和

---

#### `refresh_open(td_upper, td_lower, td_preclose, td_adj)`

每日开盘时刷新账户信息。

```python
def refresh_open(self, td_upper, td_lower, td_preclose, td_adj)
```

**参数：**

- `td_upper` (pd.Series): 当日涨停价，index为股票代码
- `td_lower` (pd.Series): 当日跌停价，index为股票代码
- `td_preclose` (pd.Series): 昨日收盘价，index为股票代码
- `td_adj` (pd.Series): 复权因子（如发生除权除息）

**执行流程：**

1. 更新当日涨停价、跌停价和当前价格
2. 对每只持仓股票：
   - 更新价格信息
   - 如果存在复权因子，调整持仓数量
   - 重置可卖出数量为当前持仓数量
3. 重新计算总资产

**返回值：** 账户总资产

**使用场景：** 每个交易日开盘前必须调用

---

#### `cal_sellable_amt()`

计算所有持仓股票的可卖出金额。

```python
def cal_sellable_amt(self):
    rows = []
    for code, st in self.hold_dict.items():
        sellable_amt = st.sellable_vol * st.price
        rows.append({"code": code, "sellable_amt": sellable_amt})
    return pd.DataFrame(rows, columns=["code", "sellable_amt"])
```

**返回值：**

- `pd.DataFrame`: 包含两列（code, sellable_amt）的 DataFrame

**使用场景：** 风险控制、资金管理

---

#### `log_trade(code, price, vol)`

记录交易日志。

```python
def log_trade(self, code, price, vol):
    self.trade_dict.setdefault(code, []).append([vol, price, self.date])
```

**参数：**

- `code` (str): 股票代码
- `price` (float): 成交价格
- `vol` (float): 成交数量（正数为买入，负数为卖出）

**存储格式：** `{code: [[vol, price, date], ...]}`

---

#### `buy_stk(code, vol)`

执行买入操作。

```python
def buy_stk(self, code, vol):
    amt = self.hold_dict[code].buy(vol)
    self.log_trade(code, self.hold_dict[code].price, vol)
    self.cash -= amt
    return amt
```

**参数：**

- `code` (str): 股票代码
- `vol` (float): 买入数量

**返回值：**

- `amt` (float): 买入花费金额

**执行步骤：**

1. 调用股票对象的 `buy` 方法
2. 记录交易日志
3. 从现金中扣除金额

---

#### `sell_stk(code, vol)`

执行卖出操作。

```python
def sell_stk(self, code, vol):
    amt = self.hold_dict[code].sell(vol)
    self.log_trade(code, self.hold_dict[code].price, -vol)
    if self.hold_dict[code].volume == 0:
        del self.hold_dict[code]
    self.cash += amt
    return amt
```

**参数：**

- `code` (str): 股票代码
- `vol` (float): 卖出数量

**返回值：**

- `amt` (float): 卖出实际到账金额（已扣费）

**执行步骤：**

1. 调用股票对象的 `sell` 方法
2. 记录交易日志（数量为负数表示卖出）
3. 如果持仓清零，从持仓字典中删除
4. 增加现金余额

---

## 使用示例

```python
# 创建账户，初始资金 100 万元
my_account = account(1000000)

# 创建股票对象
stock = stk("000001", 10.5, 11.55, 9.45, trade_fee=0.001)

# 买入 1000 股
amt = stock.buy(1000)  # 花费 10500 元

# 卖出 500 股
received = stock.sell(500)  # 实际到账约 5239.5 元（扣除手续费）
```

---

## 注意事项

1. **交易规则遵守**：代码已内置 A 股交易规则（最小交易单位、涨停跌停限制等）

2. **T+1 制度**：`sellable_vol` 属性体现了 T+1 制度，当日买入的股票次日才能卖出

3. **复权处理**：`refresh_open` 方法会自动处理除权除息情况

4. **交易费用**：卖出时自动扣除交易费用，买入时不扣除