# 📊 量化回测框架 Wiki

## 🚀 项目简介

本框架是一个专业级的 **A股量化回测系统**，支持多因子模型、组合优化、风险控制和绩效分析等完整功能。框架采用模块化设计，支持单时段、多时段连续交易等多种回测模式，并集成了贝叶斯超参数优化工具。

---

## 📚 快速导航

| 章节 | 链接 | 说明 |
|:---|:---|:---|
| 📖 **核心模块文档** | [核心模块](#-核心模块文档) | 账户、策略、优化器等核心模块详解 |
| 🔧 **回测引擎文档** | [回测引擎](#-回测引擎文档) | 各模式回测函数详细说明 |
| 🛠️ **工具模块文档** | [工具模块](#️-工具模块文档) | 可视化、参数管理、优化器等 |
| 📊 **预处理脚本文档** | [预处理脚本](#-预处理脚本文档) | 数据预处理工具说明 |
| 🚀 **快速开始** | [快速开始](#-快速开始) | 环境配置和运行示例 |
| 📈 **性能指标** | [性能指标](#-性能指标) | 回测评估指标体系 |

---

## 📖 核心模块文档

| 模块 | 链接 | 功能描述 |
|:---|:---|:---|
| 💰 账户管理 | [`account`](account) | 股票对象 (`stk`) 和账户类 (`account`)，管理持仓、资金、交易执行 |
| 📉 绩效分析 | [`analysis`](analysis) | 计算年化收益、夏普比率、信息比率、最大回撤等指标 |
| 🎯 策略模块 | [`strategy`](strategy) | 优化求解策略 (`solve`) 和 TopN 选股策略 (`topn`) |
| 🔧 组合优化 | [`portfolio_optimizer`](portfolio_optimizer) | 基于 CVXPY 的投资组合优化，支持行业/市值/风格约束 |
| ⚙️ 配置管理 | [`config`](config) | 统一管理所有回测参数和路径配置 |
| 🛠️ 工具函数 | [`utils`](utils) | 数据加载、缓存管理、风控因子获取等通用函数 |

---

## 🔧 回测引擎文档

| 模块 | 链接 | 功能描述 |
|:---|:---|:---|
| 🕐 单时段回测 | [`run_backtest`](run_backtest) | 标准单时段回测（全天或午盘） |
| 🌅 早午盘回测 | [`run_backtest_apm`](run_backtest_apm) | 上午 + 午盘两段交易，使用独立评分 |
| 🔄 两段连续回测 | [`run_backtest_continuous`](run_backtest_continuous) | 日内连续两段交易，动态调整评分 |
| ⚡ 多段连续回测 | [`run_backtest_continuous_general`](run_backtest_continuous_general) | 支持 N 段连续交易（如每 5 分钟一段） |
| 🚀 主入口脚本 | [`run`](run) | 统一入口，支持所有回测模式 |
| ⚡ 优化入口脚本 | [`run_optimization`](run_optimization) | 超参数优化统一入口 |

---

## 🛠️ 工具模块文档

| 模块 | 链接 | 功能描述 |
|:---|:---|:---|
| 📊 可视化 | [`plot`](plot) | 生成净值曲线、风格偏离、持仓分析等综合报告 |
| 🎛️ 参数管理 | [`param_manager`](param_manager) | 超参数存储、加载和管理 |
| 🧠 超参数优化器 | [`hyperparameter_optimizer`](hyperparameter_optimizer) | 贝叶斯优化搜索最优参数 |
| 🔀 策略比较 | [`compare`](compare) | 多策略超额净值对比 |
| 🔗 因子融合 | [`fusion`](fusion) | 10+ 种算法融合多模型评分 |
| 🔬 因子分析 | [`scores_analysis`](scores_analysis) | IC 分析、分位数组合收益、因子分布图 |

---

## 📊 预处理脚本文档

| 模块 | 链接 | 功能描述 |
|:---|:---|:---|
| 📈 VWAP/TWAP 计算 | [`update_vwap_twap`](update_vwap_twap) | 从分钟数据计算各时段 VWAP/TWAP |
| 🛡️ 5因子数据生成 | [`update_trade_support5`](update_trade_support5) | 生成 5 因子风控模型数据 |
| 🛡️ 7因子数据生成 | [`update_trade_support7`](update_trade_support7) | 生成 7 因子风控模型数据 |
| 🔬 因子分析报告 | [`factor_analysis`](factor_analysis) | 因子评分全面分析报告 |

---

## 📁 项目结构

```
backtester/
│
├── 📂 src/                          # 核心源码目录
│   ├── 📄 account.py                # 账户管理 & 股票对象
│   ├── 📄 analysis.py               # 绩效分析
│   ├── 📄 backtest.py               # 单时段回测
│   ├── 📄 backtest_apm.py           # 早午盘分段回测
│   ├── 📄 backtest_continuous.py    # 连续两段回测
│   ├── 📄 backtest_continuous_general.py  # 通用多段回测
│   ├── 📄 config.py                 # 配置文件
│   ├── 📄 strategy.py               # 策略模块（solve/topn）
│   ├── 📄 portfolio_optimizer.py    # 组合优化器
│   ├── 📄 utils.py                  # 工具函数
│   ├── 📄 plot.py                   # 可视化模块
│   ├── 📄 param_manager.py          # 参数管理
│   ├── 📄 optimizer.py              # 超参数优化器
│   ├── 📄 compare.py                # 策略比较工具
│   ├── 📄 fusion.py                 # 因子融合
│   ├── 📄 scores_analysis.py        # 因子分析
│   ├── 📄 update_trade_support5.py  # 5因子数据生成
│   ├── 📄 update_trade_support7.py  # 7因子数据生成
│   └── 📄 update_vwap_twap.py       # VWAP/TWAP 计算
│
├── 📂 archive/                      # 归档文件
├── 📂 barra/                        # Barra 因子数据
├── 📂 data/                         # 回测数据目录
├── 📂 docs/                         # 文档目录
├── 📂 etf/                          # ETF 相关数据
├── 📂 image/                        # 图片资源
├── 📂 para_optimizer_bo/            # 贝叶斯优化结果
├── 📂 para_optimizer_ef/            # 有效前沿优化结果
├── 📂 para_optimizer_gp/            # 高斯过程优化结果
├── 📂 scripts/                      # 预处理脚本
├── 📂 temp/                         # 临时文件
│
├── 📄 .gitignore                    # Git 忽略文件
├── 📄 CHANGELOG                     # 版本更新日志
├── 📄 CONTRIBUTING.md               # 贡献指南
├── 📄 LICENSE                       # 开源许可证
├── 📄 run.py                        # 🚀 主入口脚本
└── 📄 run_optimization.py           # ⚙️ 超参数优化入口
```

---

## 🚀 快速开始

### 📋 环境要求

- Python 3.8+
- 依赖包：`pandas`, `numpy`, `cvxpy`, `matplotlib`, `scikit-optimize`, `pyarrow`

### 📦 安装依赖

```bash
pip install pandas numpy cvxpy matplotlib scikit-optimize pyarrow tqdm
```

### ⚙️ 配置文件

编辑 `src/config.py`，设置数据路径和回测参数：

```python
# 数据路径
DATA_PATH = "/path/to/your/data"
RESULT_PATH = "/path/to/results"
DAILY_DATA_PATH = "/path/to/daily_data"

# 回测参数
INITIAL_MONEY = 10000000      # 初始资金 1000万
STRATEGY = "solve"             # 策略类型 (solve / topn)
TRADE_SUPPORT = 5              # 风控模型 (5 / 7 / 8)
PLOT = True                    # 是否输出图表
```

### 🏃 运行回测

```bash
# 基础回测
python run.py --scores_path /path/to/scores.csv --trade_support 5

# 午盘模式
python run.py --scores_path /path/to/scores.csv --trade_support 5 --afternoon_start True

# 早午盘分段模式
python run.py --scores_path /path/to/am_scores.csv --noon_scores_path /path/to/pm_scores.csv --trade_support 7 --apm_mode True

# TopN 策略
python run.py --scores_path /path/to/scores.csv --trade_support 5 --strategy topn --tot_hold_num 50
```

### ⚡ 超参数优化

```bash
python run_optimization.py --scores_path /path/to/scores.csv --trade_support 5 --n_calls 50
```

---

## 📊 回测模式对比

| 模式 | 触发参数 | 交易时段 | 评分来源 | 适用场景 |
|:---|:---|:---|:---|:---|
| 单时段 | 默认 | 全天 1 次 | 单一评分 | 低频策略 |
| 午盘 | `--afternoon_start True` | 午盘 1 次 | 单一评分 | 午盘交易 |
| 早午盘 | `--apm_mode True` | 上午 + 午盘 | 两套独立评分 | 中频策略 |
| 两段连续 | `--continuous_mode True` | 连续 2 段 | 单一评分 + 动态调整 | 日内策略 |
| 多段连续 | `--continuous_general_mode True` | N 段连续 | 单一评分 + 连续调整 | 高频策略 |

---

## 🎯 风控模型说明

| 模型 | `TRADE_SUPPORT` | 因子类型 | 适用场景 |
|:---|:---|:---|:---|
| 5 因子 | `5` | 行业 + 市值 + 3 风格 | 标准风控 |
| 7 因子 | `7` | 行业 + 市值 + 5 风格 | 精细化风控 |
| Barra | `8` | Barra 多因子 | 机构级风控 |

---

## 📈 绩效指标说明

| 指标 | 说明 |
|:---|:---|
| 📊 **年化收益** | 策略的年化收益率 |
| 📉 **年化波动** | 策略收益的年化标准差 |
| ⭐ **夏普比率** | 风险调整后收益（越高越好） |
| 📉 **最大回撤** | 历史上最大亏损幅度 |
| 📈 **信息比率** | 超额收益的风险调整指标 |
| 🎯 **胜率** | 盈利交易日的占比 |
| 📊 **IC / RankIC** | 因子预测能力指标 |

---

## 📂 结果输出

回测完成后，系统会在 `RESULT_PATH` 目录下生成以下文件：

| 文件 | 说明 |
|:---|:---|
| `*_hold_df.csv` | 每日持仓明细 |
| `*_rel_nv.csv` | 超额净值曲线 |
| `*.png` / `*.pdf` | 综合绩效图表 |
| `optimal_params_*.json` | 最优参数组合 |
| `optimization_history_*.json` | 优化历史记录 |

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！请参考 [CONTRIBUTING.md](https://github.com/hs-wang17/Backtester/blob/main/CONTRIBUTING.md) 了解详细信息。

---

## 📄 许可证

本项目基于 [LICENSE](https://github.com/hs-wang17/Backtester/blob/main/LICENSE) 开源许可证。