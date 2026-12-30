# Defi — macOS x86_64 (Intel) Build Fork

本仓库是 [qeude/Defi](https://github.com/qeude/Defi) 的 **macOS x86_64 (Intel)** 编译分支 Fork，配置了 GitHub Actions 每日自动同步上游 `qeude/Defi:main` 更新。

## 下载预编译 x86_64 版本

前往本仓库的 [Releases](https://github.com/yzfqplx/Defi/releases) 页面下载标注为 **`x86_64`** 的 `.dmg` 或 `.zip` 安装包：

- 架构：`Mach-O 64-bit executable x86_64`（Intel Mac 原生运行）
- 系统要求：macOS 15.4+
- 签名方式：本地 ad-hoc 签名（未经过 Apple 公证）。首次打开如遇安全提示，请在「系统设置 › 隐私与安全性」中点击**仍要打开**，或先清除隔离属性：
  ```sh
  xattr -dr com.apple.quarantine /Applications/Defi.app
  ```

## 本地编译 macOS x86_64 版本

环境要求：macOS 15.4+、Xcode 26+（Swift 6.2+）。

```sh
# 使用临时签名打包 dist/Defi.app（x86_64 Release）
DEFI_BUILD_ARCH=x86_64 DEFI_CODESIGN_IDENTITY="-" ./script/build_and_run.sh --stage

# 如需保留跨版本辅助功能权限，可先创建本地自签名证书再编译安装
./script/setup_release_certificate.sh
DEFI_BUILD_ARCH=x86_64 DEFI_CODESIGN_IDENTITY="Defi Release" ./script/build_and_run.sh
```

验证产物架构：

```sh
lipo -archs dist/Defi.app/Contents/MacOS/defi-daemon
lipo -archs dist/Defi.app/Contents/MacOS/defi
# 均应输出: x86_64
```

## 与上游的差异

1. **Swift 6.2.4 / Intel Mac 编译兼容修复**（不改变功能逻辑）：
   - 拆分 3 处约束求解易超时的表达式（`WindowReconciliation.swift`、`WindowBorderManager.swift`、`ScrollGesture.swift`）
   - 修复 Swift 6.2.4 严格并发隔离与类型歧义报错（`PlatformEventMonitor.swift`、`OnboardingStages.swift`、`SettingsControls.swift`、`SettingsPointerPage.swift`、`DaemonDesktop.swift`、`DaemonCommands.swift`、`DefiDaemon.swift`）
2. **新增 `[[rules]]` 的 `scratchpad = true` 规则**：允许应用窗口打开时自动归入 Scratchpad（后台启动默认隐藏待呼出，前台打开直接显示并可随时用 `⌃⌥S` 一键隐藏/呼出）：
   ```toml
   [[rules]]
   app_id = "com.tencent.xinWeChat"
   scratchpad = true
   ```
3. **上游自动同步**：通过 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 每 6 小时错峰自动拉取并合并 `qeude/Defi` 的 `main` 分支（需配置具备 `repo` + `workflow` 权限的 `UPSTREAM_SYNC_TOKEN` Secret 以支持同步上游 workflow 变更），也支持在 Actions 页面手动触发。
