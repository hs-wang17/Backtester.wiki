# 配置文件模块 (`config.py`)

## 概述

`config.py` 是整个回测框架的核心配置文件，集中管理所有回测参数、数据路径、策略参数和风控约束。该模块支持通过命令行参数动态更新配置，便于批量实验和参数优化。

---

## 一、路径配置

### 1.1 数据路径

```python
BASE_DIR = os.path.dirname(os.path.abspath(__file__))

# 回测数据输入
DATA_PATH = r"/home/haris/data/trade_support_data"

# 回测结果输出
RESULT_PATH = r"/home/haris/results/backtests"

# 日频基础数据
DAILY_DATA_PATH = r"/home/haris/data/data_frames"

# 风控因子数据路径
SUPPORT5_PATH = r"/home/haris/data/trade_support_data/trade_support5"
SUPPORT7_PATH = r"/home/haris/data/trade_support_data/trade_support7"
SUPPORTBARRA_PATH = r"/home/haris/data/trade_support_data/trade_support_barra"

# VWAP/TWAP 分段数据路径
VWAP_TWAP_PATH = r"/home/haris/raid0/shared/haris/vwap_twap"

# 评分数据路径
SCORES_PATH = r"/home/haris/mymodel/predictions/StockPredictor_20251231_merged.csv"
NOON_SCORES_PATH = r"/home/haris/mymodel_noon/predictions/StockPredictor_20260302_merged.csv"
```

### 1.2 路径说明

| 变量 | 说明 |
|------|------|
| `DATA_PATH` | 回测辅助数据（成交价等） |
| `RESULT_PATH` | 回测结果输出目录 |
| `DAILY_DATA_PATH` | 日频基础数据（涨停/跌停/收盘价等） |
| `SUPPORT5_PATH` | 5因子风控模型数据 |
| `SUPPORT7_PATH` | 7因子风控模型数据 |
| `SUPPORTBARRA_PATH` | Barra 多因子模型数据 |
| `VWAP_TWAP_PATH` | VWAP/TWAP 分段成交价数据 |
| `SCORES_PATH` | 早盘评分预测文件 |
| `NOON_SCORES_PATH` | 午盘评分预测文件 |

---

## 二、运行模式配置

```python
STRATEGY_NAME = os.path.splitext(os.path.basename(SCORES_PATH))[0]  # 打分名称
PLOT = True                     # 是否绘制回测结果
AFTERNOON_START = True          # 是否为午盘交易模式
APM_MODE = False                # 是否为早午盘交易模式
CALL_START = False              # 是否为集合竞价模式
CONTINUOUS_MODE = False         # 是否为两阶段连续交易模式
CONTINUOUS_GENERAL_MODE = False # 是否为连续交易模式
TWAP_MODE = False               # 是否为TWAP模式
```

### 模式说明

| 模式 | 变量 | 说明 | 使用函数 |
|------|------|------|----------|
| 全天单段 | `AFTERNOON_START=False, APM_MODE=False` | 全天一次交易 | `run_backtest` |
| 午盘模式 | `AFTERNOON_START=True` | 仅午盘交易 | `run_backtest` |
| 早午盘模式 | `APM_MODE=True` | 上午+午盘两次交易 | `run_backtest_apm` |
| 集合竞价模式 | `CALL_START=True` | 集合竞价交易 | `run_backtest` |
| 两段连续模式 | `CONTINUOUS_MODE=True` | 连续两段交易 | `run_backtest_continuous` |
| 通用连续模式 | `CONTINUOUS_GENERAL_MODE=True` | 多段连续交易 | - |

### 成交价模式

| 变量 | 说明 |
|------|------|
| `TWAP_MODE=False` | 使用 VWAP（成交量加权平均价） |
| `TWAP_MODE=True` | 使用 TWAP（时间加权平均价） |

---

## 三、策略参数

```python
SOLVER_METHOD = "basic"     # 组合优化方法(单阶段/两阶段)
STRATEGY = "solve"          # 选股策略(组合优化/topn)
TOT_HOLD_NUM = 200          # 持仓个股数
DAILY_SELL_NUM = 20         # 每日卖出个数
HOLD_INIT = "solve"         # 持仓初始化策略(组合优化/topn)
START_DATE_SHIFT = 0        # 开始日期偏移
LAMBDA_SPARSE = 0.0         # 稀疏化系数
MIX_COEFFICIENT = 1.0       # 多打分策略集成混合系数
```

### 策略说明

| 参数 | 可选值 | 说明 |
|------|--------|------|
| `STRATEGY` | `"solve"` / `"topn"` | 优化求解策略 / TopN选股策略 |
| `HOLD_INIT` | `"solve"` / `"member"` | 优化求解初始化 / 成分股初始化 |
| `SOLVER_METHOD` | `"basic"` / 其他 | 优化求解器方法 |

### TopN 策略参数

| 参数 | 说明 |
|------|------|
| `TOT_HOLD_NUM` | 目标持仓股票数量 |
| `DAILY_SELL_NUM` | 每日最大卖出股票数量 |

### 多模型集成

```python
MIX_COEFFICIENT = 1.0  # 第一模型权重，第二模型权重 = 1 - MIX_COEFFICIENT
```

---

## 四、指数配置

```python
IDX_NAME = "zz1000"

if IDX_NAME == "zz1000":
    IDX_NAME_CN = "中证1000"
    FUTURE_BASIS = 0.08
elif IDX_NAME == "zz500":
    IDX_NAME_CN = "中证500"
    FUTURE_BASIS = 0.04
elif IDX_NAME == "hs300":
    IDX_NAME_CN = "沪深300"
    FUTURE_BASIS = 0.0
elif IDX_NAME == "A500":
    IDX_NAME_CN = "中证A500"
    FUTURE_BASIS = 0.0
```

### 指数选项

| `IDX_NAME` | `IDX_NAME_CN` | `FUTURE_BASIS` |
|------------|---------------|----------------|
| `"zz1000"` | 中证1000 | 0.08 |
| `"zz500"` | 中证500 | 0.04 |
| `"hs300"` | 沪深300 | 0.00 |
| `"A500"` | 中证A500 | 0.00 |

---

## 五、风控模型配置

```python
TRADE_SUPPORT = 5  # 风控因子维度
```

### 风控模型选项

| 值 | 模型 | 因子类型 |
|----|------|----------|
| `5` | 5因子模型 | 行业 + 市值 + 3风格 |
| `7` | 7因子模型 | 行业 + 市值 + 5风格 |
| `8` | Barra 模型 | Barra 多因子 |

---

## 六、资金配置

```python
INITIAL_MONEY = 200000000.0   # 初始资金 2亿
INITIAL_MONEY = 10010000.0    # 初始资金 约1001万（覆盖上一行）
```

**注意：** 第二个赋值会覆盖第一个，实际初始资金为 `10,010,000` 元（约 1001 万）。

---

## 七、风控约束参数

### 7.1 参数列表

| 参数 | 说明 | 典型范围 |
|------|------|----------|
| `CITIC_LIMIT` | 行业偏离限制（早盘） | 0 ~ 0.5 |
| `CITIC_LIMIT_NOON` | 行业偏离限制（午盘） | 0 ~ 0.5 |
| `CITIC_LIMIT_SECOND` | 行业偏离限制（第二段） | 0 ~ 0.5 |
| `CMVG_LIMIT` | 市值偏离限制 | 0 ~ 0.5 |
| `STK_HOLD_LIMIT` | 单只个股持仓上限 | 0 ~ 0.02 |
| `OTHER_LIMIT` | 风格因子偏离限制 | 0 ~ 2 |
| `STK_BUY_R` | 单只个股买入比例 | 0.001 ~ 0.02 |
| `TURN_MAX` | 换手率限制（早盘） | 0.03 ~ 0.2 |
| `TURN_MAX_NOON` | 换手率限制（午盘） | 0.03 ~ 0.2 |
| `TURN_MAX_SECOND` | 换手率限制（第二段） | 0.03 ~ 0.2 |
| `MEM_HOLD` | 成分股持仓权重约束 | 0 ~ 0.4 |

### 7.2 TRADE_SUPPORT=5 默认参数

```python
CITIC_LIMIT = 0.06           # 行业偏离 ±6%
CITIC_LIMIT_NOON = 0.06      # 午盘行业偏离 ±6%
CITIC_LIMIT_SECOND = 0.06    # 第二段行业偏离 ±6%
CMVG_LIMIT = 0.2             # 市值偏离 ±20%
STK_HOLD_LIMIT = 0.0106      # 个股持仓 ≤1.06%
OTHER_LIMIT = 1.08           # 风格偏离 ±108%
STK_BUY_R = 0.0072           # 个股买入比例 ≤0.72%
TURN_MAX = 0.09              # 换手率 ≤9%
TURN_MAX_NOON = 0.09         # 午盘换手率 ≤9%
TURN_MAX_SECOND = 0.09       # 第二段换手率 ≤9%
MEM_HOLD = 0.2               # 成分股权重 ≥20%
```

### 7.3 TRADE_SUPPORT=7 默认参数

**单模型：**
```python
CITIC_LIMIT = 0.0
CMVG_LIMIT = 0.5
STK_HOLD_LIMIT = 0.0093646643386971
OTHER_LIMIT = 0.5
STK_BUY_R = 0.02
TURN_MAX = 0.06371569969647878
MEM_HOLD = 0.0
```

**多模型：** 参数乘以 1.5 倍

### 7.4 TRADE_SUPPORT=8 默认参数

```python
CITIC_LIMIT = 0.0
CMVG_LIMIT = 0.24
STK_HOLD_LIMIT = 0.01
OTHER_LIMIT = 0.4
STK_BUY_R = 0.015
TURN_MAX = 0.04
MEM_HOLD = 0.1
```

---

## 八、优化参数

```python
N_CALLS = 200           # 高斯过程优化调用次数
N_RANDOM_STARTS = 100   # 高斯过程优化随机起始点次数
REMOVE_ABNORMAL = False # 是否剔除异常数据
```

| 参数 | 说明 | 用途 |
|------|------|------|
| `N_CALLS` | 贝叶斯优化迭代次数 | 参数优化 |
| `N_RANDOM_STARTS` | 随机初始点数量 | 参数优化 |
| `REMOVE_ABNORMAL` | 是否剔除异常时段数据 | 绩效分析 |

---

## 九、命令行参数更新

### 9.1 `update_from_args(args)` 函数

```python
def update_from_args(args):
    """从命令行参数更新配置"""
```

**支持的命令行参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| `--mix_coefficient` | float | 多模型混合系数 |
| `--results_path` | str | 结果输出路径 |
| `--scores_path` | str | 评分文件路径（支持逗号分隔多文件） |
| `--noon_scores_path` | str | 午盘评分文件路径 |
| `--trade_support` | int | 风控模型类型（5/7/8） |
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
| `--mem_hold` | float | 成分股权重约束 |
| `--plot` | bool | 是否绘图 |
| `--afternoon_start` | bool | 午盘模式 |
| `--apm_mode` | bool | 早午盘模式 |
| `--call_start` | bool | 集合竞价模式 |
| `--continuous_mode` | bool | 两段连续模式 |
| `--twap_mode` | bool | TWAP模式 |
| `--solver_method` | str | 优化求解方法 |
| `--strategy` | str | 策略类型 |
| `--tot_hold_num` | int | 目标持仓数 |
| `--daily_sell_num` | int | 每日卖出数 |
| `--hold_init` | str | 初始化方式 |
| `--start_date_shift` | int | 日期偏移 |
| `--lambda_sparse` | float | 稀疏化系数 |
| `--remove_abnormal` | bool | 剔除异常数据 |

### 9.2 多模型集成逻辑

```python
if "," in args.scores_path:
    SCORES_PATH = [p.strip() for p in args.scores_path.split(",")]
    NOON_SCORES_PATH = [p.strip() for p in args.noon_scores_path.split(",")]
    # 策略名称: model1+model2_mix0.5
    STRATEGY_NAME = "+".join(os.path.splitext(os.path.basename(p))[0] 
                              for p in SCORES_PATH + NOON_SCORES_PATH) 
                    + f"_mix{MIX_COEFFICIENT:.1f}"
```

---

## 十、使用示例

### 10.1 直接修改配置文件

```python
import src.config as config

# 修改回测参数
config.INITIAL_MONEY = 50000000      # 5000万初始资金
config.STRATEGY = "topn"             # 使用 TopN 策略
config.TOT_HOLD_NUM = 50             # 持有50只股票
config.PLOT = True                   # 输出图表

# 运行回测
from src.backtest import run_backtest
run_backtest()
```

### 10.2 命令行参数覆盖

```bash
python run.py \
    --scores_path /path/to/scores.csv \
    --trade_support 7 \
    --citic_limit 0.05 \
    --turn_max 0.1 \
    --strategy solve \
    --plot True
```

### 10.3 参数优化脚本

```python
import src.config as config

# 批量测试不同参数组合
for turn_max in [0.05, 0.08, 0.10, 0.12]:
    config.TURN_MAX = turn_max
    config.PLOT = False
    config.PARA_NAME = f"turnmax_{turn_max}"
    
    info = run_backtest()
    results.append({
        "turn_max": turn_max,
        "sharpe": info["夏普比率"],
        "return": info["年化收益"]
    })
```

### 10.4 查看当前配置

```python
import src.config as config

# 打印所有配置参数
print(f"策略类型: {config.STRATEGY}")
print(f"初始资金: {config.INITIAL_MONEY:,.0f}")
print(f"行业限制: {config.CITIC_LIMIT}")
print(f"换手率限制: {config.TURN_MAX}")
```

---

## 十一、注意事项

### 11.1 路径格式

- Linux 系统使用 `/home/user/path` 格式
- Windows 系统需使用 `C:\\path\\to\\file` 或 `r"C:\path\to\file"`

### 11.2 参数覆盖顺序

1. 配置文件默认值
2. `TRADE_SUPPORT` 对应的默认参数
3. 命令行参数（最高优先级）

### 11.3 初始资金重复赋值

```python
INITIAL_MONEY = 200000000.0   # 第一行
INITIAL_MONEY = 10010000.0    # 第二行覆盖
```

实际使用 `10,010,000` 元，如需使用 2 亿请注释第二行。

### 11.4 模式互斥性

以下模式应同时只启用一个：
- `AFTERNOON_START`
- `APM_MODE`
- `CALL_START`
- `CONTINUOUS_MODE`
- `CONTINUOUS_GENERAL_MODE`

### 11.5 评分文件格式

- 支持 CSV 格式
- 索引为日期，列为股票代码
- 值表示预测评分

---

## 十二、扩展指南

### 12.1 添加新参数

```python
# 在 config.py 中添加
NEW_PARAMETER = 0.5

# 在 update_from_args 中添加
if hasattr(args, "new_parameter") and args.new_parameter is not None:
    NEW_PARAMETER = args.new_parameter
```

### 12.2 添加新指数

```python
elif IDX_NAME == "zz800":
    IDX_NAME_CN = "中证800"
    FUTURE_BASIS = 0.06
```

### 12.3 添加新风控模型

```python
elif TRADE_SUPPORT == 9:
    CITIC_LIMIT = 0.03
    CMVG_LIMIT = 0.15
    # ... 其他参数
```

### 12.4 自定义结果路径

```python
import datetime
timestamp = datetime.datetime.now().strftime("%Y%m%d_%H%M%S")
config.RESULT_PATH = f"/path/to/results/run_{timestamp}"
```