# Phone Panel · 手机网络面板

在 Mac 上管理 Android 测试手机的本地工具。

**[下载最新测试版](https://github.com/shiyuzhe/phone-panel/releases)** · **[反馈问题](https://github.com/shiyuzhe/phone-panel/issues)**

## 能做什么

- **USB 网络共享**：让 Android 手机使用电脑当前网络。
- **无线 ADB**：配对、发现、连接和重连测试手机。
- **多设备切换**：同一手机的 USB 与无线连接合并显示。
- **拖放安装 APK**：选中手机后拖入单个 APK，USB 优先，也可使用无线 ADB。
- **失败后主动卸载重装**：点击并确认后执行；卸载会清除旧应用数据。
- **Android Studio 目标同步**：配合可选插件，将面板所选手机单向同步到 AS。

## 下载与使用

1. 打开 [Releases](https://github.com/shiyuzhe/phone-panel/releases)，下载标有 **Pre-release** 的 macOS ZIP。
2. 解压，将 `Phone Panel Beta.app` 拖入“应用程序”。
3. 双击 App，浏览器打开 `http://127.0.0.1:8765`。
4. 首次通过 USB 连接手机，在手机上开启并授权 USB 调试。

包内附中文说明、可选 AS 插件和 `退出测试版.command`。Python 与 gnirehtet 已随包提供，无需另装 Python。

## 系统要求与测试范围

- 目标系统：macOS 13 或以上，Apple 芯片与 Intel 双架构；Android 手机。
- 已安装 Android Studio 和 SDK Platform-Tools；程序自动查找 ADB 和 Java，也支持指定路径。
- SDK Build-Tools 用于识别失败 APK 的包名；未安装时仍可安装 APK，但可能不显示卸载重装按钮。
- AS 同步插件目前仅支持平台 **252**，已在 **Android Studio 2025.2.3** 验证。
- 双架构运行环境及解压换目录启动已在 macOS 14.6 验证；Intel 运行环境通过 Rosetta 检查，仍欢迎实际 Intel Mac 反馈。

## 当前测试版说明

- 当前采用本地 ad-hoc 签名，**尚未进行 Apple Developer ID 签名和公证**。首次打开可能被 macOS 拦截，请核对来源和 SHA-256，并按 [Apple 官方说明](https://support.apple.com/en-us/102445) 处理。
- 同一台 Mac 上不要同时启动其他版本的面板：默认端口为 `8765`，占用时会提示，不会自动关闭原服务。
- 关闭网页不会停止服务或正在执行的安装；需要退出时使用随包退出工具。安装或共享进行中会拒绝退出。

## 数据与反馈

面板仅监听本机 `127.0.0.1`。APK 不上传远程服务器；配置、设备记录和临时文件保存在：

`~/Library/Application Support/PhonePanel`

Wi-Fi 密码是可选功能，主动读取并授权后会缓存到本机并显示在页面。反馈截图前请遮盖密码、设备序列号、IP 和项目名；不要上传整个数据目录或认证 token。

请在 [Issues](https://github.com/shiyuzhe/phone-panel/issues) 提供：版本号、Mac 芯片/macOS 版本、手机型号/Android 版本、连接方式、重现步骤和错误提示。

## 许可与第三方组件

此仓库用于预发布测试包分发和问题反馈，主程序尚未指定开源许可证。随包附有 CPython、运行库和 gnirehtet 的许可、来源及版本资料。
