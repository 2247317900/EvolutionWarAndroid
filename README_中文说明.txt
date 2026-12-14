进化战争：文明崛起 - Android 项目
====================================
本项目包含一个离线 HTML5 策略游戏，以及 Android WebView 外壳。
安装包尚未编译；此 ZIP 是可构建的 Android Studio 项目源码，不是 APK。

推荐构建方式（Windows 11）：
1. 安装 Android Studio（稳定版）和 Android SDK Platform 35。
2. 解压本项目，在 Android Studio 中打开 EvolutionWarAndroid 文件夹。
3. 等待 Gradle 同步完成。
4. 选择 Build > Build Bundle(s) / APK(s) > Build APK(s)。
5. APK 通常位于 app/build/outputs/apk/debug/app-debug.apk。

无需电脑的云端构建方式：
1. 将 ZIP 解压，把项目内容上传到自己的 GitHub 仓库。
2. 打开仓库 Actions，运行 “Build Android APK” 工作流。
3. 工作流完成后，在该次运行页面下载 EvolutionWar-debug-apk artifact。
4. 解压 artifact，得到 app-debug.apk，传到手机安装。
注意：GitHub 账号/仓库需要由你自己创建；此流程会在 GitHub 云端构建。

手机安装：
Android 需要允许你所用文件管理器/浏览器“安装未知应用”后再安装 APK。
此游戏不申请网络权限，游戏内容本身离线运行。首次安装的 debug APK 未经过商店签名。
