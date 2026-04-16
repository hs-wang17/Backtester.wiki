# 回测绩效分析函数 (`analyse`)

## 概述

`analyse` 函数是一个专业的回测绩效分析工具，用于评估量化交易策略的表现。它计算策略的绝对收益指标、相对基准的超额收益指标，并提供逐年分析功能。

## 函数签名

```python
def analyse(net_value):
    """
    Backtest Performance Analyzer
    ------------------------------------------------
    输入：
        net_value: DataFrame 必须包含 'strategy' 和 'zs'
    输出：
        info: pd.Series                     - 策略指标
        net_value_df: pd.DataFrame          - 策略与基准净值
        relative_net_value: pd.Series       - 超额净值曲线
    """
```

## 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| `net_value` | pd.DataFrame | 必须包含两列：`'strategy'`（策略净值）和 `'zs'`（基准净值） |

## 返回值说明

| 返回值 | 类型 | 说明 |
|--------|------|------|
| `info` | pd.Series | 包含所有绩效指标的 Series 对象 |
| `net_value_df` | pd.DataFrame | 策略与基准的净值曲线（两列） |
| `relative_net_value` | pd.Series | 超额净值曲线（相对基准的累计收益） |

---

## 计算指标详解

### 一、绝对指标（策略自身表现）

这些指标仅基于策略本身的收益序列计算，不涉及基准比较。

| 指标 | 计算公式 | 说明 |
|------|----------|------|
| **年化收益** | `日均收益率 × 250` | 将日收益率年化，假设一年 250 个交易日 |
| **年化波动** | `日收益率标准差 × √250` | 衡量策略收益的波动风险 |
| **夏普比率** | `年化收益 / 年化波动` | 风险调整后收益，越高越好 |
| **累计收益** | `日收益率累加和` | 策略的总收益（对数收益） |
| **最大回撤** | `累计收益峰值 - 当前值` 的最大值 | 历史上从高点到低点的最大亏损幅度 |
| **平均回撤** | 所有正回撤的平均值 | 平均的回撤幅度 |
| **胜率(天)** | 日收益率 > 0 的天数占比 | 赚钱交易日的比例 |

### 二、相对指标（超额收益表现）

这些指标计算策略相对于基准（如沪深 300）的超额收益。

| 指标 | 计算公式 | 说明 |
|------|----------|------|
| **超额年化收益** | `超额日均收益率 × 250` | 策略超越基准的年化收益 |
| **超额年化波动** | `超额日收益率标准差 × √250` | 超额收益的波动性 |
| **信息比率** | `超额年化收益 / 超额年化波动` | 衡量主动管理能力，类似夏普比率 |
| **超额累计收益** | `超额日收益率累加和` | 累计超越基准的收益 |
| **超额最大回撤** | 超额累计收益的峰值回撤 | 超额收益曲线的最大回撤 |
| **超额平均回撤** | 所有正超额回撤的平均值 | 平均的超额收益回撤幅度 |
| **超额胜率(天)** | 超额日收益率 > 0 的天数占比 | 跑赢基准的交易日的比例 |

### 三、逐年指标（分年度分析）

这些指标按年份分别计算，用于分析策略在不同市场环境下的表现稳定性。

| 指标 | 说明 |
|------|------|
| **逐年超额年化收益** | 每年超额收益的年化值（字典格式，key 为年份） |
| **逐年超额年化波动** | 每年超额收益的年化波动率 |
| **逐年超额最大回撤** | 每年超额收益曲线的最大回撤 |
| **逐年信息比率** | 每年的信息比率 |

---

## 核心代码解析

### 1. 绝对指标计算

```python
abs_ret = net_value["strategy"].pct_change().dropna()
abs_mean_ret = abs_ret.mean() * 250
abs_std_ret = abs_ret.std() * np.sqrt(250)
abs_sharpe = abs_mean_ret / abs_std_ret if abs_std_ret > 0 else np.nan
```

**关键点：**
- 使用 `pct_change()` 计算日收益率
- 年化因子为 250（交易日天数）
- 夏普比率需要避免除零错误

### 2. 回撤计算

```python
abs_cum_ret = abs_ret.cumsum()
abs_dd = abs_cum_ret.cummax() - abs_cum_ret
abs_max_dd = abs_dd.max()
```

**回撤定义：**
- 累计收益的当前最高点减去当前值
- 最大回撤是回撤序列的最大值

### 3. 异常数据剔除

```python
if config.REMOVE_ABNORMAL:
    rel_ret.loc["20240130":"20240219"] = 0.0
    rel_dd.loc["20240130":"20240219"] = 0.0
```

**功能：** 根据配置文件中的 `REMOVE_ABNORMAL` 设置，剔除特定时间段（如 2024 年 1 月 30 日至 2 月 19 日）的异常数据，将这些日期的超额收益和回撤设为 0。

### 4. 逐年分析

```python
df.index = pd.to_datetime(df.index.astype(str), format="%Y%m%d")
for year, y_ret in df["excess"].groupby(df.index.year):
    mean_y = y_ret.mean() * 250
    std_y = y_ret.std() * np.sqrt(250)
    ex_max_dd[year] = (y_ret.cumsum().cummax() - y_ret.cumsum()).max()
    ir[year] = mean_y / std_y if std_y > 0 else np.nan
```

**关键步骤：**
1. 将日期索引转换为 datetime 类型
2. 按年份分组
3. 对每年独立计算各项指标

---

## 输出示例

### `info` Series 示例

```python
info = pd.Series({
    "年化收益": 0.152,           # 15.2%
    "年化波动": 0.185,           # 18.5%
    "夏普比率": 0.821,           # 0.82
    "累计收益": 0.342,           # 34.2%
    "最大回撤": -0.125,          # -12.5%
    "平均回撤": -0.032,          # -3.2%
    "胜率(天)": 0.538,           # 53.8%
    "超额年化收益": 0.052,        # 5.2%
    "超额年化波动": 0.098,        # 9.8%
    "信息比率": 0.531,           # 0.53
    "超额累计收益": 0.118,        # 11.8%
    "超额最大回撤": -0.045,       # -4.5%
    "超额平均回撤": -0.012,       # -1.2%
    "超额胜率(天)": 0.512,        # 51.2%
    "逐年超额年化收益": {2023: 0.08, 2024: 0.03},
    "逐年超额年化波动": {2023: 0.12, 2024: 0.09},
    "逐年超额最大回撤": {2023: -0.05, 2024: -0.04},
    "逐年信息比率": {2023: 0.67, 2024: 0.33},
})
```

### `net_value_df` DataFrame 示例

| index | strategy | zs |
|-------|----------|-----|
| 20230101 | 1.000 | 1.000 |
| 20230102 | 1.015 | 1.008 |
| 20230103 | 1.032 | 1.012 |
| ... | ... | ... |

### `relative_net_value` Series 示例

超额净值曲线，起始值为 1，表示相对于基准的累计超额收益：

```python
relative_net_value = 1 + rel_cum_ret
# 例如：1.000 → 1.015 → 1.032 → ...
```

---

## 使用示例

### 基本用法

```python
import pandas as pd
from src.analysis import analyse

# 准备净值数据
net_value_df = pd.DataFrame({
    "strategy": [1.000, 1.015, 1.032, 1.028, 1.045],
    "zs": [1.000, 1.008, 1.012, 1.020, 1.018]
}, index=["20230101", "20230102", "20230103", "20230104", "20230105"])

# 执行分析
info, net_value, relative_net_value = analyse(net_value_df)

# 查看各项指标
print(info)
print(info["年化收益"])
print(info["逐年信息比率"])

# 绘制净值曲线
import matplotlib.pyplot as plt

plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
net_value.plot()
plt.title("策略 vs 基准净值曲线")
plt.legend(["策略", "基准"])

plt.subplot(1, 2, 2)
relative_net_value.plot()
plt.title("超额净值曲线")
plt.tight_layout()
plt.show()
```

### 配合回测使用

```python
# 假设您已经完成了回测，获得了每日净值
backtest_results = {
    "strategy": strategy_daily_net,
    "zs": benchmark_daily_net
}
net_value_df = pd.DataFrame(backtest_results)

# 绩效分析
info, net_value, relative_net_value = analyse(net_value_df)

# 输出到文件
info.to_csv("performance_metrics.csv")
net_value.to_csv("net_values.csv")
relative_net_value.to_csv("excess_net_value.csv")
```

---

## 注意事项

### 1. 数据格式要求

- **索引**：日期索引，格式必须能被 `pd.to_datetime()` 解析（如 `20230101`）
- **列名**：必须包含 `'strategy'` 和 `'zs'` 两列
- **数据**：净值为价格序列（如从 1 开始），不能包含缺失值

### 2. 年化假设

- 函数假设一年有 **250 个交易日**
- 如果您的数据包含不同的交易日数，需要相应调整

### 3. 对数收益 vs 算术收益

- 当前实现使用的是**对数收益**（`pct_change()` 然后 `cumsum()`）
- 对于长期回测，对数收益更准确；对于短期，差异很小

### 4. 异常数据处理

- 需要在 `src/config.py` 中定义 `REMOVE_ABNORMAL` 变量
- 异常时间段（`20240130` 到 `20240219`）可以根据实际需求修改

### 5. 性能考虑

- 对于超长时间序列（如 10 年以上），计算所有指标的开销很小
- 逐年分析使用 `groupby` 实现，效率较高

---

## 指标解读指南

### 夏普比率（Sharpe Ratio）
- **> 1**：优秀
- **0.5 - 1**：良好
- **< 0.5**：一般
- **< 0**：策略不如无风险收益

### 最大回撤（Max Drawdown）
- **< 10%**：低风险
- **10% - 20%**：中等风险
- **20% - 30%**：高风险
- **> 30%**：极高风险

### 信息比率（Information Ratio）
- **> 0.5**：有明显的选股/择时能力
- **0.2 - 0.5**：有一定的超额收益能力
- **< 0.2**：超额收益不稳定

### 胜率（Win Rate）
- **> 55%**：优秀
- **50% - 55%**：良好
- **< 50%**：需要结合盈亏比综合评估

---

## 扩展建议

如需添加更多指标，可以考虑：

1. **Calmar 比率**：年化收益 / 最大回撤
2. **Sortino 比率**：只考虑下行波动的风险调整收益
3. **盈亏比**：平均盈利 / 平均亏损
4. **Beta 系数**：策略相对于基准的系统性风险
5. **Alpha 值**：超越基准的超额收益（经过风险调整）
6. **换手率**：策略的交易频率指标

示例代码添加 Calmar 比率：

```python
calmar_ratio = abs_mean_ret / abs(abs_max_dd) if abs_max_dd != 0 else np.nan
info["Calmar比率"] = calmar_ratio
```
```