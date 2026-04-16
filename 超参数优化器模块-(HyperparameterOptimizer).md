# 超参数优化器模块 (`HyperparameterOptimizer`)

## 概述

`HyperparameterOptimizer` 是一个基于贝叶斯优化的超参数调优类，用于自动寻找回测系统的最优风控参数。该类使用 `scikit-optimize` 库的高斯过程优化算法，在预定义的参数空间中搜索最大化信息比率的参数组合。

## 类签名

```python
class HyperparameterOptimizer:
    def __init__(
        self, 
        backtest_func: Callable, 
        param_manager: ParamManager, 
        n_calls: int = 50, 
        n_random_starts: int = 10, 
        random_state: int = 42
    ):
        """
        超参数优化器 - 使用贝叶斯优化

        Parameters
        ----------
        backtest_func : Callable
            回测函数，返回绩效指标字典
        param_manager : ParamManager
            参数管理器，负责参数存储和加载
        n_calls : int
            优化迭代次数，默认 50
        n_random_starts : int
            随机初始点数量，默认 10
        random_state : int
            随机种子，保证结果可复现，默认 42
        """
```

---

## 一、初始化参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `backtest_func` | Callable | 回测函数，无参数，返回绩效指标字典 |
| `param_manager` | ParamManager | 参数管理器实例 |
| `n_calls` | int | 贝叶斯优化总迭代次数 |
| `n_random_starts` | int | 初始随机探索点数 |
| `random_state` | int | 随机种子 |

### 实例属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `space` | list | 参数搜索空间（Real 对象列表） |
| `best_score` | float | 最佳目标分数 |
| `best_params` | dict | 最佳参数组合 |
| `best_info` | dict | 最佳参数对应的绩效指标 |
| `history` | list | 优化历史记录 |
| `penalty_weight_ret` | float | 超额收益下降惩罚权重（默认 1000） |
| `penalty_weight_std` | float | 超额波动上升惩罚权重（默认 500） |

---

## 二、搜索空间定义

```python
self.space = [
    Real(*param_manager.param_ranges["CITIC_LIMIT"], name="CITIC_LIMIT"),
    Real(*param_manager.param_ranges["CMVG_LIMIT"], name="CMVG_LIMIT"),
    Real(*param_manager.param_ranges["STK_HOLD_LIMIT"], name="STK_HOLD_LIMIT"),
    Real(*param_manager.param_ranges["OTHER_LIMIT"], name="OTHER_LIMIT"),
    Real(*param_manager.param_ranges["STK_BUY_R"], name="STK_BUY_R"),
    Real(*param_manager.param_ranges["TURN_MAX"], name="TURN_MAX"),
    Real(*param_manager.param_ranges["MEM_HOLD"], name="MEM_HOLD"),
]
```

### 优化参数说明

| 参数名 | 说明 | 典型范围 |
|--------|------|----------|
| `CITIC_LIMIT` | 行业偏离限制 | 0 ~ 0.5 |
| `CMVG_LIMIT` | 市值偏离限制 | 0 ~ 0.5 |
| `STK_HOLD_LIMIT` | 个股持仓上限 | 0 ~ 0.02 |
| `OTHER_LIMIT` | 风格偏离限制 | 0 ~ 2 |
| `STK_BUY_R` | 个股买入比例 | 0.001 ~ 0.02 |
| `TURN_MAX` | 换手率限制 | 0.03 ~ 0.2 |
| `MEM_HOLD` | 成分股权重约束 | 0 ~ 0.4 |

---

## 三、优化流程

```mermaid
flowchart TD
    START[开始优化] --> INIT[初始化参数空间]
    INIT --> RANDOM[随机探索 n_random_starts 个点]
    RANDOM --> BAYESIAN[贝叶斯优化迭代]
    
    BAYESIAN --> EVAL[评估目标函数]
    EVAL --> RUN_BACKTEST[运行回测]
    RUN_BACKTEST --> GET_METRICS[获取绩效指标]
    GET_METRICS --> CALC_SCORE[计算综合分数]
    
    CALC_SCORE --> CHECK_IMPROVE{是否改进?}
    CHECK_IMPROVE -->|是| UPDATE_BEST[更新最佳参数]
    CHECK_IMPROVE -->|否| LOG_HISTORY[记录历史]
    
    UPDATE_BEST --> SAVE_PARAMS[保存最佳参数]
    SAVE_PARAMS --> LOG_HISTORY
    
    LOG_HISTORY --> CHECK_CONVERGE{达到迭代次数?}
    CHECK_CONVERGE -->|否| BAYESIAN
    CHECK_CONVERGE -->|是| OUTPUT[输出最佳结果]
    
    OUTPUT --> END[优化完成]
```

---

## 四、目标函数详解

### 4.1 函数签名

```python
def objective(self, params: list) -> float:
    """
    目标函数 - 最大化信息比率

    Parameters
    ----------
    params : list
        参数值列表（顺序与 space 定义一致）

    Returns
    -------
    float
        负信息比率（用于最小化优化）
    """
```

### 4.2 目标函数计算流程

```python
# 1. 映射参数
param_dict = {
    "CITIC_LIMIT": params[0],
    "CMVG_LIMIT": params[1],
    "STK_HOLD_LIMIT": params[2],
    "OTHER_LIMIT": params[3],
    "STK_BUY_R": params[4],
    "TURN_MAX": params[5],
    "MEM_HOLD": params[6],
}

# 2. 设置参数并运行回测
self.param_manager.set_params(param_dict)
info = self.backtest_func()

# 3. 提取关键指标
ir = info.get("信息比率", 0)           # 信息比率（主要目标）
ex_ret = info.get("超额年化收益", 0)    # 超额年化收益
ex_std = info.get("超额年化波动", 0)    # 超额年化波动

# 4. 计算基础分数
score = ir

# 5. 应用惩罚项（相对于当前最佳参数）
if self.best_info is not None:
    # 超额收益下降惩罚
    if ex_ret < base_ex_ret:
        penalty = (base_ex_ret - ex_ret) * self.penalty_weight_ret
        score -= penalty
    
    # 超额波动上升惩罚
    if ex_std > base_ex_std:
        penalty = (ex_std - base_ex_std) * self.penalty_weight_std
        score -= penalty

# 6. 返回负值（最小化问题）
return -score
```

### 4.3 惩罚机制

| 条件 | 惩罚公式 | 目的 |
|------|----------|------|
| 超额收益下降 | `(base_ex_ret - ex_ret) × 1000` | 防止优化导致收益降低 |
| 超额波动上升 | `(ex_std - base_ex_std) × 500` | 防止优化导致风险增加 |

**设计理念：** 优化方向应同时改善信息比率、保持或提升超额收益、保持或降低超额波动。

---

## 五、数据类型安全处理

由于回测结果可能包含 pandas Series/DataFrame，函数进行了严格的类型转换：

```python
# 处理 Series/DataFrame 类型
if isinstance(ir, (pd.Series, pd.DataFrame)):
    ir = float(ir.iloc[0]) if len(ir) > 0 else 0

# 处理 null 值
ir = float(ir) if pd.notnull(ir) else 0
```

---

## 六、优化执行

### 6.1 `optimize()` 方法

```python
def optimize(self):
    """执行贝叶斯优化"""
    @use_named_args(self.space)
    def wrapped_objective(**params):
        param_list = [params[name] for name in params.keys()]
        return self.objective(param_list)

    result = gp_minimize(
        func=wrapped_objective,
        dimensions=self.space,
        n_calls=self.n_calls,
        n_random_starts=self.n_random_starts,
        random_state=self.random_state,
        verbose=True,
    )
```

**gp_minimize 参数说明：**

| 参数 | 说明 |
|------|------|
| `func` | 目标函数 |
| `dimensions` | 参数搜索空间 |
| `n_calls` | 总评估次数 |
| `n_random_starts` | 初始随机探索点数 |
| `random_state` | 随机种子 |
| `verbose` | 输出详细信息 |

### 6.2 历史记录保存

```python
def save_history(self):
    """保存优化历史到 JSON 文件"""
    history_file = f"../para_optimizer_gp/results/optimization_history_trade_support{config.TRADE_SUPPORT}.json"
    with open(history_file, "w", encoding="utf-8") as f:
        json.dump(self.history, f, indent=4, ensure_ascii=False)
```

**历史记录格式：**

```json
[
    {
        "参数": {
            "CITIC_LIMIT": 0.05,
            "CMVG_LIMIT": 0.30,
            "STK_HOLD_LIMIT": 0.01,
            "OTHER_LIMIT": 0.50,
            "STK_BUY_R": 0.015,
            "TURN_MAX": 0.08,
            "MEM_HOLD": 0.20
        },
        "信息比率": 0.85,
        "超额年化收益": 0.12,
        "超额年化波动": 0.10,
        "年化收益": 0.18,
        "最大回撤": -0.12,
        "超额最大回撤": -0.05,
        "时间戳": "2024-01-15T10:30:00"
    }
]
```

---

## 七、最佳结果获取

```python
def get_best_result(self) -> Dict[str, Any]:
    """获取最佳优化结果"""
    return {
        "score": self.best_score,
        "params": self.best_params,
        "info": self.best_info
    }
```

**返回结构：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `score` | float | 最佳目标分数 |
| `params` | dict | 最佳参数组合 |
| `info` | dict | 最佳参数对应的绩效指标 |

---

## 八、使用示例

### 8.1 基本使用

```python
from src.hyperparameter_optimizer import HyperparameterOptimizer
from src.param_manager import ParamManager
from src.backtest import run_backtest
import src.config as config

# 配置优化模式
config.PLOT = False  # 优化时不绘图

# 初始化参数管理器
param_manager = ParamManager()

# 创建优化器
optimizer = HyperparameterOptimizer(
    backtest_func=run_backtest,
    param_manager=param_manager,
    n_calls=100,           # 迭代100次
    n_random_starts=20,    # 20个随机初始点
    random_state=42
)

# 执行优化
optimizer.optimize()

# 获取最佳结果
best = optimizer.get_best_result()
print(f"最佳信息比率: {best['score']:.4f}")
print(f"最佳参数: {best['params']}")
```

### 8.2 自定义搜索空间

```python
# 修改参数范围（需在 ParamManager 中定义）
param_manager.param_ranges = {
    "CITIC_LIMIT": (0.01, 0.10),      # 行业限制 1%-10%
    "CMVG_LIMIT": (0.10, 0.50),       # 市值限制 10%-50%
    "STK_HOLD_LIMIT": (0.005, 0.02),  # 个股持仓 0.5%-2%
    "OTHER_LIMIT": (0.20, 1.50),      # 风格限制 20%-150%
    "STK_BUY_R": (0.005, 0.02),       # 买入比例 0.5%-2%
    "TURN_MAX": (0.03, 0.15),         # 换手率 3%-15%
    "MEM_HOLD": (0.00, 0.40),         # 成分股权重 0%-40%
}
```

### 8.3 调整惩罚权重

```python
optimizer = HyperparameterOptimizer(...)
optimizer.penalty_weight_ret = 2000   # 增强收益下降惩罚
optimizer.penalty_weight_std = 1000   # 增强波动上升惩罚
optimizer.optimize()
```

### 8.4 恢复优化历史

```python
import json

with open("optimization_history_trade_support5.json", "r") as f:
    history = json.load(f)

# 分析优化过程
import pandas as pd
df = pd.DataFrame([h["信息比率"] for h in history])
print(f"最佳信息比率: {df.max().values[0]:.4f}")
print(f"平均信息比率: {df.mean().values[0]:.4f}")
```

---

## 九、控制台输出示例

```
开始贝叶斯优化...
参数空间: ['CITIC_LIMIT', 'CMVG_LIMIT', 'STK_HOLD_LIMIT', 'OTHER_LIMIT', 'STK_BUY_R', 'TURN_MAX', 'MEM_HOLD']
总迭代次数: 50
随机初始点: 10
========================================================================================================================
参数: {'CITIC_LIMIT': 0.0523, 'CMVG_LIMIT': 0.2841, 'STK_HOLD_LIMIT': 0.0098, 'OTHER_LIMIT': 0.6234, 'STK_BUY_R': 0.0125, 'TURN_MAX': 0.0876, 'MEM_HOLD': 0.1852}
信息比率: 0.8234, 超额收益: 0.1123, 超额波动: 0.0945, 分数: 0.8234
------------------------------------------------------------------------------------------------------------------------
参数: {'CITIC_LIMIT': 0.0612, 'CMVG_LIMIT': 0.3156, 'STK_HOLD_LIMIT': 0.0102, ...}
信息比率: 0.8456, 超额收益: 0.1189, 超额波动: 0.0967, 分数: 0.8456
------------------------------------------------------------------------------------------------------------------------
...
========================================================================================================================
优化完成！
最佳信息比率: 0.8923
最佳参数: {'CITIC_LIMIT': 0.0587, 'CMVG_LIMIT': 0.2983, 'STK_HOLD_LIMIT': 0.0095, 'OTHER_LIMIT': 0.7156, 'STK_BUY_R': 0.0132, 'TURN_MAX': 0.0794, 'MEM_HOLD': 0.2123}
优化历史已保存到 /path/to/optimization_history_trade_support5.json
```

---

## 十、注意事项

### 10.1 计算成本

- 每次迭代运行一次完整回测
- 50 次迭代 × 每次回测耗时 = 总优化时间
- 建议先使用较少的 `n_calls` 进行测试

### 10.2 收敛性

- `n_random_starts` 越大，探索越充分
- 建议 `n_random_starts` 占总迭代数的 20-30%
- 使用固定 `random_state` 保证可复现性

### 10.3 惩罚权重

- 权重过大会导致算法过于保守
- 权重过小无法有效约束
- 默认值基于经验设定，可根据实际调整

### 10.4 并行化

当前实现为串行优化。如需加速，可考虑：

```python
from skopt import gp_minimize
result = gp_minimize(
    ...,
    n_jobs=-1  # 使用所有 CPU 核心
)
```

### 10.5 早停机制

当前无早停机制。可扩展添加：

```python
if len(self.history) > 20:
    recent_scores = [h["信息比率"] for h in self.history[-10:]]
    if max(recent_scores) - min(recent_scores) < 0.001:
        print("早停: 分数收敛")
        break
```

---

## 十一、扩展指南

### 11.1 添加新优化参数

```python
# 1. 在 space 中添加
self.space.append(Real(0.0, 0.5, name="NEW_PARAM"))

# 2. 在 objective 中处理
new_param = params[7]  # 新参数位置

# 3. 更新 param_dict
param_dict["NEW_PARAM"] = new_param
```

### 11.2 自定义目标函数

```python
def objective(self, params: list) -> float:
    # 使用夏普比率替代信息比率
    sharpe = info.get("夏普比率", 0)
    score = sharpe
    
    # 添加最大回撤惩罚
    max_dd = info.get("最大回撤", 0)
    score += max_dd * 100  # 回撤越小越好
    
    return -score
```

### 11.3 多目标优化

```python
# 使用加权和
score = (w1 * ir + w2 * ex_ret - w3 * ex_std - w4 * max_dd)
```

### 11.4 交叉验证

```python
# 滚动窗口验证
for train_end, test_end in rolling_windows:
    config.END_DATE = test_end
    score = objective(params)
    scores.append(score)
    
final_score = np.mean(scores)
```