# 轻办公 LiteOffice

低占用、小体积的 Android 办公与阅读应用。原生 Kotlin 外壳加本地界面，文件只在本机处理，不会上传。

**官网：** https://wang01116.github.io/LiteOffice/　｜　**下载：** [Releases](https://github.com/wang01116/LiteOffice/releases/latest)

## 当前版本 v0.3（阶段 2 增强版）

| 类型 | 格式 | 状态 |
|---|---|---|
| PDF | pdf | 原版面、自动裁边、文字重排、夜间反色、缩放、目录、页码跳转、密码 PDF、书签；pdf.js 无法使用时自动改用系统渲染（兼容模式） |
| 电子书 | epub | 目录、章节跳转、图片、翻页模式、书签与标注、阅读进度、封面 |
| 文本 | txt、md | 阅读与编辑保存，自动识别 UTF-8 / UTF-16 / GBK，翻页模式、书签与标注 |
| Word | docx、doc | 阶段 3 |
| Excel | xlsx、xls、csv | 阶段 3 |
| PowerPoint | pptx、ppt | 阶段 4 |

### 阅读
- **翻页方式：** 上下滚动 / 横向滑动 / 仿真翻页（EPUB、TXT）。点屏幕左右侧翻页，点中间显示或隐藏工具栏，也可以拖动翻页
- **书签：** 顶部一键添加；“书签与标注”里集中查看、跳转、删除（PDF 支持书签）
- **文段标注：** 长按选中文字，选择 4 种颜色高亮，可附笔记；点击已标注的文字可改颜色、改笔记、复制、删除
- **配色：** 阅读背景可选跟随主题 / 护眼 / 纸张 / 深灰 / 纯黑 / 自定义背景与文字颜色；字体、字号、行距、两端对齐、首行缩进
- **PDF 手机适配：** 自动裁边、文字重排

### 通用
- 深色 / 浅色 / 自动主题（自动跟随系统夜间模式）；**主题色可自选**
- 悬浮底部导航，横屏适配，屏幕方向可锁定
- 扫描手机文件；**列表 / 网格视图切换**；按类型、目录、搜索、排序浏览
- 书架：分类文件夹、阅读进度；**EPUB / PDF 封面在后台自动识别，不用先打开书**
- 注册为 Word、Excel、PPT、PDF、EPUB、TXT 的系统打开方式，可设为默认
- **检查更新：** 设置里手动检查，或启动时自动检查（可关闭）
- 一键清理缓存（临时文件、分享副本、扫描缓存、封面缩略图），不影响书架、进度、书签、标注和设置

## 隐私与网络
- 文件只在本机处理，不上传。
- 应用声明了联网权限，**仅用于检查更新**：读取 `api.github.com` 上本仓库公开的最新版本信息，不发送任何文件或个人信息。可在“设置 → 启动时自动检查”关闭自动检查。
- 网页界面本身被禁止访问任何外部地址。

## 安装
1. 到 [Releases](https://github.com/wang01116/LiteOffice/releases/latest) 下载 `app-release.apk`，在 Android 8.0 及以上的手机安装（需允许“安装未知来源应用”）。
2. 首次打开授予“所有文件访问”，之后自动扫描。
3. 设为默认：应用内 **设置 → 设为默认打开方式**，或系统设置里的默认应用。

## 更新
应用内 **设置 → 检查更新**，发现新版本后点“下载更新”，下载完成后点通知安装即可。

> **签名一致才能覆盖安装。** 之前的版本使用的是每次构建都不同的临时签名，所以更新前必须卸载。配置固定签名（见下方）后，从配置后的第一个版本开始，之后都可以直接覆盖安装，书架和阅读进度保留。首次换成固定签名的版本时，仍需要先卸载一次旧版。

## 仓库结构
```
.github/workflows/build.yml   GitHub Actions：解压工程、编译、签名、发布 Release
LiteOffice-v0.3.zip           完整 Android 工程源码（压缩包形式）
index.html                    官网（GitHub Pages）
README.md                     本文件
```
工程压缩包里的结构：
```
LiteOffice/
├─ app/src/main/java/com/liteoffice/app/   Kotlin 外壳（MainActivity、Bridge、ShareProvider、PdfNative）
├─ app/src/main/assets/app/index.html      全部界面与阅读逻辑（单文件）
├─ app/src/main/assets/app/lib/            pdf.js（legacy 版）、JSZip、CJK CMap（本地，按需加载）
└─ app/src/main/AndroidManifest.xml        权限与“打开方式”注册
```

## 用 GitHub 编译（只用网页，iOS 也可以）
1. 仓库里 **Add file → Create new file**，文件名 `.github/workflows/build.yml`，粘贴工作流内容并提交。
2. **Add file → Upload files**，上传 `LiteOffice-v0.3.zip`（不要解压），提交。
3. 打开 **Actions**，等 **Build APK** 变绿（约 5 到 8 分钟），到 **Releases** 页下载 APK。
4. 以后升级：上传新的 `LiteOffice-xxx.zip`，工作流会自动选用最近上传的那个压缩包。

### 固定签名（必做，解决“更新必须先卸载”）
在仓库 **Settings → Secrets and variables → Actions → New repository secret** 添加 4 个：

| 名称 | 内容 |
|---|---|
| `KEYSTORE_BASE64` | 密钥库文件的 Base64 文本 |
| `KEYSTORE_PASSWORD` | 密钥库密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |

自己生成密钥：
```bash
keytool -genkeypair -v -keystore release.jks -storetype JKS -alias liteoffice -keyalg RSA -keysize 2048 -validity 36500
base64 -w0 release.jks
```
**请备份好 `release.jks` 和密码，不要上传到仓库。** 丢失后只能换新密钥，到时需要卸载重装一次。

构建时若没有配置这些 Secrets，Actions 日志里会出现黄色警告，并使用临时签名。

## 启用官网
仓库 **Settings → Pages → Build and deployment**：Source 选 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，保存。一两分钟后访问 `https://wang01116.github.io/LiteOffice/`（仓库需要是 Public）。官网会自动读取最新 Release，显示版本号、大小，并把下载按钮指向 APK。

## 路线
- [x] 阶段 1：框架、文件管理、书架、文本阅读与编辑
- [x] 阶段 2：PDF、EPUB 阅读，手机适配阅读，列表 / 网格视图，清理缓存
- [x] 阶段 2 增强：翻页模式、书签与标注、主题色与阅读配色、封面自动识别、检查更新、PDF 兼容模式、固定签名
- [ ] 阶段 3：docx、xlsx、xls 打开、简单编辑、保存与格式转换
- [ ] 阶段 4：pptx 简单编辑，doc、ppt 只读与转换

## 说明
- 使用 `MANAGE_EXTERNAL_STORAGE` 以扫描和保存全机文件，适合自行分发的 APK；如需上架 Google Play，需改为 SAF 授权方案。
- 构建环境：AGP 8.5.2、Gradle 8.7、Kotlin 1.9.24、JDK 17、minSdk 26。版本号由 CI 的构建序号生成（`0.3.<构建序号>`）。
- 第三方组件：[pdf.js](https://github.com/mozilla/pdf.js)（Apache-2.0）、[JSZip](https://github.com/Stuk/jszip)（MIT / GPL 双许可）。

Made by Wangcy
