# Fanta 系列应用下载

免费、公开的 Android 安装包分发仓库。共 4 个项目，**每个项目只保留一个 Release**：后续版本更新直接在对应项目的 Release 内替换安装包（tag 固定为 `项目名-当前版本`），无需登录 GitHub。

| 应用 | 说明 | 当前版本 | 下载 |
|---|---|---|---|
| **Fanta chit** | 心情记录与心事随笔 | 1.25.0 (v52) | [打开 Release](../../releases/tag/chit-1.25.0) |
| **Fanta echo** | 白噪音 / 冥想声景播放器，内置繁星页与银河页 | 1.1.6+11 | [打开 Release](../../releases/tag/echo-1.1.6) |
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
| fanta_echo-1.1.6+11-arm64.apk | `be214451630a8d28440e51ab220105627a51b01545979bec4bdc894cde22f223` |
| Fanta-memo-1.18.8+52.apk | `c3cb35d2331de3a83769a80eb2ab4425729bc768daf8fbe419f2b1400a5f29ff` |
| Fanta-srch-1.2.2-arm64-v6.apk | `a89fd39015dbc2ae254913d83f3a3bed3aec261814fa442beca7906ad198783b` |

每个 Release 内附 `SHA256SUMS.txt`，可用 `sha256sum -c` 校验下载文件完整性。

## 版本历史

- **chit**：1.25.0 为当前版；1.24.0 作为历史版一并附在 chit Release 内。
- **echo**：1.1.6+11 当前版——繁星分区卡底色改暖棕 #55463D（卡内文字浅暖白）、导航栏外侧浅蓝描边；此前版本（深蓝主页、O Relax 封面复刻、视频壁纸高斯模糊、云朵图标、纯 arm64 包等改动）均已并入当前 Release，历史 Release 已清理。
- **memo**：1.18.8 当前版。
- **srch**：1.2.2 当前版。
