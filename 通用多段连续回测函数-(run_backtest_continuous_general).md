# 通用多段连续回测函数 (`run_backtest_continuous_general`)

## 概述

`run_backtest_continuous_general` 是回测框架中最通用的版本，支持**任意数量交易时段**的连续回测。该函数将交易日划分为多个连续的短时段（如每5分钟一段），在每个时段结束时根据最新价格动态调整评分并重新优化持仓，实现高频日内交易策略的回测。

## 与 `run_backtest_continuous` 的对比

| 特性 | `run_backtest_continuous` | `run_backtest_continuous_general` |
|------|---------------------------|-----------------------------------|
| 交易时段数 | 固定 2 段 | **可配置 N 段**（默认 6 段） |
| 时段间隔 | 固定（如 15 分钟） | **可配置**（如 5 分钟） |
| 评分调整 | 第一段结束后调整一次 | **每段结束后连续调整** |
| 换手率计算 | 单次换手率 | **累计换手率 / 时段数** |
| 扩展性 | 需修改代码 | **配置即可扩展** |

---

## 函数签名

```python
def run_backtest_continuous_general():
    """
    运行通用多段连续回测

    Returns
    -------
    A dictionary containing the backtesting result (when PLOT=False).
    """
```

---

## 一、时段配置

### 1.1 默认时段划分

```python
# 早盘时段（开盘后30分钟，每5分钟一段）
intervals_morning = [
    (0, 5),    # 09:30 - 09:35
    (5, 10),   # 09:35 - 09:40
    (10, 15),  # 09:40 - 09:45
    (15, 20),  # 09:45 - 09:50
    (20, 25),  # 09:50 - 09:55
    (25, 30),  # 09:55 - 10:00
]

# 午盘时段（午盘后30分钟，每5分钟一段）
intervals_noon = [
    (121, 126),  # 13:01 - 13:06
    (126, 131),  # 13:06 - 13:11
    (131, 136),  # 13:11 - 13:16
    (136, 141),  # 13:16 - 13:21
    (141, 146),  # 13:21 - 13:26
    (146, 151),  # 13:26 - 13:31
]
```

### 1.2 时段数据加载

```python
if config.AFTERNOON_START:
    # 午盘模式：使用午盘时段
    intervals = intervals_noon
else:
    # 早盘模式：使用早盘时段
    intervals = intervals_morning

# 加载所有时段的 VWAP/TWAP 数据
vwap_df_list = [
    pd.read_feather(os.path.join(config.VWAP_TWAP_PATH, f"vwap_{start}_{end}.fea"))
    for start, end in intervals
]
```

### 1.3 时段参数对照表

| 时段索引 | 早盘时间 | 午盘时间 |
|----------|----------|----------|
| 0 | 09:30 - 09:35 | 13:01 - 13:06 |
| 1 | 09:35 - 09:40 | 13:06 - 13:11 |
| 2 | 09:40 - 09:45 | 13:11 - 13:16 |
| 3 | 09:45 - 09:50 | 13:16 - 13:21 |
| 4 | 09:50 - 09:55 | 13:21 - 13:26 |
| 5 | 09:55 - 10:00 | 13:26 - 13:31 |

---

## 二、执行流程

```mermaid
flowchart TD
    subgraph INIT[初始化]
        I1[加载基础数据]
        I2[加载 N 段 VWAP/TWAP 数据]
        I3[加载评分数据]
        I4[创建账户]
    end

    subgraph DAILY[逐日循环]
        D1[获取当日 N 段行情]
        D2[获取风控因子]
        D3[筛选股票池]
        
        subgraph SEG0[第0段交易]
            S0_1[开盘刷新账户]
            S0_2[生成策略信号]
            S0_3[执行交易]
            S0_4[记录可卖出金额]
        end
        
        subgraph SEGi[第1~N-1段交易]
            Si_1[更新账户总资产]
            Si_2[计算涨跌幅 ret]
            Si_3[动态调整评分<br/>score += ret]
            Si_4[生成策略信号]
            Si_5[执行交易]
        end
        
        D1 --> D2 --> D3 --> SEG0
        SEG0 --> SEGi
        SEGi --> CALC[计算风格偏离]
        CALC --> NEXT{下一日期}
        NEXT -->|是| D1
    end

    subgraph OUTPUT[结果输出]
        O1[合并净值曲线]
        O2[绩效分析]
        O3[保存结果]
    end

    INIT --> DAILY --> OUTPUT
```

---

## 三、核心机制

### 3.1 连续评分调整

```python
for i in range(1, len(td_open_list)):
    # 计算上一时段收益率
    ret = td_open_list[i] / td_open_list[i - 1] - 1
    
    # 动态调整评分
    params['td_score'] = [score.add(ret, fill_value=0) for score in params['td_score']]
```

**调整逻辑：**
- 第 1 段评分 = 原始评分
- 第 2 段评分 = 原始评分 + 第 1 段收益率
- 第 3 段评分 = 第 2 段评分 + 第 2 段收益率
- ...
- 第 N 段评分 = 原始评分 + 累计收益率

### 3.2 换手率计算

```python
td_turnover = (
    buy_s[date + "0"] + sell_s[date + "0"] +   # 第0段
    buy_s[date + "1"] + sell_s[date + "1"] +   # 第1段
    buy_s[date + "2"] + sell_s[date + "2"] +   # 第2段
    buy_s[date + "3"] + sell_s[date + "3"] +   # 第3段
    buy_s[date + "4"] + sell_s[date + "4"] +   # 第4段
    buy_s[date + "5"] + sell_s[date + "5"]     # 第5段
) / act_s[date] / 6.0   # 除以时段数，取平均值
```

**说明：** 由于每日有 6 段交易，单日总换手率可能超过 100%。除以 6 得到平均单段换手率，便于与单段回测对比。

### 3.3 交易标识

```python
record_trade(..., flag=str(i))  # flag = "0", "1", "2", "3", "4", "5"
```

| 时段 | flag 值 |
|------|---------|
| 第 0 段 | `"0"` |
| 第 1 段 | `"1"` |
| 第 2 段 | `"2"` |
| 第 3 段 | `"3"` |
| 第 4 段 | `"4"` |
| 第 5 段 | `"5"` |

---

## 四、数据流图

```mermaid
flowchart LR
    subgraph INPUT[输入数据]
        VWAP0["VWAP_0_5.fea"]
        VWAP1["VWAP_5_10.fea"]
        VWAP2["VWAP_10_15.fea"]
        VWAP3["VWAP_15_20.fea"]
        VWAP4["VWAP_20_25.fea"]
        VWAP5["VWAP_25_30.fea"]
    end

    subgraph FUNC[get_daily_price_continuous_general]
        OUT[("td_open_list[0..5]")]
    end

    subgraph LOOP[逐段循环]
        S0["段0: 原始评分"]
        S1["段1: 评分 + ret0"]
        S2["段2: 评分 + ret0+ret1"]
        S3["段3: 评分 + 累计收益"]
        S4["段4: 评分 + 累计收益"]
        S5["段5: 评分 + 累计收益"]
    end

    VWAP0 --> FUNC
    VWAP1 --> FUNC
    VWAP2 --> FUNC
    VWAP3 --> FUNC
    VWAP4 --> FUNC
    VWAP5 --> FUNC
    
    FUNC --> OUT
    
    OUT --> S0
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
```

---

## 五、使用示例

### 5.1 早盘6段连续交易

```python
import src.config as config

# 配置模式
config.AFTERNOON_START = False      # 使用早盘时段
config.CONTINUOUS_GENERAL_MODE = True  # 启用通用连续模式
config.TWAP_MODE = False            # 使用 VWAP
config.STRATEGY = "solve"           # 使用优化策略
config.PLOT = True                  # 输出图表

# 运行回测
from src.backtest_continuous_general import run_backtest_continuous_general
run_backtest_continuous_general()
```

### 5.2 午盘6段连续交易

```python
config.AFTERNOON_START = True       # 使用午盘时段
config.CONTINUOUS_GENERAL_MODE = True
run_backtest_continuous_general()
```

### 5.3 自定义时段数量

```python
# 修改 intervals_morning 以改变时段数
intervals_morning = [
    (0, 3), (3, 6), (6, 9), (9, 12), (12, 15),  # 5段，每段3分钟
    (15, 18), (18, 21), (21, 24), (24, 27), (27, 30)   # 10段
]
```

---

## 六、与其他回测函数对比

| 函数 | 时段数 | 评分调整方式 | 适用场景 |
|------|--------|--------------|----------|
| `run_backtest` | 1 | 无 | 低频策略 |
| `run_backtest_apm` | 2（上/午盘） | 独立评分文件 | 中频策略 |
| `run_backtest_continuous` | 2（连续） | 动态调整 | 日内策略 |
| `run_backtest_continuous_general` | N（可配置） | 连续动态调整 | 高频策略 |

---

## 七、输出文件

### 文件名格式

| 模式 | 策略 | 文件名 |
|------|------|--------|
| 早盘 | solve | `{STRATEGY_NAME}_trade_support{TRADE_SUPPORT}_continuous_hold_df.csv` |
| 早盘 | topn | `{STRATEGY_NAME}_topn_continuous_hold_df.csv` |
| 午盘 | solve | `{STRATEGY_NAME}_afternoon_trade_support{TRADE_SUPPORT}_continuous_hold_df.csv` |
| 午盘 | topn | `{STRATEGY_NAME}_afternoon_topn_continuous_hold_df.csv` |

**标识说明：**
- `continuous`：表示连续多段交易模式
- `afternoon`：表示午盘模式

---

## 八、注意事项

### 8.1 数据要求

- 必须有每个时段的独立 VWAP/TWAP 文件
- 文件命名格式：`vwap_{start}_{end}.fea` 或 `twap_{start}_{end}.fea`
- 所有时段文件必须包含相同的日期索引

### 8.2 计算成本

- 每日执行 N 次优化（N = 时段数）
- N=6 时，计算量约为单段回测的 6 倍
- 建议使用高性能求解器（如 Gurobi）

### 8.3 过拟合风险

- 高频交易容易过拟合
- 建议使用较长的回测周期验证
- 考虑交易成本对高频策略的影响

### 8.4 换手率

- 多段交易会导致换手率累加
- 实际单日总换手率可能超过 100%
- 需要相应调整风控参数

---

## 九、扩展指南

### 9.1 修改时段数量

```python
# 修改为 10 段，每段 3 分钟
intervals_morning = [(i, i+3) for i in range(0, 30, 3)]  # 0,3,6,...,27
# 结果: [(0,3), (3,6), (6,9), (9,12), (12,15), (15,18), (18,21), (21,24), (24,27), (27,30)]
```

### 9.2 修改时段长度

```python
# 修改为 2 段，每段 15 分钟
intervals_morning = [(0, 15), (15, 30)]
```

### 9.3 添加收盘时段

```python
# 添加收盘前时段
intervals_close = [(226, 231), (231, 236), (236, 240)]  # 14:46-15:00
```

### 9.4 动态换手率计算

```python
# 自动适应时段数量
n_segments = len(td_open_list)
total_turnover = sum(buy_s[date + str(i)] + sell_s[date + str(i)] 
                      for i in range(n_segments))
td_turnover = total_turnover / act_s[date] / n_segments
```