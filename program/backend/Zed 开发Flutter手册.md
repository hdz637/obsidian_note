# 用 Zed 开发 Flutter 手册（macOS）

> 适用环境：Zed 1.27.0 · Flutter 3.47.9 · Dart 3.13.7 · Xcode 26.6 · Android SDK 36
> 本机项目示例：`~/Documents/ds_workspace/flutter_demo`
> 更新日期：2026-11
> 配套：[Zed 使用手册](Zed%20使用手册.md)

---

## 1. 本机环境清单

| 组件 | 值 |
|---|---|
| Flutter SDK | `~/configs/flutter`（3.47.9 stable） |
| Dart | `~/configs/flutter/bin/dart`（3.13.7） |
| Android SDK | `~/Library/Android/sdk`（platform 36 / build-tools 36.0.0） |
| Android 模拟器 | AVD `Pixel_8_API_36`（Pixel 8 / Android 16 / arm64） |
| Java | OpenJDK 21（`~/.zshrc` 里的 `JAVA_HOME`） |
| Xcode | 26.6，`xcode-select` 已指向 `/Applications/Xcode.app/Contents/Developer` |
| iOS 运行时 | iOS 26.5 (23F77) |
| iOS 模拟器 | `iPhone 17` |
| CocoaPods | 1.17.0 |
| Zed 扩展 | Dart 0.4.1（已装，自动安装已开启） |

> Flutter 的第三方 Zed 扩展（设备定位器）目前不在 Zed registry 里（下载 404），但 **Dart 扩展本身支持 `"type": "flutter"` 调试**，配合项目里的 tasks/scripts 已经够用。

---

## 2. 先做一次自检

```bash
# 环境是否完整
flutter doctor -v

# 设备是否可见
flutter devices

# 模拟器列表
flutter emulators
```

期望：

- Flutter、Android toolchain、Xcode 三项都是 `[✓]`
- `flutter devices` 能看到 iPhone 17（需要模拟器已开机）
- `flutter emulators` 能看到 `apple_ios_simulator` 和 `Pixel_8_API_36`

---

## 3. 项目结构

示例工程：

```text
flutter_demo/
├── lib/main.dart
├── test/widget_test.dart
├── android/
├── ios/
├── .zed/
│   ├── tasks.json      # Zed 任务（运行/构建/分析/测试）
│   └── debug.json      # Zed 调试配置
└── tool/
    ├── run_ios.sh      # 开机 iOS 模拟器 + flutter run
    └── run_android.sh  # 启动安卓模拟器 + 等开机 + flutter run
```

相关文件：

- [.zed/tasks.json](flutter_demo/.zed/tasks.json)
- [.zed/debug.json](flutter_demo/.zed/debug.json)
- [tool/run_ios.sh](flutter_demo/tool/run_ios.sh)
- [tool/run_android.sh](flutter_demo/tool/run_android.sh)

新建项目时，把 `.zed/` 和 `tool/` 复制过去即可复用。

---

## 4. 打开项目

```bash
zed ~/Documents/ds_workspace/flutter_demo
```

或者在 Zed 里 `cmd-o` 选择目录。

打开后：

- `.dart` 文件会自动连接 Dart 分析服务器（LSP），提供补全、诊断、跳转、重命名。
- 保存 `.dart` 文件时默认会格式化（Zed 对 Dart 默认 `format_on_save: on`）。
- 左下角状态栏会显示 “Dart” 语言和 Git 分支。

---

## 5. 运行 Flutter（核心）

### 5.1 用 Zed 任务运行

`cmd-shift-p` → 输入 `task: spawn` → 选择：

| 任务 | 行为 |
|---|---|
| `Flutter: Run on iPhone 17` | 没开机就开机 → 等启动完成 → `flutter run -d "iPhone 17"` |
| `Flutter: Run on Android (Pixel 8)` | 没模拟器就启动 AVD → 等 `sys.boot_completed=1` → `flutter run -d emulator-5554` |
| `Flutter: Launch Android emulator` | 只启动安卓模拟器 |
| `Flutter: Pub get` | 拉依赖 |
| `Flutter: Analyze` | 静态分析 |
| `Flutter: Test` | 跑测试 |
| `Flutter: Build APK (debug)` | 只打包 APK |
| `Flutter: Build iOS (simulator)` | 只构建 iOS 模拟器包 |
| `Flutter: Doctor` | 环境检查 |

> 任务没有默认快捷键，建议用 `cmd-shift-p` → `task: spawn`；也可以自己在 `keymap.json` 里绑一个。

### 5.2 任务背后的脚本

**iOS**（[tool/run_ios.sh](flutter_demo/tool/run_ios.sh)）：

```bash
#!/bin/zsh
set -e

export PATH="$HOME/configs/flutter/bin:$HOME/Library/Android/sdk/platform-tools:$HOME/Library/Android/sdk/emulator:/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home/bin:$PATH"

DEVICE="${1:-iPhone 17}"

echo "Ensuring simulator is booted: $DEVICE"
xcrun simctl bootstatus "$DEVICE" -b
open -a Simulator

exec flutter run -d "$DEVICE" "${@:2}"
```

关键点：`simctl bootstatus "$DEVICE" -b` 会在设备没开机时自动开机并等待启动完成。**`flutter run -d` 本身不会自动开模拟器**，这是之前报 “No supported devices found” 的根因。

**Android**（[tool/run_android.sh](flutter_demo/tool/run_android.sh)）：

```bash
#!/bin/zsh
set -e

export PATH="$HOME/configs/flutter/bin:$HOME/Library/Android/sdk/platform-tools:$HOME/Library/Android/sdk/emulator:/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home/bin:$PATH"

AVD="${1:-Pixel_8_API_36}"
export ANDROID_HOME="${ANDROID_HOME:-$HOME/Library/Android/sdk}"
ADB="$ANDROID_HOME/platform-tools/adb"

if ! "$ADB" devices | grep -q '^emulator-.*[[:space:]]device$'; then
  echo "Launching Android emulator: $AVD"
  flutter emulators --launch "$AVD"
  "$ADB" wait-for-device
  echo "Waiting for Android to finish booting..."
  until [ "$("$ADB" shell getprop sys.boot_completed 2>/dev/null | tr -d '\r')" = "1" ]; do
    sleep 2
  done
fi

DEVICE_ID="$("$ADB" devices | awk '/^emulator-.*[[:space:]]device$/{print $1; exit}')"
echo "Using device: $DEVICE_ID"
exec flutter run -d "$DEVICE_ID" "${@:2}"
```

### 5.3 首次构建要多久？

| 场景 | 时间 | 说明 |
|---|---|---|
| iOS 首次（本例） | 约 10 秒开机 + 8 秒 Xcode build | 纯 Flutter 无插件时很快 |
| Android 首次 | 约 5 分钟 | 下载 Gradle 9.3.1 + AGP/Kotlin 依赖 + 编译 dex |
| Android 后续增量 | 通常 1–3 分钟 | 取决于改了多少代码、Gradle 缓存是否热 |

首次 Android 构建实测时间线：

```text
22:39  Running Gradle task 'assembleDebug'...
22:44  build/app/outputs/flutter-apk/app-debug.apk（74 MB）
```

Gradle 缓存会落在 `~/.gradle`，首次之后会明显变快（本例首次构建后约 2.5G）。

### 5.4 为什么终端看起来“卡住”？

`flutter run` 调用 Gradle 时加了 `-q`，Gradle 的详细进度不会输出，终端只会停在：

```text
Running Gradle task 'assembleDebug'...
```

这不代表卡死。判断方法：

```bash
# 1. 看 Gradle 是否在干活（CPU 高就是正常编译）
pgrep -fl GradleDaemon
ps -o pid,%cpu,etime -p <pid>

# 2. 看 daemon 日志
tail -f ~/.gradle/daemon/9.3.1/daemon-*.out.log

# 3. 看 APK 是否生成
ls -l build/app/outputs/flutter-apk/app-debug.apk

# 4. 想看详细输出，用 verbose 运行
flutter run -v
```

如果 CPU 一直是 0%、日志也长时间无更新，再考虑网络/依赖问题。

---

## 6. 热重载 / 热重启

任务运行后，终端会进入 `flutter run` 交互模式：

| 按键 | 作用 |
|---|---|
| `r` | 热重载（Hot Reload） |
| `R` | 热重启（Hot Restart） |
| `d` | 断开 flutter run，但保留 App |
| `q` | 退出并关闭 App |

用法：改完代码 → 点一下 Zed 的终端面板 → 按 `r`。

> 如果任务终端不接受输入（个别情况下），直接开一个终端 ``ctrl-` ``，手动 `cd` 到项目跑 `flutter run -d ...`，效果一样。

---

## 7. 调试

### 7.1 配置

[.zed/debug.json](flutter_demo/.zed/debug.json)：

```json
[
  {
    "label": "Flutter: iPhone 17",
    "adapter": "Dart",
    "type": "flutter",
    "request": "launch",
    "program": "lib/main.dart",
    "cwd": "$ZED_WORKTREE_ROOT",
    "deviceId": "iPhone 17",
    "flutterMode": "debug"
  },
  {
    "label": "Flutter: Android emulator",
    "adapter": "Dart",
    "type": "flutter",
    "request": "launch",
    "program": "lib/main.dart",
    "cwd": "$ZED_WORKTREE_ROOT",
    "deviceId": "emulator-5554",
    "flutterMode": "debug"
  }
]
```

字段说明：

| 字段 | 说明 |
|---|---|
| `adapter` | 固定 `Dart`（Dart 扩展提供的 DAP） |
| `type` | `flutter` 或 `dart` |
| `request` | `launch` / `attach` |
| `program` | 入口文件，`lib/main.dart` |
| `cwd` | 工作目录，默认 `$ZED_WORKTREE_ROOT` |
| `deviceId` | 传给 Flutter 的 `-d` 参数 |
| `flutterMode` | `debug` / `profile` / `release` / `test` |

### 7.2 启动

1. 确保设备已开机（iOS 先 `open -a Simulator` 或直接用运行任务；Android 先启动 AVD）。
2. 打开调试面板（左侧/底部），或按 `f4` 选择配置。
3. 选 `Flutter: iPhone 17` 或 `Flutter: Android emulator`。
4. 断点：点行号左侧；单步：`f10` / `f11`；继续：`f5`；停止：`shift-f5`。

> 说明：Zed 的 Flutter 调试走 Dart 扩展的 DAP。如果你第一次调试遇到适配器问题，可以先用终端 `flutter run` + 日志定位；日常开发不依赖调试器也能热重载。

---

## 8. 分析 / 测试 / 格式化

| 操作 | 命令 | Zed 任务 |
|---|---|---|
| 静态分析 | `flutter analyze` | `Flutter: Analyze` |
| 单元测试 | `flutter test` | `Flutter: Test` |
| 拉依赖 | `flutter pub get` | `Flutter: Pub get` |
| 格式化 | `dart format .` | 保存时自动格式化 |
| 清理构建 | `flutter clean` | 终端手动 |

提交前建议顺序：

```bash
dart format .
flutter analyze
flutter test
```

---

## 9. DevTools / Widget Inspector

Zed 目前没有内置 Flutter Widget Inspector 面板。用浏览器版 DevTools：

1. 运行 App 后，终端会打印：

   ```text
   A Dart VM Service on iPhone 17 is available at: http://127.0.0.1:PORT/...
   The Flutter DevTools ... is available at: http://127.0.0.1:PORT/.../devtools/...
   ```

2. 复制 DevTools 地址到浏览器打开。
3. 在 DevTools 里用 **Widget Inspector** 看组件树、布局、性能。

也可以：

```bash
dart devtools
```

它会启动本地 DevTools 服务并给出地址。

---

## 10. 模拟器管理

### iOS

```bash
# 开机（没开就开，已开则等待）
xcrun simctl bootstatus "iPhone 17" -b

# 打开模拟器窗口
open -a Simulator

# 查看所有设备
xcrun simctl list devices

# 关机
xcrun simctl shutdown all
```

注意：**退出 Simulator.app 会把 iOS 设备一起关机**，下次 `flutter run -d "iPhone 17"` 会找不到设备。用 `run_ios.sh` 或先 `bootstatus` 即可。

### Android

```bash
# 启动 AVD
flutter emulators --launch Pixel_8_API_36

# 等待开机完成
adb wait-for-device
adb shell getprop sys.boot_completed

# 查看设备
adb devices

# 关机
adb -s emulator-5554 emu kill
```

---

## 11. 常见问题排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `No supported devices found with name or id matching 'iPhone 17'` | 模拟器没开机 | `xcrun simctl bootstatus "iPhone 17" -b`，或用 `Flutter: Run on iPhone 17` 任务 |
| `Running Gradle task 'assembleDebug'...` 长时间无输出 | 首次构建/下载依赖，Flutter 隐藏了 Gradle 进度 | 等 5 分钟；看 `pgrep -fl GradleDaemon` CPU；看 daemon 日志 |
| 构建完成但 App 没出现 | 安装/启动阶段还在进行，或任务被关闭 | 看终端后续输出；`adb shell pidof com.example.flutter_demo`；重新运行 |
| Zed 里 Dart 没有补全 | Dart 扩展没装/分析器没启动 | `cmd-shift-x` 装 Dart 扩展；看 `~/Library/Logs/Zed/Zed.log` 是否启动 `dart language-server` |
| `flutter` 在 Zed 任务里找不到 | 任务 shell 没加载 `.zshrc` | 我们的脚本已自带 PATH；自定义任务建议加 `export PATH=...` 或 `"shell": {"program":"/bin/zsh"}` |
| iOS 构建报 CocoaPods | Pod 未安装/未更新 | `cd ios && pod install`；必要时 `pod repo update` |
| Android 构建报 JDK 版本 | 不是 JDK 17+ | 确认 `JAVA_HOME` 指向 openjdk@21 |
| 模拟器很卡 | 同时开了多个/内存不足 | 关掉不用的模拟器；`xcrun simctl shutdown all` |
| App 白屏 | 首次编译/资源未加载完 | 等几秒；`R` 热重启；看终端错误 |
| 端口被占用 | 上次 `flutter run` 没退 | `q` 退出；`pkill -f "flutter run"` |

---

## 12. 每日工作流

```text
1. 打开项目
   zed ~/Documents/ds_workspace/flutter_demo

2. 启动目标平台
   cmd-shift-p → task: spawn → Flutter: Run on iPhone 17
   或 → Flutter: Run on Android (Pixel 8)

3. 改代码，终端里 r 热重载（大改 R 热重启）

4. 需要看组件树/性能
   复制终端里的 DevTools URL 到浏览器

5. 提交前
   task: spawn → Flutter: Analyze
   task: spawn → Flutter: Test
   git 面板暂存 + 提交

6. 收工
   终端里 q 退出 App
   xcrun simctl shutdown all（可选）
```

---

## 13. 附录：完整配置

### 13.1 `.zed/tasks.json`

```json
[
  {
    "label": "Flutter: Run on iPhone 17",
    "command": "./tool/run_ios.sh \"iPhone 17\"",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true,
    "allow_concurrent_runs": false
  },
  {
    "label": "Flutter: Run on Android (Pixel 8)",
    "command": "./tool/run_android.sh Pixel_8_API_36",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true,
    "allow_concurrent_runs": false
  },
  {
    "label": "Flutter: Launch Android emulator",
    "command": "flutter emulators --launch Pixel_8_API_36",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true,
    "allow_concurrent_runs": false
  },
  {
    "label": "Flutter: Pub get",
    "command": "flutter pub get",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  },
  {
    "label": "Flutter: Analyze",
    "command": "flutter analyze",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  },
  {
    "label": "Flutter: Test",
    "command": "flutter test",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  },
  {
    "label": "Flutter: Build APK (debug)",
    "command": "flutter build apk --debug",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  },
  {
    "label": "Flutter: Build iOS (simulator)",
    "command": "flutter build ios --simulator --debug",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  },
  {
    "label": "Flutter: Doctor",
    "command": "flutter doctor",
    "cwd": "$ZED_WORKTREE_ROOT",
    "use_new_terminal": true
  }
]
```

### 13.2 `.zed/debug.json`

见第 7 节。

### 13.3 脚本

见第 5.2 节；记得 `chmod +x tool/*.sh`。

---

*手册基于本机实际环境与构建记录整理；Flutter/Gradle/Xcode 升级后，个别路径和版本号可能变化。*
