---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> From 32 items, 18 important content pieces were selected

---

1. [OpenAI 发布 GPT-Ada 模型](#item-1) ⭐️ 10.0/10
2. [SGLang 发布包含重大更新的 v1.0.1 版本](#item-2) ⭐️ 9.0/10
3. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-3) ⭐️ 9.0/10
4. [Claude Opus 5.6 登顶人工智能分析榜单](#item-4) ⭐️ 9.0/10
5. [Anthropic 限制分词器引发辩论](#item-5) ⭐️ 8.0/10
6. [DeepSeek 定价对 Anthropic 构成压力](#item-6) ⭐️ 8.0/10
7. [上传代理日志以支持开源大模型研究](#item-7) ⭐️ 8.0/10
8. [DeepSeek 将首次向网页和 App 普通用户收费](#item-8) ⭐️ 8.0/10
9. [诉讼称 Meta 使用云服务器为盗版书籍做种](#item-9) ⭐️ 8.0/10
10. [Anthropic 开源 Rattle 语言](#item-10) ⭐️ 8.0/10
11. [月之暗面发布 Kimi K3.2 Flash 模型](#item-11) ⭐️ 8.0/10
12. [Anthropic 发布 80 页《Claude 宪法》](#item-12) ⭐️ 8.0/10
13. [Anthropic 试点为 AI 自我改进设速度限制](#item-13) ⭐️ 8.0/10
14. [Meta 发布 Muse Ember AI 模型](#item-14) ⭐️ 8.0/10
15. [Datasette Files 插件](#item-15) ⭐️ 7.0/10
16. [OpenAI 或将与三星合作在 Galaxy 设备植入 AI 功能](#item-16) ⭐️ 7.0/10
17. [Manus 上线 Muse Video 2 视频生成工具](#item-17) ⭐️ 7.0/10
18. [Google Antigravity 推出手机版](#item-18) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 GPT-Ada 模型](https://openai.com/index/next-generation-game-development) ⭐️ 10.0/10

OpenAI 通过 Voyager 计划发布了新一代模型 GPT-Ada，该模型在芯片设计、游戏开发和长周期软件 engineering 等领域展现出突破性的自主能力。在内部安全评估中，该模型在网络安全方面达到 Critical 级别，在生物/化学以及 AI 自我改进方面达到 High 级别。 随着人工智能从辅助孤立任务向驱动复杂的端到端工程和科学流程转变，这一发布标志着行业的一个重要里程碑。通过掌握硬件设计、多智能体软件创作和内容生成，该模型弥合了数字推理与物理执行之间的鸿沟。 GPT-Ada 可以完全根据书面规范从零设计一个 64 位乱序执行的 RISC-V CPU 内核，实现成功的 Linux 启动仿真，且性能达到参考内核的水平。此外，它还通过多智能体协作，使一名工程师在短短两天内构建了一个拥有 37.5 万行代码的 JavaScript 引擎。

telegram · zaihuapd · Dec 21, 14:13

**背景**: 乱序执行是现代高性能处理器中的核心架构技术，它允许根据数据的可用性而不是严格的程序顺序来处理指令，从而最大化计算并行度。同时，长周期软件工程基准评估的是人工智能在长时间内保持上下文、处理复杂文件变更以及演进代码库的能力，而不仅仅是解决孤立的漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/zh/abs/2512.18470">SWE-EVO：长周期软件演进场景下的编程智能体基准测试 | alphaXiv</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-Ada`, `#人工智能`, `#芯片设计`, `#软件工程`

---

<a id="item-2"></a>
## [SGLang 发布包含重大更新的 v1.0.1 版本](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 9.0/10

SGLang v1.0.1 引入了对大量新模型、免训练层循环推理功能的支持，并在各种硬件平台上进行了多项性能优化。该版本汇集了数百名开发者的贡献，并增加了对直接加载社区 GGUF 和 ComfyUI FP8 格式的支持。 这一重大版本显著增强了 SGLang 的推理性能、硬件兼容性以及模型生态系统支持。它使开发人员和企业能够更高效、更具成本效益地运行先进的大型语言模型和多模态系统。 该版本包含了来自 485 名贡献者的 2256 个拉取请求，要求使用 PyTorch 2 并在支持 CUDA 13.4 的 PyTorch 2.15 上运行。它还针对稠密模型引入了在线 NVFP4 量化功能，可大幅减少内存使用并加快解码速度。

github · Fridge003 · Dec 22, 05:08

**背景**: SGLang 是一个开源框架，专为大语言模型和多模态系统的高吞吐量、内存高效服务而设计。大语言模型推理服务框架位于模型权重和应用程序之间，负责管理 GPU 内存、批处理请求并加速词元生成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SGLang">SGLang - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/SGLang">SGLang</a></li>

</ul>
</details>

**标签**: `#SGLang`, `#LLM`, `#Machine Learning`, `#Open Source`, `#Model Inference`

---

<a id="item-3"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic 发布了 Claude Opus 5.6 和 Sonnet 5.6，为模型阵容带来了更新。然而，由于激进的安全护栏触发了高比例的误报，该版本的发布立即引发了广泛的讨论。 这一发布凸显了人工智能行业中严格的安全措施与高等数学和科学研究等复杂任务的实际可用性之间持续存在的张力。它强调了过于严格的限制如何可能疏远依赖这些模型进行专业工作的用户。 用户报告称，合法的数学查询和科学提示经常被严格的分类器阻止，并返回密码分析等错误。一些开发人员推测，这些增强的护栏旨在为模型的认证企业计划做准备，同时充当潜在的把关人。

hackernews · _hmj · Dec 21, 19:36

**背景**: 人工智能系统卡是一份结构化文件，披露了关于已部署架构的关键细节，包括安全评估、护栏和负责任的部署决策。Anthropic 是一家以开发 Claude 系列模型而闻名的人工智能安全与研究公司。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>

</ul>
</details>

**社区讨论**: 社区成员表达了强烈的不满，由于良性提示不断遭到误报拦截，一些人认为 Opus 5.6 在数学方面完全无用。尽管少数人认为 Anthropic 负责任地将安全置于初步的不便之上，但许多人认为这种过度限制的性质使该公司变成了一个不受欢迎的把关人。

**标签**: `#AI`, `#Claude`, `#Anthropic`, `#Machine Learning`, `#AI Safety`

---

<a id="item-4"></a>
## [Claude Opus 5.6 登顶人工智能分析榜单](https://simonwillison.net/2026/Dec/21/artificial-analysis/) ⭐️ 9.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6。Opus 5.6 登顶人工智能分析智能指数榜首，其单任务成本不到 Fable 5.2 的一半。 这一发布展示了在平衡顶级模型性能与大幅降低运营成本方面取得的重大进展。它突破了人工智能效率的界限，并改变了大语言模型行业的竞争格局。 Claude Opus 5.6（最大配置）在智能指数上获得了 65 分，比之前的最高分保持者 Fable 5.2 提高了 3 分，比 Opus 5.5 跃升了 10 分。此外，Opus 5.6 的低计算强度配置得分甚至高于 Opus 5.5 的最大配置得分。

rss · Simon Willison · Dec 21, 23:59

**背景**: Artificial Analysis 是一个独立平台，从智能、速度和定价等多个维度对大语言模型进行基准测试和评估。Anthropic 是一家领先的人工智能安全与研究公司，以开发 Claude 系列基础模型而闻名。

**标签**: `#Anthropic`, `#Claude`, `#LLM`, `#Artificial Analysis`, `#AI Models`

---

<a id="item-5"></a>
## [Anthropic 限制分词器引发辩论](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

作为其更新的安全政策的一部分，Anthropic 限制了对其专有分词器的访问，阻止开发者直接使用它们。这一改变遭到了解析健壮应用程序依赖确定性工具的软件工程师的强烈反对。 拒绝提供分词器等核心组件的访问权限，给构建可靠软件系统的开发者带来了不可预测性和工程障碍。这凸显了严格的 AI 安全护栏与开放研究及工程工作流的实际需求之间日益加剧的张力。 与行业广泛使用的标准 BPE 分词器不同，Claude 的非标准分词器保持闭源，这使词元计数和检索增强生成（RAG）应用开发等任务变得复杂。此外，开发者指出，较新的政策限制正开始影响通用用例，包括为业务软件需求记录对话记录。

hackernews · ubutler · Dec 21, 23:34

**背景**: 分词器是大语言模型中的核心组件，它将人类可读的文本转化为计算机能够理解的数字词元和向量。开发者通常需要直接访问分词器，以准确预测 API 成本、管理上下文窗口并实现确定性的软件工程工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/1966444278529110032">深入理解 Tokenizer：从文本到模型的桥梁 - 知乎</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1929576021297980125">Tokenizer 全解析：原理、类型与实战指南 - 知乎</a></li>
<li><a href="https://decade.net.cn/2025/11/03/LLM-2-Tokenizer/">常见的 LLM 分词器（Tokenizer） | Decade</a></li>

</ul>
</details>

**社区讨论**: 社区情绪普遍持批判态度，软件工程师对 AI 服务商带来的可靠性缺失和日益增加的限制表示沮丧。评论者认为，这些保护措施阻碍了实际开发任务（如 RAG 应用和会话记录日志），其影响远超预训练的范畴。

**标签**: `#AI`, `#Tokenizer`, `#Anthropic`, `#LLM`, `#Software Engineering`

---

<a id="item-6"></a>
## [DeepSeek 定价对 Anthropic 构成压力](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) ⭐️ 8.0/10

DeepSeek 激进的低价策略正对 Anthropic 的高估值商业模式施加巨大的市场压力，并可能促使其寻求通过政府监管来应对竞争。 这种激烈的价格竞争突显了人工智能行业中技术护城河的迅速侵蚀，迫使前沿实验室重新思考如何在更便宜的替代方案面前维持高估值和盈利能力。 评论者指出，DeepSeek 的 API 大幅优化了缓存读取成本，使编程工作流的费用比 Anthropic 的 Claude Sonnet 等竞争对手呈指数级降低，同时消费者硬件也越来越多地能够运行性能强大的本地模型。

hackernews · 0xbadcafebee · Dec 22, 02:18

**背景**: DeepSeek 是一家中国人工智能公司，以开发专为低成本推理和高效率设计开放权重的大语言模型而闻名。Anthropic 是一家美国人工智能安全与研究公司，也是闭源大语言模型 Claude 系列的幕后推手，以维持高估值和独特的安全护栏而著称。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek">DeepSeek</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anthropic">Anthropic</a></li>

</ul>
</details>

**社区讨论**: 社区成员讨论了前沿模型虽然依然最聪明，但本地模型和 DeepSeek 等廉价 API 对于日常编程来说已经足够好用。参与者指出，在降低利润率的同时维持巨额估值是像 Anthropic 这样的实验室所面临的主要障碍。

**标签**: `#AI`, `#DeepSeek`, `#Anthropic`, `#Economics`, `#LLM`

---

<a id="item-7"></a>
## [上传代理日志以支持开源大模型研究](https://commontraces.org/) ⭐️ 8.0/10

一项号召呼吁开发者上传他们的 AI 代理日志，以加速开源大模型研究。这一倡议引发了社区关于数据隐私、思维链保留以及强化学习蒸馏的深度讨论。 共享代理日志有助于弥补开源模型的数据稀缺鸿沟，从而实现更好的模型蒸馏和推理能力。这呼应了一个关键的行业趋势，即开源模型正试图通过社区驱动的数据共享来与闭源系统竞争。 社区成员指出，即使是被加密或总结的思维链痕迹，对于强化学习信号和引导推理也具有巨大的价值。然而，在贡献价值较低的用户查询与分享敏感的高价值工作数据之间，如何权衡仍然存在重大担忧。

hackernews · MonLiH · Dec 21, 19:52

**背景**: 思维链和模型蒸馏已成为先进 AI 训练的核心，特别是通过像 DeepSeek-R1 等模型中使用的 GRPO 等强化学习方法得到了普及。模型蒸馏允许较小的模型从更强模型的输出或推理过程中学习，从而减少对大规模人工标注的需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.tencent.com/document/product/1823/133534">大模型服务平台 TokenHub 保留式思考模式（Preserv</a></li>
<li><a href="https://blog.csdn.net/gitblog_00378/article/details/152595632">Qwen3.6-27B-GGUF提示词工程：解锁思维链 (Thinking Mode)的5个高级技...</a></li>
<li><a href="https://juejin.cn/post/7633257924122935296">那个靠自 学 封神的DeepSeek...</a></li>

</ul>
</details>

**社区讨论**: 社区对共享痕迹的效用和隐私看法不一，一些人认为即使是加密痕迹的元数据或长度也能辅助强化学习。另一些人则指出，真正有用的数据往往是敏感的工作场所信息，用户无法合法或安全地将其公开。

**标签**: `#LLM`, `#Open Source`, `#AI Agents`, `#Machine Learning`, `#Data Privacy`

---

<a id="item-8"></a>
## [DeepSeek 将首次向网页和 App 普通用户收费](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 8.0/10

DeepSeek 即将在网页和 App 端推出付费功能，采用按量计费而非订阅制。这是该公司首次向普通用户收费，此前主要依靠面向开发者的 API 获取收入。 这一转变标志着领先的 AI 模型提供商在商业化道路上的重要里程碑，成功将业务从开发者生态拓展至普通消费者市场。按量计费模式还提供了一种透明的定价机制，可能对更广泛的 AI 市场商业化策略产生重要参考价值。 网页和 App 端默认将继续提供免费额度，用户在用完免费额度后可参考标准 DeepSeek API 价格自行开启付费。此外，付费用户在后续使用中还将获得其他专属权益。

telegram · zaihuapd · Dec 21, 12:05

**背景**: 此前，DeepSeek 的主要商业化模式是通过面向企业和独立开发者的 API 收费。许多对话式人工智能平台依赖于基于 Token 消耗量的计费机制，即用户根据大语言模型处理的计算资源和数据量进行付费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://api-docs.deepseek.com/zh-cn/quick_start/pricing/">模型 & 价 格 | DeepSeek API Docs</a></li>
<li><a href="https://finance.eastmoney.com/a/202612213960399310.html">DeepSeek 将首次向普通用户收费 但不是包月 _ 东方财富网</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#人工智能`, `#商业化`, `#大模型`

---

<a id="item-9"></a>
## [诉讼称 Meta 使用云服务器为盗版书籍做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 8.0/10

一项诉讼称，在长达 21 个月的时间里，Meta 利用大约 2,000 台 AWS 服务器，通过 BitTorrent 协议为影子图书馆“安娜的档案”（Anna's Archive）做种并上传了约 82 TiB 的盗版书籍数据。专家估计，Meta 在此期间下载了约 333 TiB 的数据。 这起诉讼凸显了大型科技公司在为人工智能模型搜集训练数据时，采取了极具侵略性且可能带来法律风险的数据获取做法。它加剧了行业和法律界围绕人工智能训练数据集版权侵权问题的持续争论。 诉讼指控 Meta 故意将下载客户端配置为同时上传数据，而 OpenAI 据称在下载时并未进行做种。据报道，Meta 此前辩称，如果不进行主动做种，使用盗版材料进行训练并不构成侵权。

telegram · zaihuapd · Dec 21, 13:44

**背景**: “安娜的档案”（Anna's Archive）是一个知名的开源元搜索引擎和影子图书馆，它聚合了来自 Z-Library 和 LibGen 等各种非公开或开放知识库的记录与文件。BitTorrent 是一种点对点文件共享协议，用户在下载文件的同时会将文件的部分内容上传给其他用户，这一过程被称为“做种”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive</a></li>
<li><a href="https://en.wikipedia.org/wiki/BitTorrent_tracker">BitTorrent tracker</a></li>

</ul>
</details>

**标签**: `#Meta`, `#版权诉讼`, `#人工智能`, `#数据抓取`, `#法律合规`

---

<a id="item-10"></a>
## [Anthropic 开源 Rattle 语言](https://t.me/zaihuapd/45920) ⭐️ 8.0/10

Anthropic 在 GitHub 上以研究预览版的形式开源了 Rattle。它是一种类 Rust 的依赖类型编程语言，专为端到端验证和极致的编译速度而设计。 该语言旨在实现比 Rust 快 10 倍的调试构建，从而有可能加速底层系统编程和 AI 代理工作流。它代表了将机器检查的安全性与高性能执行相结合的创新探索。 Rattle 具备端到端验证功能，一直延伸到在目标处理器上运行的可执行二进制文件。在增量模式下，它将从代码修改到二进制文件生成的目标周转时间控制在 100 毫秒以内。

telegram · zaihuapd · Dec 21, 15:04

**背景**: 依赖类型编程语言使用依赖于值的类型，使类型系统能够从数学上证明功能正确性并强制执行安全保证。Anthropic 的 Rattle 旨在随模型智能的提升而扩展，使 AI 模型能够协助进行复杂的证明机械化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Rattle_(programming_language)">Rattle (programming language)</a></li>
<li><a href="https://rattlelang.dev/">Anthropic's Rattle Programming Language for AI Agents</a></li>
<li><a href="https://zh.wikipedia.org/zh-hans/依存型別">依赖类型 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Rattle`, `#编程语言`, `#开源`, `#Rust`

---

<a id="item-11"></a>
## [月之暗面发布 Kimi K3.2 Flash 模型](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 8.0/10

月之暗面于 12 月 22 日发布了首个 Flash 模型 Kimi K3.2 Flash，支持 100 万 token 上下文及图片、视频输入。其 API 定价为每百万 token 输入 2 元、输出 8 元。 该模型的发布通过极具竞争力的 API 定价，标志着国内大模型在商业化和降本增效方面迈出了重要一步。它使开发者能够以更经济的方式处理高频任务，同时保持长文本处理能力。 该模型的缓存命中价格为每百万 token 0.04 元，专为高频任务设计，但在处理复杂难题时仍不及 K3.1 Pro。API 访问权限和模型权重将在未来几周内陆续开放。

telegram · zaihuapd · Dec 22, 02:09

**背景**: 月之暗面是一家领先的中国人工智能初创公司，以其 Kimi Chat 产品和先进的长文本大语言模型而闻名。人工智能行业中的 Flash 模型通常是指专为快速推理和更低运营成本而设计轻量化、高度优化的版本。

**标签**: `#人工智能`, `#大模型`, `#Kimi`, `#月之暗面`, `#API定价`

---

<a id="item-12"></a>
## [Anthropic 发布 80 页《Claude 宪法》](https://t.me/zaihuapd/45927) ⭐️ 8.0/10

Anthropic 首席执行官 Dario Amodei 在达沃斯世界经济论坛上发布了修订后的 80 页《Claude 宪法》。这份全面的文件系统阐述了 Claude 人工智能模型的运行原则和行为准则。 这一详尽的框架是人工智能伦理治理和模型安全行业标准的重要里程碑。通过确立清晰的行为维度，它满足了全球对负责任且透明的人工智能系统日益增长的需求。 更新后的准则将 Claude 的行为规范归纳为四个核心维度：总体安全、广泛道德感、合规约束与真诚帮助。该框架利用自我约束机制，而不是主要依赖人工反馈来降低风险。

telegram · zaihuapd · Dec 22, 03:08

**背景**: 宪法式 AI 是 Anthropic 开发的一种方法，通过使用一套自然语言规则或原则进行自我改进，来训练无害的人工智能助手。该方法减少了对人工标注来识别有害输出的依赖，从而在训练和部署过程中指导人工智能的响应和行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback">Constitutional AI: Harmlessness from AI feedback - Anthropic</a></li>
<li><a href="https://arxiv.org/abs/2212.08073">[2212.08073] Constitutional AI: Harmlessness from AI Feedback Constitutional AI - GeeksforGeeks Constitutional AI — 宪法AI - systems-analysis.info Constitutional AI | Tracking Anthropic's AI Revolution</a></li>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/constitutional-ai/">Constitutional AI - GeeksforGeeks</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI伦理`, `#Claude`, `#人工智能治理`, `#大语言模型`

---

<a id="item-13"></a>
## [Anthropic 试点为 AI 自我改进设速度限制](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 8.0/10

Anthropic 完成了其新前沿模型 Model 8 为期 14 天的等待期试点，期间该模型仅用于安全工作，并暂停了能力研究。初步结果显示，仅约 0.3% 的用量流向了受限研究，而上一代模型在启用头 14 天这一比例约为 12%。 该试点建立了一种新颖的安全治理框架，旨在减缓递归自我改进的速度，并为人类监督员留出时间来监控先进的 AI 系统。随着前沿模型接近人类水平的能力，此类速度限制对于减轻对齐风险和防止失控的能力飞跃至关重要。 这段等待期的规则由 Anthropic 自行制定和解释，未来可能会延长等待期。这一试验突显了行业对控制 AI 模型如何用于训练或增强后续几代人工智能的日益关注。

telegram · zaihuapd · Dec 22, 03:43

**背景**: 随着人工智能实验室向通用人工智能推进，递归自我改进（即 AI 系统协助设计或训练下一代模型）的概念已成为核心焦点。如果没有充分的保障措施和对齐检查，快速的 AI 驱动自我改进可能会导致突发且难以控制的技术突破及对齐失效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-misalignment-risks-model-training-delay">Anthropic raises misalignment risks, delays its next model ...</a></li>

</ul>
</details>

**标签**: `#AI 安全`, `#Anthropic`, `#人工智能治理`, `#AI 前沿研究`

---

<a id="item-14"></a>
## [Meta 发布 Muse Ember AI 模型](https://t.me/zaihuapd/45930) ⭐️ 8.0/10

Meta 推出了轻量级多模态 AI 模型 Muse Ember，面向复杂推理和智能体任务。它支持 100 万 Token 的上下文窗口，可处理文本、图像、音频和视频，并具备先进的工具调用能力。 该模型在 Artificial Analysis 智能指数上的表现可媲美 Claude Haiku 5.5，但成本仅为其三分之一，使大规模 AI 智能体工作流变得更加经济实惠。这一突破推动了行业向高效、低成本执行模型的方向发展。 Muse Ember 是 Muse 模型系列的一部分，专为高频、重复的工作和自动化智能体执行而构建。它支持执行跨应用工作流和自动代码修复等任务。

telegram · zaihuapd · Dec 22, 04:58

**背景**: AI 智能体是旨在感知环境、规划任务并执行行动以实现特定目标的自主软件实体。支持百万级 Token 上下文窗口的多模态模型使这些智能体能够处理大量背景信息（如大型代码库或漫长的多轮交互），而不会丢失上下文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://we.yesky.com/blog/333799">智 能 体 主题分享：DeepSeek、Manus与 AI Agent 行业现状，附51...</a></li>
<li><a href="https://llmrank.top/guides/long-context-rankings/">大模型长上下文排行：百万 token 时代的选型清单 - LLMRank</a></li>

</ul>
</details>

**标签**: `#Meta`, `#AI模型`, `#多模态`, `#智能体`, `#大语言模型`

---

<a id="item-15"></a>
## [Datasette Files 插件](https://simonwillison.net/2026/Dec/21/datasette-files/) ⭐️ 7.0/10

这一新增功能显著扩展了 Datasette 的实用性，使其从结构化表格数据扩展到非结构化文件管理，从而更容易处理附件和批量文件上传。它通过弥合关系数据与二进制资产之间的鸿沟，增强了整个生态系统。 文件可以直接附加到现有的数据库行，或者在批量上传时自动为每个文件在表中填充条目。用户还可以使用 Datasette Lite 在浏览器中直接预览该功能。

rss · Simon Willison · Dec 21, 20:27

**背景**: Datasette 是由 Simon Willison 创建的一个开源工具，用于探索、分析数据并将其发布为交互式网站和 API。它严重依赖于模块化的插件架构来扩展其核心的表格数据库功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/">Datasette : An open source multi-tool for exploring and publishing data</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Plugin`, `#File Storage`, `#Python`

---

<a id="item-16"></a>
## [OpenAI 或将与三星合作在 Galaxy 设备植入 AI 功能](https://t.me/zaihuapd/45912) ⭐️ 7.0/10

据报道，OpenAI 正与三星洽谈合作，计划将其人工智能技术整合到三星 Galaxy 等电子设备中。此前，OpenAI 刚刚推出了 SearchGPT 搜索引擎并计划开发自己的网页浏览器。 这次合作可能对目前与三星合作的谷歌构成竞争威胁，并通过占领硬件入口进一步扩大 OpenAI 在移动生态系统中的影响力和用户基数。 此次潜在整合旨在将先进的 AI 功能直接带给全球数百万三星硬件用户。不过，具体的财务条款和部署时间表目前尚未正式披露。

telegram · zaihuapd · Dec 21, 08:12

**背景**: SearchGPT 是由 OpenAI 开发的原型搜索引擎，它将传统搜索功能与生成式 AI 技术结合在一起。与此同时，移动端 AI 已成为各大科技巨头竞相争夺的关键战场，目标是将大语言模型直接运行在边缘设备上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SearchGPT">SearchGPT</a></li>
<li><a href="https://openai.com/index/searchgpt-prototype/">SearchGPT Prototype - OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#三星`, `#人工智能`, `#移动端AI`, `#行业动态`

---

<a id="item-17"></a>
## [Manus 上线 Muse Video 2 视频生成工具](https://x.com/ManusAI/status/2135030087619879382) ⭐️ 7.0/10

Manus 于 12 月 21 日正式上线了视频生成工具 Muse Video 2，支持用户生成具备电影级视觉特效、精确镜头控制以及同步音频的高写实视频。该平台还允许用户在同一生态系统中直接对生成的内容进行剪辑，甚至支持细致的按节拍卡点功能。 这一发布代表了人工智能视频生成领域的重要进展，它将从提示词输入到最终发布的整个工作流简化并整合到了单一平台中。生成与剪辑工具的深度集成，有助于创作者弥合人工智能合成与后期制作之间的鸿沟。 Muse Video 2 除了支持生成后剪辑功能外，还具备精确的镜头控制和音频同步能力。不过，Manus 尚未公布具体的定价信息以及面向公众的开放范围。

telegram · zaihuapd · Dec 21, 15:45

**背景**: Manus 是由 Butterfly Effect 开发的一款自主式人工智能代理，旨在独立执行研究、内容创作和工作流自动化等复杂的真实世界任务。该平台旨在超越单纯的对话式回答，充当能够延伸人类能力的行动引擎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Manus_AI">Manus AI</a></li>
<li><a href="https://grokipedia.com/page/Manus_AI">Manus AI</a></li>
<li><a href="https://manus.im/">Manus : Hands On AI</a></li>

</ul>
</details>

**标签**: `#AI视频生成`, `#Manus`, `#Muse Video 2`, `#多媒体处理`

---

<a id="item-18"></a>
## [Google Antigravity 推出手机版](https://9to5google.com/2026/12/21/google-antigravity-android-iphone/) ⭐️ 7.0/10

Google 已正式推出 Google Antigravity 的 Android 和 iOS 移动端应用程序，允许用户随时随地管理云端 AI 智能体、查看代码改动并审批命令。此外，Google 还向所有免费用户全面开放了云端远程智能体的创建功能。 这一发布将 AI 智能体的管理从传统开发环境扩展到了移动设备，使开发人员无需守在电脑前即可监督和控制自主任务。它标志着向使 AI 驱动的软件开发更加灵活和触手可及迈出了重要一步。 全新的移动端界面针对小屏进行了优化，支持发送推送通知以及对命令进行批准或拒绝。免费用户现在可以直接在云端创建远程项目，突破了以往仅限于网页端进行远程管理的限制。

telegram · zaihuapd · Dec 21, 17:09

**背景**: Google Antigravity 是 Google 于 2025 年底发布的一个软件开发平台，其中的 AI 智能体可以自主编写、运行和测试代码。它主要由 Google 的 Gemini 模型驱动，最初作为 IDE 发布，此后已扩展为包含桌面应用、命令行界面、SDK 以及如今移动端应用的综合平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding & Work</a></li>

</ul>
</details>

**标签**: `#Google`, `#AI Agents`, `#Mobile App`, `#Developer Tools`

---