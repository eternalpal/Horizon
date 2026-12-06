---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> From 30 items, 14 important content pieces were selected

---

1. [Anthropic 与 OpenAI 关于密码学的联合声明](#item-1) ⭐️ 10.0/10
2. [OpenAI 模型构造出四维怪球](#item-2) ⭐️ 10.0/10
3. [SGLang v1.0.0 版本正式发布](#item-3) ⭐️ 9.0/10
4. [Google 发布 Android 18 首个测试版](#item-4) ⭐️ 9.0/10
5. [台积电扩大美国投资并创下 Q2 纪录](#item-5) ⭐️ 9.0/10
6. [代理记忆的痛苦教训](#item-6) ⭐️ 8.0/10
7. [Datasette Agent AI 助手](#item-7) ⭐️ 8.0/10
8. [🤖 Anthropic 称 2026 年发布的多数 Claude 模型训练算力低于 10²⁶ FLOPs，建议加强监管门槛](#item-8) ⭐️ 8.0/10
9. [Google Antigravity 上线终端、Git 与插件功能](#item-9) ⭐️ 8.0/10
10. [黄仁勋透露特朗普曾要求英伟达芯片销售分成](#item-10) ⭐️ 8.0/10
11. [OpenAI 在上市前将重心转向营收](#item-11) ⭐️ 8.0/10
12. [英特尔酷睿处理器曝超线程缺陷](#item-12) ⭐️ 8.0/10
13. [劳伦斯·莱西格谈人工智能羞耻感](#item-13) ⭐️ 7.0/10
14. [基于 WebAssembly 的 Datasette Lite](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anthropic 与 OpenAI 关于密码学的联合声明](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 10.0/10

Anthropic 与 OpenAI 罕见地发表联合声明，宣布其未发布的 AI 模型发现了当前互联网密码体系底层的数学弱点。两家公司选择不公开具体的发现或方法，但已向美国政府进行了秘密通报。 这一发现引发了对全球网络安全的大规模担忧，因为如果加密技术的基本缺陷被对手利用，可能会威胁到全球的安全通信。这也凸显了前沿 AI 模型在自主发现深层科学与数学漏洞方面日益增强的能力。 此次发现的弱点与 Anthropic 近期关于格密码学的论文无关，目前普遍认为需要国家级的大量资源才能利用，而非即时的小白脚本攻击。两家公司均强烈支持加速全球向后量子密码学标准的迁移。

hackernews · aghuang · Dec 5, 17:22

**背景**: 互联网安全在很大程度上依赖于 RSA 和椭圆曲线密码学（ECC）等加密算法，这些算法基于复杂的数学难题，保护着从网页浏览到金融交易的一切信息。后量子密码学是指能够抵御量子计算机及新兴先进计算方法攻击的加密算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1110886171_122189055">突发！Anthropic 与 OpenAI 就密码学新进展发表联合声明</a></li>
<li><a href="https://finance.sina.com.cn/tech/roll/2026-12-06/doc-inkccuua7594709.shtml">刚刚，OpenAI、Anthropic罕见联手官宣：未发布的AI模型，发现互联网密...</a></li>

</ul>
</details>

**社区讨论**: 社区成员就保密理由展开了辩论，许多人认为隐瞒细节会阻碍防御者进行风险管理，而另一些人则推测这一突破可能涉及降低椭圆曲线的安全性。评论者还指出了限制访问以防止恶意使用与帮助更广泛生态系统做好准备所需的科学透明度之间的矛盾。

**标签**: `#Cryptography`, `#AI Safety`, `#OpenAI`, `#Anthropic`, `#Security`

---

<a id="item-2"></a>
## [OpenAI 模型构造出四维怪球](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 宣布其内部 AI 模型已构造出四维光滑庞加莱猜想的反例，即所谓的“四维怪球”。这些数学结构可以像橡皮泥一样连续变形为标准四维球面，但却无法实现兼容的光滑变换。 这一突破标志着人工智能在攻克纯数学前沿领域方面树立了重要的里程碑。如果得到学术界的最终证实，它将解决四维拓扑学中长期存在的百年悬案。 该研究利用通常用于研究结的数学工具来检测差异，并指出即使从这些反例中挖掉一小块，剩余部分依然无法顺滑地嵌进标准四维球面。OpenAI 于 12 月 4 日在 GitHub 上发布了一系列预印本论文详细阐述了这些发现。

telegram · zaihuapd · Dec 5, 05:50

**背景**: 庞加莱猜想最初于 1904 年提出，关乎一个空间是否能够连续变形为一个球面。尽管三维及更高维度的拓扑猜想在几十年前就已经被证明，但四维空间的光滑结构长期以来一直是低维拓扑学中最顽固、最复杂的问题之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/庞加莱猜想">庞加莱猜想 - 维基百科，自由的百科全书</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2112576279908200697">王炸！OpenAI官宣攻克四维庞加莱猜想，难度比肩黎曼猜想</a></li>
<li><a href="https://www.bilibili.com/video/BV1gDkYziEbV/">OpenAI称造出无穷多个四维怪球，推翻四维光滑庞加莱猜想：为啥偏偏是... OpenAI 称模型造出四维「怪球」，一篇预印本挑战拓扑学悬案 OpenAI 称构造出“四维怪球”，庞加莱猜想的四维光滑悬案或被破解 · 在... OpenAI 称构造出“四维怪球”，庞加莱猜想的四维光滑悬案或被破解OpenAI... Andrew111 on X: "OpenAI 称其 AI 构造出“四维怪球”，或破解百年拓扑... OpenAI 称构造出“四维怪球”，庞加莱猜想的四维光滑悬案或被破解 - 樱... 七维怪球（Exotic 7-Sphere）综合研究 - 知乎</a></li>

</ul>
</details>

**社区讨论**: 数学界正怀着兴奋与谨慎的心情仔细审阅这些预印本论文。审稿人和研究人员指出，尽管这种由人工智能驱动的方法史无前例，但这些复杂的证明在被正式接受之前仍需要经过严格的验证。

**标签**: `#OpenAI`, `#人工智能`, `#数学突破`, `#拓扑学`, `#科学研究`

---

<a id="item-3"></a>
## [SGLang v1.0.0 版本正式发布](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 9.0/10

SGLang v1.0.0 引入了重大的架构重构，包括全新的 Rust 服务栈、更严格的兼容性规则，以及显著的性能提升（例如在 GB300 上运行 DeepSeek-V4.1-Flash PD 时吞吐量提升高达 59%）。同时，该版本移除了弃用选项、改进了错误处理，并扩展了硬件与模型支持。 这一重大版本标志着大模型推理服务基础设施走向成熟，提供了更出色的性能、更整洁的接口以及稳健的企业级稳定性。其实验性 Rust 服务栈和分布式部署改进，直接契合了行业对高效、低延迟 AI 推理日益增长的需求。 该版本引入了 sgl-router 0.1.0 以取代旧版网关，将 FA3 和 FlashMLA 拆分为独立的 wheel 包，并可通过设置 SGLANG_RUST_SERVER=1 来启用实验性的 Rust 前端服务器。此外，不受支持的设置和无效请求现在会直接导致启动失败或返回 4xx 响应，而不再被静默忽略。

github · Fridge003 · Dec 4, 22:25

**背景**: SGLang 是一个开源框架，专为大语言模型和多模态模型的高吞吐量编程与推理服务而设计。大模型推理服务框架负责管理 GPU 内存、调度请求并优化词元生成，以确保生产环境下的性能和低延迟。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SGLang">SGLang - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/SGLang">SGLang</a></li>

</ul>
</details>

**标签**: `#SGLang`, `#LLM Serving`, `#Rust`, `#Performance`, `#AI Infrastructure`

---

<a id="item-4"></a>
## [Google 发布 Android 18 首个测试版](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 9.0/10

Google 发布了 Android 18 的首个测试版，为后台服务引入了按进程设置的内存软上限，并将无锁消息队列扩展到了所有应用。路线图显示，该系统计划于 2027 年 2 月达到平台稳定阶段，并在 2027 年第二季度发布正式版。 这一主流操作系统更新带来了关键的底层性能优化，并引入了大约每两周一次的更快测试版发布节奏。这些改进有助于移动开发者构建更高效的应用程序，并为其应用适配未来的 Android 标准做好准备。 该更新还在照片选择器中直接加入了相机入口，并计划在 2027 年 2 月的平台稳定阶段最终确定 SDK 和 NDK 接口。

telegram · zaihuapd · Dec 5, 04:32

**背景**: Android 是由 Google 开发的广泛使用的移动操作系统，为全球数十亿台设备提供动力。Google 定期推出新的主要版本，以引入先进的系统级功能、隐私保护和开发人员工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.android.com/">Android Mobile App Developer Tools - Android Developers</a></li>
<li><a href="https://developer.android.com/about">Android platform | Platform | Android Developers</a></li>

</ul>
</details>

**标签**: `#Android`, `#Google`, `#移动开发`, `#操作系统`

---

<a id="item-5"></a>
## [台积电扩大美国投资并创下 Q2 纪录](https://t.me/zaihuapd/45581) ⭐️ 9.0/10

台积电宣布再向美国亚利桑那州投资 1000 亿美元建厂，使在美总投资规模达到 2650 亿美元，同时公布二季度净利润同比飙升 77%至 7066 亿新台币。 这笔巨额资金注入凸显了 AI 热潮对半导体需求的深远影响，并标志着全球供应链的重大重组。此举使台积电能够更好地服务于美国本土的科技巨头，同时也顺应了地缘政治制造格局的转变。 台积电已将 2026 年的资本支出预测上调至 600 亿至 640 亿美元，并预计全年美元营收增长将略超 40%。该公司在亚利桑那州的项目进展迅速，包括多期工程的持续扩建。

telegram · zaihuapd · Dec 5, 07:53

**背景**: 台积电（台湾积体电路制造公司）是全球领先的专业半导体代工厂，为英伟达、苹果和 AMD 等主要无厂晶圆半导体公司制造芯片。该公司一直在美国亚利桑那州建设大型晶圆厂，以实现生产地理布局的多样化，并满足美国国内对先进处理器日益增长的需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rfi.fr/cn/国际/20261204-特朗普出席台积电亚利桑那州工厂五期动工仪式，黄仁勋最终或不会现身">rfi.fr/cn/国际/20261204...</a></li>
<li><a href="https://m.ithome.com/html/909141.htm">消息称 台 积 电 亚 利 桑 那 州 工 厂 3 纳米量产时间提前至 2027...</a></li>
<li><a href="https://m.elecfans.com/article/2379846.html">台 积 电 ：美国 亚 利 桑 那 州 第二座晶圆 厂 投产时间推迟至2027...</a></li>

</ul>
</details>

**标签**: `#台积电`, `#半导体`, `#财报`, `#AI`, `#全球供应链`

---

<a id="item-6"></a>
## [代理记忆的痛苦教训](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 8.0/10

文章探讨了 AI 代理记忆系统的局限性，引发了开发者社区对当前大模型记忆与上下文管理机制的深刻反思。 它指出了构建自主 AI 代理时的关键瓶颈，表明朴素的记忆结构往往会导致错误、上下文污染以及扩展性差等问题。 社区讨论表明，自动记忆注入可能会用数万字节的不必要数据塞满会话，导致开发者更倾向于手动、轻量级的上下文管理。

hackernews · tosh · Dec 6, 00:06

**背景**: AI 代理记忆架构通常通过将记忆划分为情景、语义和程序类型来模仿人类认知系统，以帮助大模型跨会话保留信息。然而，由于上下文窗口的限制、幻觉风险和工作记忆瓶颈，管理这些记忆系统依然充满挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/blog/ai-agent-memory-stateful-systems/">AI agent memory: types, architecture & implementation - Redis</a></li>
<li><a href="https://atlan.com/know/llm-context-window-limitations/">LLM Context Window Limitations in 2026 - atlan.com</a></li>

</ul>
</details>

**社区讨论**: 社区成员普遍认为，朴素的记忆系统会失败，因为它们缺乏合适的时间性和范围，导致代理错误地进行泛化。许多用户更倾向于彻底关闭自动记忆功能，转而使用全新的会话和有策略的上下文精简。

**标签**: `#AI Agents`, `#Memory Management`, `#LLM`, `#Software Engineering`

---

<a id="item-7"></a>
## [Datasette Agent AI 助手](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 8.0/10

Simon Willison 发布了 Datasette Agent 的视频演示，这是一个用于在 SQLite 数据库中分析和探索数据的 AI 助手。该预览还展示了与 Datasette Charts 的集成，包括添加注释以解释数据空白。 该工具弥合了自然语言与结构化数据之间的差距，使非专业人士能够更轻松地查询数据库并可视化洞察。它凸显了直接集成到数据工具生态系统中的大语言模型（LLM）日益增长的实用性。 用户可以通过使用 GitHub 登录 agent.datasette.io 来试用该工具，身份验证纯粹是为了防止滥用。该代理依赖于可靠的工具调用来编写和执行针对 SQLite 的 SQL 查询。

rss · Simon Willison · Dec 5, 23:57

**背景**: Datasette 是由 Simon Willison 创建的流行开源工具，用于探索和发布数据，尤其是 SQLite 数据库。Datasette Agent 在此基础上进行了扩展，允许大语言模型通过自动生成 SQL 和图表功能与数据库直接交互。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agent.datasette.io/">Datasette Agent : an AI assistant for Datasette to help explore and...</a></li>
<li><a href="https://simonwillison.net/2026/May/21/datasette-agent/">Datasette Agent | Simon Willison’s Weblog</a></li>

</ul>
</details>

**标签**: `#AI`, `#SQLite`, `#Datasette`, `#Data Analysis`, `#LLM`

---

<a id="item-8"></a>
## [🤖 Anthropic 称 2026 年发布的多数 Claude 模型训练算力低于 10²⁶ FLOPs，建议加强监管门槛](https://x.com/sam_mccandlish/status/2128885908955160845) ⭐️ 8.0/10

Anthropic 透露 2026 年多数 Claude 模型的训练算力将低于 10²⁶ FLOPs，并建议将 AI 监管门槛降至 10²⁵ FLOPs 以防止漏掉能力强大的模型。

telegram · zaihuapd · Dec 5, 05:22

**标签**: `#Anthropic`, `#AI监管`, `#大模型训练`, `#算力门槛`, `#Claude`

---

<a id="item-9"></a>
## [Google Antigravity 上线终端、Git 与插件功能](https://x.com/antigravity/status/2129018695574077667) ⭐️ 8.0/10

Google Antigravity 推出了重大更新，引入了内置终端、Git 集成、仓库级设置脚本以及 80 多个新插件。此次更新进一步缩小了本地与远程运行的 AI 智能体之间的操作体验差距。 这些增强功能显著提升了智能体开发平台的实用性和开发体验。通过融合版本控制和终端访问等核心开发工作流，它使开发者能够在“智能体优先”的时代更加高效地构建复杂应用。 此次更新还带来了自带凭证支持、浏览器使用功能、自定义技能上传、定时自动化以及 /swarm 命令。这些特性为在多样化开发环境中管理多步骤任务提供了精细的控制能力。

telegram · zaihuapd · Dec 5, 06:15

**背景**: Google Antigravity 是 Google 推出的智能体软件开发平台，允许 AI 智能体以不同程度的自主性来编写、运行和测试代码。它基于 Gemini 等模型构建，为开发者提供集成环境，以便利用先进的 AI 能力构建应用程序。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/">Google Antigravity</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity</a></li>

</ul>
</details>

**标签**: `#Google`, `#AI Agent`, `#开发者工具`, `#Git`

---

<a id="item-10"></a>
## [黄仁勋透露特朗普曾要求英伟达芯片销售分成](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 8.0/10

英伟达 CEO 黄仁勋在一次闭门国会听证会上透露，特朗普最初曾要求获得英伟达在华芯片销售额 50%的分成，经过讨价还价最终确定为 25%。众议院委员会随后公布的一份长达 253 页的听证记录披露了这些细节。 这一披露凸显了美国政府在针对地缘政治贸易时，对大型半导体企业进行的史无前例的直接财务干预。它强调了科技巨头与国家级政策执行之间复杂且利益攸关的关系。 黄仁勋表示，他在提出 15%的反报价后，最终同意了特朗普提出的 25%比例。他还指出，尽管特朗普政府没有向英伟达索要股份，但美国政府此前曾收购了英特尔 10%的股份。

telegram · zaihuapd · Dec 5, 07:04

**背景**: 在对华实施严格的出口管制和贸易紧张局势加剧的背景下，美国半导体公司与政府之间的关系日益紧密。政府对企业收入和股权的干预已成为现代产业政策中的一种新颖工具。

**标签**: `#英伟达`, `#半导体`, `#地缘政治`, `#特朗普`, `#芯片出口`

---

<a id="item-11"></a>
## [OpenAI 在上市前将重心转向营收](https://news.bloomberglaw.com/antitrust/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) ⭐️ 8.0/10

OpenAI 在为预计于 2027 年左右进行的 IPO 做准备时，已将战略重心从扩大用户规模转向优先创造营收。公司总裁格雷格·布罗克曼通过内部备忘录指示员工采用“时间折现收入”作为新的首要指标。 这一转变标志着这家头部 AI 公司的一个关键转折点，它从不惜一切代价追求增长的模式转向了财务纪律严明的商业模式。这为高成长性人工智能企业在公开上市前如何处理商业化和市场成熟度树立了重要的先例。 新采用的“时间折现收入”指标评估未来收益的现值，指导员工优先选择能带来短期财务回报的举措，而不是单纯的用户获取。员工被明确指示优先处理能够立即推动收入增长的任务，以巩固财务表现。

telegram · zaihuapd · Dec 5, 08:54

**背景**: 首次公开募股（IPO）的筹备通常要求科技公司从优先考虑用户获取和市场份额，转向展示强劲的盈利能力和可持续的收入来源。“时间折现收入”是一个与贴现现金流分析密切相关的财务概念，它在评估未来现金流入时考虑了资金的时间价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.huxiu.com/moment/1302747.html">内部备忘录：OpenAI计划在IPO前将时间折现收入取代用户数量作为核心指...</a></li>
<li><a href="https://tech.ifeng.com/c/8ybKTlHo8in">OpenAI筹备IPO：核心指标从用户数量转向收入，员工被要求优先考虑营收</a></li>

</ul>
</details>

**社区讨论**: 社区成员对内部备忘录作出反应，指出该公司实际上已将主要注意力从单纯的订阅用户数量上移开。观察人士认为，这是在公司上市前夕满足华尔街财务预期的一项务实举措。

**标签**: `#OpenAI`, `#IPO`, `#商业化`, `#人工智能`

---

<a id="item-12"></a>
## [英特尔酷睿处理器曝超线程缺陷](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 8.0/10

英特尔在处理器规格更新中确认，旗下多代酷睿处理器（包括第 12 代、第 13/14 代以及部分酷睿 Ultra 系列）存在超线程硬件缺陷。目前该问题被标记为“无修复方案”，仅能依靠主板固件进行一定程度的缓解。 这一硬件层面的缺陷波及全球数百万主流桌面与移动端系统，对处理器的性能和系统稳定性构成了潜在威胁。由于目前暂无直接的修复方案，受影响的用户可能不得不依赖可能导致效率降低的缓解措施。 该漏洞对应的勘误编号分别为 ADL095、RPL081 和 MTL085，在特定微架构条件下会导致同一物理核心上的一个逻辑线程延迟另一逻辑线程的指令执行。英特尔表示，未来或可通过主板固件更新提供某种形式的缓解。

telegram · zaihuapd · Dec 5, 11:23

**背景**: 超线程技术是一种让单个物理 CPU 核心模拟出多个逻辑处理器的技术，从而提高执行效率和多任务并行能力。现代 CPU 微架构高度依赖复杂的流水线调度和资源共享来最大化指令吞吐量，这有时也会带来复杂的硬件并发缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/661770188">超线程技术：历史、实现与优缺点 - 知乎</a></li>
<li><a href="https://www.corsair.com/ww/zh/explorer/gamer/gaming-pcs/what-is-hyper-threading/">什么是超线程技术？ | CORSAIR</a></li>

</ul>
</details>

**标签**: `#英特尔`, `#CPU漏洞`, `#硬件安全`, `#超线程`

---

<a id="item-13"></a>
## [劳伦斯·莱西格谈人工智能羞耻感](https://simonwillison.net/2026/Dec/5/lawrence-lessig/) ⭐️ 7.0/10

西蒙·威利森引用了法学学者劳伦斯·莱西格的观点，批评了双重标准：社会一方面羞耻普通人使用人工智能，另一方面却对权势阶层使用人类代笔和幕僚视而不见。莱西格认为，如果社会要对无权势者依赖人工智能的援助进行污名化，那么也应当对依赖演讲撰稿人的权势阶层采取同样的标准。 这场讨论直面了在日常生活中采用生成式人工智能工具所带来的更广泛文化与伦理影响。通过质疑为什么普通用户使用机器辅助会受到惩罚，而精英阶层使用人类辅助却被视作理所当然，它对社会等级制度发出了挑战。 该评论具体将普通个人使用现代人工智能写作工具的行为，与权势人物利用行政人员、演讲撰稿人和研究人员来起草公开讲话的行为进行了类比。它呼吁在关于书面和口头作品署名的文化批评中保持一致性。

rss · Simon Willison · Dec 5, 06:14

**背景**: 劳伦斯·莱西格是一位美国法学学者、政治活动家以及哈佛法学院教授，因创立知识共享组织（Creative Commons）以及倡导版权和技术改革而广为人知。随着越来越多的人将生成式人工智能工具用于日常写作任务，这些工具引发了公众关于真实性、署名权和社会污名化的激烈辩论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lawrence_Lessig">Lawrence Lessig</a></li>
<li><a href="https://lessig.org/">Lawrence Lessig</a></li>

</ul>
</details>

**标签**: `#AI Ethics`, `#Social Commentary`, `#Artificial Intelligence`, `#Culture`

---

<a id="item-14"></a>
## [基于 WebAssembly 的 Datasette Lite](https://simonwillison.net/2026/Dec/4/datasette-lite/) ⭐️ 7.0/10

Simon Willison 推出了 Datasette Lite，这是一个利用 WebAssembly 和 Pyodide 技术在浏览器中直接运行服务端 Datasette Python Web 应用的工具。该发布包含视频演示以及在互动地图上可视化 2019 年松鼠普查数据等示例。 这一进展使得无需专用的 Python Web 应用服务器，就能通过静态托管即时探索和共享 SQLite 数据集。它显著降低了数据记者和开发人员发布交互式数据探索的门槛。 Datasette Lite 利用 Pyodide 将 Python 编译并在客户端环境中直接运行，支持诸如 datasette-maplibre 等各种插件。完整的配置选项和说明记录在该项目的 GitHub 仓库中。

rss · Simon Willison · Dec 4, 23:34

**背景**: WebAssembly 是一种二进制指令格式，允许使用 C、C++ 和 Python 等语言编写的代码以接近原生的速度在网页上运行。Pyodide 是一个通过将 CPython 解释器编译为 WebAssembly 从而把 Python 运行时引入浏览器的项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette-lite">GitHub - simonw/datasette-lite: Datasette running in your ...</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/datasette: An open source multi-tool for ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Python`, `#Datasette`, `#Pyodide`, `#Browser`

---