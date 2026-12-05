# 奶蛙桌宠 Windows 下载

版本 v4.7.7

[下载安装包](https://github.com/SSWWAAme/naiwa-desktop-pet/releases/download/v4.7.7/naiwa-desktop-pet-4.7.7-windows-online-setup.exe) · [查看 Releases](https://github.com/SSWWAAme/naiwa-desktop-pet/releases) · [使用说明](使用说明.txt)

双击安装包，等待安装完成。它会识别系统架构，并在当前用户桌面创建「奶蛙桌宠」快捷方式。安装完成后，双击桌面快捷方式即可打开桌宠。

适用于 Windows 10/11 的 x64 电脑、Windows 10 的 x86 电脑，以及 Windows 11 的 ARM64 电脑。电脑已有 WebView2 时直接使用；缺少时，安装包会运行内置的微软引导程序，联网补装。 升级前请从托盘退出旧版。

## 交给豆包工作安装

在豆包电脑版打开「豆包工作」，选择本地电脑并授权操作，然后复制下面这条指令。豆包先核对 Windows 版本和架构，再下载本页的通用安装包，对照 SHA256SUMS.txt 校验后运行。安装完成后，通过当前用户桌面的同名快捷方式启动桌宠。遇到系统安全确认时交给用户处理。

```text
豆包你好，帮我安装 GitHub 上的 SSWWAAme/naiwa-desktop-pet 奶蛙桌宠，按我的电脑系统自动安装，在桌面创建「奶蛙桌宠」快捷方式，再用快捷方式打开桌宠。
```

## 安装包校验

文件名为 naiwa-desktop-pet-4.7.7-windows-online-setup.exe，大小为 55496337 字节。SHA-256 如下。

```text
8cd273a551c1bf593538a072d44a21f6b444d12de4487d44b3fc3f548000c95d
```

安装包未签名。请核对下载来源和文件校验值。