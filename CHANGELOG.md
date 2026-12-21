# CHANGELOG · 洛琪希桌宠 手机版

> 记录 `洛琪希桌宠-手机版/`（Android Demo，rootProject RoxyMobileDemo）的每次修改，最新在最上面。
> 格式：`## [日期 时间] 标题` + 问题 / 修复 / 验证 / 涉及文件。


---

## [2026-12-21 20:05] 版本提升 2.5.0-mobile.1 + 重打 APK + 文档同步

- 手机版版本号统一提升到 **2.5.0-mobile.1**（与桌面版 2.5.0 同一周期）：`web/config.json`、`js/release-agent.js`、`js/release-consent.js`、`js/roxy-release.js`；Gradle `versionCode 1 → 2`、`versionName → 2.5.0-mobile.1`。
- 重打 Debug APK（`gradle :app:assembleDebug --offline --no-daemon` 成功）：**65,303,823 B**，SHA-256 `15160424b54875297a3bfcb17323a039d9ef3ee6ba38fad354def5139b894168`，已同步根目录 `洛琪希桌宠-手机版-Demo.apk`；APK 内 `assets/web` 与源码逐字节一致，output-metadata versionName=2.5.0-mobile.1。
- 仓库文档同步：README / docs 01–06 / CHANGELOG 全量更新为 2.5.0-mobile.1，并补充工具栏「🔗 中转站」入口、DeepRelay 联动弹窗、设备码授权、专用 Key、三档模型、700K 上下文、费用分账，以及「DeepRelay 中转站为测试版 · 暂不上架、不公开注册（内测 10 位 · 每位 ¥3 额度）」说明。
- **涉及**：`app/src/main/assets/web/{config.json,js/release-agent.js,js/release-consent.js,js/roxy-release.js}`、`app/build.gradle.kts`、APK、仓库文档。

---

---

## [2026-12-21 01:05] 配置联动弹窗统一紫调液态玻璃 + APK 重打

- 手机版原生配置界面保持原样；网页端 DeepRelay 弹窗/卡片同步为手机同款紫调液态玻璃（#7C6CFF、圆角 18–26px、半透明卡片、玻璃按钮）；仍使用工具栏「🔗 中转站」打开。
- DeepRelay 注入脚本支持 #cfg-relay-slot 槽位（桌面/调试配置内嵌用）；手机版仍走独立弹窗，功能不变。
- 验证：无头 Edge 移动视口（412×915 仿真 + 原生桥 stub）加载手机版实际页面，工具栏出现「🔗 中转站」，弹窗打开/关闭、账号加载、Key 选择正常，无 JS 异常；gradle --offline --no-daemon assembleDebug 成功。
- **APK**：66,156,005 B / SHA-256 3f5346f6376631edeb773d936785134f29bbe01c885c5eea9ee188a90980308a（66,156,005 B），已同步根目录 洛琪希桌宠-手机版-Demo.apk。
- **涉及**：app/src/main/assets/web/{index.html,js/deeprelay-pet.js}、APK。

---
## [2026-12-21 00:20] 桌宠收尾修复：桌面 AI 配置打不开 / 高配模型 / 流式费用；手机版入口与验证

- **桌面版 AI 面板打不开**：桌面发行版只有 `btn-config`，没有旧的 `btn-ai` / `btn-voice`；`page-adapter.js` 的 `openPanel('ai'|'voice'|'config')` 原来只找 `btn-*`，托盘/右键「AI 设置」「声音」点了无反应。现在映射到 `btn-config`（`btn-ui` 等也有映射）；`roxy-release.js` 的 `release-chip` 与欢迎卡「去配置 AI」同样回落 `btn-config`。
- **模型档位动态适配**：配置面板不再写死高配=`deepseek-v4.1-pro`；根据 `/api/pet/me` 返回的真实模型列表选省钱/标准/高配，缺少 pro 时高配自动用 `deepseek-v4.1-flash-1214`（并在面板说明），避免点了高配报模型不存在。
- **流式与手机端费用显示**：流式响应头没有结算费用，手机版原生 `httpProxy` 也不透传自定义头；现在响应缺少费用头时，从 `/api/pet/logs` 轮询最新一条用量日志，把费用补记到「本次/会话」与请求次数；手机端非流式费用也能同步。
- **手机版入口**：手机版主界面 toolbar 新增「🔗 中转站」按钮，点击打开独立 DeepRelay 联动弹窗（登录/设备码/Key/低余额/档位/上下文/费用说明），不再依赖隐藏的 AI 面板；原生配置页与 DeepRelay 预设保持不变。
- **测试**：无头 Edge 实测桌面 fixture：高配→`deepseek-v4.1-flash-1214`、流式费用 1845 micros 记入会话且请求数=1；手机 fixture：toolbar 出现按钮、弹窗开关正常、账户加载正常；真实桌面网页 + page-adapter 注入验证 `desktopAction('openPanel','ai')` 返回 true 且 `#panel-config` 打开，release-chip 也能打开且显示 DeepRelay 面板；手机版实际页面（412×915 移动仿真 + 原生桥 stub）验证按钮/弹窗，无 JS 异常。APK 重打：66,156,005 B，SHA-256 `f444d60931784197a6c3fdc9b52e771760060173e0f472da1f0aa452fa7afc88`。
- **涉及**：`调试服务端/web/js/deeprelay-pet.js`（桌面/手机共用）、`洛琪希桌宠-手机版/app/src/main/assets/web/js/deeprelay-pet.js`、APK 重打与根目录 APK 同步。

---

## [2026-12-20 23:40] DeepRelay 三阶段联动：账号授权 · 渠道计费 · 700K 上下文 · 语音自算力

- **账号与授权**：配置页新增“🔗 DeepRelay 账号联动”：设备码登录（电脑/手机通用）与本机回调登录；自动创建/选择桌宠专用 Key、一键填入 AI 接口；余额/低余额阈值/每日预算展示与提醒；断开授权不删除 Key；桌宠不保存也不上传密码。
- **渠道与费用**：桌宠请求自动带 `X-Relay-Channel: pet` 与 `X-Relay-Profile`；支持省钱/标准/高配模型档位；实时显示本次/会话/累计大模型费用与请求 ID、是否自动降级；低余额或余额≤0（中转站自动停 API，充值/兑换自动恢复）有顶部提示。
- **上下文控制**：上限 700K tokens，约 80% 自动压缩；压缩用 roxy-memory 生成 `<compacted-summary>` 摘要替换较早对话，保留系统设定/最近对白/长期记忆，摘要不缩小自动放弃；工具结果截头留尾、较早图片占位；50/75/90% 用量提示；手动「立即整理记忆」；模型切换前预压缩；闲置队列整理默认关闭（会耗少量 token）。
- **费用分开**：大模型 LLM（聊天/记忆/Agent 规划）与语音 TTS 分开统计；明确说明本地 GPT-SoVITS/系统 TTS 使用用户自己的算力，不消耗中转站 API 额度；外部 TTS 若走 API 由对应服务单独计费。
- **角色化报错**：402 余额用尽/403 额度/429 限流/上下文超限/5xx 等被改写为洛琪希口吻提示，并保留自动恢复说明。
- **语音部署助手（仅 PC 完整版调试端）**：检查 CPU/内存/GPU/端口与服务；v2.0/v3.0 硬件推荐但自由选择；本机/外部/系统方式；版权授权确认（不推荐、不提供音色，禁止未授权克隆，仅学习与体验）并记录时间；步骤确认；健康检查/试听/回滚说明；不联网下载任何受限音色包。
- **验证**：DeepRelay 隔离实例（临时 DATA_DIR / PORT，未碰真实 DB 与 cloudflared）32 项接口验收 + 原 smoke-test 全过；桌宠 JS `node --check` 全过；CDP 无头 Edge 实测登录后自动填 Key、渠道头/费用捕获、手动压缩 3680→1903 tokens、无 console error；DeepRelay 控制台/管理后台新增区域与语音助手无头实测通过。
- **注意**：DeepRelay 当前运行中的主程序仍是旧代码，需重启 DeepRelay 主程序后新接口与看板才生效；真实 DB 为增量迁移（加列/加表），不重建。邮箱验证码/二次验证按分工不在本轮范围。
- **APK**：重新执行 `gradle --offline --no-daemon assembleDebug` 成功，产物 **66,156,005 B**，SHA-256 `2dfa3929bcef82087a9e05cf2759bbe04a0e52cb82a9ff6e28acc6f568e4f0af`，已同步根目录 `洛琪希桌宠-手机版-Demo.apk`。
- **涉及**：`app/src/main/assets/web/{index.html,js/deeprelay-pet.js}`（新增）、APK 重打。

---

## [2026-12-20 22:45] DeepRelay 中转站联动（AI 配置快捷填充 + 模型拉取 + 本机状态）

- AI 配置页新增「🔗 DeepRelay」区域：自动探测本机 `http://127.0.0.1:18080/healthz`；一键填入 `http://127.0.0.1:18080/v1` + `deepseek-v4.1-flash`；支持填 `sk-dr-...` Key 后读取 `/v1/models` 并填充模型候选。
- 手机版：网页配置页会检测手机环境并提示填 DeepRelay 控制台「公网访问」的 https 地址；原生 OnboardingScreen 增加 DeepRelay 预制（MuMu 模拟器 `http://10.0.2.2:18080/v1`，真机用公网地址）。
- 验证：`node --check` 全过；无头 Edge 实测调试版/网页发行版状态显示「● 本机已运行（127.0.0.1:18080）」、点击填入字段为 DeepRelay 地址与 `deepseek-v4.1-flash`、无 Key 读取模型返回 DeepRelay 的中文鉴权错误；Gradle `assembleDebug` 离线重打 APK 成功（66,155,929 B，SHA-256 `6ab9d856293108476b38c3fc563f014fe7866d978bbb194effcf6d06ab4adba5`，已同步根目录 `洛琪希桌宠-手机版-Demo.apk`）。
- 涉及：`调试服务端/web/{index.html,js/app.js}`、`洛琪希桌宠-网页发行版/web/{index.html,js/app.js}`、`洛琪希桌宠-桌面发行版/web/{index.html,js/app.js}` 与 `dist/win-unpacked/resources/web/**`、`洛琪希桌宠-手机版/app/src/main/assets/web/**` 与 `OnboardingScreen.kt`。
- 说明：桌面 2.5.0 安装版 exe 未重打包（解压版与网页版已生效）；使用前需在 DeepRelay 使用端创建 `sk-dr-...` Key 并填入保存。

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
