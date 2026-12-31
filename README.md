<div align="center">

### 也欢迎试试我做的另外两款 App

| [Maskable](https://dama.cam/) · 滚动长截图与隐私打码 | [Piki Cam](https://apps.apple.com/app/id6822244047) · 灵动岛贴纸相机 |
| :---: | :---: |
| **想分享群聊，又不想公开群友的身份？**<br>滚动截取整段对话，自动替换群友的昵称和头像。<br>同一个人始终用同一套化名和头像，方便读懂对话。<br><br>还能自动识别手机号、地址和二维码并打码。<br>**识别和编辑都在设备上完成，图片无需上传。** | 把随手拍的照片变成白边贴纸，<br>摇一摇手机，看照片慢慢显影。 |
| [访问官网 ↗](https://dama.cam/)　·　[App Store ↗](https://apps.apple.com/app/id6804118307) | [在 App Store 查看 ↗](https://apps.apple.com/app/id6822244047) |

</div>

---

<div align="center">

<img src="assets/icons/yaolan.png" width="96">

# 易能签 EnSIgn

**iOS 本地签名与文件管理工具 · 已停止维护**

简体中文 · [English](README.en.md)

</div>

> [!IMPORTANT]
> **易能签已停止维护**
>
> 因不可抗力因素，我无法继续开发和维护易能签。今后将不再发布新版本、修复问题或适配新系统。在线签名、自动更新等服务也无法保证持续可用。
>
> 感谢大家一路以来的支持，尤其感谢每一位帮忙测试、反馈问题和提出建议的朋友。很遗憾只能陪大家走到这里，感谢你们的理解。

> [!WARNING]
> **请勿使用易能签从事任何违法违规或侵害他人权益的活动。**
>
> 如需继续使用，请遵守所在地法律法规、平台规则及相关授权协议。请仅使用本人有权使用的证书，并在授权范围内签名、修改、安装或分发应用。请勿盗用证书、传播盗版应用或植入恶意代码。

## 项目简介

易能签（EnSIgn）是一款运行在 iPhone 和 iPad 上的本地签名与文件管理工具，支持导入证书、管理 IPA 文件、修改应用信息、签名和安装应用。设计灵感来自轻松签。

以下内容记录了 **2.1.5 版**的功能和界面，仅供查阅。该版本面向 iOS / iPadOS 16.0 及以上系统，后续系统版本的兼容性未经确认。

## 功能一览

| 模块 | 功能 |
|---|---|
| **自动更新** | 匹配证书、提交重签任务并准备安装，依赖在线服务 |
| **签名** | Zsign 内核本地重签名，支持 p12 + 描述文件、Ad-hoc、仅改配置不签名；输出 IPA / TIPA |
| **改包** | 应用名 / Bundle ID / 版本号 / 图标替换，Info.plist 键值级编辑，App 多开 |
| **插件注入** | dylib / deb / framework 注入，越狱依赖自动收敛到 ElleKit，缺失依赖降级弱链接 |
| **证书管理** | p12、描述文件、ZIP 证书包导入；吊销与到期检测；云端恢复；URL Scheme 一键导入 |
| **软件库** | 已签名 / 未签名分栏管理，批量导入与删除，本地 HTTPS 安装服务，扫码安装 |
| **软件源** | 兼容 AltStore / ESign 源格式，**支持全能签软件源（未加密）**，公告、筛选、搜索、离线缓存 |
| **文件管理** | 完整文件浏览器，多格式解压，电脑浏览器无线传输，内置下载器 |
| **编辑器** | 代码 / 文本编辑器（语法高亮）、Plist 编辑器、Hex 编辑器、Assets.car 解析预览 |
| **系统集成** | 灵动岛与锁屏实时进度、「打开方式」导入、URL Scheme、Face ID 锁 |

功能细节见 **[完整功能清单 →](docs/features.md)**

---

## 界面预览

<div align="center">

| 签名 | 插件注入 | 签名进度 |
|:---:|:---:|:---:|
| <img src="screenshots/signing.png" width="220"> | <img src="screenshots/signing-tweaks.png" width="220"> | <img src="screenshots/signing-progress.png" width="220"> |

| 软件库（已签名） | 软件库（未签名） | 软件源 |
|:---:|:---:|:---:|
| <img src="screenshots/library-signed.png" width="220"> | <img src="screenshots/library-unsigned.png" width="220"> | <img src="screenshots/sources.png" width="220"> |

| 文件管理器 | Plist 编辑器 | Assets 解析 |
|:---:|:---:|:---:|
| <img src="screenshots/files.png" width="220"> | <img src="screenshots/plist-editor.png" width="220"> | <img src="screenshots/assets-viewer.png" width="220"> |

| 设置 | 签名配置 | 外观主题 |
|:---:|:---:|:---:|
| <img src="screenshots/settings.png" width="220"> | <img src="screenshots/settings-signing.png" width="220"> | <img src="screenshots/settings-appearance.png" width="220"> |

</div>

更多截图见 [screenshots/](screenshots/)

---

## 历史文档

- [自动更新说明](docs/auto-update.md)
- [完整功能清单](docs/features.md)
- [URL Scheme 使用指南](docs/url-scheme.md)
- [快速上手指南](docs/getting-started.md)
- [常见问题](docs/faq.md)
- [版本演进](docs/changelog.md)

## 隐私说明（2.1.5 版）

- **日常签名全程在设备本地完成**，证书与安装包不出手机
- **自动更新**是唯一需要服务端参与的通道（服务端重签），产物定时清理，请求全程 ECDSA 验签；不使用这条通道时，走本地签名即可
- 崩溃采集、设备统计等任何数据上报，都在**你同意隐私政策之后**才会启动
- 证书密码经加密后存储，不落明文；日志不会输出 UDID 与证书密码

---

## 相关项目

[EnqAppstore](https://github.com/cc158999/EnqAppstore) 是与易能签配套的软件源托管项目。

## 开源声明

**易能签基于以下开源项目开发：**

- **Ksign** —— https://github.com/Nyasami/Ksign
- **Feather** —— https://github.com/claration/Feather

在此基础上做了大量二次开发与本地化改造。感谢原作者们的工作。

## 致谢

- [Zsign](https://github.com/zhlynn/zsign) —— 签名核心
- [ElleKit](https://github.com/evelyneee/ellekit) —— 插件注入运行时
- 以及所有使用与反馈的用户 ❤️

完整开源许可列表见 App 内「设置 → 关于 → 开源许可」。
