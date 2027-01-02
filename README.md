# 中育ToolDock（ZYToolDock）

基于上游 `ZhongYuToolBox_Next` v1.6.1 移植并持续维护的跨平台客户端，Flutter 编写，支持 **Windows / Android**（源码保留 iOS / macOS 目标）。当前版本：**1.7.2**。

仓库：<https://github.com/Msg114/ZYToolDock>

## 下载与更新

- 安装包发布在 GitHub Releases：<https://github.com/Msg114/ZYToolDock/releases>
- 发布标签格式：`v<版本号>-mod`（当前为 `v1.7.2-mod`），包含：
  - `zhongyu-tooldock-android-v1.7.2-mod.apk`（与 1.6.3 魔改版同签名，可直接覆盖安装）
  - `zhongyu-tooldock-windows-v1.7.2-setup.exe`
  - `zhongyu-tooldock-windows-v1.7.2.zip`（用于应用内 Windows 更新）
- 应用内「检查更新」会读取本仓库的 `update/stable/<platform>.json`（读取失败时回退 jsDelivr CDN），不再访问 Loshop 的版本检查接口。
- 安装包下载：配置 `ZY_USER` / `ZY_PASS` 后构建流程自动上传到中育 OSS（`ezy-bjbsz.oss-cn-beijing.aliyuncs.com`），更新配置写 OSS 直链并把 GitHub Release 作为备用镜像；未配置则继续使用 GitHub。
- 代码推送到 `main` 后会自动触发 GitHub Actions 的 `Build mod packages`，编译 Android APK + Windows 安装包并发布到对应版本的 Release。

## 更新记录

### 1.7.2

- 业务接口增加全局串行节流与“操作频繁”自动退避重试，修复图库、云笔记、新测评加载报错
- 全局搜索后台索引改为串行并延后刷新，避免与页面请求抢占请求频率
- 修复新测评自动作答客观题经常取不到答案，兼容 `answerList` / `answerInfos` 与多种试卷编号字段
- 修复未作答时标出客观题答案不显示，增加学生答卷与导出试卷答案兜底

### 1.7.1

- Android 更新包以 `.zip` 后缀上传中育 OSS，应用下载后自动还原为 `.apk`，绕过阿里云默认域名禁止分发 APK 的限制
- GitHub Release 继续作为备用下载源

### 1.7.0

- 修复 Windows 桌面端检查更新 404，兼容 `win.json` 与 `windows.json`
- 应用内更新优先从中育 OSS 下载，GitHub Release 作为备用源；更新配置读取失败回退 jsDelivr
- 构建流程自动上传安装包到中育 OSS 并同步更新配置
- 修复 `TB_CLIENT_SECRET` 含换行时 Android 编译失败
- Release 标题去掉“魔改版”字样

### 1.6.7

- 项目更名为 **中育ToolDock**，同步更新应用内标题、安装包、托盘菜单、MCP 页面、系统通知与安装协议
- 发布包命名改为 `zhongyu-tooldock-*`
- 包名、应用 ID、可执行文件名（`zhongyu_toolbox.exe`）与插件扩展名保持不变，兼容旧版覆盖安装、自动更新和现有插件
### 1.6.6

- 插件宿主新增个人信息接口：读取/更新资料、选图上传头像（`ctx.Profile()`）
- 官方插件重写为 Go 1.1.0：个人信息、获取用户名示例，替换旧 EVC 包
- 修复旧版 EVC 插件在 Go 运行时下无法加载的问题

### 1.6.5 相对 1.6.1 的改动

- **更新系统**：更新检测改为读取本仓库 `update/stable/*.json`，下载跳转本仓库 Releases；自动构建工作流 `Build mod packages` 支持手动触发和 push `main` 自动触发。
- **插件系统**：重新启用插件功能；插件索引与插件包已从 `git.loshop.com.cn` 迁移到本仓库 `plugins/`；设置页新增「插件管理」；主页头像/用户卡可点击打开 `Homepage:UserCard` 插件页；Android 安装包自动内置并安装 `pluginhost.apk`。
- **主页**：功能入口在「错题本」与「选课」之间新增「教师分享」，后续按钮自动后移换行。
- **图库多选**：左上角预览图标、右下角复选框；Windows 支持鼠标左键拖动框选、按住 Ctrl 左键逐张多选、右键保留详情/删除菜单；Android 长按进入多选，点图片主体选中，点左上角预览；选中后右下角（FAB 上方）弹出批量操作菜单，支持批量移入回收站/彻底删除。
- **图库 GIF 上传**：上传逻辑重写，允许选择 GIF 并跳过水印重编码，以原图上传（`image/gif`）。
- **云笔记排序**：新增排序按钮（位于「按文件夹」/「全部笔记」按钮左侧），支持按时间（最新/最早在前）和按名称（A→Z/Z→A）排序；文件夹浏览时文件夹保持在前。
- **新测评错误学生姓名**：解析逻辑直接内嵌主程序，兼容字符串 ID 和对象格式，不再依赖外部 `zytb_name_proxy.exe` 代理进程。
- **版本与依赖**：版本号提升到 `1.6.5+1027`（后续 1.6.6 为插件宿主更新）；禁用 Loshop 自动更新检查，默认插件源改为本仓库；应用内「官网下载」指向本仓库 Releases。

## 功能架构

窗口宽度 ≥ 900 时自动切换桌面布局（左侧 NavigationRail）；移动端为底部 5 个 tab。

| tab | 内容 |
| --- | --- |
| 资源 | 云笔记 / 图库切换；云笔记含文件夹、面包屑、全部笔记、搜索、回收站、排序、左右分栏；图库含网格、预览、上传、多选、批量操作 |
| 测评 | 新测评列表、题目详情、概览、题目分析、错题本入口、导出答案 |
| 主页 | 账号卡（点头像进插件个人信息页）、未完成测评统计、功能入口网格、MCP 开关 |
| 学习 | 在线专栏、收藏、消息、优客畅学（课程/章节/习题/画板） |
| 问答 | 随身答、领域筛选、搜索、收藏、未读、提问/回复、画板编辑器 |

登录为账号列表式：首次添加账号（学校 → 用户名密码），之后自动登录；新设备登录支持短信验证码。预设学校：`sxz`（省锡中）、`sxzbh`（省锡中滨湖分校）、`bjbsz`（北京80中学）、`sxzxx`（锡西分校）、`sxzsyxx`（匡园双语学校）、`nswgy`（南山外国语）、`szgy`（苏州国裕），也可输入其它学校代码走 discovery。

## 现有特性

### 账号与认证

- 多账号登录、切换、删除；凭据保存在应用数据目录的 `accounts.json` / `session.json` / `settings.json`
- 新设备登录短信验证码（自动发送、60 秒冷却、带 `smsVerificationCode` 重登）
- 401 统一走「refreshToken → 本地凭据重登 → 重试一次」
- 修改密码同步写回本机账号数据；插件登录账号不显示该表单

### 主页与设置

- 主页功能入口：云笔记、图库、随身答、优客畅学、错题本、**教师分享**、选课、网阅联考、问卷调查、中育应用下载、领创、笔记截图助手（Windows）、开发工具、修改密码、MCP 服务、插件动态入口
- 主页用户卡：点击头像/卡片打开 `Homepage:UserCard` 插件页面；未安装插件时提示并进入插件管理
- 设置页：账号卡、显示与个性化、通用（网页浏览器打开、全局搜索手势、代理设置、错题本版本、视频导入工具、清除图片缓存）、**插件管理**、关于与支持、问题反馈、用户协议、重新查看新手引导、数据目录

### 资源：云笔记

- 文件夹导航、面包屑、全部笔记视图、搜索、回收站、重命名、移动、新建文件夹/新建笔记
- 导出 PDF、下载 ZIP
- **排序**：按时间 / 按名称，升降序切换（2 种字段 × 2 种方向）

### 资源：图库

- 网格分页、图片大图/预览、OSS 直传上传（相册/拍照）、打开原图/下载/移入回收站/彻底删除
- **多选**：单张选中、Ctrl 逐张多选、Windows 左键拖动框选、Android 长按选择；左上角预览、右下角复选框；右下角批量菜单
- **GIF 上传**：支持 `.gif` 原图上传，不经过水印重编码
- 图库列表默认隐藏复选框，进入选择模式后显示；Windows 始终显示复选框

### 测评与错题本

- 新测评已完成/待处理/全部列表，题目题干/答案/解析/知识点
- 自动识别本人错题并加入官方错题本（WebView 截图上传缩略图）
- 导出客观题答案 xlsx
- 概览（总分/均分/最高最低、进度、学生成绩表）
- 题目分析（分组递归、错误学生姓名内嵌解析）
- 错题本：books → items → 详情（题干/答案/解析、笔记截图、图片笔记）

### 学习与专栏

- 在线专栏（学科/专栏/搜索、文章 HTML 附件卡片）、我的收藏、我的消息（已读上报）
- 优客畅学（在学课程/公开课程、订阅、课程目录、章节、习题、解析、画板作答）
- 附件处理：`<img>` 代理、视频/PDF/PPT/图片附件卡片、未知格式文件信息页
- PDF（pdfx/PDFium）、视频（media_kit）、图片、PPT（内置 `@vue-office/pptx` WebView 渲染）
- 在线专栏/优客畅学支持「浏览器打开」偏好设置

### 问答（随身答）

- 领域分类 Tab、关键词搜索、学科/更新时间/参与时间/关注状态筛选
- 未读角标、消息、收藏列表、图片搜索问题
- 提问/回复：画板作答 ZIP（`quora_v2`）与预览图上传 OSS
- 画板编辑器：手写/直线/虚线/荧光笔、橡皮、选择/缩放/旋转、插入图片/文字/形状、背景、网格、录制时间线、录音、裁剪
- 分类管理：新建/改名/删除/拖动排序；问题多选移动分类；「懂了」状态
- 请求头与官方学生端一致（`AppName: com.zykj.student.dialogue`、`AppVersion: 10104`）

### 插件系统

- 默认插件索引源：<https://raw.githubusercontent.com/Msg114/ZYToolDock/main/plugins/index.txt>
- 官方插件已重写为 Go 1.1.0 并放在本仓库 `plugins/`：
  - `com.zhongyu.toolbox.profile`（个人信息）：读取/修改姓名、更换头像（宿主侧完成签名与 OSS 上传）
  - `com.zhongyu.toolbox.example.username`（获取用户名示例）：调用 `User/GetInfoAsync`
  - 源码分别位于 `plugin/go-profile`、`plugin/go-username-example`
- 设置页「插件管理」：安装/启用/卸载插件、管理插件源、自动更新、插件账号
- 首页用户卡支持 `Homepage:UserCard` 插件入口
- 插件运行框架只支持 **Go 插件**（`runtime: go`），Go SDK 位于 `sdk/go/tb`，提供 `ctx.Profile()` 等宿主能力
- Android 构建会自动编译 `pluginhost.apk` 并打包进主 App，首次打开插件时提示安装插件主机（与主 App 同签名）

### MCP 服务

- 内置本地 Streamable HTTP MCP 服务（JSON-RPC 2.0、令牌鉴权、仅监听 `127.0.0.1`）
- 覆盖账号、云笔记、图库、测评、错题本、专栏、优客畅学、随身答、消息、应用下载、插件等 `tb_*` 工具
- 业务 WebView 均注册 MCP，可读取页面文本/HTML、执行 JS、导航
- Android 支持前台服务与悬浮窗保活；详见 [docs/mcp.md](docs/mcp.md)

### 桌面端与其它

- Windows 托盘：关闭窗口隐藏到托盘，支持恢复/退出；资源管理器重启后恢复图标
- Windows 自更新：内置 Go 更新器 `zhongyu_updater.exe`，支持全量 ZIP 覆盖更新；更新失败有提示与日志
- 启动画面沿用旧版资源；关于页 M3E 版式、背景音乐、更新日志
- 问题反馈：`/feedback` 独立页面（描述、联系方式、最多 9 张截图，附件先传中育 OSS）
- 中育应用下载（`CheckUpdateAsync` + APK 校验 + SHA-256）
- 网阅联考、问卷调查、领创等内置 WebView 入口
- MCP 服务调试与云笔记 API 解密工具

## 目录结构

```
lib/
  core/        config、crypto、network、storage、theme、responsive、util、plugins、mcp
  data/        api（auth/note/picture/exam/mistake/column/lesson/quora/tb 等）、models
  features/    auth / shell / home / resources / assessment / study / qa / settings / about ...
  shared/      widgets
plugin/        Go 示例、旧版插件示例
pluginhost/    Android 插件主机（Go 插件 executables 的执行宿主）
plugins/       本仓库插件索引与插件包
update/        应用内更新配置（update/stable/<platform>.json）
```

## 分支与发布

- `main`：当前稳定源码与发布分支，push 后自动触发 `Build mod packages`
- `mod/v1.6.3`：与 `main` 同步的开发分支（历史命名）
- GitHub Actions 工作流：
  - `Build mod packages`：手动或 push `main` 触发，编译 `pluginhost` → Android APK、Windows setup/zip → 创建/更新 Release `v<version>-mod`
  - `publish-release` / `dev-build` / `pluginhost-release`：上游遗留工作流，仅保留手动触发，无上游密钥时不要运行

### GitHub Actions Secrets

| Name | 说明 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | 签名 keystore 的 Base64（与 1.6.3 魔改版同一份） |
| `ANDROID_KEYSTORE_PASSWORD` | keystore 密码 |
| `ANDROID_KEY_ALIAS` | 密钥别名（当前 `zytbmod`） |
| `ANDROID_KEY_PASSWORD` | key 密码 |
| `TB_CLIENT_SECRET` | 可选，TBT API `secret_client`（64 位十六进制）；不配置只影响登录上报、使用时长、问题反馈 |
| `ZY_USER` / `ZY_PASS` | 可选，中育账号；配置后构建流程会把安装包传到中育 OSS，更新配置自动改成 OSS 直链并保留 GitHub 备用链接 |
| `ZY_SCHOOL`（变量） | 可选，上传 OSS 使用的学校代码，默认 `bjbsz` |

## 环境与本地构建

1. Flutter 3.35+（当前 3.38.7）
2. Windows 构建需要开启开发者模式；`flutter_inappwebview_windows` 需要 `nuget.exe` 在 PATH（见上游说明）
3. Windows 运行库 VC++ 由 CMake install 阶段自动拷贝到产物目录
4. 国内镜像可按需设置 `PUB_HOSTED_URL` / `FLUTTER_STORAGE_BASE_URL`

```powershell
flutter pub get
flutter run -d windows
flutter run -d <android-id>
flutter build windows --release
flutter build apk --release
```

Android 构建前需要先编译 `pluginhost` 并复制到 `android/app/src/main/assets/pluginhost/pluginhost.apk`；使用 GitHub Actions `Build mod packages` 会自动完成。

## 接口与外部依赖

学校业务接口与加密协议保持上游实现（发现网关、登录、云笔记 AES-ECB/PKCS7、图库、测评、错题本、专栏、优客畅学、随身答、网阅联考等）。

仍保留的 Loshop 相关依赖（非核心功能）：

- `tbapi.loshop.com.cn`：登录使用上报、关于页「使用时长」、问题反馈提交（配置 `TB_CLIENT_SECRET` 后可用，否则返回 401）
- `worker.loshop.com.cn`：个人信息插件/`tb_profile_*` MCP 工具的数据接口
- 应用更新、插件索引与插件包已迁移到本仓库，不再依赖 `zytb.loshop.com.cn` / `git.loshop.com.cn`

## 插件开发

- 插件开发指南：[docs/plugin_development.md](docs/plugin_development.md)
- Go 插件示例：[plugin/go-example](plugin/go-example)
- Go SDK：[sdk/go/tb](sdk/go/tb)
- MCP 文档：[docs/mcp.md](docs/mcp.md)
