---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> From 29 items, 17 important content pieces were selected

---

1. [OpenAI 发布 abc 猜想与黎曼猜想的形式化证明](#item-1) ⭐️ 10.0/10
2. [OpenAI 发布旗舰模型 GPT-6.3 Astra](#item-2) ⭐️ 9.0/10
3. [DeepSeek 开源华为昇腾推理代码](#item-3) ⭐️ 9.0/10
4. [Claude 辅助证明黎曼猜想](#item-4) ⭐️ 9.0/10
5. [研究人员在阿尔茨海默病论文中发现重复图像](#item-5) ⭐️ 8.0/10
6. [广义黎曼猜想](#item-6) ⭐️ 8.0/10
7. [OpenAI 发布 GPT-6.3 Astra 旗舰模型](#item-7) ⭐️ 8.0/10
8. [OpenAI 第四季度营收不及预期](#item-8) ⭐️ 8.0/10
9. [Anthropic 与 OpenAI 将后量子密码迁移提前](#item-9) ⭐️ 8.0/10
10. [华为预计 2026 年营收将突破 1 万亿元](#item-10) ⭐️ 8.0/10
11. [微软呼吁美国制定 AI 立法](#item-11) ⭐️ 8.0/10
12. [日本 CA 机构 SECOM 签发缺陷证书](#item-12) ⭐️ 8.0/10
13. [联发科 Wi-Fi 驱动漏洞绕过 WPA2 和 WPA3 认证](#item-13) ⭐️ 8.0/10
14. [PWA 安装变得更加容易](#item-14) ⭐️ 7.0/10
15. [Datasette 的 Bluesky 登录功能](#item-15) ⭐️ 7.0/10
16. [为 Datasette 添加带 AI 支持的 GraphQL 功能](#item-16) ⭐️ 7.0/10
17. [印度拟要求 WhatsApp 等应用绑定 SIM 卡](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想与黎曼猜想的形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 发布了一份重大的数学预印本及配套代码库，利用 Lean 证明助手实现了 abc 猜想和广义黎曼猜想的机器验证形式化证明。 这一突破代表了自动数学推理和形式化证明领域的重大飞跃，可能会彻底改变复杂且历时数世纪的数论问题的解决与验证方式。 完整的 Lean 形式化代码总共包含约 10 万行代码，其中 abc 猜想约有 2.7 万行，超越性（transcendence）部分约有 7 万行（不含 mathlib）。

hackernews · asdfologist · Dec 12, 18:11

**背景**: abc 猜想是数论中的一个著名问题，涉及相加等于 $c$ 的整数 $a$、$b$ 和 $c$ 的素因数之间的关系。由伯恩哈德·黎曼于 1859 年提出的黎曼猜想则关乎黎曼 zeta 函数零点的分布，是数学中最核心的未解问题之一。

**社区讨论**: 评论者对数学突破的迅猛进展表示兴奋和震惊，并指出该发布包含在 Levent Alpöge 先前的人工智能辅助成果之后不久推出的广义黎曼猜想的独立证明。用户还讨论了代码库的大规模特点，其涵盖了约 10 万行的 Lean 代码。

**标签**: `#Mathematics`, `#AI`, `#Formal Verification`, `#Number Theory`, `#Lean`

---

<a id="item-2"></a>
## [OpenAI 发布旗舰模型 GPT-6.3 Astra](https://t.me/zaihuapd/45727) ⭐️ 9.0/10

OpenAI 发布了旗舰模型 GPT-6.3 Astra，首次实现了原生的音视频理解能力。该模型当天起向各类 ChatGPT 和 Codex 用户以及 API 开放，在保持价格不变的同时，将用户用量提高了数倍，并将 API 速度提升了 25%。 这一发布代表了多模态人工智能领域的重大技术飞跃，首次在单一旗舰模型中直接实现了音视频处理。通过在提供更高性能和配额的同时保持 API 价格不变，它降低了开发者和企业集成先进 AI 的成本。 GPT-6.3 Astra 的定价为每百万输入 token 8 美元、输出 40 美元，并引入了全新的持久模式。它同时向 Plus、Pro、Business、Edu 和 Enterprise 订阅用户推送。

telegram · zaihuapd · Dec 12, 02:23

**背景**: 原生多模态模型代表了从传统级联管道（即首先将语音或视频转录为文本）向能够同时处理多种感官输入的统一架构的转变。这种方法使模型能够更加流畅地捕捉语气、视觉线索以及上下文中的细微差别。

**标签**: `#OpenAI`, `#GPT-6.3`, `#Artificial Intelligence`, `#Multimodal`

---

<a id="item-3"></a>
## [DeepSeek 开源华为昇腾推理代码](https://t.me/zaihuapd/45732) ⭐️ 9.0/10

DeepSeek 开源了面向华为昇腾平台的 DeepInfer 生产级推理代码，优化涵盖核心算子、通信与任务调度。该系统已成功承接 DeepSeek V4.1 Flash 的大规模线上流量。 这一发布对国产算力生态和 AI 大模型推理优化具有重大突破性意义，证明了国产芯片完全有能力支撑高性能、大规模的商业化 AI 工作负载。 在昇腾 950DT-PC16 UBL128 机型上，模型平均输入长度为 98K Tokens，P50 首字时延为 277 ms，单流输出速度达 138 Tokens/s，按闲时价格折算单卡每小时收入为 118 元。

telegram · zaihuapd · Dec 12, 09:07

**背景**: 华为昇腾是专门面向高性能 AI 计算的 NPU 芯片系列，旨在替代英伟达 GPU 以满足国产 AI 算力需求。大模型推理优化则是指通过改进底层算子、内存访问和调度策略，来降低延迟、提升吞吐量并减少计算成本的技术集合。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/1913660152676094004">一文看懂华为昇腾芯片 - 知乎 - 知乎专栏</a></li>
<li><a href="https://developer.aliyun.com/article/1778489">大模型推理性能优化指南：算子、内存访问、多模型Pipeline调度全方位...</a></li>

</ul>
</details>

**社区讨论**: 社区成员对此表现出极大的热情，认为这是国产软硬件协同设计的一个重要里程碑。用户们热烈讨论了这一进展如何有效缩短开源大模型与本土化基础设施之间的差距。

**标签**: `#DeepSeek`, `#华为昇腾`, `#大模型推理`, `#开源`, `#AI硬件`

---

<a id="item-4"></a>
## [Claude 辅助证明黎曼猜想](https://t.me/zaihuapd/45737) ⭐️ 9.0/10

Anthropic 数学家 Levent Alpöge 宣布他借助 Claude 证明了黎曼猜想，并发布了使用 Lean 语言编写、超过 25 万页的详细证明。 如果得到验证，这将是数学史和人工智能史上的重大突破，展示了人工智能通过形式化验证协助解决世纪数学难题的能力。 据报道，该证明已推广至狄利克雷 L 函数的广义黎曼猜想，并在 Lean 4 中无前提地完成了完全形式化。

telegram · zaihuapd · Dec 13, 02:18

**背景**: 黎曼猜想由伯恩哈德·黎曼于 1859 年提出，是数学中最著名的未解难题之一，涉及素数的分布规律。Lean 是一种开源编程语言和定理证明器，能够进行数学上严谨、由机器检查的形式化验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="/url?opi=89978449&q=CAESbwHEIkXXI2tceybLuwPB_tCdAMFlm3P3qbZylK4Hmwaz8m_JWJxl0Yw04qSF8qZpSHiOYI3sSKpgq8QJGu96zBzLZkQTbWcFI4KAwdkvLGGpsigrfkYqxSMOJQoWKWJELqdtgXOrHf8doxSEjFAq2A&sa=U&uoh=3&ved=2ahUKEwiDjK23p9CYAxWyJkQIHfZ8Ha4QFnoECBMQAg&usg=AOvVaw1P183Ztc0TStzCezo7Jc9T">Riemann-Hypothesis-Lean by Levent Alpöge & Claude 黎曼猜想 ... - GitHub</a></li>
<li><a href="/url?opi=89978449&q=CAESUQHEIkXXT5qoGLReeLbL3I0tPw6hc_hIew5NnvWqGSyeIKH99WF-cShRKeCFt29KQJgh8gcLW5uREof5vPy34i3I3q693kjMcX-4qK2nP4XmHg&sa=U&uoh=3&ved=2ahUKEwjF_O-3p9CYAxUrB7wBHc8CLjsQFnoECAwQAg&usg=AOvVaw3tBfFn0Z6MwBdGEWoX5HfL">Lean Programming Language</a></li>

</ul>
</details>

**标签**: `#人工智能`, `#数学`, `#黎曼猜想`, `#Lean`, `#Anthropic`

---

<a id="item-5"></a>
## [研究人员在阿尔茨海默病论文中发现重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

一名研究人员利用 GPU 在周末以不到 100 美元的成本扫描了多篇阿尔茨海默病论文，发现在这些文献中存在广泛的图像重复和篡改现象。 这一发现暴露了科学诚信和期刊审查机制中的严重漏洞，引发了对虚假数据如何在关键医学研究中长期存在的广泛批评。 该自动化脚本将每个图像区域与同一研究人员的其他图像区域进行比对，成功识别了裁剪、旋转、镜像和对比度反转等图像变换处理。

hackernews · momentmaker · Dec 12, 21:44

**背景**: 科研论文高度依赖实验图表和图像来验证结论，因此图像完整性检查是防范数据造假的关键防线。诸如 Proofig AI 和 ImageTwin 等工具利用深度学习和庞大数据库在发表前检测被篡改或重复的科研图像。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.proofig.com/zh/">科研图像完整性与图像抄袭检查工具 | Proofig AI</a></li>
<li><a href="https://imgtwin.com/">ImageTwin官网-免费论文图片查重_科研图片查重检测系统</a></li>

</ul>
</details>

**社区讨论**: 社区成员对几十年来未被发现的不端行为的普遍存在感到震惊和沮丧。许多人质疑为什么学术期刊不常规地对每篇提交的稿件运行此类低成本的自动化图像检查工具。

**标签**: `#科学研究`, `#学术诚信`, `#图像处理`, `#人工智能`, `#数据造假`

---

<a id="item-6"></a>
## [广义黎曼猜想](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

麻省理工学院关于广义黎曼猜想的研究页面，引发了社区关于数学形式化、AI 辅助定理证明以及未来数学发展路径的热烈讨论。 这一进展触及了数学中最著名的未解难题之一，并突显了人工智能与 Lean 等形式化验证工具之间日益紧密的结合，这可能会重新定义数学证明的发现与验证方式。 讨论主要集中在 AI 生成的形式化证明的有效性、代码中存在“sorry”占位符的问题，以及在自动推理时代长期未解定理的价值转变上。

hackernews · pelican0 · Dec 12, 22:48

**背景**: 由伯恩哈德·黎曼于 1859 年提出的黎曼猜想是关于黎曼ζ函数零点分布的猜想，而广义黎曼猜想将其推广到了狄利克雷 L 函数。形式化数学使用计算机证明助手（如 Lean）将数学定义和证明转化为计算机可严格验证的代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/广义黎曼猜想">广义黎曼猜想 - 维基百科，自由的百科全书</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://baike.baidu.com/item/广义黎曼猜想/1597744">广义黎曼猜想_百度百科 广义黎曼猜想-数学百科 Generalized Riemann hypothesis - Wikipedia 如何看待2026年11月20日 Levent宣布找到黎曼猜想及广义黎曼猜想的完整... 突发！黎曼猜想或已被Claude 1700万行代码证明 - 知乎 AI 宣称证明黎曼猜想后，数学家又公开了一份完全不使用 AI 的广义黎曼...</a></li>

</ul>
</details>

**社区讨论**: 社区成员探讨了 AI 驱动的“直觉数学”是否会像“直觉编程”一样通过快速迭代提升可读性和完善度，同时也对机器校验的证明将如何影响传统数学理解表示好奇。

**标签**: `#Mathematics`, `#Riemann Hypothesis`, `#Automated Reasoning`, `#Formal Verification`, `#AI`

---

<a id="item-7"></a>
## [OpenAI 发布 GPT-6.3 Astra 旗舰模型](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI 推出了其旗舰模型 GPT-6.3 Astra，订阅用户的模型使用额度增加了 3 倍，API 服务的速度提升了 25%。该模型还引入了多模态功能，包括直接音频和视频理解工具，以及支持长达 24 小时任务的持久推理模式。 此次发布大幅提升了前沿 AI 应用的成本效益和性能，向谷歌和 Anthropic 等竞争对手发起挑战。使用限制和处理速度的大幅提升，使得高级推理功能在日常开发和企业工作流中更加触手可及。 在 Terminal-Bench 4.1 测试中，GPT-6.3 Astra 的表现优于 Gemini 4 Neon 和 Claude Fable 5.2，而任务成本仅为 Fable 的一小部分。全新的持久推理模式允许开发者传入截止时间参数，让模型异步处理复杂目标长达 24 小时。

rss · Simon Willison · Dec 11, 22:30

**背景**: OpenAI 定期发布被称为前沿模型的大规模模型更新，以不断突破大语言模型能力和效率的极限。诸如 Terminal-Bench 的基准测试用于评估 AI 智能体在终端环境中解决复杂多步骤任务的有效性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tbench.ai/news/terminal-bench-4-1">Terminal-Bench 4.1</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#AI Models`, `#Large Language Models`

---

<a id="item-8"></a>
## [OpenAI 第四季度营收不及预期](https://t.me/zaihuapd/45728) ⭐️ 8.0/10

OpenAI 在 2026 年第四季度的营收增长放缓，截至 11 月底年化营收停滞在 500 亿美元左右。知情人士将这种停滞主要归因于新发布的 GPT-6.2 模型市场反响平淡。 这一增长放缓表明领先的 AI 公司在维持超高速增长方面面临潜在挑战，并考验了市场对大语言模型商业化变现的信心。它凸显了科技巨头面临的日益沉重的压力，需要交付切实的现实世界改进，以证明巨额基础设施投资是合理的。 新发布的 GPT-6.2 系列（包括 Astra 和 Sol 等变体）因频繁出错以及相比前代产品在现实世界中的性能提升微乎其微，受到了高级用户的批评。与此同时，OpenAI 表示其仍处于探索人工智能经济潜力的初期阶段，并且正在快速扩展广告业务。

telegram · zaihuapd · Dec 12, 02:49

**背景**: 年化营收运行率是快速增长的初创公司根据近期的月度表现来估计未来年度收入的指标，尽管它不等于经审计的实际年度收入。OpenAI 于 2026 年 11 月 17 日向付费订阅者独家发布了 GPT-6.2 模型，旨在推动更多的企业和消费者采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GPT-6.2">GPT-6.2</a></li>
<li><a href="https://news.qq.com/rain/a/20261204A08IWB00">OpenAI四季度营收未达内部目标 年化营收约500亿美元</a></li>
<li><a href="https://finance.sina.com.cn/stock/usstock/c/2026-10-09/doc-iniuqqhi7250741.shtml">OpenAI年化营收被曝接近500亿美元，比预期少200亿</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#人工智能`, `#商业化`, `#大语言模型`

---

<a id="item-9"></a>
## [Anthropic 与 OpenAI 将后量子密码迁移提前](https://t.me/zaihuapd/45729) ⭐️ 8.0/10

Anthropic 与 OpenAI 于 12 月 5 日宣布，两家公司研究人员在测试未发布模型时发现互联网部分加密存在数学弱点，促使双方将后量子密码迁移时间大幅提前至 2027 年上半年。 这一加速的迁移时间表凸显了新兴的密码学漏洞，并强调了科技行业迫切需要向抗量子基础设施过渡，以保护敏感系统免受未来威胁。 这些发现的弱点不影响 NIST 后量子标准，且不构成迫在眉睫的公众威胁；两家公司已向美国政府报告此情况，但对具体的发现方法和时间表予以保密。

telegram · zaihuapd · Dec 12, 05:23

**背景**: 后量子密码学是指旨在抵御量子计算机攻击的密码学算法，因为量子计算机对 RSA 和 ECC 等传统公钥系统构成了威胁。美国国家标准与技术研究院正式发布了 FIPS 203、204 和 205 等首批后量子标准，以指导这一全球性的关键过渡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://blog.csdn.net/mutourend/article/details/163479060">NIST 后量子密码标准：FIPS 203、204、205 完整指南-CSDN博客</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#后量子密码`, `#Anthropic`, `#OpenAI`, `#加密技术`

---

<a id="item-10"></a>
## [华为预计 2026 年营收将突破 1 万亿元](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 8.0/10

华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上宣布，公司 2026 年营收有望首次突破 1 万亿元人民币，且昇腾 AI 芯片发货量已超过百万张。 这一里程碑凸显了华为在面对外部压力时，在本土科技和人工智能硬件领域的强劲复苏与主导地位。昇腾芯片生态的激进路线图预示着国内半导体产业将迎来强劲增长。 徐直军表示，昇腾芯片发货量已超出年初预期，并预计未来 5 年有望实现 10 倍增长，芯片迭代速度将接近每年一代且算力实现翻倍。

telegram · zaihuapd · Dec 12, 06:17

**背景**: 华为是全球领先的信息与通信技术基础设施和智能终端提供商，一直在大力投资国内半导体和人工智能解决方案。昇腾系列是其核心硬件架构，旨在为大规模人工智能训练和推理工作负载提供算力支持。

**标签**: `#华为`, `#昇腾`, `#人工智能`, `#半导体`, `#产业动态`

---

<a id="item-11"></a>
## [微软呼吁美国制定 AI 立法](https://t.me/zaihuapd/45733) ⭐️ 8.0/10

微软总裁布拉德·史密斯于 12 月 8 日呼吁美国国会在明年上半年通过两党立法，禁止发布破解加密等危险的 AI 能力。史密斯提出了包含五点方案的构想，包括对最先进模型实施政府监管，并严格限制 AI 的自主自我改进。 该提议突显了科技巨头之间关于 AI 安全与监管治理日益激烈的辩论，直接影响着行业发展与政策制定。它强调了各大公司如何在塑造高风险人工智能技术的合规框架。 微软提出的五点方案具体包括禁止将 AI 用于破解加密，以及禁止前沿模型在缺乏有效人类监督的情况下进行自我改进。此外，该方案还要求对最先进的模型实施政府监管并进行用户身份核验。

telegram · zaihuapd · Dec 12, 10:29

**背景**: 随着人工智能的迅猛发展，政策制定者和行业领袖正在努力应对如何减轻自动武器或网络攻击等灾难性风险。相关辩论通常集中在严格的监管究竟是保护了公众，还是成为了扼杀开源竞争与独立开发者的监管俘获形式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.v-g.club/posts/ai-frontier-slowdown-and-regulatory-capture/">AI ...</a></li>
<li><a href="https://juejin.cn/post/7584824891595309092">坚持提前 监 管 ，离开OpenAI后，Dario Amodei将 AI ...</a></li>

</ul>
</details>

**标签**: `#人工智能`, `#AI安全`, `#政策法规`, `#微软`

---

<a id="item-12"></a>
## [日本 CA 机构 SECOM 签发缺陷证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

日本证书颁发机构 SECOM Trust Systems 的部分签发环境使用系统启动时间作为随机数生成器的种子来生成证书序列号，共影响 101 万张证书。该问题于 2026 年 10 月 30 日被通报，SECOM 已于 11 月 5 日修复了该生成器。 可预测的证书序列号会带来严重的密码学安全风险，并削弱公众对 Web PKI 的信任。尽管生成器已经修复，但仍有大量受影响的证书处于有效状态，需要尽快进行吊销和替换。 该漏洞由第三方研究人员发现，导致证书序列号具有可复现性。截至 2026 年 11 月 30 日，仍有 143,179 张受影响的证书保持有效状态。

telegram · zaihuapd · Dec 12, 13:39

**背景**: 证书颁发机构（CA）是一个受信任的组织，负责颁发和管理数字证书，以在安全通信中验证身份。随机数生成器（RNG）需要安全且不可预测的种子；使用静态或易于猜测的变量（如时间）可能会使攻击者能够预测生成的序列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/证书颁发机构">证书颁发机构 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.ssl.com/zh-CN/文章，/什么是证书颁发机构-ca/">什么是证书颁发机构 (CA)？ - SSL.com</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#SSL/TLS`, `#密码学`, `#漏洞`

---

<a id="item-13"></a>
## [联发科 Wi-Fi 驱动漏洞绕过 WPA2 和 WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日披露了联发科 mt_wifi 驱动程序中的一个严重漏洞。该漏洞允许攻击者在没有密码的情况下绕过 WPA2 和 WPA3 认证、恢复会话密钥或触发路由器重启。 该漏洞对使用联发科 Wi-Fi 驱动程序的广泛设备（如 GL.iNet GL-MT6000 路由器）构成了重大安全威胁。它破坏了现代无线网络安全标准，使受测固件面临未授权访问和拒绝服务的风险。 该漏洞在 GL.iNet GL-MT6000 路由器上进行了测试，研究人员指出其检查过的固件版本尚未修复该问题。攻击者可以利用该缺陷针对预认证阶段，从而影响网络完整性。

telegram · zaihuapd · Dec 12, 15:44

**背景**: WPA2 和 WPA3 是加密协议，旨在通过要求认证密码和建立安全加密密钥来保护无线计算机网络的机密性。联发科 mt_wifi 是一种用于管理路由器及其他联网硬件上无线网络接口卡的驱动程序软件组件。

**标签**: `#网络安全`, `#漏洞披露`, `#Wi-Fi`, `#联发科`

---

<a id="item-14"></a>
## [PWA 安装变得更加容易](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

微软通过 Microsoft Edge 引入了新的网络标准和功能改进，显著简化了渐进式网络应用（PWA）的发现和安装过程。这些更新旨在缩小网页应用与原生应用之间的差距。 简化 PWA 的安装降低了网络开发者的门槛，并通过使网页应用表现得更像原生软件来改善用户体验。这改变了用户与基于网络的工具交互的方式，并对传统的应用商店生态系统提出了挑战。 该公告重点介绍了网页应用的新功能，不过社区成员指出，这些功能的实现很大程度上取决于浏览器引擎的支持。文章中提到的某些开源引用也指向了诸如安装来源试用（origin trial）等实验性 HTML 元素。

hackernews · sandromaglione · Dec 13, 00:21

**背景**: 渐进式网络应用（PWA）是使用现代网络功能构建的网页应用，可提供与原生应用相媲美的用户体验。它们可以离线工作、发送推送通知，并直接从浏览器安装到用户的设备上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.mozilla.org/zh-CN/docs/Web/Progressive_web_apps/Guides/What_is_a_progressive_web_app">什么是 渐 进 式 web 应 用 ？ - 渐 进 式 Web 应 用 （ PWA ） | MDN</a></li>
<li><a href="https://juejin.cn/post/7239619891347587131">什么是 渐 进 式 Web 应 用 ( PWA ) ？ PWA ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对苹果在 WebKit 中采纳这些功能表示怀疑，许多人认为应用商店的收入是这种阻力的主要动机。其他人则讨论了 PWA 在替代操作系统上的隐私优势，并分享了各自的项目。

**标签**: `#PWA`, `#Web Development`, `#Microsoft Edge`, `#Web Standards`

---

<a id="item-15"></a>
## [Datasette 的 Bluesky 登录功能](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison 为 Datasette 推出了全新的 datasette-auth-atproto 插件，允许用户使用 Bluesky 或任何 AT Protocol 身份登录。与以往的 GitHub 认证插件不同，该工具在安装后即可立即生效，无需配置第三方 OAuth 服务。 该插件利用去中心化的社交身份，简化了自托管数据工具的认证流程。它凸显了 AT Protocol 等去中心化网络协议与面向开发者的实用软件之间日益增强的互操作性。 该插件是圣诞日历发布系列的一部分，并与 Datasette 内置的认证和权限框架集成了。它允许实例维护者根据去中心化标识符轻松限制或管理访问权限。

rss · Simon Willison · Dec 12, 23:54

**背景**: Datasette 是由 Simon Willison 创建的一个开源多功能工具，用于探索、分析数据并将其发布为交互式网站和 API。AT Protocol 是一种去中心化的社交网络标准，为 Bluesky 等平台提供支持，实现了用户管理的身份和可移植的社交数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Bluesky`, `#Authentication`, `#AT Protocol`, `#Simon Willison`

---

<a id="item-16"></a>
## [为 Datasette 添加带 AI 支持的 GraphQL 功能](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 7.0/10

Simon Willison 发布了 datasette-graphql 3.2a0 版本，为 SQLite 数据库上的 Datasette 添加了 GraphQL 端点，并集成了 Datasette Agent 以实现 AI 辅助构建查询。 这一更新将现代 API 查询语言与轻量级 SQLite 数据库连接起来，同时展示了 AI 代理如何帮助开发者实时克服复杂的数据模式局限性。 最新版本允许用户对本地数据运行 GraphQL 查询，并展示了诸如 GPT-6.3 Astra 等 AI 模型为非规范化数据提供创造性变通方案的能力。

rss · Simon Willison · Dec 11, 23:52

**背景**: Datasette 是一个用于探索和发布数据的开源工具，通常用于将 SQLite 数据库转变为可即时查询的 Web 应用和 API。GraphQL 是一种 API 查询语言，允许客户端在单个往返中精准请求所需的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>
<li><a href="https://en.wikipedia.org/wiki/GraphQL">GraphQL</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#GraphQL`, `#SQLite`, `#AI`, `#Python`

---

<a id="item-17"></a>
## [印度拟要求 WhatsApp 等应用绑定 SIM 卡](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 7.0/10

印度政府提议自 2027 年 1 月 1 日起，要求 WhatsApp 等即时通讯应用必须与手机 SIM 卡绑定后才能注册新账号。这一举措旨在加强对数字通信平台的监管。 这一监管举措影响了全球最大的即时通讯市场之一，可能会重塑科技巨头的用户注册和验证方式。它凸显了全球各国政府为实施更严格的数字身份识别和网络安全措施而做出的不断努力。 在此之前，印度政府曾于 12 月 10 日通知企业，不再强制要求应用在手机 SIM 卡被取出后停止运行。新提案同时还将收紧对该国现有用户的相关要求。

telegram · zaihuapd · Dec 13, 03:36

**背景**: SIM 卡绑定是一种安全与验证技术，用于确保移动应用程序与设备内部的物理 SIM 卡直接关联。政府通常推行此类法规，以遏制数字欺诈、增强可追溯性并提高国家安全水平。

**标签**: `#印度监管`, `#WhatsApp`, `#即时通讯`, `#SIM卡绑定`, `#网络安全`

---