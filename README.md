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

打开 NoMeme 的官方 itch.io 页面，在 **Download** 区域找到 `virtues-v17a-android.apk`，点击该项旁边的 **Download**。下载后在手机上安装 APK，打开游戏一次，再退出。[到 itch.io 下载原版 v17a APK](https://nomeme.itch.io/virtues)

在电脑上下载并解压汉化补丁 ZIP。解压后应能看到一个 `game` 文件夹。[下载汉化补丁 ZIP](./Virtues-v17a-zh-CN-patch.zip?raw=true)

### 方法一  USB 文件传输

1. 用数据线连接手机和电脑，解锁手机，在 USB 通知中选择「文件传输」。
2. 在电脑的文件资源管理器打开「此电脑 → 手机 → 内部共享存储」，找到 `Android/data/com.nomeme.virtues/files/`。
3. 把补丁解压出来的整个 `game` 文件夹复制到 `files` 里面。复制后的路径应是 `Android/data/com.nomeme.virtues/files/game/tl/schinese/`。
4. 重新打开游戏，主菜单出现「新游戏」等中文文字就表示补丁已加载。

这个目录能直接打开并写入时，复制文件夹就能完成安装。如果目录看不到，或复制时提示无法访问，使用下面的 ADB 方法。

### 方法二  ADB 复制（以 Windows 为例）

Platform-Tools 是给**电脑**下载的工具包。其中的 `adb.exe` 负责把电脑上的补丁文件复制到手机。已有可用的 `adb` 时，可以跳过第 1 步，后续命令用 `adb` 运行。

1. 在电脑打开 Google 官方下载页，在 **Downloads** 中选 **Download SDK Platform-Tools for Windows**。下载 ZIP 并解压，把里面的 `platform-tools` 文件夹放到补丁的 `game` 文件夹旁边。此时在同一层应能看到 `game` 和 `platform-tools`，后者里面有 `adb.exe`。[下载 Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
2. 在手机「设置 → 关于手机」连续点按「版本号」7 次，开启开发者选项。各品牌的位置和名称可能不同。回到设置搜索「开发者选项」，打开「USB 调试」，用数据线连接电脑。手机弹出「允许 USB 调试」时点「允许」。[Android 官方操作说明](https://developer.android.com/studio/debug/dev-options)
3. 在电脑的文件资源管理器打开同时包含 `game` 和 `platform-tools` 的目录。在地址栏输入 `powershell` 并回车，然后运行下列命令。复制完成后重新打开游戏。

~~~powershell
.\platform-tools\adb.exe push .\game /sdcard/Android/data/com.nomeme.virtues/files/
~~~

如果 ADB 提示找不到设备，在同一个窗口运行 `.\platform-tools\adb.exe devices`。设备状态应为 `device`。如果显示 `unauthorized`，请解锁手机并确认调试授权。

## 验证状态

- **Windows 实机抽验通过**。已测试安装补丁后默认进入中文，以及开场姓名输入、跳过序章、地图、角色资料、教程、更新日志、民宿和大学界面。
- **Android 16 真机抽验通过**。已通过 ADB 将补丁复制到应用外部目录，确认原版 APK 能加载补丁，且中文主菜单与跳过序章后地图的「快进」「回退」「菜单」显示正常。安卓原包的 34,075 个对白 ID、对应原文和选项键与电脑版一致。
- **Ren’Py 触屏测试通过**。已验证首次启动默认简体中文、语言切换和重启后保留选择，并检查对白工具栏、「关于」和开场更新日志的中文链接显示。
- **r4 触屏界面抽验通过**。已在 Ren’Py 触屏测试环境检查番外篇链接、脱困提示、新旧存档的日期，以及卧室按钮。
- **r5 触屏界面抽验通过**。已在 Ren’Py 触屏环境验证三档字号、重启后保留字号，以及保存、读取和存档说明的中文显示。

## 下载校验与脚本检查

本节针对仓库发布的 `Virtues-v17a-zh-CN-patch.zip`。在下载文件所在目录打开 PowerShell，计算文件的 SHA-256 并与下方公布的值比对。也可以从 [固定版本下载同一份 ZIP](https://github.com/springbear521-art/virtues-v17a-chinese-patch/blob/v17a-zh-cn-r5/Virtues-v17a-zh-CN-patch.zip?raw=true)。

~~~powershell
(Get-FileHash -LiteralPath .\Virtues-v17a-zh-CN-patch.zip -Algorithm SHA256).Hash
~~~

~~~text
2d5de5991903abc36bde542e69d9572e7551ea14ea335b852adf535edef35602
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

### v17a-zh-cn-r5

- 「设置」新增 100%、110%、120% 三档字体大小，可调节对白和界面文字，并在重启后保留选择。
- 保存和读取界面补齐自动存档、快速存档和版本标记。安卓保存说明改用「长按」提示。
- 补齐旧存档标题里的简写星期和时段。旧存档缩略图仍显示保存时的截图。

### v17a-zh-cn-r4

- 修复「番外篇」三个链接显示为方框的问题。
- 汉化「脱困」入口和弹窗说明。
- 在保存和读取画面显示中文游戏日期。已有存档的标题也会显示中文日期。
- 汉化卧室的「支线回放」「结局」「一起睡…」「睡觉」四个按钮。

### v17a-zh-cn-r3

- 在「设置 → 语言」加入「简体中文」和「English」。首次启动默认使用简体中文，并记住此后的选择。
- 汉化触屏版地图右下角的「快进」「回退」「菜单」，并补译对白工具栏的「自动播放」「隐藏界面」等按钮。
- 修复「关于」页的「原曲链接」和开场更新日志展开链接显示为方框的问题。
