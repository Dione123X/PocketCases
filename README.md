# 口袋测例 · PocketCases

[中文](#中文) · [English](#english) · [v0.2 下载 / Downloads](https://github.com/Dione123X/PocketCases/releases/tag/v0.2)

## 中文

口袋测例是一个 Windows 本地 C/C++ 测例运行器。适合练习机考和算法题，不用一遍遍手动输入，也不用上传代码。

### 主要功能

- 选择单个 .c 或 .cpp 文件，为多组测例分别填入标准输入和预期输出。
- 按 **F5** 编译一次并逐组运行，显示通过、输出不同、超时与运行错误；输出不同时标出第一处不同的行，编译失败可查看日志。
- 默认每组限时 2 秒，按 **Esc** 可停止。比较时统一 CRLF/LF，忽略末尾至多一个换行；其余空格、制表符和空行照常比较。
- 附 C/C++ 示例。工具本身离线运行，不用账号，不改系统 PATH。

### 下载哪个版本？

| 版本 | 适合谁 | 编译器 |
| --- | --- | --- |
| [开箱版 · Windows x64](https://github.com/Dione123X/PocketCases/releases/download/v0.2/PocketCases-v0.2-Windows-x64-Portable.zip)（约 184 MiB） | **新手推荐**，没装编译器也能用 | 自带 w64devkit GCC/G++，也能切换到本机工具链 |
| [轻量版 · Windows](https://github.com/Dione123X/PocketCases/releases/download/v0.2/PocketCases-v0.2-Windows-Lite.zip)（约 50 KiB） | 已装 GCC/G++ 或想用指定版本 | 查找 PATH 和常见安装位置，可限定目录查找、手选并记住；不扫全盘 |

**快速开始：** 完整解压到短英文路径，双击 **PocketCases.exe**，点 **载入示例**，再按 **F5**。四组示例依次显示「通过、输出不同、超时、运行错误」，后三组是刻意设计的。适用于 Windows 10/11，需要 .NET Framework 4.5 或更新版本。

### Windows SmartScreen 提示

开箱版首次启动时，未签名的程序可能触发「Windows 已保护你的电脑」。页面起初可能只有 **不运行**。如果你确认 ZIP 来自本仓库的 Release、SHA-256 与下表一致，而且愿意继续，可以点 **详细信息**，再点 **继续运行 / 仍要运行**（按钮译名因系统而异）。如果没有这个选项，或遇到杀毒软件或学校管理策略阻止，请停止，不要关闭安全防护。

**范围与安全：** 只支持单文件程序，不会自动复制本地头文件和数据。默认 GNU C11 / GNU++14；随包 GCC 不是学校的 GCC 9.4。限时不是沙箱，只运行可信源码和编译器。

## English

PocketCases is an offline C/C++ test-case runner for Windows. Use it to practice programming problems without retyping input or uploading your code.

### Features

- Select one .c or .cpp source file and enter stdin and expected stdout for each test case.
- Press **F5** to compile once and run the cases in order. See compiler diagnostics, passes, output mismatches with the first differing line, timeouts, and runtime errors.
- The default timeout is two seconds per case; press **Esc** to stop. Comparison normalizes CRLF/LF and ignores up to one final newline. Other whitespace still counts.
- Includes C/C++ examples. No account, internet connection, or change to your system PATH is needed.

### Which edition?

| Edition | Best for | Compiler |
| --- | --- | --- |
| [Portable · Windows x64](https://github.com/Dione123X/PocketCases/releases/download/v0.2/PocketCases-v0.2-Windows-x64-Portable.zip) (~184 MiB) | **Recommended for beginners** | Bundles w64devkit GCC/G++; you can also select your own |
| [Lite · Windows](https://github.com/Dione123X/PocketCases/releases/download/v0.2/PocketCases-v0.2-Windows-Lite.zip) (~50 KiB) | You already have GCC/G++ or need a specific version | Checks PATH and common install locations, supports targeted folder search and remembers a manual choice. No full-drive scan |

**Quick start:** Fully extract the ZIP to a short ASCII path. Open **PocketCases.exe**, click **载入示例** (Load example), then press **F5**. The four examples intentionally show pass, output mismatch, timeout, and runtime error, in that order. Requires Windows 10/11 with .NET Framework 4.5 or newer. The UI is in Chinese.

### Windows SmartScreen notice

The Portable edition is unsigned. On first launch, SmartScreen may show **Windows protected your PC**, initially with only **Don't run** visible. If you downloaded the ZIP from this repository's Release, verified its SHA-256 below, and choose to proceed, click **More info**, then **Run anyway** if available. If the option is absent, or if antivirus or organizational policy blocks the app, stop and leave protections enabled.

**Scope and safety:** Single source file only; local headers and data are not copied. Defaults are GNU C11 and GNU++14. The bundled GCC is not the school's GCC 9.4. A timeout is not a sandbox; only run trusted source code and compilers.

## 工具链源码与校验 / Toolchain source and checksums

开箱版包含 [w64devkit 2.12.1](https://github.com/skeeto/w64devkit/releases/tag/v2.12.1)。[对应源码和构建材料 / Corresponding source and build materials](https://github.com/Dione123X/PocketCases/releases/download/v0.2/PocketCases-v0.2-w64devkit-2.12.1-Sources.zip) 位于同一 Release 中，日常使用不需要下载。第三方许可见包内文件。

The Portable edition bundles w64devkit 2.12.1. Its corresponding source and build materials are linked above, alongside the binaries. You do not need them to run the app. Third-party notices are in the package.

| Asset | SHA-256 |
| --- | --- |
| PocketCases-v0.2-Windows-x64-Portable.zip | 0492190dc05dad6fef9d4295c7525777010b28c3cbc1e6c4b675e219b9391044 |
| PocketCases-v0.2-Windows-Lite.zip | 715b5317b98a8f4f0d65c883f3cfc5fb4df1ee5fa31eed099408ad7a438560ed |
| PocketCases-v0.2-w64devkit-2.12.1-Sources.zip | 1731d837124b3a76bfabccc349d1423fe6fddae569eabd0bf15b531aefaccc3e |

PowerShell: **Get-FileHash .\PocketCases-v0.2-Windows-x64-Portable.zip -Algorithm SHA256**

[Microsoft: SmartScreen and app protection](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app)
