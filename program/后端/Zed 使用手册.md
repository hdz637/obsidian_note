# Zed 使用手册（macOS）

> 适用版本：Zed 1.27.0 · macOS 26.6 · Apple Silicon
> 更新日期：2026-11
> 说明：快捷键为 Zed 默认 macOS 键位；如果你改过 `base_keymap`，以实际为准。
> 配套：[用 Zed 开发 Flutter 手册](Zed%20开发Flutter手册.md)

---

## 1. 本机信息与文件位置

| 项目     | 路径 / 值                                          |
| ------ | ----------------------------------------------- |
| Zed 应用 | `/Applications/Zed.app`                         |
| 用户设置   | `~/.config/zed/settings.json`                   |
| 用户键位   | `~/.config/zed/keymap.json`                     |
| 主题目录   | `~/.config/zed/themes/`                         |
| 扩展目录   | `~/Library/Application Support/Zed/extensions/` |
| 运行日志   | `~/Library/Logs/Zed/Zed.log`                    |
| 当前版本   | 1.27.0（stable）                                  |

Zed 的扩展分为：

- `installed/`：已安装扩展（`extension.wasm`、`extension.toml`、语言/语法文件）
- `work/`：扩展运行时下载的文件（语言服务器等）

---

## 2. 先记住 5 个入口

| 入口 | 快捷键 | 用途 |
|---|---|---|
| 命令面板 | `cmd-shift-p` | 所有命令的万能入口，记不住快捷键就搜这里 |
| 文件查找 | `cmd-p` | 按文件名快速打开文件 |
| 项目搜索 | `cmd-shift-f` | 全项目搜索文本 |
| 终端 | ``ctrl-` `` | 打开/关闭内置终端 |
| 项目面板 | `cmd-shift-e` | 显示/隐藏左侧文件树 |

> 建议：先习惯 `cmd-shift-p`。Zed 的功能几乎都能从命令面板找到，例如 `task: spawn`、`debugger: start`、`zed: extensions`。

---

## 3. 界面速览

```
┌────────────────────────────────────────────────────┐
│ 标签页：main.dart ×  settings.json ×               │
├──────────────┬─────────────────────────────────────┤
│ 项目面板      │                                     │
│ (cmd-shift-e) │            编辑区                    │
│              │                                     │
│  ├ lib/      │                                     │
│  ├ test/     │                                     │
│  └ pubspec   │                                     │
├──────────────┴─────────────────────────────────────┤
│ 底部面板：终端 (ctrl-`) / 调试 / 输出               │
└────────────────────────────────────────────────────┘
右侧/底部还可能打开：Git 面板 (ctrl-shift-g)、Outline (cmd-shift-b)、Agent (cmd-?)
```

- **左侧**：项目面板、Git 面板、Outline 面板都停靠在左侧 dock，用快捷键切换焦点。
- **底部**：终端和调试面板。
- **右侧**：Agent 面板（AI）。
- **状态栏**：语言、Git 分支、行列号、缩进、编码等。

---

## 4. 快捷键速查

### 4.1 全局 / 窗口

| 快捷键 | 功能 |
|---|---|
| `cmd-shift-p` | 命令面板 |
| `cmd-p` | 文件查找 |
| `cmd-shift-f` | 项目搜索 |
| `cmd-shift-h` | 项目搜索（带替换） |
| `cmd-o` | 打开文件 |
| `cmd-n` | 新建文件 |
| `cmd-s` | 保存 |
| `cmd-shift-s` | 另存为 |
| `cmd-alt-s` | 全部保存 |
| `cmd-w` | 关闭当前标签 |
| `cmd-shift-w` | 关闭窗口 |
| `cmd-shift-t` | 重新打开刚关闭的标签 |
| `cmd-,` | 打开设置界面 |
| `cmd-alt-,` | 打开 `settings.json` |
| `cmd-k cmd-s` | 打开键位编辑器 |
| `cmd-shift-x` | 扩展市场 |
| `shift-escape` | 当前面板最大化 / 还原 |

### 4.2 面板

| 快捷键 | 功能 |
|---|---|
| `cmd-shift-e` | 项目面板 |
| `cmd-shift-b` | Outline 面板 |
| `ctrl-shift-g` | Git 面板 |
| `cmd-?` | Agent（AI）面板 |
| ``ctrl-` `` | 终端 |
| `cmd-shift-o` | 当前文件的 Outline 浮层 |

### 4.3 编辑

| 快捷键 | 功能 |
|---|---|
| `cmd-z` / `cmd-shift-z` | 撤销 / 重做 |
| `cmd-c` / `cmd-x` / `cmd-v` | 复制 / 剪切 / 粘贴 |
| `cmd-a` | 全选 |
| `cmd-/` | 注释 / 取消注释 |
| `cmd-shift-i` | 格式化当前文件 |
| `f2` | 重命名符号 |
| `cmd-.` | 代码操作（Code Actions） |
| `cmd-shift-k` | 删除当前行 |
| `alt-up` / `alt-down` | 上移 / 下移当前行 |
| `alt-shift-up` / `alt-shift-down` | 向上 / 向下复制当前行 |
| `cmd-shift-l` | 选中所有相同匹配 |
| `cmd-d` | 选中下一个相同匹配（多光标） |
| `cmd-ctrl-p` / `cmd-ctrl-n` | 在上方 / 下方加光标 |
| `cmd-alt-up` / `cmd-alt-down` | 在上方 / 下方加光标（跳过软换行） |
| `escape` | 取消多光标 / 关闭浮层 |

### 4.4 导航

| 快捷键 | 功能 |
|---|---|
| `ctrl-g` | 跳到指定行 |
| `f12` | 跳转到定义 |
| `alt-f12` | 分屏跳转到定义 |
| `ctrl-tab` / `ctrl-shift-tab` | 下一个 / 上一个标签 |
| `ctrl--` / `ctrl-_` | 后退 / 前进（光标历史） |
| `cmd-shift-o` | 当前文件符号大纲 |
| `cmd-shift-f` | 全项目搜索 |

### 4.5 分屏 / 标签

| 快捷键 | 功能 |
|---|---|
| `cmd-\` | 向右分屏 |
| `cmd-k up/down/left/right` | 向上/下/左/右分屏 |
| `cmd-w` | 关闭当前标签 |
| `cmd-shift-t` | 恢复刚关闭的标签 |
| `alt-cmd-t` | 关闭其他标签 |
| `cmd-k e` / `cmd-k t` | 关闭左侧 / 右侧标签 |

### 4.6 Git

| 快捷键 | 功能 |
|---|---|
| `ctrl-shift-g` | Git 面板 |
| `cmd-1` | Changes 标签 |
| `cmd-2` | History 标签 |
| `space` | 暂存 / 取消暂存当前 hunk |
| `cmd-y` | 暂存当前文件并跳到下一个 |
| `cmd-shift-y` | 取消暂存当前文件 |
| `cmd-ctrl-y` | 暂存全部 |
| `cmd-ctrl-shift-y` | 取消暂存全部 |
| `cmd-enter` | 提交（在提交信息编辑器里） |
| `alt-cmd-r` | 在 Finder 中显示 |

### 4.7 AI（Agent 面板内）

| 快捷键 | 功能 |
|---|---|
| `cmd-?` | 打开/关闭 Agent 面板 |
| `ctrl-enter` | 内联助手（Inline Assist） |
| `cmd->` | 把当前选中内容加入 Agent 对话 |
| `cmd-alt-/` | 切换模型 |
| `cmd-y` | 接受 Agent 改动 |
| `cmd-alt-z` | 拒绝 Agent 改动 |
| `shift-ctrl-r` | 打开 Agent diff |
| `cmd-alt-y` | 始终允许当前工具 |

### 4.8 调试

| 快捷键 | 功能 |
|---|---|
| `f4` | 启动调试 |
| `f5` | 继续 / 重新运行 |
| `f10` / `f7` | 单步跳过 |
| `f11` | 单步进入 |
| `shift-f11` | 单步跳出 |
| `shift-f5` | 停止 |
| `f6` | 暂停 |

> 断点：点击行号左侧的 gutter；调试面板可查看变量、调用栈、断点列表。

---

## 5. 命令面板常用命令

`cmd-shift-p` 打开后输入关键词，常用：

| 命令 | 作用 |
|---|---|
| `task: spawn` | 运行任务（Flutter 的 run 就靠它） |
| `task: rerun` | 重跑上一个任务 |
| `debugger: start` | 启动调试 |
| `zed: extensions` | 扩展市场 |
| `zed: open settings` | 设置界面 |
| `zed: open settings file` | 直接编辑 `settings.json` |
| `zed: open keymap` | 键位编辑器 |
| `zed: open tasks` | 全局 `tasks.json` |
| `zed: open project tasks` | 项目 `.zed/tasks.json` |
| `project panel: toggle focus` | 项目面板 |
| `git panel: toggle focus` | Git 面板 |
| `outline panel: toggle focus` | Outline 面板 |
| `terminal panel: toggle` | 终端 |
| `theme selector: toggle` | 切换主题 |
| `zed: toggle base keymap selector` | 切换键位方案（Zed / VS Code / JetBrains…） |

---

## 6. 打开项目与文件导航

### 打开项目

```bash
# 用 Zed 打开目录
zed ~/Documents/ds_workspace/flutter_demo

# 打开文件并定位到第 42 行
zed ~/Documents/ds_workspace/flutter_demo/lib/main.dart:42

# 对比两个文件
zed --diff a.dart b.dart
```

也可以在 Zed 内用 `cmd-o` 打开文件，或把文件夹拖进 Dock 图标。

### 项目面板操作

| 操作 | 快捷键 |
|---|---|
| 新建文件 | `cmd-n` |
| 新建目录 | `alt-cmd-n` |
| 重命名 | `enter` / `f2` |
| 移到废纸篓 | `cmd-backspace` |
| 复制 / 粘贴 | `cmd-c` / `cmd-v` |
| 复制文件 | `cmd-d` |
| 展开 / 折叠 | `right` / `left` |

### 快速跳转

- `cmd-p`：按文件名找文件
- `ctrl-g`：跳到行
- `f12`：跳到定义
- `cmd-shift-o`：当前文件符号
- `cmd-shift-b`：项目 Outline 面板

---

## 7. 搜索与替换

### 当前文件

- `cmd-f`：搜索
- `cmd-alt-l`：用当前选中内容搜索
- `cmd-e`：把选中内容放进搜索框

### 整个项目

- `cmd-shift-f`：项目搜索
- `cmd-shift-h`：项目搜索 + 替换
- `cmd-shift-j`：搜索过滤器（包含/排除文件）
- `alt-cmd-g`：正则开关（搜索框内）
- `alt-enter`：选中所有匹配
- `cmd-shift-enter`：展开/折叠全部结果

---

## 8. 编辑效率技巧

1. **多光标**：选中一个词后连按 `cmd-d`，会逐个选中下一个相同词；`cmd-shift-l` 一次选中全部。
2. **列编辑**：`cmd-ctrl-p` / `cmd-ctrl-n` 上下加光标，适合批量改参数。
3. **行操作**：`alt-up/down` 移动行，`alt-shift-up/down` 复制行，`cmd-shift-k` 删除行。
4. **代码操作**：光标放在报错/建议处按 `cmd-.`，可触发 Quick Fix、导入、Extract 等（取决于语言服务器提供的能力）。
5. **格式化**：`cmd-shift-i`；也可以在设置里开 `format_on_save`。
6. **重命名**：`f2`，会通过 LSP 做项目级重命名。
7. **跳转定义**：`f12`；`alt-f12` 分屏打开定义。
8. **保存时自动格式化**：Zed 对 Dart 默认开启 `format_on_save`，保存即格式化。

---

## 9. 终端与任务

### 终端

- ``ctrl-` ``：打开/关闭终端
- 终端里就是一个真实的 shell（zsh），可以直接跑 `flutter`、`git`、`dart` 等命令。
- 终端面板可以拆分多个 tab，适合同时跑 App 和日志。

### 任务（Tasks）

Zed 的“任务”= 预配置的命令，从命令面板 `task: spawn` 启动，输出显示在终端里。

任务文件位置：

- 全局：`~/.config/zed/tasks.json`
- 项目级：`<项目>/.zed/tasks.json`（推荐）

一个任务的基本结构：

```json
[
  {
    "label": "Flutter: Pub get",
    "command": "flutter pub get",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  }
]
```

常用字段：

| 字段 | 说明 |
|---|---|
| `label` | 任务名（命令面板里显示） |
| `command` | 要执行的命令 |
| `args` | 参数数组（可选） |
| `cwd` | 工作目录，默认项目根目录 |
| `env` | 额外环境变量 |
| `use_new_terminal` | 是否新开终端 tab（默认 false） |
| `allow_concurrent_runs` | 是否允许同一任务并发 |
| `reveal` | 启动后是否显示终端：`always` / `no_focus` / `never` |
| `hide` | 结束后是否隐藏：`never` / `on_success` / `always` |

可用变量（写 `$ZED_WORKTREE_ROOT` 这种形式）：

- `ZED_WORKTREE_ROOT`：项目根目录
- `ZED_FILE`：当前文件绝对路径
- `ZED_RELATIVE_FILE`：当前文件相对路径
- `ZED_SELECTED_TEXT`：当前选中文本
- `ZED_DIRNAME` / `ZED_FILENAME` / `ZED_STEM`
- `ZED_LANGUAGE`、`ZED_ROW`、`ZED_COLUMN`

> 任务里的 `$ZED_WORKTREE_ROOT` 会自动展开，不用自己写绝对路径。

---

## 10. Git 工作流

1. `ctrl-shift-g` 打开 Git 面板。
2. `cmd-1` 看 Changes，`cmd-2` 看 History。
3. 在 hunk 上按 `space` 暂存/取消暂存；`cmd-y` 暂存整个文件并跳到下一个。
4. 写提交信息，`cmd-enter` 提交。
5. `alt-cmd-r` 在 Finder 中显示当前文件。

复杂操作（rebase、cherry-pick、submodule）建议直接用终端，Zed 的 Git 面板偏“日常提交”。

---

## 11. AI（Agent / Inline Assist）

### Agent 面板

- `cmd-?` 打开/关闭。
- 输入需求，Agent 会读项目、改文件、跑命令（是否允许取决于工具权限）。
- 选中代码后 `cmd->` 把选区加入对话。
- Agent 改动会以 diff 形式呈现：`cmd-y` 接受、`cmd-alt-z` 拒绝。
- `cmd-alt-/` 切换模型。

你当前的 `settings.json` 已配置 DeepSeek 模型（`deepseek-flash`、`deepseek-v4-pro`），Agent 面板里可直接选。

### 内联助手

- 选中一段代码，按 `ctrl-enter`，输入“解释这段”“改成 async”等，直接在原地改。
- 适合小范围改写，不适合大重构。

### 权限

Agent 的工具权限在 `settings.json` 的 `agent.tool_permissions` 里配置。你当前是：

```json
"tool_permissions": { "default": "allow" }
```

这意味着 Agent 执行终端命令/改文件默认放行，使用时注意审查 diff。

---

## 12. 设置与键位自定义

### 设置

- `cmd-,` 打开图形化设置。
- `cmd-alt-,` 直接编辑 `settings.json`。

常用设置示例：

```json
{
  "theme": "One Dark",
  "ui_font_size": 16,
  "buffer_font_size": 15,
  "buffer_font_family": "JetBrains Mono",
  "autosave": "on_focus_change",
  "format_on_save": "on",
  "base_keymap": "Zed",
  "vim_mode": false,
  "auto_install_extensions": {
    "dart": true
  }
}
```

`autosave` 可选：`off`、`on_focus_change`、`on_window_change`、`{ "after_delay": { "milliseconds": 1000 } }`。
`format_on_save` 可选：`off`、`on`、`modifications`（只格式化改动行）。

### 键位

- `cmd-k cmd-s` 打开键位编辑器，搜索动作，点铅笔修改。
- 修改会写入 `~/.config/zed/keymap.json`。
- 想整体换成 VS Code 习惯：设置 `"base_keymap": "VSCode"`，或命令面板搜 `zed: toggle base keymap selector`。

自定义键位示例：

```json
[
  {
    "bindings": {
      "cmd-shift-r": "task::Spawn",
      "cmd-shift-d": "debugger::Start"
    }
  }
]
```

---

## 13. 扩展

- `cmd-shift-x` 打开扩展市场。
- 安装后扩展放在 `~/Library/Application Support/Zed/extensions/installed/`。
- 可以在 `settings.json` 里声明自动安装：

```json
"auto_install_extensions": {
  "dart": true
}
```

- 扩展安装失败时看 `~/Library/Logs/Zed/Zed.log`。
- 不是所有 VS Code 扩展都能用；Zed 扩展需要适配它的 Wasm API。

---

## 14. 远程开发 / 容器

### SSH

你的 `settings.json` 里已有 `ssh_connections` 配置。使用方式：

- 命令面板搜 `remote` / `ssh`，选择打开远程项目；
- 或在设置里继续添加主机：

```json
"ssh_connections": [
  {
    "host": "192.168.1.3",
    "username": "cox",
    "port": 22,
    "projects": [{ "paths": ["/home/cox/issue"] }]
  }
]
```

远程项目里，Zed 会把扩展/语言服务器同步到远端。

### Dev Container

命令面板搜 `dev container` / `reopen in dev container`，需要项目里有 `.devcontainer/`。

---

## 15. 常见问题

| 问题 | 处理 |
|---|---|
| 设置不生效 | 检查 `settings.json` 语法；Zed 日志在 `~/Library/Logs/Zed/Zed.log` |
| 快捷键被系统占用 | 键位编辑器里换一个；macOS 的 `ctrl-` 组合常被输入法占用 |
| 扩展装不上 | 看日志；有些扩展不在 registry（例如 Flutter 扩展曾出现 404） |
| 中文输入异常 | 升级 Zed；在设置里换 `buffer_font_family` 试试 |
| 终端里命令找不到 | Zed 会读取登录 shell 环境；确认 `~/.zshrc` 的 PATH 正确，必要时重启 Zed |
| 大文件卡顿 | 关闭不必要的面板；Zed 对大文件有保护，但超大 minified 文件仍会慢 |
| 想回到 VS Code 习惯 | `"base_keymap": "VSCode"` |
| 想看 Zed 版本 | 菜单 `Zed > About Zed`，或 `plutil -p /Applications/Zed.app/Contents/Info.plist \| grep ShortVersion` |

---

## 16. 一页速查

```text
命令面板      cmd-shift-p
文件查找      cmd-p
项目搜索      cmd-shift-f
项目内替换    cmd-shift-h
终端          ctrl-`
项目面板      cmd-shift-e
Outline       cmd-shift-b
Git           ctrl-shift-g
Agent         cmd-?
内联 AI       ctrl-enter
设置          cmd-,
设置 JSON     cmd-alt-,
键位编辑      cmd-k cmd-s
扩展          cmd-shift-x
保存          cmd-s
格式化        cmd-shift-i
注释          cmd-/
重命名        f2
跳定义        f12
跳行          ctrl-g
删除行        cmd-shift-k
移动行        alt-up / alt-down
复制行        alt-shift-up / alt-shift-down
多光标        cmd-d / cmd-shift-l
分屏          cmd-\
关闭标签      cmd-w
恢复标签      cmd-shift-t
```

---

*这份手册基于你的 Zed 1.27.0 实测配置整理。后续如果改了 `settings.json` 或键位，以实际配置为准。*
