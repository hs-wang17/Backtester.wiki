# 工具函数模块 (`utils`)

## 概述

`utils.py` 是回测框架的核心工具模块，提供数据获取、缓存管理和风控因子加载等功能。该模块实现了三级缓存机制，避免重复读取和处理相同日期的数据，显著提升回测性能。

## 全局缓存

```python
data_cache = {"daily_price": {}, "daily_support": {}}
```

### 缓存结构

| 缓存键 | 值类型 | 说明 |
|--------|--------|------|
| `daily_price` | dict | 按日期存储的行情数据 |
| `daily_support` | dict | 按日期存储的风控因子数据 |

### 缓存机制

```python
if date not in data_cache["daily_price"]:
    # 首次访问：加载并缓存
    data_cache["daily_price"][date] = loaded_data
return data_cache["daily_price"][date]
```

**优势：**
- 同一日期多次调用只加载一次
- 减少磁盘 I/O 和 DataFrame 操作
- 显著提升逐日回测性能

---

## 一、行情数据获取函数

### 1.1 `get_daily_price` - 单时段行情

```python
def get_daily_price(date, vwap_df, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df):
    """
    获取指定日期的日度行情数据（单时段交易模式）

    Parameters
    ----------
    date : str
        日期
    vwap_df : pd.DataFrame
        VWAP/TWAP 成交价数据
    close : pd.DataFrame
        收盘价数据
    pre_close : pd.DataFrame
        昨日收盘价数据
    adj : pd.DataFrame
        复权因子数据
    scores : pd.DataFrame or list or None
        评分数据
    upper_price : pd.DataFrame
        涨停价数据
    lower_price : pd.DataFrame
        跌停价数据
    last_zt_df : pd.DataFrame
        昨日涨停标记

    Returns
    -------
    tuple
        (td_open, td_close, td_preclose, td_adj, td_score, td_upper, td_lower, last_zt)
    """
```

**返回值说明：**

| 索引 | 变量 | 说明 |
|------|------|------|
| 0 | `td_open` | 当日成交价（Series） |
| 1 | `td_close` | 当日收盘价（Series） |
| 2 | `td_preclose` | 昨日收盘价（Series） |
| 3 | `td_adj` | 复权因子字典 |
| 4 | `td_score` | 评分数据 |
| 5 | `td_upper` | 涨停价（Series） |
| 6 | `td_lower` | 跌停价（Series） |
| 7 | `last_zt` | 昨日涨停标记（Series） |

**评分数据类型处理：**

```python
if scores is None:
    # 无评分数据
    td_score = None
elif isinstance(scores, pd.Series):
    # 单模型：直接使用
    td_score = scores.dropna()
elif isinstance(scores, list):
    # 多模型集成：返回列表
    td_score = [score.dropna() for score in scores]
else:
    # DataFrame：按日期索引
    td_score = scores.loc[date].dropna()
```

---

### 1.2 `get_daily_price_apm` - 上午/午盘分段行情

```python
def get_daily_price_apm(date, vwap_am_df, vwap_pm_df, close, pre_close, adj, scores, scores_noon, upper_price, lower_price, last_zt_df):
    """
    获取指定日期的分段行情数据（上午 + 午盘）

    Returns
    -------
    tuple
        (td_open, td_noon_open, td_close, td_preclose, td_adj, 
         td_score, td_score_noon, td_upper, td_lower, last_zt)
    """
```

**返回值说明：**

| 索引 | 变量 | 说明 |
|------|------|------|
| 0 | `td_open` | 上午成交价 |
| 1 | `td_noon_open` | 午盘成交价 |
| 2 | `td_close` | 收盘价 |
| 3 | `td_preclose` | 昨日收盘价 |
| 4 | `td_adj` | 复权因子字典 |
| 5 | `td_score` | 上午评分 |
| 6 | `td_score_noon` | 午盘评分 |
| 7 | `td_upper` | 涨停价 |
| 8 | `td_lower` | 跌停价 |
| 9 | `last_zt` | 昨日涨停标记 |

---

### 1.3 `get_daily_price_continuous` - 连续两段行情

```python
def get_daily_price_continuous(date, vwap_first_df, vwap_second_df, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df):
    """
    获取指定日期的连续两段行情数据

    Returns
    -------
    tuple
        (td_first_open, td_second_open, td_close, td_preclose, td_adj, 
         td_score, td_upper, td_lower, last_zt)
    """
```

**返回值说明：**

| 索引 | 变量 | 说明 |
|------|------|------|
| 0 | `td_first_open` | 第一段成交价 |
| 1 | `td_second_open` | 第二段成交价 |
| 2 | `td_close` | 收盘价 |
| 3 | `td_preclose` | 昨日收盘价 |
| 4 | `td_adj` | 复权因子字典 |
| 5 | `td_score` | 评分数据 |
| 6 | `td_upper` | 涨停价 |
| 7 | `td_lower` | 跌停价 |
| 8 | `last_zt` | 昨日涨停标记 |

---

### 1.4 `get_daily_price_continuous_general` - 通用多段行情

```python
def get_daily_price_continuous_general(date, vwap_df_list, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df):
    """
    获取指定日期的多段连续行情数据（通用版本）

    Parameters
    ----------
    vwap_df_list : list of pd.DataFrame
        多个时段的 VWAP/TWAP 数据列表

    Returns
    -------
    tuple
        (td_open_list, td_close, td_preclose, td_adj, 
         td_score, td_upper, td_lower, last_zt)
    """
```

**返回值说明：**

| 索引 | 变量 | 说明 |
|------|------|------|
| 0 | `td_open_list` | 多个时段的成交价列表 |
| 1 | `td_close` | 收盘价 |
| 2 | `td_preclose` | 昨日收盘价 |
| 3 | `td_adj` | 复权因子字典 |
| 4 | `td_score` | 评分数据 |
| 5 | `td_upper` | 涨停价 |
| 6 | `td_lower` | 跌停价 |
| 7 | `last_zt` | 昨日涨停标记 |

**扩展性设计：** 支持任意数量的交易时段，便于扩展为多段高频交易。

---

## 二、风控因子获取函数

### 2.1 通用加载逻辑

三个风控因子函数使用相同的加载模式：

```python
def get_daily_support_X(str_date):
    if str_date not in data_cache["daily_support"]:
        # 1. 切换到数据目录
        os.chdir(config.SUPPORTX_PATH)
        
        # 2. 列出所有文件，找到小于当前日期的最近文件
        support_dates = sorted(os.listdir(config.SUPPORTX_PATH))
        last_date = [x for x in support_dates if x[:8] < str_date[:8]][-1]
        
        # 3. 读取文件
        df = pd.read_feather(last_date)
        
        # 4. 股票池筛选
        sub_code = df.loc[(df["ipo_dates"] > 120) & (df["st"] == 0)].index.tolist()
        sub_code = [c for c in sub_code if c[0] in "036"]
        
        # 5. 提取因子数据
        citic = df[[c for c in df.columns if "citic_X_" in c]].reindex(sub_code).fillna(0)
        cmvg = df[[c for c in df.columns if "cmvg_X_" in c]].reindex(sub_code).fillna(0)
        style = df[[c for c in df.columns if "style_X_" in c]].reindex(sub_code).fillna(0)
        
        # 6. 提取基准权重
        zz_citic = df.loc["idx_" + config.IDX_NAME, citic.columns]
        zz_cmvg = df.loc["idx_" + config.IDX_NAME, cmvg.columns]
        zz_style = df.loc["idx_" + config.IDX_NAME, style.columns]
        
        # 7. 缓存
        data_cache["daily_support"][str_date] = (citic, cmvg, [mem_hs300, mem_zz500, mem_zz1000, mem_zz2000], 
                                                  zz_citic, zz_cmvg, style, zz_style, sub_code)
    
    return data_cache["daily_support"][str_date]
```

### 2.2 股票池筛选规则

```python
# 1. 剔除上市不足 120 天的新股
# 2. 剔除 ST 股票
sub_code = df.loc[(df["ipo_dates"] > 120) & (df["st"] == 0)].index.tolist()

# 3. 剔除北交所（代码以 4/8 开头）和 B 股
sub_code = [c for c in sub_code if c[0] in "036"]
```

**股票代码规则：**

| 代码开头 | 市场 | 是否保留 |
|----------|------|----------|
| 0 | 深市主板 | ✅ 保留 |
| 3 | 创业板 | ✅ 保留 |
| 6 | 沪市主板 | ✅ 保留 |
| 4 | 北交所 | ❌ 剔除 |
| 8 | 北交所/新三板 | ❌ 剔除 |

### 2.3 `get_daily_support5` - 5因子模型

```python
def get_daily_support5(str_date):
    """
    获取 5 因子风控数据

    因子类型：
    - citic_b_* : 中信行业暴露（基准化）
    - cmvg_b_* : 市值暴露（基准化）
    - style_b_* : 风格暴露（基准化）

    Returns
    -------
    tuple
        (citic, cmvg, mem_list, zz_citic, zz_cmvg, style, zz_style, sub_code)
    """
```

**因子命名规则：** `citic_b_*`、`cmvg_b_*`、`style_b_*`（`_b` 表示基准化处理）

### 2.4 `get_daily_support7` - 7因子模型

```python
def get_daily_support7(str_date):
    """
    获取 7 因子风控数据

    因子类型：
    - citic_r_* : 中信行业暴露（残差化）
    - cmvg_r_* : 市值暴露（残差化）
    - style_r_* : 风格暴露（残差化）

    Returns
    -------
    tuple
        (citic, cmvg, mem_list, zz_citic, zz_cmvg, style, zz_style, sub_code)
    """
```

**因子命名规则：** `citic_r_*`、`cmvg_r_*`、`style_r_*`（`_r` 表示残差化处理）

### 2.5 `get_daily_support_barra` - Barra多因子模型

```python
def get_daily_support_barra(str_date):
    """
    获取 Barra 多因子风控数据

    因子类型：
    - citic_r_* : 中信行业暴露（残差化）
    - cmvg_r_* : 市值暴露（残差化）
    - style_r_* : 风格暴露（残差化）

    Returns
    -------
    tuple
        (citic, cmvg, mem_list, zz_citic, zz_cmvg, style, zz_style, sub_code)
    """
```

**注意：** `get_daily_support7` 和 `get_daily_support_barra` 在因子命名规则上相同，区别在于数据源和因子数量的不同。

---

## 三、返回值统一说明

所有风控因子函数返回相同的元组结构：

| 索引 | 变量 | 类型 | 说明 |
|------|------|------|------|
| 0 | `citic` | pd.DataFrame | 个股行业暴露（行=股票，列=行业） |
| 1 | `cmvg` | pd.DataFrame | 个股市值暴露 |
| 2 | `mem_list` | list | 指数成分股列表 `[hs300, zz500, zz1000, zz2000]` |
| 3 | `zz_citic` | pd.Series | 基准行业权重 |
| 4 | `zz_cmvg` | pd.Series | 基准市值权重 |
| 5 | `style` | pd.DataFrame | 个股风格暴露 |
| 6 | `zz_style` | pd.Series | 基准风格权重 |
| 7 | `sub_code` | list | 可交易股票池 |

### 指数成员变量说明

```python
mem_hs300, mem_zz500, mem_zz1000, mem_zz2000 = td_mem
```

| 变量 | 说明 |
|------|------|
| `mem_hs300` | 沪深300 成分股标记（1=是，0=否） |
| `mem_zz500` | 中证500 成分股标记 |
| `mem_zz1000` | 中证1000 成分股标记 |
| `mem_zz2000` | 中证2000 成分股标记 |

---

## 四、使用示例

### 4.1 获取单时段行情

```python
from src.utils import get_daily_price

# 加载数据
vwap_df = pd.read_feather("data/vwap.fea")
close = pd.read_feather("data/stk_close.fea")
# ... 加载其他数据

# 获取指定日期行情
td_open, td_close, td_preclose, td_adj, td_score, td_upper, td_lower, last_zt = get_daily_price(
    "20240101", vwap_df, close, pre_close, adj, scores, upper_price, lower_price, last_zt_df
)

# 使用数据
print(f"可交易股票数: {len(td_open)}")
print(f"最高评分股票: {td_score.idxmax()}")
```

### 4.2 获取风控因子

```python
from src.utils import get_daily_support5

# 获取 5 因子风控数据
citic, cmvg, mem_list, zz_citic, zz_cmvg, style, zz_style, sub_code = get_daily_support5("20240101")

# 解构指数成员
mem_hs300, mem_zz500, mem_zz1000, mem_zz2000 = mem_list

# 查看基准行业权重
print(zz_citic.head())
```

### 4.3 多模型评分处理

```python
# 多模型集成时的评分处理
if isinstance(td_score, list):
    print(f"模型数量: {len(td_score)}")
    for i, score in enumerate(td_score):
        print(f"模型 {i} 平均评分: {score.mean()}")
else:
    print(f"单模型平均评分: {td_score.mean()}")
```

---

## 五、注意事项

### 5.1 数据日期查找逻辑

风控因子函数使用**最近可用日期**原则：

```python
last_date = [x for x in support_dates if x[:8] < str_date[:8]][-1]
```

- 文件名格式：`YYYYMMDD_*.feather`
- 查找小于当前日期的最大日期文件
- 假设因子数据不是每日更新（如周频或月频）

### 5.2 复权因子处理

```python
td_adj = adj.loc[date].replace(1, np.nan).dropna().to_dict()
```

- 复权因子为 1 表示当日无除权除息
- 转换为字典格式便于快速查找
- 仅当有复权时才返回该股票（`dropna()` 剔除无变化的）

### 5.3 缺失值填充

```python
citic = df[[c for c in df.columns if "citic_b_" in c]].reindex(sub_code).fillna(0)
```

- 新股或数据缺失的股票暴露设为 0
- 0 表示与基准无偏离

### 5.4 缓存使用建议

- 缓存是全局变量，在多次回测间会保留
- 如需清理缓存：`data_cache.clear()`
- 长时间运行建议定期清理避免内存过大

---

## 六、扩展指南

### 6.1 添加新的风控因子模型

```python
def get_daily_support_new(str_date):
    """自定义风控因子"""
    if str_date not in data_cache["daily_support"]:
        os.chdir(config.NEW_FACTOR_PATH)
        # 加载数据逻辑
        # ...
        data_cache["daily_support"][str_date] = result
    return data_cache["daily_support"][str_date]
```

### 6.2 添加新的交易时段

```python
def get_daily_price_custom(date, vwap_df_list, ...):
    """自定义多时段行情"""
    td_open_list = [vwap_df.loc[date].dropna() for vwap_df in vwap_df_list]
    # ... 其他逻辑
    return (td_open_list, ...)
```

### 6.3 自定义股票池筛选

```python
def custom_stock_filter(df):
    """自定义筛选规则"""
    sub_code = df.loc[(df["ipo_dates"] > 120) & (df["st"] == 0)].index.tolist()
    
    # 添加自定义规则
    sub_code = [c for c in sub_code if df.loc[c, "market_cap"] > 1e8]  # 市值 > 1亿
    sub_code = [c for c in sub_code if df.loc[c, "turnover_rate"] < 0.5]  # 换手率 < 50%
    
    return sub_code
```

---

## 七、性能优化建议

### 7.1 预加载常用数据

```python
# 在回测开始前预加载所有风控因子数据
dates = date_list
for date in dates:
    get_daily_support5(date)  # 触发缓存
```

### 7.2 使用合适的数据类型

```python
# 使用 float32 减少内存占用
df = pd.read_feather(file).astype(np.float32)
```

### 7.3 批量读取

```python
# 一次性读取整个文件而非逐日读取
all_scores = pd.read_csv("scores.csv", index_col=0)
```