# Fanta 系列应用下载

免费、公开的 Android 安装包分发仓库。共 4 个项目，**每个项目只保留一个 Release**：后续版本更新直接在对应项目的 Release 内替换安装包（tag 固定为 `项目名-当前版本`），无需登录 GitHub。

| 应用 | 说明 | 当前版本 | 下载 |
|---|---|---|---|
| **Fanta chit** | 心情记录与心事随笔 | 1.25.0 (v52) | [打开 Release](../../releases/tag/chit-1.25.0) |
| **Fanta echo** | 白噪音 / 冥想声景播放器，内置繁星页与银河页 | 1.4.0+15 | [打开 Release](../../releases/tag/echo-1.4.0) |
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
| fanta_echo-1.4.0+15-arm64.apk | `648b020b9fb3ff863f6c62ed5fa0dab693ddb7a50218a122ee4bb1eef43184d8` |
| Fanta-memo-1.18.8+52.apk | `c3cb35d2331de3a83769a80eb2ab4425729bc768daf8fbe419f2b1400a5f29ff` |
| Fanta-srch-1.2.2-arm64-v6.apk | `a89fd39015dbc2ae254913d83f3a3bed3aec261814fa442beca7906ad198783b` |

每个 Release 内附 `SHA256SUMS.txt`，可用 `sha256sum -c` 校验下载文件完整性。

## 版本历史

- **chit**：1.25.0 为当前版；1.24.0 作为历史版一并附在 chit Release 内。
- **echo**：1.4.0+15 当前版——底栏可伸展并显示正在播放（银河=音波+标题，繁星=所选项目，双页=「xxx 与 xxx」），接入 audio_service 后台播放与系统媒体通知（繁星/银河/繁星银河），长按中间条呼出混音台，预设支持银河曲目，图标 Q 弹收窄到图标本身。1.3.0+14 取消重叠播放，改单播放器 gapless 循环。1.2.0+13 起 O Relax 38 张专辑原样替换、混音台定时关闭（最长 3h）。1.1.6+12 应用图标更换为云朵耳机新图（含自适应图标，背景 #FEF5EC）；繁星分区卡底色暖棕 #55463D（卡内文字浅暖白）；导航栏外侧浅蓝描边；此前版本改动均已并入历史。
- **memo**：1.18.8 当前版。
- **srch**：1.2.2 当前版。
