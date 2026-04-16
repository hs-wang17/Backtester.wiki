# 风控因子数据预处理脚本 (`preprocess_trade_support.py`)

## 概述

该脚本用于生成回测系统所需的风控因子数据，包括行业暴露、市值暴露、风格暴露等。脚本包含两个版本：**Trade Support 5**（5因子模型）和 **Trade Support 7**（7因子模型）。两个脚本的核心逻辑相似，主要区别在于因子数量和计算细节。

---

## 一、Trade Support 5（5因子模型）

### 1.1 路径配置

```python
save_path = r"/home/haris/project/backtester/data/trade_support5"   # 输出路径
path_dailyData = r"/home/haris/data/data_frames"                    # 日频基础数据
idx_weight_path = r"/home/haris/data/IndexWeightData"               # 指数权重文件
min_path = r"/home/haris/data/min_data"                             # 分钟线数据
backtest_path = r"/home/haris/project/backtester/data"              # VWAP输出路径
```

### 1.2 功能模块

| 模块 | 说明 |
|------|------|
| VWAP 计算 | 计算早盘/午盘前30分钟 VWAP |
| 基础数据加载 | 加载行业分类、市值、ST标记等 |
| 风格因子计算 | 计算 size、value、ret20、ret1、turn、std |
| 超额收益计算 | 计算行业/市值/风格组超额收益 |
| 回归 Beta | 计算个股对因子的暴露 |
| 特征文件生成 | 输出每日风控因子文件 |

---

## 二、VWAP 计算（仅 Trade Support 5）

### 2.1 早盘 VWAP

```python
for f in tqdm(files):
    data = pd.read_feather(f)
    vol = data.pivot(index="time", columns="code", values="volume")
    amt = data.pivot(index="time", columns="code", values="amount")
    # 早盘前30分钟成交额/成交量 = VWAP
    vwap_dict[f[:8]] = amt.iloc[:30].sum() / (vol.iloc[:30].sum().replace(0, np.nan))

vwap_df = pd.DataFrame(vwap_dict).T.sort_index()
vwap_df.to_feather("vwap.fea")
```

### 2.2 午盘 VWAP

```python
for f in tqdm(files):
    data = pd.read_feather(f)
    vol = data.pivot(index="time", columns="code", values="volume")
    amt = data.pivot(index="time", columns="code", values="amount")
    # 午盘前30分钟成交额/成交量 = VWAP
    vwap_noon_dict[f[:8]] = amt.iloc[121:151].sum() / (vol.iloc[121:151].sum().replace(0, np.nan))

vwap_noon_df = pd.DataFrame(vwap_noon_dict).T.sort_index()
vwap_noon_df.to_feather("vwap_noon.fea")
```

---

## 三、基础数据准备（两个版本通用）

### 3.1 股票池筛选

```python
# 上市天数（首次有复权收盘价算第1天）
ipo_dates = (load_daily_data("stk_adjclose").replace(0, np.nan).ffill() > 0).cumsum()

# ST/停牌/退市整理标记（0=正常）
is_st = load_daily_data("stk_is_st_stock")
is_stop = load_daily_data("stk_is_stop_stock")
is_tuishi_ing = load_daily_data("stk_is_tuishi_ing")
st_status = (is_st + is_stop + is_tuishi_ing).fillna(1)

# 入池条件：上市>60天、非ST、A股（代码以0/3/6开头）
ipo60 = ipo_dates.loc[date][ipo_dates.loc[date] > 60].index
no_st = st_status.loc[date][st_status.loc[date] == 0].index
codes = [c for c in td_ret.index if c in ipo60 and c in no_st and c[0] in "036"]
```

### 3.2 流通市值分组

```python
cmv = load_daily_data("stk_neg_market_value") / 1e8  # 流通市值（单位：亿）
cmv_group_list = [0.01, 0.02, 0.04, 0.08, 0.16, 0.32, 0.64]  # 累计百分位阈值
cmvr = cmv.rank(axis=1, pct=True, ascending=False)  # 大市值排前面
cmv_group = pd.DataFrame(0, index=cmv.index, columns=cmv.columns)

for g in cmv_group_list:
    cmv_group += (cmvr <= g).astype(int)  # 流通市值分组（1=最大，7=最小）
```

### 3.3 风格因子定义

| 因子 | 计算方式 | 说明 |
|------|----------|------|
| `size` | 总市值 | 规模因子 |
| `value` | PE倒数 + PB倒数 | 价值因子 |
| `ret20` | 20日收益率 | 中期动量 |
| `ret1` | 1日收益率 | 短期反转 |
| `turn` | 20日平均换手率 | 流动性因子 |
| `std` | 20日收益波动率 | 波动率因子 |
| `price` | 收盘价 | 价格因子 |

---

## 四、超额收益计算

### 4.1 市场加权收益

```python
td_info["ret_w"] = td_info["ret"] * td_info["w"]  # 权重 = sqrt(流通市值)
mkt_ret = td_info["ret_w"].sum() / td_info["w"].sum()
```

### 4.2 行业超额收益

```python
ind_ret = td_info.groupby("citic")[["ret_w", "w"]].sum()
ind_ret_dict[date] = ind_ret["ret_w"] / ind_ret["w"] - mkt_ret
```

### 4.3 市值组超额收益

```python
mvg_ret = td_info.groupby("cmvg")[["ret_w", "w"]].sum()
mvg_ret_dict[date] = mvg_ret["ret_w"] / mvg_ret["w"] - mkt_ret
```

### 4.4 风格因子超额收益

```python
style_rank = td_style.reindex(codes).rank(pct=True).fillna(0.5)
top25 = (style_rank > 0.75).astype(int)
bot25 = (style_rank < 0.25).astype(int)
ret_top = td_info["ret_w"].dot(top25) / td_info["w"].dot(top25)
ret_bot = td_info["ret_w"].dot(bot25) / td_info["w"].dot(bot25)
sty_ret_dict[date] = ret_top - ret_bot  # 多空组合收益
```

---

## 五、回归 Beta 计算

### 5.1 Trade Support 5

```python
# 过去60日数据
sub_ind = ind_ret_df.loc[:date].iloc[-60:]   # 行业超额
sub_sty = style_ret_df.loc[:date].iloc[-60:] # 风格超额
sub_cmvg = cmvg_ret_df.loc[:date].iloc[-60:] # 市值组超额
sub_ret = ret1.loc[:date].iloc[-60:].dropna(axis=1, how="all").fillna(0)

# 去市场 + z-score标准化
sub_ret_adj = sub_ret.sub(sub_mkt, axis=0)
sub_ind_z = sub_ind.sub(sub_ind.mean()).div(sub_ind.std() ** 2)
sub_cmvg_z = sub_cmvg.sub(sub_cmvg.mean()).div(sub_cmvg.std() ** 2)
sub_sty_z = sub_sty.sub(sub_sty.mean()).div(sub_sty.std() ** 2)
sub_ret_z = sub_ret_adj.sub(sub_ret_adj.mean())

# 回归 beta（近似协方差/方差）
beta_ind = (sub_ret_z.T @ sub_ind_z / 60).clip(-2, 4)
beta_cmvg = (sub_ret_z.T @ sub_cmvg_z / 60).clip(-2, 4)
beta_style = (sub_ret_z.T @ sub_sty_z / 60).clip(-2, 4)
```

### 5.2 Trade Support 7

```python
# 方差标准化（除以方差）
sub_ind_ret2 = sub_ind_ret.div((sub_ind_ret**2).mean(), axis=1)
sub_cmvg_ret2 = sub_cmvg_ret.div((sub_cmvg_ret**2).mean(), axis=1)
sub_sty_ret2 = sub_sty_ret.div((sub_sty_ret**2).mean(), axis=1)

# 回归 beta
beta_ind = (sub_ret2.T.dot(sub_ind_ret2) / 60).clip(-4, 4)
beta_cmvg = (sub_ret2.T.dot(sub_cmvg_ret2) / 60).clip(-10, 10)
beta_style = (sub_ret2.T.dot(sub_sty_ret2) / 60).clip(-3, 3)
```

---

## 六、输出特征文件

### 6.1 列名规则

| 前缀 | 含义 | 示例 |
|------|------|------|
| `citic_r_` | 行业哑变量（回归用） | `citic_r_银行` |
| `cmvg_r_` | 市值组哑变量（回归用） | `cmvg_r_1` |
| `citic_b_` | 行业暴露（Beta） | `citic_b_银行` |
| `cmvg_b_` | 市值暴露（Beta） | `cmvg_b_1` |
| `style_b_` | 风格暴露（Beta） | `style_b_size` |
| `style_r_` | 风格因子排名（仅 TS7） | `style_r_size` |

### 6.2 附加字段

| 字段 | 说明 |
|------|------|
| `ipo_dates` | 上市天数 |
| `st` | ST标记（0=正常，1=ST/停牌） |
| `close` | 收盘价（仅 TS7） |
| `zdt` | 涨跌停标记（仅 TS7） |
| `{idx}_member` | 指数成分股权重 |
| `idx_{idx}` | 指数组合因子值 |

### 6.3 指数权重添加

```python
os.chdir(idx_weight_path)
w_data = pd.read_feather(f"{date}.fea")

for idx in ["zz500", "zz1000", "hs300", "A500"]:
    sub_w = w_data[w_data["index_name"] == idx.upper()].set_index("stock_code")
    weight = sub_w["stock_weight"].reindex(codes).fillna(0)
    weight /= weight.sum() or 1
    feat.loc[f"idx_{idx}"] = feat.reindex(codes).T @ weight
    feat[f"{idx}_member"] = weight
```

---

## 七、两个版本的主要区别

| 特性 | Trade Support 5 | Trade Support 7 |
|------|-----------------|-----------------|
| 风格因子数量 | 7个 | 9个 |
| 风格因子名称 | size, value, ret20, ret1, turn, std, price | 增加 amtchange, bigorder |
| Beta 截断范围 | (-2, 4) 或 (-2, 4) | (-4,4), (-10,10), (-3,3) |
| 方差标准化 | 使用 `std()^2` | 使用 `mean(square)` |
| VWAP 计算 | 包含 | 不包含 |
| 输出字段 | citic_b_, cmvg_b_, style_b_ | 增加 style_r_ |

### Trade Support 7 额外因子

```python
amt_increase = (amount.rolling(5, min_periods=3).mean() / 
                amount.rolling(20, min_periods=10).mean().shift(5))
amt_perdeal = (amount / dealnum)
```

| 因子 | 说明 |
|------|------|
| `amtchange` | 成交额变化（5日均量/20日均量） |
| `bigorder` | 每笔成交额（大单代理） |

---

## 八、输出文件结构

### 文件命名

```
{YYYYMMDD}.fea
```

### DataFrame 结构

```
index          citic_r_银行  citic_r_非银  ...  ipo_dates  st  hs300_member  idx_hs300
000001         1.0          0.0          ...  1250       0   0.02          0.15
000002         0.0          1.0          ...  800        0   0.00          0.00
...
idx_hs300      0.15         0.10         ...  NaN        NaN NaN           NaN
```

- 前 N 行：个股特征
- 最后几行：指数组合特征（以 `idx_` 开头）

---

## 九、使用示例

### 9.1 运行 Trade Support 5

```bash
cd /home/haris/project/backtester
python preprocess_trade_support5.py
```

### 9.2 运行 Trade Support 7

```bash
cd /home/haris/project/backtester
python preprocess_trade_support7.py
```

### 9.3 读取生成的特征文件

```python
import pandas as pd

# 读取某日的风控因子
feat = pd.read_feather("/home/haris/project/backtester/data/trade_support5/20240101.fea")

# 查看行业暴露列
citic_cols = [c for c in feat.columns if "citic_b_" in c]
print(feat[citic_cols].head())

# 查看指数组合因子
idx_row = feat.loc["idx_zz1000"]
print(idx_row)
```

---

## 十、注意事项

### 10.1 数据依赖

- 需要提前准备好日频基础数据（`data_frames` 目录）
- 需要指数权重文件（`IndexWeightData` 目录）
- Trade Support 5 需要分钟线数据计算 VWAP

### 10.2 计算窗口

- 超额收益计算从第 70 天开始（需要前 70 天滚动数据）
- 特征文件生成从第 150 天开始（需要 60 天回归窗口 + 筛选条件）

### 10.3 缺失值处理

```python
feat = feat.fillna(feat.median())  # 用中位数填充
```

### 10.4 内存使用

- 建议逐日处理，避免一次性加载所有数据
- 及时释放不需要的中间变量

---

## 十一、扩展指南

### 11.1 添加新风格因子

```python
# 在 td_style 中添加新因子
td_style = pd.concat([
    # ... 现有因子
    new_factor.loc[last_date],  # 新因子
], axis=1, keys=[..., "new_factor"])
```

### 11.2 添加新指数

```python
for idx in ["zz500", "zz1000", "hs300", "zz800"]:  # 添加中证800
    # ... 处理逻辑
```

### 11.3 修改分组阈值

```python
# 修改市值分组阈值
cmv_group_list = [0.02, 0.05, 0.10, 0.20, 0.30, 0.50, 0.70]  # 自定义阈值
```

### 11.4 并行化处理

```python
from concurrent.futures import ProcessPoolExecutor

def process_single_date(date):
    # 处理单个日期的逻辑
    pass

with ProcessPoolExecutor(max_workers=8) as executor:
    futures = [executor.submit(process_single_date, date) for date in date_list]
```

---

## 十二、依赖项

```bash
pip install pandas numpy pyarrow tqdm
```

| 依赖 | 用途 |
|------|------|
| `pandas` | 数据处理 |
| `numpy` | 数值计算 |
| `pyarrow` | Feather 格式读写 |
| `tqdm` | 进度条显示 |
```