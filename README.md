# 中国移动校园宽带自动识别验证码登录 (CMCBA-OCR)

> 专为中国移动校园宽带认证页打造的 **Tampermonkey（油猴）用户脚本** —— **0 延迟接管首屏、100% 离线 OCR 自动识别验证码、支持手机号后 6 位默认密码与多账号管家**，采用 Material You 毛玻璃视觉设计，让每次校园网登录只需 1～2 秒、全自动完成。

> 本仓库针对 **成都艺术职业大学** 优化，脚本启用链接可能与其他相同校园网系统不同，您可以Fork仓库并且自行更改脚本头部的校园网链接。所以 **遇到脚本不可用** 可以尝试核对链接是否正确。

---

## 🎯适用于以下界面的校园网

![原始页面截图](./images/xyw.png)

---

## 📸 效果展示

![登录界面效果截图](./images/preview-login.png)

---

## ✨ 项目功能简介

- **🚀 0 延迟首屏接管**：在原网页渲染前即刻接管视觉，彻底告别旧版原页面闪现，自带离线渐变兜底背景。
- **👁️ 100% 离线高精度 OCR**：内置 Tesseract.js v5 WASM 引擎与离线语言包，配合 Otsu 自适应二值化、连通域去噪、4× 放大留白与多策略识别，断网登录前即可秒速识别 4 位验证码；内置全链路超时保护，异常时自动退回手动输入。
- **🔑 默认密码模式（手机号后 6 位）**：支持自由开关，输入 11 位手机号或 `SCXY` 账号自动补全并填入尾号 6 位；密码错误时自动关闭该模式并清除错误记录，等待输入新密码。
- **👥 永久多账号管家**：突破网页 Cookie 21 天过期限制，本机持久保存多个账号，一键切换。
- **🩺 首次安装联网体检 & 自愈**：首次安装自动检查核心脚本与模型完整性，文件损坏时精准报错并支持一键联网修复；若安装时刚好无网，自动切手动输入一次验证码，连网后后台自动补全模型。
- **🎯 明确的居中结果返回页**：清晰展示服务端返回原文、成功耗时统计、一键下线、常用快捷入口、可选登录后自动跳转 / 自动关闭标签页 / 休眠唤醒掉线重连。
- **🎨 真 Material You 美化**：支持 5 套 0 字节离线渐变预设壁纸、本地/网络壁纸自动 WebP 压缩、自动亮度适配深浅毛玻璃、壁纸主色调提取、离线一言挂件及主题 JSON 导入导出（兼容 [example_theme.json](./example_theme.json)）。

---

## 🛠️ 新手保姆级安装与部署教程（以 Edge 浏览器为例）

全程只需 **4 步**，约 **2 分钟** 即可完成，请尽量在**有网络**的环境下操作一次（后续断网也能全自动使用）。

### 第一步：安装 Tampermonkey（篡改猴）扩展

1. 打开 **Microsoft Edge** 浏览器，点击右上角 **`···`（设置及其他）** → **扩展** → **打开 Microsoft Edge 加载项**（或直接访问 [Edge 扩展商店 - Tampermonkey](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)）。
2. 在搜索框输入 **`Tampermonkey`**（图标为黑色方块两个白圆点，中文常称“篡改猴” / “油猴”）。
3. 点击 **获取** → **添加扩展**，等待右上角出现 Tampermonkey 图标即可。

![安装 Tampermonkey 扩展截图](./images/step1-install-tampermonkey.png)
<!-- 📸 截图占位：Edge 扩展商店搜索并安装 Tampermonkey 的截图 -->

---

### 第二步：开启浏览器「允许用户脚本」权限（关键一步！）

新版 Edge / Chrome（Manifest V3）安装油猴后，**必须手动开启权限，否则脚本无法运行**：

1. 在 Edge 地址栏输入 `edge://extensions/` 并回车，进入 **管理扩展** 页面。
2. 找到 **Tampermonkey**或 **篡改猴**，点击它下方的 **详细信息**。
3. 在详细信息页面中：
   - 开启 **「允许用户脚本」**（若当前浏览器版本显示的是扩展页右上角的 **「开发人员模式」** 开关，也请一并打开）。

![开启允许用户脚本权限截图](./images/step2-allow-userscripts.png)
<!-- 📸 截图占位：edge://extensions 详细信息页打开“允许用户脚本”开关的截图 -->

---

### 第三步：一键导入并安装最新脚本

1. **点击下方自动更新安装链接**（已通过 `free.xyzckl.top` 代理加速 GitHub，国内可直接打开）：

   👉 **[点击这里一键安装 CMCBA-OCR 最新版脚本](https://free.xyzckl.top/https://github.com/xyzckl/China-Mobile-Campus-Broadband-Automatic-OCR-Login/releases/latest/download/CMCBA-OCR.user.js)**

   > 备用链接（需可直连 GitHub）：[GitHub Releases 最新版直链](https://github.com/xyzckl/China-Mobile-Campus-Broadband-Automatic-OCR-Login/releases/latest/download/CMCBA-OCR.user.js)

2. 浏览器会自动跳转到 Tampermonkey 安装界面，点击页面上的 **「安装」** 按钮即可。

---

### 第四步：处理域名授权（遇到弹窗请点「始终允许」）

1. 首次安装或脚本联网下载离线识别模型、拉取自定义壁纸时，Tampermonkey 可能会弹出一个 **“跨源请求 / 脚本尝试访问外部资源”** 的权限确认页面。
2. 这是脚本正常获取离线 OCR 语言包或壁纸所必需的权限，请务必点击 **「始终允许（Always allow）」** 或 **「始终允许全部域名」**，切勿点击“拒绝”，否则将无法自动补全离线模型与壁纸。

---

### 第五步：首次打开校园网页面完成引导与体检

1. 打开校园网认证页面（`http://218.200.239.185:8888/portalserver/`）。
2. **首次使用引导**：脚本会自动弹出 **「欢迎使用 & 组件体检」** 弹窗：
   - **有网状态下**：会自动校验本地文件与模型完整性，并完成引擎预热与壁纸缓存（若语言包缺失会自动从镜像下载修复）。
   - **无网状态下**：若此时还未连校园网导致无法下载模型，脚本会自动提示并切换为 **手动模式**——**一般只需手动输入这一次验证码完成登录**，连上网后脚本就会在后台自动把离线模型补齐，下次打开即可全自动登录！
3. **快速填号**：在引导页或主卡片输入你的 **11 位手机号**（脚本会自动补全 `SCXY` 前缀）：
   - 如果你的校园网密码是**默认密码（手机号后 6 位）**，保持开启 **「默认密码(后6位)」** 即可直接登录；
   - 如果你**修改过密码**，请关闭「默认密码(后6位)」并输入你的真实密码（以后会自动记住，不再受 21 天 Cookie 过期影响）。
4. **日常小贴士**：
   - 点击 **左上角胶囊按钮** 可随时暂停/恢复自动登录；
   - 点击 **右上角 `⚙️` 齿轮按钮** 可切换离线渐变壁纸、上传自己的图片、调整模糊度、设置登录后自动跳转网址或重开组件体检；
   - 从 `v10.4.1` 等旧版升级的老用户会自动无痕迁移配置与账号密码，不会重复弹出新手引导。

---

## ⚙️ 进阶实现原理与技术细节

> 以下内容面向开发者及对脚本内部机制感兴趣的同学。

### 1. 0 延迟首屏接管与 `<frameset>` 隔离
- **Pre-paint 注入**：使用 `@run-at document-start`，在 `document.body` 生成前就通过 `GM_addStyle` 注入离线渐变背景（`--cmcba-fallback-bg`）并隐藏原生登录容器（保留 DOM 与表单提交事件）。
- **DOM 监听与精准路由**：通过 `MutationObserver` 等待 `<body>` 就绪后立即挂载自定义背景与高级主题层；检测到外层 `<frameset>` 容器页自动静默退出，仅在内部真实登录 Frame 运行；若命中 `/portalserver/*` 下未知子页会自动撤回遮罩恢复原生页面。

### 2. 100% 离线 OCR 识别流水线与超时降级
- **零二次请求验证码采集**：原页面 `randomimage` 接口无缓存控制，直接再请求同一 URL 会刷新服务端 Session 导致旧图作废。本脚本通过 `<canvas>` 直接绘制页面已有 `#randomimage` 像素用于预览与预处理，实现**零额外 HTTP 请求**且刷新同步。
- **Worker 离线劫持与单例复用**：
  - 将 `tesseract.min.js`、`worker.min.js`、`tesseract-core-simd-lstm.wasm.js` 与 `eng.traineddata.gz` 通过 `@require` / `@resource` 缓存本地；
  - 在合并后的 Worker Blob 内重写 `self.fetch`，拦截对 `eng.traineddata` 的请求直接返回本地缓存的 Data URL（含 `0x1F 0x8B` GZIP 魔数与最小体积完整性校验）；
  - 全局复用单一 Worker 实例并在首帧绘制后异步预热，避免反复重建 WASM 带来的耗时。
- **针对 `44×20` 极小验证码的图像增强**：
  1. **Otsu（大津法）自适应阈值**：自动适配不同底色与对比度；
  2. **4-邻域连通域面积过滤 + 1px 细毛刺剪除**：剔除干扰线和孤立噪点；
  3. **4× 高质量平滑放大 + 24px 白色安全边距**：将字符高度放大至 Tesseract LSTM 最佳识别区间；
  4. **三策略择优**：依次尝试 `standard`（标准 Otsu）、`denoise`（去毛刺 + 偏暗阈值）、`relaxed`（偏亮阈值），满足 4 位且置信度达标（`>= 68`）即刻提前返回；
  5. **专用识别参数**：启用单行模式（`tessedit_pageseg_mode = 7`）、关闭英文词典纠错（`load_system_dawg = 0` / `load_freq_dawg = 0`）及纯数字/字母数字白名单。
- **全链路超时守卫**：Worker 初始化限时 `10s`（本地无模型时缩短为 `4.5s`，Worker 内回退 fetch `4s` 中止），单次识别限时 `8s`，超时后主动销毁 Worker 并降级至手动模式。

### 3. 状态机与智能回退止损
- **无痕升级迁移**：自动识别 `10.4.1` 遗留 Cookie 与存储键；检测到已有自定义密码（不等于手机号后 6 位）时自动锁定关闭默认密码模式，避免覆写老用户密码。
- **异常分类处理**：
  - **密码错误**：不永久关死总开关，仅关闭「默认密码模式」→ 清理本地错误密码与原生 `pwd_2` Cookie → 返回登录页后阻止原生 `initPage()` 覆盖并自动聚焦密码框。
  - **欠费 / 停机 / 并发在线超限**：立即停止自动重试，防止反复请求触发风控。
  - **验证码错误**：最多连续自动刷新重试 `3` 次（页面级） / `5` 次（单次 OCR），超限自动切换手动输入。
  - **bfcache 处理**：监听 `pageshow (event.persisted)`，浏览器后退缓存返回时自动刷新验证码。

### 4. 视觉与本地缓存优化
- **壁纸压缩与 Material You 动态取色**：本地上传或下载的网络壁纸在存入存储前，经 Canvas 限制最长边 `1920px` 并压缩为 WebP（不支持则回退 JPEG），同时采样计算平均亮度（驱动深/浅毛玻璃自动切换）与饱和主色调（注入 `--cmcba-primary`）。
- **零阻塞挂件**：左下角时间问候对齐整分钟增量更新 `textContent`，消除每秒 DOM 重绘；一言挂件内置离线句库并按需联网扩充至本地 20 条滚动缓存。

---

## 📦 引用的开源项目与组件

感谢以下开源项目为本脚本提供核心能力支持：

- **[Tesseract.js (v5)](https://github.com/naptha/tesseract.js)** —— 浏览器端纯 JS / WASM OCR 识别框架
- **[tesseract.js-core (v5)](https://github.com/jeromewu/tesseract.js-core)** —— 基于 WebAssembly SIMD LSTM 的 Tesseract 编译核心
- **[@tesseract.js-data/eng](https://github.com/naptha/tesseract.js-data)** & **[tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast)** —— 英文及数字识别训练数据模型
- **[Tampermonkey](https://www.tampermonkey.net/)** —— 跨浏览器用户脚本管理器

---

## 🔒 隐私与数据安全承诺

- **本地运行，零数据收集**：本脚本所有验证码识别、图像处理、账号密码存储、主题配置及识别耗时统计**全部在您的本地浏览器内完成**。
- **绝不上传任何个人隐私**：脚本没有任何统计追踪代码，**不会收集、上传或转发您的校园网账号、密码、IP 地址、Cookie 或任何上网记录**至作者服务器或第三方服务器。
- **安全导出**：设置面板提供的「导出配置 JSON」功能已强制过滤全部账号与密码字段，分享主题配置时无需担心隐私泄露。

---

## 🌐 外部链接与资源清单（完全透明公示）

以下列出了脚本代码中涉及的**全部外部链接与域名**及其具体用途，其中 **`xyzckl.top` 为作者官方站点**，**`free.xyzckl.top/...` 前缀为用于加速访问 GitHub 资源的网页代理**：

| 用途分类 | 链接 / 地址 | 说明 |
| :--- | :--- | :--- |
| **校园网认证网关（目标匹配页）** | `http://218.200.239.185:8888/portalserver/*` | 中国移动校园宽带本地认证门户（脚本唯一生效页面） |
| **脚本自动更新与一键安装（代理加速）** | `https://free.xyzckl.top/https://github.com/xyzckl/China-Mobile-Campus-Broadband-Automatic-OCR-Login/releases/latest/download/CMCBA-OCR.user.js` | 通过官方代理 `free.xyzckl.top` 加速访问 GitHub Releases 最新版本脚本 |
| **开源项目仓库主页** | `https://github.com/xyzckl/China-Mobile-Campus-Broadband-Automatic-OCR-Login` | 本项目 GitHub 源码仓库与版本发布页（右下角 GitHub 图标跳转） |
| **作者官方静态资源（图标）** | `https://oss.xyzckl.top/logo/xyzckl.ico` | 作者官方站点 `xyzckl.top` 对象存储提供的脚本图标 |
| **作者官方静态资源（默认壁纸）** | `https://oss.xyzckl.top/hp/1.jpg` | 作者官方站点 `xyzckl.top` 提供的默认背景壁纸（联网后自动压缩缓存至本地） |
| **OCR 主库（jsDelivr CDN）** | `https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js` | Tesseract.js v5 浏览器主库（油猴安装时缓存在本地） |
| **OCR Worker（jsDelivr CDN）** | `https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/worker.min.js` | Tesseract.js v5 Worker 脚本（油猴安装时缓存在本地） |
| **OCR 核心引擎（jsDelivr CDN）** | `https://cdn.jsdelivr.net/npm/tesseract.js-core@5/tesseract-core-simd-lstm.wasm.js` | Tesseract WASM SIMD LSTM 核心（油猴安装时缓存在本地） |
| **离线识别模型源 1（jsDelivr CDN）** | `https://cdn.jsdelivr.net/npm/@tesseract.js-data/eng@1.0.0/4.0.0_best_int/eng.traineddata.gz` | 英文/数字识别模型包（随脚本预置及联网修复首选源） |
| **离线识别模型源 2（备用镜像）** | `https://tessdata.projectnaptha.com/4.0.0_fast/eng.traineddata.gz` | 离线模型缺失/损坏时自动切换的备用下载镜像 |
| **一言语录接口（可选挂件）** | `https://cn.apihz.cn/api/yiyan/api.php?id=10011663&key=4a5fb21e4d3a238696adf9e2639748f1` | 第三方公共一言接口；仅在联网后拉取并缓存句库，可在设置面板中随时关闭 |
| **登录成功页内置快捷入口（可选）** | `https://www.baidu.com`、`https://www.bilibili.com`、`https://github.com`、`https://www.cnki.net` | 成功页显示的常用网址快捷胶囊，用户可自由点击或隐藏；开启“掉线检测”时会轻量请求 `https://www.baidu.com/favicon.ico` 探测网络连通性 |

> 注：脚本声明了 `@connect *` 仅为了支持用户在「外观壁纸」中自行填写任意网络图片链接进行下载压缩缓存，除上表及您主动填写的链接外，脚本不会主动连接任何其他站点。

---

## 🤝 贡献与许可证

- 欢迎提交 [Issues](https://github.com/xyzckl/China-Mobile-Campus-Broadband-Automatic-OCR-Login/issues) 与 Pull Requests 一起改进识别率与体验（反馈识别问题时，建议在 **设置 → 高级体检** 中开启「显示 OCR 预处理调试预览图」并附带截图）。
- 本项目基于 **MIT License** 开源。
