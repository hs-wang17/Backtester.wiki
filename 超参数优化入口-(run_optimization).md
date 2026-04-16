# 超参数优化入口脚本 (`run_optimization.py`)

## 概述

`run_optimization.py` 是超参数优化系统的统一入口脚本，负责解析命令行参数、创建参数管理器、配置贝叶斯优化器，并执行超参数搜索。该脚本使用高斯过程优化自动寻找最优的风控参数组合。

---

## 函数签名

### `str2bool(v)`

```python
def str2bool(v):
    """
    将字符串转换为布尔值

    Parameters
    ----------
    v : str or bool
        输入值

    Returns
    -------
    bool
        转换后的布尔值
    """
```

**支持的 True 值：** `"true"`, `"1"`, `"yes"`, `"y"`  
**支持的 False 值：** `"false"`, `"0"`, `"no"`, `"n"`

### `parse_args()`

```python
def parse_args():
    """解析命令行参数"""
```

### `main()`

```python
def main():
    """主函数：执行超参数优化"""
```

---

## 命令行参数列表

### 必需参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--scores_path` | str | 评分文件路径 |
| `--trade_support` | int | 风控模型类型（5 或 7） |

### 运行模式参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--afternoon_start` | bool | False | 午盘交易模式 |
| `--plot` | bool | False | 是否绘图（优化时建议关闭） |

### 风控参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--citic_limit` | float | 行业偏离限制 |
| `--cmvg_limit` | float | 市值偏离限制 |
| `--stk_hold_limit` | float | 个股持仓上限 |
| `--other_limit` | float | 风格偏离限制 |
| `--stk_buy_r` | float | 个股买入比例 |
| `--turn_max` | float | 换手率限制 |
| `--mem_hold` | float | 成分股持仓权重约束 |

### 策略参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--strategy` | str | "solve" | 策略类型（solve/topn） |
| `--tot_hold_num` | int | None | 目标持仓数量（TopN） |
| `--daily_sell_num` | int | None | 每日卖出数量（TopN） |
| `--hold_init` | str | "solve" | 持仓初始化方式 |
| `--solver_method` | str | None | 优化求解方法 |

### 优化参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--n_calls` | int | 贝叶斯优化迭代次数 |
| `--n_random_starts` | int | 随机初始点数量 |
| `--lambda_sparse` | float | 稀疏化系数 |

### 其他参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--remove_abnormal` | bool | 是否剔除异常时段数据 |
| `--start_date_shift` | int | 开始日期偏移天数 |
| `--para_name` | str | 参数文件名 |

---

## 核心执行逻辑

```python
def main():
    # 1. 创建参数管理器
    param_manager = ParamManager()

    # 2. 创建回测包装函数
    def create_backtest_wrapper():
        def wrapper():
            params = param_manager.get_param_dict()
            for key, value in params.items():
                if hasattr(config, key):
                    setattr(config, key, value)
            result = run_backtest()
            return result
        return wrapper

    # 3. 加载已保存的参数（作为基准）
    saved_info = param_manager.load_params()
    if saved_info:
        print(f"加载的基准信息比率: {saved_info.get('信息比率', 'N/A')}")

    # 4. 创建优化器并执行
    backtest_wrapper = create_backtest_wrapper()
    optimizer = HyperparameterOptimizer(
        backtest_func=backtest_wrapper,
        param_manager=param_manager,
        n_calls=config.N_CALLS,
        n_random_starts=config.N_RANDOM_STARTS,
        random_state=42,
    )

    optimizer.optimize()
    
    # 5. 保存最佳结果
    best_result = optimizer.get_best_result()
    param_manager.set_params(best_result["params"])
    param_manager.save_params(best_result["info"])
```

---

## 执行步骤

| 步骤 | 说明 |
|------|------|
| 1 | 解析命令行参数，更新 config 配置 |
| 2 | 创建 ParamManager 参数管理器 |
| 3 | 加载已保存的最佳参数（作为优化基准） |
| 4 | 创建回测包装函数，自动同步参数到 config |
| 5 | 创建 HyperparameterOptimizer 优化器 |
| 6 | 执行贝叶斯优化，迭代搜索最优参数 |
| 7 | 保存最佳参数和对应的绩效信息 |

---

## 使用示例

### 1. 基础优化

```bash
python run_optimization.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --n_calls 50 \
    --n_random_starts 10
```

### 2. 午盘模式优化

```bash
python run_optimization.py \
    --scores_path /path/to/scores.csv \
    --trade_support 7 \
    --afternoon_start True \
    --n_calls 100
```

### 3. TopN 策略优化

```bash
python run_optimization.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --strategy topn \
    --tot_hold_num 50 \
    --daily_sell_num 10
```

### 4. 自定义参数范围

```bash
python run_optimization.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --citic_limit 0.05 \
    --turn_max 0.12 \
    --stk_hold_limit 0.015
```

---

## 输出文件

| 文件 | 路径 | 说明 |
|------|------|------|
| 最佳参数 | `para_optimizer_gp/results/optimal_params_trade_support{X}.json` | 最优参数组合 |
| 优化历史 | `para_optimizer_gp/results/optimization_history_trade_support{X}.json` | 所有迭代记录 |

### 输出示例

```
超参数优化系统
========================================================================================================================
加载的基准信息比率: 0.8234
开始贝叶斯优化...
参数空间: ['CITIC_LIMIT', 'CMVG_LIMIT', 'STK_HOLD_LIMIT', 'OTHER_LIMIT', 'STK_BUY_R', 'TURN_MAX', 'MEM_HOLD']
总迭代次数: 50
随机初始点: 10
========================================================================================================================
参数: {'CITIC_LIMIT': 0.0523, 'CMVG_LIMIT': 0.2841, ...}
信息比率: 0.8234, 超额收益: 0.1123, 超额波动: 0.0945, 分数: 0.8234
------------------------------------------------------------------------------------------------------------------------
...
========================================================================================================================
优化完成！
最佳信息比率: 0.8923
最佳参数: {'CITIC_LIMIT': 0.0587, 'CMVG_LIMIT': 0.2983, ...}
```

---

## 注意事项

### 1. 必需参数

| 参数 | 说明 |
|------|------|
| `--scores_path` | 必须提供，无默认值 |
| `--trade_support` | 必须提供，无默认值 |

### 2. 优化时建议关闭绘图

```bash
--plot False   # 减少 I/O 开销，加快优化速度
```

### 3. 迭代次数设置

| 场景 | 推荐 n_calls |
|------|--------------|
| 快速测试 | 20-30 |
| 标准优化 | 50-100 |
| 精细优化 | 100-200 |

### 4. 基准参数加载

- 如果存在已保存的最佳参数，会作为优化基准
- 新参数的超额收益不能低于基准，超额波动不能高于基准

### 5. 随机种子

- 固定 `random_state=42` 保证结果可复现
- 如需不同搜索轨迹，可修改此值
```