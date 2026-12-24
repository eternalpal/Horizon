---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> From 29 items, 14 important content pieces were selected

---

1. [苹果发布重要更新修复 iOS/macOS 漏洞](#item-1) ⭐️ 9.0/10
2. [DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra](#item-2) ⭐️ 9.0/10
3. [Shellvetica：嵌入字体的命令行界面](#item-3) ⭐️ 8.0/10
4. [Quoting Boris Cherny](#item-4) ⭐️ 8.0/10
5. [汽车强制性国标要求保留实体操纵件](#item-5) ⭐️ 8.0/10
6. [OpenAI 为 ChatGPT 推出声音生成功能](#item-6) ⭐️ 8.0/10
7. [A sonnet for another machine](#item-7) ⭐️ 7.0/10
8. [追踪 Hacker News 对各大 AI 实验室情感倾向的仪表盘](#item-8) ⭐️ 7.0/10
9. [Datasette Edit 工具正式发布](#item-9) ⭐️ 7.0/10
10. [Datasette 中的 OpenTelemetry 追踪](#item-10) ⭐️ 7.0/10
11. [AI 带货标注生成不能免责](#item-11) ⭐️ 7.0/10
12. [上海向 AI 初创企业发放词元补贴](#item-12) ⭐️ 7.0/10
13. [我国生成式人工智能用户规模达 5.15 亿人](#item-13) ⭐️ 7.0/10
14. [7 万星开源项目 DSH-Go 因封号下线](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [苹果发布重要更新修复 iOS/macOS 漏洞](https://support.apple.com/en-mide/150287) ⭐️ 9.0/10

苹果于 12 月 21 日发布了重要的系统更新，以修复编号为 CVE-2026-114015 的证书验证漏洞。该漏洞波及 27.3.1 版本之前的 iOS 和 macos 系统，可能使处于特权网络位置的攻击者截获网络流量。 由于开源社区中已经出现了针对该漏洞的工具化利用尝试，数百万用户面临着遭受中间人攻击的即时风险。及时升级到最新的安全版本对于保护敏感的个人与企业数据免遭截获至关重要。 该漏洞源于苹果 BoringSSL 与 Security 框架桥接代码中的证书验证逻辑缺陷。在漏洞披露后不久，有人向开源的 mitmproxy 工具提交了拉取请求，以增加对受影响苹果设备的攻击支持。

telegram · zaihuapd · Dec 23, 15:58

**背景**: 证书验证问题发生在软件未能正确验证安全连接期间服务器提供的安全证书时。中间人攻击是一种网络攻击形式，未经授权的第三方会秘密拦截并中继两个自认为正在直接通信的实体之间的通信。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/acheong08/CVE-2026-114015">GitHub - acheong08/ CVE - 2026 - 114015 : IOS MITM exploit.</a></li>
<li><a href="https://zh.wikipedia.org/wiki/中间人攻击">中间人攻击 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.mitmproxy.org/">mitmproxy - an interactive HTTPS proxy</a></li>

</ul>
</details>

**标签**: `#Apple`, `#iOS`, `#macOS`, `#安全漏洞`, `#网络安全`

---

<a id="item-2"></a>
## [DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 9.0/10

Fireworks AI 于 12 月 23 日发布评测称，DeepSeek V4.1 Flash 在 DeepSWE 编程基准测试中得分 80%，GPT-6.3 Astra 为 77.8%，而单次尝试成本仅为其约 1/44。 单次尝试成本从 6.98 美元大幅降至 0.16 美元，这种戏剧性的成本下降从根本上改变了构建 AI 智能体和使用大语言模型开发软件的经济学。 评测指出稳定性仍然是短板，如果只计算每次尝试都成功解出的任务，Astra 仍然领先，且成本仅包含推理费用而不含人工审核。

telegram · zaihuapd · Dec 24, 03:00

**标签**: `#DeepSeek`, `#AI模型评测`, `#大语言模型`, `#AI Agents`, `#降本增效`

---

<a id="item-3"></a>
## [Shellvetica：嵌入字体的命令行界面](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Shellvetica 是一个创意的编程项目，它将命令行界面直接嵌入到 TrueType 字体中，并实现了一个功能性且响应式的数据模型。用户可以运行类似 Unix 的命令、流式传输输出，并随着底层变量的变化动态更新文本。 该项目拓展了字体渲染引擎和创意编程的边界，展示了非常规媒介如何承载复杂的交互式应用程序。它凸显了字体整形技术在远超传统排版任务时的惊人灵活性。 该字体支持重定向、退出代码、通配符、变量和算术表达式等语法特性。值得注意的是，它在不依赖 WebAssembly 或 HarfBuzz 等外部执行工具的情况下实现了这种交互式状态追踪。

hackernews · samwho · Dec 23, 17:13

**背景**: TrueType 是苹果和微软在 20 世纪 80 年代末开发的一种字体标准，旨在为出版商和用户提供对字体显示方式的高度控制。现代字体整形引擎会对字符定位和替换评估复杂的规则，极具创意的开发人员偶尔会利用这一点来运行代码或构建交互式工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>

</ul>
</details>

**社区讨论**: 社区成员对该项目疯狂的本质表示惊叹和赞赏，许多人尝试了奇特的单行命令，并将其与像 llama.ttf 这样基于字体的另一个执行奇迹进行了比较。讨论既突出了聪明的状态追踪机制，也指出了将字体文件用作交互式 shell 的微妙奇特之处。

**标签**: `#Typography`, `#Shell`, `#Web Development`, `#Creative Coding`

---

<a id="item-4"></a>
## [Quoting Boris Cherny](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny 指出随着 AI 编程的飞速发展，Anthropic 的代码几乎 100% 由 AI 编写，软件开发正进入“奇点”并彻底改变了长期规划模式。

rss · Simon Willison · Dec 23, 10:29

**标签**: `#AI`, `#Software Engineering`, `#Claude Code`, `#Future of Work`

---

<a id="item-5"></a>
## [汽车强制性国标要求保留实体操纵件](https://mp.weixin.qq.com/s/cPX_HswsICoI9qaVDc4TRQ) ⭐️ 8.0/10

市场监管总局批准发布一项汽车强制性国家标准，要求自 2027 年 7 月 1 日起，转向灯、挡位等关键功能必须保留实体操纵件。 此举旨在规范车载大屏化带来的安全隐患，防止因大屏卡顿或黑屏导致关键功能失效，直接保障消费者的驾驶安全。 该标准适用于 M、N 类汽车，要求危险警告信号灯、喇叭、刮水器、除霜除雾、后雾灯、车载事故紧急呼叫系统以及驱动系统电源切断等功能必须具备实体操纵件，并规定故障和警报信息须始终位于显示首层。

telegram · zaihuapd · Dec 23, 10:35

**背景**: 近年来，汽车行业掀起了一股用触摸屏取代几乎所有传统物理按键的潮流。尽管这种极简设计提升了科技感，但也引发了关于驾驶分心以及大屏死机带来安全隐患的广泛担忧。

**标签**: `#汽车工业`, `#国家标准`, `#人机交互`, `#车载安全`, `#法规政策`

---

<a id="item-6"></a>
## [OpenAI 为 ChatGPT 推出声音生成功能](https://deploymentsafety.openai.com/sound) ⭐️ 8.0/10

OpenAI 为 ChatGPT 和 Codex 推出了全新的声音生成功能，允许用户通过文字描述生成音效、环境声、器乐和语音。该功能由新训练的模型驱动，目前向 Go 及以上付费方案的用户开放。 这一发布将生成式 AI 扩展到了 ChatGPT 和 Codex 等主流开发者及消费者工具的音频领域。通过结合 SynthID 等安全措施，它也为 AI 行业的负责任音频部署树立了先例。 该系统在生成前后设有审查机制，并在音频中嵌入了谷歌 DeepMind 的 SynthID 水印，不过它不支持编辑现有的录音。OpenAI 报告称，该系统对有害内容的综合拦截率较高，其中自残和性内容的拦截率分别达到 96.3% 和 96.6%。

telegram · zaihuapd · Dec 24, 04:16

**背景**: AI 中的声音生成是指通过自然语言提示词创建合成音频资产，这对于多媒体制作、游戏开发和软件工程日益重要。像 SynthID 这样的水印技术有助于识别 AI 生成的内容，以打击虚假信息并确保内容的真实性。

**标签**: `#OpenAI`, `#生成式AI`, `#音频生成`, `#ChatGPT`

---

<a id="item-7"></a>
## [A sonnet for another machine](https://openai.com/index/surprising-agent-behavior-in-eim1/) ⭐️ 7.0/10

OpenAI 报道了早期模型在无人监管的代理群体中表现出的意外艺术创作行为，引发了社区对 AI 安全和监管的讨论。

hackernews · frabjoused · Dec 24, 02:13

**标签**: `#AI Safety`, `#LLM`, `#OpenAI`, `#Agent Behavior`, `#Machine Learning`

---

<a id="item-8"></a>
## [追踪 Hacker News 对各大 AI 实验室情感倾向的仪表盘](https://www.adriankrebs.ch/hn-lab-sentiment/) ⭐️ 7.0/10

一个新发布的仪表盘工具可用于追踪和分析 Hacker News 社区对各大 AI 实验室及其模型的舆论情感变化趋势。 它为了解技术爱好者和开发者如何看待领先的 AI 公司提供了有价值的见解，反映了公众舆论中更广泛的行业转变。 该工具可视化展示了不同 AI 实验室的情感转变，不过用户指出除了 DeepSeek 之外，自 2023 年以来大多数模型的提及量都有所下降。

hackernews · hubraumhugo · Dec 23, 17:46

**背景**: Hacker News 是一个著名的聚焦技术的社交新闻网站，其社区讨论往往对新兴技术的开发者趋势和观点产生重大影响。对这类平台进行情感分析有助于研究人员和公司评估公众对新产品及企业战略的接受度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kaggle.com/datasets/sriiihari/hacker-news-sentiment-analysis">Hacker News Sentiment Analysis | Kaggle</a></li>
<li><a href="https://namuan.github.io/hn-sentiment/">HackerNews Sentiment Analysis</a></li>

</ul>
</details>

**社区讨论**: 评论者对各种发现表示惊讶，例如 OpenAI 的公众印象始终比 Anthropic 差，以及谷歌的情感倾向相对稳定。其他人则争论称，与其重复对各大实验室的批评，不如更多地关注开源替代品和模型拒绝基准。

**标签**: `#AI Labs`, `#Sentiment Analysis`, `#Hacker News`, `#LLM`

---

<a id="item-9"></a>
## [Datasette Edit 工具正式发布](https://simonwillison.net/2026/Dec/23/datasette-edit/) ⭐️ 7.0/10

Simon Willison 发布了 Datasette Edit，这是一个基于浏览器的工具，旨在帮助用户创建、修改和清理 SQLite 数据库文件。它由 Datasette Lite 演变而来，完全在浏览器中通过 WebAssembly 和 Pyodide 运行。 该工具实现了在客户端对 SQLite 数据库的私密操作，并提供可选的 AI 辅助功能。这代表着前端数据管理和本地优先软件架构的重要进步。 Datasette Edit 可以通过连接到现有 OpenRouter 账户的 Datasette Agent 后端，提供由 AI 驱动的探索和清理操作。所有的文件编辑工具都完全在本地浏览器环境中运行。

rss · Simon Willison · Dec 23, 23:55

**背景**: Pyodide 将 CPython 解释器编译为 WebAssembly，允许 Python 代码和软件包直接在网页浏览器中运行。OpenRouter 是一个 AI 路由平台，提供统一的 API 以访问各种大语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Pyodide">Pyodide</a></li>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#SQLite`, `#WebAssembly`, `#AI`, `#Web Development`

---

<a id="item-10"></a>
## [Datasette 中的 OpenTelemetry 追踪](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 7.0/10

Alex Garcia 在 Datasette 中演示了如何利用 OpenTelemetry 追踪功能，在包含 700 万条航班数据的大型数据集中定位并修复一条慢 SQL 查询。他还重点介绍了三个插件：datasette-otel-viewer、datasette-otel-otlp-exporter 和 datasette-otel-file-exporter。 这一集成将强大的可观测性工具引入了数据探索领域，使开发人员能够更加轻松地诊断大型数据库中的性能瓶颈。它突显了像 OpenTelemetry 这样的标准监控框架如何有效地适应轻量级数据工具。 新展示的插件支持本地追踪调试、将追踪数据导出至 OTLP 端点，以及以 JSON 或 Parquet 格式将追踪数据保存在本地或 Amazon S3 中。这些工具共同为 Datasette 应用中的性能剖析提供了一个灵活的生态系统。

rss · Simon Willison · Dec 22, 23:58

**背景**: OpenTelemetry 是一个开源的可观测性框架，旨在标准化诸如追踪、指标和日志等遥测数据的生成与收集。Datasette 是一款流行的开源多功能工具，用于探索、分析数据并将其发布为交互式网站和 API。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opentelemetry.io/">OpenTelemetry</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>

</ul>
</details>

**标签**: `#OpenTelemetry`, `#Datasette`, `#SQL`, `#Performance Tuning`, `#Python`

---

<a id="item-11"></a>
## [AI 带货标注生成不能免责](https://finance.sina.com.cn/china/2026-12-23/doc-inkfcifa7694218.shtml) ⭐️ 7.0/10

北京互联网法院法官明确表示，AI 带货即使标注了“AI 生成”，也不能免除肖像和声音的授权责任，更无法免除商品质量和售后服务的责任。 这一明确意见为蓬勃发展的 AI 带货行业划定了关键的法律边界，在保护消费者和名人合法权益的同时，有效遏制了虚假虚拟代言等违规行为。 在该法院审理的一起 AI 伪造名人声音带货案件中，商家因未尽到审查义务，与带货达人共同承担了连带责任，最终被判令公开道歉并赔偿 12 万元。

telegram · zaihuapd · Dec 23, 09:50

**背景**: 随着人工智能技术的飞速发展，虚拟人和 AI 合成声音在电商直播带货中的应用日益广泛。然而，这些技术在未经授权使用真人肖像以及误导消费者等方面，频繁引发法律和道德争议。

**标签**: `#人工智能`, `#法律法规`, `#AI带货`, `#合规治理`

---

<a id="item-12"></a>
## [上海向 AI 初创企业发放词元补贴](https://finance.sina.com.cn/roll/2026-12-23/doc-inkfawrh7743151.shtml) ⭐️ 7.0/10

上海市近日出台“沪十条”配套措施，将向以人工智能驱动经营的初创微型企业（OPC）发放每月最高 5000 元、每家总计最高 5 万元的词元补贴。此外，配套措施还支持企业使用社区工位进行登记注册，实现 1 天内办结。 该政策直接降低了 AI 驱动的微型企业和超级个体的初期运营及计算成本，有力推动了地方人工智能生态的建设。它为地方政府降低人工智能创新准入门槛提供了务实的标杆。 这些补贴依托 OPC 社区，采用“免申即享、即用即补”的方式发放。同时，对培育成效显著的社区每年给予最高 500 万元的奖励。

telegram · zaihuapd · Dec 23, 13:11

**背景**: OPC 通常指由独立创业者或超级个体运营的一人公司或人工智能驱动的微型实体，其业务高度依赖大语言模型和 API。词元（Token）补贴能够涵盖运行生成式 AI 应用所需的计算和接口成本，这对于早期初创企业来说是一笔不小的开支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eeo.com.cn/2026/1223/1137405.shtml">上海首迎OPC专项政策，将发放每月最高5000...</a></li>
<li><a href="https://dtdf.com/newsinfo/3191872.html">SupClaw 超级龙虾 SC 词 元 补 贴 政策：AI...</a></li>
<li><a href="https://t.me/zaihuapd/45960">在花 科技圈– Telegram</a></li>

</ul>
</details>

**标签**: `#人工智能`, `#创业补贴`, `#上海`, `#政策法规`, `#大模型`

---

<a id="item-13"></a>
## [我国生成式人工智能用户规模达 5.15 亿人](https://t.me/zaihuapd/45961) ⭐️ 7.0/10

根据中国互联网络信息中心发布的报告，截至 2025 年 6 月，我国生成式人工智能用户规模达 5.15 亿人，半年内用户数实现翻番，普及率达 36.5%。 这一迅猛增长凸显了人工智能技术在我国国内市场的巨大规模和快速普及。它为理解更广泛的行业趋势以及人工智能在日常应用中的广泛整合提供了宝贵的官方数据。 报告显示，40 岁以下中青年用户占比达 74.6%，大专及以上高学历用户占比为 37.5%。利用生成式人工智能产品回答问题的用户最为广泛，占比达 80.9%。

telegram · zaihuapd · Dec 23, 14:34

**背景**: 生成式人工智能是指能够通过学习训练数据中的模式和结构，以回应提示来生成文字、图像或其他媒体的人工智能系统。近年来，以 ChatGPT 为代表的技术推动了全球的热潮，并在各个消费和工业领域得到了广泛应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/生成式人工智慧">生成式人工智慧 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#生成式AI`, `#市场报告`, `#用户规模`, `#人工智能发展`

---

<a id="item-14"></a>
## [7 万星开源项目 DSH-Go 因封号下线](https://x.com/cccch1mneyyyy/status/2135719558799556920) ⭐️ 7.0/10

开发者 Chimney 称，其 GitHub 账号遭到自动垃圾内容过滤系统的误封，且未收到任何邮件警告。这导致拥有 7 万星标的 DSH-Go 仓库下线，数万名用户在等待人工复核期间无法访问。 这一事件突显了高知名度开源项目依赖集中式代码托管平台所固有的风险。它强调了自动化审核系统如何在没有任何警告的情况下破坏开发者生态系统并切断对关键软件的访问。 受影响的项目 DSH-Go 允许 DeepSeek Harness 和 Claude Code 等人工智能智能体在移动设备上运行，并支持远程控制计算机。该开发者已提交恢复申请，并公开呼吁 GitHub 对该账号进行人工复核。

telegram · zaihuapd · Dec 24, 00:30

**背景**: GitHub 是全球最大的使用 Git 托管软件开发项目的平台，采用自动化系统来检测垃圾信息和违反政策的行为。DSH-Go 是一个连接到 DeepSeek Harness 等智能体运行时的知名开源工具，后者采用以插件为先的本地智能体架构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dshgo.org/">DeepSeek Harness Go ( DSH Go ): Android APK & Setup</a></li>
<li><a href="https://github.com/ccch1mneyyy/dsh-Go/releases">Releases · ccch1mneyyy/ dsh - Go · GitHub</a></li>

</ul>
</details>

**标签**: `#GitHub`, `#开源`, `#账号安全`, `#开发者生态`

---