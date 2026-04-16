# VWAP/TWAP 数据预处理脚本 (`preprocess_vwap_twap.py`)

## 概述

该脚本用于从分钟级交易数据中计算指定时间区间的 VWAP（成交量加权平均价）和 TWAP（时间加权平均价）。脚本采用并行处理架构，高效处理大量股票的历史分钟数据，生成回测系统所需的成交价数据文件。

---

## 功能说明

| 输出类型 | 计算公式 | 用途 |
|----------|----------|------|
| **VWAP** | 总成交金额 / 总成交量 | 大资金交易模拟，反映实际成交均价 |
| **TWAP** | 区间内价格平均值 | 均匀拆单交易模拟 |

---

## 一、路径配置

```python
min_path = "/home/haris/data/min_data"                      # 分钟数据输入路径
output_path = "/home/haris/raid0/shared/haris/vwap_twap"    # VWAP/TWAP 输出路径
files = sorted(os.listdir(min_path))                        # 分钟数据文件列表
```

### 输入数据格式

分钟数据文件命名：`YYYYMMDD_min_data.feather`

| 字段 | 说明 |
|------|------|
| `time` | 分钟序号（0-240，开盘后第几分钟） |
| `code` | 股票代码 |
| `volume` | 该分钟成交量 |
| `amount` | 该分钟成交金额 |
| `close` | 该分钟收盘价 |

---

## 二、区间定义

```python
intervals = [
    # ========== 早盘区间（开盘后30分钟）==========
    # 5分钟区间
    (0, 5), (5, 10), (10, 15), (15, 20), (20, 25), (25, 30),
    # 10分钟区间
    (0, 10), (10, 20), (20, 30),
    # 15分钟区间
    (0, 15), (15, 30),
    # 30分钟区间
    (0, 30),
    
    # ========== 午盘区间（13:00 对应 time=121）==========
    # 5分钟区间
    (121, 126), (126, 131), (131, 136), (136, 141), (141, 146), (146, 151),
    # 10分钟区间
    (121, 131), (131, 141), (141, 151),
    # 15分钟区间
    (121, 136), (136, 151),
    # 30分钟区间
    (121, 151)
]
```

### 时间对应关系

| 时间 | minute 值 |
|------|-----------|
| 09:30 | 0 |
| 10:00 | 30 |
| 13:00 | 121 |
| 13:30 | 151 |
| 15:00 | 240 |

### 区间说明

| 区间类型 | 早盘区间 | 午盘区间 | 用途 |
|----------|----------|----------|------|
| 5分钟 | (0,5) ~ (25,30) | (121,126) ~ (146,151) | 高频交易 |
| 10分钟 | (0,10), (10,20), (20,30) | (121,131), (131,141), (141,151) | 中频交易 |
| 15分钟 | (0,15), (15,30) | (121,136), (136,151) | 中低频交易 |
| 30分钟 | (0,30) | (121,151) | 低频交易 |

---

## 三、单文件处理函数

```python
def process_file(f):
    """
    处理单个分钟的分钟数据文件

    Parameters
    ----------
    f : str
        文件名（如 "20240101_min_data.feather"）

    Returns
    -------
    dict
        包含日期和各区间 VWAP/TWAP 的结果字典
    """
    # 读取数据
    data = pd.read_feather(os.path.join(min_path, f))

    # 透视表：行=时间，列=股票代码
    vol = data.pivot(index="time", columns="code", values="volume")
    amt = data.pivot(index="time", columns="code", values="amount")
    price = data.pivot(index="time", columns="code", values="close")

    date = f[:8]  # 提取日期 YYYYMMDD

    result = {
        "date": date,
        "interval_vwap": {},
        "interval_twap": {}
    }

    # 计算每个区间的 VWAP 和 TWAP
    for start, end in intervals:
        key = f"{start}_{end}"
        
        # VWAP = 区间总成交金额 / 区间总成交量
        result["interval_vwap"][key] = (
            amt.iloc[start:end].sum() / vol.iloc[start:end].sum().replace(0, np.nan)
        )
        
        # TWAP = 区间价格平均值
        result["interval_twap"][key] = price.iloc[start:end].mean()

    return result
```

### VWAP 计算公式

```
VWAP = Σ(成交金额) / Σ(成交量)
```

### TWAP 计算公式

```
TWAP = (P1 + P2 + ... + Pn) / n
```

---

## 四、并行处理架构

```python
max_workers = os.cpu_count() - 2  # 保留2个核心给系统

with ProcessPoolExecutor(max_workers=max_workers) as executor:
    futures = [executor.submit(process_file, f) for f in files]

    for future in tqdm(as_completed(futures), total=len(futures), desc="并行计算VWAP/TWAP"):
        res = future.result()
        date = res["date"]

        for start, end in intervals:
            key = f"{start}_{end}"
            vwap_5min_dict[key][date] = res["interval_vwap"][key]
            twap_5min_dict[key][date] = res["interval_twap"][key]
```

**并行策略：**
- 使用 `ProcessPoolExecutor` 实现多进程并行
- 每个进程处理一个日期的分钟数据
- 使用 `as_completed` 实时收集结果
- `tqdm` 显示处理进度

---

## 五、数据存储

### 5.1 主要输出文件

```python
# 早盘全区间（30分钟）VWAP/TWAP
pd.DataFrame(vwap_5min_dict["0_30"]).T.sort_index().to_feather(
    os.path.join(output_path, "vwap.fea")
)
pd.DataFrame(twap_5min_dict["0_30"]).T.sort_index().to_feather(
    os.path.join(output_path, "twap.fea")
)

# 午盘全区间（30分钟）VWAP/TWAP
pd.DataFrame(vwap_5min_dict["121_151"]).T.sort_index().to_feather(
    os.path.join(output_path, "vwap_noon.fea")
)
pd.DataFrame(twap_5min_dict["121_151"]).T.sort_index().to_feather(
    os.path.join(output_path, "twap_noon.fea")
)
```

### 5.2 所有区间输出

```python
# 保存所有区间的 VWAP
for key, interval_vwap in vwap_5min_dict.items():
    pd.DataFrame(interval_vwap).T.sort_index().to_feather(
        os.path.join(output_path, f"vwap_{key}.fea")
    )

# 保存所有区间的 TWAP
for key, interval_twap in twap_5min_dict.items():
    pd.DataFrame(interval_twap).T.sort_index().to_feather(
        os.path.join(output_path, f"twap_{key}.fea")
    )
```

### 输出文件列表

| 文件名 | 说明 |
|--------|------|
| `vwap.fea` | 早盘前30分钟 VWAP |
| `twap.fea` | 早盘前30分钟 TWAP |
| `vwap_noon.fea` | 午盘后30分钟 VWAP |
| `twap_noon.fea` | 午盘后30分钟 TWAP |
| `vwap_0_5.fea` | 早盘 0-5 分钟 VWAP |
| `vwap_5_10.fea` | 早盘 5-10 分钟 VWAP |
| ... | 其他区间文件 |

---

## 六、数据结构

### 输出 DataFrame 格式

```
index         000001    000002    000003    ...
20240101      10.52     25.30     15.68     ...
20240102      10.48     25.45     15.72     ...
20240103      10.55     25.28     15.65     ...
...
```

- **索引**：日期（YYYYMMDD）
- **列**：股票代码（6位数字）
- **值**：区间 VWAP 或 TWAP

---

## 七、使用示例

### 7.1 直接运行脚本

```bash
cd /home/haris/raid0/shared/haris/vwap_twap
python preprocess_vwap_twap.py
```

### 7.2 自定义区间

```python
# 添加自定义区间
custom_intervals = [
    (30, 60),   # 10:00 - 10:30
    (60, 90),   # 10:30 - 11:00
    (90, 120),  # 11:00 - 11:30
]

intervals.extend(custom_intervals)
```

### 7.3 单文件测试

```python
# 测试单个文件
test_result = process_file("20240101_min_data.feather")
print(test_result["interval_vwap"]["0_30"].head())
print(test_result["interval_twap"]["0_30"].head())
```

---

## 八、性能优化

### 8.1 并行处理

- 使用 `ProcessPoolExecutor` 实现 CPU 并行
- 每个日期独立处理，无数据依赖
- 工作进程数 = CPU 核心数 - 2

### 8.2 内存优化

- 使用 `pivot` 后按区间切片，避免中间数据膨胀
- 及时释放临时变量（函数返回后自动回收）

### 8.3 存储优化

- 使用 Feather 格式存储，读写速度快
- 与 pandas DataFrame 无缝兼容

---

## 九、注意事项

### 9.1 数据完整性

- 确保分钟数据包含完整的交易时段
- 停牌股票的成交量/金额为 0，VWAP 计算结果为 NaN

### 9.2 缺失值处理

```python
vol.iloc[start:end].sum().replace(0, np.nan)
```

- 区间总成交量为 0 时，VWAP 设为 NaN
- 回测时会自动前向填充

### 9.3 内存使用

- 同时加载所有日期的数据可能内存不足
- 本脚本采用逐日处理 + 并行架构，内存友好

### 9.4 时间索引

- `time` 字段从 0 开始（09:30）
- 午盘开始时间为 121（13:01，考虑上午有 121 分钟）

---

## 十、扩展指南

### 10.1 添加收盘区间

```python
# 收盘前30分钟（14:30 - 15:00，对应 time=210-240）
intervals.extend([
    (210, 215), (215, 220), (220, 225), (225, 230), (230, 235), (235, 240),  # 5分钟
    (210, 220), (220, 230), (230, 240),  # 10分钟
    (210, 225), (225, 240),  # 15分钟
    (210, 240)  # 30分钟
])
```

### 10.2 添加权重 VWAP

```python
# 使用开盘价权重
open_price = data.pivot(index="time", columns="code", values="open")
weighted_vwap = (price * vol).sum() / vol.sum()
```

### 10.3 输出 Parquet 格式

```python
# 替换 to_feather 为 to_parquet
pd.DataFrame(vwap_5min_dict["0_30"]).T.sort_index().to_parquet(
    os.path.join(output_path, "vwap.parquet")
)
```

### 10.4 增量更新

```python
# 只处理新文件
existing_dates = {f[:8] for f in os.listdir(output_path) if f.endswith('.fea')}
new_files = [f for f in files if f[:8] not in existing_dates]
```

---

## 十一、依赖项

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