---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> From 28 items, 14 important content pieces were selected

---

1. [苹果对漏洞置之不理，研究人员公开 iOS 零日漏洞](#item-1) ⭐️ 8.0/10
2. [HN 问答：我该如何避免变得越来越笨](#item-2) ⭐️ 8.0/10
3. [GPT-6.3 Astra 展现出色的视频与 3D 建模能力](#item-3) ⭐️ 8.0/10
4. [苹果发布集成国行 AI 的 iOS 测试版](#item-4) ⭐️ 8.0/10
5. [OpenAI 在华设立首家实体公司](#item-5) ⭐️ 8.0/10
6. [英伟达暂停向中国供应四款合规 AI 芯片](#item-6) ⭐️ 8.0/10
7. [欧盟投票支持特斯拉在欧洲推广 TAD 系统](#item-7) ⭐️ 8.0/10
8. [iCloud 专用代理被曝 IP 泄露漏洞](#item-8) ⭐️ 8.0/10
9. [在 Datasette 中重构数据表](#item-9) ⭐️ 7.0/10
10. [Sarah Drasner 谈 WebAssembly 与人工智能的结合](#item-10) ⭐️ 7.0/10
11. [Shot-Scraper 增加视频录制命令](#item-11) ⭐️ 7.0/10
12. [谷歌调整 Gemini 4 提示词缓存计费](#item-12) ⭐️ 7.0/10
13. [美团发布 AI 浏览器 Tabbit 2.0](#item-13) ⭐️ 7.0/10
14. [微软宣布 Windows Insider 预览版停止支持传统 BIOS](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [苹果对漏洞置之不理，研究人员公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名安全研究人员在等待苹果公司五个月且未收到任何回复后，在 GitHub 上公开披露了一个未修补的 iOS 零日漏洞。 这凸显了外界对苹果漏洞披露流程和安全响应效率日益增长的不满，由于漏洞现已公开，用户面临潜在的安全风险。 该研究人员于 2026 年 7 月 24 日报告了该漏洞，但报告随后陷入停滞，此前承诺的修复时间估计也最终消失了。

hackernews · edent · Dec 15, 16:03

**背景**: 零日漏洞是指供应商尚不知晓且没有可用补丁的软件缺陷。当研究人员在发布修复程序之前公开这些缺陷时，这往往会迫使供应商采取行动，但也会立即将用户暴露于潜在攻击之下。

**社区讨论**: 社区成员强烈批评了苹果公司迟缓的响应和资源管理不善，许多人分享了漏洞报告石沉大海的类似经历。一些用户还指出，该漏洞未来可能与 WebKit 漏洞结合使用，存在严重风险。

**标签**: `#iOS`, `#Zero-Day`, `#Security`, `#Apple`, `#Vulnerability`

---

<a id="item-2"></a>
## [HN 问答：我该如何避免变得越来越笨](https://news.ycombinator.com/item?id=50906074) ⭐️ 8.0/10

一名初级开发者在 Hacker News 上发帖询问，如何在利用 AI 工具获得巨大生产力提升的同时，防止自身技能退化。作者指出，自己经常快速浏览 AI 生成的日志，而没有真正保留任何新的技术知识。 这触及了现代软件行业中的核心焦虑：开发者面临着沦为 AI 代理的人形搬运工而非成长为合格工程师的风险。它凸显了短期产出与长期职业发展之间的紧张关系。 该用户难以保留信息，是因为 AI 抽象掉了传统上推动深度学习的细粒度实现细节。如果没有手动操作的阻力，构建代码库的全面心理模型就会变得极其困难。

hackernews · akapadia4 · Dec 15, 15:26

**背景**: 随着大语言模型和 AI 编程助手变得无处不在，初级开发者面临着一个新的范式，即编写样板代码和调试工作被高度自动化。这种转变迫使科技界重新评估新手应该如何获取基础编程技能。

**社区讨论**: 社区成员分享了多种策略，从保持对底层系统的好奇心、完全不使用 AI 进行个人项目，到平衡手动编码以真正理解工作。资深开发者强调，阅读代码或完全依赖充满 AI 氛围的代码库无法取代亲自动手带来的深度学习。

**标签**: `#Artificial Intelligence`, `#Software Engineering`, `#Career Development`, `#Learning`, `#Hacker News`

---

<a id="item-3"></a>
## [GPT-6.3 Astra 展现出色的视频与 3D 建模能力](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

OpenAI 最近发布了 GPT-6.3 Astra，该模型在全面可用后不久便迅速展现出在 2D 动画和 3D 建模方面的卓越能力。通过将图像生成工具与代码执行相结合，它能够无缝生成复杂的多媒体内容。 这一进展突显了推理模型在处理除传统文本之外的创意和生成任务时的不断演进的能力，扩展了 AI 辅助设计和媒体创作的边界。它展示了现代模型如何协同多种工具来实现复杂的创意输出。 Astra 没有依赖已退役的 Sora 等专门的原生视频模型，而是通过生成参考图像并利用代码来协调动画序列来实现视频创作。它还利用先进的推理和自定义用户记忆功能在生成过程中个性化定制上下文。

rss · Simon Willison · Dec 13, 22:16

**背景**: GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月发布的大语言模型旗舰系列，专为复杂推理、视觉设计和编码任务而设计。它原生整合了音频、语音和动作理解，标志着多模态 AI 系统迈出了重大的一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GPT-6.3_Astra">GPT-6.3 Astra</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-6.3-astra">GPT - 6 . 3 Astra Model | OpenAI API</a></li>

</ul>
</details>

**标签**: `#AI`, `#OpenAI`, `#GPT-6.3`, `#3D Modeling`, `#Video Generation`

---

<a id="item-4"></a>
## [苹果发布集成国行 AI 的 iOS 测试版](https://t.me/zaihuapd/45776) ⭐️ 8.0/10

苹果发布了 iOS 与 watchOS 开发者测试版，带来了重做的健康 App、手表 AI 听录功能，并首次在国行设备上测试接入阿里千问和百度的 Apple 智能。 这一更新标志着苹果通过本土战略合作将本地化人工智能功能引入中国市场的重要里程碑。它通过将通知摘要和图像识别等先进 AI 功能扩展到庞大的区域用户基础，对用户产生了重大影响。 Series 12 和 Ultra 4 手表引入了常开 AI 监听功能，包括用于对话摘要的 Siri Recap 和 Live Rewind，初期仅支持英文。对于国行设备，Apple 智能与阿里千问合作提供通知摘要和 Genmoji 等功能，而识图功能则由百度合作提供。

telegram · zaihuapd · Dec 15, 02:52

**背景**: Apple Intelligence 是苹果开发的一套人工智能功能，旨在支持的硬件上通过端侧和云端处理运行。由于中国市场的监管要求，苹果必须与本地认证的 AI 提供商合作，才能向中国大陆用户提供这些先进的生成式 AI 服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Apple_Intelligence">Apple Intelligence</a></li>
<li><a href="https://www.aliyun.com/product/tongyi">千 问 大模型_AI大模型_一站式大模型推理和部署服务- 阿 里 云</a></li>

</ul>
</details>

**标签**: `#Apple`, `#iOS`, `#Apple Intelligence`, `#AI`, `#watchOS`

---

<a id="item-5"></a>
## [OpenAI 在华设立首家实体公司](https://t.me/zaihuapd/45778) ⭐️ 8.0/10

OpenAI 近日在上海正式成立了其在中国的首家全资子公司——奥链（上海）供应链管理有限公司，注册资本为 50 万元人民币。该公司由 OAI International, Inc.全资持股，经营范围涵盖供应链管理服务、软件开发以及货物进出口等业务。 此举标志着 OpenAI 在拓展中国市场和业务布局方面迈出了重要一步。它表明尽管面临复杂的国际监管环境，全球主要的人工智能公司仍在积极探索本地化运营和供应链合作。 这家新成立的上海实体公司注册资本为 50 万元人民币，于近期完成注册登记。企查查股权穿透数据显示，该公司由 OpenAI 的国际控股结构全资掌控。

telegram · zaihuapd · Dec 15, 04:07

**背景**: OpenAI 是一家领先的人工智能研究机构，以开发像 GPT 这样先进的大型语言模型而闻名。设立本地实体有助于国际科技公司更好地管理区域物流、软件开发合作以及硬件分销等事务。

**标签**: `#OpenAI`, `#人工智能`, `#企业动态`, `#中国市场`

---

<a id="item-6"></a>
## [英伟达暂停向中国供应四款合规 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 8.0/10

据知情人士透露，英伟达已通知中国客户，暂停供应 L20 和 RTX Pro 6000D 等四款符合美国出口管制规定的 AI 芯片。此外，该公司还取消了原定于 12 月小批量交付 RTX Pro 5500 的计划。 这一突然的暂停给依赖这些替代处理器进行深度学习和模型训练的中国云服务商和人工智能公司带来了巨大的不确定性。它凸显了在地缘政治持续紧张的背景下，半导体供应链日益加剧的波动性。 目前尚不清楚此次暂停发货的确切原因和具体期限。受影响的产品包括专为满足监管限制而设计的、主流的数据中心推理卡以及专业视觉计算解决方案。

telegram · zaihuapd · Dec 15, 06:31

**背景**: 英伟达曾开发出 L20 和 H20 等定制处理器，以便在美国商务部出口限制的法律框架内继续服务中国市场。与全球旗舰同类产品相比，这些产品通常具备经过缩减的计算性能，以符合监管部门设定的性能上限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mirrorfrog.com/docs/cards/nvidia/l20/">NVIDIA L20 (Ada 推理加速) | AI 算力卡百科 | 252 款 AI 芯片规格对...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI芯片`, `#半导体`, `#出口管制`, `#中美科技战`

---

<a id="item-7"></a>
## [欧盟投票支持特斯拉在欧洲推广 TAD 系统](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 8.0/10

欧盟成员国投票通过了授权向特斯拉 TAD 辅助驾驶系统授予欧盟型式认证的提案，为其在欧洲的推广铺平了道路。特斯拉表示，将在欧盟委员会正式公布审批决定后启动推广。 这标志着特斯拉自动驾驶技术在欧洲合规落地取得了重大实质性进展，对智能汽车行业和自动驾驶的普及具有高价值的影响。这也表明先进的辅助驾驶系统在欧洲市场正更接近广泛的合法落地。 TAD 是特斯拉 FSD 监督版在欧洲的更名版本。具体的生效时间、覆盖国家以及各项功能的使用条件尚未正式公布。

telegram · zaihuapd · Dec 15, 12:56

**背景**: 特斯拉的完全自动驾驶（FSD）系统依赖于先进的人工智能和神经网络来协助驾驶员，但将其引入欧洲需要通过欧盟型式认证等严格的监管审批。欧洲的监管机构在授予部署权之前，会仔细评估自动化驾驶功能，以确保其符合区域安全标准。

**标签**: `#特斯拉`, `#自动驾驶`, `#欧盟`, `#FSD`, `#智能汽车`

---

<a id="item-8"></a>
## [iCloud 专用代理被曝 IP 泄露漏洞](https://t.me/zaihuapd/45789) ⭐️ 8.0/10

安全研究员 Tommy Mysk 和 Talal Haj Bakry 发现苹果 iCloud+ 付费功能“专用代理”存在缺陷，在进行 passkey 验证时会将用户的真实 IP 地址暴露给网站。 该漏洞破坏了数百万人赖以隐藏网页浏览活动的核心隐私功能，可能导致众多网站在未经用户同意的情况下对其进行追踪。 问题根源在于强制所有 iOS 浏览器使用的 WebKit 引擎，在 passkey 验证期间，系统的凭证服务绕过了代理，从而无意中泄露了真实的 IP 地址。

telegram · zaihuapd · Dec 15, 13:39

**背景**: 苹果的 iCloud 专用代理是一项旨在加密网络流量并对网站隐藏用户位置的隐私服务。Passkey 是一种现代的、抗钓鱼的身份验证方法，旨在利用密码学密钥对来替代传统密码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.apple.com/legal/privacy/data/zh-cn/icloud-relay/">Legal - iCloud专用代理与隐私- Apple</a></li>
<li><a href="https://support.apple.com/zh-cn/guide/iphone/iph499d287c2/ios">在 iPhone 上使用 iCloud 专用代理保护网页浏览 - 官方 Apple 支持 (中国)</a></li>

</ul>
</details>

**社区讨论**: 安全分析师对 WebKit 和 passkey 等功能在系统集成时如何意外制造隐私漏洞表示担忧。许多用户呼吁苹果尽快修复该问题，以确保流量掩护机制能够在所有身份验证协议中正常工作。

**标签**: `#苹果`, `#网络安全`, `#隐私保护`, `#iCloud`, `#WebKit`

---

<a id="item-9"></a>
## [在 Datasette 中重构数据表](https://simonwillison.net/2026/Dec/14/refactoring-tables/) ⭐️ 7.0/10

Simon Willison 为 Datasette 推出了“提取列”功能，提供了一个用户界面，用于将反规范化表重构为外键关系。该工具构建在底层的 sqlite-utils 提取机制之上。 该功能充当了一个实用的数据清洗和数据库重构工具，使用户能够直接在网页界面中更轻松地整理凌乱的数据集。它突显了以 SQLite 为中心的工作流和数据管理方面的持续创新。 这项新功能作为 Datasette Advent 系列的第 14 天内容进行了演示，并通过第 3225 号拉取请求引入。它允许开发人员从单张表中选择一列或多列，并将它们拆分到独立的关联表中。

rss · Simon Willison · Dec 14, 23:52

**背景**: Datasette 是由 Simon Willison 创建的一个用于探索和发布数据的开源工具，通常由 SQLite 数据库驱动。数据库重构和规范化有助于消除数据冗余并提高数据完整性，将扁平表或反规范化表转换为结构化的关系模式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Datasette">Datasette</a></li>
<li><a href="https://simonwillison.net/series/advent-2026/">Simon Willison: Datasette Advent 2026</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#SQLite`, `#Data Cleaning`, `#Database Refactoring`

---

<a id="item-10"></a>
## [Sarah Drasner 谈 WebAssembly 与人工智能的结合](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 7.0/10

Sarah Drasner 指出，人工智能通过消除工具链和绑定摩擦，正在改变 WebAssembly 的应用格局，同时催生了对安全沙箱的巨大需求。文章鼓励开发团队重新评估 WebAssembly 在边缘计算和智能体生成代码执行等场景中的应用价值。 这一转变降低了 WebAssembly 的使用门槛，意味着小型团队无需巨额基础设施投资即可利用高性能的便携式沙箱。它从根本上改变了构建安全插件系统和处理大模型生成代码的架构计算方式。 WebAssembly 作为一个进程内沙箱，具备严格的 CPU、内存以及默认的输入输出限制，非常适合运行不可信的 AI 智能体输出。人工智能驱动的工具链有助于克服过去与外部函数接口和绑定相关的痛点。

rss · Simon Willison · Dec 14, 23:01

**背景**: WebAssembly（WASM）是一种便携式二进制代码格式，最初设计用于 Web 及其他领域的高性能应用。过去，采用 WASM 需要处理复杂的工具链和外部函数接口（FFI）绑定，这限制了其在专业领域之外的广泛应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sarah.dev/blog/recalculating-how-we-use-webassembly/">Recalculating How We Use WebAssembly</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#AI`, `#Sandboxing`, `#Edge Computing`

---

<a id="item-11"></a>
## [Shot-Scraper 增加视频录制命令](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) ⭐️ 7.0/10

Simon Willison 在其命令行工具中推出了 `shot-scraper video` 命令，支持基于 YAML 脚本自动录制网页交互视频。该功能经过专门设计，以便人工智能编程代理在查阅帮助文档后能够轻松编写相应的语法。 该工具使自主编程代理能够通过录制其执行过程的视频，直观地展示和验证其基于网页的工作成果。它迎合了人工智能驱动的软件开发和工作流自动化中对多模态反馈回路日益增长的需求。 视频录制功能依赖于基于 YAML 的格式来描述一系列浏览器操作。它构建在现有的 shot-scraper 架构之上，该架构由 Playwright 浏览器自动化库提供支持。

rss · Simon Willison · Dec 13, 23:45

**背景**: Shot-scraper 是一个开源命令行工具，最初用于对网站进行自动化截图。它基于 Playwright 构建，允许开发者编写用于测试和文档的浏览器操作脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/shot-scraper">GitHub - simonw/ shot - scraper : A CLI utility for taking screenshots of...</a></li>
<li><a href="https://simonwillison.net/2022/Mar/10/shot-scraper/">shot - scraper : automated screenshots for documentation, built on...</a></li>

</ul>
</details>

**标签**: `#shot-scraper`, `#coding-agents`, `#automation`, `#cli`

---

<a id="item-12"></a>
## [谷歌调整 Gemini 4 提示词缓存计费](https://aistudio.google.com/docs/changelog) ⭐️ 7.0/10

谷歌宣布，自 2027 年 1 月 12 日起，所有 Gemini 4 模型的提示词缓存写入费将按对应服务档位基础输入价的 1.25 倍收取。 这一定价调整直接影响依赖大语言模型提示词缓存的开发者的 API 使用成本，并与行业内缓存输入的定价模式保持一致。开发者如果需要，可以提前选择不采用新规则。 缓存的默认有效期至少为 5 分钟，在此期间读取缓存按基础输入价的 5% 计费。只有被明确标记或存入缓存的部分才会适用这些特定的费率。

telegram · zaihuapd · Dec 15, 01:58

**背景**: 提示词缓存是一项存储请求前缀（如大型系统提示词或文档上下文）的功能，能使后续共享该前缀的调用以较低的输入费率计费。各大 AI 提供商通常会为缓存收取写入溢价，以管理存储和索引上下文的计算开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.apiyi.com/gpt-vs-claude-prompt-caching-pricing-comparison.html">GPT 与 Claude... - Apiyi.com Blog</a></li>
<li><a href="https://qcode.cc/prompt-caching-cost-2026">提 示 词 缓 存 价格 2026：Claude、GPT、DeepSeek 对比 | QCode.cc</a></li>
<li><a href="https://aiprimetech.io/zh/docs/guides/prompt-caching/">提 示 词 缓 存 — Anthropic API 文档 | AI Prime Tech</a></li>

</ul>
</details>

**标签**: `#Google`, `#Gemini`, `#AI 计费`, `#大语言模型`

---

<a id="item-13"></a>
## [美团发布 AI 浏览器 Tabbit 2.0](https://www.tabbit.com/) ⭐️ 7.0/10

美团正式发布了旗下 AI 浏览器 Tabbit 2.0，启用了中文名“页问”并同步推出全功能 Linux 版。新版本引入了基于 Codex CLI 的“本地任务模式”，允许用户在本地运行代码并处理大文件，而无需上传至云端。 这一发布将 AI 浏览器的功能扩展到了本地环境和开发者使用场景中，通过将敏感文件保留在用户的设备上来提供更好的隐私保护。通过支持 Linux 并引入自然语言创建应用的功能，它扩大了技术专业人员中的潜在用户群体。 该浏览器包含一个与 Codex CLI 集成的“本地任务模式”，用于直接在机器上执行本地代码和处理大文件。此外，“妙用”功能使用户能够用自然语言描述需求来构建桌面应用程序。

telegram · zaihuapd · Dec 15, 07:02

**背景**: AI 原生浏览器代表了一类将大语言模型直接集成到浏览体验中的新型网页导航工具，能够总结内容、与页面交互并自动化多步骤工作流程。Codex CLI 通常指基于终端的 AI 编程代理，可直接从命令行界面协助开发者完成编程任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Codex_CLI">Codex CLI</a></li>
<li><a href="https://www.tabbit.com/">页问浏览器 - AI 智能浏览器</a></li>

</ul>
</details>

**标签**: `#AI浏览器`, `#美团`, `#本地AI`, `#Linux`

---

<a id="item-14"></a>
## [微软宣布 Windows Insider 预览版停止支持传统 BIOS](https://blogs.windows.com/windows-insider/2026/12/14/announcing-new-builds-for-11-december-2026/) ⭐️ 7.0/10

微软宣布，自 2027 年 1 月初起，新发布的 Windows Insider 预览版将仅支持 UEFI 固件。使用传统 BIOS 的设备（包括第一代 Hyper-V 虚拟机）将不再收到新版推送，也无法启动新版。 这一改变标志着微软在操作系统层面正式淘汰传统 BIOS，并推动更广泛的硬件生态系统向现代 UEFI 标准过渡。它对老旧的物理和虚拟硬件配置产生了影响，要求用户升级或过渡到支持 UEFI 的环境来测试即将推出的功能。 已正式发布的 Windows 稳定版本完全不受此次过渡的影响。为了继续测试未来的预览版更新，用户必须确保使用的是支持 UEFI 启动的设备或第二代 Hyper-V 虚拟机。

telegram · zaihuapd · Dec 15, 16:18

**背景**: 传统 BIOS 是一种源于 20 世纪 70 年代的古老固件接口，用于初始化硬件并引导操作系统，但在现代计算中存在显著的局限性。统一可扩展固件接口（UEFI）是现代的替代方案，可提供更快的启动时间、增强的安全功能并支持更大的驱动器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/zh-cn/統一可延伸韌體介面">统一可扩展固件接口 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#Microsoft`, `#Windows`, `#UEFI`, `#BIOS`, `#Operating System`

---