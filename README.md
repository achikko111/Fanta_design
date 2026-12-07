# Fanta 系列应用下载

免费、公开的 Android 安装包分发仓库。每个应用单独一个 Release，点进对应 Release 即可下载安装包，无需登录 GitHub。

| 应用 | 说明 | 最新版本 | 下载 |
|---|---|---|---|
| **芬达心事**（Fanta chit） | 心情记录与心事随笔 | 1.25.0 (v52) | [打开 Release](../../releases/tag/chit-1.25.0) |
| **Fanta echo** | 白噪音 / 冥想声景播放器，内置繁星页与银河页 | 1.1.6+9 | [打开 Release](../../releases/tag/echo-1.1.6) |
| **Fanta memo** | 备忘与清单 | 1.18.8+52 | [打开 Release](../../releases/tag/memo-1.18.8) |
| **Fanta srch** | 搜索工具 | 1.2.2 (v6) | [打开 Release](../../releases/tag/srch-1.2.2) |

## 安装说明

- 全部为 Android 安装包（`.apk`）。下载后用文件管理器打开即可安装。
- 若系统提示「禁止安装未知来源应用」，请在设置中允许本应用/文件管理器的安装权限。
- 全部四个应用均为 **arm64 单架构包**，适配绝大多数现代 Android 手机。

## 校验值（SHA-256）

| 文件 | SHA-256 |
|---|---|
| Fanta-chit-1.25.0-arm64-v52.apk | `8b14fb7bb1380d4f6bc426d76a665a050054399ed4e8d1c5c4a4d2904b91f005` |
| Fanta-chit-1.24.0-arm64-v51.apk | `80afff1226fa0a0bbc27b9de6985056c6f91def2d336275e28ae9f37f74825ad` |
| fanta_echo-1.1.6+10-arm64.apk | `33b767fd91aed849783be2a62fb1c2e0a81fe970ff6b4bc04cec5072994015f7` |
| fanta_echo-0.1.6+8-arm64.apk | `ca71942fce1bb1be0c91add94b7c3e9f960db8dc7d2b6682b5277b1c2c8c5ec1` |
| fanta_echo-0.1.5+7-arm64.apk | `11c29a019f537c840a5f35bcc70aa43c4737eb7cfe008717b3b4ac1c31867125` |
| Fanta-memo-1.18.8+52.apk | `c3cb35d2331de3a83769a80eb2ab4425729bc768daf8fbe419f2b1400a5f29ff` |
| Fanta-srch-1.2.2-arm64-v6.apk | `a89fd39015dbc2ae254913d83f3a3bed3aec261814fa442beca7906ad198783b` |

每个 Release 内附 `SHA256SUMS.txt`，可用 `sha256sum -c` 校验下载文件完整性。

## 版本历史

- **chit**：1.25.0 为当前版；1.24.0 作为历史版一并附在 chit Release 内。
- **echo**：1.1.6+10 繁星分区卡底色改浅米色 #F0E5CC（卡内文字同步改深色保证可读）、导航栏外侧加浅蓝描边；0.1.6+8 银河封面点击动效仅限被点卡（邻卡无 Q 弹动效、蓝框改不占位覆盖层消除位移）、视频壁纸套加高斯模糊、浅色导航栏改浅蓝；0.1.5+7 浅色主页深蓝化（繁星分区卡 / 导航 / 设置按钮改 #0E2340）与银河封面按 O Relax 1:1 复刻；0.1.4+6 银河页单曲独占、繁星/银河播放互不干扰、云朵图标与纯 arm64 单架构包；0.1.4 统一视频壁纸并下线独立音层；0.1.3 引入 mi relax 四场景 25 条无缝循环音轨；0.1.2 接入 O Relax 全量目录；0.1.1 引入播放器层交叉淡化。历史包未上传，仅保留终版。
- **memo**：1.18.8 当前版。
- **srch**：1.2.2 当前版。
