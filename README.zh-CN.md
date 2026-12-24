**📦 主仓库（源码）：[shijian13/Honor-InstallerBypass](https://github.com/shijian13/Honor-InstallerBypass)**

> 本仓库是 **Xposed Modules Repo** 分发镜像，完整源码在上述主仓库。

# Honor InstallerBypass

[English](README.md) | [简体中文](README.zh-CN.md)

LSPosed 模块（Modern libxposed API 102），用于跳过荣耀系统安装程序的全部安全检测并自动点击安装。

## 功能特性

- **直达安装** — hook `PackageInstallerActivity.onResume()` 并调用 `W0(true)` 立即开始安装，跳过所有 UI 门槛
- **安全门控覆写** — 强制 `x0()` 返回 `true`（免检测通道），`HnControlResult` 强制放行
- **SafeMode 自动关闭** — 自动关闭安全模式警告弹层
- **风险弹窗抑制** — 抑制风险提示对话框并自动勾选「我已了解」复选框

## 运行要求

- 已 Root 的设备 + **LSPosed 2.2.0+**（libxposed API 102）
- **MagicOS 11**（荣耀）
- 目标：`com.android.packageinstaller`（荣耀系统安装程序 **v14.0.39.307**）

## 安装步骤

1. 从 [Releases](../../releases) 下载 `Honor-InstallerBypass-v1.0.apk`
2. 安装 APK
3. 打开 LSPosed 管理器 → 模块 → 启用 **Honor InstallerBypass**
4. 作用域自动设为 `com.android.packageinstaller`（staticScope）
5. **重启**设备
6. 安装任意 APK — 安全检测自动跳过

## 注意事项

- 本模块**关闭全部安装安全检测**，请只安装可信来源的 APK
- 目标为系统应用，模块通过运行时 hook 工作（无需修改系统分区）
- 已在荣耀 Magic 系列（**MagicOS 11**）+ 安装程序 **v14.0.39.307** 上测试

## 许可证

MIT
