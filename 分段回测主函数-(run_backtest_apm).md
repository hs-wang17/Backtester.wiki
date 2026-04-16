# 分段回测主函数 (`run_backtest_apm`)

## 概述

`run_backtest_apm` 是 `run_backtest` 的增强版本，实现了**上午/下午分段交易**机制。该函数支持一天内两次交易决策：上午开盘时基于早盘评分进行交易，午盘时段基于更新的评分进行二次调仓，更贴近实际量化交易场景。

## 与 `run_backtest` 的主要区别

| 特性 | `run_backtest` | `run_backtest_apm` |
|------|----------------|---------------------|
| 交易时段 | 单次（全天） | 两次（上午 + 午盘） |
| 评分数据 | 单一评分 | 上午评分 + 午盘评分 |
| 成交价 | 单一 VWAP/TWAP | 上午 VWAP + 午盘 VWAP |
| 风控参数 | 统一参数 | 上午/午盘可独立配置 |
| 策略函数 | `solve_strategy` | `solve_strategy` + `solve_strategy_noon` |
| 交易记录 | 单次记录 | 上下午分别记录（`"am"`/`"pm"` 后缀） |

## 函数签名

```python
def run_backtest_apm():
    """
    Run backtest with morning and afternoon trading sessions.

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
        A2[加载上午/午盘成交价]
        A3[加载上午/午盘评分数据]
        A4[加载风控因子数据]
    end

    subgraph B[日期对齐]
        B1[对齐公共日期和股票池]
    end

    subgraph C[逐日循环]
        C1[获取当日行情]
        C2[获取风控因子]
        C3[筛选股票池]
        
        subgraph C_AM[上午交易时段]
            C_AM1[开盘刷新账户]
            C_AM2[生成上午策略信号]
            C_AM3[执行上午交易<br/>成交价: td_open]
            C_AM4[记录可卖出金额]
        end
        
        subgraph C_PM[午盘交易时段]
            C_PM1[更新账户总资产]
            C_PM2[生成午盘策略信号<br/>使用午盘评分]
            C_PM3[执行午盘交易<br/>成交价: td_noon_open]
            C_PM4[计算风格偏离]
        end
        
        C1 --> C2 --> C3 --> C_AM
        C_AM --> C_PM
        C_PM --> C4{下一交易日}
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

### 1.1 基础行情数据

与 `run_backtest` 相同：

```python
high_limit = load_daily_data("stk_ztprice").replace(0, np.nan).ffill()
low_limit = load_daily_data("stk_dtprice").replace(0, np.nan).ffill()
pre_close = load_daily_data("stk_preclose").replace(0, np.nan).ffill()
adj_factor = load_daily_data("stk_adjfactor").replace(0, np.nan).ffill()
close = load_daily_data("stk_close").replace(0, np.nan).ffill()
last_zt_df = (close == high_limit).shift(1).fillna(False).astype(int)
```

### 1.2 分段成交价数据

```python
if not config.TWAP_MODE:
    vwap_am_df = pd.read_feather(os.path.join(config.DATA_PATH, "vwap.fea"))      # 上午 VWAP
    vwap_pm_df = pd.read_feather(os.path.join(config.DATA_PATH, "vwap_noon.fea")) # 午盘 VWAP
else:
    vwap_am_df = pd.read_feather(os.path.join(config.DATA_PATH, "twap.fea"))      # 上午 TWAP
    vwap_pm_df = pd.read_feather(os.path.join(config.DATA_PATH, "twap_noon.fea")) # 午盘 TWAP
```

**关键区别：** 上午和午盘使用独立的成交价数据源。

### 1.3 分段评分数据

```python
# 上午评分：使用昨日数据（shift(1) 避免未来函数）
scores_am = pd.read_csv(config.SCORES_PATH[0], index_col=0).T.sort_index().shift(1).dropna(how="all")

# 午盘评分：使用当日更新的数据（无 shift）
scores_pm = pd.read_csv(config.NOON_SCORES_PATH[0], index_col=0).T.sort_index().dropna(how="all")
```

**关键区别：**
| 时段 | 数据来源 | 是否 shift | 说明 |
|------|----------|------------|------|
| 上午 | `SCORES_PATH` | 是 | 使用昨日收盘后计算的评分 |
| 午盘 | `NOON_SCORES_PATH` | 否 | 使用午间休市时更新的评分 |

### 1.4 日期对齐

```python
common_dates = sorted(
    set.intersection(*index_sets) & 
    set(vwap_am_df.index.astype(str)) & 
    set(vwap_pm_df.index.astype(str))
)
```

要求上午成交价、午盘成交价、上午评分、午盘评分四者日期完全对齐。

---

## 二、逐日循环阶段

### 2.1 获取分段行情数据

```python
td_open, td_noon_open, td_close, td_preclose, td_adj, td_score, td_score_noon, td_upper, td_lower, last_zt = get_daily_price_apm(
    str(date), vwap_am_df, vwap_pm_df, close, pre_close, adj, scores_am, scores_pm, upper_price, lower_price, last_zt_df
)
```

**返回值说明：**

| 变量 | 说明 |
|------|------|
| `td_open` | 上午开盘成交价（用于上午交易） |
| `td_noon_open` | 午盘开盘成交价（用于午盘交易） |
| `td_close` | 收盘价 |
| `td_preclose` | 昨日收盘价 |
| `td_adj` | 复权因子 |
| `td_score` | 上午评分 |
| `td_score_noon` | 午盘评分 |
| `td_upper` | 涨停价 |
| `td_lower` | 跌停价 |
| `last_zt` | 昨日涨停标记 |

---

## 三、上午交易时段

### 3.1 开盘刷新

```python
act = s.refresh_open(td_upper, td_lower, td_preclose.to_dict(), td_adj)
```

### 3.2 参数准备

```python
params = {
    'code_list': code_list,
    'code_list_all': code_list_all,
    'zt_codes': zt_codes,
    'code_list_zt': code_list_zt,
    'td_score': td_score,           # 上午评分
    'td_mem': td_mem,
    'stk_perm': stk_perm,
    'td_citic': td_citic,
    'zz_citic': zz_citic,
    'td_cmvg': td_cmvg,
    'zz_cmvg': zz_cmvg,
    'style_fac': style_fac,
    'zz_style': zz_style,
    'td_preclose': td_preclose,
}
```

### 3.3 策略信号生成

```python
if config.STRATEGY == "solve":
    to_buy_s, to_sell_s = solve_strategy(s, act, **params)
elif config.STRATEGY == "topn":
    to_buy_s, to_sell_s = topn_strategy(s, act, **params)
```

### 3.4 执行上午交易

```python
hold_df, sellable_amt = record_trade(
    s, td_open, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, sell_s, 
    hold_df_dict, trade_df_dict, "am", None
)
```

**关键参数：**
- `td_open`：上午成交价
- `"am"`：标记为上午交易
- `sellable_amt`：返回午盘可用的可卖出金额

---

## 四、午盘交易时段

### 4.1 更新账户状态

```python
act = s.cal_total()
```

午盘交易前重新计算总资产（包含上午交易后的持仓市值变化）。

### 4.2 更新评分

```python
params['td_score'] = td_score_noon   # 替换为午盘评分
```

### 4.3 午盘策略信号

```python
if config.STRATEGY == "solve":
    to_buy_s, to_sell_s = solve_strategy_noon(s, act, sellable_amt, **params)
elif config.STRATEGY == "topn":
    to_buy_s, to_sell_s = topn_strategy(s, act, **params)
```

**午盘特有参数：**
- `solve_strategy_noon` 额外接收 `sellable_amt` 参数，用于限制午盘买入金额（只能使用上午卖出所得资金）

### 4.4 执行午盘交易

```python
hold_df, sellable_amt = record_trade(
    s, td_noon_open, to_buy_s, to_sell_s, date, act_s, cash_s, buy_s, sell_s, 
    hold_df_dict, trade_df_dict, "pm", td_close
)
```

**关键参数：**
- `td_noon_open`：午盘成交价
- `"pm"`：标记为午盘交易
- `td_close`：收盘价（用于计算持仓市值）

### 4.5 风格偏离计算

```python
td_turnover = (
    buy_s[date + "am"] + sell_s[date + "am"] +   # 上午交易额
    buy_s[date + "pm"] + sell_s[date + "pm"]     # 午盘交易额
) / act_s[date] * 0.5
```

**换手率计算：** 合并上下午的交易金额。

---

## 五、交易时段对比

```mermaid
flowchart LR
    subgraph 上午时段
        AM1[09:30 开盘]
        AM2[执行昨日信号]
        AM3[使用上午评分]
        AM4[成交价: VWAP_AM]
    end
    
    subgraph 午间休市
        N1[11:30 上午收盘]
        N2[更新评分数据]
        N3[重新计算信号]
    end
    
    subgraph 午盘时段
        PM1[13:00 午盘开盘]
        PM2[执行午盘信号]
        PM3[使用午盘评分]
        PM4[成交价: VWAP_PM]
    end
    
    AM1 --> AM2 --> AM3 --> AM4 --> N1
    N1 --> N2 --> N3 --> PM1
    PM1 --> PM2 --> PM3 --> PM4
```

---

## 六、交易记录管理

### 6.1 键名规则

```python
# 上午交易记录使用 "dateam" 键
buy_s[date + "am"]   # 例：20240101am
sell_s[date + "am"]

# 午盘交易记录使用 "datepm" 键
buy_s[date + "pm"]   # 例：20240101pm
sell_s[date + "pm"]
```

### 6.2 持仓记录

```python
hold_df_dict[date] = hold_df   # 每日最终持仓（午盘交易后）
```

### 6.3 交易日志

```python
trade_df_dict[date + "am"] = trade_df_am   # 上午交易明细
trade_df_dict[date + "pm"] = trade_df_pm   # 午盘交易明细
```

---

## 七、配置参数说明

### 新增/扩展参数

| 参数 | 说明 | 适用时段 |
|------|------|----------|
| `NOON_SCORES_PATH` | 午盘评分数据路径 | 午盘 |
| `TURN_MAX_NOON` | 午盘最大换手率限制 | 午盘 |
| `CITIC_LIMIT_NOON` | 午盘行业偏离限制 | 午盘 |
| `AFTERNOON_START` | 午盘交易模式开关 | 全局 |

### 配置文件示例

```python
# src/config.py

# 评分数据路径
SCORES_PATH = ["data/scores/morning_score.csv"]
NOON_SCORES_PATH = ["data/scores/noon_score.csv"]

# 风控参数
CITIC_LIMIT = 0.02        # 上午行业偏离限制
CITIC_LIMIT_NOON = 0.015  # 午盘行业偏离限制（更严格）

TURN_MAX = 0.30           # 上午最大换手率
TURN_MAX_NOON = 0.15      # 午盘最大换手率（更严格）

# 交易模式
AFTERNOON_START = True    # 启用午盘交易
```

---

## 八、午盘策略特殊逻辑

### `solve_strategy_noon` 的核心约束

```python
def solve_strategy_noon(s, act, sellable_amt, **params):
    """
    午盘策略：仅使用上午卖出所得资金进行买入
    
    约束条件：
    1. 午盘买入金额 ≤ 上午卖出所得金额（sellable_amt）
    2. 午盘换手率 ≤ TURN_MAX_NOON
    3. 午盘行业偏离 ≤ CITIC_LIMIT_NOON
    """
```

**设计理念：**
- 上午卖出获得的资金可以在午盘重新配置
- 避免频繁调仓导致的交易成本过高
- 保持组合的风险暴露在可控范围内

---

## 九、输出文件

### 绘图模式输出

| 策略类型 | 输出文件 |
|----------|----------|
| solve + 午盘 | `{STRATEGY_NAME}_afternoon_trade_support{TRADE_SUPPORT}_hold_df.csv` |
| topn + 午盘 | `{STRATEGY_NAME}_afternoon_topn_hold_df.csv` |
| solve + 全天 | `{STRATEGY_NAME}_trade_support{TRADE_SUPPORT}_hold_df.csv` |
| topn + 全天 | `{STRATEGY_NAME}_topn_hold_df.csv` |

### 参数优化模式输出

与 `run_backtest` 相同的 JSON 格式，但参数中包含午盘特有参数。

```json
{
  "parameters": {
    "CITIC_LIMIT": 0.02,
    "CITIC_LIMIT_NOON": 0.015,
    "CMVG_LIMIT": 0.03,
    "STK_HOLD_LIMIT": 0.10,
    "OTHER_LIMIT": 0.02,
    "STK_BUY_R": 0.8,
    "TURN_MAX": 0.30,
    "TURN_MAX_NOON": 0.15,
    "MEM_HOLD": 0.5
  },
  "backtest_info": [...]
}
```

---

## 十、使用示例

### 启用午盘交易

```python
import src.config as config

# 配置参数
config.AFTERNOON_START = True           # 启用午盘交易
config.STRATEGY = "solve"               # 使用优化策略
config.SCORES_PATH = ["data/morning_score.csv"]
config.NOON_SCORES_PATH = ["data/noon_score.csv"]

# 风控参数
config.CITIC_LIMIT = 0.02               # 上午行业偏离
config.CITIC_LIMIT_NOON = 0.01          # 午盘行业偏离（更严格）
config.TURN_MAX = 0.30                  # 上午最大换手率
config.TURN_MAX_NOON = 0.10             # 午盘最大换手率

# 运行回测
from src.backtest_apm import run_backtest_apm
run_backtest_apm()
```

### 对比分析

```python
# 对比有无午盘交易的表现
config.AFTERNOON_START = False
info_no_noon = run_backtest()

config.AFTERNOON_START = True
info_with_noon = run_backtest_apm()

print("无午盘交易年化收益:", info_no_noon["年化收益"])
print("有午盘交易年化收益:", info_with_noon["年化收益"])
```

---

## 十一、注意事项

### 1. 数据要求
- 必须有完整的上午和午盘成交价数据
- 必须有上午和午盘两套评分数据
- 两套数据的日期必须完全对齐

### 2. 未来函数防范
- 上午评分必须使用昨日数据（`shift(1)`）
- 午盘评分可以使用当日数据（午间更新）

### 3. 资金管理
- 午盘买入只能使用上午卖出所得资金
- 上午未使用的现金不能用于午盘买入

### 4. 交易成本
- 上下午分别计算交易费用
- 换手率合并计算，避免重复计数

### 5. 性能考虑
- 每日执行两次策略计算，耗时约为单次的两倍
- 建议使用 `tqdm` 监控回测进度

---

## 十二、扩展建议

### 添加更多交易时段

```python
# 可扩展为早盘、午盘、尾盘三段交易
SESSION_TIMES = ["morning", "noon", "afternoon"]
SCORES_PATHS = ["morning_score.csv", "noon_score.csv", "afternoon_score.csv"]
```

### 动态资金分配

```python
# 根据上午表现调整午盘仓位
morning_return = (act - morning_start_act) / morning_start_act
if morning_return > 0:
    noon_budget = sellable_amt * (1 + morning_return)
else:
    noon_budget = sellable_amt * 0.5
```

### 午盘风险控制

```python
# 如果上午波动过大，午盘暂停交易
if abs_std_ret > config.MAX_DAILY_VOL:
    skip_noon_trading = True
```