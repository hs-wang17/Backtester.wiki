# 回测主函数 (`run_backtest`)

## 概述

`run_backtest` 是整个回测系统的核心入口函数，负责协调数据加载、策略执行、交易模拟和绩效分析等全部流程。该函数实现了完整的量化交易回测框架，支持多种策略类型、风控参数和输出模式。

## 函数签名

```python
def run_backtest():
    """
    Run backtest on the given dataset.

    Returns
    -------
    A dictionary containing the backtesting result (when PLOT=False).
    """
```

## 依赖模块

| 模块 | 用途 |
|------|------|
| `src.config` | 配置文件（参数、路径、开关） |
| `src.account` | 账户管理（`account` 类） |
| `src.analysis` | 绩效分析（`analyse` 函数） |
| `src.plot` | 可视化（`plot` 函数） |
| `src.strategy` | 策略逻辑（`solve_strategy`, `topn_strategy`, `record_trade`） |
| `src.utils` | 工具函数（数据获取） |

---

## 执行流程

```mermaid
flowchart TD
    subgraph A[1. 数据加载阶段]
        A1[加载涨停价/跌停价/昨收/复权因子/收盘价]
        A2[加载 VWAP/TWAP 成交价]
        A3[加载多因子评分数据]
        A4[加载行业/市值/风格因子数据]
    end

    subgraph B[2. 初始化阶段]
        B1[创建账户对象]
        B2[初始化交易记录字典]
        B3[对齐公共日期和股票池]
    end

    subgraph C[3. 逐日循环阶段]
        C1[获取当日行情数据]
        C2[获取风控因子数据]
        C3[筛选可交易股票池]
        C4[执行策略信号生成]
        C5[执行交易并更新账户]
        C6[计算持仓风格偏离]
        C7{还有交易日？}
    end

    subgraph D[4. 结果汇总阶段]
        D1[合并每日账户净值]
        D2[计算绩效指标]
        D3{PLOT模式？}
        D4[输出图表和CSV]
        D5[输出JSON文件]
    end

    A --> B --> C
    C --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
    C7 -->|是| C1
    C7 -->|否| D
    D --> D1 --> D2 --> D3
    D3 -->|True| D4
    D3 -->|False| D5
```

### 逐日循环详细流程

```mermaid
flowchart LR
    subgraph 每日交易循环
        direction TB
        S1[开盘刷新账户<br/>refresh_open]
        S2[获取策略信号<br/>solve_strategy/topn_strategy]
        S3[执行卖出<br/>sell_stk]
        S4[执行买入<br/>buy_stk]
        S5[记录持仓和交易<br/>record_trade]
        S6[计算风格偏离<br/>行业/市值/风格]
        
        S1 --> S2 --> S3 --> S4 --> S5 --> S6
    end
```

### 策略信号生成流程

```mermaid
flowchart TD
    subgraph 策略输入
        P1[股票评分 td_score]
        P2[持仓上限 stk_perm]
        P3[行业暴露 td_citic]
        P4[市值暴露 td_cmvg]
        P5[风格暴露 style_fac]
        P6[基准权重 zz_*]
    end

    subgraph 策略处理
        subgraph solve策略
            SOLVE1[构建优化目标函数]
            SOLVE2[设置约束条件<br/>行业/市值/风格偏离]
            SOLVE3[求解器优化]
            SOLVE4[输出买卖信号]
        end
        
        subgraph topn策略
            TOPN1[按评分排序]
            TOPN2[选取Top N股票]
            TOPN3[等权或市值加权]
            TOPN4[输出买卖信号]
        end
    end

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
    
    P1 --> 策略处理
    
    策略处理 --> SOLVE1 --> SOLVE2 --> SOLVE3 --> SOLVE4
    策略处理 --> TOPN1 --> TOPN2 --> TOPN3 --> TOPN4
```

### 数据流图

```mermaid
flowchart LR
    subgraph 数据源
        D1[(日频数据<br/>stk_*.feather)]
        D2[(成交价数据<br/>vwap/twap.fea)]
        D3[(评分数据<br/>scores.csv)]
        D4[(因子数据<br/>support5/7/barra)]
    end

    subgraph 数据处理
        PROC1[get_daily_price]
        PROC2[get_daily_support*]
        PROC3[股票池筛选]
    end

    subgraph 回测引擎
        ENG1[account 账户]
        ENG2[strategy 策略]
        ENG3[record_trade 交易执行]
    end

    subgraph 输出
        OUT1[(净值曲线)]
        OUT2[(绩效指标)]
        OUT3[(持仓明细)]
        OUT4[(风格偏离)]
    end

    D1 --> PROC1
    D2 --> PROC1
    D3 --> PROC1
    D4 --> PROC2
    
    PROC1 --> ENG1
    PROC2 --> ENG2
    PROC3 --> ENG2
    
    ENG1 --> ENG3
    ENG2 --> ENG3
    
    ENG3 --> OUT1
    ENG3 --> OUT2
    ENG3 --> OUT3
    ENG3 --> OUT4
```

### 配置参数决策树

```mermaid
flowchart TD
    CONFIG[配置文件 config.py]
    
    CONFIG --> Q1{TRADE_SUPPORT?}
    Q1 -->|5| F5[5因子模型<br/>行业+市值+3风格]
    Q1 -->|7| F7[7因子模型<br/>行业+市值+5风格]
    Q1 -->|other| FB[Barra多因子模型]
    
    CONFIG --> Q2{STRATEGY?}
    Q2 -->|solve| S1[优化求解策略<br/>组合权重优化]
    Q2 -->|topn| S2[TopN策略<br/>等权买入Top股票]
    
    CONFIG --> Q3{AFTERNOON_START?}
    Q3 -->|True| T1[午盘交易模式]
    Q3 -->|False| T2[全天交易模式]
    
    CONFIG --> Q4{TWAP_MODE?}
    Q4 -->|True| W1[TWAP成交价<br/>时间加权平均]
    Q4 -->|False| W2[VWAP成交价<br/>成交量加权平均]
    
    CONFIG --> Q5{PLOT?}
    Q5 -->|True| P1[绘图模式<br/>输出CSV和图表]
    Q5 -->|False| P2[优化模式<br/>输出JSON]
    
    F5 --> 策略执行
    F7 --> 策略执行
    FB --> 策略执行
    
    S1 --> 策略执行
    S2 --> 策略执行
    
    T1 --> 策略执行
    T2 --> 策略执行
    
    W1 --> 策略执行
    W2 --> 策略执行
    
    P1 --> 结果输出
    P2 --> 结果输出
```

### 账户状态更新流程

```mermaid
stateDiagram-v2
    [*] --> 初始化: 创建账户
    初始化 --> 开盘前: refresh_open
    开盘前 --> 交易中: 获取信号
    
    交易中 --> 卖出执行: sell_stk
    卖出执行 --> 买入执行: buy_stk
    买入执行 --> 交易中: 更新持仓
    
    交易中 --> 收盘结算: close_today
    收盘结算 --> 开盘前: 下一交易日
    收盘结算 --> [*]: 回测结束

    state 卖出执行 {
        [*] --> 检查可卖数量
        检查可卖数量 --> 计算交易费用
        计算交易费用 --> 更新现金
        更新现金 --> 减少持仓
        减少持仓 --> [*]
    }

    state 买入执行 {
        [*] --> 检查资金充足
        检查资金充足 --> 检查涨停限制
        检查涨停限制 --> 减少现金
        减少现金 --> 增加持仓
        增加持仓 --> [*]
    }
```

---

## 一、数据加载阶段

### 1.1 基础行情数据

```python
high_limit = load_daily_data("stk_ztprice").replace(0, np.nan).ffill()      # 涨停价
low_limit = load_daily_data("stk_dtprice").replace(0, np.nan).ffill()       # 跌停价
pre_close = load_daily_data("stk_preclose").replace(0, np.nan).ffill()      # 昨收价
adj_factor = load_daily_data("stk_adjfactor").replace(0, np.nan).ffill()    # 复权因子
close = load_daily_data("stk_close").replace(0, np.nan).ffill()             # 收盘价
last_zt_df = (close == high_limit).shift(1).fillna(0).astype(int)           # 昨日涨停标记
```

**关键处理：**
- `replace(0, np.nan).ffill()`：将 0 值替换为 NaN 并向前填充，处理停牌数据
- `last_zt_df`：识别昨日涨停股票（今日不可买入）

### 1.2 价格限制计算

```python
upper_price = pre_close + 0.9 * (high_limit - pre_close)    # 买入上限价（涨停价的 90%）
lower_price = pre_close + 0.9 * (low_limit - pre_close)     # 卖出下限价（跌停价的 110%）
```

**设计逻辑：** 避免在涨跌停板附近交易，降低冲击成本和无法成交的风险。

### 1.3 成交价数据

```python
if config.AFTERNOON_START:
    if not config.TWAP_MODE:
        vwap_df = pd.read_feather(os.path.join(config.DATA_PATH, "vwap_noon.fea"))   # 午盘 VWAP
    else:
        vwap_df = pd.read_feather(os.path.join(config.DATA_PATH, "twap_noon.fea"))  # 午盘 TWAP
else:
    if not config.TWAP_MODE:
        vwap_df = pd.read_feather(os.path.join(config.DATA_PATH, "vwap.fea"))        # 全日 VWAP
    else:
        vwap_df = pd.read_feather(os.path.join(config.DATA_PATH, "twap.fea"))       # 全日 TWAP
```

**成交价模式：**
- **VWAP**（成交量加权平均价）：适合大资金交易
- **TWAP**（时间加权平均价）：适合均匀拆单
- **午盘模式**：仅使用下午时段数据

### 1.4 多因子评分数据

```python
scores, index_sets, col_sets = [], [], []
for path in config.SCORES_PATH:
    scores_single = pd.read_csv(path, index_col=0).T.sort_index()
    if not (config.AFTERNOON_START or config.CALL_START):
        scores_single = scores_single.shift(1)  # 避免未来数据
    scores_single.columns = scores_single.columns.astype(str).str.zfill(6)
    # 仅保留主板和创业板（代码以 0/3/6 开头）
    scores_single = scores_single[scores_single.columns[scores_single.columns.str[0].isin(["0", "3", "6"])]]
    scores.append(scores_single)
```

**关键设计：**
- 多个评分文件可同时加载（如多模型集成）
- 默认 `shift(1)` 避免使用当日信息（防止未来函数）
- 自动对齐公共日期和公共股票池

### 1.5 风控因子数据

```python
if config.TRADE_SUPPORT == 5:
    # 5因子模型：中信行业 + 市值 + 3风格
    td_citic, td_cmvg, td_mem, zz_citic, zz_cmvg, style_fac, zz_style, sub_code_list = get_daily_support5(str(date))
elif config.TRADE_SUPPORT == 7:
    # 7因子模型：中信行业 + 市值 + 5风格
    td_citic, td_cmvg, td_mem, zz_citic, zz_cmvg, style_fac, zz_style, sub_code_list = get_daily_support7(str(date))
else:
    # Barra 多因子模型
    td_citic, td_cmvg, td_mem, zz_citic, zz_cmvg, style_fac, zz_style, sub_code_list = get_daily_support_barra(str(date))
```

**因子说明：**
| 变量 | 含义 |
|------|------|
| `td_citic` | 个股中信行业暴露 |
| `td_cmvg` | 个股市值暴露 |
| `style_fac` | 个股风格因子暴露 |
| `zz_citic` | 基准行业权重 |
| `zz_cmvg` | 基准市值权重 |
| `zz_style` | 基准风格权重 |
| `sub_code_list` | 可交易股票池（剔除 ST/新股等） |

---

## 二、初始化阶段

### 2.1 日期和股票池对齐

```python
common_dates = sorted(set.intersection(*index_sets) & set(vwap_df.index.astype(str)))
common_cols = sorted(set.intersection(*col_sets))
scores = [df.loc[common_dates, common_cols] for df in scores]
date_list = common_dates[config.START_DATE_SHIFT:]  # 跳过初始日期
```

**对齐逻辑：**
- 所有数据源必须有相同的日期索引
- 所有评分模型必须有相同的股票池
- 支持跳过前 N 天（`START_DATE_SHIFT`）

### 2.2 账户初始化

```python
s = account(config.INITIAL_MONEY)
s.cal_total()

act_s = {}      # 每日总资产
cash_s = {}     # 每日现金
buy_s = {}      # 每日买入金额
sell_s = {}     # 每日卖出金额
hold_df_dict = {}   # 每日持仓明细
trade_df_dict = {}  # 每日交易记录
hold_style_dict = {}    # 每日风格偏离
```

---

## 三、逐日循环阶段

### 3.1 获取当日行情

```python
td_open, td_close, td_preclose, td_adj, td_score, td_upper, td_lower, last_zt = get_daily_price(
    str(date), vwap_df, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df
)
```

**返回值说明：**
| 变量 | 说明 |
|------|------|
| `td_open` | 当日开盘价（实际成交价） |
| `td_close` | 当日收盘价 |
| `td_preclose` | 昨日收盘价 |
| `td_adj` | 当日复权因子 |
| `td_score` | 当日综合评分 |
| `td_upper` | 当日涨停价 |
| `td_lower` | 当日跌停价 |
| `last_zt` | 昨日涨停标记 |

### 3.2 股票池筛选

```python
# 有完整数据的可交易股票
code_list_all = pd.concat([td_upper, td_lower, td_close, td_open], axis=1).dropna(how="any").index.tolist()

# 剔除新股、ST股、北交所股票（代码以4/8开头）
code_list = [x for x in code_list_all if (x in sub_code_list) and (x[0] not in ["4", "8"])]

# 剔除昨日涨停股票（T+1 限制）
zt_codes = last_zt[last_zt == 1].index.tolist()
code_list_zt = [x for x in code_list if x not in zt_codes]
```

### 3.3 持仓上限计算

```python
stk_perm = (td_mem + td_mem.max()) * (config.STK_HOLD_LIMIT / (2 * td_mem.max()))
```

**设计逻辑：** 根据股票在基准中的权重动态调整单只股票的持仓上限，权重越高的股票允许持仓越多。

### 3.4 开盘刷新

```python
act = s.refresh_open(td_upper, td_lower, td_preclose.to_dict(), td_adj)
```

- 更新持仓股票的涨停/跌停价
- 处理复权（除权除息）
- 重置可卖出数量（T+1 制度）

### 3.5 策略信号生成

```python
if config.STRATEGY == "solve":
    to_buy_s, to_sell_s = solve_strategy(s, act, **params)
elif config.STRATEGY == "topn":
    to_buy_s, to_sell_s = topn_strategy(s, act, **params)
```

**策略说明：**
- **solve 策略**：基于优化求解器的组合构建
- **topn 策略**：选取评分最高的 N 只股票

**params 参数：**
```python
params = {
    'code_list': code_list,           # 可交易股票
    'code_list_zt': code_list_zt,     # 非涨停股票
    'td_score': td_score,             # 股票评分
    'td_mem': td_mem,                 # 基准成分股标记
    'stk_perm': stk_perm,             # 持仓上限
    'td_citic': td_citic,             # 行业暴露
    'zz_citic': zz_citic,             # 基准行业权重
    'td_cmvg': td_cmvg,               # 市值暴露
    'zz_cmvg': zz_cmvg,               # 基准市值权重
    'style_fac': style_fac,           # 风格暴露
    'zz_style': zz_style,             # 基准风格权重
    'td_preclose': td_preclose,       # 昨日收盘价
}
```

### 3.6 执行交易

```python
hold_df, _ = record_trade(
    s, td_open, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, sell_s, 
    hold_df_dict, trade_df_dict, "", td_close
)
```

`record_trade` 函数负责：
- 按信号执行买卖
- 更新账户现金和持仓
- 记录每日持仓和交易

### 3.7 持仓风格监控

```python
hold_weight = hold_df["amt"] / hold_df["amt"].sum()

# 行业偏离 = 持仓行业暴露 - 基准行业暴露
td_citic_diff = td_citic.reindex(hold_weight.index).fillna(0).T.dot(hold_weight) - zz_citic

# 市值偏离 = 持仓市值暴露 - 基准市值暴露
td_cmvg_diff = td_cmvg.reindex(hold_weight.index).fillna(0).T.dot(hold_weight) - zz_cmvg

# 风格偏离 = 持仓风格暴露 - 基准风格暴露
td_style_diff = style_fac.reindex(hold_weight.index).fillna(0).T.dot(hold_weight) - zz_style

# 各指数成分股持仓占比
td_mem_hs300_hold = hold_weight.reindex(mem_hs300[mem_hs300 > 0].index).fillna(0).sum()
td_mem_zz500_hold = hold_weight.reindex(mem_zz500[mem_zz500 > 0].index).fillna(0).sum()
# ...

# 换手率
td_turnover = (buy_s[date] + sell_s[date]) / act_s[date] * 0.5

# 持仓加权平均排名
amt_weighted_rank = hold_weight_aligned @ td_score.rank(ascending=False)
```

---

## 四、结果汇总阶段

### 4.1 构建净值曲线

```python
total_s = pd.concat(
    [pd.Series(act_s), pd.Series(cash_s)],
    axis=1,
    keys=["total_act", "cash"],
)
nv = pd.concat([zs_day.reindex(total_s.index), total_s["total_act"]], axis=1, keys=["zs", "strategy"])
nv = nv / nv.iloc[0]  # 归一化到 1
```

### 4.2 绩效分析

```python
info, nv, rel_nv = analyse(nv)
```

详见 `analyse` 函数文档。

### 4.3 输出模式

#### 模式一：绘图模式 (`PLOT=True`)

```python
# 保存持仓数据
all_hold_df.to_csv(f"{config.RESULT_PATH}/{config.STRATEGY_NAME}_{suffix}_hold_df.csv")

# 保存超额净值
rel_nv.to_csv(f"{config.RESULT_PATH}/{config.STRATEGY_NAME}_{suffix}_rel_nv.csv")

# 绘制图表
plot(nv, rel_nv, info, strategy=config.STRATEGY_NAME, scores_path=config.SCORES_PATH, hold_style=hold_style)
```

#### 模式二：参数优化模式 (`PLOT=False`)

```python
new_entry = {
    "parameters": {
        "CITIC_LIMIT": config.CITIC_LIMIT,
        "CMVG_LIMIT": config.CMVG_LIMIT,
        "STK_HOLD_LIMIT": config.STK_HOLD_LIMIT,
        "OTHER_LIMIT": config.OTHER_LIMIT,
        "STK_BUY_R": config.STK_BUY_R,
        "TURN_MAX": config.TURN_MAX,
        "MEM_HOLD": config.MEM_HOLD,
    },
    "backtest_info": [info.to_dict()],
}

# 追加到统一 JSON 文件
with open(json_path, "w") as f:
    json.dump(all_data, f, indent=4, ensure_ascii=False)
```

---

## 配置文件说明

### 核心配置参数

| 参数 | 说明 |
|------|------|
| `INITIAL_MONEY` | 初始资金 |
| `STK_HOLD_LIMIT` | 单只股票持仓上限（占资产比例） |
| `STK_BUY_R` | 买入比例系数 |
| `TURN_MAX` | 最大换手率限制 |
| `CITIC_LIMIT` | 行业偏离限制 |
| `CMVG_LIMIT` | 市值偏离限制 |
| `OTHER_LIMIT` | 风格偏离限制 |
| `STRATEGY` | 策略类型（`"solve"` / `"topn"`） |
| `TRADE_SUPPORT` | 风控因子维度（5 / 7 / barra） |
| `TWAP_MODE` | 成交价模式（TWAP / VWAP） |
| `AFTERNOON_START` | 午盘交易模式 |
| `PLOT` | 输出模式（绘图 / JSON） |

### 路径配置

| 变量 | 说明 |
|------|------|
| `DAILY_DATA_PATH` | 日频数据路径 |
| `DATA_PATH` | 成交价数据路径 |
| `SCORES_PATH` | 评分文件路径列表 |
| `RESULT_PATH` | 结果输出路径 |

---

## 使用示例

### 基本回测

```python
from src.backtest import run_backtest
import src.config as config

# 配置参数
config.INITIAL_MONEY = 1_000_000      # 100万初始资金
config.STRATEGY = "topn"              # 使用 TopN 策略
config.PLOT = True                    # 输出图表
config.TRADE_SUPPORT = 5              # 5因子风控模型

# 运行回测
run_backtest()
```

### 参数优化

```python
# 配置为优化模式
config.PLOT = False
config.PARA_NAME = "optimization_run_001"

# 循环不同参数组合
for hold_limit in [0.05, 0.10, 0.15]:
    config.STK_HOLD_LIMIT = hold_limit
    run_backtest()

# 结果保存在 para_optimizer_ef/scores/ 目录下
```

### 午盘交易模式

```python
# 使用午盘 VWAP 成交价
config.AFTERNOON_START = True
config.TWAP_MODE = False

# 使用午盘 TWAP 成交价
config.AFTERNOON_START = True
config.TWAP_MODE = True
```

---

## 输出文件说明

### 绘图模式输出

| 文件 | 内容 |
|------|------|
| `{strategy}_hold_df.csv` | 每日持仓明细 |
| `{strategy}_rel_nv.csv` | 超额净值曲线 |
| 图表 | 净值曲线、回撤曲线、风格偏离等 |

### 参数优化模式输出

```json
[
  {
    "parameters": {
      "CITIC_LIMIT": 0.02,
      "CMVG_LIMIT": 0.03,
      "STK_HOLD_LIMIT": 0.10,
      "OTHER_LIMIT": 0.02,
      "STK_BUY_R": 0.8,
      "TURN_MAX": 0.3,
      "MEM_HOLD": 0.5
    },
    "backtest_info": [
      {
        "年化收益": 0.152,
        "夏普比率": 0.821,
        "最大回撤": -0.125,
        ...
      }
    ]
  }
]
```

---

## 注意事项

### 1. 数据完整性
- 确保所有数据文件存在于配置的路径中
- 涨停价/跌停价数据中的 0 值会被自动填充

### 2. 未来函数防范
- 评分数据默认 `shift(1)`，避免使用当日信息
- 成交价使用 VWAP/TWAP，而非收盘价

### 3. T+1 制度
- 当日买入的股票次日才能卖出
- `last_zt_df` 标记昨日涨停股票（今日不可买入）

### 4. 涨停/跌停处理
- 买入上限：涨停价的 90%
- 卖出下限：跌停价的 110%
- 避免在涨跌停板附近交易

### 5. 性能优化
- 使用 `feather` 格式存储数据（读取速度快）
- `tqdm` 进度条显示回测进度
- 向量化操作优先于循环

---

## 扩展建议

### 添加新策略

1. 在 `src/strategy.py` 中实现新策略函数
2. 在 `run_backtest` 中添加分支：

```python
elif config.STRATEGY == "new_strategy":
    to_buy_s, to_sell_s = new_strategy(s, act, **params)
```

### 添加新风控因子

1. 在 `src/utils.py` 中实现 `get_daily_support_X` 函数
2. 在 `run_backtest` 中添加新的 `TRADE_SUPPORT` 分支

### 多进程回测

```python
from multiprocessing import Pool

def run_with_params(params):
    # 更新 config 并运行回测
    pass

with Pool(processes=4) as pool:
    results = pool.map(run_with_params, param_list)
```