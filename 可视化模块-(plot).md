# 可视化模块 (`plot.py`)

## 概述

`plot.py` 是回测框架的可视化模块，负责生成策略回测结果的综合报告图表。该模块生成包含净值曲线、风格偏离、持仓分析、绩效表格和参数配置的多面板图表，为策略评估提供直观的可视化支持。

## 函数签名

```python
def plot(net_value_df, relative_net_value, info, strategy=None, scores_path=None, hold_style: pd.DataFrame = None):
    """
    生成回测结果综合报告图表

    Parameters
    ----------
    net_value_df : pd.DataFrame
        净值数据，包含 'strategy' 和 'zs' 两列
    relative_net_value : pd.Series
        超额净值曲线
    info : pd.Series
        绩效指标，由 analyse() 函数返回
    strategy : str, optional
        策略名称
    scores_path : list, optional
        评分文件路径（预留参数）
    hold_style : pd.DataFrame, optional
        持仓风格数据，包含行业偏离、市值偏离、风格偏离等

    Returns
    -------
    None
        图表保存为 PNG 文件
    """
```

---

## 图表布局

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                                    整体画布 (24×16)                                   │
├─────────────────────────────────────────────────────────────────┬───────────────────┤
│                                                                 │                   │
│                        1. 净值曲线                              │                   │
│                    (策略净值 + 基准净值 + 超额)                   │    综合绩效指标     │
│                                                                 │      表格          │
├───────────────────────────────┬─────────────────────────────────┤                   │
│                               │                                 │                   │
│    2. 市值偏离曲线             │    3. 持股数量/市值加权排名        │                   │
│                               │                                 │                   │
├───────────────────────────────┼─────────────────────────────────┤───────────────────┤
│                               │                                 │                   │
│    4. 成分股占比曲线           │    5. 换手率曲线                 │   分年度表现表格    │
│   (沪深300/中证500/...)       │                                 │                   │
│                               │                                 │                   │
├───────────────────────────────┴─────────────────────────────────┼───────────────────┤
│                                                                 │                   │
│                            (预留空间)                           │   回测参数表格     │
│                                                                 │                   │
└─────────────────────────────────────────────────────────────────┴───────────────────┘
                                      ↓
                              保存为 PNG 文件
```

---

## 一、样式配置

```python
STYLE = {
    "font_family": ["WenQuanYi Micro Hei", "SimHei", "DejaVu Sans"],
    "colors": {
        "strategy": "#1f77b4",   # 策略净值：深蓝
        "benchmark": "#7f7f7f",  # 基准净值：中性灰
        "excess": "#d62728",     # 超额净值：红色
        "grid": "#e0e0e0",       # 网格线：极浅灰
        "text_main": "#333333",  # 主文本：深灰
        "text_sub": "#666666",   # 次级文本：中灰
        "table_row_even": "#ffffff",   # 表格偶数行：白色
        "table_row_odd": "#f8f9fa",    # 表格奇数行：浅灰
        "border": "#818181",     # 边框：灰色
    },
    "font_size": {
        "title": 20,     # 主标题
        "subtitle": 18,  # 子标题
        "body": 16,      # 正文
        "small": 12,     # 小字号
    },
}
```

### 字体配置

```python
plt.rcParams["font.sans-serif"] = ["WenQuanYi Micro Hei", "SimHei", "DejaVu Sans"]
plt.rcParams["axes.unicode_minus"] = False
```

- 优先使用文泉驿微米黑（Linux 常见中文字体）
- 备选使用 SimHei（Windows）或 DejaVu Sans（英文）
- `axes.unicode_minus = False` 确保负号正常显示

---

## 二、辅助函数

### 2.1 `beautify_axis` - 坐标轴美化

```python
def beautify_axis(ax, title=None, fontsize=STYLE["font_size"]["title"]):
    """标准化图表样式"""
    if title:
        ax.set_title(title, fontsize=fontsize, fontweight="bold", 
                     color=STYLE["colors"]["text_main"], pad=10)
    
    # 设置网格
    ax.grid(True, which="major", linestyle="--", linewidth=0.5, 
            color=STYLE["colors"]["grid"], zorder=0)
    
    # 隐藏上右边框
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    ax.spines["left"].set_color(STYLE["colors"]["border"])
    ax.spines["bottom"].set_color(STYLE["colors"]["border"])
    
    # 刻度样式
    ax.tick_params(axis="both", which="major", 
                   labelsize=STYLE["font_size"]["small"], 
                   colors=STYLE["colors"]["text_sub"])
```

**功能：**
- 设置标题格式（粗体、指定颜色）
- 添加虚线网格
- 隐藏顶部和右侧边框（更简洁）
- 统一刻度样式

### 2.2 `draw_table_block` - 表格绘制

```python
def draw_table_block(fig, x, y, width, title, data_list, col_ratios, 
                     row_height=0.035, fontsize_title=STYLE["font_size"]["subtitle"]):
    """
    在 Figure 上绘制表格块

    Parameters
    ----------
    fig : matplotlib.figure.Figure
        画布对象
    x, y : float
        表格左上角坐标（相对坐标，0-1）
    width : float
        表格宽度（相对坐标）
    title : str
        表格标题
    data_list : list of list
        表格数据，第一行为表头
    col_ratios : list
        列宽比例，总和应为 1
    row_height : float
        行高（相对坐标）
    fontsize_title : int
        标题字号
    """
```

**功能特点：**
- 斑马纹行背景（交替颜色）
- 自动对齐：首列左对齐，其余右对齐（或根据列数智能判断）
- 顶部和底部边框线
- 行间分隔线

**对齐逻辑：**
```python
if len(col_ratios) == 4:
    # 4列模式（如绝对/相对指标并列）：奇数列左对齐，偶数列右对齐
    ha = "left" if j % 2 == 0 else "right"
else:
    # 其他模式：首列左对齐，其余右对齐
    ha = "left" if j == 0 else "right"
```

---

## 三、数据准备

### 3.1 净值数据处理

```python
plot_df = net_value_df.copy()
plot_df["超额"] = relative_net_value
plot_df = plot_df.ffill().fillna(1)  # 前向填充，缺失值补1
```

### 3.2 日期索引统一

```python
plot_df_index_dt = pd.to_datetime(plot_df.index)
hold_index_dt = pd.to_datetime(hold_style.index)

# 计算联合时间范围
combined = pd.Index(list(plot_df_index_dt) + list(hold_index_dt))
x_min = combined.min()
x_max = combined.max()
```

---

## 四、子图详解

### 4.1 子图1：净值曲线（主图）

**位置：** `gs[0, :]`（第一行，占满两列）

```python
plot_df.plot(ax=ax_main, color=[STYLE["colors"]["strategy"], 
                                  STYLE["colors"]["benchmark"], 
                                  STYLE["colors"]["excess"]], 
             linewidth=2, alpha=0.9)
```

**显示内容：**
- 策略净值（蓝色）
- 基准净值（灰色）
- 超额净值（红色）

**标题动态生成：**

| 模式 | 策略类型 | 标题后缀 |
|------|----------|----------|
| `APM_MODE` | solve | "早午盘" |
| `APM_MODE` | topn | "前 N / 早午盘" |
| `AFTERNOON_START` | solve | "午盘" |
| `AFTERNOON_START` | topn | "前 N / 午盘" |
| `CALL_START` | solve | "集合竞价" |
| `CALL_START` | topn | "前 N / 集合竞价" |
| 默认 | solve | "早盘" |
| 默认 | topn | "前 N / 早盘" |

### 4.2 子图2：市值偏离曲线

**位置：** `gs[1, 0]`（第二行第一列）

```python
cmvg_cols = [c for c in hold_style.columns if "cmvg" in c]
hold_style[cmvg_cols].plot(ax=ax_cmvg, linewidth=1.5, alpha=0.8)
```

**显示内容：** 各市值分组的持仓偏离（如大盘/中盘/小盘）

### 4.3 子图3：持股数量与市值加权排名

**位置：** `gs[1, 1]`（第二行第二列）

```python
mix_cols_1 = [c for c in [hold_num_col, amt_weighted_rank_col] if c in hold_style.columns]
hold_style[mix_cols_1].plot(ax=ax_holdnum, color=colors_hold[:len(mix_cols_1)], linewidth=1.5)
```

**显示内容：**
- 持股数量曲线（蓝色）
- 市值加权排名曲线（红色）

**图例显示平均值：**
```python
labels_1 = [f"{name} ({mean_map_1[c]:.2f})" for name, c in zip(["持股数量", "市值加权排名"], mix_cols_1)]
```

### 4.4 子图4：成分股占比

**位置：** `gs[2, 0]`（第三行第一列）

```python
mix_cols_2 = [c for c in mem_hold_col if c in hold_style.columns]  # 沪深300/中证500/中证1000/中证2000
hold_style[mix_cols_2].plot(ax=ax_mem, linewidth=1.5)
others = 1 - hold_style[mix_cols_2].sum(axis=1)  # 其他成分股占比
others.plot(ax=ax_mem, linewidth=1.5)
```

**显示内容：**
- 沪深300 持仓占比
- 中证500 持仓占比
- 中证1000 持仓占比
- 中证2000 持仓占比
- 其他股票占比（1 - 上述四项之和）

### 4.5 子图5：换手率曲线

**位置：** `gs[2, 1]`（第三行第二列）

```python
mix_cols_3 = [c for c in [turnover_col] if c in hold_style.columns]
hold_style[mix_cols_3].plot(ax=ax_turnover, color=colors_turn[:len(mix_cols_3)], linewidth=1.5)
```

**显示内容：** 每日换手率曲线

---

## 五、右侧表格详解

### 5.1 表格1：综合绩效指标

| 绝对指标 | 数值 | 相对指标 | 数值 |
|----------|------|----------|------|
| 年化收益 | XX.XX% | 超额年化收益 | XX.XX% |
| 年化波动 | XX.XX% | 超额年化波动 | XX.XX% |
| 夏普比率 | X.XXXX | 信息比率 | X.XXXX |
| 累计收益 | XX.XX% | 超额累计收益 | XX.XX% |
| 最大回撤 | XX.XX% | 超额最大回撤 | XX.XX% |
| 平均回撤 | XX.XX% | 超额平均回撤 | XX.XX% |
| 胜率(天) | XX.XX% | 超额胜率(天) | XX.XX% |

**数值格式化：**
- 比率类指标：`f"{av*100:.2f}%"`
- 夏普比率/信息比率：`f"{av:.4f}"`

### 5.2 表格2：分年度超额表现

| 年份 | 超额收益 | 超额波动 | 超额最大回撤 | 信息比率 |
|------|----------|----------|--------------|----------|
| 2023 | XX.X% | XX.X% | XX.X% | X.XX |
| 2024 | XX.X% | XX.X% | XX.X% | X.XX |

**数据来源：**
- `info["逐年超额年化收益"]`
- `info["逐年超额年化波动"]`
- `info["逐年超额最大回撤"]`
- `info["逐年信息比率"]`

### 5.3 表格3：回测参数配置

**APM 模式（早午盘）：**

| 限制参数 | 参数值 | 限制参数 | 参数值 |
|----------|--------|----------|--------|
| 行业限制(早盘) | 0.0200 | 换手率限制(早盘) | 0.3000 |
| 行业限制(午盘) | 0.0100 | 换手率限制(午盘) | 0.1500 |
| 市值限制 | 0.0300 | 个股持仓限制 | 0.1000 |
| 风格限制 | 0.0200 | 个股买入比例限制 | 0.8000 |
| 成分股持仓限制 | 0.5000 | | |

**非 APM 模式：**

| 限制参数 | 参数值 | 限制参数 | 参数值 |
|----------|--------|----------|--------|
| 行业限制 | 0.0200 | 换手率限制 | 0.3000 |
| 市值限制 | 0.0300 | 个股持仓限制 | 0.1000 |
| 风格限制 | 0.0200 | 个股买入比例限制 | 0.8000 |
| 成分股持仓限制 | 0.5000 | | |

---

## 六、文件保存

### 6.1 文件名后缀生成

```python
file_name_suffix = ""
if config.AFTERNOON_START:
    file_name_suffix += "_afternoon"
if config.CALL_START:
    file_name_suffix += "_call"
if config.TWAP_MODE:
    file_name_suffix += "_twap"
if config.CONTINUOUS_MODE:
    file_name_suffix += "_continuous"
```

### 6.2 保存路径

**Solve 策略：**
```python
png_path = f"{config.RESULT_PATH}/{strategy}{file_name_suffix}_trade_support{config.TRADE_SUPPORT}.png"
```

**TopN 策略：**
```python
png_path = f"{config.RESULT_PATH}/{config.STRATEGY_NAME}/{strategy}{file_name_suffix}_topn.png"
```

### 6.3 保存参数

```python
fig.savefig(png_path, format="png", bbox_inches="tight", pad_inches=0.2, dpi=150)
```

| 参数 | 值 | 说明 |
|------|-----|------|
| `format` | "png" | PNG 格式 |
| `bbox_inches` | "tight" | 自动裁剪白边 |
| `pad_inches` | 0.2 | 边距 |
| `dpi` | 150 | 分辨率（适合屏幕查看） |

---

## 七、使用示例

### 7.1 基本调用

```python
from src.plot import plot

# 准备数据
net_value_df = pd.DataFrame({
    "strategy": strategy_nav,
    "zs": benchmark_nav
})
relative_net_value = excess_nav
info = performance_metrics
hold_style = daily_style_deviation

# 生成图表
plot(
    net_value_df=net_value_df,
    relative_net_value=relative_net_value,
    info=info,
    strategy="my_strategy",
    hold_style=hold_style
)
```

### 7.2 配合回测使用

```python
# 在 run_backtest 中调用
if config.PLOT:
    plot(
        net_value_df=nv,
        relative_net_value=rel_nv,
        info=info,
        strategy=config.STRATEGY_NAME,
        scores_path=config.SCORES_PATH,
        hold_style=hold_style
    )
```

---

## 八、注意事项

### 8.1 中文字体支持

- 在 Linux 系统中需要安装文泉驿字体：`sudo apt install fonts-wqy-microhei`
- macOS 系统可能需要调整字体顺序
- Windows 系统会自动使用 SimHei

### 8.2 数据要求

- `hold_style` 必须为 DataFrame 且非空
- `net_value_df` 必须包含 `strategy` 和 `zs` 列
- 索引应为日期格式（字符串或 datetime）

### 8.3 表格高度自适应

```python
row_height = 0.035  # 相对坐标
total_height = len(data_list) * row_height
```

表格行数较多时可能超出画布，建议：
- 减少表格行数
- 调整 `row_height` 参数
- 调整画布 `bottom` 参数

### 8.4 性能考虑

- 使用 `plt.close(fig)` 释放内存
- 高 DPI（150）适合屏幕查看，如需打印可调整为 300

---

## 九、自定义扩展

### 9.1 添加新子图

```python
# 在 gs 中添加新位置
gs = fig.add_gridspec(4, 2, ...)  # 增加行数

# 添加新子图
ax_new = fig.add_subplot(gs[3, :])  # 第四行
```

### 9.2 修改颜色主题

```python
CUSTOM_COLORS = {
    "strategy": "#2ca02c",   # 绿色
    "benchmark": "#ff7f0e",  # 橙色
    "excess": "#9467bd",     # 紫色
}
STYLE["colors"].update(CUSTOM_COLORS)
```

### 9.3 添加水印

```python
fig.text(0.5, 0.5, "内部使用", fontsize=50, alpha=0.1, 
         ha="center", va="center", rotation=45)
```

### 9.4 导出为 PDF

```python
pdf_path = png_path.replace(".png", ".pdf")
fig.savefig(pdf_path, format="pdf", bbox_inches="tight")
```