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

## 更新旧补丁

本版的脚本文件名统一为 `virtues_v17a_*_schinese.rpy`，例如 `virtues_v17a_day02_schinese.rpy`。

已经装过旧版的玩家，请先退出游戏，把旧的 `game/tl/schinese` 整个移到 `game` 目录外备份，然后再安装新版。旧文件和它们自动生成的 `.rpyc` 同时移出后，游戏才会只加载新版文件。

## Windows 安装

1. 退出游戏，解压补丁 ZIP。
2. 将解压后的 `game` 文件夹合并到 `VIRTUES.exe` 所在目录。合并后的路径应为 `VIRTUES-v17a-pc/game/tl/schinese/`。
3. 运行 `VIRTUES.exe`。补丁会在启动时选择简体中文。

## Android 移植方法

**已静态核对 v17a 原包，安卓真机安装待验证。** 此方法使用 Ren’Py 的应用外部游戏目录，保留原版 APK 签名。适用原包的应用包名是 `com.nomeme.virtues`。可参考 [Ren’Py 7.2.2 的外部游戏目录说明](https://renpy.org/doc/html/changelog.html)。

1. 安装 v17a 原版 APK，打开一次后退出。
2. 在手机上开启 USB 调试并连接电脑，使用 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)。确认 `adb devices` 显示设备状态为 `device`。
3. 在解压后的补丁目录运行以下命令。

~~~sh
adb devices
adb shell am force-stop com.nomeme.virtues
adb shell mkdir -p /sdcard/Android/data/com.nomeme.virtues/files/game/tl
adb push game/tl/schinese /sdcard/Android/data/com.nomeme.virtues/files/game/tl/
adb shell ls /sdcard/Android/data/com.nomeme.virtues/files/game/tl/schinese/virtues_v17a_language_default_schinese.rpy
~~~

最后一条命令用于确认补丁放对了位置。重新打开游戏后，先看主菜单是否显示「新游戏」，再新建游戏并跳过序章，检查地图和角色资料是否显示中文。

## 验证状态

- **Windows 实机抽验通过**。已测试安装补丁后默认进入中文，以及开场姓名输入、跳过序章、地图、角色资料、教程、更新日志、民宿和大学界面。
- **Android 静态核对通过，真机验证待完成**。安卓 APK 的 34,075 个对白 ID、对应原文和选项键与电脑版一致，补丁适配的 52 处界面表达式均能在安卓脚本中匹配。手机上的文件访问权限、安装步骤和实际显示仍需真机确认。

## 下载校验与脚本检查

本节针对仓库发布的 `Virtues-v17a-zh-CN-patch.zip`。在下载文件所在目录打开 PowerShell，计算文件的 SHA-256 并与下方公布的值比对。也可以从 [固定版本下载同一份 ZIP](https://github.com/springbear521-art/virtues-v17a-chinese-patch/blob/v17a-zh-cn-r2/Virtues-v17a-zh-CN-patch.zip?raw=true)。

~~~powershell
(Get-FileHash -LiteralPath .\Virtues-v17a-zh-CN-patch.zip -Algorithm SHA256).Hash
~~~

~~~text
9e970923229e78ee8dce5ee66f606290c4f740ae03595aa912a050f7e9f94a8f
~~~

校验值一致表示文件与这里记录的发布件一致。要检查运行行为，可以先解压并用文本编辑器查看 `game/tl/schinese/`。本包包含 565 个可读的 `.rpy` 源文件、1 个字体文件和 1 份字体授权文本。

Ren’Py 会在启动时执行以下三份脚本中的 Python 初始化代码。

| 文件 | 用途 |
| --- | --- |
| `virtues_v17a_game_ui_schinese.rpy` | 将原版界面的可见文字接到中文译文 |
| `virtues_v17a_names_schinese.rpy` | 显示中文角色名和称呼 |
| `virtues_v17a_language_default_schinese.rpy` | 启动时选择简体中文 |

发布者已静态检查 ZIP 路径、文件类型和上述初始化代码。下载者可检查源码，并在原版游戏的独立副本里试运行。

## 致谢与字体

原游戏由 NoMeme3D 制作。本补丁使用 Huawei Device Co., Ltd. 的 **HarmonyOS Sans SC** 字体，原始字体及其授权文件随补丁附上。
