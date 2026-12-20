# 轻办公 LiteOffice
 
低占用、小体积的 Android 办公与阅读应用。原生 Kotlin 外壳加本地离线界面，没有联网权限，文件只在本机处理。
 
**官网：** https://wang01116.github.io/LiteOffice/　｜　**下载：** [Releases](https://github.com/wang01116/MiniOffice/releases/latest)
 
## 当前版本 v0.2（阶段 2）
 
| 类型 | 格式 | 状态 |
|---|---|---|
| PDF | pdf | 阅读：原版面、自动裁边、文字重排、夜间反色、缩放、目录、页码跳转、密码 PDF |
| 电子书 | epub | 阅读：目录、章节跳转、图片、字体与排版、阅读进度、封面 |
| 文本 | txt、md、csv | 阅读与编辑保存，自动识别 UTF-8 / UTF-16 / GBK |
| Word | docx、doc | 阶段 3 |
| Excel | xlsx、xls | 阶段 3 |
| PowerPoint | pptx、ppt | 阶段 4 |
 
未支持编辑的格式，目前可以“用其他应用打开”或分享。
 
### 通用功能
- 深色 / 浅色 / 自动主题，悬浮底部导航栏，横屏适配
- 扫描手机文件，按类型、目录、搜索、排序浏览，**列表 / 网格视图切换**
- 书架：加入书架、自建分类文件夹、封面缩略图、阅读进度，同样支持网格 / 列表
- 注册为 Word、Excel、PPT、PDF、EPUB、TXT 的系统打开方式，可设为默认
- **一键清理缓存**（临时文件、分享副本、扫描缓存、封面缩略图），不影响书架、进度和设置
- 屏幕方向可锁定为竖屏或横屏
 
### 手机适配阅读
- **PDF 自动裁边：** 去掉页面四周空白，让正文铺满屏幕宽度
- **PDF 文字重排：** 提取文字并按手机宽度换行，可调字号、行距、背景、字体、两端对齐、首行缩进
- **EPUB：** 统一排版，不受书中固定样式影响，横屏时正文居中、限制行宽
 
## 安装
1. 到 [Releases](https://github.com/wang01116/MiniOffice/releases/latest) 下载 `app-release.apk`，在 Android 8.0 及以上的手机安装（需允许“安装未知来源应用”）。
2. 首次打开授予“所有文件访问”，之后自动扫描。
3. 设为默认：应用内 **设置 → 设为默认打开方式**，或系统设置里的默认应用。
 
> 目前使用的是自动生成的临时签名，每次构建的签名不同，更新版本前需要先卸载旧版。固定签名的做法见下方。
 
## 仓库结构
```
.github/workflows/build.yml   GitHub Actions：自动解压工程并编译 APK、发布 Release
LiteOffice-stage2.zip         完整 Android 工程源码（压缩包形式）
index.html                    官网（GitHub Pages）
README.md                     本文件
```
工程压缩包里的结构：
```
LiteOffice/
├─ app/src/main/java/com/liteoffice/app/   Kotlin 外壳（MainActivity、Bridge、ShareProvider）
├─ app/src/main/assets/app/index.html      全部界面与阅读逻辑（单文件）
├─ app/src/main/assets/app/lib/            pdf.js、JSZip、CJK CMap（本地离线，按需加载）
└─ app/src/main/AndroidManifest.xml        权限与“打开方式”注册
```
 
## 用 GitHub 编译（只用网页，iOS 也可以）
1. 新建仓库（建议 Public，官网需要 Public 仓库）。
2. **Add file → Create new file**，文件名 `.github/workflows/build.yml`，粘贴工作流内容并提交。
3. **Add file → Upload files**，上传 `LiteOffice-stage2.zip`（不要解压），提交。
4. 打开 **Actions**，等 **Build APK** 变绿（约 5 到 8 分钟），在 **Releases** 页下载 APK。
5. 以后升级：上传新版本的 `LiteOffice-stageN.zip`（名字里的数字更大即可），工作流会自动选用编号最大的压缩包。可以删除旧的 zip。
 
### 固定签名（建议）
```bash
keytool -genkeypair -v -keystore release.jks -alias lite -keyalg RSA -keysize 2048 -validity 36500
base64 -w0 release.jks
```
在仓库 **Settings → Secrets and variables → Actions** 添加 `KEYSTORE_BASE64`、`KEYSTORE_PASSWORD`、`KEY_ALIAS`、`KEY_PASSWORD`。请自己备份好 `release.jks`。
 
## 启用官网
仓库 **Settings → Pages → Build and deployment**：Source 选 **Deploy from a branch**，Branch 选 `main`，目录选 `/ (root)`，保存。一两分钟后访问 `https://wang01116.github.io/MiniOffice/`。官网会自动读取最新 Release，显示版本号、大小，并把下载按钮指向 APK。
 
## 路线
- [x] 阶段 1：框架、文件管理、书架、文本阅读与编辑
- [x] 阶段 2：PDF、EPUB 阅读，手机适配阅读，列表 / 网格视图，清理缓存
- [ ] 阶段 3：docx、xlsx、xls 打开、简单编辑、保存与格式转换
- [ ] 阶段 4：pptx 简单编辑，doc、ppt 只读与转换
 
## 说明
- 使用 `MANAGE_EXTERNAL_STORAGE` 以扫描和保存全机文件，适合自行分发的 APK；如需上架 Google Play，需改为 SAF 授权方案。
- 构建环境：AGP 8.5.2、Gradle 8.7、Kotlin 1.9.24、JDK 17、minSdk 26。
- 第三方组件：[pdf.js](https://github.com/mozilla/pdf.js)（Apache-2.0）、[JSZip](https://github.com/Stuk/jszip)（MIT / GPL 双许可）。
 
Made by Wangcy
