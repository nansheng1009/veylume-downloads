# Veylume 使用说明

Veylume 是一款截图软件：通过自定义快捷键选择屏幕区域，截图后可贴在屏幕上、保存到本地或复制到剪贴板。

官方网站：[veylume.netlify.app](https://veylume.netlify.app/)。
安装包与历史版本：[GitHub Releases](https://github.com/nansheng1009/veylume-downloads/releases)。

## 下载与安装

1. 在 Releases 中按平台选择版本，下载安装包和 `SHA256SUMS-COMPLETE.txt` 或对应校验文件；原始文件名可在 `INSTALLERS-COMPLETE.json` 中查看。
2. macOS 使用 `shasum -a 256 文件名`，Windows PowerShell 使用 `Get-FileHash 文件名 -Algorithm SHA256`，核对结果。
3. macOS：解压 ZIP，将其中的应用放入“应用程序”并打开。如果显示安装助手，按提示操作。
4. Windows：运行 EXE 安装程序，或完整解压 ZIP 后运行其中的 `Veylume.exe`；不要只复制单个 EXE。
5. 按系统提示配置所用功能需要的权限。遇到系统或组织策略限制，不要关闭安全保护。

当前 macOS 构建面向 macOS 13+、Apple Silicon。
当前 Windows 构建面向 Windows 10 22H2 / Windows 11 x64。
Windows 本机翻译可能需要 Microsoft Visual C++ v14 x64 运行库。
历史版本的系统要求与功能可能不同，应以对应版本为准。

## 截图

1. 从应用入口打开 Veylume，或使用设置中的截图快捷键；当前 macOS 默认 `Option+A`，Windows 默认 `Ctrl+Alt+A`。
2. 拖动选择截图区域。
3. 截图完成后选择保存到本地、复制到剪贴板或贴在屏幕上。

可以在设置中修改快捷键及保存位置。

## Wi-Fi

macOS 支持该功能的版本中，查看网络名称、扫描和切换需要系统定位授权。
定位授权不等于允许应用读取系统保存的网络密码。

无法读取保存密码时，按安全输入框提示手动输入网络密码。
连接手机热点时，输入手机“个人热点”页面中的 Wi-Fi 密码，不是 Mac 登录密码。
也可以取消输入并通过系统 Wi-Fi 设置连接。

## 测试版本

Pre-release 版本可能存在尚未确认的设备兼容问题。
历史备份不代表推荐回退，也不代表所有平台功能已在实机确认。
遇到问题时记录版本号、操作步骤和错误提示；不要提交密码或其他敏感信息。
