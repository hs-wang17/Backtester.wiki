# 投资组合优化器模块 (`portfolio_optimizer.py`)

## 概述

`portfolio_optimizer.py` 是回测框架的核心优化引擎，使用 CVXPY 库构建投资组合优化模型。该模块支持两种优化方法：**基础单阶段优化**和**两阶段弹性优化**，在满足多维度风控约束的前提下最大化组合评分（预期收益）。

---

## 函数签名

```python
def solve_problem(
    code_list,           # 股票代码列表
    x_last,              # 上一期持仓权重
    score,               # 股票评分（预期收益）
    stk_low,             # 个股持仓下限
    stk_high,            # 个股持仓上限
    tot_weight,          # 总权重上限
    sell_max,            # 最大卖出比例
    td_mem,              # 成分股标记
    td_mem_weight,       # 成分股最低权重
    td_ind,              # 行业暴露矩阵
    td_ind_up,           # 行业权重上限
    td_ind_down,         # 行业权重下限
    td_cmvg,             # 市值暴露
    td_cmvg_up,          # 市值暴露上限
    td_cmvg_down,        # 市值暴露下限
    td_style,            # 风格暴露
    style_up,            # 风格暴露上限
    style_down,          # 风格暴露下限
    solver="SCIPY",      # 求解器类型
    method="basic",      # 优化方法
):
    """
    使用 CVXPY 求解投资组合优化问题

    Returns
    -------
    pd.Series
        优化后的持仓权重
    """
```

---

## 一、辅助函数

### `make_param()` - 参数预处理

```python
def make_param(s, fill=0):
    """
    将 Series 转换为优化器可用的 numpy 数组

    Parameters
    ----------
    s : pd.Series
        输入参数（索引为股票代码）
    fill : float, optional
        缺失值填充值，默认 0

    Returns
    -------
    np.ndarray
        按 code_list 顺序排列的参数数组
    """
    return s.reindex(code_list).replace([np.inf, -np.inf], np.nan).fillna(fill).values
```

**功能：**
- 对齐股票代码顺序
- 替换无穷大值为 NaN
- 用指定值填充缺失值

---

## 二、基础优化方法 (`method="basic"`)

### 2.1 变量定义

```python
x = cp.Variable(len(code_list))          # 持仓权重变量
x.value = make_param(x_last)              # 初始值
```

### 2.2 约束条件

| 约束类型 | 数学表达式 | 说明 |
|----------|------------|------|
| 个股下限 | `x >= make_param(stk_low)` | 每只股票最低持仓 |
| 个股上限 | `x <= make_param(stk_high)` | 每只股票最高持仓 |
| 卖出限制 | `sum(|x - x_last| - (x - x_last)) <= 2 * sell_max` | 单日最大卖出量 |
| 总权重 | `sum(x) <= tot_weight` | 总仓位上限 |
| 成分股要求 | `x @ td_mem >= td_mem_weight` | 成分股最低持仓比例 |
| 行业上限 | `x @ td_ind <= td_ind_up` | 各行业持仓上限 |
| 行业下限 | `x @ td_ind >= td_ind_down` | 各行业持仓下限 |
| 市值上限 | `x @ td_cmvg <= td_cmvg_up` | 市值暴露上限 |
| 市值下限 | `x @ td_cmvg >= td_cmvg_down` | 市值暴露下限 |
| 风格上限 | `x @ td_style <= style_up` | 风格暴露上限 |
| 风格下限 | `x @ td_style >= style_down` | 风格暴露下限 |

### 2.3 卖出约束详解

```python
cp.sum(cp.abs(x - x_last) - (x - x_last)) <= 2 * sell_max
```

**数学推导：**
- `|Δ| - Δ` = 2 × max(-Δ, 0) = 2 × 卖出量
- 因此该约束等价于：`2 × 卖出总量 ≤ 2 × sell_max`
- 即：`卖出总量 ≤ sell_max`

### 2.4 目标函数

```python
prob = cp.Problem(cp.Maximize(x @ make_param(score)), constraints)
```

最大化组合加权评分（预期收益）。

---

## 三、两阶段弹性优化方法 (`method="twostage"`)

### 3.1 设计理念

当约束条件过于严格导致无可行解时，两阶段方法能够找到最接近可行域的解：

```
第一阶段：最小化约束违背量（寻找可行性边界）
     ↓
第二阶段：在允许的违背范围内最大化收益
```

### 3.2 第一阶段：可行性求解

#### 松弛变量定义

```python
s_ind_up = cp.Variable(1, nonneg=True)      # 行业上限突破量
s_ind_down = cp.Variable(1, nonneg=True)    # 行业下限突破量
s_cmvg_up = cp.Variable(1, nonneg=True)     # 市值上限突破量
s_cmvg_down = cp.Variable(1, nonneg=True)   # 市值下限突破量
s_style_up = cp.Variable(1, nonneg=True)    # 风格上限突破量
s_style_down = cp.Variable(1, nonneg=True)  # 风格下限突破量
```

#### 硬约束（不可违背）

```python
hard_constraints = [
    x >= make_param(stk_low),                      # 个股下限
    x <= make_param(stk_high),                     # 个股上限
    cp.sum(x) <= tot_weight,                       # 总仓位上限
    cp.sum(cp.abs(x - x_last) - x + x_last) <= 2 * sell_max,  # 卖出限制
    x @ make_param(td_mem) >= td_mem_weight,       # 成分股要求
]
```

#### 弹性约束（允许违背）

```python
elastic_constraints = [
    x @ val_ind <= td_ind_up.values + s_ind_up,    # 行业上限 + 松弛
    x @ val_ind >= td_ind_down.values - s_ind_down, # 行业下限 - 松弛
    x @ val_cmvg <= td_cmvg_up.values + s_cmvg_up,
    x @ val_cmvg >= td_cmvg_down.values - s_cmvg_down,
    x @ val_style <= style_up.values + s_style_up,
    x @ val_style >= style_down.values - s_style_down,
]
```

#### 第一阶段目标

```python
total_violation = cp.sum(
    s_ind_up + s_ind_down + 
    s_cmvg_up + s_cmvg_down + 
    s_style_up + s_style_down
)
prob_phase1 = cp.Problem(cp.Minimize(total_violation), 
                          hard_constraints + elastic_constraints)
```

**目标：** 最小化所有约束违背量的总和。

### 3.3 第二阶段：收益最大化

```python
# 计算允许的违背量（第一阶段最小值 + 容差）
allowed_violation = max(0, min_violation_val) + 1e-5

# 添加违背量约束
final_constraints = hard_constraints + elastic_constraints + [
    total_violation <= allowed_violation
]

# 目标：最大化评分
prob = cp.Problem(cp.Maximize(x @ make_param(score)), final_constraints)
```

### 3.4 两阶段流程图

```mermaid
flowchart TD
    subgraph PHASE1["第一阶段：可行性求解"]
        P1_HARD[设置硬约束<br/>个股上限/下限/总权重/卖出/成分股]
        P1_ELASTIC[设置弹性约束<br/>行业/市值/风格 + 松弛变量]
        P1_OBJECTIVE[目标: 最小化总违背量]
        P1_SOLVE[求解 Phase 1]
    end

    subgraph PHASE2["第二阶段：收益最大化"]
        P2_VIOLATION[获取最小违背量 + 容差]
        P2_CONSTRAINT[添加违背量 ≤ 容差约束]
        P2_OBJECTIVE[目标: 最大化加权评分]
        P2_SOLVE[求解 Phase 2]
    end

    START[开始] --> PHASE1
    PHASE1 --> PHASE2
    PHASE2 --> OUTPUT[返回持仓权重]
```

---

## 四、求解器配置

### 支持的求解器

| 求解器 | 说明 |
|--------|------|
| `"SCIPY"` | SciPy 求解器（默认，开源） |
| `"GUROBI"` | Gurobi 求解器（商业，性能更好） |

### 求解调用

```python
prob.solve(solver=solver, ignore_dpp=True)
```

- `ignore_dpp=True`：忽略 DPP（Disciplined Parametrized Programming）检查，提高求解稳定性

---

## 五、使用示例

### 5.1 基础优化

```python
from src.portfolio_optimizer import solve_problem

# 准备数据
code_list = df.index.tolist()
x_last = last_hold_weights
score = factor_scores

# 调用优化器
optimal_weights = solve_problem(
    code_list=code_list,
    x_last=x_last,
    score=score,
    stk_low=stk_lower_bounds,
    stk_high=stk_upper_bounds,
    tot_weight=1.01,
    sell_max=0.09,
    td_mem=index_members,
    td_mem_weight=0.2,
    td_ind=industry_exposure,
    td_ind_up=industry_upper,
    td_ind_down=industry_lower,
    td_cmvg=market_cap_exposure,
    td_cmvg_up=0.3,
    td_cmvg_down=-0.3,
    td_style=style_exposure,
    style_up=1.08,
    style_down=-1.08,
    solver="SCIPY",
    method="basic"
)
```

### 5.2 两阶段弹性优化

```python
optimal_weights = solve_problem(
    # ... 其他参数
    method="twostage",    # 使用两阶段方法
    solver="GUROBI"       # 推荐使用 Gurobi
)
```

### 5.3 处理无解情况

```python
try:
    weights = solve_problem(...)
    if weights.isna().any():
        # 回退方案：使用上一期持仓
        weights = x_last
except Exception as e:
    print(f"优化失败: {e}")
    weights = x_last
```

---

## 六、约束详解

### 6.1 个股约束

```python
stk_low = (td_mem - stk_perm).clip(0).clip(upper=last_hold + stk_buy_weight, lower=last_hold - 2 * STK_BUY_R)
stk_high = (td_mem + stk_perm).clip(upper=last_hold + stk_buy_weight, lower=last_hold - 2 * STK_BUY_R)
```

### 6.2 行业约束

```python
td_ind_up = zz_citic + CITIC_LIMIT    # 行业上限 = 基准 + 偏离
td_ind_down = zz_citic - CITIC_LIMIT  # 行业下限 = 基准 - 偏离
```

### 6.3 市值约束

```python
td_cmvg_up = zz_cmvg + CMVG_LIMIT
td_cmvg_down = zz_cmvg - CMVG_LIMIT
```

### 6.4 风格约束

```python
style_up = zz_style + OTHER_LIMIT
style_down = zz_style - OTHER_LIMIT
```

---

## 七、注意事项

### 7.1 数值稳定性

- 使用 `ignore_dpp=True` 避免参数化问题
- 设置 `eps = 1e-8` 避免边界值问题
- 异常值（inf, -inf）会被替换为 NaN 并填充

### 7.2 求解器选择

| 场景 | 推荐求解器 |
|------|------------|
| 快速原型/小规模 | SCIPY |
| 生产环境/大规模 | GUROBI |
| 约束严格时 | GUROBI（数值稳定性更好） |

### 7.3 无解处理

两阶段方法通过松弛变量自动处理无解情况，但仍需注意：
- 硬约束可能导致不可行（如 sell_max 过小）
- 建议在外部增加回退逻辑

### 7.4 性能考虑

- 每日调用优化器，性能敏感
- 建议使用 `method="basic"` 提高速度
- 仅当约束过紧时使用 `method="twostage"`

---

## 八、扩展指南

### 8.1 添加新约束

```python
# 添加换手率约束
turnover_constraint = cp.sum(cp.abs(x - x_last)) <= turn_max
constraints.append(turnover_constraint)

# 添加行业中性约束
industry_neutral = x @ make_param(td_ind) == 0
constraints.append(industry_neutral)
```

### 8.2 添加交易成本

```python
# 考虑交易成本的目标函数
transaction_cost = cp.sum(cp.abs(x - x_last) * cost_rate)
prob = cp.Problem(cp.Maximize(x @ score - transaction_cost), constraints)
```

### 8.3 添加跟踪误差约束

```python
# 相对于基准的跟踪误差
benchmark_weights = make_param(benchmark)
tracking_error = cp.norm(x - benchmark_weights, 2)
constraints.append(tracking_error <= max_tracking_error)
```

### 8.4 添加 Cardinality 约束（持仓数量）

```python
# 引入 0-1 变量
z = cp.Variable(len(code_list), boolean=True)
constraints.extend([
    x <= z,                    # 持仓时 z=1
    x >= 0,                    # 非负
    cp.sum(z) <= max_holdings  # 最大持仓数
])
```

### 8.5 自定义求解器参数

```python
prob.solve(
    solver=solver,
    ignore_dpp=True,
    verbose=True,              # 输出求解日志
    max_iters=1000,            # 最大迭代次数
    feastol=1e-7               # 可行性容差
)
```