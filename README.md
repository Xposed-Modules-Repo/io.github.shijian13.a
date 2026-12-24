**📦 Main repository (source code): [shijian13/Honor-InstallerBypass](https://github.com/shijian13/Honor-InstallerBypass)**

> This is the **Xposed Modules Repo** distribution mirror. Full source code lives in the main repository above.

# Honor InstallerBypass

[English](README.md) | [简体中文](README.zh-CN.md)

LSPosed module (Modern libxposed API 102) that bypasses all security checks in the Honor system package installer and auto-clicks the install button.

## Features

- **Direct install bypass** — hooks `PackageInstallerActivity.onResume()` and calls `W0(true)` to start installation immediately, skipping every UI gate
- **Security gate override** — forces `x0()` to return `true` (no-detect channel), overrides `HnControlResult` to always allow
- **SafeMode auto-close** — automatically closes SafeMode warning bottom sheets
- **Risk dialog suppression** — suppresses risk tip dialogs and auto-checks the "I understand" checkbox

## Requirements

- Rooted device with **LSPosed 2.2.0+** (libxposed API 102)
- **MagicOS 11** (Honor)
- Target: `com.android.packageinstaller` (Honor system package installer **v14.0.39.307**)

## Installation

1. Download `Honor-InstallerBypass-v1.0.apk` from [Releases](../../releases)
2. Install the APK
3. Open LSPosed Manager → Modules → Enable **Honor InstallerBypass**
4. Scope is auto-set to `com.android.packageinstaller` (staticScope)
5. **Reboot** the device
6. Try installing any APK — security checks are bypassed automatically

## Notes

- This module **disables all installation security checks** — only install APKs from trusted sources
- The target is a system app; the module works via runtime hooking (no system partition modification)
- Tested on Honor Magic series (**MagicOS 11**) with package installer **v14.0.39.307**

## License

MIT
