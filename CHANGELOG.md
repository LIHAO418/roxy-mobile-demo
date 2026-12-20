# CHANGELOG · 洛琪希桌宠 手机版

> 记录 `洛琪希桌宠-手机版/`（Android Demo，rootProject RoxyMobileDemo）的每次修改，最新在最上面。
> 格式：`## [日期 时间] 标题` + 问题 / 修复 / 验证 / 涉及文件。

---

## [2026-12-20 02:45] MuMu 模拟器实测连接四服务通过
- 修复：`onlineReady` 支持局域网地址（10.x/192.168.x/172.16-31.x/.local）免 Key，手机版连接 `http://10.0.2.2:8000/api/ai/v1` 时左下角显示「在线 AI 已就绪」。
- 实测（MuMu Android 15，1080x1920）：安装启动、更多页签（视觉/服务/数据）、原生配置页、悬浮全人物、点击悬浮回主界面、AI 聊天（Qwen3-4B 回复）与外部 TTS（GPT-SoVITS 合成）正常。
- APK 重打：**66,155,929 B**，已同步 `洛琪希桌宠-手机版-Demo.apk`。

---


## [2026-12-20 01:45] 手机版「更多」页签精简；AI/语音配置统一走右上角原生配置页

- **更多精简**：`#plus-tabs` 只保留「🎨 视觉动效 / 🛠️ 服务权限 / 📦 数据调试」（+ 协议与声明），移除 声音 / AI / 界面 / 记忆人格 / 语音路由页签，避免与原生配置页重复。
- **配置统一**：右上角「配置」即原生 `OnboardingScreen`（AI 大脑 + 声音 TTS + 悬浮人物/语音唤醒在同一页）；`RoxyAndroidBridge` 新增 `openConfig()`（`ACTION_OPEN_CONFIG`），`mobile-bridge.js` 暴露 `openConfig`，`roxy-release.js` 的欢迎卡片「去配置 AI」与左下角状态条改为调用原生配置页。
- **验证**：JS `node --check` 全过；Gradle `:app:assembleDebug --offline` 通过，APK **66,155,681 B**；`release-meta.json` 重新生成（102 文件，63,597,570 B）。

---

## [2026-12-20 01:12] 手机版改为竖屏手机桌宠：界面精简、悬浮完整人物与后台语音唤醒

### 改动
- **竖屏**：`AndroidManifest.xml` 的 MainActivity 增加 `android:screenOrientation="portrait"`、`launchMode="singleTop"`。
- **工具栏精简**：只保留「💬 对话 / 🍅 专注陪伴 / ✨ 更多」；删除 Agent、形象、摄像头入口，`openPanel` 在手机版拦截 char/agent/cam；声音 / AI / 界面入口并入「更多」（data-panel 按钮直接打开对应面板），专注陪伴从「更多」页签移到工具栏；控制中心标题改为「✨ 更多」。
- **悬浮完整人物**：重写 `FloatingPetService.kt`，用 `web/models/roxy_avatar/built/base.png` 完整角色作为悬浮窗（不再是小圆图标），可拖动；点一下人物发送 `ACTION_OPEN_CHAT` 打开应用并弹出输入舱；长按人物发送 `ACTION_FLOATING_SETTINGS` 打开悬浮设置弹窗；大小可在 80–420dp 自由调节（滑杆 + 小/中/大/超大预设），保存后自动重启悬浮窗生效。
- **后台语音唤醒**：`MobilePrefs` 新增 `voiceWake`/`floatingSize`；`FloatingPetService` 在开启且已授权麦克风时用 `SpeechRecognizer` 后台监听，识别到「洛琪希 / roxy」打开对话；`MainActivity` 申请 `RECORD_AUDIO` 权限并重启服务；`OnboardingScreen` 增加悬浮大小与语音唤醒配置项；Manifest 增加 `RECORD_AUDIO`、`FOREGROUND_SERVICE_MICROPHONE`，服务类型 `specialUse|microphone`。
- **顶栏文案**：删除右上角「手机版 Demo · 网页移植」副标题，标题改为「洛琪希桌宠 · 手机版」。
- **主题与打光**：移除「跟随 Windows」主题及 `system` 分支 / `matchMedia` 监听，只保留按时间 / 明亮 / 夜间；同步清理「桌面版默认 75%」等文案。
- **更多面板清理**：移除摄像头与自动行为区块、右键菜单 Agent/摄像头项；「更多」内新增 🔊 声音 / 🤖 AI / 🎨 界面入口。
- **清单**：`release-meta.json` 重新生成（102 文件，totalSize 63,597,538 B，版本 2.4.1-mobile.1）。

### 验证
- `node --check`：`js/*.js`、`mobile/*.js` 全部通过。
- Gradle 8.11.1 `:app:compileDebugKotlin --offline` 与 `:app:assembleDebug --offline` 通过；新 APK **66,155,606 B**。
- 无头 Edge 390×844 预览：工具栏仅 `btn-chat / btn-focus / btn-plus`；`#btn-focus` 打开专注陪伴；更多页签含 声音/AI/界面 且点击能打开对应面板；char/agent/cam 面板被拦截不可打开；页面无「跟随 Windows」；无 console error / exception。
- 已知限制：后台语音唤醒依赖系统 SpeechRecognizer 与麦克风授权，未在真机实测；Agent/形象/摄像头仅隐藏入口，相关脚本保留未加载到界面。

### 涉及文件
- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/roxy/mobile/MainActivity.kt`、`FloatingPetService.kt`、`MobilePrefs.kt`、`OnboardingScreen.kt`
- `app/src/main/assets/web/index.html`、`js/app.js`、`js/roxy-plus.js`、`release-meta.json`
- `app/build/outputs/apk/debug/app-debug.apk`

---

## [2026-12-20 00:25] 手机版检查修复：首启协议门、原生桥二进制响应、残留桌面文案与版本统一

### 问题与修复
- **首启协议门卡住（无 RoxyAndroid 时永远停在发行版协议门）**：`js/release-consent.js` 增加 `isMobileEdition()`（`html.roxy-mobile` 或 `RoxyReleaseBridge.platform === 'android'`）；手机版 `boot()` 直接返回，首启协议与配置引导交给原生 `OnboardingScreen`，浏览器里直接预览手机版网页也可进入主界面。协议门/引导/协议面板里的“发行版 / 桌面版 / 电脑 / Edge 在线 / 打开记事本”等残留文案按手机版分支改写。
- **欢迎卡片每次启动重复弹出**：`mobile/mobile-boot.js` 之前把 `roxy.release.welcomeDismissed` 写进 localStorage，而 `js/roxy-release.js` 读的是 sessionStorage，已改为 sessionStorage。
- **外部 TTS 音频损坏**：`RoxyAndroidBridge.httpProxy` 之前把响应体一律按 UTF-8 转字符串，音频等二进制会坏；现在非文本 Content-Type 返回 `binary: true` + `bodyBase64`（android.util.Base64），`mobile/mobile-bridge.js` 解码为 Uint8Array 再构造 Response。文本/JSON 行为不变。
- **打开应用匹配优先级**：`RoxyAndroidBridge.openApp` 的 contains 过滤补括号，避免单字应用名误命中。
- **版本与文案统一**：`roxy-release.js` / `release-agent.js` / `config.json` 统一为 `2.4.1-mobile.1`、手机版名称；`roxy-release.js` 语音状态/错误/欢迎卡片按手机版改写；`app.js` 系统语音音色标签改为中文/日语音色；`MobilePrefs.kt` 默认音色改为 `zh-CN-XiaoxiaoNeural`。
- **Agent 界面适配手机**：`index.html` 桌面专属快捷项改为「手机状态 / 打开相机 / 搜相册截图」，截屏按钮标注暂不支持并禁用；`release-agent.js` 工具描述与 L0 规则补「手机状态 / 设备状态」，系统信息输出增加电量。
- **样式**：`mobile/mobile.css` 去掉“初版稍后打磨”注释，补右侧工具栏与底部输入舱安全区。
- **清单**：`release-meta.json` 按当前手机版资源重新生成（102 个文件，totalSize 63,599,328 B，61 个含正文），版本 2.4.1-mobile.1。

### 验证
- `node --check`：`js/*.js`、`mobile/*.js` 全部通过。
- Gradle 8.11.1 `:app:compileDebugKotlin --offline` 通过（仅 MainActivity 的 `databaseEnabled` 过时警告）。
- 无头 Edge 390×844 预览（模拟 RoxyAndroid / 不模拟两种）：无 exception、无 console error；协议门不出现，`window.__pet` 加载成功，`ROXY_RELEASE.version = 2.4.1-mobile.1`；模拟 audio/wav 二进制响应 fetch 得到字节 `[82,73,70,70]`；`sessionStorage['roxy.release.welcomeDismissed'] = '1'`。
- 重打 `app/build/outputs/apk/debug/app-debug.apk`（66,156,268 B）。

### 未覆盖 / 已知限制
- 未在真机或模拟器安装运行 APK。
- 摄像头心情识别（WebView `getUserMedia` 需 CAMERA 权限 + `onPermissionRequest`）与整屏截取尚无原生支持。

### 涉及文件
- `app/src/main/assets/web/mobile/mobile-boot.js`、`mobile-bridge.js`、`mobile.css`
- `app/src/main/assets/web/js/release-consent.js`、`roxy-release.js`、`release-agent.js`、`app.js`
- `app/src/main/assets/web/index.html`、`config.json`、`release-meta.json`
- `app/src/main/java/com/roxy/mobile/RoxyAndroidBridge.kt`、`MobilePrefs.kt`、`FloatingPetService.kt`
- `app/build/outputs/apk/debug/app-debug.apk`

---
