---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> From 26 items, 11 important content pieces were selected

---

1. [OpenAI 呼吁为超级智能设定可调整能力上限](#item-1) ⭐️ 9.0/10
2. [👁️ 英伟达叫停对东南亚四国 AI 服务器出货  英伟达已要求主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器。](#item-2) ⭐️ 9.0/10
3. [DeepSeek 开源华为昇腾平台生产级推理代码](#item-3) ⭐️ 9.0/10
4. [Bob's Company](#item-4) ⭐️ 8.0/10
5. [Initial Assessment of Anthropic's Findings on Lattice Cryptography](#item-5) ⭐️ 8.0/10
6. [Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison](#item-6) ⭐️ 8.0/10
7. [Macquarie 词典评选 AI slop （垃圾）为 2025 年年度词汇 引发对社交媒体语言趋势的讨论  Macquarie 词典将“AI slop”评为](#item-7) ⭐️ 8.0/10
8. [SpaceX 计划明年将英伟达 Vera Rubin NVL72 送入太空，测试轨道 AI 计算  SpaceX 计划在 2027 年把一套英伟达 Vera R](#item-8) ⭐️ 8.0/10
9. [Best Buy Putting 4K UHD Discs Back on Store Shelves](#item-9) ⭐️ 7.0/10
10. [🤖 OpenAI 详细解释修复 GPT-6.2 计费消耗过少的错误，Astra 用量上限消耗将加快 40%，并提供重置卡一张  OpenAI 修复了 GPT-6](#item-10) ⭐️ 7.0/10
11. [字节跳动和腾讯占据中国用户超六成手机使用时长](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 呼吁为超级智能设定可调整能力上限](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 9.0/10

OpenAI 于 11 月 30 日提议，AI 开发者应共同制定可调整的安全标准和能力上限，以限制超级智能超越人类智能的程度。该框架要求开发者在跨越每个能力门槛前，必须证明已采取足够的安全措施。 这是领先 AI 开发公司 OpenAI 提出的一项重要政策提案，旨在解决超级智能安全和控制这一长期关键挑战。它呼吁制定行业标准和可调整的能力上限，可能对未来的 AI 发展和治理产生深远影响。 OpenAI 具体建议将模型困惑度（Perplexity）与其他评估相结合，以划定能力门槛，并指出模型能力越强，监测就越困难。因此，跨越第一道门槛的条件应重点考察模型能否得到有效监测。

telegram · zaihuapd · Dec 1, 02:54

**背景**: 模型困惑度（Perplexity）是衡量语言模型性能的核心指标，反映了模型在预测下一个词时的不确定性大小。困惑度越低，表示模型对下一个词的预测越有把握，性能越好；反之，困惑度越高则表明模型越不确定。OpenAI 提议将此指标与其他评估结合，用于划定高级 AI 模型的能力门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/1931003996212006958">语言模型中的困惑度Perplexity（PPL）是什么？ - 知乎</a></li>
<li><a href="https://blog.csdn.net/u013172930/article/details/145428394">困惑度（Perplexity）-CSDN博客</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#超级智能`, `#AI治理`, `#政策`, `#OpenAI`

---

<a id="item-2"></a>
## [👁️ 英伟达叫停对东南亚四国 AI 服务器出货  英伟达已要求主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器。](https://t.me/zaihuapd/45481) ⭐️ 9.0/10

英伟达已暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器，此举与美国新的出口管制措施有关，旨在阻止中国 AI 公司通过这些中转地获取先进芯片。

telegram · zaihuapd · Dec 1, 08:41

**标签**: `#AI硬件`, `#地缘政治`, `#供应链`, `#出口管制`, `#NVIDIA`

---

<a id="item-3"></a>
## [DeepSeek 开源华为昇腾平台生产级推理代码](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg) ⭐️ 9.0/10

DeepSeek 已开源其生产级推理代码 DeepInfer，该代码专为华为昇腾平台优化，并已成功承接 DeepSeek V4.1 Flash 的大规模线上流量。该系统在昇腾 950DT-PC16 UBL128 机型上，实现了平均输入长度 98K Tokens 时 P50 首字时延 277 ms，单流输出速度达 138 Tokens/s 的卓越性能。 此次开源对华为昇腾生态系统是重大贡献，它为在非 NVIDIA 硬件上部署大型语言模型（LLM）提供了高价值的生产级参考实现。这显著降低了 LLM 在昇腾平台上部署和优化的门槛，有助于推动 AI 行业内更广泛的采用和发展。 DeepInfer 的优化涵盖了核心算子、通信与内存管理、推理流程及任务调度，确保了高效率和高性能。具体而言，在昇腾 950DT-PC16 UBL128 机型上，它在平均输入长度 98K Tokens 的情况下，实现了 P50 首字时延 277 ms 和单流输出速度 138 Tokens/s，并按闲时价格折算单卡每小时收入为 118 元。

telegram · zaihuapd · Dec 1, 12:34

**背景**: DeepSeek 是一家以开发大型语言模型（LLM）而闻名的 AI 公司，例如其 DeepSeek V4.1 Flash 模型，这些模型在部署时需要大量的计算资源。华为昇腾是华为开发的一系列 AI 处理器和生态系统，旨在为人工智能工作负载提供高性能计算解决方案，是 NVIDIA 等主流 GPU 提供商的重要替代方案。LLM 推理是指使用训练好的大型语言模型根据新的输入数据生成预测或响应的过程，在生产环境中通常需要优化的软件和硬件来处理高吞吐量和低延迟。

**标签**: `#AI Inference`, `#Open Source`, `#Huawei Ascend`, `#LLM Optimization`, `#Production System`

---

<a id="item-4"></a>
## [Bob's Company](https://lucumr.pocoo.org/2026/11/28/bob/) ⭐️ 8.0/10

这篇文章可能讲述了一个公司在 AI 采用过程中遇到的问题，导致工程团队面临挑战，并引发了社区关于 AI 集成策略和潜在负面影响的深入讨论。

hackernews · BerislavLopac · Dec 1, 08:46

**标签**: `#AI采用`, `#组织影响`, `#软件管理`, `#商业策略`, `#工程文化`

---

<a id="item-5"></a>
## [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic's initial assessment of lattice cryptography confirms no improvement in classical or quantum attacks on mainstream unstructured lattice systems, and actually strengthens their theoretical post-quantum security, contrary to earlier rumors of a significant break.

hackernews · nwcs · Nov 30, 22:55

**标签**: `#Post-Quantum Cryptography`, `#Lattice Cryptography`, `#Cybersecurity`, `#Quantum Computing`, `#Cryptography`

---

<a id="item-6"></a>
## [Lenny's Podcast: Coding is solved—now what do we do? - Simon Willison](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 8.0/10

Simon Willison 在 Lenny's Podcast 上讨论了 AI 编码代理对软件工程的改变，并强调了经验丰富的工程师在理解构建内容、权衡、性能和安全等方面的持续重要性。

rss · Simon Willison · Nov 29, 23:58

**标签**: `#AI in Software Engineering`, `#Future of Work`, `#Software Engineering`, `#AI Agents`

---

<a id="item-7"></a>
## [Macquarie 词典评选 AI slop （垃圾）为 2025 年年度词汇 引发对社交媒体语言趋势的讨论  Macquarie 词典将“AI slop”评为](https://t.me/zaihuapd/45476) ⭐️ 8.0/10

Macquarie 词典将“AI slop”评为 2025 年年度词汇，凸显了人们对生成式 AI 产生的低质量内容及其对信息完整性和内容创作影响的普遍担忧。

telegram · zaihuapd · Dec 1, 06:01

**标签**: `#AI伦理`, `#生成式AI`, `#内容质量`, `#信息生态`, `#社会影响`

---

<a id="item-8"></a>
## [SpaceX 计划明年将英伟达 Vera Rubin NVL72 送入太空，测试轨道 AI 计算  SpaceX 计划在 2027 年把一套英伟达 Vera R](https://t.me/zaihuapd/45489) ⭐️ 8.0/10

SpaceX 计划在 2027 年将一套包含 72 颗 Rubin GPU 和 36 颗 Vera CPU 的英伟达 Vera Rubin NVL72 机架级 AI 系统送入轨道，以验证太空数据中心技术，并解决供电、散热和辐射防护等挑战。

telegram · zaihuapd · Dec 1, 13:46

**标签**: `#Space AI`, `#Orbital Computing`, `#AI Hardware`, `#SpaceX`, `#Space Technology`

---

<a id="item-9"></a>
## [Best Buy Putting 4K UHD Discs Back on Store Shelves](https://www.mediaplaynews.com/the-odyssey-was-not-a-one-off-best-buy-putting-4k-uhd-discs-back-on-store-shelves/) ⭐️ 7.0/10

百思买将重新在店内销售 4K UHD 光盘，这可能预示着消费者因对流媒体质量和内容可用性的不满，而重新倾向于实体媒体。

hackernews · kartik147 · Nov 30, 22:58

**标签**: `#媒体消费`, `#流媒体服务`, `#物理媒体`, `#消费者趋势`, `#零售`

---

<a id="item-10"></a>
## [🤖 OpenAI 详细解释修复 GPT-6.2 计费消耗过少的错误，Astra 用量上限消耗将加快 40%，并提供重置卡一张  OpenAI 修复了 GPT-6](https://t.me/zaihuapd/45478) ⭐️ 7.0/10

OpenAI 修复了 GPT-6.2 模型的计费错误，导致用户在 Astra 和 Sol 上的用量上限消耗分别加快 40%和 25%，但不会追溯扣除此前少算的费用。

telegram · zaihuapd · Dec 1, 06:47

**标签**: `#OpenAI`, `#GPT-6.2`, `#计费`, `#AI模型`, `#API使用`

---

<a id="item-11"></a>
## [字节跳动和腾讯占据中国用户超六成手机使用时长](https://www.163.com/dy/article/LD2MGTG20531M1CO.html?spss=dy_author) ⭐️ 7.0/10

QuestMobile 数据显示，截至 2026 年 9 月，字节跳动和腾讯合计占据中国用户超过六成的手机使用时长，其中字节系应用人均使用时长超过 3 小时，腾讯系约 2 小时，并指出字节跳动的 AI 产品豆包日活已近 2 亿。

telegram · zaihuapd · Dec 1, 08:06

**标签**: `#中国科技`, `#市场份额`, `#移动应用`, `#用户行为`, `#AI应用`

---