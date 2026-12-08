# Fanta 系列应用下载

四个产品已各自独立成仓库，**每个仓库保存该产品的全部历史版本**：旧版本永久保留，不覆盖、不删除，可随时回滚。

| 应用 | 说明 | 当前版本 | 仓库 |
|---|---|---|---|
| **Fanta echo** | 白噪音 / 冥想声景播放器，内置「繁星」与「银河」两页 | 1.4.0+15 | [achikko111/Fanta-echo](https://github.com/achikko111/Fanta-echo) |
| **Fanta chit** | 心情记录与心事随笔 | 1.5.0+56 | [achikko111/Fanta-chit](https://github.com/achikko111/Fanta-chit) |
| **Fanta memo** | 备忘与清单，含桌面小部件、每日提醒与完成音效 | 1.18.9+53 | [achikko111/Fanta-memo](https://github.com/achikko111/Fanta-memo) |
| **Fanta srch** | 轻量搜索直达工具，含 4×1 小部件与悬浮输入窗 | 1.3.0+6 | [achikko111/Fanta-srch](https://github.com/achikko111/Fanta-srch) |

## 本仓库的定位

`Fanta_design` 保留为设计与历史存档：原有的 Release 与安装包不删除，仍可下载，但不再更新。新版本一律发布到上表四个独立仓库，每个仓库的 README 内有完整版本表与直接下载链接。

## 安装说明

- 全部为 Android 安装包（`.apk`），下载后用文件管理器打开即可安装。
- 若系统提示「禁止安装未知来源应用」，请在设置中允许文件管理器或对应应用的安装权限。
- 全部版本签名一致（SHA-1 `cc536f3e22f2ae1baea1d605b3b30d45a58ed80f`），可直接覆盖安装，不必先卸载。
- 各仓库的每个 Release 内附 `SHA256SUMS.txt`，可 `sha256sum -c` 校验完整性。
