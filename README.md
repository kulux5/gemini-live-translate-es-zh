# 西语同传 · Gemini Live Translate

**一个 HTML 文件实现的西班牙语 ⇄ 简体中文实时语音同传网页。** 打开网页、允许麦克风、填入 Gemini API Key，就能把现场西语实时译成中文语音和双语字幕；切到互译模式后，说中文也会译成西语。

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)
[![Single file](https://img.shields.io/badge/build-none%20·%20single%20file-3b82f6.svg)](#项目结构)
[![Model](https://img.shields.io/badge/model-gemini--4--live--translate-f59e0b.svg)](https://ai.google.dev/gemini-api/docs/live)
[![Mobile](https://img.shields.io/badge/mobile-Android%20Chrome%20%2F%20iOS%20Safari-8b5cf6.svg)](#浏览器兼容性)
[![Vercel](https://img.shields.io/badge/vercel-live--translate--coral--five-000000?logo=vercel)](https://live-translate-coral-five.vercel.app/)

**在线使用：<https://live-translate-coral-five.vercel.app/>**（手机可直接打开并添加到主屏幕）

<img src="docs/preview.png" alt="手机端自动互译示例" width="310" /> <img src="docs/push-to-talk.png" alt="按键对话的中文和西语按钮" width="310" />

*手机界面示例，使用模拟设备和示例字幕。*

> 为「中方同事 + 西语同事」的工程会议场景准备：手机放在桌上就能用，不需要电脑、不需要安装 App、不需要后端。

---

## 更新记录

### 2026-12-16 · 字幕开关与单向翻译优化

- 字幕栏左侧新增「字幕」开关。关闭后仍能听到播报、复制记录和导出 Markdown，重新打开会恢复之前的显示方式。
- 「语言与声音」新增「单向翻译时忽略中文发言」，默认开启。西语译中文时，网页会提示模型跳过中文发言，并在本地核对疑似重复的译文。
- 修复中西语交替发言时，下一句西语的译文可能显示在中文原文下方的问题。

### 2026-12-15 · 自动互译、按键对话与翻译背景

- 首页新增「按键对话」。两个人轮流按住各自的语言按钮，松开后播报译文。再按一次可打断上一句播报。
- 「自动互译」和「按键对话」优先使用内置麦克风和扬声器。切回单向时恢复原来的收音设置。
- 自动互译缩短了播报后的反向收音暂停时间，并减少了两个会话重复显示同一句原文的情况。
- 「术语表」新增可编辑的「翻译背景」，预设智利医院建设、工程及医疗术语背景。「语言与声音」中的单向设置更名为「翻译目标语言」。

### 2026-12-15 · 浅色首页、术语导入与纪要导出

- 首页改用浅灰蓝背景和白色卡片。点击「密钥」「收音」「语言与声音」「术语表」「纪要导出」图标即可打开对应面板。
- 收音选项改为「戴耳机听会议」「戴耳机交谈」「手机外放」，并用中文标明降噪和回声消除设置。
- 术语表支持导入 TXT、Markdown、CSV 和 TSV 文件。默认对照更新为 `Inspector Fiscal = 业主现场监理`，移除 `ITO / Inspección Técnica de Obras`。
- 「纪要导出」支持将译文或双语对照保存为 Markdown 文件，也可以通过手机系统分享给其他应用。

## 目录

- [这个项目解决什么问题](#这个项目解决什么问题)
- [功能](#功能)
- [快速开始](#快速开始)
- [部署成 HTTPS 网址（推荐）](#部署成-https-网址推荐)
- [使用说明](#使用说明)
- [工作原理](#工作原理)
- [隐私与安全](#隐私与安全)
- [已知限制](#已知限制)
- [浏览器兼容性](#浏览器兼容性)
- [项目结构](#项目结构)
- [本地修改与发布](#本地修改与发布)
- [常见问题](#常见问题)
- [参与贡献](#参与贡献)
- [English summary](#english-summary)
- [免责声明](#免责声明)
- [许可证](#许可证)

---

## 这个项目解决什么问题

拉美项目开会时，西语发言和中文发言交替出现，普通翻译工具要么只能单向、要么要装 App、要么延迟高到跟不上。本项目用 Google 的 **Gemini 4 Live Translate** 模型做流式语音翻译：

- **单向模式**（默认）：说西班牙语 → 实时听到中文播报 + 中文字幕，同时保留西语原文。
- **自动互译**适合中西双语讨论。双方可以直接说话，外放时等播报结束再接话。
- **按键对话**适合两人面对面交谈。按住各自的语言按钮就能指定翻译方向。

整个前端只有一个 `index.html`，没有构建步骤、没有第三方脚本、没有服务端，方便自己部署和审计。

## 功能

| 分类 | 能力 |
| --- | --- |
| 实时同传 | 单向同传（默认西语 → 中文）、自动互译、按键对话，运行中可切换 |
| 双语字幕 | 蓝色原文 + 深色译文，按停顿和句末标点自动分段 |
| 字幕工具 | 双语、仅译文、仅原文、关闭字幕，`A+` 四档字号，复制全部记录，清空，上翻时不强制回到底部 |
| 收音模式 | 戴耳机听会议（关降噪）、戴耳机交谈（开降噪）、手机外放（开回声消除） |
| 试麦 | 5 秒本地试麦，不需要 API Key，不上传音频 |
| 稳定性 | 断线指数退避重连（1/2/4/8 秒，连续 5 次失败停止并提示原因） |
| 长会议 | 50 分钟主动换新会话，旧会话译完最后一句再关，切换期间缓存音频 |
| 实时性 | 发送缓冲超过 256 KB 时丢弃旧音频；断线时只保留最近约 2 秒 |
| 设备 | 麦克风热插拔自动恢复；屏幕常亮（Wake Lock） |
| 移动端 | 触屏 44px 点击区、输入法弹出适配、安全区适配、iOS 输入不放大 |

## 快速开始

### 1. 准备 API Key

在 [Google AI Studio](https://aistudio.google.com/apikey) 创建一个 API Key，并确认可以调用 `gemini-4-live-translate` 模型。

> 页面只使用 **Gemini 4 Live Translate** 这一个模型。如果 Key 能按模型限制权限，只勾选它即可。

### 2. 打开页面

- 在线版：直接打开 <https://live-translate-coral-five.vercel.app/>。
- 本地版：用**电脑版 Chrome / Edge** 直接双击 `index.html` 即可（`file://` 已适配）。
- 安卓手机：**建议使用 HTTPS 网址**。通过文件管理器打开通常是 `content://`，浏览器会限制麦克风，可能无法收音。

### 3. 五步开始

1. 打开「收音」，点 **「试麦 5 秒」**，允许麦克风权限，说话看音量条。
2. 打开「密钥」，在 **Gemini API Key** 里粘贴密钥（试麦不需要）。
3. 选「西语 → 中文」「自动互译」或「按键对话」。
4. 单向同传可在「收音」选择设备和收音方式。另两种模式会自动请求外放和回声消除。
5. 点底部的开始按钮。若使用按键对话，等语言按钮亮起再按住说话。

## 部署成 HTTPS 网址（推荐）

浏览器只在**安全上下文**（HTTPS 或 localhost）下稳定提供麦克风和 AudioWorklet。项目是纯静态页面，任选一个平台上传 `index.html` 即可，无需构建命令。

<details>
<summary><b>Cloudflare Pages</b></summary>

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers & Pages**。
2. **Create** → **Pages** → **Upload assets**。
3. 把本仓库的 `index.html` 拖进去，部署。
4. 得到 `https://<项目名>.pages.dev` 网址。
</details>

<details>
<summary><b>GitHub Pages</b></summary>

1. 仓库 **Settings** → **Pages**。
2. **Source** 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 保存后访问 `https://<用户名>.github.io/<仓库名>/`。
</details>

<details>
<summary><b>Vercel / Netlify / 任意静态服务器</b></summary>

把 `index.html` 作为站点根目录的入口文件上传即可。也可以放在 Nginx、Caddy 或对象存储后面，只要最终是 HTTPS。
</details>

部署到手机后，用 Chrome 打开网址 → 右上角菜单 → **添加到主屏幕**，以后点图标就能用。

## 使用说明

### 模式

| 模式 | 说西班牙语 | 说中文 | 会话数 |
| --- | --- | --- | --- |
| 西语 → 中文 | 译成中文语音 + 字幕 | 默认保留原文，尽量避免重复播报 | 1 |
| 自动互译 | 自动译成中文 | 自动译成西班牙语 | 2 |
| 按键对话 | 按住「Hablar español」译成中文 | 按住「按住说中文」译成西班牙语 | 每次按下建立 1 个会话 |

**单向同传**的「翻译目标语言」控制译文和播报，可选简体中文、西班牙语或英语。自动互译和按键对话固定在中文与西语之间切换。

在「语言与声音」中可以开关「单向翻译时忽略中文发言」。它仅用于「西语 → 中文」。开启后，网页会提示模型跳过独立的中文发言，并比对近期中文原文和疑似重复的译文。音频先于文字到达或两个人快速接话时，仍可能听到少量复述。

**自动互译**同时使用两个会话，音频输入按两路计量。外放时，网页在播报期间和结束后约 0.1 秒内暂停反向收音，避免把译文再次翻译。此时抢话可能漏掉句首。

**按键对话**启动后保留麦克风权限，等待按键时不上传麦克风音频。按住按钮时只把本轮语音送到选定的翻译方向，松开后播报。下一次按下会结束上一轮，若要听完上一句，请等播报结束。

### 收音模式怎么选

自动互译和按键对话优先选择内置麦克风和扬声器，保留手动静音状态。如果浏览器无法指定扬声器，页面会提示「请确认系统外放」。连接蓝牙耳机时请特别留意手机系统的输出选择。切回单向后可以自行选择以下收音方式。

| 场景 | 选择 | 说明 |
| --- | --- | --- |
| 戴耳机，手机放桌上收整个会议室 | 戴耳机听会议 | 关闭降噪，避免把远处人声当噪声压掉 |
| 戴耳机，环境嘈杂 | 戴耳机交谈 | 开启降噪 |
| 不戴耳机，手机外放 | 手机外放 | 开启回声消除；播报期间会暂停反向收音，等播完再接话 |

> 外放时音量不要开太大；播报期间中文可能不会出现在字幕里，这是回声保护的正常代价。

### 字幕工具栏

- 点左侧的 **「字幕」开关**，或在下拉菜单选「关闭字幕」，即可隐藏字幕。语音播报和转写继续，本次记录仍可复制或导出。再次打开会恢复之前的「双语」「仅译文」或「仅原文」显示方式。
- **A+**：在 19 / 24 / 30 / 15 px 之间切换字号。
- **复制**：导出带 `[ES]` / `[ZH]` 标注的双语文本，方便整理会议记录。
- **清空**：删除当前字幕记录，同传继续运行。
- 往上翻看历史字幕时不会被拉回底部，点 **「↓ 回到最新」** 回到底部。

### 术语表与翻译背景

点「术语表」顶部的「翻译背景」，填写会议场景、口音和专业领域。默认背景适用于智利医院建设会议。可清空以关闭背景提示，也可点「恢复默认背景」。设置保存在当前浏览器，每次建立会话时发送给 Gemini。自动互译和单向同传会在修改后切换会话，按键对话从下一轮起使用新设置。

打开「术语表」，每行填写一组 `西语 = 中文`，也可以点「导入术语文件」选择不超过 1 MB 的 UTF-8 文本。每行两列，用等号、逗号或制表符分隔。同名词条采用文件里的译法，其他词条保留。导入后可以查看新增、更新和跳过的条数。修改术语的生效时间与翻译背景相同。

- 模型对「角色扮演」「格式要求」类指令不敏感，甚至可能被干扰，**这里只放术语对照，越短越稳**。
- 项目不在智利时，请按当地说法核对或删减。

### 纪要导出

清空字幕或刷新页面前，打开「纪要导出」，选择「仅译文」或「双语对照」，再点「下载 Markdown (.md)」。文件按导出时间命名，保留字幕顺序，不自动生成摘要。

点「分享至其他应用」可调用系统分享菜单。浏览器不支持文件分享时会尝试分享文本，无法调用分享菜单时会下载文件。

### 静音

点左下角的扬声器按钮可以暂停或恢复语音播报。静音与字幕开关互相独立，同时关闭时仍会生成记录。需要停止翻译时请点「停止」。

## 工作原理

```
麦克风 ──► 16 kHz PCM（AudioWorklet，带抗混叠低通）
      ──► WebSocket: BidiGenerateContent（v1beta）
      ──► 24 kHz 译文音频 + 双向转写
      ──► 字幕分段（1.4 秒停顿 / 句末标点） + 播放队列
```

- **采集**：`AudioWorklet` 把设备采样率降到 16 kHz，降采样前先做约 6.5 kHz 低通，避免高频混叠。
- **传输**：`wss://generativelanguage.googleapis.com/ws/...BidiGenerateContent`，`responseModalities: ["AUDIO"]`，同时开启输入/输出转写用于字幕。
- **会话**：单向同传和自动互译每个方向各用一个会话，50 分钟主动换新。按键对话按发言轮次连接。
- **播放**：24 kHz 的 `AudioContext`，队列断流后预留 60 ms 缓冲吸收网络抖动。

## 隐私与安全

- **无后端、无统计、无第三方脚本**，页面只连接 Google 的 Gemini 接口。
- **API Key 只存在本机**：默认不保存；勾选「在此浏览器记住密钥」后以**明文**写入 `localStorage`，仅建议在私人设备使用。
- **音频、翻译背景与术语表会发送给 Google** 用于翻译，受 [Google 服务条款](https://ai.google.dev/gemini-api/terms) 约束。试麦功能完全在本地运行。
- **公开部署时请注意**：任何访问者都能看到密钥输入框，但看不到你的 Key。若要给他人使用，建议改为由服务端签发临时令牌（`v1beta` 接口可用 ephemeral token），不要把长期 Key 交给别人。

## 已知限制

- 自动互译使用两个会话，实际费用取决于两路输入和输出的音频用量。
- **源语言由模型自动识别**，无法手动指定。西语偶尔会被识别成葡语，但只影响蓝色原文字幕，中文译文一般不受影响。
- **多人同时说话、口音重、离麦克风远**时译文质量会下降。
- **外放回声保护期间**，中文发言可能不会出现在字幕上。
- **安卓连接蓝牙耳机**时，系统可能把音频切到通话模式，音质下降，网页层无法控制。
- **手机锁屏或切到后台**可能中断同传；页面使用 Wake Lock 尽量保持屏幕常亮，但浏览器仍可能回收后台页。
- **字幕不做持久化**，刷新即丢失；需要留存请先用「纪要导出」或「复制」保存。
- 依赖 Google 的 `v1beta` 实时接口和 `gemini-4-live-translate` 模型，接口或模型调整后可能需要更新代码。

## 浏览器兼容性

| 浏览器 | 支持情况 |
| --- | --- |
| Chrome / Edge（桌面） | ✅ 支持 `file://` 直接打开 |
| Android Chrome | ✅ 推荐 HTTPS；`content://` 打开可能无法收音 |
| iOS Safari 14.1+ | ✅ 需 HTTPS；后台与锁屏行为受系统限制 |
| Firefox | ⚠️ AudioWorklet / 实时音频支持不完整，不建议 |

依赖 `getUserMedia`、`AudioWorklet`、`WebSocket` 和 Web Audio。没有麦克风权限时页面会给出具体原因，并提供「申请权限」按钮单独触发授权。

## 项目结构

```text
.
├── index.html          # 全部功能：界面、样式、采集、连接、字幕
├── docs/
│   ├── preview.png     # 自动互译
│   └── push-to-talk.png # 按键对话
├── LICENSE             # MIT
└── README.md
```

没有依赖、没有构建步骤。修改 `index.html` 后刷新浏览器即可生效。

## 本地修改与发布

仓库本身就是站点，克隆下来直接改：

```bash
git clone https://github.com/kulux5/gemini-live-translate-es-zh.git
cd gemini-live-translate-es-zh
# 编辑 index.html，用浏览器打开验证
git add -A
git commit -m "更新页面"
git push
```

本仓库已绑定 **Vercel**：推送到 `main` 会自动触发生产部署，线上地址 <https://live-translate-coral-five.vercel.app/>。如果用其他平台（Cloudflare Pages、Netlify），同样可以绑定仓库实现推送即发布；未绑定时重新上传 `index.html` 即可。

## 常见问题

<details>
<summary><b>点「开始」后一直停在「正在请求麦克风权限」</b></summary>

检查系统里 Chrome 的麦克风权限，以及浏览器地址栏左侧的站点权限。安卓上还可能是 `content://` 打开方式导致浏览器拒绝授权，改用 HTTPS 网址即可。
</details>

<details>
<summary><b>能收音、没有译文</b></summary>

确认 API Key 有效、已开通 `gemini-4-live-translate` 模型、账户有配额。页面会把服务端返回的错误原因显示出来；连续失败 5 次后会停止重试。
</details>

<details>
<summary><b>说中文没有翻译</b></summary>

默认的「西语 → 中文」模式会尽量跳过中文发言。需要中文译西语时，选择「自动互译」，或在「按键对话」中按住中文按钮说话。
</details>

<details>
<summary><b>字幕越来越长、顺序乱</b></summary>

正常情况按 1.4 秒停顿或句末标点分段。若网络抖动明显，页面会丢弃过期音频保证实时；字幕本身是逐段追加的，不会整块刷新。
</details>

<details>
<summary><b>能离线用吗？</b></summary>

不能。翻译在 Google 云端完成，必须联网。
</details>

<details>
<summary><b>怎么控制费用？</b></summary>

在 Google Cloud 控制台给项目设置预算和配额上限；自动互译持续使用两个会话，只需偶尔互译时可用按键对话。
</details>

## 参与贡献

欢迎提 Issue 和 Pull Request。改动前请确认：

- 保持**单文件、零依赖、零构建**；
- 不要把任何 API Key、令牌或个人数据提交进仓库；
- 如果你改了行为，请同步更新本 README 的对应章节。

## English summary

**gemini-live-translate-es-zh** is a single-file web app for real-time Spanish ⇄ Simplified Chinese speech translation, powered by Gemini 4 Live Translate.

- One `index.html` — no build step, no backend, no third-party scripts.
- Live translated speech plus bilingual subtitles; choose one-way translation, automatic two-way translation or push-to-talk.
- Three capture modes: headset far-field, headset near-field, and phone speaker with echo protection.
- A local 5-second microphone test that needs no API key, exponential-backoff reconnects, and 50-minute session rotation.
- Your API key stays in the browser (optionally remembered in `localStorage`); audio, translation context and glossary entries are sent to Google for translation.

Open the page over HTTPS (or `file://` in desktop Chrome/Edge), allow the microphone, paste a Gemini API key, and press Start. See the Chinese sections above for the details.

## 免责声明

本项目为个人使用的非官方工具，与 Google 无关联。翻译由 Gemini API 提供，使用即表示你同意遵守 Google 的相关服务条款；请勿将本项目用于需要专业译员或法律效力的场景。

## 许可证

[MIT](LICENSE) © 2026 gemini-live-translate-es-zh contributors
