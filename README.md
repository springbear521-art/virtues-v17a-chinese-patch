# Virtues v17a 简体中文汉化补丁

《美德》（V.I.R.T.U.E.S.）v17a 的非官方简体中文补丁，适用于对应版本的 Windows 和 Android 原版。包含对白、旁白、选项、角色译名和地图等界面文字。请自备 v17a 原版游戏。

**[下载 Virtues v17a 简体中文补丁 ZIP](./Virtues-v17a-zh-CN-patch.zip?raw=true)**

## Windows 安装

1. 退出游戏，解压补丁 ZIP。
2. 将解压后的 `game` 文件夹合并到 `VIRTUES.exe` 所在目录。合并后的路径应为 `VIRTUES-v17a-pc/game/tl/schinese/`。
3. 运行 `VIRTUES.exe`。补丁会在启动时选择简体中文。

## Android 移植方法

适用原包为 v17a，应用包名为 `com.nomeme.virtues`。安装原版 APK 后先打开一次，再退出。用 USB 连接已打开 USB 调试的手机，在电脑上使用 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)。

在解压后的补丁目录中运行以下命令。

~~~sh
adb devices
adb shell am force-stop com.nomeme.virtues
adb shell mkdir -p /sdcard/Android/data/com.nomeme.virtues/files/game/tl
adb push game/tl/schinese /sdcard/Android/data/com.nomeme.virtues/files/game/tl/
~~~

重新打开游戏，检查主菜单是否出现「新游戏」。也可用允许写入应用目录的文件管理方式，将 `schinese` 文件夹复制到 `Android/data/com.nomeme.virtues/files/game/tl/`。移植采用 Ren’Py 的外部游戏目录，原版 APK 可保持原签名。

## 验证与字体

Windows 已抽验开场、跳过序章、地图和角色资料。Android 原包的 34,075 个对白 ID 和对应原文与 Windows 一致，52 处屏幕适配均匹配。Android 真机安装仍待验证。

原游戏由 NoMeme3D 制作。本补丁使用 Huawei Device Co., Ltd. 的 **HarmonyOS Sans SC** 字体，原始字体及其授权文件随补丁附上。
