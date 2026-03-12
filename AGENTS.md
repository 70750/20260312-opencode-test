# AGENTS.md - VeighNa 开发指南

本文档为在 VeighNa 量化交易框架上工作的智能体提供指南和命令。

## 项目概述

VeighNa 是一个基于 Python 的开源量化交易系统开发框架。项目使用：
- **构建系统**：hatchling
- **Python 版本**：3.10+
- **类型检查**：mypy
- **代码检查**：ruff
- **测试框架**：pytest

---

## 构建、lint 和测试命令

### 安装

```bash
# 以开发模式安装包
pip install -e .

# 安装开发依赖（包含类型存根等）
pip install -e ".[dev]"
```

### 运行测试

```bash
# 运行所有测试
pytest

# 运行单个测试文件
pytest tests/test_alpha101.py

# 运行特定的测试类
pytest tests/test_alpha101.py::TestAlpha101

# 运行特定的测试函数
pytest tests/test_alpha101.py::TestAlpha101::test_alpha1

# 详细输出
pytest -v

# 运行匹配模式的测试
pytest -k "test_alpha"
```

### 代码检查和格式化

```bash
# 使用 ruff 检查代码风格
ruff check .

# 自动修复问题
ruff check --fix .

# 使用 autopep8 格式化代码（符合 PEP8 标准）
autopep8 --in-place --recursive .

# 使用 mypy 进行类型检查
mypy vnpy

# 对特定文件进行类型检查
mypy vnpy/trader/object.py
```

### 构建

```bash
# 构建包
pip install build
python -m build

# 构建 wheel
pip install hatchling
hatchling build
```

---

## 代码风格指南

### 命名规范

- **类名**：帕斯卡命名法（PascalCase）（如 `class TickData`、`class BaseGateway`）
- **函数/方法/参数/变量**：蛇形命名法（snake_case）（如 `def connect()`、`self.gateway_name`）
- **常量**：全大写蛇形命名法（UPPER_SNAKE_CASE）（如 `DEFAULT_PATH`、`INFO`）
- **私有成员**：以下划线开头（如 `_get_trader_dir`）

```python
DEFAULT_PATH = "/tmp/VeighNa/"

class ClassA:
    def __init__(self, arg_one: int, arg_two: str):
        if arg_two is None:
            arg_two = DEFAULT_PATH
        self.property_one = arg_one
        variable_one = "some string"
```

### 类型注解

项目使用严格的类型检查。所有函数必须有类型注解：

```python
# 必须：参数类型和返回类型
def connect(self, setting: dict) -> None:
    ...

# 使用 | 表示联合类型（Python 3.10+）
gateway_name: str | None = None

# 使用 None 代替 Optional（现代类型提示）
def __post_init__(self) -> None:
    self.vt_symbol: str = f"{self.symbol}.{self.exchange.value}"
```

### 导入组织

按以下顺序组织导入，各组之间用空行分隔：

```python
# 标准库
import os
import sys
from abc import ABC, abstractmethod
from datetime import datetime
from typing import TypeVar

# 第三方包
import numpy as np
import pandas as pd
from vnpy.event import Event, EventEngine

# 本地应用导入
from .app import BaseApp
from .event import EVENT_TICK, EVENT_ORDER
from .object import TickData, OrderData
from .constant import Direction, Exchange
```

### 文档字符串

所有类和函数必须使用三引号包含文档字符串：

```python
@dataclass
class TickData(BaseData):
    """
    Tick 数据包含以下信息：
        * 市场最新成交
        * 订单簿快照
        * 日内市场统计
    """

    symbol: str
    exchange: Exchange
    datetime: Datetime
    # ...
```

### 数据类

使用 `@dataclass` 装饰器定义数据对象：

```python
from dataclasses import dataclass, field
from datetime import datetime as Datetime

@dataclass
class OrderData(BaseData):
    symbol: str
    exchange: Exchange
    orderid: str

    type: OrderType = OrderType.LIMIT
    direction: Direction | None = None
    price: float = 0
    volume: float = 0

    def __post_init__(self) -> None:
        self.vt_symbol: str = f"{self.symbol}.{self.exchange.value}"
```

### 枚举

使用 Python 的 `Enum` 类定义常量：

```python
from enum import Enum

class Direction(Enum):
    LONG = _("多")
    SHORT = _("空")
    NET = _("净")

class Exchange(Enum):
    CFFEX = "CFFEX"
    SHFE = "SHFE"
    # ...
```

### 错误处理

- 使用特定的异常类型
- 编写描述性错误消息
- 在网关回调中适当处理异常传播

```python
# 网关回调模式 - 传递数据后不要修改
def on_tick(self, tick: TickData) -> None:
    """推送 Tick 事件"""
    self.on_event(EVENT_TICK, tick)
```

### 线程安全

网关必须是线程安全的：
- 所有方法应该是线程安全的
- 对象之间不应有可变的共享属性
- 所有方法应该是非阻塞的

### 代码质量规则

根据 `pyproject.toml`，项目强制执行：

- **ruff**：检查 B（bugbear）、E（pycodestyle 错误）、F（pyflakes）、UP（pyupgrade）、W（pycodestyle 警告）
- **mypy**：启用严格模式：
  - `disallow_untyped_defs = true`
  - `disallow_incomplete_defs = true`
  - `check_untyped_defs = true`
  - `no_implicit_optional = true`
  - `strict_optional = true`

### 文件结构约定

```
vnpy/
├── __init__.py          # 版本信息：__version__ = "x.x.x"
├── trader/              # 核心交易组件
│   ├── object.py        # 数据类（TickData、OrderData 等）
│   ├── constant.py      # 枚举（Direction、Exchange 等）
│   ├── gateway.py       # BaseGateway 抽象类
│   ├── engineEngine、BaseEngine.py        # Main
│   └── ...
├── event/               # 事件系统
├── rpc/                 # RPC 功能
├── chart/               # 图表
└── alpha/              # AI/ML 组件
```

---

## 开发工作流程

1. **从 `dev` 分支创建功能分支**：
   ```bash
   git checkout -b my_feature_branch dev
   ```

2. **按照代码风格指南进行修改**

3. **提交前运行质量检查**：
   ```bash
   ruff check .
   ruff check --fix .
   mypy vnpy
   pytest
   ```

4. **格式化代码**：
   ```bash
   autopep8 --in-place --recursive .
   ```

5. **提交并推送您的更改**

---

## 常见模式

### 创建请求/响应对象

```python
@dataclass
class OrderRequest:
    symbol: str
    exchange: Exchange
    direction: Direction
    type: OrderType
    volume: float
    price: float = 0
    offset: Offset = Offset.NONE
    reference: str = ""

    def create_order_data(self, orderid: str, gateway_name: str) -> OrderData:
        order: OrderData = OrderData(
            symbol=self.symbol,
            exchange=self.exchange,
            orderid=orderid,
            # ...
        )
        return order
```

### 网关实现模板

```python
class MyGateway(BaseGateway):
    default_name: str = "MY_GATEWAY"
    default_setting: dict[str, str | int | float | bool] = {}
    exchanges: list[Exchange] = []

    def __init__(self, event_engine: EventEngine, gateway_name: str) -> None:
        super().__init__(event_engine, gateway_name)

    def connect(self, setting: dict) -> None:
        # 在此实现
        pass

    def close(self) -> None:
        # 清理工作
        pass

    def subscribe(self, req: SubscribeRequest) -> None:
        pass

    def send_order(self, req: OrderRequest) -> str:
        pass

    def cancel_order(self, req: CancelRequest) -> None:
        pass

    def query_account(self) -> None:
        pass

    def query_position(self) -> None:
        pass
```

---

## 参考资源

- [VeighNa 文档](https://www.vnpy.com/docs)
- [GitHub 仓库](https://github.com/vnpy/vnpy)
- [社区论坛](https://www.vnpy.com/forum)
