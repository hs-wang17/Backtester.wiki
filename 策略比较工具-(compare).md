# 策略比较工具 (`compare.py`)

## 概述

`compare.py` 是一个策略结果比较工具，用于自动扫描多个回测结果目录，提取超额净值曲线，并生成策略对比图表。该工具特别适用于对比不同模型（如早盘 vs 午盘、不同周期）在同一时间段内的表现。

---

## 函数签名

### `plot_strategy_comparison()`

```python
def plot_strategy_comparison(file_paths, title, save_dir, date_str, support_type):
    """
    绘制策略超额净值比较图（交易日等距）

    Parameters
    ----------
    file_paths : list
        超额净值 CSV 文件路径列表
    title : str
        图表标题
    save_dir : str
        保存目录
    date_str : str
        日期字符串（用于文件名）
    support_type : int
        风控模型类型（5/7/8）
    """
```

### `main()`

```python
def main():
    """
    主函数：扫描目录、分组、生成比较图表
    """
```

---

## 一、核心功能

1. **目录扫描**：递归搜索指定目录下的所有 `*_rel_nv.csv` 文件
2. **日期提取**：从文件名中提取回测周期日期
3. **分组聚合**：按日期和风控模型类型分组
4. **图表生成**：绘制多策略超额净值对比曲线

---

## 二、文件扫描与分组

### 2.1 扫描目录配置

```python
target_dir_list = [
    "/home/haris/mymodel/backtests",           # 早盘策略(20日)
    "/home/haris/mymodel_noon/backtests",      # 午盘策略(20日)
    "/home/haris/mymodel_10/backtests",        # 早盘策略(10日)
    "/home/haris/mymodel_noon_10/backtests"    # 午盘策略(10日)
]

suffix = '_rel_nv.csv'  # 超额净值文件后缀
```

### 2.2 文件命名规则

```
{策略名称}_{评分日期}_period_{回测截止日期}_rel_nv.csv
```

**示例：**
- `solve_20251231_period_20240101_rel_nv.csv`
- `topn_20251231_period_20240101_rel_nv.csv`

### 2.3 按日期分组

```python
date_groups = defaultdict(list)

for path in result_files:
    filename = os.path.basename(path)
    if "period_" not in filename:
        continue
    # 提取回测截止日期（period_ 后的8位数字）
    date_str = filename.split('period_')[1][:8]
    date_groups[date_str].append(path)

latest_date = max(date_groups.keys())  # 取最新日期
latest_files = date_groups[latest_date]
```

### 2.4 按风控模型分类

```python
support_groups = {
    "support5": [],
    "support7": [],
    "support8": [],
}

for path in latest_files:
    if "trade_support5" in path:
        support_groups["support5"].append(path)
    elif "trade_support7" in path:
        support_groups["support7"].append(path)
    elif "trade_support8" in path:
        support_groups["support8"].append(path)
```

---

## 三、图表绘制逻辑

### 3.1 数据读取与对齐

```python
# 读取所有文件
for path in file_paths:
    df = pd.read_csv(path, index_col=0)
    df.index = pd.to_datetime(df.index.astype(str), format='%Y%m%d')
    df = df.sort_index()
    data_frames[label_name] = df
    start_dates.append(df.index[0])

# 找共同起点（最晚的开始日期）
latest_start_date = max(start_dates)

# 截断到共同起点并统一长度
for name, df in data_frames.items():
    df_sliced = df[df.index >= latest_start_date].copy()
    if not df_sliced.empty:
        min_len = min(min_len, len(df_sliced))
        sliced_dfs[name] = df_sliced

# 统一长度（防止 x 轴错位）
for name in sliced_dfs:
    sliced_dfs[name] = sliced_dfs[name].iloc[:min_len]
```

**对齐步骤：**
1. 所有曲线从共同的最晚起点开始
2. 截取相同长度，确保 x 轴完全对齐

### 3.2 归一化

```python
# 确保是 Series
if isinstance(df, pd.DataFrame):
    series = df.iloc[:, 0]
else:
    series = df

# 归一化到起点为 1
norm_nv = series / series.iloc[0]
```

### 3.3 等距横轴

```python
# 使用等距整数索引（交易日序号）
x = np.arange(len(norm_nv))

plt.plot(x, norm_nv, label=f"{label} ({norm_nv.iloc[-1]:.4f})", linewidth=1.5)
```

**为什么使用等距横轴？**
- 避免周末、节假日导致的日期不连续问题
- 确保多条曲线在相同 x 位置对应相同交易日序号

### 3.4 日期标签设置

```python
sample_df = list(sliced_dfs.values())[0]
dates = sample_df.index.strftime('%Y-%m-%d')
x = np.arange(len(dates))

step = max(len(dates) // 10, 1)  # 控制显示密度（最多显示10个标签）

plt.xticks(ticks=x[::step], labels=dates[::step], rotation=45)
```

---

## 四、图例标签

```python
legend_labels = [
    "早盘策略(20日)",
    "早盘策略(10日)",
    "午盘策略(20日)",
    "午盘策略(10日)"
]
```

**标签对应关系：**

| 索引 | 目录 | 标签 |
|------|------|------|
| 0 | `mymodel/backtests` | 早盘策略(20日) |
| 1 | `mymodel_10/backtests` | 早盘策略(10日) |
| 2 | `mymodel_noon/backtests` | 午盘策略(20日) |
| 3 | `mymodel_noon_10/backtests` | 午盘策略(10日) |

**图例显示最终净值：**
```python
label=f"{legend_labels[i]} ({norm_nv.iloc[-1]:.4f})"
# 示例：早盘策略(20日) (1.2345)
```

---

## 五、图表美化

```python
# 基准线 y=1
plt.axhline(y=1.0, color='black', linestyle='-', alpha=0.3)

# 标题与轴标签
plt.title(title, fontsize=14)
plt.xlabel('交易日', fontsize=12)
plt.ylabel('超额净值', fontsize=12)

# 图例（放置在右侧外部）
plt.legend(bbox_to_anchor=(1, 1), loc='upper left', fontsize=12)

# 网格
plt.grid(True)

# 紧凑布局
plt.tight_layout()
```

---

## 六、文件保存

### 6.1 保存路径

```python
save_path = os.path.join(save_dir, f"{date_str}_trade_support_{support_type}.pdf")
```

**示例：**
- `/home/haris/mymodel_compare/20240101_trade_support_5.pdf`
- `/home/haris/mymodel_compare/20240101_trade_support_7.pdf`
- `/home/haris/mymodel_compare/20240101_trade_support_8.pdf`

### 6.2 保存参数

```python
plt.savefig(save_path, dpi=300, bbox_inches='tight')
```

| 参数 | 值 | 说明 |
|------|-----|------|
| `dpi` | 300 | 高清分辨率 |
| `bbox_inches` | `'tight'` | 自动裁剪白边 |

---

## 七、使用示例

### 7.1 直接运行

```bash
cd /home/haris/mymodel_compare
python compare.py
```

### 7.2 自定义目录

```python
# 修改目标目录
target_dir_list = [
    "/path/to/your/backtest/results_1",
    "/path/to/your/backtest/results_2",
    "/path/to/your/backtest/results_3",
]

# 运行比较
main()
```

### 7.3 单独调用绘图函数

```python
from compare import plot_strategy_comparison

file_paths = [
    "/path/to/strategy1_rel_nv.csv",
    "/path/to/strategy2_rel_nv.csv",
    "/path/to/strategy3_rel_nv.csv",
]

plot_strategy_comparison(
    file_paths=file_paths,
    title="策略超额净值比较",
    save_dir="./comparison",
    date_str="20240101",
    support_type=5
)
```

---

## 八、输出示例

### 控制台输出

```
所有曲线统一从 2024-01-01 开始
图表已保存到: /home/haris/mymodel_compare/20240101_trade_support_5.pdf
图表已保存到: /home/haris/mymodel_compare/20240101_trade_support_7.pdf
图表已保存到: /home/haris/mymodel_compare/20240101_trade_support_8.pdf
```

### 图表内容

- X 轴：等距交易日序号（带日期标签）
- Y 轴：超额净值（起点归一化为 1）
- 多条曲线：不同策略的超额净值走势
- 图例：策略名称 + 最终净值
- 基准线：y=1（表示与基准持平）

---

## 九、注意事项

### 9.1 文件命名要求

- 文件名必须包含 `period_` 关键字
- 日期格式必须为 8 位数字（YYYYMMDD）
- 文件后缀必须为 `_rel_nv.csv`

### 9.2 数据格式要求

- CSV 文件必须包含日期索引
- 索引格式必须能被 `pd.to_datetime` 解析
- 文件应包含单列超额净值数据

### 9.3 中文字体

- Linux 系统需要安装文泉驿字体
- Windows 系统可能需要修改字体配置

### 9.4 目录结构

建议的目录结构：
```
mymodel/
├── backtests/
│   ├── solve_20251231_period_20240101_rel_nv.csv
│   └── ...
mymodel_noon/
├── backtests/
│   ├── solve_20251231_period_20240101_rel_nv.csv
│   └── ...
mymodel_10/
├── backtests/
│   └── ...
mymodel_noon_10/
├── backtests/
│   └── ...
```

---

## 十、扩展指南

### 10.1 添加更多策略

```python
# 添加新目录
target_dir_list.append("/path/to/new_strategy/backtests")

# 更新图例标签
legend_labels = [
    "早盘策略(20日)",
    "早盘策略(10日)",
    "午盘策略(20日)",
    "午盘策略(10日)",
    "新策略"  # 新增
]
```

### 10.2 修改图表样式

```python
# 自定义颜色
colors = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd']

for i, (name, df) in enumerate(sliced_dfs.items()):
    plt.plot(x, norm_nv, color=colors[i % len(colors)], linewidth=1.5)
```

### 10.3 输出统计信息

```python
# 计算各策略的最终超额收益
for name, df in sliced_dfs.items():
    final_value = df.iloc[-1, 0] if isinstance(df, pd.DataFrame) else df.iloc[-1]
    max_value = df.max().max() if isinstance(df, pd.DataFrame) else df.max()
    print(f"{name}: 最终={final_value:.4f}, 最大={max_value:.4f}")
```

### 10.4 添加回撤图

```python
# 计算回撤
def calculate_drawdown(nav):
    cummax = nav.cummax()
    drawdown = (nav - cummax) / cummax
    return drawdown

# 绘制回撤子图
fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 8))
# 净值曲线在 ax1，回撤曲线在 ax2
```

### 10.5 添加滚动统计

```python
# 计算滚动年化收益
rolling_returns = norm_nv.pct_change().rolling(250).mean() * 250
plt.plot(x, rolling_returns, label='滚动年化收益')
```

---

## 十一、常见问题

### Q1: 为什么图表中曲线没有对齐？

**原因：** 不同回测的日期范围不同。  
**解决：** 工具会自动截取共同起点并统一长度，确保对齐。

### Q2: 如何添加更多的比较策略？

**解决：** 将新策略的结果文件放入扫描目录，或添加新的目录到 `target_dir_list`。

### Q3: 中文标签显示为方框？

**解决：** 安装中文字体或修改 `plt.rcParams` 中的字体设置。

### Q4: 图表保存为 PNG 而不是 PDF？

**修改：** 将 `save_path` 的后缀从 `.pdf` 改为 `.png`。