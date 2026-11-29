`uv` 为 Python 开发提供核心功能——从安装 Python 和编写简单脚本，到支持多 Python 版本和多平台的大型项目开发。
`uv` 的接口可分为多个独立或协同使用的功能模块。
## 版本管理
安装和管理 Python 解释器本身。
```shell
# 安装 Python 版本
uv python install <request>

# 查看可用 Python 版本
uv python list

# 查找已安装的 Python 版本
uv python find

# 将当前项目固定使用特定 Python 版本
uv python pin <version>

# 卸载 Python 版本
uv python uninstall
```
## 脚本运行
执行独立的 Python 脚本，例如 `example.py`。
```shell
# 运行脚本
uv run

# 为脚本添加依赖
uv run

# 为脚本添加依赖
uv add --script

# 从脚本移除依赖
uv remove --script
```
## 项目管理
创建和开发带有 `pyproject.toml` 的 Python 项目。
```shell
# 创建新 Python 项目
uv init

# 为项目添加依赖
uv add

# 从项目移除依赖
uv remove 

# 同步项目依赖到环境
uv sync

# 为项目依赖创建锁文件
uv lock

# 在项目环境中运行命令
uv run

# 查看项目依赖树
uv tree

# 构建项目为分发包
uv build

# 发布项目到包索引 
uv publish
```
## 工具
运行和安装发布到 Python 包索引的工具，例如 `ruff` 或 `black`。
```shell
# 在临时环境中运行工具
uvx / uv tool run

# 为用户全局安装工具
uv tool install
  
# 卸载工具
uv tool uninstall

# 列出已安装的工具
uv tool list 

# 更新 shell 以包含工具可执行文件
uv tool update-shell
```
## pip 接口
手动管理环境和包 —— 适用于遗留工作流或高级命令无法提供足够控制的情况。
创建虚拟环境（替代 `venv` 和 `virtualenv`）：
```shell
# 创建新的虚拟环境
uv venv

# 将包安装到当前环境
uv pip install

# 显示已安装包的详细信息
uv pip show

# 列出已安装包及其版本
uv pip freeze

# 检查当前环境的包兼容性
uv pip check

# 列出已安装包
uv pip list

# 卸载包
uv pip uninstall

# 查看环境的依赖树
uv pip tree
```
锁定环境中的包（替代 [`pip-tools`](https://github.com/jazzband/pip-tools)）：
```shell
# 将需求编译为锁定文件
uv pip compile

# 根据锁定文件同步环境
uv pip sync
```
## 实用工具
管理和检查 uv 的状态，例如缓存、存储目录或执行自我更新：
```shell
# 清除缓存条目
uv cache clean

# 清除过期的缓存条目
uv cache prune

# 显示 uv 缓存目录路径
uv cache dir

# 显示 uv 工具目录路径
uv tool dir

# 显示 uv 安装的 Python 版本路径
uv python dir

# 将 uv 更新至最新版本
uv self update
```