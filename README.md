# SparRead-
SparRead：本地优先的 Android 小说阅读器，基于 Kotlin + Jetpack Compose 与 Mochi Compose。支持 TXT/EPUB/PDF、在线书源与 Legado 书源、OPDS 书库、TTS 朗读和系统媒体控制。
# SparRead

SparRead 是一个本地优先的 Android 小说阅读器，使用 Kotlin 和 Jetpack Compose 开发，界面基于 Mochi Compose 的橙红主题与毛玻璃质感。它把找书、看书、听书放在一个 App 里：既能从文件管理器打开本地书籍，也能接入在线书源和 OPDS 书库；书架、进度、书签、划线、想法和阅读设置全部保存在本机。

## 功能

- **本地书籍**：支持 TXT、EPUB、PDF；文字版 PDF 自动抽取文本，扫描版 PDF 按页渲染；自动识别章节，支持前言、序章、楔子、尾声、番外等标题。
- **在线书源**：内置番茄、起点、七猫等书源，支持搜索、发现、详情、目录、正文；兼容 Legado（阅读）JSON 书源导入/导出，规则支持 CSS、XPath、JSONPath、正则和 JS。
- **书库接入**：支持 Kavita、Komga、Calibre、Talebook、Suwayomi、Booklore 和自定义 OPDS 1.2/2.0 目录；可选 Z-Library 登录搜索与下载。
- **阅读体验**：目录正/倒序、书签、划线想法、字号/行距/字体、五种背景、四种翻页模式、亮度与护眼模式、进度自动保存。
- **TTS 朗读**：系统 TTS 章节朗读、段落高亮、自动下一章、语速调节；支持后台、锁屏继续播放，通知栏/系统媒体播放器显示书名、章节和封面。
- **本地优先**：书架、进度、书签、划线、设置、书源和书库凭据都保存在本机，不需要自建后台服务。

## 技术栈

- Kotlin 2.3.21、Jetpack Compose
- Mochi Compose / Mochi Icons 0.8.5
- AGP 9.0.1、Gradle 9.3.0、compileSdk 36、minSdk 23
- Jsoup、JsoupXpath、Mozilla Rhino（书源规则）
- PDFBox-Android、Android PdfRenderer
- Android TTS、Foreground Service、MediaSession

## 构建

需要 JDK 17 和 Android SDK：

```bash
gradle :app:assembleDebug
```

产物：`app/build/outputs/apk/debug/app-debug.apk`。

## 说明

本项目为个人学习与技术交流项目，与番茄小说、起点读书、七猫小说、Legado、Z-Library 等官方无关。应用不运营内容服务器，不提供小说内容的分发服务；在线内容来自公开页面/接口或用户自行导入的书源。VIP/付费章节需要对应账号或官方授权，应用不绕过付费限制。请遵守当地法律法规及内容平台的使用条款。
