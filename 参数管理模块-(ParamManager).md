# 参数管理模块 (`ParamManager`)

## 概述

`ParamManager` 是超参数优化系统的核心管理模块，负责定义、存储、加载和更新回测系统的风控参数。该模块使用 `dataclass` 定义参数结构，提供参数范围定义、参数设置、持久化存储等功能。

---

## 一、数据类定义

### `HyperParams` 数据类

```python
@dataclass
class HyperParams:
    CITIC_LIMIT: float = 0.06      # 行业限制 (范围0-2)
    CMVG_LIMIT: float = 0.2        # 市值限制 (范围0-2)
    STK_HOLD_LIMIT: float = 0.0106 # 个股持仓限制 (范围0-0.02)
    OTHER_LIMIT: float = 1.08      # 其他指标限制 (范围0-2)
    STK_BUY_R: float = 0.0072      # 个股买入比例 (范围0.001-0.02)
    TURN_MAX: float = 0.09         # 换手率限制 (范围0.03-0.2)
    MEM_HOLD: float = 0.0          # 成分股持仓限制 (范围0-0.4)
```

### 参数说明

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `CITIC_LIMIT` | float | 0.06 | 中信行业偏离限制 |
| `CMVG_LIMIT` | float | 0.2 | 市值偏离限制 |
| `STK_HOLD_LIMIT` | float | 0.0106 | 单只个股最大持仓比例 |
| `OTHER_LIMIT` | float | 1.08 | 风格因子偏离限制 |
| `STK_BUY_R` | float | 0.0072 | 单只个股单日最大买入比例 |
| `TURN_MAX` | float | 0.09 | 单日最大换手率 |
| `MEM_HOLD` | float | 0.0 | 成分股最低持仓比例 |

---

## 二、参数管理器类

### 类签名

```python
class ParamManager:
    """超参数管理器 - 用于组合优化"""

    def __init__(self, param_file: str = None):
        """
        Parameters
        ----------
        param_file : str, optional
            参数文件路径，默认自动生成
        """
```

### 实例属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `param_file` | str | 参数存储文件路径 |
| `params` | HyperParams | 当前参数实例 |
| `eps` | float | 边界容差（1e-8） |
| `param_ranges` | dict | 各参数的搜索范围 |

---

## 三、参数范围定义

### 3.1 范围定义逻辑

```python
self.eps = 1e-8  # 边界容差，避免触及边界

if config.TRADE_SUPPORT == 5:
    self.param_ranges = {
        "CITIC_LIMIT": (self.eps, 2.0 - self.eps),      # 0 ~ 2
        "CMVG_LIMIT": (self.eps, 2.0 - self.eps),       # 0 ~ 2
        "STK_HOLD_LIMIT": (0.001 + self.eps, 0.02 - self.eps),  # 0.1% ~ 2%
        "OTHER_LIMIT": (self.eps, 2.0 - self.eps),      # 0 ~ 2
        "STK_BUY_R": (0.001 + self.eps, 0.02 - self.eps),      # 0.1% ~ 2%
        "TURN_MAX": (0.03 + self.eps, 0.2 - self.eps),  # 3% ~ 20%
        "MEM_HOLD": (self.eps, 0.4 - self.eps),         # 0 ~ 40%
    }
elif config.TRADE_SUPPORT == 7:
    self.param_ranges = {
        "CITIC_LIMIT": (self.eps, 0.5 - self.eps),      # 0 ~ 0.5
        "CMVG_LIMIT": (self.eps, 0.5 - self.eps),       # 0 ~ 0.5
        "STK_HOLD_LIMIT": (0.001 + self.eps, 0.02 - self.eps),  # 0.1% ~ 2%
        "OTHER_LIMIT": (self.eps, 0.5 - self.eps),      # 0 ~ 0.5
        "STK_BUY_R": (0.001 + self.eps, 0.02 - self.eps),      # 0.1% ~ 2%
        "TURN_MAX": (0.03 + self.eps, 0.2 - self.eps),  # 3% ~ 20%
        "MEM_HOLD": (self.eps, 0.4 - self.eps),         # 0 ~ 40%
    }
```

### 3.2 风控模型参数范围对比

| 参数 | TRADE_SUPPORT=5 | TRADE_SUPPORT=7 |
|------|-----------------|-----------------|
| `CITIC_LIMIT` | 0 ~ 2.0 | 0 ~ 0.5 |
| `CMVG_LIMIT` | 0 ~ 2.0 | 0 ~ 0.5 |
| `OTHER_LIMIT` | 0 ~ 2.0 | 0 ~ 0.5 |
| `STK_HOLD_LIMIT` | 0.1% ~ 2% | 0.1% ~ 2% |
| `STK_BUY_R` | 0.1% ~ 2% | 0.1% ~ 2% |
| `TURN_MAX` | 3% ~ 20% | 3% ~ 20% |
| `MEM_HOLD` | 0 ~ 40% | 0 ~ 40% |

**说明：** 5因子模型的范围更大，因为因子值本身范围较大；7因子模型经过残差化处理，因子值范围较小。

---

## 四、核心方法

### 4.1 `set_params()` - 设置参数

```python
def set_params(self, params_dict: Dict[str, float]):
    """从字典更新参数"""
    for key, value in params_dict.items():
        if hasattr(self.params, key):
            setattr(self.params, key, value)
```

**使用示例：**
```python
param_manager.set_params({
    "CITIC_LIMIT": 0.05,
    "CMVG_LIMIT": 0.30,
    "STK_HOLD_LIMIT": 0.01
})
```

### 4.2 `get_param_dict()` - 获取参数字典

```python
def get_param_dict(self) -> Dict[str, float]:
    """获取当前参数（字典格式）"""
    return asdict(self.params)
```

**返回示例：**
```python
{
    "CITIC_LIMIT": 0.06,
    "CMVG_LIMIT": 0.2,
    "STK_HOLD_LIMIT": 0.0106,
    "OTHER_LIMIT": 1.08,
    "STK_BUY_R": 0.0072,
    "TURN_MAX": 0.09,
    "MEM_HOLD": 0.0
}
```

### 4.3 `save_params()` - 保存参数

```python
def save_params(self, info: Dict[str, Any] = None):
    """保存参数和绩效信息到 JSON 文件"""
    data = {
        "params": self.get_param_dict(),
        "info": info or {}
    }
    
    # 确保目录存在
    file_dir = os.path.dirname(self.param_file)
    if file_dir and not os.path.exists(file_dir):
        os.makedirs(file_dir, exist_ok=True)
    
    # 写入文件
    with open(self.param_file, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=4, ensure_ascii=False)
    
    print(f"参数已保存到 {self.param_file}")
```

**保存文件格式：**
```json
{
    "params": {
        "CITIC_LIMIT": 0.0587,
        "CMVG_LIMIT": 0.2983,
        "STK_HOLD_LIMIT": 0.0095,
        "OTHER_LIMIT": 0.7156,
        "STK_BUY_R": 0.0132,
        "TURN_MAX": 0.0794,
        "MEM_HOLD": 0.2123
    },
    "info": {
        "信息比率": 0.8923,
        "超额年化收益": 0.1256,
        "超额年化波动": 0.0943,
        "优化时间": "2024-01-15T10:30:00"
    }
}
```

### 4.4 `load_params()` - 加载参数

```python
def load_params(self):
    """从文件加载参数"""
    if os.path.exists(self.param_file):
        with open(self.param_file, "r", encoding="utf-8") as f:
            data = json.load(f)
        self.set_params(data["params"])
        print(f"参数已从 {self.param_file} 加载")
        return data.get("info", {})
    return None
```

---

## 五、文件路径生成

```python
self.param_file = os.path.join(
    os.path.dirname(os.path.abspath(__file__)),
    "../para_optimizer_gp/results/",
    f"optimal_params_trade_support{config.TRADE_SUPPORT}.json"
)
self.param_file = os.path.abspath(self.param_file)
```

**示例路径：**
- `TRADE_SUPPORT=5` → `.../para_optimizer_gp/results/optimal_params_trade_support5.json`
- `TRADE_SUPPORT=7` → `.../para_optimizer_gp/results/optimal_params_trade_support7.json`

---

## 六、使用示例

### 6.1 基本使用

```python
from src.param_manager import ParamManager
import src.config as config

# 初始化参数管理器
config.TRADE_SUPPORT = 5
param_manager = ParamManager()

# 查看当前参数
print(param_manager.get_param_dict())
# 输出: {'CITIC_LIMIT': 0.06, 'CMVG_LIMIT': 0.2, ...}

# 更新参数
param_manager.set_params({
    "CITIC_LIMIT": 0.08,
    "TURN_MAX": 0.12
})

# 保存参数
param_manager.save_params(info={"信息比率": 0.85})

# 加载之前保存的参数
param_manager.load_params()
```

### 6.2 与配置文件集成

```python
# 将 ParamManager 的参数同步到 config
param_manager.set_params({
    "CITIC_LIMIT": 0.05,
    "CMVG_LIMIT": 0.25,
    "STK_HOLD_LIMIT": 0.01,
    "OTHER_LIMIT": 0.50,
    "STK_BUY_R": 0.015,
    "TURN_MAX": 0.08,
    "MEM_HOLD": 0.20
})

import src.config as config
config.CITIC_LIMIT = param_manager.params.CITIC_LIMIT
config.CMVG_LIMIT = param_manager.params.CMVG_LIMIT
config.STK_HOLD_LIMIT = param_manager.params.STK_HOLD_LIMIT
# ... 同步其他参数
```

### 6.3 获取参数范围用于优化

```python
# 获取参数范围
ranges = param_manager.param_ranges
print(f"CITIC_LIMIT 范围: {ranges['CITIC_LIMIT']}")

# 用于 skopt 搜索空间
from skopt.space import Real
space = [
    Real(*ranges["CITIC_LIMIT"], name="CITIC_LIMIT"),
    Real(*ranges["CMVG_LIMIT"], name="CMVG_LIMIT"),
    # ...
]
```

### 6.4 批量参数对比

```python
# 测试多组参数
param_sets = [
    {"CITIC_LIMIT": 0.04, "TURN_MAX": 0.06},
    {"CITIC_LIMIT": 0.06, "TURN_MAX": 0.09},
    {"CITIC_LIMIT": 0.08, "TURN_MAX": 0.12},
]

results = []
for params in param_sets:
    param_manager.set_params(params)
    # 运行回测...
    results.append({"params": params, "ir": ir})
```

---

## 七、边界值处理

### 7.1 容差设计

```python
self.eps = 1e-8  # 极小值，避免触及边界
```

**目的：**
- 防止优化器选择边界值（可能导致数值不稳定）
- 保持参数在有效范围内

### 7.2 范围示例

```python
# TRADE_SUPPORT=5
"CITIC_LIMIT": (1e-8, 2.0 - 1e-8)      # 实际范围: 0.00000001 ~ 1.99999999

# TRADE_SUPPORT=7
"CITIC_LIMIT": (1e-8, 0.5 - 1e-8)      # 实际范围: 0.00000001 ~ 0.49999999

# 个股持仓限制（有下界）
"STK_HOLD_LIMIT": (0.001 + 1e-8, 0.02 - 1e-8)  # 实际范围: 0.00100001 ~ 0.01999999
```

---

## 八、注意事项

### 8.1 参数同步

- `ParamManager` 的参数独立于 `config.py`
- 需要手动同步两者才能影响回测
- 建议在回测函数开始时调用 `sync_to_config()`

### 8.2 文件覆盖

- `save_params()` 会覆盖同名文件
- 建议不同优化任务使用不同 `param_file`

### 8.3 线程安全

- 当前实现非线程安全
- 多线程优化需使用独立实例

### 8.4 默认值来源

默认值与 `config.py` 中的 TRADE_SUPPORT=5 参数保持一致：
- `CITIC_LIMIT = 0.06`
- `CMVG_LIMIT = 0.2`
- `STK_HOLD_LIMIT = 0.0106`
- `OTHER_LIMIT = 1.08`
- `STK_BUY_R = 0.0072`
- `TURN_MAX = 0.09`
- `MEM_HOLD = 0.0`

---

## 九、扩展指南

### 9.1 添加新参数

```python
# 1. 在 HyperParams 中添加
@dataclass
class HyperParams:
    # ... 现有参数
    NEW_PARAM: float = 0.5

# 2. 在 param_ranges 中添加
self.param_ranges["NEW_PARAM"] = (0.0, 1.0)

# 3. 在 set_params 中自动处理（已有 hasattr 检查）
```

### 9.2 支持不同风控模型

```python
elif config.TRADE_SUPPORT == 8:
    self.param_ranges = {
        "CITIC_LIMIT": (self.eps, 0.3 - self.eps),
        "CMVG_LIMIT": (self.eps, 0.3 - self.eps),
        # ... 其他参数
    }
```

### 9.3 参数验证

```python
def validate_params(self):
    """验证参数是否在有效范围内"""
    for key, value in self.get_param_dict().items():
        if key in self.param_ranges:
            low, high = self.param_ranges[key]
            if not (low <= value <= high):
                raise ValueError(f"参数 {key}={value} 超出范围 [{low}, {high}]")
```

### 9.4 参数历史记录

```python
class ParamManager:
    def __init__(self):
        self.history = []
    
    def save_params(self, info=None):
        self.history.append({
            "timestamp": datetime.now().isoformat(),
            "params": self.get_param_dict(),
            "info": info
        })
```