> [!info] 面向 **Python 3.13 + uv**，目标是「能写数据处理和训练脚本」
> 不追求语言大全，只讲 AI 学习路上真正用到的部分。
> 前置：会一点编程即可（Java/Go 都行）；配套：[[uv 使用指南]]、[[AI 学习路线]]。
> 环境：项目里已用 uv 管理依赖，见 `pyproject.toml`。

**目录**

- [[#一、环境：uv + Python 3.13]]
- [[#二、语法速通]]
- [[#三、数据结构与推导式]]
- [[#四、函数、类与类型注解]]
- [[#五、异常、文件与 JSON]]
- [[#六、NumPy：向量化计算]]
- [[#七、Pandas：表格数据处理]]
- [[#八、Matplotlib：画训练曲线]]
- [[#九、Jupyter、脚本与随机种子]]
- [[#十、Java/Go 开发者视角]]
- [[#十一、常见坑]]
- [[#十二、练习清单]]

---

# 一、环境：uv + Python 3.13

## 1.1 为什么用 uv

- 装 Python、建虚拟环境、装依赖、锁版本，一条命令。
- 比 pip 快很多。
- 项目里已有 `pyproject.toml` 和 `.python-version`。

```bash
uv --version
uv python install 3.13
uv python pin 3.13

# 创建项目（已有项目跳过）
uv init my-ai
cd my-ai

# 加依赖
uv add numpy pandas matplotlib jupyterlab
uv add torch torchvision        # 按平台装，见训练笔记

# 运行
uv run python main.py
uv run jupyter lab
```

## 1.2 虚拟环境

```bash
uv venv                 # 创建 .venv
source .venv/bin/activate
uv pip install numpy
```

> [!warning] 不要用系统 Python 装一堆包
> 每个项目独立 `.venv`；`uv run` 会自动使用项目环境。

## 1.3 验证

```python
import sys
print(sys.version)

import numpy as np
print(np.__version__)
```

---

# 二、语法速通

## 2.1 变量与类型

```python
name = "张三"          # str
age = 18               # int
height = 1.75          # float
is_student = True      # bool
nothing = None         # NoneType

print(f"{name} is {age} years old")
```

Python 是动态类型：变量不声明类型；但可以写类型注解（推荐）。

## 2.2 条件与循环

```python
score = 78

if score >= 90:
    print("优秀")
elif score >= 60:
    print("及格")
else:
    print("不及格")

for i in range(3):          # 0 1 2
    print(i)

for i, ch in enumerate("abc"):
    print(i, ch)

while score > 0:
    score -= 10
```

> [!warning] 缩进就是语法
> 用 4 个空格，不要混 Tab；缩进错会直接 `IndentationError`。

## 2.3 字符串

```python
s = "hello"
s.upper()
s.split(",")
",".join(["a", "b"])
s.startswith("he")
s.replace("l", "L")
s.strip()

# f-string
name = "张三"
print(f"你好，{name}，今年 {age} 岁")
print(f"{3.14159:.2f}")     # 3.14
```

## 2.4 输入输出

```python
x = input("请输入：")       # 返回 str
n = int(x)

print("a", "b", sep="-", end="\n")
```

---

# 三、数据结构与推导式

## 3.1 list

```python
nums = [1, 2, 3]
nums.append(4)
nums.extend([5, 6])
nums.insert(0, 0)
nums.remove(2)
last = nums.pop()
nums[0] = 100
len(nums)
nums[1:3]          # 切片
nums[::-1]         # 反转
```

## 3.2 tuple

```python
point = (1, 2)
x, y = point        # 解包
```

不可变，适合返回多个值、字典 key。

## 3.3 dict

```python
user = {"name": "张三", "age": 18}
user["email"] = "a@b.com"
user.get("phone", "无")
user.keys()
user.values()
user.items()

for k, v in user.items():
    print(k, v)
```

## 3.4 set

```python
s = {1, 2, 3}
s.add(4)
s & {2, 3}     # 交集
s | {5}        # 并集
s - {1}        # 差集
```

## 3.5 推导式

```python
squares = [x * x for x in range(10)]
evens = [x for x in range(10) if x % 2 == 0]
mapping = {x: x * x for x in range(3)}
unique = {x % 3 for x in range(10)}
```

> [!tip] 推导式别写太复杂
> 超过两层嵌套就改普通循环，可读性优先。

## 3.6 深浅拷贝

```python
import copy

a = [[1, 2], [3, 4]]
b = a               # 别名，改 b 会影响 a
c = a.copy()        # 浅拷贝：内层还是同一个
d = copy.deepcopy(a)  # 深拷贝
```

---

# 四、函数、类与类型注解

## 4.1 函数

```python
def add(a: int, b: int = 0) -> int:
    return a + b

def train(model, loader, *, lr: float = 1e-3, epochs: int = 10):
    ...

# 可变参数
def mean(*nums: float) -> float:
    return sum(nums) / len(nums)

# 关键字参数
def build(name: str, **kwargs):
    print(name, kwargs)
```

> [!warning] 不要用可变对象做默认参数
> ```python
> def f(x, acc=[]):   # ❌ 所有调用共享同一个 list
>     acc.append(x)
>     return acc
>
> def f(x, acc=None): # ✅
>     if acc is None: acc = []
> ```
> 这是 Python 最经典的坑之一。

## 4.2 类

```python
class Trainer:
    def __init__(self, model, lr: float = 1e-3):
        self.model = model
        self.lr = lr
        self.step = 0

    def train_step(self, batch):
        self.step += 1
        ...

    def __repr__(self) -> str:
        return f"Trainer(step={self.step})"
```

## 4.3 dataclass：配置对象

```python
from dataclasses import dataclass, field

@dataclass
class Config:
    lr: float = 1e-3
    epochs: int = 10
    batch_size: int = 32
    tags: list[str] = field(default_factory=list)

cfg = Config(lr=3e-4)
print(cfg)
```

> 训练脚本推荐用 dataclass 管超参，比到处传 dict 清晰。

## 4.4 类型注解

```python
from typing import Iterable, Optional
from pathlib import Path

def load_csv(path: Path) -> list[dict[str, str]]:
    ...

def find_user(uid: int) -> Optional[str]:
    ...
```

- 注解不影响运行，但 IDE/类型检查器（mypy/pyright）能查错。
- 复杂类型用 `list[str]`、`dict[str, int]`（Python 3.9+）。

## 4.5 模块与包

```python
# utils.py
def seed_everything(seed: int = 42):
    ...

# main.py
from utils import seed_everything
import numpy as np
```

- 一个 `.py` 就是一个模块。
- 包是带 `__init__.py` 的目录（命名空间包可省略）。
- 入口加 `if __name__ == "__main__":`。

---

# 五、异常、文件与 JSON

## 5.1 异常

```python
try:
    x = int("abc")
except ValueError as e:
    print("转换失败:", e)
except Exception as e:
    print("其他错误:", e)
finally:
    print("总会执行")
```

```python
raise ValueError("参数不合法")

class ConfigError(Exception):
    pass
```

> [!warning] 不要裸 `except:`
> 会吞掉键盘中断/系统退出；至少 `except Exception` 并记录日志。

## 5.2 文件

```python
from pathlib import Path

p = Path("data/train.txt")
text = p.read_text(encoding="utf-8")
p.write_text("hello", encoding="utf-8")

with open("data.csv", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

## 5.3 JSON

```python
import json

data = {"name": "张三", "age": 18}
s = json.dumps(data, ensure_ascii=False, indent=2)
obj = json.loads(s)

with open("config.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
```

## 5.4 路径

```python
from pathlib import Path

root = Path(__file__).parent
data_dir = root / "data"
data_dir.mkdir(parents=True, exist_ok=True)
for p in data_dir.glob("*.csv"):
    print(p.name)
```

---

# 六、NumPy：向量化计算

## 6.1 创建数组

```python
import numpy as np

a = np.array([1, 2, 3], dtype=np.float32)
b = np.zeros((2, 3))
c = np.ones((2, 3))
d = np.arange(0, 10, 2)          # [0 2 4 6 8]
e = np.linspace(0, 1, 5)        # 5 个等距点
f = np.random.default_rng(42).normal(0, 1, (2, 3))
```

## 6.2 形状与属性

```python
a.shape      # (3,)
a.dtype      # float32
a.ndim       # 1
a.size       # 3

m = a.reshape(1, 3)
m.T
m.flatten()
```

## 6.3 索引与切片

```python
x = np.arange(12).reshape(3, 4)

x[0, 1]
x[:, 1]
x[1, :]
x[1:3, 2:]
x[x > 5]              # 布尔索引
x.take([0, 2])        # 花式索引
```

## 6.4 广播

```python
a = np.array([[1, 2, 3], [4, 5, 6]])   # (2,3)
b = np.array([10, 20, 30])             # (3,)

a + b     # b 广播到每一行
```

规则：从右往左对齐，维度相等或其中一个为 1。

## 6.5 向量化

```python
# ❌ Python 循环，慢
s = 0
for v in a.flatten():
    s += v

# ✅ NumPy
s = a.sum()
a.mean(axis=0)
a.max(axis=1)
np.exp(a)
np.log(a + 1e-9)
```

> [!tip] 训练代码里少写 for
> 能矩阵运算就矩阵运算；PyTorch 同理。

## 6.6 矩阵乘法

```python
a = np.random.randn(2, 3)
b = np.random.randn(3, 4)
c = a @ b          # (2,4)
c = np.matmul(a, b)
```

## 6.7 保存/加载

```python
np.save("arr.npy", a)
a2 = np.load("arr.npy")

np.savez("data.npz", x=a, y=b)
d = np.load("data.npz")
d["x"]
```

## 6.8 随机数

```python
rng = np.random.default_rng(42)
rng.random((2, 3))
rng.integers(0, 10, size=5)
rng.normal(0, 1, 5)
```

> [!warning] 用 `default_rng`
> 老 API `np.random.seed` 仍能用，但新代码推荐 `default_rng(seed)`，可复现且更现代。

---

# 七、Pandas：表格数据处理

## 7.1 读取与查看

```python
import pandas as pd

df = pd.read_csv("data.csv")
df.head()
df.tail()
df.shape
df.info()
df.describe()
df.columns
```

## 7.2 选择与过滤

```python
df["name"]
df.loc[:, ["name", "age"]]
df.loc[0, "name"]          # 标签
df.iloc[0, 1]              # 位置
df[df["age"] > 18]
df[(df["age"] > 18) & (df["city"] == "北京")]
df.query("age > 18 and city == '北京'")
```

## 7.3 缺失值

```python
df.isna().sum()
df.dropna()
df.fillna(0)
df["age"].fillna(df["age"].mean())
```

## 7.4 分组与聚合

```python
df.groupby("city")["salary"].mean()
df.groupby(["city", "gender"]).agg({"salary": ["mean", "max"], "age": "count"})
```

## 7.5 合并

```python
pd.merge(users, orders, on="user_id", how="left")
pd.concat([df1, df2], ignore_index=True)
```

## 7.6 新增/修改列

```python
df["age_group"] = pd.cut(df["age"], bins=[0, 18, 35, 60, 100])
df["full_name"] = df["first"] + " " + df["last"]
df["salary"] = df["salary"].astype(float)
```

## 7.7 排序与去重

```python
df.sort_values("age", ascending=False)
df.drop_duplicates(subset=["email"])
```

## 7.8 保存

```python
df.to_csv("out.csv", index=False)
df.to_parquet("out.parquet")
```

> [!tip] 大文件用 Parquet
> CSV 慢且大；Parquet 列式存储，读快、省空间。

---

# 八、Matplotlib：画训练曲线

```python
import matplotlib.pyplot as plt

epochs = range(1, 11)
train_loss = [0.9, 0.7, 0.55, 0.45, 0.4, 0.36, 0.33, 0.31, 0.3, 0.29]
val_loss = [0.95, 0.75, 0.6, 0.5, 0.47, 0.45, 0.44, 0.43, 0.43, 0.44]

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(epochs, train_loss, label="train")
ax.plot(epochs, val_loss, label="val")
ax.set_xlabel("epoch")
ax.set_ylabel("loss")
ax.set_title("Training curve")
ax.legend()
fig.tight_layout()
fig.savefig("loss.png", dpi=150)
plt.show()
```

> [!warning] 服务器/无 GUI 环境
> 用 `matplotlib.use("Agg")`，不要 `plt.show()`；直接 `savefig`。

---

# 九、Jupyter、脚本与随机种子

## 9.1 Jupyter

```bash
uv run jupyter lab
```

- 适合探索数据、画图、调试。
- 正式训练写成 `.py` 脚本，便于复现和提交。

## 9.2 随机种子

```python
import random
import numpy as np
import torch

def seed_everything(seed: int = 42):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
```

> [!warning] 完全复现很难
> GPU 算子/多线程会导致细微差异；至少保证「同一环境、同一 seed、同一配置」结果接近。

## 9.3 配置文件

```python
from dataclasses import dataclass
import json

@dataclass
class Config:
    lr: float = 1e-3
    batch_size: int = 32

cfg = Config(**json.load(open("config.json", encoding="utf-8")))
```

---

# 十、Java/Go 开发者视角

| 主题 | Python | Java/Go |
|---|---|---|
| 类型 | 动态，可选注解 | 静态 |
| 代码块 | 缩进 | 大括号 |
| 包管理 | uv/pip | Maven/Go Modules |
| 并发 | GIL，多进程/异步 | 线程/goroutine |
| 性能 | 解释执行，靠 NumPy/PyTorch C 扩展 | JIT/编译 |
| 空值 | `None` | `null`/`nil` |
| 相等 | `==` 值，`is` 身份 | `equals`/`==` |

> [!tip] GIL 与 AI
> 纯 Python 多线程不能并行 CPU 计算；NumPy/PyTorch 在 C/C++ 层会释放 GIL，所以矩阵运算仍然快。
> IO 密集用 `asyncio`/线程，CPU 密集用多进程或向量化。

---

# 十一、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 可变默认参数 | 多次调用共享 | `None` + 内部初始化 |
| 2 | 浅拷贝 | 改副本影响原对象 | `deepcopy` |
| 3 | `is` 比较值 | 小整数/字符串偶然相等 | 值比较用 `==` |
| 4 | 闭包晚绑定 | 所有函数拿到最后一个值 | 默认参数/局部变量 |
| 5 | 遍历时删列表 | 漏元素 | 倒序/新列表 |
| 6 | 整数除法 | `1/2=0.5`、`//` 才是整除 | 注意 `/` 与 `//` |
| 7 | NaN 比较 | `nan == nan` 为 False | `np.isnan` |
| 8 | 文件不关 | 句柄泄漏 | `with open` |
| 9 | 路径用字符串拼 | Windows 分隔符 | `pathlib` |
| 10 | 模块名冲突 | import 到自己写的 `random.py` | 改名 |
| 11 | 列表乘法 | `[[0]*3]*3` 共享行 | 嵌套推导式 |
| 12 | 深拷贝模型 | 训练变慢/显存翻倍 | 只拷贝 state_dict |

---

# 十二、练习清单

1. 用 Pandas 读一份 CSV，输出行列数、缺失值、按类别分组均值。
2. 用 NumPy 实现 softmax、均方误差、准确率。
3. 用 Matplotlib 画 sin/cos 曲线并保存 PNG。
4. 写一个 `Config` dataclass，从 JSON 读取超参。
5. 写一个 `seed_everything`，保证两次运行结果接近。
6. 用 Python 实现一个简单的线性回归（梯度下降），不调库。

> [!success] 下一步
> Python 基础够用后，进入 [[模型训练 学习笔记]]：
> 张量、autograd、`nn.Module`、DataLoader、完整训练循环。
