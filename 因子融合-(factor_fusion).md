# 因子融合脚本 (`factor_fusion.py`)

## 概述

该脚本用于将多个因子评分模型进行融合，生成综合评分。支持 10+ 种融合算法，包括排名平均、Z-Score 平均、几何平均、最大值/最小值融合、一致性加权等。输出为宽表格式（行=股票代码，列=日期）。

---

## 功能说明

| 功能 | 说明 |
|------|------|
| **数据对齐** | 自动对齐两个模型的公共股票代码和公共日期 |
| **截面处理** | 支持排名转换、Z-Score 标准化、去极值处理 |
| **多算法融合** | 10 种融合算法，适应不同策略需求 |
| **批量输出** | 所有融合结果保存为 CSV 文件 |

---

## 一、配置路径

```python
score_1_path = "/home/haris/results/predictions/240_120_ret3_5_10_20_mse2.csv"
score_2_path = "/home/haris/results/predictions/StockPredictor_20251231.csv"
output_dir = "/home/haris/results/predictions/fusion_StockPredictor_20251231_and_240_120_ret3_5_10_20_mse2"
```

### 路径说明

| 变量 | 说明 |
|------|------|
| `score_1_path` | 第一个评分模型文件路径 |
| `score_2_path` | 第二个评分模型文件路径 |
| `output_dir` | 融合结果输出目录 |

---

## 二、数据加载与对齐

```python
def load_wide_data(path):
    """加载宽表格式的评分数据"""
    df = pd.read_csv(path, index_col=0)
    df = df.reindex(sorted(df.columns), axis=1)  # 按列名排序
    return df

# 加载数据
df1 = load_wide_data(score_1_path)
df2 = load_wide_data(score_2_path)

# 取公共股票代码和公共日期
common_codes = df1.index.intersection(df2.index)
common_dates = df1.columns.intersection(df2.columns)

# 切片并排序，确保矩阵位置完全对应
s1 = df1.loc[common_codes, common_dates]
s2 = df2.loc[common_codes, common_dates]
```

### 数据格式要求

| 维度 | 说明 |
|------|------|
| **行（Index）** | 股票代码（6位数字字符串） |
| **列（Columns）** | 日期（YYYYMMDD 或 YYYY-MM-DD） |
| **值** | 因子评分 |

---

## 三、预处理函数

### 3.1 排名转换

```python
def get_rank(df):
    """截面排名（百分位）"""
    return df.rank(axis=0, pct=True)
```

- `axis=0`：对每一列（每个日期）内的股票进行排名
- 输出范围：0 ~ 1

### 3.2 Z-Score 标准化

```python
def get_zscore(df):
    """截面 Z-Score 标准化"""
    return df.apply(lambda x: (x - x.mean()) / (x.std() + 1e-12), axis=0)
```

- 减去均值，除以标准差
- 加入极小值（1e-12）防止除零

### 3.3 去极值（缩尾处理）

```python
def get_winsorize(df, limits=0.025):
    """截面去极值（缩尾）"""
    return df.apply(lambda x: x.clip(x.quantile(limits), x.quantile(1 - limits)), axis=0)
```

- 默认将低于 2.5% 分位数的值设为 2.5% 分位数
- 将高于 97.5% 分位数的值设为 97.5% 分位数

---

## 四、融合算法详解

### 4.1 算法列表

| 序号 | 算法名称 | 计算公式 | 特点 |
|------|----------|----------|------|
| 01 | Rank 平均 | `(r1 + r2) / 2` | 最基础、最稳健 |
| 02 | Z-Score 平均 | `(z1 + z2) / 2` | 保留原始分布形态 |
| 03 | 几何平均 | `√((r1+1)(r2+1)) - 1` | 强调共识，惩罚分歧 |
| 04 | 最大值融合 | `max(r1, r2)` | 激进，取最看好 |
| 05 | 最小值融合 | `min(r1, r2)` | 保守，取共识 |
| 06 | 平方和平均 | `(r1² + r2²) / 2` | 突出头部股票 |
| 07 | 缩尾 Z-Score 平均 | `(z_winsor1 + z_winsor2) / 2` | 稳健，抗异常值 |
| 08 | Sigmoid 变换 | `(σ(r1) + σ(r2)) / 2` | 拉开两端差距 |
| 09 | 一致性加权 | `(r1+r2)/2 × (1-0.5×|r1-r2|)` | 共识越高权重越大 |
| 10 | 离散分箱投票 | `(floor(r1×10) + floor(r2×10)) / 2` | 离散化融合 |

### 4.2 算法详细说明

#### 01 Rank 平均

```python
results["01_rank_avg"] = (r1 + r2) / 2
```

最简单直接的融合方式，对两个模型的排名取平均。

#### 02 Z-Score 平均

```python
results["02_zscore_avg"] = (z1 + z2) / 2
```

对标准化后的评分取平均，保留原始评分的分布形态。

#### 03 几何平均

```python
results["03_rank_geo_avg"] = np.sqrt((r1 + 1) * (r2 + 1)) - 1
```

将排名映射到 [1,2] 区间后取几何平均，再映射回 [0,1]。几何平均对较小值更敏感，两个模型都看好时得分更高。

#### 04 最大值融合

```python
results["04_rank_max"] = np.maximum(r1, r2)
```

取两个模型中评分较高的值，适合激进的策略。

#### 05 最小值融合

```python
results["05_rank_min"] = np.minimum(r1, r2)
```

取两个模型中评分较低的值，适合保守的策略。

#### 06 平方和平均

```python
results["06_rank_pow2"] = (r1**2 + r2**2) / 2
```

对排名进行平方后平均，突出高评分的股票（头部增强）。

#### 07 缩尾 Z-Score 平均

```python
results["07_winsor_zscore_avg"] = (get_zscore(get_winsorize(s1)) + get_zscore(get_winsorize(s2))) / 2
```

先对原始评分进行去极值处理，再标准化后平均，对异常值更稳健。

#### 08 Sigmoid 变换

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-(x - 0.5) * 8))

results["08_rank_sigmoid"] = (sigmoid(r1) + sigmoid(r2)) / 2
```

Sigmoid 函数将排名映射为 S 形曲线，拉开头部和尾部的差距。

#### 09 一致性加权

```python
diff = np.abs(r1 - r2)
results["09_consistency_weighted"] = ((r1 + r2) / 2) * (1 - 0.5 * diff)
```

当两个模型对某只股票的评分差异较大时，降低该股票的权重。共识越强，得分越高。

#### 10 离散分箱投票

```python
results["10_binned_voting"] = (np.floor(r1 * 10) + np.floor(r2 * 10)) / 2
```

将排名离散化为 10 个等级（0-9），取平均后映射回 [0,1]。

---

## 五、Sigmoid 函数可视化

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-(x - 0.5) * 8))
```

| 原始排名 | Sigmoid 输出 | 效果 |
|----------|--------------|------|
| 0.1 | ≈ 0.02 | 尾部压缩 |
| 0.3 | ≈ 0.12 | |
| 0.5 | 0.50 | 中点不变 |
| 0.7 | ≈ 0.88 | |
| 0.9 | ≈ 0.98 | 头部拉伸 |

---

## 六、输出结果

### 文件命名

```
{output_dir}/{序号}_{算法名称}.csv
```

**示例输出：**
```
fusion_xxx/
├── 01_rank_avg.csv
├── 02_zscore_avg.csv
├── 03_rank_geo_avg.csv
├── 04_rank_max.csv
├── 05_rank_min.csv
├── 06_rank_pow2.csv
├── 07_winsor_zscore_avg.csv
├── 08_rank_sigmoid.csv
├── 09_consistency_weighted.csv
└── 10_binned_voting.csv
```

### 输出格式

| 行（Index） | 列（Columns） | 说明 |
|-------------|---------------|------|
| 股票代码 | 日期 | 融合后的评分 |

---

## 七、使用示例

### 7.1 基本运行

```bash
python factor_fusion.py
```

### 7.2 自定义输入路径

```python
# 修改脚本中的路径
score_1_path = "/path/to/your/first_score.csv"
score_2_path = "/path/to/your/second_score.csv"
output_dir = "/path/to/output/directory"
```

### 7.3 融合更多模型

```python
# 扩展为三模型融合
r3 = get_rank(df3)
results["rank_avg_3models"] = (r1 + r2 + r3) / 3
```

### 7.4 加权平均

```python
# 自定义权重
w1, w2 = 0.6, 0.4
results["weighted_avg"] = r1 * w1 + r2 * w2
```

---

## 八、注意事项

### 8.1 数据格式

- 输入 CSV 必须为宽表格式（行=股票代码，列=日期）
- 索引和列名会自动排序对齐

### 8.2 内存使用

- 两个模型同时加载，内存占用约为单模型的两倍
- 建议内存 ≥ 16GB

### 8.3 算法选择建议

| 策略类型 | 推荐算法 |
|----------|----------|
| 稳健型 | Rank 平均、一致性加权 |
| 激进型 | 最大值融合、平方和平均 |
| 抗异常值 | 缩尾 Z-Score 平均 |
| 头部增强 | Sigmoid 变换、平方和平均 |

### 8.4 数值稳定性

```python
df_res.replace([np.inf, -np.inf], np.nan, inplace=True)
df_res.dropna(how="all", inplace=True)
```

- 自动处理无穷值
- 删除全为 NaN 的行

---

## 九、扩展指南

### 9.1 添加中位数融合

```python
results["11_rank_median"] = np.median(np.stack([r1, r2]), axis=0)
```

### 9.2 添加加权几何平均

```python
w1, w2 = 0.7, 0.3
results["12_weighted_geo"] = ((r1 + 1)**w1 * (r2 + 1)**w2) - 1
```

### 9.3 添加动态权重

```python
# 根据模型历史表现动态调整权重
ic1, ic2 = 0.05, 0.04  # 历史平均 IC
w1, w2 = ic1 / (ic1 + ic2), ic2 / (ic1 + ic2)
results["13_dynamic_weighted"] = r1 * w1 + r2 * w2
```

### 9.4 添加相关系数惩罚

```python
# 考虑模型相关性
corr = np.corrcoef(r1.stack(), r2.stack())[0, 1]
penalty = 1 - abs(corr) * 0.2
results["14_corr_penalty"] = ((r1 + r2) / 2) * penalty
```

### 9.5 保存为 Feather 格式

```python
# 替换 CSV 输出为 Feather（更快）
df_res.to_feather(f"{output_dir}/{name}.feather")
```

---

## 十、依赖项

```bash
pip install pandas numpy
```

| 依赖 | 用途 |
|------|------|
| `pandas` | 数据处理 |
| `numpy` | 数值计算 |
```