<div align="center">

# 洛琪希 AI 桌宠 · 手机版（Android Demo）

**住进手机里的洛琪希（Roxy Migurdia）** —— 竖屏桌宠、悬浮完整人物、后台语音唤醒、外部 TTS、专注陪伴的本地 Android 桌宠 Demo。

手机版 `2.4.1-mobile.1` ｜ 包名 `com.roxy.mobile` ｜ Android 8.0+（API 26+）｜ 协议版本 `2026-12-18.4`

[**⬇️ 下载 Demo APK**](https://github.com/LIHAO418/roxy-mobile-demo/releases/tag/v2.4.1-mobile.1) · [功能总览](docs/01-功能介绍.md) · [快速开始](docs/02-快速开始与安装.md) · [配置教程](#-配置教程ai--tts--悬浮人物--语音唤醒) · [常见问题](docs/06-常见问题-FAQ.md) · [桌面版仓库](https://github.com/LIHAO418/roxy-desktop-pet)

</div>

![洛琪希 AI 桌宠 · 手机版](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-cover.jpg)

> **手机版与桌面版是两个独立仓库**：本仓库只放手机版（Android Demo）的文档、界面截图与 Demo APK；桌面应用版在 [LIHAO418/roxy-desktop-pet](https://github.com/LIHAO418/roxy-desktop-pet)，两者不混在一起分发。
>
> **暂未上架应用商店**：手机版目前是 Android Demo（演示版，调试签名），只通过本仓库 Releases 分发；请勿用于商业用途或二次打包分发。
>
> **本地数据，无账号无埋点**：没有发布者服务器，不做任何数据回传；设置、记忆、聊天记录全部保存在你手机的应用数据里。首次启动需在原生协议门阅读并同意 [四篇法律文档](legal/) 后才能进入。
>
> **免费、非商业、同人作品**，仅供学习与体验。

---

## 📦 下载

前往 **[Releases · v2.4.1-mobile.1](https://github.com/LIHAO418/roxy-mobile-demo/releases/tag/v2.4.1-mobile.1)** 下载 Demo APK（因 GitHub 附件名会过滤中文字符，附件采用英文名）：

| 附件 | 大小 | 说明 |
| --- | --- | --- |
| `RoxyMobilePet-2.4.1-mobile.1-Demo.apk`（手机版 Demo） | 63.1 MB（66,155,929 B） | Android Demo 调试包；竖屏手机桌宠、悬浮完整人物、语音唤醒、外部 TTS、专注陪伴 |

**SHA-256 校验值**

| 安装包 | 字节数 | SHA-256 |
| --- | --- | --- |
| `RoxyMobilePet-2.4.1-mobile.1-Demo.apk` | 66,155,929 | `568130591b619915172346b2f4d6e71c02bc22610272fcdcf1e7378abdf76301` |

- **系统要求**：Android 8.0（API 26）及以上；竖屏手机；建议 Android 12+ 以获得完整的悬浮窗 / 前台服务体验（MuMu 模拟器 Android 15 实测通过）。
- **未签名 / 调试签名提示**：APK 使用调试签名、未上架应用商店，首次安装可能被系统提示「未知来源 / Play 保护机制」拦截，请允许安装或临时关闭 Play 保护后再装。
- **本仓库只发布手机版**：桌面应用版（Windows）请前往 [LIHAO418/roxy-desktop-pet](https://github.com/LIHAO418/roxy-desktop-pet/releases/tag/v2.5.0)。

---

## ✨ 它是什么

洛琪希 AI 桌宠 · 手机版是把桌面版同一套「前端内核 + RuiC-2D 角色模型」装进 Android 的**竖屏手机桌宠**：

- **竖屏全文界面**：开屏就是一整屏的洛琪希；主界面工具栏精简为 **💬 对话 / 🍅 专注陪伴 / ✨ 更多** 三个入口，右上角一个 **⚙ 配置** 全包。
- **原生配置页**：AI 大脑 + 声音 TTS + 悬浮人物 + 后台语音唤醒四件事在同一页（原生 `OnboardingScreen`），改完「保存并开始」。
- **悬浮完整人物**：`FloatingPetService` 把完整的洛琪希悬浮在桌面和其他应用之上——可拖动、点一下回到对话、长按打开悬浮设置，大小 80–420 dp 自由调节。
- **后台语音唤醒**：开启后喊一声「洛琪希」或「Roxy」即可打开对话（需麦克风权限，识别在设备端系统语音服务完成）。
- **外部 TTS**：任何 OpenAI 兼容 `/audio/speech` 接口（如自建 GPT-SoVITS 洛琪希语音包），原生代理直接播放二进制音频；也可选系统语音 / 浏览器语音。
- **局域网 AI 免 Key**：接口地址是 `10.x` / `192.168.x` / `172.16–31.x` / `*.local` / `127.0.0.1` / `10.0.2.2`（模拟器）时可留空 Key，同一个路由器下的 Ollama / llama.cpp / LM Studio 直接连，状态条显示「在线 AI 已就绪」。
- **专注陪伴**：番茄钟 25:00、专注结束语音提醒、心情打卡、投喂与猜谜接龙小游戏，数据只保存在本机。
- **更多只有 4 个页签**：🎨 视觉动效 / 🛠️ 服务权限 / 📦 数据调试 / 📜 协议与声明；主题只保留按时间 / 明亮 / 夜间三种。
- **首启协议门**：四篇法律文档逐篇滚动确认 + 三项逐条勾选，同意后进入原生配置页；不同意退出且不写入任何数据。

### 界面一瞥

> 以下截图为按手机版 **2.4.1-mobile.1** 的界面与文案制作的**虚拟演示界面**（自制演示页面，不含任何个人手机内容；实际画面可能因机型、分辨率与配置略有差异）。

| 竖屏桌宠 · 对话（夜间） | 竖屏桌宠 · 对话（明亮） | 原生配置页（一页四件事） |
| --- | --- | --- |
| ![对话-夜间](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-chat-dark.jpg) | ![对话-明亮](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-chat-light.jpg) | ![原生配置页](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-config.jpg) |
| 悬浮完整人物（桌面之上） | 悬浮设置 · 80–420 dp | 后台语音唤醒 |
| ![悬浮完整人物](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-floating.jpg) | ![悬浮设置](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-float-cfg.jpg) | ![语音唤醒](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-voice-wake.jpg) |
| 专注陪伴 · 番茄钟 | 更多 · 视觉动效 | 更多 · 服务权限 |
| ![专注陪伴](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-focus.jpg) | ![更多-视觉动效](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-more-visual.jpg) | ![更多-服务权限](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-more-service.jpg) |
| 更多 · 数据调试 | 首启协议门 | 竖版封面 |
| ![更多-数据调试](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-more-data.jpg) | ![首启协议门](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-onboard.jpg) | ![竖版封面](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-mobile-demo@main/docs/images/m-cover-vertical.jpg) |

---

## 🆕 手机版 2.4.1-mobile.1 看点

- **竖屏手机桌宠**：`MainActivity` 固定竖屏 + `singleTop`；工具栏只保留 **💬 对话 / 🍅 专注陪伴 / ✨ 更多**，移除了 Agent / 形象 / 摄像头入口，顶栏标题改为「洛琪希桌宠 · 手机版」。
- **原生配置页统一入口**：右上角「⚙ 配置」即原生 `OnboardingScreen`——🤖 AI 大脑 + 🔊 声音 TTS + 📌 悬浮完整人物 + 🎙 后台语音唤醒在同一页；欢迎卡片与左下角状态条都指向这个原生配置页。
- **悬浮完整人物**：重写 `FloatingPetService`，用完整角色立绘作悬浮窗（不再是圆图标）；可拖动、点一下发 `ACTION_OPEN_CHAT` 回对话、长按发 `ACTION_FLOATING_SETTINGS` 打开悬浮设置；大小 80–420 dp 滑杆 + 小 160 / 中 260 / 大 320 / 超大 420 预设，保存后自动重启悬浮窗生效。
- **后台语音唤醒**：`MobilePrefs` 新增 `voiceWake` / `floatingSize`；服务开启且已授权麦克风时用系统 `SpeechRecognizer` 监听，识别到「洛琪希 / Roxy」自动打开对话；Manifest 增加 `RECORD_AUDIO` 与 `FOREGROUND_SERVICE_MICROPHONE`。
- **更多页签精简**：`#plus-tabs` 只保留 🎨 视觉动效 / 🛠️ 服务权限 / 📦 数据调试（+ 协议与声明），移除与原生配置页重复的 声音 / AI / 界面 / 记忆人格 / 语音路由 页签。
- **主题精简**：移除「跟随 Windows」及 `matchMedia` 监听，只保留 🕒 按时间（06:30–18:30 明亮，其余夜间）/ ☀️ 明亮 / 🌙 夜间。
- **局域网 AI 免 Key**：`onlineReady` 支持局域网地址（10.x / 192.168.x / 172.16–31.x / `.local`），模拟器 `http://10.0.2.2:8000/api/ai/v1` 实测连通，左下角显示「在线 AI 已就绪」。
- **实测**：MuMu Android 15（1080×1920）安装启动、更多页签、原生配置页、悬浮全人物、点击悬浮回主界面、AI 聊天（Qwen3-4B 回复）与外部 TTS（GPT-SoVITS 合成）全部正常。
- 完整记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🚀 三步开始

1. **下载并安装 APK**：到 [Releases · v2.4.1-mobile.1](https://github.com/LIHAO418/roxy-mobile-demo/releases/tag/v2.4.1-mobile.1) 下载 `RoxyMobilePet-2.4.1-mobile.1-Demo.apk`，允许「安装未知来源应用」后安装。
2. **过首启协议门**：四篇协议文档逐篇滚动到底 → 三项声明逐条勾选 →「同意并继续 →」；不同意点「不同意，退出」（不写入任何数据）。
3. **配置四件事（原生配置页）**：
   - **🤖 AI 大脑**：填接口地址（如局域网 Ollama `http://192.168.x.x:11434/v1`，或模拟器指向宿主机 `http://10.0.2.2:8000/api/ai/v1`）、模型名（如 `qwen3:4b`）、API Key（局域网可留空）→「测试连接」，右上角显示「在线 AI 已就绪」；
   - **🔊 声音 TTS**：选「外部 TTS / 系统语音 / 浏览器语音」，外部 TTS 填地址（如 `http://10.0.2.2:8091/v1/tts`）、音色（如 `洛琪希 Roxy3.0`）、语速 →「试听一句」；
   - **📌 悬浮完整人物**：拖滑杆或点 小 160 / 中 260 / 大 320 / 超大 420 选悬浮大小；
   - **🎙 后台语音唤醒**：打开开关（首次会申请麦克风权限）；
   - 最后点「保存并开始」。之后想改：点右上角「⚙ 配置」随时回来。

---

## 🔧 配置教程（AI / TTS / 悬浮人物 / 语音唤醒）

| 文档 | 你会得到 |
| --- | --- |
| [docs/01-功能介绍.md](docs/01-功能介绍.md) | 手机版全部功能逐项说明（竖屏桌宠、原生配置页、悬浮完整人物、语音唤醒、专注陪伴、更多 4 页签、协议门…） |
| [docs/02-快速开始与安装.md](docs/02-快速开始与安装.md) | 安装与权限、协议门、界面入口、日常操作、数据存放位置与卸载 |
| [docs/03-配置指南-AI大脑.md](docs/03-配置指南-AI大脑.md) | 局域网自建（Ollama / llama.cpp / LM Studio）、模拟器 `10.0.2.2`、在线 API 的完整步骤、字段含义、测试与排错 |
| [docs/04-配置指南-语音TTS.md](docs/04-配置指南-语音TTS.md) | 外部 TTS（OpenAI 兼容 `/audio/speech`，GPT-SoVITS / CosyVoice / openedai-speech / Kokoro-FastAPI）、系统语音、浏览器语音与排错 |
| [docs/05-悬浮人物与语音唤醒.md](docs/05-悬浮人物与语音唤醒.md) | 悬浮窗权限、拖动 / 点击 / 长按、80–420 dp 与预设、语音唤醒开关与限制、紧急停止 |
| [docs/06-常见问题-FAQ.md](docs/06-常见问题-FAQ.md) | 安装被拦截、连不上 AI、没声音、唤醒没反应、悬浮窗不显示、耗电与后台、数据在哪、怎么卸载等 |

### 一分钟看懂「你该填什么」

| 你想用的方案 | 在「⚙ 配置」里怎么填 |
| --- | --- |
| **电脑上的 Ollama（同一 Wi-Fi）** | AI 接口地址 `http://<电脑局域网IP>:11434/v1`，模型 `qwen3:4b`，Key 留空（10.x / 192.168.x / 172.16–31.x / `.local` 免 Key）；电脑端 Ollama 需设 `OLLAMA_HOST=0.0.0.0` |
| **电脑上的桌面版代理** | AI 接口地址 `http://<电脑IP>:8000/api/ai/v1`（模拟器里写 `http://10.0.2.2:8000/api/ai/v1`），Key 留空 |
| **在线 DeepSeek / OpenAI / 硅基流动** | 官方 `/v1` 地址 + 模型名 + 你自己的 API Key（建议单独低额度 Key） |
| **外部 TTS（洛琪希原声 / 自建）** | TTS 接口地址填任意 OpenAI 兼容 `/audio/speech`（如桌面版语音服务 `http://<电脑IP>:8091/v1/tts`，模拟器 `http://10.0.2.2:8091/v1/tts`），音色填 `洛琪希 Roxy3.0` |
| **系统语音 / 浏览器语音** | 不填地址，直接选引擎即可（离线兜底） |
| **悬浮人物** | 配置页第 3 张卡片：滑杆 80–420 dp，或 小 160 / 中 260 / 大 320 / 超大 420 |
| **语音唤醒** | 配置页第 4 张卡片打开开关，并在系统里授予麦克风权限；之后在后台说「洛琪希」或「Roxy」 |

> 详细的每一步、字段说明、验证方法与排错都写在上面 6 篇文档里，照着做即可。

---

## 🧭 功能地图

| 模块 | 一句话 |
| --- | --- |
| 竖屏桌宠 | 一整屏的洛琪希；随对话情绪切换表情（开心 / 害羞 / 认真 / 低落…）；毛玻璃输入舱与表情气泡 |
| 工具栏 | 💬 对话 / 🍅 专注陪伴 / ✨ 更多 三个入口；更多（左侧浮层）里是对话、专注、配置等快捷卡；右上角 ⚙ 配置 |
| 原生配置页 | AI 大脑（接口 / Key / 模型 / 测试连接 / 恢复默认）、声音 TTS（三种引擎 / 地址 / 音色 / 语速 / 试听一句）、悬浮完整人物（大小滑杆 + 预设）、后台语音唤醒（开关 / 唤醒词 / 麦克风权限）→「保存并开始」 |
| 悬浮完整人物 | `FloatingPetService` 前台服务 + 悬浮窗：完整洛琪希立在桌面与其他应用之上，可拖动；点一下回对话；长按开悬浮设置；80–420 dp；「保存并重启悬浮窗」 |
| 语音唤醒 | 系统 `SpeechRecognizer` 后台监听「洛琪希 / Roxy」，识别后自动打开对话；需麦克风权限；只在功能开启时监听 |
| 对话与语音 | 文字对话；回复可语音播报（外部 TTS / 系统语音 / 浏览器语音）；外部 TTS 经原生 httpProxy 支持二进制音频（WAV / MP3 等） |
| 专注陪伴 | 番茄钟 25:00、开始专注 / 打卡 / 投喂 / 小游戏；今日专注次数与累计分钟、亲密度与投喂次数、心情打卡、相处风格；专注结束洛琪希语音提醒；数据只存本机 |
| 更多 · 视觉动效 | 主题与打光（按时间 / 明亮 / 夜间）、画面滤镜、字幕配色、尺寸预设（小挂件 50% / 标准 75% / 大屏立碑 100% / 超大立碑 125%）、锁定大小 / 比例、动效微调（眨眼频率 / 呼吸幅度 / 视线灵敏度） |
| 更多 · 服务权限 | 权限开关（麦克风 / 悬浮窗 / 通知 / 相册与存储）、紧急停止（一键停掉播报、悬浮窗与后台唤醒）、分通道日志（桌面 / 对话 / AI / 语音 / 悬浮）、配置快照与回滚、角色分享包（不含 Key）、项目文件助手 |
| 更多 · 数据调试 | 配置快照与回滚（导出配置 / 回滚到最新快照 / 刷新日志）、角色分享包（不含 API Key 与聊天记录）、性能与测试模式（60 fps / 竖屏 1080×1920、首字延迟约 0.8 s、模型 qwen3:4b） |
| 首启协议门 | 四篇法律文档逐篇滚动解锁 + 三项逐条勾选；同意后进入原生配置页；不同意退出且不写数据 |

完整说明见 [docs/01-功能介绍.md](docs/01-功能介绍.md)。

---

## 📱 手机版操作速览

| 操作 | 效果 |
| --- | --- |
| 点右上角「⚙ 配置」 | 打开原生配置页（AI / 声音 / 悬浮人物 / 语音唤醒） |
| 点「💬 对话」 | 回到对话输入舱，输入文字发消息 |
| 点「🍅 专注陪伴」 | 打开专注陪伴（番茄钟、打卡、投喂、小游戏） |
| 点「✨ 更多」 | 打开更多面板：视觉动效 / 服务权限 / 数据调试 / 协议与声明 |
| 拖动悬浮人物 | 把它挪到屏幕任意位置 |
| 点一下悬浮人物 | 回到应用并打开对话 |
| 长按悬浮人物 | 打开悬浮设置（大小 + 语音唤醒开关） |
| 说「洛琪希 / Roxy」 | 开启语音唤醒后自动打开对话 |
| 更多 → 服务权限 → 紧急停止全部服务 | 立刻停掉语音播报、悬浮窗与后台唤醒，只保留主界面 |

**数据存放**：设置、记忆、聊天记录、专注数据保存在应用 WebView 本地存储（localStorage）与原生 SharedPreferences；没有发布者服务器，不做任何数据回传；卸载或「清除数据」即全部删除。详见 [legal/03-隐私与数据说明.md](legal/03-隐私与数据说明.md)。

---

## ❓ 常见问题（摘）

- **安装时提示「未知来源」或 Play 保护拦截？** Demo APK 是调试签名、未上架商店，按系统提示允许安装即可（设置 → 应用 → 特殊权限 → 安装未知应用）。
- **「测试连接」失败 / 显示未就绪？** 手机和电脑要连同一个 Wi-Fi / 路由器；地址要写 `http://` 开头、`/v1` 结尾；模拟器里电脑本机地址是 `10.0.2.2`；Ollama 需 `OLLAMA_HOST=0.0.0.0` 并放行防火墙；在线 API 记得填 Key。
- **没声音 / 播放杂音？** 外部 TTS 确认地址是 `/audio/speech` 或 `/v1/tts` 且可被手机访问；临时切「系统语音」测试；2.4.1-mobile.1 起外部 TTS 二进制音频已由原生代理直通。
- **语音唤醒没反应？** 检查配置页唤醒开关、系统麦克风权限、是否被厂商省电策略清掉后台；唤醒依赖系统 `SpeechRecognizer`，部分机型/模拟器可能不可用（目前未在真机实测）。
- **悬浮人物不见了？** 确认已授予「显示在其他应用上层」权限、在配置页打开了悬浮人物、并在最近任务里锁定后台；不同厂商 ROM 限制不同。

更多见 [docs/06-常见问题-FAQ.md](docs/06-常见问题-FAQ.md)。

---

## ⚖️ 版权、免责与素材

- 本软件为**个人非商业同人作品**，与《无职转生》原作者、插画师、出版社、动画制作委员会及任何官方机构**没有任何关联**，也未获其商业授权或背书。
- 洛琪希·米格路迪亚及《无职转生》相关版权归原作者、插画师与制作委员会所有；若权利人认为不宜使用，请联系删除。
- 本软件**不包含**动画原声、声优录音或官方语音包；语音由你自备的 TTS 合成，与动画声优无关。
- 本地 / 局域网 / 在线 AI 与 TTS 均为第三方服务，其可用性、计费与合规由你与该服务商负责；AI 输出可能出错或编造，请自行核实。
- 完整条款：[用户协议](legal/01-用户协议.md) · [免责声明](legal/02-免责声明.md) · [隐私与数据说明](legal/03-隐私与数据说明.md) · [第三方组件与素材声明](legal/04-第三方组件与素材声明.md) · [使用许可](LICENSE)

**宣传片素材署名**：BGM *"Pixelland"* / *"Digital Lemonade"* — Kevin MacLeod (incompetech.com)，Licensed under Creative Commons: By Attribution 4.0 License（https://creativecommons.org/licenses/by/4.0/）；片中洛琪希立绘来自本项目内置 RuiC-2D 模型，界面为自制虚拟演示页截图，未使用 AI 生成角色图。

---

<div align="center">

**洛琪希 AI 桌宠 · 手机版（Android Demo）`2.4.1-mobile.1`** ｜ 发布者：茂茂工作室（个人开发者） ｜ [CHANGELOG](CHANGELOG.md) ｜ [桌面版仓库](https://github.com/LIHAO418/roxy-desktop-pet)

</div>