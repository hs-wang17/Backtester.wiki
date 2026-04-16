# 主入口脚本 (`run.py`)

## 概述

`run.py` 是整个回测系统的统一入口脚本，负责解析命令行参数、更新配置、并根据运行模式调用相应的回测函数。该脚本支持多种回测模式，包括单时段、早午盘分段、连续两段和通用多段连续交易。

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

### `main`

```python
if __name__ == "__main__":
    args = parse_args()
    config.update_from_args(args)
    
    if config.APM_MODE:
        run_backtest_apm()
    elif config.CONTINUOUS_MODE:
        run_backtest_continuous()
    elif config.CONTINUOUS_GENERAL_MODE:
        run_backtest_continuous_general()
    else:
        run_backtest()
```

---

## 命令行参数列表

### 运行模式参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--afternoon_start` | bool | False | 午盘交易模式 |
| `--apm_mode` | bool | False | 早午盘分段模式 |
| `--call_start` | bool | False | 集合竞价模式 |
| `--continuous_mode` | bool | False | 连续两段交易模式 |
| `--continuous_general_mode` | bool | False | 通用多段连续交易模式 |
| `--twap_mode` | bool | False | TWAP 成交价模式（否则 VWAP） |

### 数据路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `--scores_path` | str | **是** | 评分文件路径 |
| `--noon_scores_path` | str | 否 | 午盘评分文件路径 |
| `--results_path` | str | 否 | 结果输出路径 |

### 风控参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--trade_support` | int | **必需**，风控模型类型（5/7/8） |
| `--citic_limit` | float | 行业偏离限制 |
| `--citic_limit_noon` | float | 午盘行业偏离限制 |
| `--citic_limit_second` | float | 第二段行业偏离限制 |
| `--cmvg_limit` | float | 市值偏离限制 |
| `--stk_hold_limit` | float | 个股持仓上限 |
| `--other_limit` | float | 风格偏离限制 |
| `--stk_buy_r` | float | 个股买入比例 |
| `--turn_max` | float | 换手率限制 |
| `--turn_max_noon` | float | 午盘换手率限制 |
| `--turn_max_second` | float | 第二段换手率限制 |
| `--mem_hold` | float | 成分股持仓权重约束 |

### 策略参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--strategy` | str | "solve" | 策略类型（solve/topn） |
| `--tot_hold_num` | int | None | 目标持仓数量（TopN） |
| `--daily_sell_num` | int | None | 每日卖出数量（TopN） |
| `--hold_init` | str | "solve" | 持仓初始化方式（member/solve） |
| `--solver_method` | str | None | 优化求解方法 |

### 优化参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--n_calls` | int | 贝叶斯优化迭代次数 |
| `--n_random_starts` | int | 随机初始点数量 |
| `--lambda_sparse` | float | 稀疏化系数 |
| `--mix_coefficient` | float | 多模型混合系数 |

### 其他参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `--plot` | bool | 是否绘制结果图表 |
| `--remove_abnormal` | bool | 是否剔除异常时段数据 |
| `--start_date_shift` | int | 开始日期偏移天数 |
| `--para_name` | str | 参数文件名 |

---

## 运行模式选择

```python
if config.APM_MODE:
    run_backtest_apm()                     # 早午盘分段模式
elif config.CONTINUOUS_MODE:
    run_backtest_continuous()              # 连续两段模式
elif config.CONTINUOUS_GENERAL_MODE:
    run_backtest_continuous_general()      # 通用多段连续模式
else:
    run_backtest()                         # 单时段模式（默认）
```

### 模式优先级

| 优先级 | 模式 | 说明 |
|--------|------|------|
| 1 | `APM_MODE` | 早午盘分段（上午+午盘） |
| 2 | `CONTINUOUS_MODE` | 连续两段（如 0-15, 15-30 分钟） |
| 3 | `CONTINUOUS_GENERAL_MODE` | 通用多段（如 6 段，每段 5 分钟） |
| 4 | 默认 | 单时段回测 |

---

## 使用示例

### 1. 基础单时段回测

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5
```

### 2. 午盘模式

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 7 \
    --afternoon_start True
```

### 3. 早午盘分段模式

```bash
python run.py \
    --scores_path /path/to/morning_scores.csv \
    --noon_scores_path /path/to/noon_scores.csv \
    --trade_support 5 \
    --apm_mode True
```

### 4. 连续两段模式

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 7 \
    --continuous_mode True \
    --twap_mode True
```

### 5. TopN 策略

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --strategy topn \
    --tot_hold_num 50 \
    --daily_sell_num 10
```

### 6. 自定义风控参数

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --citic_limit 0.08 \
    --turn_max 0.12 \
    --stk_hold_limit 0.015
```

### 7. 参数优化模式（不绘图）

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 5 \
    --plot False \
    --para_name optimization_run_001
```

### 8. 多模型混合

```bash
python run.py \
    --scores_path /path/to/model1.csv,/path/to/model2.csv \
    --trade_support 7 \
    --mix_coefficient 0.6
```

---

## 完整命令行示例

```bash
python run.py \
    --scores_path /home/haris/mymodel/predictions/StockPredictor_20251231.csv \
    --noon_scores_path /home/haris/mymodel_noon/predictions/StockPredictor_20260302.csv \
    --trade_support 5 \
    --apm_mode True \
    --strategy solve \
    --citic_limit 0.06 \
    --citic_limit_noon 0.04 \
    --turn_max 0.09 \
    --turn_max_noon 0.06 \
    --stk_hold_limit 0.0106 \
    --mem_hold 0.2 \
    --plot True \
    --results_path /home/haris/results/backtests
```

---

## 注意事项

### 1. 必需参数

| 参数 | 说明 |
|------|------|
| `--scores_path` | 必须提供，无默认值 |
| `--trade_support` | 必须提供，无默认值 |

### 2. 模式互斥

以下模式应只启用一个：
- `--apm_mode`
- `--continuous_mode`
- `--continuous_general_mode`
- 默认模式（都不启用）

### 3. 参数优先级

1. 命令行参数（最高优先级）
2. `config.py` 中的 `update_from_args()` 设置
3. `config.py` 中的默认值

### 4. 布尔参数使用

```bash
# 正确用法
--plot True
--plot False
--afternoon_start True

# 也支持
--plot 1
--plot 0
--afternoon_start yes
```

### 5. 多评分文件

```bash
# 多个评分文件用逗号分隔
--scores_path /path/to/model1.csv,/path/to/model2.csv
```

---

## 扩展指南

### 添加新模式

```python
# 1. 在 parse_args 中添加新参数
parser.add_argument("--new_mode", type=str2bool, default=False, help="New mode")

# 2. 在 config.update_from_args 中处理
if hasattr(args, "new_mode") and args.new_mode is not None:
    config.NEW_MODE = args.new_mode

# 3. 在主入口添加分支
elif config.NEW_MODE:
    run_backtest_new()
```

### 添加新参数

```python
# 1. 在 parse_args 中添加
parser.add_argument("--new_param", type=float, default=None, help="New parameter")

# 2. 在 config.update_from_args 中处理
if hasattr(args, "new_param") and args.new_param is not None:
    config.NEW_PARAM = args.new_param
```

---

## 依赖项

```bash
pip install pandas numpy
```

| 依赖 | 用途 |
|------|------|
| `src` | 回测框架模块 |
| `argparse` | 命令行参数解析 |
```