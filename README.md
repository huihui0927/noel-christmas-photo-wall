<div align="center">

# NOËL 2026 — Gesture Christmas Photo Wall

### A little magic for Christmas · The Christmas Memory Gallery

一个基于 HTML5、Three.js 与 MediaPipe 的 3D 交互式圣诞树照片墙。  
通过手势、鼠标或触屏，让照片围绕圣诞树展示，把个人照片变成一场具有节日氛围的互动体验。

[功能特性](#-功能特性) · [快速开始](#-快速开始) · [手势指南](#-手势指南) · [部署到-cloudflare-pages](#-部署到-cloudflare-pages) · [常见问题](#-常见问题)

![NOËL 2026 预览](assets/preview.jpg)

</div>

---

## 📖 项目简介

**NOËL 2026** 是一个无需后端服务的浏览器端 3D 圣诞记忆照片墙。页面以深色夜空、金色灯光、圣诞树、动态粒子和照片卡片构建节日场景。用户可以上传自己的照片，让照片以卡片形式排列在圣诞树周围，并通过摄像头手势切换场景、选择照片和控制视角。

项目采用单页静态网页结构，核心入口为 `index.html`。无需安装 Node.js、数据库或服务器端程序即可本地运行；也可以部署到支持静态网站托管的平台，例如 Cloudflare Pages。

> 当前仓库版本以 V7.0 Clean Photo Gallery 版本为基准。浏览器、摄像头、GPU 和网络环境会影响实际体验；不同设备仍需进行兼容性测试。

## ✨ 功能特性

### 3D 圣诞场景

- Three.js 实时渲染 3D 场景。
- 粒子构成的圣诞树主体与星云散开效果。
- 金色装饰球、螺旋灯带、顶部星星与礼物盒。
- 动态极光背景、飘雪、星空和环绕树体的金色粒子。
- 金色瀑布粒子与节日烟花效果。
- Unreal Bloom 泛光后期效果，在营造氛围的同时尽量保留照片细节。

### 照片记忆墙

- 支持一次选择并添加多张本地图片。
- 照片卡片以螺旋方式分布在圣诞树周围。
- 支持圣诞树、星云散开和照片墙等展示模式。
- 支持通过捏合或指向手势选择照片。
- 选中照片时在 3D 场景中以金色边框高亮显示，不另开覆盖弹窗。
- 支持保存当前 3D 画面为 PNG 图片。

**照片显示说明：** 3D 场景中的照片卡片会使用 CanvasTexture 生成展示纹理，并对纹理尺寸进行限制；首次添加用户照片时会自动移除生成的示例卡片，仅保留用户上传的照片。选中照片时在 3D 场景内高亮显示，不再使用独立的高清查看弹窗。

### MediaPipe 手势交互

通过浏览器摄像头获取视频流，并使用 MediaPipe Hand Landmarker 识别手部关键点。

| 手势 | 对应操作 |
|---|---|
| 握拳（FIST） | 聚合圣诞树 |
| 张开手掌（OPEN PALM） | 星云散开 |
| 拇指与食指捏合（PINCH） | 选择照片 |
| V 字手势（V SIGN） | 切换照片墙模式 |
| 食指指向（POINT） | 选择指向位置附近的照片 |
| 移动手掌（MOVE） | 控制场景旋转 |
| 双手张开或合拢 | 控制 3D 场景缩放 |

手势识别依赖摄像头权限、浏览器对 WebRTC 的支持、外部模型资源加载以及设备性能。建议在光线充足、手部完整进入摄像头画面的环境中使用。

### 鼠标、键盘与触屏

- 鼠标拖动：旋转场景。
- 鼠标滚轮：调整场景远近。
- 页面按钮：切换场景、开启或关闭手势、添加照片、播放音乐、触发烟花和保存画面。
- 手机端：采用响应式布局，底部操作栏可横向滑动；选中照片的高亮效果适配窄屏和竖屏。
- 支持自定义页面中的圣诞祝福文字。

### 音乐与氛围

- 使用 Web Audio API 合成简单的铃声音景，不依赖外部音乐文件。
- 音乐需要用户主动点击开启；浏览器可能要求先发生用户交互才允许播放。
- 烟花由按钮触发。

## 🧰 技术栈

| 技术 | 用途 |
|---|---|
| HTML5 | 页面结构与文件上传 |
| CSS3 | 视觉样式、动效与响应式布局 |
| JavaScript ES Modules | 页面交互与业务逻辑 |
| Three.js `0.160.0` | 3D 场景、材质、粒子与渲染 |
| Three.js EffectComposer | 后期处理管线 |
| UnrealBloomPass | 泛光效果 |
| MediaPipe Tasks Vision `0.10.14` | 手部关键点检测 |
| WebRTC `getUserMedia` | 浏览器摄像头访问 |
| Web Audio API | 浏览器端合成铃声音景 |

### 外部资源依赖

当前版本通过 CDN 和模型托管地址加载依赖：

- Three.js：`https://cdn.jsdelivr.net/npm/three@0.160.0/`
- MediaPipe Tasks Vision：`https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/`
- MediaPipe WASM：`https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@0.10.14/wasm`
- Hand Landmarker 模型：`https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`

首次启用手势识别时，需要能够访问上述 CDN 和模型地址。若网络无法访问这些资源，3D 页面可能仍可打开，但手势识别模型可能无法加载。

## 🚀 快速开始

### 方式一：本地直接运行（推荐使用本地 HTTP 服务）

1. 下载或克隆本仓库。
2. 确保入口文件位于项目根目录，并命名为 `index.html`。
3. 在项目目录打开终端。

**Windows：**

```bash
py -m http.server 8000
```

**macOS / Linux：**

```bash
python3 -m http.server 8000
```

4. 在浏览器打开：

```text
http://localhost:8000/
```

建议使用最新版 Chrome 或 Edge。摄像头 API 通常要求安全上下文；`localhost` 被浏览器视为可信来源。不要直接通过普通局域网 HTTP 地址访问并假设摄像头一定可用。

### 方式二：直接打开 HTML 文件

可以尝试双击 `index.html` 预览静态页面，但不同浏览器对 `file://` 页面中的 ES Modules、CDN 加载和摄像头权限限制不同。**不建议把双击打开作为正式运行方式**；如需手势识别，请使用 `localhost` 或 HTTPS 网站。

## 🖐 手势使用指南

1. 打开网页，等待 3D 场景加载完成。
2. 点击“开启手势”。
3. 在浏览器弹出的权限提示中允许访问摄像头。
4. 将手放在摄像头前，确保手掌和手指完整可见。
5. 按照页面右侧（手机端为适配布局）的手势指南进行操作。

### 提高识别稳定性的建议

- 面部或手部不必进入画面，重点是手部关键点清晰可见。
- 避免逆光、过暗或背景过于杂乱。
- 手势动作尽量清晰，不要过快切换。
- 双手缩放时，两只手尽量同时保持在摄像头画面内。
- 若识别无响应，可关闭后重新开启手势，检查浏览器摄像头权限和网络模型加载情况。

## 📱 手机端使用

项目 CSS 已包含窄屏响应式布局，包括顶部品牌区域、手势面板和底部横向滚动操作栏。

手机端使用步骤：

1. 将项目部署到 HTTPS 网站。
2. 使用手机 Safari 或 Chrome 打开网站。
3. 在浏览器权限提示中允许摄像头访问。
4. 点击“开启手势”并测试手势识别。
5. 不使用摄像头时，可以直接通过触屏按钮进行场景切换和照片浏览。

**兼容性提示：** 移动设备的 WebGL 性能、摄像头权限策略、浏览器后台节能机制和 GPU 能力各不相同。响应式布局不等于所有手机均已完成实机验证。建议在目标 iOS Safari 和 Android Chrome 设备上分别测试。

## ☁️ 部署到 Cloudflare Pages（GitHub 自动部署）

推荐使用 GitHub 集成方式，这样每次向 GitHub 的生产分支推送更新，Cloudflare Pages 都可以自动构建和发布。

### 1. 准备仓库

建议仓库结构：

```text
noel-christmas-photo-wall/
├── index.html
├── README.md
├── assets/preview.jpg      # 项目预览截图
└── LICENSE                 # 可选：确认授权方式后再添加
```

当前项目是无需构建步骤的静态 HTML 页面，没有 npm 安装或打包命令。

### 2. 上传到 GitHub

在 GitHub 创建一个新仓库，然后在本地项目目录执行：

```bash
git init
git add .
git commit -m "Initial commit: NOEL Christmas Photo Wall"
git branch -M main
git remote add origin https://github.com/GITHUB_USERNAME/REPOSITORY_NAME.git
git push -u origin main
```

将 `GITHUB_USERNAME` 和 `REPOSITORY_NAME` 替换为自己的 GitHub 用户名与仓库名称。

也可以直接在 GitHub 网页端创建仓库并上传 `index.html` 和 `README.md`。

### 3. 连接 Cloudflare Pages

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 进入 **Workers & Pages**。
3. 选择创建应用，并选择 Pages 的 Git 集成 / 导入现有 Git 仓库入口。
4. 授权 Cloudflare 访问 GitHub，并选择本项目仓库。
5. 配置构建参数：

| 配置项 | 设置值 |
|---|---|
| Production branch | `main` |
| Framework preset | `None` / `直连静态 HTML` |
| Build command | `exit 0`（无需构建时可使用） |
| Build output directory | `/` 或项目实际根目录（按控制台要求填写） |
| Root directory | 留空（项目文件在仓库根目录时） |

6. 保存并部署。
7. 部署成功后，Cloudflare 会提供 `https://项目名称.pages.dev` 形式的网址。

官方文档：
- [Cloudflare Pages：Git 集成部署](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Cloudflare Pages：静态 HTML 部署](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/)

> 提醒：Cloudflare 控制台字段和入口可能随产品界面更新而变化。若控制台提示构建目录无效，应以当前 Pages 项目配置说明为准，确保部署输出目录中存在根目录 `index.html`。

### 4. 后续更新

修改本地文件后执行：

```bash
git add .
git commit -m "Update photo wall"
git push
```

GitHub 集成部署会在生产分支更新后触发新的部署。部署完成后刷新 `pages.dev` 网站即可查看更新。

## 🔐 隐私与数据说明

- 当前版本没有项目自建后端，也没有实现照片上传服务器。
- 用户通过文件选择器添加的照片，在当前页面中由浏览器读取并生成本地对象 URL / Canvas 纹理，用于当前会话展示。
- 手势识别使用浏览器摄像头流，并在页面中调用 MediaPipe 模型进行识别；当前代码没有实现将摄像头视频上传到项目服务器的功能。
- 摄像头视频流会在用户关闭手势时停止。
- 页面刷新或关闭后，当前会话添加的照片不会由本项目自动保存为云端相册。
- 启用手势识别需要从第三方 CDN 和模型地址下载程序资源；这与上传用户照片是不同的事情。
- 不要上传包含敏感个人信息的照片到不可信的公共设备或共享设备。

## ⚙️ 性能与兼容性说明

- 3D 场景使用 WebGL；设备显卡、浏览器和像素比会影响帧率。
- 渲染像素比最高限制为 `2`，以平衡画质和性能。
- 3D 照片纹理最长边限制为 `2048` 像素；选中照片通过 3D 卡片高亮展示。
- 一次添加大量高分辨率图片可能增加内存和 GPU 纹理占用，建议分批添加。
- 手势识别使用 GPU delegate；若设备或浏览器环境不支持，模型初始化可能失败。
- CDN 或模型服务不可达时，相关模块可能无法启动。
- 手机端长时间运行时可能因发热或系统节能机制降低性能。

## 🧯 常见问题

### 页面打开后一直停留在加载画面

- 检查浏览器控制台是否有 JavaScript 模块加载错误。
- 确认 Three.js CDN 可访问。
- 使用最新版 Chrome / Edge 测试。
- 尝试通过本地 HTTP 服务或 HTTPS 地址访问，而不是直接双击 HTML。

### 点击开启手势后摄像头无法启动

- 检查是否通过 `localhost` 或 HTTPS 访问。
- 检查浏览器是否授予摄像头权限。
- 关闭其他正在占用摄像头的软件。
- 确认 CDN、WASM 和模型地址可以访问。
- 查看浏览器开发者工具 Console 中的具体错误。

### 摄像头能显示，但手势无法识别

- 保证手掌完整出现在画面内。
- 改善环境光线。
- 检查 MediaPipe 模型是否加载成功。
- 重新关闭并开启手势识别。

### 照片卡片不够清晰

- 3D 卡片是场景中的远景展示对象，受透视、屏幕尺寸和显示距离影响。
- 使用捏合或指向手势选择照片后，会在 3D 场景中高亮显示对应照片卡片。
- 原始图片本身的分辨率和压缩质量也会影响最终效果。

### 手机上画面卡顿

- 减少一次加载的照片数量。
- 关闭不需要的摄像头手势识别。
- 使用性能较新的设备和最新版浏览器。
- 避免在高温环境下长时间运行。

## 🗺️ 后续开发计划

以下为可继续迭代的方向，不代表当前版本已经全部实现：

- [ ] 增加照片拖拽排序、删除和批量管理。
- [ ] 增加照片标题、日期和个性化说明。
- [ ] 增加照片墙布局与卡片尺寸设置。
- [ ] 增加画质 / 性能档位，适配低性能手机。
- [ ] 优化移动端摄像头切换和手势校准。
- [ ] 增加可选的本地持久化相册能力。
- [ ] 增加多主题节日场景与自定义配色。
- [ ] 增加无摄像头情况下的完整触屏交互。

## 🤝 参与贡献

欢迎提交 Issue 或 Pull Request：

1. Fork 本仓库。
2. 创建功能分支。
3. 完成修改并在桌面与移动端进行测试。
4. 提交 Pull Request，并说明改动内容、测试环境和已知限制。

提交问题时，建议附上：
- 浏览器名称与版本。
- 操作系统和设备型号。
- 是否通过 HTTPS / localhost 访问。
- 浏览器 Console 报错信息。
- 必要时提供隐藏个人照片后的界面截图。

## 📄 许可证与第三方声明

本仓库当前 README 不预设项目代码的开源许可证。仓库维护者应在公开发布前明确授权方式，并根据选择添加 `LICENSE` 文件。**未添加许可证时，不应默认认为其他人可以自由复制、修改或商用项目代码。**

项目使用 Three.js 与 MediaPipe Tasks Vision 等第三方开源组件。请在分发或修改项目时查阅并遵守相应组件的许可证与使用条款：

- [Three.js License](https://github.com/mrdoob/three.js/blob/dev/LICENSE)
- [MediaPipe](https://github.com/google-ai-edge/mediapipe)

---

<div align="center">

**NOËL 2026**

*May every memory shine a little brighter.*

Made for Christmas, memories, and a little magic. ✨

</div>
