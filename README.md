# Virtues v17a 简体中文汉化补丁

《美德》（V.I.R.T.U.E.S.）v17a 的非官方简体中文补丁，适用于对应版本的 Windows 和 Android 原版。请自备游戏本体。

**[下载 Virtues v17a 简体中文补丁 ZIP](./Virtues-v17a-zh-CN-patch.zip?raw=true)**

## 翻译方式与覆盖范围

**本补丁以 AI 翻译为主。** 项目沿用了部分已有译文，其余内容由 AI 按场景分批翻译，并在单独一轮中对照原文复核。脚本根据 Ren’Py 翻译 ID 和原文键写回，检查插值变量、格式标签和重复键。

| 范围 | 完成情况 |
| --- | --- |
| 对白与旁白 | v17a 提取清单中的 **34,075 个对白 ID** 均有简体中文译文，涵盖主线、支线和分支 |
| 分支选项 | **343 处选项**均已覆盖，对应 251 个不同的原文键 |
| 界面 | 补译 **271 条**界面与动态文本，含开场姓名输入、跳过序章后的地图、日期、角色资料、互动提示、民宿、大学、教程和更新日志 |
| 角色称呼 | 统一固定人名及说话人称呼。例如 Vera 译为维拉，Senning 译为森柠，Theo 译为西奥。玩家输入的姓名按原样显示 |

以上数字按可提取文本统计。部分剧情图片里的文字和个别动态提示仍随游戏逐场检查，后续分支的显示和译文质量也在逐步复核。

## Windows 安装

1. 退出游戏，解压补丁 ZIP。
2. 将解压后的 `game` 文件夹合并到 `VIRTUES.exe` 所在目录。合并后的路径应为 `VIRTUES-v17a-pc/game/tl/schinese/`。
3. 运行 `VIRTUES.exe`。首次启动默认使用简体中文，可在「设置 → 语言」切换。

## Android 安装

1. 安装 v17a 原版 APK，打开一次后退出。
2. 在电脑上准备好 `adb`。手机开启 USB 调试，连接电脑并同意调试授权。[下载 Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
3. 解压补丁，在能看到 `game` 文件夹的目录打开终端，运行下方命令。复制完成后重新打开游戏。

~~~sh
adb push game /sdcard/Android/data/com.nomeme.virtues/files/
~~~

如果电脑在 USB 文件传输模式下能打开手机上的 `Android/data/com.nomeme.virtues/files/`，也可以直接把 `game` 文件夹复制到那里。ADB 找不到设备时，用 `adb devices` 查看连接，状态应为 `device`。

## 验证状态

- **Windows 实机抽验通过**。已测试安装补丁后默认进入中文，以及开场姓名输入、跳过序章、地图、角色资料、教程、更新日志、民宿和大学界面。
- **Android 16 真机抽验通过**。已通过 ADB 将补丁复制到应用外部目录，确认原版 APK 能加载补丁，且中文主菜单与跳过序章后地图的「快进」「回退」「菜单」显示正常。安卓原包的 34,075 个对白 ID、对应原文和选项键与电脑版一致。
- **Ren’Py 触屏测试通过**。已验证首次启动默认简体中文、语言切换和重启后保留选择，并检查对白工具栏、「关于」和开场更新日志的中文链接显示。

## 下载校验与脚本检查

本节针对仓库发布的 `Virtues-v17a-zh-CN-patch.zip`。在下载文件所在目录打开 PowerShell，计算文件的 SHA-256 并与下方公布的值比对。也可以从 [固定版本下载同一份 ZIP](https://github.com/springbear521-art/virtues-v17a-chinese-patch/blob/v17a-zh-cn-r3/Virtues-v17a-zh-CN-patch.zip?raw=true)。

~~~powershell
(Get-FileHash -LiteralPath .\Virtues-v17a-zh-CN-patch.zip -Algorithm SHA256).Hash
~~~

~~~text
56013c30595a96ebe447698725e12116469e21a2320e117a5b78fb24ea4c1b3a
~~~

校验值一致表示文件与这里记录的发布件一致。要检查运行行为，可以先解压并用文本编辑器查看 `game/tl/schinese/`。本包包含 565 个可读的 `.rpy` 源文件、1 个字体文件和 1 份字体授权文本。

Ren’Py 会在启动时执行以下三份脚本中的 Python 初始化代码。

| 文件 | 用途 |
| --- | --- |
| `virtues_v17a_game_ui_schinese.rpy` | 加入语言选项，并将原版界面的可见文字接到中文译文 |
| `virtues_v17a_names_schinese.rpy` | 显示中文角色名和称呼 |
| `virtues_v17a_language_default_schinese.rpy` | 首次启动选择简体中文，之后使用保存的语言设置 |

发布者已静态检查 ZIP 路径、文件类型和上述初始化代码。下载者可检查源码，并在原版游戏的独立副本里试运行。

## 致谢与字体

原游戏由 NoMeme3D 制作。本补丁使用 Huawei Device Co., Ltd. 的 **HarmonyOS Sans SC** 字体，原始字体及其授权文件随补丁附上。

## 更新记录

### v17a-zh-cn-r3

- 在「设置 → 语言」加入「简体中文」和「English」。首次启动默认使用简体中文，并记住此后的选择。
- 汉化触屏版地图右下角的「快进」「回退」「菜单」，并补译对白工具栏的「自动播放」「隐藏界面」等按钮。
- 修复「关于」页的「原曲链接」和开场更新日志展开链接显示为方框的问题。
