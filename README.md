# Veylume Downloads

Veylume 是一款面向 macOS 和 Windows 的截图软件，支持自定义快捷键选区截图。截图完成后，可以贴在屏幕上作为参考、保存到本地，或复制到剪贴板，适合资料整理、文档编辑和沟通分享。

**官方网站：[veylume.netlify.app](https://veylume.netlify.app/)**

## 主要功能

- 快捷键选区截图：自定义截图快捷键，拖动选择需要截取的屏幕区域。
- 屏幕贴图：将截图贴在屏幕上，方便对照和参考。
- 本地保存：将截图保存为图片，便于整理和使用。
- 剪贴板复制：复制截图后，可粘贴到聊天窗口、文档或其他支持图片的应用。

各平台及历史版本的功能和系统要求可能不同，以对应版本说明为准。

## 仓库与下载

本仓库保存 Veylume 安装包与历史版本备份，不包含应用源码。

请在 [Releases](https://github.com/nansheng1009/veylume-downloads/releases) 中按平台选择版本。
附件包括安装包、使用说明和 SHA-256 校验文件。

## 历史安装包

| 版本类型 | 备份入口 |
| --- | --- |
| macOS 常规版 | [历史安装包](https://github.com/nansheng1009/veylume-downloads/releases/tag/backup-macos-regular-20261212) |
| macOS 第二版 | [历史安装包](https://github.com/nansheng1009/veylume-downloads/releases/tag/backup-macos-second-20261212) |
| Windows 版 | [历史安装包](https://github.com/nansheng1009/veylume-downloads/releases/tag/backup-windows-20261212) |

常规版与第二版是不同的安装包类型；“第二版”不代表 2.0 版本号，也不表示常规版的下一代版本。

历史安装包保留原始内容；同名但内容不同的文件以校验摘要区分，避免覆盖。
同一文件的重复副本只保存一次。原始文件名不表示所有功能或系统兼容性已获确认。
GitHub 不支持的文件名字符会转换为兼容字符；最终下载文件名与原始文件名见 `INSTALLERS-COMPLETE.json`，下载后优先使用 `SHA256SUMS-COMPLETE.txt` 核对。其余清单保留用于历史对照，以最终清单为准。

## 安装与使用

macOS：解压 ZIP，将其中的应用放入“应用程序”并打开。
Windows：运行对应 EXE 安装程序，或将 ZIP 完整解压到独立目录后运行应用。
通过菜单栏入口或自定义快捷键开始选区截图，完成后可保存、复制或贴在屏幕上。

具体操作见 [使用说明](USAGE.md)。

## 版本提示

标记为 Pre-release 的版本用于测试，不应视为稳定版本。
当前 macOS 测试包使用 ad-hoc 签名，未经 Apple 公证。
Windows 测试包可能受到 SmartScreen 或组织策略限制；不要关闭系统安全保护。
安装与隐私授权需由使用者在系统界面确认。
系统要求、快捷键及功能以对应版本为准，第三方许可证保留在安装包中。

网站源码独立维护于 [veylume-website](https://github.com/nansheng1009/veylume-website)。
