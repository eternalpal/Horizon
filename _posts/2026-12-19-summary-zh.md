---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> From 37 items, 17 important content pieces were selected

---

1. [Meta 发布 Muse Glimmer 1.5](#item-1) ⭐️ 9.0/10
2. [CockroachDB 宣布转向闭源](#item-2) ⭐️ 9.0/10
3. [LongCat-2.5 发布：1.6 万亿参数原生多模态模型](#item-3) ⭐️ 9.0/10
4. [Anthropic 的 Rattle 解析器漏洞](#item-4) ⭐️ 8.0/10
5. [安娜档案种子群优化项目](#item-5) ⭐️ 8.0/10
6. [Redis 确认 GitHub 账户遭黑客入侵](#item-6) ⭐️ 8.0/10
7. [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](#item-7) ⭐️ 8.0/10
8. [Claude Code 上线语音对话功能](#item-8) ⭐️ 8.0/10
9. [华为 2026 年营收目标及昇腾出货量](#item-9) ⭐️ 8.0/10
10. [密码学研究者呼吁开放 AI 模型用于漏洞研究](#item-10) ⭐️ 8.0/10
11. [英伟达要求核查下游云端客户](#item-11) ⭐️ 8.0/10
12. [DeepSeek 开放 Security 模型 API 申请](#item-12) ⭐️ 8.0/10
13. [Grok Build 云端智能体新增 macOS 虚拟机](#item-13) ⭐️ 8.0/10
14. [将开放数据导入 Datasette](#item-14) ⭐️ 7.0/10
15. [许杭谈 AI 设计心智模式转变](#item-15) ⭐️ 7.0/10
16. [Datasette Paper 插件发布](#item-16) ⭐️ 7.0/10
17. [工信部等三部门联合调查有关车辆刹车踏板支架断裂问题  针对网络反映的“尊界 V800 汽车刹车踏板支架断裂问题”，工业和信息化部、中央网信办、市场监管总局高度重](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Meta 发布 Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer) ⭐️ 9.0/10

Meta 发布了开源权重模型 Muse Glimmer 1.5，这是一个拥有 30B 稠密参数架构的模型，已在 Hugging Face 上线。相比 1.0 版本，该更新在复杂编程、推理以及视觉转代码任务上带来了巨大提升。 这一发布扩大了功能强大的开源权重模型的普及范围，使其能够处理复杂的编码挑战并实现高效的 Token 使用。它为开发者提供了一个针对复杂任务优化的强大本地模型，无需依赖专有云端 API。 Muse Glimmer 1.5 30B 是一个稠密模型，其基准测试性能颇具竞争力，且每个任务消耗的 Token 数量明显少于某些混合专家（MoE）替代方案。不过，用户指出它在某些硬件上运行较慢，其图像转 HTML 的能力仍有待完善。

hackernews · giancarlostoro · Dec 18, 21:24

**背景**: 开源权重 AI 模型允许开发者在其自己的硬件上本地下载、运行和微调大语言模型，而不是依赖外部 API 服务。稠密模型在生成每个 Token 时都会使用其所有参数，这通常能提供稳定的一致性，但需要大量的内存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta -models/ Muse - Glimmer -30B · Hugging Face</a></li>
<li><a href="https://unsloth.ai/docs/models/muse-glimmer">Learn how to run the new Muse Glimmer 30B model from Meta .</a></li>
<li><a href="https://ollama.com/library/muse-glimmer">muse - glimmer</a></li>

</ul>
</details>

**社区讨论**: 社区成员赞扬 Muse Glimmer 1.5 具有令人印象深刻的低 Token 推理能力以及在小众编码提示上的出色表现。虽然有人指出它在 M1 Mac 等消费级硬件上可能运行较慢且图像转 HTML 渲染比较基础，但另一些人强调了它与更大的混合专家模型相比的效率优势。

**标签**: `#AI`, `#Machine Learning`, `#Open Source`, `#LLM`, `#Meta`

---

<a id="item-2"></a>
## [CockroachDB 宣布转向闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 9.0/10

Cockroach Labs 宣布 CockroachDB 未来的新版本将转为闭源，不再采用源码可见（source-available）模式。这标志着该公司在许可和分发策略上发生了重大转变。 这一决定反映了更广泛的行业趋势，即数据库公司修改其开源或源码可见许可证，以保护自身商业利益免受云服务商的冲击。它对依赖透明代码进行审计、安全检查和社区驱动维护的企业用户和开发者产生了深远影响。 历史上，CockroachDB 自 2019 年起一直采用源码可见条款，较旧版本最终会转为 Apache-v2 许可证。转向闭源阻止了公众对代码的检查，并可能加速受影响组织对社区分支（fork）的采用。

hackernews · aghuang · Dec 18, 20:50

**背景**: CockroachDB 是由 Cockroach Labs 开发的分布式 SQL 数据库管理系统，提供高可用性并兼容 PostgreSQL 网络协议。多年来，许多数据库公司调整了其开源策略，以防止大型云服务商在不回馈社区的情况下将其软件商业化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/CockroachDB">CockroachDB</a></li>
<li><a href="https://grokipedia.com/page/CockroachDB">CockroachDB</a></li>

</ul>
</details>

**社区讨论**: 社区成员讨论了这一公告的战略时机，以及由 Cloudflare 和 Oxide 等公司维护的现有分支的可行性。一些评论者还探讨了人工智能工具是否会削弱闭源“通过混淆实现的安全性”的效用。

**标签**: `#CockroachDB`, `#Open Source`, `#Database`, `#Licensing`, `#Business Strategy`

---

<a id="item-3"></a>
## [LongCat-2.5 发布：1.6 万亿参数原生多模态模型](https://t.me/zaihuapd/45869) ⭐️ 9.0/10

LongCat 团队发布了 LongCat-2.5，这是一个总参数达 1.6 万亿、每 token 激活约 480 亿的原生多模态模型，专为长程 agent 任务和视觉编程而设计。该模型在 LongCat-2.0 的基础上强化了视觉理解与 agentic coding 能力。 这一大规模发布代表了原生多模态领域的重大技术进展，它将复杂的视觉信号与语言模型相结合，以应对高级的 agent 工作流。开发者和研究人员可以利用其增强的视觉编程能力来完成复杂的自动化任务。 该模型将视觉信号编码为多级离散 token，并与文本进行统一处理。目前官方网站已开放试用并接入 API，但 GitHub 与 HuggingFace 版本尚未开放。

telegram · zaihuapd · Dec 18, 17:04

**背景**: 原生多模态模型从底层设计开始就旨在单一的统一架构中处理文本和图像等多种数据模态，而不是将独立模型拼凑在一起。agentic coding 和长程 agent 任务指的是能够自主执行扩展的、多步骤的软件开发或问题解决工作流的人工智能系统。

**标签**: `#多模态模型`, `#人工智能`, `#大语言模型`, `#Agent`

---

<a id="item-4"></a>
## [Anthropic 的 Rattle 解析器漏洞](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 8.0/10

一篇文章分析了 Anthropic 经过形式化验证的 Rattle 解析器中的三个漏洞，引发了关于软件验证的广泛讨论。 它突显了软件工程中形式化验证的实际局限性与规范挑战，影响了开发人员对严格正确性的看法。 发现的问题暴露了旨在通过形式化方法获得高可靠性的解析器中的漏洞。

hackernews · modulovalue · Dec 18, 23:17

**背景**: 形式化验证是根据某种形式化规范证明或证伪系统底层算法正确性的行为。Rattle 是与 Anthropic 相关的一个解析器，利用形式化验证技术来确保正确性。

**社区讨论**: 社区成员讨论了与数学证明相比，软件正确性规范通常具有主观性且容易出错。评论者还指出，前端编译器和解析器通常包含可能仍会失效的受信任组件。

**标签**: `#Formal Verification`, `#Parser`, `#Security`, `#Anthropic`, `#Software Engineering`

---

<a id="item-5"></a>
## [安娜档案种子群优化项目](https://project-elyx.github.io/ATor/) ⭐️ 8.0/10

Elyx 项目发布了 ATor，这是一个旨在分析和优化安娜档案（Anna's Archive）数据 BitTorrent 种子群健康状况的工具。 该工具通过帮助用户识别和做种脆弱的文件，解决了关键的数字保存挑战，从而确保了对现代亚历山大图书馆的长期访问。 社区成员构建了诸如 seedkeeper 等配套工具（用于在 seedbox 上自动对濒危种子做种的 Go 命令行工具）以及用于离线搜索的 Swarmholler。

hackernews · rendx · Dec 18, 18:06

**背景**: 安娜档案是一个针对图书和论文的大型开源影子图书馆和搜索引擎。由于其庞大的规模，它严重依赖点对点 BitTorrent 种子群来进行数据分发和长期归档。

**社区讨论**: 评论者热情地分享了改进方案、分支更新以及关于利用廉价 seedbox 来分担种子负载的实用建议。用户还建议将“死亡”种子类别重新命名，以反映未做种的文件可能仍然部分可用的情况。

**标签**: `#BitTorrent`, `#Data Archiving`, `#Open Source`, `#Community`

---

<a id="item-6"></a>
## [Redis 确认 GitHub 账户遭黑客入侵](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis 官方确认其 GitHub 账户遭黑客入侵，并影响了软件包签名密钥。这一安全事件引发了业界对软件供应链完整性的广泛关注。 该事件突显了各大科技组织在 CI/CD 流水线和凭证管理中持续存在的脆弱性。它强调了在发布软件包和部署基础设施时，迫切需要更强大的身份验证实践。 此次泄露涉及开发者的 GitHub 账户被黑客入侵，进而影响了用于 Redis 软件包的签名密钥。开发者们报告称，由于公钥的更改，服务器构建脚本出现了一些问题。

hackernews · MadrasThorn · Dec 18, 20:56

**背景**: 软件包签名密钥是维护人员用来签署软件版本的密码学密钥，可确保用户下载的是真实且未被篡改的代码。CI/CD 流水线自动化了软件的构建、测试和部署，因此安全的凭证管理对于防止供应链攻击至关重要。

**社区讨论**: 社区成员对 CI/CD 中凭证所面临的持续风险表示担忧，并质疑多个开发者账户是如何被攻破的。许多评论者建议，为发布软件包等敏感操作实施双重验证或二次授权，应成为行业标准。

**标签**: `#Redis`, `#GitHub`, `#Cybersecurity`, `#CI/CD`, `#Supply Chain Security`

---

<a id="item-7"></a>
## [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

开发者在单个 RTX 3090 显卡上使用 chonk.cpp 项目实现了 Mistral 5 Nano (95B) 模型每秒超百 token 的高效推理。

hackernews · V3sr · Dec 18, 19:57

**标签**: `#LLM`, `#AI Inference`, `#Hardware Optimization`, `#Open Source`, `#Mistral`

---

<a id="item-8"></a>
## [Claude Code 上线语音对话功能](https://t.me/zaihuapd/45857) ⭐️ 8.0/10

12 月 15 日，Anthropic 宣布 Claude Code 网页版和桌面版正式支持语音对话功能。用户可以通过点击“与 Claude 对话”来下达语音指令、修改代码并接收进度汇报。 这次更新显着提升了 AI 辅助编程的交互体验，通过解放双手的编码方式简化了开发工作流。它凸显了多模态功能正在加速融入软件开发工具的行业趋势。 该功能目前以 Beta 形式向 Pro、Max、Ultra 和 Team 套餐用户开放，支持云端和本地会话。官方演示表明，Claude 能够主动执行任务并汇报测试结果。

telegram · zaihuapd · Dec 18, 08:19

**背景**: Claude Code 是由 Anthropic 开发的 AI 编程助手，旨在帮助开发者在其工作流中编写、审查和修改代码。语音交互功能的加入弥补了传统聊天界面与沉浸式对话编程之间的差距。

**标签**: `#Claude Code`, `#Anthropic`, `#AI编程助手`, `#语音交互`

---

<a id="item-9"></a>
## [华为 2026 年营收目标及昇腾出货量](https://t.me/zaihuapd/45859) ⭐️ 8.0/10

华为轮值董事长徐直军在 2026 全球核心供应伙伴大会上宣布，公司 2026 年营收有望首次突破 1 万亿元人民币。此外，华为昇腾 AI 芯片的发货量已突破百万大关，表现超出年初预期。 这一里程碑凸显了华为在面对外部压力时强大的财务韧性以及其国内 AI 硬件生态的快速规模化。昇腾芯片预计将进行快速迭代，这也凸显了全球及中国 AI 加速器市场日益激烈的竞争。 徐直军预计，未来 5 年昇腾有望实现 10 倍增长，芯片将接近每年更新一代，每代算力实现翻倍。目前，昇腾的发货量已正式突破百万大关。

telegram · zaihuapd · Dec 18, 10:37

**背景**: 华为昇腾计算产业是基于自主研发的昇腾处理器和 Atlas 计算框架构建的 AI 计算基础设施，旨在提供强劲的国产算力。这些 AI 芯片作为中国市场的重要替代方案，正广泛支持大模型训练和推理工作负载。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=I98VTbSwdZ8">DeepSeek摆擂， 华 为 迎战英伟达！ 中国AI... - YouTube</a></li>
<li><a href="https://www.zaobao.com.sg/news/china/story20250421-6221101">华 为 据报推出新晶 片 昇 腾 920 或取代英伟达H20 | 联合早报</a></li>
<li><a href="https://m-robo.datayes.com/feed/detail?id=376625">910C渐近： 华 为 昇 腾 计算产业及供应商全景梳理</a></li>

</ul>
</details>

**标签**: `#华为`, `#昇腾芯片`, `#人工智能`, `#硬件驱动`, `#产业经济`

---

<a id="item-10"></a>
## [密码学研究者呼吁开放 AI 模型用于漏洞研究](https://t.me/zaihuapd/45860) ⭐️ 8.0/10

12 月 11 日，一批密码学研究者发表联名声明，呼吁 Anthropic 和 OpenAI 调整政策，向密码学界开放前沿 AI 模型用于查找密码算法弱点。研究者指出，限制防御方进行研究而攻击者可利用其他模型，反而使防御方处于劣势。 这一进展凸显了 AI 安全限制与密码学安全研究实际需求之间的日益紧张关系。如果恶意攻击者能够绕过限制，而正规密码学专家却无法使用先进的 AI 工具，这可能会无意中削弱全球的加密防御能力。 此前，Anthropic 和 OpenAI 在发现 AI 暴露出常用密码学系统的缺陷后，限制了模型在相关安全研究中的应用。研究者强调，在适当的安全护栏下提供受控访问对于保护数字基础设施至关重要。

telegram · zaihuapd · Dec 18, 11:28

**背景**: 人们正越来越多地探索 Claude 和 GPT 等先进 AI 模型在代码分析和漏洞检测（包括密码学系统）方面的能力。然而，由于对潜在滥用的担忧以及来自监管机构的潜在压力，AI 公司暂停或限制了该领域的 AI 驱动型密码学研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://juejin.cn/post/7667756207138816051">Anthropic用Claude...</a></li>
<li><a href="https://docs.pingcode.com/ask/198196.html">有 研 究 机器学习等 算 法 在 密 码 学领域应用的吗 – PingCode</a></li>
<li><a href="https://www.cls.cn/detail/2554250">AI或将攻破加 密 体系？ 美国安局拟出台限制新规，多家巨头叫停 研 究</a></li>

</ul>
</details>

**标签**: `#密码学`, `#AI安全`, `#Anthropic`, `#OpenAI`, `#漏洞研究`

---

<a id="item-11"></a>
## [英伟达要求核查下游云端客户](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 8.0/10

英伟达已指示租用其 AI 芯片的云服务商核查下游算力用户，并上报疑似违反出口管制的行为。这项政策出台紧随美国针对远程访问先进 AI 芯片的新限制规则于 11 月 19 日生效之后。 这一进展凸显了硬件制造商在监控全球 AI 基础设施分发和使用方面面临日益沉重的监管压力。它强调了在防止敏感技术通过多层云端租用流向受限实体时所面临的巨大合规挑战。 云服务商必须保留核查记录并在被要求时提供，以应对间接访问的担忧。然而，英伟达首席执行官黄仁勋此前作证称，芯片制造商几乎不可能追踪到芯片在数层下游之后最终由谁使用。

telegram · zaihuapd · Dec 18, 14:24

**背景**: 美国出口管制不断收紧，旨在限制外国竞争对手获取高性能计算能力。随着监管范围从直接硬件销售扩大到远程云访问，科技巨头面临着复杂的供应链追踪要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=WLPBxfKEHkU">黄仁勋回来了，但游戏规则已经变了 | 英伟达 | GPU... - YouTube</a></li>
<li><a href="https://juejin.cn/post/7665472376558944283">Kimi K3风波：白宫指控 Moonshot 非法窃取 Fable...</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#Export Controls`, `#AI Chips`, `#Geopolitics`

---

<a id="item-12"></a>
## [DeepSeek 开放 Security 模型 API 申请](https://t.me/zaihuapd/45870) ⭐️ 8.0/10

DeepSeek 开放了 deepseek-flash-security 模型的 API 申请，对企业设置了严格门槛，要求实缴注册资本原则上不低于 1000 万元，并通过审核后缴纳 10 万元保证金。其调用价格与标准 deepseek-flash 相同，单账号总并发上限为 5000。 这一高门槛体现了头部 AI 厂商在企业级应用中采取的严苛合规与风险管控策略，旨在防止滥用并落实实名制。这为具备敏感能力的强大 AI 模型的商业分发开创了新的先例。 申请方必须说明如何落实实名制，若出现账号外借或转售等违规行为，DeepSeek 有权扣除保证金或撤销许可。此外，该模型的思维链推理过程经过了加密处理。

telegram · zaihuapd · Dec 18, 17:24

**背景**: 大语言模型通常依赖思维链推理，在给出最终答案前生成中间步骤以解决复杂问题。保护和加密这些推理过程已成为 AI 提供商防止模型被提取和核心逻辑泄露的关键重点。

**标签**: `#DeepSeek`, `#API`, `#AI安全`, `#大模型`

---

<a id="item-13"></a>
## [Grok Build 云端智能体新增 macOS 虚拟机](https://x.com/build/status/2133990381687918854) ⭐️ 8.0/10

Grok Build 推出了处于测试阶段的 macOS 虚拟机，允许云端 AI 智能体在 Xcode 中构建和测试 iOS 应用。在 Grok 4.7 High Fast 的驱动下，智能体可以执行完整的工作流，包括模拟器测试以及为拉取请求生成演示视频。 此更新标志着 AI 智能体向 macOS 和 iOS 开发等专业操作系统生态系统的大幅扩展。它表明自主智能体正在超越基础文本生成，能够处理复杂的端到端软件工程任务。 在官方演示中，AI 智能体通过 Xcode 和模拟器成功构建并验证了一个免运费结账流程。该功能目前处于测试阶段，并在平台上与其他操作系统的支持并行运行。

telegram · zaihuapd · Dec 19, 03:34

**背景**: Grok Build 是由 xAI 开发的智能编程工具，旨在通过深度推理将自然语言提示转化为可用于生产的原型。Grok 4.7 High Fast 是一个强大的大语言模型版本，经过优化以应对复杂的代码库和终端任务，并具有更高的推理能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_Build">Grok Build</a></li>
<li><a href="https://grokipedia.com/page/Grok_Build">Grok Build</a></li>

</ul>
</details>

**标签**: `#AI Agents`, `#macOS`, `#Xcode`, `#iOS Development`, `#Cloud Computing`

---

<a id="item-14"></a>
## [将开放数据导入 Datasette](https://simonwillison.net/2026/Dec/18/search-open-data-portals/) ⭐️ 7.0/10

Simon Willison 针对 Datasette 节日系列发布了两个新插件：用于导入 CSV、TSV 和 JSON 数据的 datasette-import-from-url，以及用于搜索 Socrata 政府门户网站的 datasette-open-data-search。 这些工具极大地简化了在轻量级数据探索环境中发现和分析公共政府数据集的过程。它们降低了记者、研究人员和数据工程师处理开放数据的门槛。 open-data-search 插件会预先填充导入表单以无缝启动数据注入，并且这两个插件都可以直接在浏览器中使用 Datasette Lite 进行测试。

rss · Simon Willison · Dec 18, 21:31

**背景**: Datasette 是由 Simon Willison 创建的一个用于探索和发布数据的开源多功能工具。Socrata 是一个广泛使用的平台，为政府开放数据门户提供支持，使公众能够访问大量的公民数据集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Datasette">Datasette</a></li>
<li><a href="https://apispine.com/socrata">Socrata – Open Data Platform for Government Transparency · apispine</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Open Data`, `#Python`, `#Data Engineering`

---

<a id="item-15"></a>
## [许杭谈 AI 设计心智模式转变](https://simonwillison.net/2026/Dec/18/hang-xu/) ⭐️ 7.0/10

西蒙·威利森（Simon Willison）转发并探讨了许杭的观点，指出 AI 设计工具颠覆了传统产品开发流程，从一开始的广泛复杂逐步精简。设计者的角色从传统的“建造者”转变为“解构者”，主要任务是决定移除 AI 生成的哪些冗余功能。 这突显了人类创作者与生成式 AI 及编码智能体交互方式的根本转变，即从“做加法”的创造转向“做减法”的筛选。理解这种心智模式的转变有助于产品团队调整工作流，以最大化 AI 驱动开发的效率。 分享的梗图对比了瀑布流、敏捷开发和 AI 开发模型，展示了 AI 如何瞬间生成塞满冗余功能、过度设计的初始产品，并需要系统性地进行裁剪。这说明 AI 擅长发散式生成，而精简与打磨则依赖于人类的监督。

rss · Simon Willison · Dec 18, 08:03

**背景**: 传统的软件开发通常依赖于构建最小可行性产品（MVP），并根据需求逐步扩大规模，这在敏捷开发方法中尤为常见。相比之下，生成式 AI 工具可以瞬间产生大量的输出，从而迫使工作流转变为裁剪不需要的元素，而不是从头开始构建。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.aliyun.com/article/1334912">敏 捷 开 发 发 展和优缺点 1-阿里云 开 发 者社区</a></li>

</ul>
</details>

**标签**: `#AI`, `#Product Design`, `#Software Development`, `#UX`

---

<a id="item-16"></a>
## [Datasette Paper 插件发布](https://simonwillison.net/2026/Dec/17/datasette-paper/) ⭐️ 7.0/10

Alex Garcia 发布了 Datasette Paper 插件，直接在 Datasette 内部实现了多用户协作的 Markdown 文档编辑。用户可以在文档中嵌入过滤后的表格，并通过斜杠命令运行自定义 SQL 查询。 该插件弥合了静态文本笔记与动态数据探索之间的鸿沟，使团队能够在同一个地方构建交互式的数据驱动报告。它增强了 Datasette 作为数据分析与共享综合工具的实用性。 该插件支持多位作者同时编辑，并允许自定义嵌入，例如由 Leaflet 驱动的特定数据库行的地图视图。演示展示了与地震数据集的集成，以便在文本旁边可视化地理数据。

rss · Simon Willison · Dec 17, 21:14

**背景**: Datasette 是由 Simon Willison 创建的一个开源多功能工具，用于探索和发布数据，能轻松将 SQLite 数据库转换为交互式 Web 应用程序。Datasette Advent 是一个系列活动，在节日到来前的每一天重点介绍新功能、插件和用例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/simonw/datasette">GitHub - simonw/ datasette : An open source multi-tool for exploring and...</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Markdown`, `#Collaboration`, `#SQL`, `#Open Source`

---

<a id="item-17"></a>
## [工信部等三部门联合调查有关车辆刹车踏板支架断裂问题  针对网络反映的“尊界 V800 汽车刹车踏板支架断裂问题”，工业和信息化部、中央网信办、市场监管总局高度重](https://t.me/zaihuapd/45872) ⭐️ 7.0/10

中国工信部等三部门针对尊界 V800 汽车刹车踏板支架断裂问题成立联合调查组开展核查，车企表示全力配合。

telegram · zaihuapd · Dec 19, 01:10

**标签**: `#汽车安全`, `#新能源汽车`, `#行业监管`, `#尊界汽车`

---