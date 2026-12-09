---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> From 34 items, 18 important content pieces were selected

---

1. [vLLM v0.35.0 版本发布](#item-1) ⭐️ 9.0/10
2. [Nano Banana 3](#item-2) ⭐️ 9.0/10
3. [Anneal – Formal verification for Rust programs in Lean 4](#item-3) ⭐️ 8.0/10
4. [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](#item-4) ⭐️ 8.0/10
5. [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](#item-5) ⭐️ 8.0/10
6. [Vega](#item-6) ⭐️ 8.0/10
7. [OpenRouter 发布 2026 年人工智能现状报告](#item-7) ⭐️ 8.0/10
8. [Earshot：端侧语音转文本技术](#item-8) ⭐️ 8.0/10
9. [中国暂停关键矿产出口管制](#item-9) ⭐️ 8.0/10
10. [华为云上线开源盘古模型 openPangu-2.1-Pro](#item-10) ⭐️ 8.0/10
11. [网传安卓虚拟定位工具 Fake Location 暗藏远程执行命令](#item-11) ⭐️ 8.0/10
12. [Datasette 1.0a48 版本发布](#item-12) ⭐️ 7.0/10
13. [dbshare.town：将 SQLite 发布到 Bluesky PDS](#item-13) ⭐️ 7.0/10
14. [Anthropic 更新密码分析使用政策](#item-14) ⭐️ 7.0/10
15. [Simon Willison 的 LLM CLI 工具更新](#item-15) ⭐️ 7.0/10
16. [基于 Cohere Transcribe 2 的网页端应用](#item-16) ⭐️ 7.0/10
17. [Durov 警告 iOS 用户防范主动攻击](#item-17) ⭐️ 7.0/10
18. [工信部就电动汽车碰撞后电池安全标准征求意见](#item-18) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [vLLM v0.35.0 版本发布](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 9.0/10

vLLM 发布了 v0.35.0 版本，引入了对 Kimi K3.1 Pro、DeepSeek-V4.1 等多款新模型的高性能支持，并大幅提升了 NVIDIA 和 AMD 硬件的推理性能。该版本凝聚了 571 位贡献者的 1700 多个提交，并将默认运行时环境升级至 Python 3.14 与 CUDA 13.2。 这一版本显著提升了大模型在多种硬件加速器上的服务吞吐量并扩展了兼容性，为企业部署前沿大语言模型与多模态模型降低了推理延迟和基础设施成本。 该更新带来了针对性的解码优化、面向 MXFP4 的 MegaMoE 支持，以及诸如 DSpine 等全新的投机解码框架。同时，它默认将 Docker 镜像迁移至 Python 3.14，并为 AMD 平台集成了 ROCm 10.1。

github · khluu · Dec 8, 11:07

**背景**: vLLM 是一个基于 PagedAttention 等技术构建的开源高吞吐量、内存高效的大模型推理服务引擎。它已成为机器学习生态系统中高效部署生成式 AI 核心基础设施的重要组成部分。

**标签**: `#vLLM`, `#LLM`, `#AI Infrastructure`, `#Machine Learning`, `#Open Source`

---

<a id="item-2"></a>
## [Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 9.0/10

Google 推出了 Nano Banana 3 模型，在图像生成的逻辑连贯性和复杂场景处理上展现出显著的技术提升。

hackernews · ollin · Dec 8, 17:03

**标签**: `#AI`, `#Machine Learning`, `#Image Generation`, `#Google`, `#Gemini`

---

<a id="item-3"></a>
## [Anneal – Formal verification for Rust programs in Lean 4](https://github.com/google/anneal) ⭐️ 8.0/10

Google 推出了 Anneal，这是一个使用 Lean 4 对 Rust 程序进行形式化验证的开源项目。

hackernews · droidjj · Dec 9, 03:30

**标签**: `#Rust`, `#Lean 4`, `#Formal Verification`, `#Google`, `#Software Engineering`

---

<a id="item-4"></a>
## [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 8.0/10

文章探讨了 Donald Knuth 关于人工智能时代人类编程未来及智力价值的讲座，引发了社区对人类角色转变的深入讨论。

hackernews · encyclopedism · Dec 8, 14:48

**标签**: `#Artificial Intelligence`, `#Computer Science`, `#Philosophy`, `#Donald Knuth`

---

<a id="item-5"></a>
## [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 8.0/10

文章指出限制 LLM 在密码学研究中的应用既不可行且有害，社区评论则围绕 AI 辅助密码分析、安全合规及开源模型的普及展开了深入辩论。

hackernews · tptacek · Dec 8, 19:57

**标签**: `#Cryptography`, `#LLM`, `#AI Safety`, `#Security`, `#Policy`

---

<a id="item-6"></a>
## [Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 8.0/10

Niantic 发布的 Vega 实现了令人瞩目的城市级无缝 3D 重建技术，引发了关于空间计算和 AI 应用的讨论。

hackernews · lnivlac · Dec 8, 19:19

**标签**: `#3D Reconstruction`, `#Spatial Computing`, `#Computer Vision`, `#AI`, `#Robotics`

---

<a id="item-7"></a>
## [OpenRouter 发布 2026 年人工智能现状报告](https://openrouter.ai/state-of-ai/2026) ⭐️ 8.0/10

OpenRouter 发布了 2026 年人工智能现状报告，重点介绍了企业代币使用量的显著增长、整体成本的下降以及模型切换速度的加快。 该报告为企业人工智能支出和模型偏好的转变提供了宝贵的宏观视角，不过社区成员指出，OpenRouter 仅代表更广阔全球市场的一个特定观察窗口。 数据显示，尽管有 57% 的企业在 11 月使用的代币比 6 月多，但由于单价下降，近三分之一企业的支出反而有所下降。

hackernews · vinhnx · Dec 8, 17:00

**背景**: OpenRouter 是一个人工智能路由服务和统一 API 平台，允许开发人员访问并切换各种大语言模型与推理提供商。它聚合了各大基础模型的大量流量，帮助分析师追踪更广泛的人工智能行业趋势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenRouter">OpenRouter</a></li>
<li><a href="https://openrouter.ai/">OpenRouter</a></li>

</ul>
</details>

**社区讨论**: 评论者讨论了数据的局限性，指出 OpenRouter 的流量仅占全球总代币量的一小部分，全球流量仍以 OpenAI 和 Anthropic 的直接使用为主。其他人则探讨了默认设置下缓存中断等隐藏成本，并对前沿模型权重至今未泄露感到惊讶。

**标签**: `#Artificial Intelligence`, `#Market Trends`, `#OpenRouter`, `#Enterprise AI`

---

<a id="item-8"></a>
## [Earshot：端侧语音转文本技术](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 8.0/10

罗伯特·威特姆斯（Robert Wittams）成功将 Cohere Transcribe 2 Nano 模型移植到 ONNX 并量化为 4 位，将其体积缩减至约 290MB。这一突破使得直接在网页浏览器（包括 iPhone 上的移动端 Safari）中进行实时语音转文本成为可能。 通过压缩大型 AI 模型使其能够通过 WebAssembly 在客户端设备上高效运行，该进展增强了用户隐私并消除了对云端 API 的依赖。这标志着端侧 AI 的重大飞跃，使高级语音识别能够在低功耗硬件和移动环境中运行。 原始模型体积约为 933MB，对于顺畅的 WebAssembly 执行而言过于庞大，但 4 位的 ONNX 量化成功将其降至约 290MB。该功能的演示目前已托管在 Hugging Face Spaces 上供公众测试。

rss · Simon Willison · Dec 8, 22:38

**背景**: Cohere Transcribe 2 Nano 是一个专为多种语言设计且具有较低词错率的开源权重语音识别模型。ONNX 为机器学习互操作性提供了开放标准，而 WebAssembly 则使编译后的代码能够在现代网页浏览器中实现高性能运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano">CohereLabs/ cohere -transcribe- 2 .0- nano · Hugging Face</a></li>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open-Weight Speech Recognition | Cohere</a></li>

</ul>
</details>

**标签**: `#Speech to Text`, `#ONNX`, `#WebAssembly`, `#Edge AI`, `#Browser`

---

<a id="item-9"></a>
## [中国暂停关键矿产出口管制](https://t.me/zaihuapd/45644) ⭐️ 8.0/10

中国商务部宣布自即日起暂停实施对镓、锗、锑及石墨等关键矿产的出口管制措施，暂停期限至 2026 年 11 月 27 日。 这一政策调整显着缓解了全球半导体和电池产业的供应链压力，同时保持了对美国军事用户出口的严格禁令。 尽管暂停了常规出口管制，但针对美国军事用户或军事用途的两用物项禁令仍然严格执行。

telegram · zaihuapd · Dec 8, 13:42

**背景**: 镓、锗、锑和石墨等关键矿产是制造半导体、电动汽车电池和高科技电子元器件不可或缺的原材料。此前，中国对这些两用物项实施出口管制是为了维护国家安全和规范敏感技术的国际贸易。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/JIKTQ2M9051481US.html">163.com/dy/article/JIKTQ2M9051481US.html</a></li>
<li><a href="https://www.zaobao.com.sg/realtime/china/story20251109-7790874">中国商务部：暂停 镓 锗 锑 石 墨 等关键矿产 管 制 措施 | 联合早报</a></li>

</ul>
</details>

**标签**: `#供应链`, `#半导体`, `#地缘政治`, `#关键矿产`

---

<a id="item-10"></a>
## [华为云上线开源盘古模型 openPangu-2.1-Pro](https://t.me/zaihuapd/45656) ⭐️ 8.0/10

华为云 MaaS 平台正式上线开源盘古模型 openPangu-2.1-Pro，重点升级 Agent 开发、AI 编码和推理优化能力。该模型已接入 CodeArts、OfficeAce 等产品，推理输入价格为 0.8 元/百万 tokens，输出为 3.2 元/百万 tokens。 此次发布为国内 AI 生态发展提供了关键的技术支撑，重点适配了鸿蒙 ArkTS 开发与昇腾算子生成。它帮助企业加速 AI 商业化落地，并构建稳健的智能 Agent 系统。 该模型基于 10 万余条专项数据优化了 Skills 触发与工具调用能力。同时，它对昇腾硬件及原生训练和推理技术提供了强有力的适配支持。

telegram · zaihuapd · Dec 9, 05:08

**背景**: 华为开源盘古是华为旗下的大模型系列，旨在为智能 Agent 构建底层基座。华为云 ModelArts Studio（MaaS）平台提供“模型即服务”解决方案，集成了主流开源模型以支持各类企业应用场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260630A07J0700">华为开源 盘 古 openPangu -2.0-Flash今日开源上线，920...</a></li>
<li><a href="https://blog.csdn.net/qq_14845119/article/details/149387725">MAAS 平 台 -CSDN博客</a></li>

</ul>
</details>

**标签**: `#华为云`, `#盘古模型`, `#大模型`, `#开源`, `#AI编码`

---

<a id="item-11"></a>
## [网传安卓虚拟定位工具 Fake Location 暗藏远程执行命令](https://github.com/tyldx/fakelocation-rce-disclosure) ⭐️ 8.0/10

对安卓虚拟定位工具 Fake Location（1.5.2 版）的一项独立逆向分析发现，其内置了可在无提示下执行远程 shell 命令的隐藏代码。该应用还能够动态下载并在运行时加载来自远程服务器且未经数字签名的代码。 由于许多用户为了启用其核心功能而授予该应用永久的 Root 权限，被攻陷的后端可能会让攻击者完全接管受影响的安卓设备。这凸显了将高级系统权限授予实用工具应用所带来的重大安全和隐私风险。 该机制在 Google Play 版和官网版中均被发现，不过研究人员目前尚未观察到实际下发恶意指令的记录。强烈建议受影响的用户立即撤销该应用的 Root 授权并将其卸载。

telegram · zaihuapd · Dec 9, 09:03

**背景**: Android Root 获得过程是指获取对安卓设备子系统的特权管理员控制权，类似于 Linux 上的超级用户访问权限。远程代码执行（RCE）是指一种安全漏洞，它允许攻击者在受害者的机器或设备上远程执行任意代码，通常会导致系统被完全妥协。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Android_root">Android root</a></li>
<li><a href="https://treasure-house.randark.site/docs/Penetration/RCE/">RCE 远 程 代 码 执 行 | Randark_JMT - 陈橘墨</a></li>

</ul>
</details>

**社区讨论**: 社区成员对这一事件表示了深深的担忧，并强调用户即使在使用热门工具时，也应始终对哪些应用程序被授予 Root 权限保持警惕。

**标签**: `#Android`, `#信息安全`, `#漏洞披露`, `#Reverse Engineering`, `#Root`

---

<a id="item-12"></a>
## [Datasette 1.0a48 版本发布](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 7.0/10

Datasette 1.0a48 已正式发布，带来了带有自动完成功能的全新表格过滤表单、改进的受限 API 令牌用户界面，以及直接通过 Web UI 创建受信任存储查询的功能。 这些更新提升了数据探索的效率和 API 安全管理，使开发人员和分析人员能够更轻松地构建安全的数据驱动工作流。 其他功能包括用于 CSV、TSV 和 JSON 文件的拖放式文件导入，以及可配置的 CORS 域名列表以改进集成。

rss · Simon Willison · Dec 9, 05:52

**背景**: Datasette 是由 Simon Willison 创建的一个开源 Python 工具，用于探索和发布数据，能将 SQLite 数据库转换为交互式 Web 应用程序。1.0 alpha 系列代表了一次重大的架构演进，引入了强大的数据修改 API 和细粒度的权限控制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Python`, `#Database`, `#Open Source`, `#Web Development`

---

<a id="item-13"></a>
## [dbshare.town：将 SQLite 发布到 Bluesky PDS](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

Alex Garcia 推出了 dbshare.town，这是一个新平台，允许用户直接在 Bluesky 的 AT Protocol 个人数据服务器（PDS）上发布和共享 SQLite 数据集。该平台利用新引入的 AT Protocol 空间机制，同时支持公开数据集和私有数据库。 该项目展示了诸如 AT Protocol 等去中心化社交协议在传统微博之外的多功能性。通过利用个人服务器上的稳定内容哈希和开放的 CORS 头，它为诸如 SQLite 等分析型文件格式开辟了去中心化且由用户完全拥有的数据存储方式。 存储在 dbshare.town 上的数据库可以通过包含内容标识符（CID）和去中心化标识符（DID）的稳定 PDS blob 检索 URL，直接在 Datasette Lite 等工具中轻松打开。私有数据库则通过于 2026 年 12 月进入公开测试的空间（Spaces）机制进行保护。

rss · Simon Willison · Dec 9, 04:01

**背景**: AT Protocol 是一个开放的联合协议，作为 Bluesky 社交网络的基础，允许用户将数据托管在个人数据服务器（PDS）上。诸如空间（Spaces）等近期扩展引入了受权限控制的数据功能，允许将记录置于访问控制之下，而不是公开广播。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://deepwiki.com/bluesky-social/atproto/4-personal-data-server-(pds)">Personal Data Server ( PDS ) | bluesky-social/atproto | DeepWiki</a></li>

</ul>
</details>

**标签**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#Data Sharing`, `#Distributed Systems`

---

<a id="item-14"></a>
## [Anthropic 更新密码分析使用政策](https://simonwillison.net/2026/Dec/8/anthropic/) ⭐️ 7.0/10

Anthropic 更新了其使用政策，禁止用户利用 Claude 开发新颖或改进的方法来破解广泛使用的密码学。该限制还禁止使用该模型来解决保障这些密码系统安全的底层数学问题。 这一政策变化代表了人工智能安全治理的重要转变，旨在防止先进语言模型在网络攻击和安全漏洞中被潜在滥用。随着人工智能能力的增强，领先实验室正在主动限制可能对全球数字基础设施构成严重风险的研究应用。 更新后的准则专门针对密码分析，这涉及在不知道密钥的情况下分析密码系统以破坏其安全性。这包括试图解决现代加密技术所依赖的复杂纯数学问题，例如大整数分解。

rss · Simon Willison · Dec 8, 19:17

**背景**: 密码分析是对用于击败密码系统并获取加密信息的数学技术的研究。破解现代密码系统的方法通常需要解决构成数字安全基础的极其困难的数学问题。具有高级推理能力的人工智能模型可能会加速这些研究工作，从而引起人工智能开发人员的安全担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cryptanalysis">Cryptanalysis</a></li>
<li><a href="https://claude.com/changelog/cyber-safeguards-cryptanalysis">Updates to our Usage Policy and cyber... | Claude by Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI Safety`, `#Cryptography`, `#AI Ethics`, `#Policy`

---

<a id="item-15"></a>
## [Simon Willison 的 LLM CLI 工具更新](https://simonwillison.net/2026/Dec/7/llm/) ⭐️ 7.0/10

Simon Willison 展示了他的 LLM CLI 工具的重要更新，新增了以灰色文本显示的推理 token 支持，以及直接查询任何兼容 OpenAI 的 API 端点的新命令。此外，他还演示了 datasette-llm 中可用模型的新管理界面。 这些更新允许开发者无需进行复杂配置即可无缝交互推理型模型以及本地自定义的兼容 OpenAI 端点，从而提升了开发效率。这与当前支持从开发者工作站直接对接高级、自托管及专用语言模型的行业整体趋势相契合。 LLM 工具可以在标准错误上显示推理 token 并将其记录，用户还可以利用 uvx 等工具在无需预先安装的情况下针对本地服务器（如 llama-server）运行命令。全新的 datasette-llm 界面还为特定任务提供更好的可用模型管理。

rss · Simon Willison · Dec 7, 23:57

**背景**: LLM 是由 Simon Willison 创建的一个开源命令行实用工具和 Python 库，用于与大语言模型进行交互。Datasette 是该作者开发的另一个知名的开源多功能工具，用于探索和发布数据，并与 LLM 实用工具紧密集成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://llm.datasette.io/">LLM : A CLI utility and Python library for interacting with Large...</a></li>

</ul>
</details>

**标签**: `#CLI`, `#LLM`, `#Datasette`, `#OpenAI`, `#Developer Tools`

---

<a id="item-16"></a>
## [基于 Cohere Transcribe 2 的网页端应用](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Simon Willison 利用 Claude Opus 5.5 构建了一款开源 Web 应用，使用 Cohere 新发布的、采用 Apache 2.0 许可证的 Transcribe 2 和 Transcribe 2 Nano 模型来实现实时语音转写。该应用支持上传音频、麦克风录音，并提供实时转写模式，能够处理长达 20 秒上限的音频片段。 该项目展示了开发人员如何利用 AI 编码助手和现代开源语音识别模型，快速原型开发出强大的本地工具。通过巧妙的分块处理实现实时转写，凸显了为缺乏原生流式传输能力的模型寻找实用变通方案的可能性。 完整版模型大小为 4.32GB，而 Nano 变体仅为 933MB，两者在 Hugging Face OpenASR 排行榜上均取得了优异的成绩。此外，Nano 的量化版本随后被移植到了 WebAssembly 中，从而支持直接在浏览器中进行实时转写。

rss · Simon Willison · Dec 7, 21:46

**背景**: Cohere Transcribe 2 是一系列开源权重的语音转文字模型，旨在提供高精度的多语言转录能力。开源权重模型赋予了开发人员在本地或自有基础设施上自由下载、运行和微调该技术的权力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open-Weight Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>
<li><a href="https://huggingface.co/spaces/hf-audio/open_asr_leaderboard">Open ASR Leaderboard - a Hugging Face Space by hf-audio</a></li>

</ul>
</details>

**标签**: `#Speech-to-Text`, `#Cohere`, `#AI`, `#Web App`, `#Open Source`

---

<a id="item-17"></a>
## [Durov 警告 iOS 用户防范主动攻击](https://t.me/zaihuapd/45657) ⭐️ 7.0/10

Telegram 创始人 Pavel Durov 在其频道公开警告称，iPhone 用户正面临大规模攻击。他敦促所有人立即将 iOS 更新到最新版本，以防止严重的数据风险。 这一警告凸显了可能在无需用户交互的情况下损害用户隐私和设备完整的关键移动安全漏洞。它对许多推迟系统更新的移动用户产生了影响，提醒技术社区及时打补丁的重要性。 根据警告，使用较旧 iOS 版本的人仅浏览网站就可能面临被利用的风险。Durov 表示计划将此安全提醒推送给所有仍在使用过时 iOS 软件的 Telegram 用户。

telegram · zaihuapd · Dec 9, 05:46

**背景**: 零点击漏洞利用是一种复杂的网络攻击，无需用户采取任何操作（如点击链接或下载文件）即可攻陷设备。科技公司经常发布 iOS 安全更新来修补这些漏洞，因此及时进行系统更新对于防御至关重要。

**标签**: `#iOS`, `#网络安全`, `#Telegram`, `#漏洞预警`

---

<a id="item-18"></a>
## [工信部就电动汽车碰撞后电池安全标准征求意见](https://weibo.com/1642634100/Rv8LZ9qQC) ⭐️ 7.0/10

中国工业和信息化部就《电动汽车碰撞后安全要求》强制性国家标准公开征求意见，拟将碰撞后电池不爆炸起火的考核时间从 30 分钟延长至 60 分钟。 这一更严格的标准显著提升了电动汽车乘员的安全冗余，为事故发生后的紧急救援和疏散争取了更多时间。它将倒逼车企进一步提升电池热管理和结构防护能力，从而提高整个新能源汽车行业的准入门槛。 除了将电池起火和电解液泄漏的考核时间延长至 60 分钟外，征求意见稿还新增了高压电弧防护要求。该标准建议于 2028 年 1 月 1 日实施，已获批车型将享有一年左右的缓冲期。

telegram · zaihuapd · Dec 9, 06:35

**背景**: 电动汽车安全标准规定了电池和高压系统在极端受压（如碰撞）情况下的性能表现，以防止热失控和电气危险。将这些指导方针从推荐性升级为强制性国家标准，能够确保更高的合规性并为市场上所有消费者提供统一的保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/038/890.htm">ithome.com/1/038/890.htm</a></li>

</ul>
</details>

**标签**: `#电动汽车`, `#电池安全`, `#工信部`, `#国家标准`, `#新能源汽车`

---