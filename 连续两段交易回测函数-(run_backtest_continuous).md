# 连续两段交易回测函数 (`run_backtest_continuous`)

## 概述

`run_backtest_continuous` 是回测框架的进阶版本，实现了**日内连续两段交易**机制。与 `run_backtest_apm` 的上午/午盘分段不同，该函数支持在交易日内任意两个连续时间段进行交易，并实现了**动态评分调整**——第二次交易的评分会根据第一段的实际涨跌幅进行实时修正。

## 三种回测模式对比

| 特性 | `run_backtest` | `run_backtest_apm` | `run_backtest_continuous` |
|------|----------------|---------------------|---------------------------|
| 交易时段 | 单次 | 上午 + 午盘 | 两段连续时段 |
| 时段间隔 | N/A | 午间休市（~1.5小时） | 可配置（如 15分钟） |
| 评分更新 | 固定 | 使用午盘独立评分 | **动态调整**（基于实时涨跌） |
| 成交价文件 | 1个 | 2个（上/午盘） | 2个（第一段/第二段） |
| 策略函数 | `solve_strategy` | `solve_strategy` + `solve_strategy_noon` | `solve_strategy` + `solve_strategy_second` |
| 适用场景 | 低频策略 | 中频策略 | 高频/日内策略 |

## 函数签名

```python
def run_backtest_continuous():
    """
    Run backtest with two continuous trading sessions.

    Returns
    -------
    A dictionary containing the backtesting result (when PLOT=False).
    """
```

---

## 执行流程

```mermaid
flowchart TD
    subgraph A[数据加载]
        A1[加载基础行情数据]
        A2[加载第一段/第二段成交价]
        A3[加载评分数据]
        A4[加载风控因子]
    end

    subgraph B[日期对齐]
        B1[对齐公共日期和股票池]
    end

    subgraph C[逐日循环]
        C1[获取当日行情]
        C2[获取风控因子]
        C3[筛选股票池]
        
        subgraph C_S1[第一段交易]
            C_S1_1[开盘刷新账户]
            C_S1_2[生成策略信号]
            C_S1_3[执行交易<br/>成交价: td_first_open]
            C_S1_4[记录可卖出金额]
        end
        
        subgraph C_S2[第二段交易]
            C_S2_1[更新账户总资产]
            C_S2_2[动态调整评分<br/>评分 = 原评分 + 涨跌幅]
            C_S2_3[生成第二段策略信号]
            C_S2_4[执行交易<br/>成交价: td_second_open]
            C_S2_5[计算风格偏离]
        end
        
        C1 --> C2 --> C3 --> C_S1
        C_S1 --> C_S2
        C_S2 --> C4{下一交易日}
        C4 -->|是| C1
    end

    subgraph D[结果汇总]
        D1[合并净值曲线]
        D2[绩效分析]
        D3[输出结果]
    end

    A --> B --> C --> D
```

---

## 一、数据加载阶段

### 1.1 成交价文件命名规则

```python
if config.AFTERNOON_START:
    # 午盘模式：使用 121-136 和 136-151 分钟区间（约 13:00-14:16 和 14:16-15:00）
    vwap_first_df = pd.read_feather(os.path.join(config.VWAP_TWAP_PATH, "vwap_121_136.fea"))
    vwap_second_df = pd.read_feather(os.path.join(config.VWAP_TWAP_PATH, "vwap_136_151.fea"))
else:
    # 全天模式：使用 0-15 和 15-30 分钟区间（开盘后前两个15分钟）
    vwap_first_df = pd.read_feather(os.path.join(config.VWAP_TWAP_PATH, "vwap_0_15.fea"))
    vwap_second_df = pd.read_feather(os.path.join(config.VWAP_TWAP_PATH, "vwap_15_30.fea"))
```

**时段说明：**

| 模式 | 第一段 | 第二段 | 说明 |
|------|--------|--------|------|
| 全天模式 | 0-15 分钟 | 15-30 分钟 | 开盘后前30分钟，分两段交易 |
| 午盘模式 | 121-136 分钟 | 136-151 分钟 | 午盘后段，分两段交易 |

**分钟说明：**
- 全天模式：9:30 开盘，0-15 分钟 = 9:30-9:45，15-30 分钟 = 9:45-10:00
- 午盘模式：13:00 开盘，121 分钟 ≈ 13:01，136 分钟 ≈ 13:16，151 分钟 ≈ 13:31

### 1.2 评分数据

```python
if config.AFTERNOON_START or config.CALL_START:
    scores_single = pd.read_csv(path, index_col=0).T.sort_index().dropna(how="all")
else:
    scores_single = pd.read_csv(path, index_col=0).T.sort_index().shift(1).dropna(how="all")
```

与 `run_backtest_apm` 不同，该函数使用**单一评分源**，但会在第二段交易前进行动态调整。

---

## 二、连续交易核心机制

### 2.1 动态评分调整

这是 `run_backtest_continuous` 的核心创新点：

```python
params['td_score'] = [score.add(td_second_open / td_first_open - 1, fill_value=0) for score in td_score]
```

**计算公式：**
```
调整后评分 = 原评分 + (第二段开盘价 / 第一段开盘价 - 1)
          = 原评分 + 第一段涨跌幅
```

**设计理念：**

```mermaid
flowchart LR
    subgraph 第一段交易
        S1_1[基于原评分买入]
        S1_2[持有并经历涨跌]
    end
    
    subgraph 动态调整
        ADJ1[计算第一段涨跌幅]
        ADJ2[调整评分 = 原评分 + 涨跌幅]
    end
    
    subgraph 第二段交易
        S2_1[基于调整后评分决策]
        S2_2[买入/卖出操作]
    end
    
    S1_1 --> S1_2 --> ADJ1
    ADJ1 --> ADJ2 --> S2_1 --> S2_2
```

**逻辑解释：**
- 如果第一段上涨（`td_second_open > td_first_open`），该股票的评分提高
- 如果第一段下跌，评分降低
- 这反映了**动量效应**：近期表现好的股票可能继续表现好

### 2.2 时段配置

```python
# 全天模式：开盘后连续两段
# 第一段：9:30 - 9:45 (0-15分钟)
# 第二段：9:45 - 10:00 (15-30分钟)

# 午盘模式：午盘连续两段
# 第一段：13:00 - 13:16 (121-136分钟)
# 第二段：13:16 - 13:31 (136-151分钟)
```

---

## 三、逐日循环详解

### 3.1 获取分段行情数据

```python
td_first_open, td_second_open, td_close, td_preclose, td_adj, td_score, td_upper, td_lower, last_zt = get_daily_price_continuous(
    str(date), vwap_first_df, vwap_second_df, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df
)
```

**返回值说明：**

| 变量 | 说明 |
|------|------|
| `td_first_open` | 第一段成交价 |
| `td_second_open` | 第二段成交价 |
| `td_close` | 收盘价 |
| `td_preclose` | 昨日收盘价 |
| `td_adj` | 复权因子 |
| `td_score` | 原始评分 |
| `td_upper` | 涨停价 |
| `td_lower` | 跌停价 |
| `last_zt` | 昨日涨停标记 |

### 3.2 第一段交易

```python
"""first trading"""

# 开盘刷新
act = s.refresh_open(td_upper, td_lower, td_preclose.to_dict(), td_adj)

# 策略信号
if config.STRATEGY == "solve":
    to_buy_s, to_sell_s = solve_strategy(s, act, **params)
elif config.STRATEGY == "topn":
    to_buy_s, to_sell_s = topn_strategy(s, act, **params)

# 执行交易
hold_df, sellable_amt = record_trade(
    s, td_first_open, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, sell_s, 
    hold_df_dict, trade_df_dict, "0", None
)
```

**交易标识：** `"0"` 表示第一段交易

### 3.3 第二段交易

```python
"""second trading"""

# 更新账户
act = s.cal_total()

# 动态调整评分
params['td_score'] = [score.add(td_second_open / td_first_open - 1, fill_value=0) for score in td_score]

# 第二段策略
if config.STRATEGY == "solve":
    to_buy_s, to_sell_s = solve_strategy_second(s, act, sellable_amt, **params)
elif config.STRATEGY == "topn":
    to_buy_s, to_sell_s = topn_strategy(s, act, **params)

# 执行交易
hold_df, sellable_amt = record_trade(
    s, td_second_open, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, sell_s, 
    hold_df_dict, trade_df_dict, "1", td_close
)
```

**交易标识：** `"1"` 表示第二段交易

---

## 四、评分调整详解

### 4.1 调整公式

```python
adjusted_score = original_score + (second_price / first_price - 1)
```

### 4.2 示例说明

| 股票 | 原评分 | 第一段价 | 第二段价 | 涨跌幅 | 调整后评分 |
|------|--------|----------|----------|--------|------------|
| A | 1.5 | 10.0 | 10.5 | +5% | 1.5 + 0.05 = 1.55 |
| B | 1.5 | 10.0 | 9.8 | -2% | 1.5 - 0.02 = 1.48 |
| C | 0.8 | 10.0 | 11.0 | +10% | 0.8 + 0.10 = 0.90 |

### 4.3 处理多评分模型

```python
if isinstance(td_score, list):
    # 多模型集成：对每个模型分别调整
    adjusted_scores = []
    for score in td_score:
        adjusted = score.add(td_second_open / td_first_open - 1, fill_value=0)
        adjusted_scores.append(adjusted)
    params['td_score'] = adjusted_scores
else:
    # 单模型：直接调整
    params['td_score'] = td_score.add(td_second_open / td_first_open - 1, fill_value=0)
```

---

## 五、交易记录管理

### 5.1 键名规则

```python
# 第一段交易使用 "date0" 键
buy_s[date + "0"]   # 例：202401010
sell_s[date + "0"]

# 第二段交易使用 "date1" 键
buy_s[date + "1"]   # 例：202401011
sell_s[date + "1"]
```

### 5.2 换手率计算

```python
td_turnover = (
    buy_s[date + "0"] + sell_s[date + "0"] +   # 第一段交易额
    buy_s[date + "1"] + sell_s[date + "1"]     # 第二段交易额
) / act_s[date] * 0.5
```

---

## 六、配置参数说明

### 新增/扩展参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `VWAP_TWAP_PATH` | 分段成交价数据路径 | - |
| `AFTERNOON_START` | 午盘模式开关 | False |
| `TWAP_MODE` | TWAP/VWAP 切换 | False |
| `CALL_START` | 集合竞价模式 | False |

### 时段配置示例

```python
# src/config.py

# 全天模式（开盘后前30分钟）
AFTERNOON_START = False
VWAP_TWAP_PATH = "data/vwap_segments/"

# 午盘模式（午盘后段）
AFTERNOON_START = True
VWAP_TWAP_PATH = "data/vwap_segments_noon/"
```

---

## 七、三种模式使用场景

### 场景一：开盘动量策略

```python
# 全天模式，捕捉开盘动量
config.AFTERNOON_START = False
config.STRATEGY = "topn"
config.TWAP_MODE = False

# 逻辑：
# 第一段（9:30-9:45）：基于隔夜评分建仓
# 第二段（9:45-10:00）：根据开盘15分钟表现调整
```

### 场景二：午盘反转策略

```python
# 午盘模式，捕捉午盘反转
config.AFTERNOON_START = True
config.STRATEGY = "solve"
config.TWAP_MODE = True

# 逻辑：
# 第一段（13:00-13:16）：基于午间评分建仓
# 第二段（13:16-13:31）：根据午盘前段表现调整
```

### 场景三：高频日内策略

```python
# 自定义时段（需修改源码）
# 可扩展为 30-45、45-60 等多段
config.AFTERNOON_START = False
# 修改 vwap_first_df, vwap_second_df 文件
```

---

## 八、与 `run_backtest_apm` 的关键区别

```mermaid
flowchart TD
    subgraph APM[run_backtest_apm]
        APM1[上午评分<br/>shift(1) 昨日数据]
        APM2[上午交易<br/>成交价: VWAP_AM]
        APM3[午间休市<br/>评分更新]
        APM4[午盘评分<br/>NOON_SCORES_PATH]
        APM5[午盘交易<br/>成交价: VWAP_PM]
    end
    
    subgraph CONT[run_backtest_continuous]
        CONT1[原始评分<br/>单一数据源]
        CONT2[第一段交易<br/>成交价: VWAP_FIRST]
        CONT3[连续交易<br/>无休市间隔]
        CONT4[动态调整评分<br/>原评分 + 涨跌幅]
        CONT5[第二段交易<br/>成交价: VWAP_SECOND]
    end
    
    APM1 --> APM2 --> APM3 --> APM4 --> APM5
    CONT1 --> CONT2 --> CONT3 --> CONT4 --> CONT5
```

| 对比维度 | `run_backtest_apm` | `run_backtest_continuous` |
|----------|---------------------|---------------------------|
| 时段间隔 | 有午间休市 | 连续（无间隔） |
| 评分来源 | 两套独立评分 | 一套评分 + 动态调整 |
| 调整逻辑 | 直接替换 | 基于涨跌幅修正 |
| 适用频率 | 中频（日频调仓） | 高频（日内调仓） |
| 数据要求 | 午盘独立评分 | 仅需原始评分 |

---

## 九、输出文件

### 绘图模式输出

| 策略类型 | 模式 | 输出文件 |
|----------|------|----------|
| solve | 午盘 | `{STRATEGY_NAME}_afternoon_trade_support{TRADE_SUPPORT}_continuous_hold_df.csv` |
| topn | 午盘 | `{STRATEGY_NAME}_afternoon_topn_continuous_hold_df.csv` |
| solve | 全天 | `{STRATEGY_NAME}_trade_support{TRADE_SUPPORT}_continuous_hold_df.csv` |
| topn | 全天 | `{STRATEGY_NAME}_topn_continuous_hold_df.csv` |

### 文件名标识

- `continuous`：标识为连续两段交易模式
- `afternoon`：标识为午盘模式
- `trade_support{5/7/barra}`：风控因子维度

---

## 十、使用示例

### 基本用法

```python
import src.config as config

# 配置为全天连续两段模式
config.AFTERNOON_START = False
config.STRATEGY = "solve"
config.TWAP_MODE = False
config.TRADE_SUPPORT = 5
config.PLOT = True

# 配置成交价路径
config.VWAP_TWAP_PATH = "data/vwap_segments/"

# 运行回测
from src.backtest_continuous import run_backtest_continuous
run_backtest_continuous()
```

### 午盘连续模式

```python
# 配置为午盘连续两段模式
config.AFTERNOON_START = True
config.STRATEGY = "topn"
config.TWAP_MODE = True
config.PLOT = True

config.VWAP_TWAP_PATH = "data/vwap_segments_noon/"

run_backtest_continuous()
```

### 参数优化模式

```python
config.PLOT = False
config.PARA_NAME = "continuous_optimization"

# 批量测试不同时段
for segment in ["0_15", "15_30", "30_45"]:
    config.VWAP_TWAP_PATH = f"data/vwap_{segment}/"
    run_backtest_continuous()
```

---

## 十一、注意事项

### 1. 数据要求
- 必须有分段的成交价数据（如 `vwap_0_15.fea`、`vwap_15_30.fea`）
- 分段数据的时间粒度必须一致
- 建议使用分钟级数据计算 VWAP/TWAP

### 2. 评分调整边界
- 涨跌幅可能很大（如涨停/跌停），需考虑极端情况
- 建议对调整后的评分设置上下限

### 3. 交易成本
- 两段交易分别产生交易费用
- 高频交易可能导致成本显著增加

### 4. 流动性考虑
- 开盘后前15分钟流动性通常较好
- 午盘后段流动性可能下降

### 5. 策略过拟合风险
- 动态调整评分可能引入过拟合
- 建议使用较长回测周期验证

---

## 十二、扩展建议

### 扩展为多段交易

```python
# 可扩展为 N 段连续交易
NUM_SEGMENTS = 4
SEGMENT_TIMES = [(0, 15), (15, 30), (30, 45), (45, 60)]

for i in range(NUM_SEGMENTS):
    # 加载第 i 段成交价
    vwap_df = pd.read_feather(f"vwap_{SEGMENT_TIMES[i][0]}_{SEGMENT_TIMES[i][1]}.fea")
    # 动态调整评分
    adjusted_score = score + cumulative_return
    # 执行交易
    record_trade(...)
```

### 引入衰减因子

```python
# 近期涨跌幅权重更高
decay_factor = 0.5
adjusted_score = original_score + decay_factor * momentum
```

### 基于波动率调整

```python
# 高波动股票降低评分调整幅度
volatility = calculate_volatility(stock)
adjusted_score = original_score + momentum / (1 + volatility)
```

### 止损机制

```python
# 如果第一段跌幅超过阈值，第二段强制卖出
if first_segment_return < -0.03:  # 跌幅超过3%
    to_sell_s[code] = hold_volume  # 清仓
```