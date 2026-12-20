---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> From 34 items, 14 important content pieces were selected

---

1. [OpenAI 证明 BSD 秩猜想](#item-1) ⭐️ 10.0/10
2. [Opus 5.5 拒绝处理生物学代码](#item-2) ⭐️ 9.0/10
3. [OpenAI 模型 28 小时从零写出芯片内核](#item-3) ⭐️ 9.0/10
4. [当盲人编写代码时，代码是什么样子的](#item-4) ⭐️ 8.0/10
5. [复旦大学团队研制可吞服“面条电池”](#item-5) ⭐️ 8.0/10
6. [🤖 OpenAI 合并 ChatGPT 的 Chat 和 Work，用户可在同一对话中提问、建站  OpenAI 将 ChatGPT 的 Chat 和 Work](#item-6) ⭐️ 8.0/10
7. [中国国安部披露攻击者利用 Optimizely 漏洞，向 BBC、汇丰银行等 178 个机构官网注入恶意代码](#item-7) ⭐️ 8.0/10
8. [Don't pay Claude API rates](#item-8) ⭐️ 7.0/10
9. [City Wikis could make the internet kinda fun again](#item-9) ⭐️ 7.0/10
10. [Woman experienced 'hibernation-like' state in winter for more than 30 years](#item-10) ⭐️ 7.0/10
11. [datasette.io 是如何构建的](#item-11) ⭐️ 7.0/10
12. [人工智能领域的代码与文本鸿沟](#item-12) ⭐️ 7.0/10
13. [将开放数据导入 Datasette](#item-13) ⭐️ 7.0/10
14. [引用 Hang Xu 关于 AI 设计转变的观点](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 证明 BSD 秩猜想](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 10.0/10

OpenAI 发布了一篇论文，证明了有理数域上所有椭圆曲线的贝赫和斯维讷通-戴尔（BSD）秩猜想等式，并通过 Lean 完成了形式化验证。 这一成就是数学史上的一个重大里程碑，成功利用人工智能和交互式定理证明器攻克了千禧年数学难题。它标志着解决和验证复杂数学猜想范式的深刻转变。 该证明确立了对于有理数域上的任意椭圆曲线，其代数秩等于其 L 函数在 s=1 处消失的阶数。其他相关成果还包括阿贝尔簇的 Tate-Shafarevich 群有限性以及椭圆曲线 L 函数的黎曼猜想。

telegram · zaihuapd · Dec 20, 01:54

**背景**: 贝赫和斯维讷通-戴尔猜想是数论中最著名的未解问题之一，它将椭圆曲线的代数性质与其解析行为联系起来。Lean 是一个广受欢迎的开源交互式定理证明器和编程语言，用于以严密的逻辑对数学证明进行机器验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Mathematics`, `#Theorem Proving`, `#OpenAI`, `#Lean`

---

<a id="item-2"></a>
## [Opus 5.5 拒绝处理生物学代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 9.0/10

一名生物医学博士后在 Hacker News 上发帖称，Anthropic 的 Claude Opus 5.5 模型开始拒绝处理用于血细胞分析的常规机器学习代码，错误地触发了生物安全护栏。 这一事件突显了研究人员对阻碍合法科学工作的过于激进的 AI 安全限制的强烈不满。它还引发了关于 AI 提供商是否在通过引导用户使用昂贵的企业级服务来绕过这些限制的讨论。 该用户指出，他们对健康捐赠者稳态数据的分析屡次被带有“[bio]”安全标志的代码阻止，而 Fable 5.2 等其他模型则继续正常工作。

hackernews · f6v · Dec 19, 18:29

**背景**: 人工智能安全护栏是内置的限制措施，旨在防止人工智能系统被滥用以生成有害内容或助长生物武器制造等危险活动。在生命科学和网络安全等专业领域，这些生硬的过滤器经常产生误报，从而干扰合法的学术和专业研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aibs.org/assets/collections/news/2026_council_meeting-report.pdf">OPPORTUNITIES AND GUARDRAILS FOR INTEGRATING AI IN BIOLOGY</a></li>
<li><a href="https://www.nti.org/wp-content/uploads/2024/11/NTIBio_Paper_Developing-Guardrails-for-AI-Biodesign-Tools_FINAL.pdf">Developing Guardrails for AI Biodesign Tools</a></li>
<li><a href="https://www.ibm.com/think/topics/ai-guardrails">What are AI guardrails? - IBM</a></li>

</ul>
</details>

**社区讨论**: 社区评论者讨论了公司是否将先进的技术能力锁定在企业合同背后。许多人对标准的科学和安全任务经常被阻止表示沮丧，并呼吁对 AI 系统进行更类似公用事业的监管。

**标签**: `#AI Safety`, `#Anthropic`, `#Biomedical Research`, `#AI Regulation`, `#Developer Experience`

---

<a id="item-3"></a>
## [OpenAI 模型 28 小时从零写出芯片内核](https://openai.com/index/faster-inference-with-etched/) ⭐️ 9.0/10

OpenAI 模型通过阅读硬件架构文档，在短短 28 小时内为 Etched 芯片从零编写并优化了新的硅片内核，性能达到了峰值性能的 97%。这一成果还显著提升了 DeepSeek-V3.1 和 Kimi 等多种模型在解码和预填充阶段的吞吐量。 这一突破展示了人工智能在自动化底层系统软件开发和硬件优化方面的巨大潜力，大幅减少了将软件适配到新硬件所需的工程工时。它标志着人工智能与专用硅芯片架构设计相结合迈出了重要的一步。 该模型为此前从未见过的 Etched 架构编写了 Kimi-K3 Gated MLA 内核，并在 28 小时内将其优化到了 roofline 模型极限的 97%。此外，它还将 DeepSeek-V3.1 671B 在不同并发下的解码性能最高提升了 116%，并将单芯片预填充吞吐量提高了 14.2%。

telegram · zaihuapd · Dec 19, 04:18

**背景**: Etched 开发了专门针对 Transformer 架构打造的 ASIC AI 推理加速芯片。Roofline 模型则是一种直观的视觉性能评估工具，用于根据内存带宽和算术强度来评估计算内核的性能上限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI芯片`, `#内核开发`, `#硬件优化`, `#大模型应用`

---

<a id="item-4"></a>
## [当盲人编写代码时，代码是什么样子的](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 8.0/10

一篇深入的文章探讨了盲人开发者如何通过屏幕阅读器和音频反馈来阅读和编写代码，引发了编程社区的广泛讨论。 理解开发者的无障碍需求突显了工程师与技术交互的多样性，并推动了整个软件行业更具包容性的工具设计。 盲人程序员通常依赖 NVDA 或 JAWS 等专用的屏幕阅读器，结合文本编辑器和命令行界面，来高效地浏览复杂的代码库。

hackernews · mwcampbell · Dec 19, 14:10

**背景**: 屏幕阅读器是将数字文本转换为合成语音或盲文输出的软件应用程序，使视障用户能够操作计算机。在编程中，这些工具必须准确解析语法、缩进和符号，与标准的网页浏览相比，带来了独特的听觉挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.chrome.com/docs/modern-web-guidance/guides/accessibility/accessibility?hl=zh-cn">无 障 碍 编 码指南 | Modern Web Guidance | Chrome for Developers</a></li>

</ul>
</details>

**社区讨论**: 社区成员分享了与盲人工程师共事的鼓舞人心的个人经历，并讨论了他们偏好的工具（如命令行和定制的屏幕阅读器快捷键）。一些参与者还指出了经验丰富的盲人开发者所使用的高语速和空间压缩语音。

**标签**: `#Accessibility`, `#Screen Readers`, `#Programming`, `#Developer Experience`

---

<a id="item-5"></a>
## [复旦大学团队研制可吞服“面条电池”](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 8.0/10

复旦大学的研究人员成功研制出以胃液作电解质的可吞服“B-noodle”面条电池，为植入式设备供电。单条长 5 厘米的电池可储能 11 毫瓦时，为体内提供安全的能源。 这一突破为临时植入式医疗设备提供了一种有前景且安全的电源解决方案，可能免去通过二次手术更换电池的需要。这代表了生物医学工程和可吞服电子学领域的一个重要进步。 这条 5 厘米的面条电池可储能 11 毫瓦时（约为起搏器每日所需电量的 18 倍），但受胃肠蠕动和消化液影响目前只能工作 24 小时。在啮齿动物和猪身上的动物实验未显示不良反应，但距离人体应用尚远，因为锌的用量接近人体安全摄入上限，且测试仅持续 30 天，而医疗植入物通常需要使用数年至数十年。

telegram · zaihuapd · Dec 19, 11:44

**背景**: 起搏器和神经刺激器等植入式医疗设备传统上依赖于坚硬且不可降解的锂离子电池，当电量耗尽时需要通过手术取出或更换。开发生物相容且可食用的能源旨在使临时的生物医学监测和治疗变得更加安全且创伤更小。

**标签**: `#生物医学工程`, `#电池技术`, `#植入式设备`, `#可穿戴设备`, `#复旦大学`

---

<a id="item-6"></a>
## [🤖 OpenAI 合并 ChatGPT 的 Chat 和 Work，用户可在同一对话中提问、建站  OpenAI 将 ChatGPT 的 Chat 和 Work](https://t.me/zaihuapd/45890) ⭐️ 8.0/10

OpenAI 宣布合并 ChatGPT 的 Chat 与 Work 功能，允许用户在同一对话中无缝进行提问、建站及制作幻灯片等复杂任务。

telegram · zaihuapd · Dec 20, 00:01

**标签**: `#OpenAI`, `#ChatGPT`, `#AI产品`, `#大语言模型`

---

<a id="item-7"></a>
## [中国国安部披露攻击者利用 Optimizely 漏洞，向 BBC、汇丰银行等 178 个机构官网注入恶意代码](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

中国国安部披露攻击者利用 Optimizely 平台的漏洞，通过官方 CDN 向 BBC、汇丰银行等 178 个机构的官网成功注入恶意代码。

telegram · zaihuapd · Dec 20, 03:02

**标签**: `#网络安全`, `#供应链攻击`, `#漏洞披露`, `#第三方风险`

---

<a id="item-8"></a>
## [Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

文章探讨了 Claude API 的高昂费用，社区评论则进一步深入分析了 AI 模型基准测试的局限性以及实际应用中的成本优化策略。

hackernews · lukasschwab · Dec 19, 22:47

**标签**: `#AI APIs`, `#Cost Optimization`, `#LLM`, `#Hacker News`

---

<a id="item-9"></a>
## [City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again) ⭐️ 7.0/10

文章探讨了城市维基恢复互联网趣味性的潜力，评论区则深入讨论了 LocalWiki 等实际项目及社区贡献的挑战。

hackernews · cookmeplox · Dec 18, 18:47

**标签**: `#Community`, `#Wiki`, `#Internet Culture`, `#Local History`

---

<a id="item-10"></a>
## [Woman experienced 'hibernation-like' state in winter for more than 30 years](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter) ⭐️ 7.0/10

一名女性在三十多年里每年冬天都会经历类似冬眠的状态，引发了科学界对人类潜在冬眠能力的关注与讨论。

hackernews · thunderbong · Dec 19, 03:48

**标签**: `#Biology`, `#Medicine`, `#Evolution`, `#Science`

---

<a id="item-11"></a>
## [datasette.io 是如何构建的](https://simonwillison.net/2026/Dec/19/datasette-io/) ⭐️ 7.0/10

Simon Willison 详细介绍了 datasette.io 及其 Advent 日历是如何基于 Datasette 自身构建的，并利用 MacWhisper 和 Claude Code 等 AI 工具生成视频转录页面。 这为“烘焙数据”（baked data）架构模式提供了一个实用的演示，展示了开发人员如何利用 SQLite 和 Datasette 构建具备静态网站生成器诸多优势的高效、可扩展网站。 该项目依赖于“烘焙数据”模式，其源代码已在 GitHub 上的 simonw/datasette.io 仓库中公开，供开发者查阅。

rss · Simon Willison · Dec 19, 23:56

**背景**: Datasette 是由 Simon Willison 创建的一个开源多功能工具，用于探索和发布数据，能够将 SQLite 数据库转化为交互式 Web 应用程序。“烘焙数据”模式是一种发布网站的架构方法，它将 SQLite 数据库与静态托管结合起来，在保留动态查询能力的同时避开了许多传统的数据库瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2021/Jul/28/baked-data/">The Baked Data architectural pattern | Simon Willison’s Weblog</a></li>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Baked Data`, `#Web Architecture`, `#AI Tools`

---

<a id="item-12"></a>
## [人工智能领域的代码与文本鸿沟](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 7.0/10

Simon Willison 引用了 Maciej Cegłowski 的观点，指出使用 AI 编程助手的人与仅与文本交互的人在对 AI 价值的认知上存在巨大鸿沟。使用 AI 编写代码的人认为它是变革性的，而人文学者则往往将其贬低为被过度炒作的工具。 这种认知上的分裂解释了为什么关于生成式 AI 的公众和学术辩论经常互相无法沟通。理解这一鸿沟有助于认清实践中的技术人员与外部观察者在看待 AI 实际影响时所产生的分歧。 该引文出自 Maciej Cegłowski 的文章《AI 峰会顶端的笔记》，描述了在不显得居高临下的情况下，跨越实际工程经验与基于文本评估之间鸿沟的难度。

rss · Simon Willison · Dec 19, 21:53

**背景**: Maciej Cegłowski 是一位知名的网络开发者、企业家和社会评论家，他创立了极简主义书签服务 Pinboard。与此同时，AI 编程助手已经演变成能够编写、debugging 以及测试软件的强大工具，显著提升了许多开发者的生产力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Maciej_Cegłowski">Maciej Cegłowski - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_coding_assistant">AI coding assistant</a></li>

</ul>
</details>

**标签**: `#AI`, `#coding-agents`, `#software-engineering`, `#industry-perspective`

---

<a id="item-13"></a>
## [将开放数据导入 Datasette](https://simonwillison.net/2026/Dec/18/search-open-data-portals/) ⭐️ 7.0/10

Simon Willison 在 Datasette Advent 系列活动中发布了两个新的 Datasette 插件，分别名为 datasette-import-from-url 和 datasette-open-data-search。这些插件使用户能够搜索 Socrata 政府开放数据门户，并将 CSV、TSV 和 JSON 数据直接导入到 Datasette 表中。 通过在政府数据门户与轻量级数据探索工具之间架起桥梁，该发布显著简化了查找和分析公共数据集的工作流程。数据工程师和研究人员无需编写自定义的 ETL 脚本，就能快速将外部公共数据导入到可搜索的界面中。 datasette-import-from-url 插件提供了一个用于粘贴 URL 以直接导入数据的用户界面，而 datasette-open-data-search 则查询 Socrata 门户并预填导入表单。用户还可以直接在浏览器中使用 Datasette Lite 立即测试这些功能。

rss · Simon Willison · Dec 18, 21:31

**背景**: Datasette 是由 Simon Willison 开发的一个用于探索和发布数据的开源工具，它能将 SQLite 数据库转变为交互式 Web 应用程序。Socrata 是一个被许多政府机构广泛采用的基于云的开放数据平台，用于托管和提供对公共数据集的透明访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Datasette">Datasette</a></li>
<li><a href="https://apispine.com/socrata">Socrata – Open Data Platform for Government Transparency · apispine</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Open Data`, `#Python`, `#Data Engineering`

---

<a id="item-14"></a>
## [引用 Hang Xu 关于 AI 设计转变的观点](https://simonwillison.net/2026/Dec/18/hang-xu/) ⭐️ 7.0/10

Simon Willison 分享了 Hang Xu 的见解，指出 AI 设计工具将产品开发从“从小到大”的构建过程转变为“从大到小”的裁剪过程。设计师现在的任务是从过于复杂的 AI 生成起点中剔除不需要的功能。 这种思维模式的转变重新定义了生成式 AI 时代产品设计师和开发者的角色，使他们从传统的构建者转变为主动的解构者。它凸显了编码代理和 LLM 如何改变软件创作的核心工作流程。 与该帖子一起分享的一个广为流传的迷因，将传统的瀑布流和敏捷开发方法与 AI 方法进行了对比，描绘出 AI 工作流程从一辆类似于“霍 omer”的过度设计巨型汽车开始，逐步精简为标准轿车的过程。

rss · Simon Willison · Dec 18, 08:03

**背景**: 传统的软件开发通常遵循诸如最小可行性产品（MVP）或敏捷迭代等渐进式路径，随着时间推移逐步添加功能。然而，生成式 AI 和编码代理可以瞬间生成庞大的代码库或全面的设计，从而颠覆了传统的工作流程。

**标签**: `#AI`, `#Product Design`, `#Software Development`, `#Mindset Shift`

---