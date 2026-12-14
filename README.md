<div align="center">
<img src="res/drawable/ic_launcher_foreground.png" width="96" alt="fx-991CN X">

# fx-991CN X 科学计算器 · Android

**一台装进手机的卡西欧 fx-991CN X。原机固件指令级模拟，1.1 MB，纯离线。**

[![Release][badge-release]][releases]
[![APK][badge-size]][releases]
[![Android][badge-android]][releases]
[![Offline][badge-offline]][releases]
[![Deps][badge-deps]](#技术栈)
[![License][badge-license]](LICENSE)
[![Downloads][badge-downloads]][releases]

[**↓ 下载 APK**][releases] &nbsp;·&nbsp; [更新日志](CHANGELOG.md) &nbsp;·&nbsp; [自己构建](#自己构建) &nbsp;·&nbsp; [常见问题](#常见问题)

</div>

---

## 这是什么

[f(x) 计算器](https://calculator.weo.asia) 那台网页版 fx-991CN X 的**离线 Android 封装**。

APK 里内置了完整的站点、模拟内核（`casioemu_web.wasm`，425 KB）与原机固件镜像（`rom.bin`，262 KB）。原生 WebView 加载本地资源，`u8` 内核在 WASM 里跑原机 ROM —— 所以按键逻辑、菜单树、运算精度、显示字形都和真机一致，而**全程不访问互联网**。

飞行模式、无 SIM 卡、无 WiFi 都能正常用。没有广告 SDK，没有内购，没有统计上报，没有任何第三方依赖。

## 特性

| | |
|---|---|
| **完整科学计算** | 方程求解、矩阵、统计、积分/微分、复数、进制换算（DEC/HEX/BIN/OCT）、单位换算、科学常数 |
| **真机级交互** | `SHIFT` / `ALPHA` 二级功能、`OPTN` 菜单、变量存储、`SOLVE`、`CALC`，与实体机布局逐键对应 |
| **记忆留存** | 计算历史与设置保存在本机，退出重进不丢；工具面板可导出 |
| **悬浮工具栏** | 右下角按钮唤出：重新开机 / 导出记忆 / 截图，用完自动收 |
| **干净** | 强制竖屏、深色底、无底部工具栏；开屏仅署名，最短 1.2 秒后淡出 |
| **轻** | 安装包 1.1 MB，minSdk 24（Android 7.0）起，无需 GMS |

## 下载与安装

前往 [**Releases**][releases] 下载最新 `fx991cnx.apk`，传到手机安装（需允许「安装未知来源应用」）。

或用永远指向最新版的稳定直链：

```
https://github.com/AnonUsAl/casio991-apk/releases/latest/download/fx991cnx.apk
```

或者用 adb：

```bash
adb install -r fx991cnx.apk
```

> 仓库根目录的 `fx991cnx.apk` 与 Release 附件来自同一次构建，可任选其一。
>
> 后续升级需使用**同一签名**。从别处拿到的「同名 APK」无法覆盖安装，需先卸载（会清空记忆）。

## 技术栈

```mermaid
flowchart LR
  A["MainActivity<br/>Java · 无 Gradle"] -->|首次启动复制| B["assets/site<br/>→ /data/data/…/files/site"]
  B --> C["LocalServer<br/>127.0.0.1:随机端口"]
  C -->|"同源 HTTP（仅 GET/HEAD）"| D["WebView<br/>深色 + 竖屏"]
  D --> E["casioemu_web.wasm<br/>nX-U8 指令级内核"]
  E --> F["rom.bin<br/>262 KB 原机固件"]
```

| 项目 | 值 |
|---|---|
| 包名 | `com.anonusal.casio991` |
| 版本 | 1.1（versionCode 2） |
| minSdk / targetSdk | 24 / 36 |
| APK 体积 | 1.1 MB |
| 权限 | `INTERNET` —— **仅用于回环**，不请求任何外部网络 |
| 签名 | v1 + v2 + v3（`casio991.keystore` + `.keystore-pass`，均不入库） |
| 依赖 | 零。工具链只用 Android SDK 自带的 `aapt2` / `d8` / `apksigner` / `zipalign` |

**为什么要本地 HTTP 服务？** `file://` 协议下 `fetch()` 与 `WebAssembly.instantiateStreaming()` 会被同源策略拦住。`LocalServer` 在 `127.0.0.1` 上起一个随机端口的极简 HTTP 服务（只实现 GET/HEAD，405 其余方法），让 WebView 以同源 `http://` 方式加载 assets，从而绕开 CORS —— 90 行 Java，零第三方库。

## 自己构建

需要 **macOS / Linux**（默认从 `$HOME/Library/Android/sdk` 找 SDK，可用 `ANDROID_HOME` 覆盖）+ **JDK 17+** + **Android SDK**（`build-tools;36.0.0`、`platforms;android-36`）。

```bash
KS_PASS=你的口令 ./build.sh
```

脚本依次执行：`javac --release 17` → `d8 --min-api 24` → `aapt2 compile/link` → 组装（base.apk + assets + classes.dex）→ `zipalign -f 4` → `apksigner`（v1/v2/v3），最后 `apksigner verify` 并打印 badging 信息自检。

**签名口令不硬编码在脚本里**，按顺序取：

1. 环境变量 `KS_PASS`
2. 根目录 `.keystore-pass`（首次生成 keystore 时自动写入随机口令，`chmod 600`，已 git 忽略）

签名的意义在这儿很实在：**私钥泄露 = 别人能发布一个能覆盖安装的「更新」**。`.keystore` 与 `.keystore-pass` 一起备份、都不入库。

## 常见问题

**需要联网吗？为什么申请 `INTERNET` 权限？**
完全不需要。权限只用于 `127.0.0.1` 回环（本地 HTTP 服务绑在 `INADDR_LOOPBACK`），代码里没有任何外部请求；`useCleartextTraffic` 也是为这条回环 http 开的。可以用 NetGuard / 系统防火墙把它的联网彻底掐掉，功能不受影响。

**和 calculator.weo.asia 网页版有什么区别？**
内核、ROM、界面都同源，区别是不联网、没有地址栏、可以添加到桌面、记忆存在本机而不是浏览器缓存。

**支持哪些机型？**
Android 7.0 及以上，armeabi-v7a / arm64-v8a / x86_64 都行 —— 计算在内核 WASM 里跑，不依赖原生 ABI 库。

**我的记忆存在哪？卸载会丢吗？**
`/data/data/com.anonusal.casio991/files/site` 与 WebView 的 DOM Storage。卸载即清空，重要数据请用悬浮工具栏的「导出记忆」。

**安全软件报毒 / 报「未知来源」？**
未上架任何应用商店，也没有代码签名证书背书，属正常提示。可自行核对源码，或 `KS_PASS=你的口令 ./build.sh` 从本仓库构建一份。

## 版权与免责

本项目为**独立打包作品，非 Casio 官方产品**，与卡西欧计算机株式会社无任何关联。

除固件镜像与商标外，本仓库的代码以 **[GPL-3.0](LICENSE)** 发布 —— 随包分发的模拟内核 [CasioEmuNeo](https://github.com/qiufuyu123/CasioEmuNeo) 本身就是 GPL-3.0，以编译后的 WASM 形式打包，对应源码见上游仓库；网页前端来自 [WENGENG-boop/fx991cnx-web](https://github.com/WENGENG-boop/fx991cnx-web)。

代价是固件的授权也跟着走：

- `assets/site/model/rom.bin`（原机固件镜像）、机身设计与「CASIO」「ClassWiz」等商标**归卡西欧计算机株式会社所有**，不在本项目的 GPL 授权范围内
- 固件与商标**不得用于任何商业用途**；本仓库整体仅供个人学习、研究与备份
- 若权利人认为本仓库内容不妥，请联系删除


<div align="center">
<sub>Built by <a href="https://github.com/AnonUsAl">AnonUsAl</a> · 屿99捏 · QQ 3353739856</sub>
</div>

[releases]: https://github.com/AnonUsAl/casio991-apk/releases/latest
[badge-release]: https://img.shields.io/github/v/release/AnonUsAl/casio991-apk?style=flat-square&label=release&color=f97316
[badge-size]: https://img.shields.io/badge/APK-1.1%20MB-f97316?style=flat-square
[badge-android]: https://img.shields.io/badge/Android-7.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white
[badge-offline]: https://img.shields.io/badge/offline-100%25-22c55e?style=flat-square
[badge-deps]: https://img.shields.io/badge/dependencies-0-blue?style=flat-square
[badge-license]: https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square
[badge-downloads]: https://img.shields.io/github/downloads/AnonUsAl/casio991-apk/total?style=flat-square&color=f97316
