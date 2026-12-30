# NotyIsFolded

NotyIsFolded 是面向 HyperOS 的 LSPosed 模块，用于按应用和通知类别（`NotificationChannel`）配置折叠规则，将通知折叠至「更多通知」或在通知列表中正常显示。模块不修改通知原有的重要程度。

本项目由人工智能生成。

## 安装要求

- Android 14 或更高版本
- 具备「更多通知」折叠功能的 HyperOS
- 支持 libxposed API 102 的 LSPosed

HyperOS 4 已实机验证，HyperOS 1–3 为实验性支持。

## 使用

1. 安装 Release 中的 APK。
2. 在 LSPosed 中启用模块，将「系统界面」（`com.android.systemui`）纳入作用域，并重启一次系统界面。
3. 打开 NotyIsFolded，选择目标应用及通知类别，将规则设为「折叠」「取消折叠」或「跟随系统」。

设置支持通知规则与配置的备份还原，以及从启动器隐藏应用图标（隐藏后仍可在 LSPosed 中打开）。

[源码与问题反馈](https://github.com/Gitucc/NotyIsFolded)
