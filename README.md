# FnPlus 官方发布与键盘配置库

**按住即显，丢掉你的机械键盘纸质说明书。**

本仓库为 **FnPlus** 官方公开分发仓库，提供 **Windows / macOS 安装包、SHA-256 完整性校验、公开问题反馈（Issues）** 以及 **87 款经过官方说明书 / QMK 固件逐键核验的机械键盘 Fn 配置文件（`profiles/`）**。

- 🌐 **官方网站**：[https://fnplus.xunshanai.com](https://fnplus.xunshanai.com)
- 📦 **最新版本下载（v0.2.1）**：[前往 Releases 下载安装包与查看 SHA-256](https://github.com/Star945/FnPlus-Releases/releases/latest)
- ☁️ **国内蓝奏云高速备用网盘**：[前往蓝奏云文件夹](https://wwasg.lanzouv.com/b01jtn022d)（提取码：`a8qt`，含 `.zip` 打包版，不限速）
- 💖 **正版永久买断（7 天免费试用 · 限时 8 折 ¥3.99 / 3 台设备）**：[爱发电官方主页 (afdian.com/a/xunshanai)](https://afdian.com/a/xunshanai)
- 🐛 **问题反馈 / 键盘纠错 / 新型号适配**：[提交 Issue](https://github.com/Star945/FnPlus-Releases/issues/new/choose)

---

## 核心特性

- **后台静默不足 1 MB**：纯原生托盘守护架构，后台常驻仅占 **0.2 ~ 0.9 MB** 内存；打开设置界面也在 200 MB 以内，关闭窗口立即完全释放。
- **2× HiDPI 锐利悬浮 HUD**：支持 1080p / 2K / 4K / 5K 跨屏自适应、柔和悬浮阴影、阻尼圆形旋钮、全键盘视图与极简功能浮岛双形态。
- **小配列必备锁键 OSD**：按下 CapsLock / NumLock / ScrollLock 弹出零干扰方圆或苹果级微胶囊指示灯。
- **多键盘自动识别切换**：基于底层物理设备句柄，桌面同时放多把机械键盘敲哪把自动切哪把。
- **零按键隐私承诺**：绝不记录、存储或上传任何击键文本、密码或应用窗口标题；激活后断网也能永久离线使用。

---

## 快速下载（v0.2.1）

| 平台 | 推荐安装包 | 官网加速直链 |
|---|---|---|
| **Windows (x64 安装版)** | `FnPlus_0.2.1_x64-setup.exe` | [立即下载](https://fnplus.xunshanai.com/api/v1/releases/download/win-setup) |
| **Windows (x64 免安装绿色版)** | `FnPlus_0.2.1_x64_portable.exe` | [立即下载](https://fnplus.xunshanai.com/api/v1/releases/download/win-portable) |
| **macOS (Apple Silicon M1–M4)** | `FnPlus_0.2.1_aarch64.dmg` | [立即下载](https://fnplus.xunshanai.com/api/v1/releases/download/mac-arm64) |
| **macOS (Intel x64)** | `FnPlus_0.2.1_x64.dmg` | [立即下载](https://fnplus.xunshanai.com/api/v1/releases/download/mac-x64) |

> **国内蓝奏云高速备用**：如果 GitHub 或直链下载较慢，可前往 [蓝奏云文件夹](https://wwasg.lanzouv.com/b01jtn022d)（提取码：`a8qt`）直接下载对应平台的 `.zip` 解压即用。

> **macOS 首次安装提示**：未公证独立应用首次打开若提示「Apple 无法验证 FnPlus」，将 `FnPlus.app` 拖入「应用程序」后在终端执行：
> ```bash
> xattr -cr /Applications/FnPlus.app
> ```
> 并在「系统设置 → 隐私与安全性 → 辅助功能 / 输入监控」中勾选 FnPlus 即可全局呼出。

---

## 公开键盘配置库（`profiles/` · 已核验 87 款）

所有配置文件均遵循 **「宁缺毋滥」** 原则，附带官方 QMK 固件源码链接或实机说明书出处（见各 JSON 文件的 `sources` 字段），并同步通过官网 CDN 与 jsDelivr 免费分发：

- 官网 CDN：`https://fnplus.xunshanai.com/profiles/index.json`
- jsDelivr CDN：`https://cdn.jsdelivr.net/gh/Star945/FnPlus-Releases@main/profiles/index.json`

> **坦诚说明**：虽然每份配置都已对照官方说明书或 QMK 固件核验，但市面上键盘型号与生产批次众多，同型号也可能因批次或固件升级存在个别键位差异。在 FnPlus 软件内点击任意键帽即可 3 秒修改，并可附带说明书照片一键提交纠错，或直接在本仓库提交 Issue / PR 共建！

| 品牌 | 已收录数量 | 代表型号 |
|---|---:|---|
| **Keychron** | 21 款 | C1 Pro、K1 Pro、K10 Max、K10 Pro、K2 Max、K2 Pro 等 21 款 |
| **NuPhy** | 8 款 | Air60 V2、Air75 V2、Air96 V2、Gem80、Halo65 V2、Halo75 V2 等 8 款 |
| **IQUNIX** | 5 款 | F97 漫游指南 / 涂鸦日记、Magi65 / Magi65 Pro（QMK/VIA）、MQ80（QMK/VIA 矮轴铝坨坨）、OG80 虫洞 / 快乐柠檬、ZX75 重力波 / 暗夜黑 |
| **RK (Royal Kludge)** | 5 款 | M75（OLED+旋钮）、R65、R75 / R75 Pro、RK61（三模/QMK分版本）、S98（屏幕+旋钮） |
| **VGN** | 5 款 | A75 磁轴、N75 Pro（旋钮版）、N75、S99 / S99 Pro、V87 / V87 Pro |
| **狼蛛 AULA** | 5 款 | F75 / F75 Pro、F87 / F87 Pro、F99 Pro（旋钮版）、F99（无旋钮版）、S98 Pro（屏幕+旋钮） |
| **迈从 MCHOSE** | 5 款 | G75 Pro、G87、K99 / K99 V2、X75 / X75 V2、Z75 / Z75S |
| **IKBC** | 4 款 | C104 / C210、C87 / C200、W200 / W210 无线版、Z200 Pro |
| **LEOBOG** | 4 款 | A75 摇杆版、Hi75 / Hi75C、Hi8 / Hi8 SE、K81 / K81 Pro |
| **MonsGeek** | 4 款 | M1 (QMK/VIA)、M2 (QMK/VIA)、M3 (QMK/VIA)、M5 (QMK/VIA) |
| **ROG** | 4 款 | 夜魔 Azoth / Azoth Extreme、魔导士 RX Low Profile、游侠 II RX / NX 全尺寸、游侠 II 98 无线版 (Scope II 96) |
| **珂芝 KZZI** | 4 款 | G68 / G68 SE、K75 / K75 Pro、K98、Z98 / Z98 Pro |
| **贱驴 JamesDonkey** | 3 款 | A3 3.0、R2 / SR2、RS2 3.0 |
| **SKN 青龙** | 2 款 | 青龙 3.0、青龙 4.0 / 4.0 Ultra |
| **Glorious** | 1 款 | GMMK Pro |
| **HHKB** | 1 款 | Professional Hybrid / Classic |
| **Lemokey** | 1 款 | P1 Pro |
| **Leopold 利奥博德** | 1 款 | FC660M / FC660C |
| **SKN** | 1 款 | 九凤（104键全尺寸） |
| **WOBKEY** | 1 款 | Rainy75（标准/Pro/Lite） |
| **七彩虹 Colorful** | 1 款 | 隐星 KB8 Pro |
| **杜伽 Durgod** | 1 款 | K320W 金牛座三模 |

---

## 参与配置共建与纠错

1. **软件内一键提交（推荐）**：在 FnPlus 软件内修改好按键后，点击顶部 **「纠错 / 传说明书」** 附带说明书拍照或官方 PDF 即可直传审核。
2. **在本仓库提交 Issue / PR**：
   - 在 [Issues](https://github.com/Star945/FnPlus-Releases/issues) 提交你的键盘型号、说明书照片或实测键位差异；
   - 或直接修改 / 新增 [`profiles/`](./profiles) 中的 JSON 文件并发起 Pull Request（请务必在 `sources` 中注明官方说明书或固件来源）。
