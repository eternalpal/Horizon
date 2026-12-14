---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> From 26 items, 9 important content pieces were selected

---

1. [面向 M4 Mac 与 Vulkan 1.4 的 Linux 发布](#item-1) ⭐️ 8.0/10
2. [GPT-6.3 Astra 在视频与 3D 建模方面表现惊艳](#item-2) ⭐️ 8.0/10
3. [特斯拉 FSD 有望本月在华获批](#item-3) ⭐️ 8.0/10
4. [DeepSeek-V4.1-Flash-1214 正式发布](#item-4) ⭐️ 8.0/10
5. [面向编码代理的 Shot-Scraper 视频录制功能](#item-5) ⭐️ 7.0/10
6. [Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12)](#item-6) ⭐️ 7.0/10
7. [微软大面积宕机致 Outlook 等服务中断](#item-7) ⭐️ 7.0/10
8. [努比亚 NaviX Ultra AI 手机获入网许可](#item-8) ⭐️ 7.0/10
9. [新能源汽车及节能车车船税政策调整](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [面向 M4 Mac 与 Vulkan 1.4 的 Linux 发布](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux 发布了对 M4 系列 Mac 的支持，集成了 Vulkan 1.4，并支持 3A 级游戏以及通过 USB-C 连接外接显示器。 该版本的发布扩展了现代 Apple Silicon 硬件上的开源操作系统功能，为用户提供了替代的软件途径和更好的游戏性能。它凸显了社区为 Linux 用户解放高端专有硬件而持续进行的共同努力。 该更新引入了 beatdropd 音频路径作为替代以往安全守护进程的内联数字信号处理（DSP）方案，同时为 M4 设备提供了全面的硬件功能集成。

hackernews · ADevWithAnIdea · Dec 13, 19:39

**背景**: Gravity Linux 是最初从 Asahi Linux 项目分叉出来的一个 Fedora 改编版，旨在为 Apple Silicon Mac 提供快速、现代的 Linux 桌面。在苹果定制处理器上运行 Linux 需要大量的逆向工程，以处理图形和音频架构等复杂的专有子系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan ... — Gravity Linux</a></li>
<li><a href="https://gravitylinux.org/">Gravity Linux — Linux for modern Apple Silicon Macs</a></li>

</ul>
</details>

**社区讨论**: 社区成员就 Gravity 的内联 DSP 音频架构与 Asahi 的方法进行了热烈讨论。虽然一些用户赞扬了在优质 Apple 硬件上实现完全开源软件（FOSS）系统所取得的进展，但另一些用户则强调了生态系统的协作性质以及将补丁合并到上游的重要性。

**标签**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Open Source`, `#Hardware`

---

<a id="item-2"></a>
## [GPT-6.3 Astra 在视频与 3D 建模方面表现惊艳](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

OpenAI 新发布的 GPT-6.3 Astra 在 2D 和 3D 动画及建模方面展现出令人印象深刻的能力。它没有依赖像已退役的 Sora 那样独立的视频模型，而是通过将代码生成与静态图像生成工具结合来实现这一点。 这突显了在 Sora 退役后用于视频创作的一种聪明的架构变通方案，利用先进的推理和编码能力来编排视觉资产。它展示了多模态 AI 模型如何通过程序控制动态合成复杂的媒体。 在实验中，Astra 使用 image_gen 工具创建参考图像，并成功执行了复杂的多步骤提示词。该模型甚至根据用户的隐藏记忆资料包含了一个个性化的彩蛋。

rss · Simon Willison · Dec 13, 22:16

**背景**: GPT-6.3 Astra 是 OpenAI 于 2026 年下半年发布的 GPT-6 模型系列的一部分，专为编码和研究等高要求的专业工作流程而设计。OpenAI 先前在今年早些时候退役了其专门的视频生成模型 Sora。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GPT_6_Astra">GPT 6 Astra</a></li>
<li><a href="https://flaviocopes.com/gpt-6-3-astra/">A deep dive into GPT - 6 . 3 Astra</a></li>
<li><a href="https://kie.ai/gpt-6-3-astra">GPT - 6 . 3 Astra API: 1.05M-Context Reasoning Model | Kie.ai</a></li>

</ul>
</details>

**标签**: `#AI`, `#OpenAI`, `#GPT-6.3 Astra`, `#3D Modeling`, `#Video Generation`

---

<a id="item-3"></a>
## [特斯拉 FSD 有望本月在华获批](https://t.me/zaihuapd/45758) ⭐️ 8.0/10

特斯拉 CEO 埃隆·马斯克在年度股东大会上宣布，FSD 监督版有望于本月获得中国监管部门批准。此外，他透露 FSD 全球付费用户已突破 170 万。 面对中国本土高阶智驾竞争的加剧，这一审批进展对特斯拉至关重要。在全球范围内推进 FSD 并获得监管许可，将对整个自动驾驶行业产生深远影响。 今年以来，FSD 监督版已在华针对 HW4 车型开展了受控试点，但尚未取得全面正式准入。马斯克还指出，欧盟全境的审批工作也在同步推进。

telegram · zaihuapd · Dec 14, 05:43

**背景**: 特斯拉的 FSD（完全自动驾驶）系统是一项旨在实现自动驾驶能力的高级驾驶辅助系统。硬件 4.0（HW4）作为特斯拉第四代自动驾驶硬件平台，在算力和传感器配置方面提供了显著提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/1932026036167620389">特斯拉HW4.0架构深度解析：软硬件解耦的创新实践</a></li>

</ul>
</details>

**标签**: `#特斯拉`, `#自动驾驶`, `#FSD`, `#人工智能`

---

<a id="item-4"></a>
## [DeepSeek-V4.1-Flash-1214 正式发布](https://api-docs.deepseek.com/zh-cn/updates/#deepseek-v41-flash-1214-%E6%9B%B4%E6%96%B0) ⭐️ 8.0/10

DeepSeek 正式发布了 DeepSeek-V4.1-Flash-1214，该模型通过英伟达和昇腾 950DT 联合训练。此次更新重点强化了模型作为智能体自主使用电脑执行长程复杂任务的能力。 这一发布标志着人工智能模型在桌面自动化实用化方面迈出了重要一步，允许用户将多步骤的电脑任务委派给后台智能体。它反映了整个行业从对话式聊天机器人向自主工作流执行者转变的更广泛趋势。 在获得相应权限并给出明确指令的情况下，该模型能够在后台操作电脑、读取屏幕信息并完成一系列操作目标。这是 Flash 系列的最新迭代升级。

telegram · zaihuapd · Dec 14, 11:45

**背景**: 人工智能智能体（Agent）是指能够感知环境、做出决策并自主执行多步骤任务以实现特定用户目标的系统。大语言模型的最新进展使得这些智能体能够像人类用户一样与图形用户界面进行交互。

**标签**: `#DeepSeek`, `#AI Agent`, `#大模型更新`, `#人工智能`

---

<a id="item-5"></a>
## [面向编码代理的 Shot-Scraper 视频录制功能](https://simonwillison.net/2026/Dec/13/shot-scraper-video/) ⭐️ 7.0/10

Simon Willison 在其命令行工具 shot-scraper 中发布了 shot-scraper video 命令，以帮助 AI 代理录制网页工作流程的视频。该工具使用 YAML 配置格式来执行和录制网页上的一系列自动化操作。 这一功能为 AI 编码代理提供了一种直观记录和验证其网页工作成果的原生方式。通过启用自动屏幕录制，开发人员可以轻松审查代理在执行过程中完成了什么。 shot-scraper video 命令的设计使得 AI 代理能够通过读取帮助输出来轻松掌握其语法。它构建在现有的 shot-scraper 实用工具基础之上，该工具可从终端自动化浏览器交互。

rss · Simon Willison · Dec 13, 23:45

**背景**: Shot-scraper 是由 Simon Willison 创建的一个开源命令行工具，用于自动化截屏和与网页交互。它通常用于网页抓取、测试以及通过配置文件生成视觉文档。

**标签**: `#shot-scraper`, `#coding-agents`, `#automation`, `#CLI`

---

<a id="item-6"></a>
## [Sign in with Bluesky for Datasette, plus an introduction to Datasette permissions (Advent Day 12)](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison 推出了新的 datasette-auth-atproto 插件，允许用户使用 Bluesky 或其他 AT 协议身份直接登录 Datasette。

rss · Simon Willison · Dec 12, 23:54

**标签**: `#Datasette`, `#Bluesky`, `#Authentication`, `#AT Protocol`, `#Plugin`

---

<a id="item-7"></a>
## [微软大面积宕机致 Outlook 等服务中断](https://t.me/zaihuapd/45749) ⭐️ 7.0/10

微软于周四发生大面积宕机，影响了 Microsoft 365、Outlook 和 Teams 等核心服务，追踪网站显示约有 13 万用户报告 Outlook 出现问题。微软确认故障主要涉及 Exchange Online，并正在加紧调查和恢复服务。 核心云基础设施的大面积中断影响了全球数百万企业用户，凸显了日常商业运营对云服务提供商的高度依赖。这一事件凸显了集中式云生态系统中固有的系统性风险。 微软最初将连接问题归因于多地区基础设施负载过高，随后确认部分服务器意外不可用加重了剩余基础设施的负担。到下午晚些时候，该公司表示已通过替代健康检查方法恢复了部分服务器。

telegram · zaihuapd · Dec 14, 00:59

**背景**: Exchange Online 是由微软托管的基于云的电子邮件服务，作为 Microsoft 365 办公套件的核心组件，提供企业电子邮件、日历和任务管理功能。健康检查是负载均衡器和分布式系统用来持续监控后端服务器运行状态并将流量引导离开故障节点的自动化机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/microsoft-365/exchange/exchange-online">Exchange Online – Hosted Email for Business - microsoft.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Exchange_Online">Exchange Online</a></li>

</ul>
</details>

**标签**: `#Microsoft`, `#Cloud Computing`, `#Outage`, `#Infrastructure`

---

<a id="item-8"></a>
## [努比亚 NaviX Ultra AI 手机获入网许可](https://t.me/zaihuapd/45759) ⭐️ 7.0/10

努比亚与字节跳动联合打造的全球首款 AI 智能体手机 NaviX Ultra（豆包手机二代）已获入网许可，并计划于 9 月上市销售。该机搭载豆包手机助手，提供蓝境、幻梦、黑色、白色四款配色。 这一进展标志着大模型在移动终端的落地取得实质性进展，推动手机 AI 从“功能叠加”走向“原生智能体”。它凸显了硬件制造商与 AI 平台开发商之间日益紧密的商业合作。 其内置的“努比亚豆包手机大模型”已于 7 月 8 日完成生成式 AI 服务备案，成为首批完成手机端侧大模型备案的终端产品。

telegram · zaihuapd · Dec 14, 06:22

**背景**: 生成式 AI 服务备案是向公众部署大语言模型的监管要求。手机智能体代表了从传统的基于云端的聊天机器人向能够主动执行任务的深度集成操作系统助手的转变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://post.smzdm.com/p/am9mmnqz/">实测5款 AI ...</a></li>
<li><a href="https://post.smzdm.com/p/a26op32q/">AI 手 机 和普通 手 机 到底差在哪？ 看完这篇就明白了_ 手 机 _什么值得买</a></li>

</ul>
</details>

**标签**: `#人工智能`, `#智能手机`, `#大模型`, `#字节跳动`, `#努比亚`

---

<a id="item-9"></a>
## [新能源汽车及节能车车船税政策调整](https://t.me/zaihuapd/45764) ⭐️ 7.0/10

自 2027 年 1 月 1 日起，中国将取消对纯电动商用车、插电式（含增程式）混合动力汽车以及燃料电池商用车的车船税免征政策，同时取消节能汽车减半征收车船税的政策。 这一政策调整标志着中国汽车税收制度在新能源汽车走向成熟之际的转变，旨在随着高端混动和商用车广泛普及而促进税收公平。 官方数据显示，2025 年插混/增程乘用车平均售价已达 21.8 万元，部分车型甚至超过百万元。无论是纳税人新取得还是公告实施前已取得的上述车辆，均须按规定依法缴纳车船税。

telegram · zaihuapd · Dec 14, 09:34

**背景**: 车船税是对在中国境内行驶的车辆和船舶征收的一种财产税。此前，为了扶持初期的新能源汽车产业，中国对新能源及节能汽车提供了广泛的免税和减税优惠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202607/content_7074231.htm">关于调整节能汽车、新能源汽车车船税优惠政策的公告_国务院部门文件_...</a></li>
<li><a href="https://news.qq.com/rain/a/20260706A02E0F00">2027年起插混也要交车船税了：同样开10年，燃油车比纯电车多交5万</a></li>

</ul>
</details>

**标签**: `#新能源汽车`, `#车船税`, `#政策法规`, `#汽车工业`, `#财税政策`

---