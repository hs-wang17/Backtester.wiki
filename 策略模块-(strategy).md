# 策略模块 (`strategy`)

## 概述

`strategy.py` 是回测框架的策略核心模块，实现了两种主要的交易策略：**优化求解策略（Solve Strategy）** 和 **Top-N 选股策略（Top-N Strategy）**。优化策略通过数学规划求解器构建最优投资组合，Top-N 策略则基于评分简单选取排名靠前的股票。

## 策略对比

| 特性 | `solve_strategy` | `topn_strategy` |
|------|------------------|-----------------|
| 核心方法 | 数学优化求解器 | 评分排序选股 |
| 持仓权重 | 连续权重优化 | 等权重 |
| 风控约束 | 行业/市值/风格偏离约束 | 无显式风控约束 |
| 计算复杂度 | 高（需求解优化问题） | 低（仅排序） |
| 适用场景 | 机构级量化组合管理 | 个人量化/快速回测 |
| 调仓频率 | 每日可调 | 每日可调 |

---

## 一、优化求解策略系列

### 1.1 `solve_strategy` - 全天优化策略

```python
def solve_strategy(s, act, **kwargs):
    """
    优化求解策略：基于多维度约束和评分构建最优投资组合

    Parameters
    ----------
    s : account
        账户对象
    act : float
        当前总资产
    **kwargs : dict
        包含以下参数：
        - code_list : list - 可交易股票列表
        - code_list_all : list - 所有可交易股票（含ST/新股）
        - zt_codes : list - 昨日涨停股票
        - td_score : pd.Series or list - 股票评分
        - td_mem : pd.Series - 基准成分股标记
        - stk_perm : pd.Series - 个股持仓上限
        - td_citic : pd.DataFrame - 行业暴露
        - zz_citic : pd.Series - 基准行业权重
        - td_cmvg : pd.Series - 市值暴露
        - zz_cmvg : pd.Series - 基准市值权重
        - style_fac : pd.DataFrame - 风格暴露
        - zz_style : pd.Series - 基准风格权重
        - td_preclose : pd.Series - 昨日收盘价

    Returns
    -------
    to_buy_s : pd.Series
        买入信号（数量，单位：股）
    to_sell_s : pd.Series
        卖出信号（数量，单位：股）
    """
```

#### 核心流程

```
1. 获取持仓数据
   ├── 空仓 → 初始化持仓（基于成分股或优化求解）
   └── 有持仓 → 获取当前持仓权重

2. 三层尝试机制
   ├── 第一轮：正常约束（标准换手率、标准偏离）
   ├── 第二轮：放宽约束（2倍换手率、放宽买卖范围）
   └── 回退方案：使用初始权重 + 最大换手率

3. 生成买卖信号
   ├── 计算目标持仓与当前持仓差值
   ├── 正差 → 买入信号
   └── 负差 → 卖出信号
```

#### 持仓初始化

```python
if len(s.hold_dict) == 0:
    if config.HOLD_INIT == "member":
        # 方案1：按指数成分股初始化
        last_hold_init = td_mem.reindex(code_list).fillna(0)

    elif config.HOLD_INIT == "solve":
        # 方案2：通过优化求解初始化
        last_hold_init = solve_problem(...)
```

#### 评分归一化

```python
score = (td_score_single - td_score_single.min()) / (td_score_single.max() - td_score_single.min())
```

将原始评分映射到 [0, 1] 区间，作为优化目标。

#### 三层容错机制

| 层级 | 条件 | 换手率限制 | 买卖范围 |
|------|------|------------|----------|
| 第一轮 | 正常 | `TURN_MAX` | `±STK_BUY_R` |
| 第二轮 | 第一轮失败 | `2 * TURN_MAX` | `±2 * STK_BUY_R` |
| 回退方案 | 第二轮失败 | `TURN_MAX` | 混合权重 |

#### 买卖信号生成

```python
if 空仓:
    to_buy_s = round(tgt_hold / td_preclose)  # 全部买入
    to_sell_s = 空

else:
    to_trade_s = round(tgt_hold - last_hold)
    to_buy_s = to_trade_s[to_trade_s > 0]    # 正差买入
    to_sell_s = -to_trade_s[to_trade_s < 0]  # 负差卖出
```

---

### 1.2 `solve_strategy_noon` - 午盘优化策略

```python
def solve_strategy_noon(s, act, sellable_amt, **kwargs):
    """
    午盘优化策略：基于上午卖出所得资金进行二次优化

    与 solve_strategy 的核心区别：
    1. 午盘买入资金限制于上午卖出所得（sellable_amt）
    2. 使用午盘独立的风控参数（TURN_MAX_NOON、CITIC_LIMIT_NOON）
    3. 买卖范围受可卖出金额约束
    """
```

#### 午盘特有约束

```python
# 可卖出金额约束（只能使用上午卖出所得资金）
stk_low = ... .clip(lower=last_hold - sellable)
stk_high = ... .clip(lower=last_hold - sellable)
```

#### 午盘风控参数

| 参数 | 说明 |
|------|------|
| `TURN_MAX_NOON` | 午盘最大换手率 |
| `CITIC_LIMIT_NOON` | 午盘额外行业偏离（叠加） |
| `sellable` | 可卖出金额（上午卖出所得） |

#### 约束叠加规则

```python
# 第二轮尝试中，行业偏离约束叠加
td_ind_up = zz_citic + (config.CITIC_LIMIT + config.CITIC_LIMIT_NOON)
td_ind_down = zz_citic - (config.CITIC_LIMIT + config.CITIC_LIMIT_NOON)
```

---

### 1.3 `solve_strategy_second` - 第二段连续优化策略

```python
def solve_strategy_second(s, act, sellable_amt, **kwargs):
    """
    第二段连续优化策略：用于 run_backtest_continuous

    与 solve_strategy_noon 类似，但使用独立的第二段参数：
    - TURN_MAX_SECOND
    - CITIC_LIMIT_SECOND
    """
```

#### 参数对比

| 策略函数 | 换手率参数 | 行业偏离叠加参数 |
|----------|------------|------------------|
| `solve_strategy` | `TURN_MAX` | `CITIC_LIMIT` |
| `solve_strategy_noon` | `TURN_MAX_NOON` | `CITIC_LIMIT + CITIC_LIMIT_NOON` |
| `solve_strategy_second` | `TURN_MAX_SECOND` | `CITIC_LIMIT + CITIC_LIMIT_SECOND` |

---

## 二、Top-N 选股策略

### 2.1 `topn_strategy` - 评分选股策略

```python
def topn_strategy(s, act, **kwargs):
    """
    Top-N 选股策略：买入评分最高的 N 只股票，卖出持仓中评分最低的股票

    Parameters
    ----------
    s : account
        账户对象
    act : float
        当前总资产
    **kwargs : dict
        - code_list : list - 可交易股票列表
        - code_list_zt : list - 非涨停股票
        - td_score : pd.Series or list - 股票评分
        - td_preclose : pd.Series - 昨日收盘价

    Returns
    -------
    to_buy_s : pd.Series
        买入信号（数量，单位：股）
    to_sell_s : pd.Series
        卖出信号（数量，单位：股）
    """
```

#### 核心逻辑

```python
tot_hold_num = config.TOT_HOLD_NUM      # 目标持仓数量
daily_sell_num = config.DAILY_SELL_NUM  # 每日最大卖出数量
```

**卖出规则：**
1. 计算当前持仓股票的评分
2. 卖出评分最低的 `daily_sell_num` 只股票
3. 同时卖出不在可交易池中的股票（退市/停牌）

**买入规则：**
1. 计算可用资金：`现金 + 卖出所得`
2. 单只股票买入金额 = `总资产 / 目标持仓数量`
3. 买入评分最高且不在当前持仓中的股票
4. 按可用资金确定买入数量

#### 多模型处理

```python
if isinstance(td_score, list):
    # 多模型：使用第一个模型的评分进行排序
    td_score[0].reindex(...)
else:
    # 单模型：直接使用
    td_score.reindex(...)
```

#### 示例说明

假设：
- 总资产 `act = 1,000,000`
- 目标持仓数 `TOT_HOLD_NUM = 10`
- 每日卖出数 `DAILY_SELL_NUM = 3`
- 当前持仓 10 只，现金 100,000

```
步骤1：计算卖出
  - 持仓评分排序，卖出最低的 3 只
  - 卖出所得 = 150,000

步骤2：计算可用资金
  - 可用 = 100,000 + 150,000 = 250,000

步骤3：计算买入
  - 单只买入金额 = 1,000,000 / 10 = 100,000
  - 可买数量 = 250,000 / 100,000 = 2.5 → 2 只
  - 买入评分最高且未持仓的 2 只股票
```

---

## 三、交易记录函数

### 3.1 `record_trade` - 执行交易并记录

```python
def record_trade(s, td_price, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, 
                 sell_s, hold_df_dict, trade_df_dict, flag, close_fresh=None):
    """
    执行交易并记录账户状态

    Parameters
    ----------
    s : account
        账户对象
    td_price : pd.Series
        交易时段成交价
    to_buy_s : pd.Series
        买入信号（数量）
    to_sell_s : pd.Series
        卖出信号（数量）
    date : str
        交易日期
    act_s : dict
        每日总资产记录
    cash_s : dict
        每日现金记录
    buy_s : dict
        每日买入金额记录
    sell_s : dict
        每日卖出金额记录
    hold_df_dict : dict
        每日持仓记录
    trade_df_dict : dict
        每日交易记录
    flag : str
        时段标识（"am"/"pm"/"0"/"1"）
    close_fresh : pd.Series, optional
        收盘价（用于计算收盘市值）

    Returns
    -------
    hold_df : pd.DataFrame
        持仓数据
    sellable_amt : pd.DataFrame
        可卖出金额
    """
```

#### 执行流程

```python
# 1. 更新价格
s.fresh_price(td_price.to_dict())

# 2. 执行交易
buy_amt, sell_amt = s.daily_trade(s.cash, to_buy_s, to_sell_s)

# 3. 获取可卖出金额（用于下一时段）
sellable_amt = s.cal_sellable_amt()

# 4. 更新收盘价（计算收盘市值）
if close_fresh is not None:
    s.fresh_price(close_fresh.to_dict())

# 5. 记录账户状态
act_s[date] = s.cal_total()
cash_s[date] = s.cash
buy_s[date + flag] = buy_amt
sell_s[date + flag] = sell_amt

# 6. 记录持仓和交易明细
hold_df, trade_df = s.close_today()
hold_df_dict[date + flag] = hold_df
trade_df_dict[date + flag] = trade_df
```

#### 时段标识规则

| 回测模式 | flag 值 | 含义 |
|----------|---------|------|
| 全天模式 | `""` 或 `"am"` | 全天/上午交易 |
| 午盘模式 | `"pm"` | 午盘交易 |
| 连续两段 | `"0"` / `"1"` | 第一段/第二段 |

---

## 四、配置参数说明

### 策略通用参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `HOLD_INIT` | 初始持仓方式（`"member"` / `"solve"`） | `"member"` |
| `MIX_COEFFICIENT` | 多模型混合系数 | 0.5 |
| `SOLVER_METHOD` | 优化求解器方法 | `"SLSQP"` |

### Solve 策略参数

| 参数 | 说明 |
|------|------|
| `STK_BUY_R` | 单只股票最大买入比例 |
| `TURN_MAX` | 全天最大换手率 |
| `TURN_MAX_NOON` | 午盘最大换手率 |
| `TURN_MAX_SECOND` | 第二段最大换手率 |
| `CITIC_LIMIT` | 行业偏离限制 |
| `CITIC_LIMIT_NOON` | 午盘行业偏离增量 |
| `CITIC_LIMIT_SECOND` | 第二段行业偏离增量 |
| `CMVG_LIMIT` | 市值偏离限制 |
| `OTHER_LIMIT` | 风格偏离限制 |
| `MEM_HOLD` | 成分股权重约束系数 |

### Top-N 策略参数

| 参数 | 说明 |
|------|------|
| `TOT_HOLD_NUM` | 目标持仓股票数量 |
| `DAILY_SELL_NUM` | 每日最大卖出股票数量 |

---

## 五、使用示例

### 5.1 使用 Solve 策略

```python
import src.config as config
from src.strategy import solve_strategy

# 配置参数
config.HOLD_INIT = "solve"          # 优化求解初始化
config.TURN_MAX = 0.30              # 最大换手率 30%
config.CITIC_LIMIT = 0.02           # 行业偏离 ±2%
config.CMVG_LIMIT = 0.03            # 市值偏离 ±3%
config.OTHER_LIMIT = 0.02           # 风格偏离 ±2%
config.MEM_HOLD = 0.5               # 成分股权重 50%
config.SOLVER_METHOD = "SLSQP"      # 使用 SLSQP 求解器

# 生成买卖信号
to_buy_s, to_sell_s = solve_strategy(s, act, **params)
```

### 5.2 使用 Top-N 策略

```python
from src.strategy import topn_strategy

# 配置参数
config.TOT_HOLD_NUM = 20            # 持有 20 只股票
config.DAILY_SELL_NUM = 5           # 每日最多卖出 5 只

# 生成买卖信号
to_buy_s, to_sell_s = topn_strategy(s, act, **params)
```

### 5.3 午盘策略调用

```python
from src.strategy import solve_strategy_noon

# 午盘特有配置
config.TURN_MAX_NOON = 0.15         # 午盘换手率 15%
config.CITIC_LIMIT_NOON = 0.01      # 午盘额外行业偏离

# 执行午盘交易
to_buy_s, to_sell_s = solve_strategy_noon(s, act, sellable_amt, **params)
```

---

## 六、优化问题参数详解

### `solve_problem` 调用参数

| 参数 | 说明 | 来源 |
|------|------|------|
| `code_list` | 可交易股票列表 | 输入 |
| `x_last` | 上一期持仓权重 | 当前持仓 |
| `score` | 股票评分（归一化后） | 输入 |
| `stk_low` | 个股持仓下限 | `td_mem - stk_perm` |
| `stk_high` | 个股持仓上限 | `td_mem + stk_perm` |
| `tot_weight` | 总权重上限 | 1.01（允许 1% 误差） |
| `sell_max` | 最大卖出比例 | `TURN_MAX` 系列 |
| `td_mem` | 成分股标记 | 输入 |
| `td_mem_weight` | 成分股权重约束 | `MEM_HOLD` |
| `td_ind` | 行业暴露矩阵 | 输入 |
| `td_ind_up/down` | 行业偏离上下界 | `zz_citic ± LIMIT` |
| `td_cmvg` | 市值暴露 | 输入 |
| `td_cmvg_up/down` | 市值偏离上下界 | `zz_cmvg ± LIMIT` |
| `td_style` | 风格暴露 | 输入 |
| `style_up/down` | 风格偏离上下界 | `zz_style ± LIMIT` |

---

## 七、注意事项

### 7.1 评分归一化

```python
score = (score - score.min()) / (score.max() - score.min())
```

- 确保评分在 [0, 1] 区间
- 评分越高，优化目标中权重越大
- 需注意分母为零的情况（所有评分相同）

### 7.2 多模型集成

```python
if len(last_hold_inits) == 1:
    last_hold_init = last_hold_inits[0]
else:
    last_hold_init = last_hold_inits[0] * MIX_COEFFICIENT + last_hold_inits[1] * (1 - MIX_COEFFICIENT)
```

- 当前仅支持最多 2 个模型混合
- 混合系数 `MIX_COEFFICIENT` 控制第一模型权重

### 7.3 容错机制

- 优化求解可能因约束过紧而失败
- 系统自动放宽约束重试
- 回退方案确保回测不中断

### 7.4 涨停处理

```python
for code in zt_codes:
    if code in code_list:
        stk_buy_weight[code] = 0
```

- 昨日涨停股票今日不可买入
- 可正常卖出

### 7.5 卖出排序差异

```python
# solve_strategy 中
to_sell_s = pd.concat([st_hold, -to_trade_s[to_trade_s < 0].reindex(sort_index).dropna().iloc[::-1]])

# solve_strategy_second 中
to_sell_s = -to_trade_s[to_trade_s < 0].reindex(sort_index).dropna().iloc[::-1]
```

- `solve_strategy` 额外包含 `st_hold`（退市/停牌股票的强制卖出）
- 第二段策略不再强制卖出停牌股（可能已在前一时段处理）

---

## 八、扩展指南

### 8.1 添加新策略

```python
def my_custom_strategy(s, act, **kwargs):
    """
    自定义策略模板
    """
    # 1. 获取参数
    code_list = kwargs.get('code_list')
    td_score = kwargs.get('td_score')
    
    # 2. 获取当前持仓
    if len(s.hold_dict) == 0:
        # 空仓处理
        pass
    else:
        hold_df, _ = s.close_today()
        last_hold = hold_df["amt"]
    
    # 3. 生成买卖信号
    to_buy_s = pd.Series()
    to_sell_s = pd.Series()
    
    # 4. 返回信号
    return to_buy_s, to_sell_s
```

### 8.2 添加新的约束条件

在 `solve_problem` 调用中添加新约束：

```python
tgt_hold = solve_problem(
    # ... 现有参数
    custom_constraint=custom_value,  # 新约束
)
```

需要在 `portfolio_optimizer.py` 中实现对应的约束逻辑。

### 8.3 自定义评分处理

```python
# 评分截尾处理
score = score.clip(lower=score.quantile(0.05), upper=score.quantile(0.95))

# 评分排名转换
score = score.rank(pct=True)

# 行业中性化评分
score = score - score.groupby(td_citic.idxmax(axis=1)).transform('mean')
```