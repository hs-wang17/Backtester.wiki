# 因子评分分析报告脚本 (`factor_analysis.py`)

## 概述

该脚本用于对量化因子评分进行全面的绩效分析，生成包含因子分布、IC分析、分位数组合收益和分组收益柱状图的专业报告。脚本支持多周期并行计算，自动输出 PDF 格式的分析报告。

---

## 功能说明

| 分析模块 | 说明 |
|----------|------|
| **因子分布图** | 展示因子评分的均值、中位数、分位数、极值随时间变化 |
| **IC 分析** | 计算 IC 和 RankIC 的累计曲线、均值、标准差、IR、T 统计量 |
| **分位数组合收益** | 按因子评分分为 10 组，展示各组累计收益曲线 |
| **分组收益柱状图** | 展示各组的日均收益，直观反映因子单调性 |

---

## 一、配置参数

```python
parser = argparse.ArgumentParser(description="Factor score analysis report")
parser.add_argument("--scores_path", type=str, required=True, help="Path to score csv file")
args = parser.parse_args()

SCORE_FILE_PATH = args.scores_path          # 评分文件路径
SAVE_DIR = "/home/haris/results/scores_analysis"  # 输出目录
PERIODS = [1, 3, 5, 10, 20]                # 持有期（天）
EXRET = True                               # 是否使用超额收益
NUM_PROCESSES = min(len(PERIODS), os.cpu_count())  # 并行进程数
NEED_SHIFT = True                          # 因子是否需要滞后一天
FILE_PREFIX = os.path.splitext(os.path.basename(SCORE_FILE_PATH))[0]
```

### 参数说明

| 参数 | 说明 |
|------|------|
| `--scores_path` | 评分 CSV 文件路径（必需） |
| `PERIODS` | 持有期列表，计算未来 P 日的平均收益 |
| `EXRET` | True=超额收益（相对指数），False=绝对收益 |
| `NEED_SHIFT` | True=T日因子预测T+1日收益，False=T日因子预测T日收益 |
| `NUM_PROCESSES` | 并行进程数，最多等于持有期数量 |

---

## 二、数据读取与预处理

### 2.1 评分数据

```python
scores_raw = pd.read_csv(SCORE_FILE_PATH, index_col=0).T

if NEED_SHIFT:
    scores_raw = scores_raw.shift(1).dropna(how="all")  # 滞后一天
else:
    scores_raw = scores_raw.dropna(how="all")

# 日期格式统一为 YYYYMMDD
scores_raw.index = scores_raw.index.map(lambda x: str(x).replace("-", ""))

# 股票代码统一为 6 位字符串
scores_raw.columns = ["%06d" % (int(x)) for x in scores_raw.columns]
```

### 2.2 基础数据加载

```python
df_open = pd.read_feather("/home/haris/data/data_frames/stk_adjopen.feather")      # 复权开盘价
df_amount = pd.read_feather("/home/haris/data/data_frames/stk_amount.feather")    # 成交额
df_idx_open = pd.read_feather("/home/haris/data/data_frames/idx_open.feather")    # 指数开盘价

sig_ipo = pd.read_feather("/home/haris/data/data_frames/stk_ipodays.feather")     # 上市天数
sig_stop = pd.read_feather("/home/haris/data/data_frames/stk_is_stop_stock.feather")  # 停牌标记
sig_st = pd.read_feather("/home/haris/data/data_frames/stk_is_st_stock.feather")      # ST标记
```

---

## 三、有效样本筛选

```python
# 成交额 > 0 的标记
df_amount_sig = (df_amount > 0) * 1

# 有效股票标记：上市 > 120 天、非停牌、非 ST、有成交额
valid_sig = ((sig_ipo > 120) * (sig_stop == 0) * (sig_st == 0) * df_amount_sig).replace(0, np.nan)
```

**筛选条件：**
| 条件 | 说明 |
|------|------|
| `sig_ipo > 120` | 上市超过 120 天 |
| `sig_stop == 0` | 未停牌 |
| `sig_st == 0` | 非 ST 股票 |
| `df_amount_sig` | 当日有成交额 |

---

## 四、收益计算

### 4.1 指数收益

```python
df_idx_ret = (df_idx_open.shift(-p) / df_idx_open - 1).loc[:, "中证1000"]
```

### 4.2 个股收益

```python
if EXRET:
    # 超额收益 = 个股收益 - 指数收益
    df_ret = (df_open.shift(-p) / df_open - 1).subtract(df_idx_ret, axis=0)
else:
    # 绝对收益
    df_ret = df_open.shift(-p) / df_open - 1

df_ret = df_ret / p  # 日均收益
```

### 4.3 数据对齐

```python
common_dates = scores_raw.index.intersection(df_ret.index).intersection(valid_sig.index)
common_tickers = scores_raw.columns.intersection(df_ret.columns).intersection(valid_sig.columns)

s_aligned = scores_raw.loc[common_dates, common_tickers] * valid_sig.loc[common_dates, common_tickers]
r_aligned = df_ret.loc[common_dates, common_tickers] * valid_sig.loc[common_dates, common_tickers]
```

---

## 五、IC 计算

### 5.1 IC 和 RankIC

```python
# IC：皮尔逊相关系数
ic_series = s_aligned.corrwith(r_aligned, axis=1)

# RankIC：斯皮尔曼相关系数（基于排名）
rank_ic_series = s_aligned.rank(axis=1).corrwith(r_aligned.rank(axis=1), axis=1)
```

### 5.2 统计量计算

```python
def get_stats_block(series, name):
    n = series.count()                    # 样本数
    mean = series.mean()                  # 均值
    std = series.std()                    # 标准差
    t_val = (mean / std * np.sqrt(n)) if std != 0 else np.nan  # T统计量
    ir = mean / std if std != 0 else np.nan                     # 信息比率
    return f"{name:<6} | Mean:{mean:>7.4f} | Std:{std:>6.4f}\n" \
           f"{' '*7}| IR  :{ir:>7.4f} | T  :{t_val:>6.2f}"
```

**输出示例：**
```
IC     | Mean: 0.0234 | Std: 0.0456
       | IR  : 0.5132 | T  : 5.23
```

---

## 六、分位数组合分析

### 6.1 分位数分组

```python
def fast_qcut_internal(x):
    if x.count() < 10:
        return pd.Series(index=x.index, data=np.nan)
    return pd.cut(x.rank(pct=True), bins=np.linspace(0, 1, 11), labels=range(1, 11))

df_stack["group"] = df_stack.groupby(level=0, group_keys=False)["score"].apply(fast_qcut_internal)
```

**分组逻辑：**
- 按因子评分将股票分为 10 组（G1 到 G10）
- G1：评分最低的 10% 股票
- G10：评分最高的 10% 股票

### 6.2 组合收益

```python
final_df = df_stack.groupby([df_stack.index.get_level_values(0), "group"], observed=True)["ret"].mean().unstack()
final_df.columns = [f"G{int(i)}" for i in final_df.columns]
```

---

## 七、绘图功能

### 7.1 因子分布图

```python
def draw_distribution_plot(ax, scores):
    """
    绘制因子分布折线图
    - 区间填充：1%-99%（紫色），25%-75%（蓝色）
    - 线条：Max/Min（黑色虚线），Q99/Q01（紫色虚线）
           Q75/Q25（蓝色点划线），Median（绿色实线），Mean（红色实线）
    """
```

**颜色方案：**

| 统计量 | 颜色 | 线型 | 说明 |
|--------|------|------|------|
| Max/Min | 黑色 | 虚线 | 极值范围 |
| Q99/Q01 | 紫色 | 虚线 | 1%-99% 分位数 |
| Q75/Q25 | 蓝色 | 点划线 | 四分位距 |
| Median | 绿色 | 实线 | 中位数 |
| Mean | 红色 | 实线 | 均值 |

### 7.2 回测子图（每个周期）

每个持有期生成 3 个子图：

| 子图 | 内容 | 说明 |
|------|------|------|
| ax1 | IC 累计曲线 | IC 和 RankIC 的累计和 |
| ax2 | 分位数组合累计收益 | 10 组股票的累计收益曲线 |
| ax3 | 分组日均收益柱状图 | 各组的平均日收益 |

---

## 八、图表布局

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         因子分布图 (横跨所有列)                               │
├─────────────────────────────────┬───────────────────────────────────────────┤
│        Period 1 分析面板         │           Period 3 分析面板               │
│  ┌───────────────────────────┐  │  ┌─────────────────────────────────────┐  │
│  │ IC 累计曲线                │  │  │ IC 累计曲线                          │  │
│  ├───────────────────────────┤  │  ├─────────────────────────────────────┤  │
│  │ 分位数组合累计收益          │  │  │ 分位数组合累计收益                    │  │
│  ├───────────────────────────┤  │  ├─────────────────────────────────────┤  │
│  │ 分组日均收益柱状图          │  │  │ 分组日均收益柱状图                    │  │
│  └───────────────────────────┘  │  └─────────────────────────────────────┘  │
├─────────────────────────────────┼───────────────────────────────────────────┤
│        Period 5 分析面板         │           Period 10 分析面板              │
│              ...                │                 ...                       │
└─────────────────────────────────┴───────────────────────────────────────────┘
```

---

## 九、使用示例

### 9.1 基本运行

```bash
python factor_analysis.py --scores_path /path/to/scores.csv
```

### 9.2 自定义输出目录

```python
# 修改脚本中的 SAVE_DIR
SAVE_DIR = "/custom/path/to/results"
```

### 9.3 修改持有期

```python
PERIODS = [1, 5, 10, 15, 20, 30]  # 自定义持有期
```

### 9.4 使用绝对收益

```python
EXRET = False  # 使用绝对收益而非超额收益
```

### 9.5 不滞后因子

```python
NEED_SHIFT = False  # T日因子预测T日收益
```

---

## 十、输出文件

### 文件命名

```
{因子文件名}_Report.pdf
```

**示例：**
- `StockPredictor_20251231_Report.pdf`
- `factor_scores_20240101_Report.pdf`

### 输出内容

| 内容 | 说明 |
|------|------|
| 因子分布图 | 评分统计量随时间变化 |
| IC 分析 | 每个持有期的 IC 累计曲线和统计量 |
| 分位数组合收益 | 10 组股票的累计收益曲线 |
| 分组收益柱状图 | 各组日均收益及单调性 |

---

## 十一、注意事项

### 11.1 数据格式要求

- 评分 CSV 文件：行=日期，列=股票代码，值=评分
- 日期格式：YYYY-MM-DD 或 YYYYMMDD
- 股票代码：6 位数字

### 11.2 内存使用

- 使用多进程并行计算，每个进程独立加载数据
- 建议内存 ≥ 32GB

### 11.3 运行时间

- 取决于持有期数量和 CPU 核心数
- 5 个持有期，16 核约需 5-10 分钟

### 11.4 字体配置

```python
plt.rcParams["font.sans-serif"] = ["DejaVu Sans", "SimHei", "Arial"]
```

- Linux 可能需要安装中文字体
- Windows 通常自动支持

---

## 十二、扩展指南

### 12.1 添加自定义指数

```python
# 修改指数收益计算
df_idx_ret = (df_idx_open.shift(-p) / df_idx_open - 1).loc[:, "沪深300"]
```

### 12.2 添加更多统计量

```python
# 在 stats_text 中添加
skew = series.skew()  # 偏度
kurt = series.kurt()  # 峰度
```

### 12.3 修改分组数量

```python
# 改为 5 组
bins = np.linspace(0, 1, 6)
labels = range(1, 6)
```

### 12.4 保存中间结果

```python
# 保存 IC 序列到 CSV
ic_series.to_csv(f"ic_period_{p}.csv")
rank_ic_series.to_csv(f"rank_ic_period_{p}.csv")
```

---

## 十三、依赖项

```bash
pip install numpy pandas matplotlib argparse pyarrow
```

| 依赖 | 用途 |
|------|------|
| `numpy` | 数值计算 |
| `pandas` | 数据处理 |
| `matplotlib` | 绘图 |
| `pyarrow` | Feather 格式读取 |
| `argparse` | 命令行参数解析 |
```