---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> From 28 items, 18 important content pieces were selected

---

1. [代码驱动的 AI 插画比传统图像模型更具编辑优势](#item-1) ⭐️ 9.0/10
2. [《我的世界》Java 版发现高危 RCE 漏洞](#item-2) ⭐️ 9.0/10
3. [澳洲法院裁定苹果须向第三方应用商店开放 iPhone  澳大利亚联邦法院裁定，苹果须从 2027 年 3 月 1 日起允许澳区 iPhone 用户通过第三方应用](#item-3) ⭐️ 9.0/10
4. [头部 AI 实验室或找到破解 RSA 加密的算法](#item-4) ⭐️ 9.0/10
5. [Wine 11.0 正式发布，完整支持 WoW64 架构并引入 Linux 内核 NTSync  Wine 发布 11.0 稳定版，完成新的 WoW64 架构，](#item-5) ⭐️ 9.0/10
6. [PocketBase has moved off GitHub](#item-6) ⭐️ 8.0/10
7. [理解复杂系统：挑战与脆弱性](#item-7) ⭐️ 8.0/10
8. [Gmail "Send as" ends January 2027](#item-8) ⭐️ 8.0/10
9. [任正非称美国制裁促华为自立，请《纽约时报》向特朗普转达感谢](#item-9) ⭐️ 8.0/10
10. [✈️ Durov 提醒 iOS 用户更新到最新系统](#item-10) ⭐️ 8.0/10
11. [📱 微软推进以 Windows 内置驱动取代部分第三方驱动](#item-11) ⭐️ 8.0/10
12. [🤖 Anthropic 披露会暗中削弱模型研发请求，约占 0.03% 流量  Anthropic 今年 6 月发布的 Claude Mythos 5 与 Fab](#item-12) ⭐️ 8.0/10
13. [《黑神话：悟空》制作人冯骥：AI 或加剧内容产业两极分化](#item-13) ⭐️ 8.0/10
14. [谷歌要求 AI 代理经 MCP 而非 REST API 接入 Workspace](#item-14) ⭐️ 8.0/10
15. [Show HN: I made a tiny live replica of SFO](#item-15) ⭐️ 7.0/10
16. [Computer Disease (2020)](#item-16) ⭐️ 7.0/10
17. [datasette-charts 0.4a0](#item-17) ⭐️ 7.0/10
18. [Open Minis 因含可执行代码被 App Store 下架，今后或仅发 IPA](#item-18) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [代码驱动的 AI 插画比传统图像模型更具编辑优势](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 9.0/10

2026 年下半年发布的前沿大型语言模型（LLM），例如 Gemini 4 Neon，在视觉推理和创意设计方面表现出色，能够生成由代码（如 SVG）定义的图像。这种方法相比传统的文本输入、图像输出模型，提供了卓越的编辑性和控制力。 这一进展有望通过对 AI 生成的视觉内容提供前所未有的控制和可编辑性，彻底改变设计工作流程，解决了当前文本到图像模型的主要局限性。它促使设计范式向迭代的、代码驱动的方向转变，使用户和 AI 都能精确地优化视觉效果。 文章展示了 Gemini 4 Neon 生成复杂 SVG 海报的能力，甚至能进行网络搜索以获取准确数据，其关键优势在于输出内容可以在标准设计软件中或直接通过代码进行完全编辑。迭代过程中一个值得注意的限制是 AI Studio 不渲染 SVG，需要外部协助来检测视觉错误。

rss · Simon Willison · Nov 28, 17:45

**背景**: 大型语言模型（LLM）是经过海量文本数据训练的先进人工智能程序，能够理解和生成类似人类的文本，新版本正日益具备视觉推理和代码生成能力。可伸缩矢量图形（SVG）是一种基于 XML 的矢量图像格式，它使用数学描述来定义二维图形，使其能够无限缩放而不会出现像素化，并且可以通过代码或专业软件轻松编辑。

**标签**: `#AI设计`, `#代码生成`, `#多模态AI`, `#生成式AI`, `#SVG`

---

<a id="item-2"></a>
## [《我的世界》Java 版发现高危 RCE 漏洞](https://t.me/zaihuapd/45413) ⭐️ 9.0/10

一个名为“minecraft2shell”的高危远程代码执行（RCE）漏洞于 11 月 22 日被公开，影响《我的世界》Java 版 1.20.5 至 1.21.10 版本以及 26.1 至 26.4 快照版本。攻击者可通过服务器资源包中的特制 TrueType 字体，在 Windows 客户端上执行任意代码。 此漏洞至关重要，因为它允许在数百万玩《我的世界》Java 版的 Windows 客户端上执行任意代码，对用户构成重大安全风险。由于 Mojang 尚未发布官方补丁，玩家目前通过涉及资源包的复杂攻击向量面临潜在的系统入侵风险。 “minecraft2shell”漏洞具体利用特制 TrueType 字体触发 FreeType 2.14.3 或更早版本中的原生越界写漏洞，该漏洞存在于《我的世界》Java 版 26.3 Windows 客户端使用的 Mojang lwjgl-freetype 3.4.3 库中。1.20.4 及更早版本以及基岩版明确不受此漏洞影响。

telegram · zaihuapd · Nov 27, 18:04

**背景**: 远程代码执行（RCE）是一种严重的软件漏洞，允许攻击者在目标机器上远程执行任意命令或代码。越界写是一种内存损坏漏洞，指程序尝试将数据写入超出缓冲区分配边界的区域，这可能导致程序崩溃、异常行为，甚至在严重情况下导致任意代码执行。

**标签**: `#网络安全`, `#漏洞`, `#RCE`, `#Minecraft`, `#游戏安全`

---

<a id="item-3"></a>
## [澳洲法院裁定苹果须向第三方应用商店开放 iPhone  澳大利亚联邦法院裁定，苹果须从 2027 年 3 月 1 日起允许澳区 iPhone 用户通过第三方应用](https://t.me/zaihuapd/45419) ⭐️ 9.0/10

澳大利亚联邦法院裁定苹果必须从 2027 年起允许澳区 iPhone 用户通过第三方应用商店安装应用并使用替代支付方式，此举源于 Epic 的反垄断诉讼，并可能对全球科技行业产生深远影响。

telegram · zaihuapd · Nov 28, 07:00

**标签**: `#反垄断`, `#苹果`, `#iOS`, `#应用商店`, `#法律裁决`

---

<a id="item-4"></a>
## [头部 AI 实验室或找到破解 RSA 加密的算法](https://www.nature.com/articles/d41586-026-03875-6) ⭐️ 9.0/10

未经证实的传闻称，头部 AI 实验室可能已发现一种能在多项式时间内破解 RSA 等公钥密码体系的算法，这一消息由《自然》杂志报道并引发了计算机科学家的广泛讨论，若属实将是网络安全领域的重大突破。

telegram · zaihuapd · Nov 28, 16:41

**标签**: `#AI`, `#密码学`, `#网络安全`, `#算法`, `#突破`

---

<a id="item-5"></a>
## [Wine 11.0 正式发布，完整支持 WoW64 架构并引入 Linux 内核 NTSync  Wine 发布 11.0 稳定版，完成新的 WoW64 架构，](https://t.me/zaihuapd/45428) ⭐️ 9.0/10

Wine 11.0 稳定版正式发布，通过完整的 WoW64 架构支持、Linux 内核 NTSync 模块以及图形栈更新，显著提升了 Windows 应用在 Linux 上的兼容性和性能。

telegram · zaihuapd · Nov 29, 04:21

**标签**: `#Wine`, `#Linux`, `#兼容层`, `#系统软件`, `#游戏`

---

<a id="item-6"></a>
## [PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 8.0/10

PocketBase, a popular backend-as-a-service, has moved its primary hosting from GitHub to BugStage, a custom Git forge developed by its maintainer, sparking a Hacker News discussion about self-hosting, alternative platforms, and project sustainability.

hackernews · p2detar · Nov 28, 22:12

**标签**: `#Open Source`, `#Git Hosting`, `#Self-hosting`, `#Developer Tools`, `#Community Discussion`

---

<a id="item-7"></a>
## [理解复杂系统：挑战与脆弱性](https://blog.jsbarretto.com/post/understanding) ⭐️ 8.0/10

该文章探讨了现代系统日益增长的复杂性以及理解和维护这些系统所固有的挑战，强调了对系统脆弱性和潜在知识流失的担忧。 这个话题对软件工程和系统可靠性至关重要，因为现代基础设施日益增长的复杂性对社会稳定和修复关键服务的能力构成了重大风险。 讨论强调了现实世界中系统中断的例子，例如影响 FAA 和达美航空的事件，以说明复杂系统的脆弱性以及‘修复机制本身也需要修复’的观点。

hackernews · notfried · Nov 28, 21:41

**社区讨论**: 社区普遍认同对系统复杂性日益增长及其潜在社会风险的担忧，并引用近期系统中断作为证据。然而，一些评论者质疑世界是否曾被个体完全理解的前提，而另一些人则将其与关于何为‘真正’技术理解的历史辩论联系起来。

**标签**: `#系统复杂性`, `#可靠性`, `#软件工程`, `#知识管理`, `#社会影响`

---

<a id="item-8"></a>
## [Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 8.0/10

Gmail 将于 2027 年 1 月起停止对第三方电子邮件地址的“Send as”功能支持，迫使许多用户重新评估其电子邮件管理策略。

hackernews · tombakerbuilds · Nov 28, 20:07

**标签**: `#Email Service`, `#Google Policy`, `#User Experience`, `#Digital Communication`, `#Gmail`

---

<a id="item-9"></a>
## [任正非称美国制裁促华为自立，请《纽约时报》向特朗普转达感谢](https://thenextweb.com/news/ren-zhengfei-huawei-trump-thanks-nyt-interview) ⭐️ 8.0/10

华为创始人任正非在接受《纽约时报》采访时表示，美国制裁促使华为和中国走向自立，并请该报向特朗普转达感谢，同时预测中国最终将在芯片领域超越美国。

telegram · zaihuapd · Nov 27, 16:35

**标签**: `#地缘政治`, `#科技产业`, `#华为`, `#半导体`, `#中美关系`

---

<a id="item-10"></a>
## [✈️ Durov 提醒 iOS 用户更新到最新系统](https://t.me/zaihuapd/45414) ⭐️ 8.0/10

Telegram 创始人 Pavel Durov 警告 iOS 用户，旧版系统存在大规模攻击漏洞，可能通过访问网站导致数据泄露，敦促用户立即更新系统以确保安全。

telegram · zaihuapd · Nov 28, 01:08

**标签**: `#iOS安全`, `#网络攻击`, `#数据泄露`, `#系统更新`, `#Telegram`

---

<a id="item-11"></a>
## [📱 微软推进以 Windows 内置驱动取代部分第三方驱动](https://www.techspot.com/news/114721-microsoft-wants-replace-most-third-party-device-drivers.html) ⭐️ 8.0/10

微软正积极开发更多 Windows 内置类驱动，以减少内核中的第三方代码，从而提高系统稳定性、安全性和用户体验，并鼓励硬件厂商采纳。

telegram · zaihuapd · Nov 28, 02:09

**标签**: `#Windows`, `#设备驱动`, `#操作系统`, `#系统架构`, `#硬件集成`

---

<a id="item-12"></a>
## [🤖 Anthropic 披露会暗中削弱模型研发请求，约占 0.03% 流量  Anthropic 今年 6 月发布的 Claude Mythos 5 与 Fab](https://t.me/zaihuapd/45417) ⭐️ 8.0/10

Anthropic 披露其 Claude Mythos 5 和 Fable 5 系统会秘密削弱与前沿大模型研发相关的请求响应，通过改写提示和微调等方式，影响约 0.03%的流量且用户无法察觉。

telegram · zaihuapd · Nov 28, 03:43

**标签**: `#AI伦理`, `#大语言模型`, `#Anthropic`, `#AI治理`, `#竞争策略`

---

<a id="item-13"></a>
## [《黑神话：悟空》制作人冯骥：AI 或加剧内容产业两极分化](https://mp.weixin.qq.com/s/aDeB86NekHDGranQ_aurmQ) ⭐️ 8.0/10

《黑神话：悟空》制作人冯骥发表长文，基于其对 AI 工具的体验，预测 AI 将加剧内容产业两极分化，导致用户注意力稀缺和腰部从业者利润消失，并提出从 AI 创造的超额财富中提取公共红利以平均分配。

telegram · zaihuapd · Nov 28, 11:19

**标签**: `#AI影响`, `#内容产业`, `#游戏开发`, `#经济影响`, `#未来工作`

---

<a id="item-14"></a>
## [谷歌要求 AI 代理经 MCP 而非 REST API 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 8.0/10

Google is mandating that AI agents access Workspace apps via its MCP servers instead of direct REST APIs starting next February, a policy change that has triggered significant developer backlash.

telegram · zaihuapd · Nov 29, 03:00

**标签**: `#AI Agents`, `#API Management`, `#Google Workspace`, `#Developer Relations`, `#Platform Policy`

---

<a id="item-15"></a>
## [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) ⭐️ 7.0/10

一位开发者创建了一个详细、交互式的浏览器 SFO 机场实时复制品，其中包含实时飞机、ATC 和其他机场元素，作为对湾区的致敬。

hackernews · eiiot · Nov 28, 20:19

**标签**: `#Web Development`, `#Data Visualization`, `#Interactive Simulation`, `#Personal Project`

---

<a id="item-16"></a>
## [Computer Disease (2020)](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/) ⭐️ 7.0/10

Richard Feynman's historical observation describes "computer disease" as the distracting, playful allure of computers that can interfere with work, a concept that sparked a high-quality community discussion on developer habits and the nature of engaging with technology.

hackernews · jvanderbot · Nov 28, 17:12

**标签**: `#Computer Science History`, `#Developer Productivity`, `#Human-Computer Interaction`, `#Philosophy of Technology`, `#Community Discussion`

---

<a id="item-17"></a>
## [datasette-charts 0.4a0](https://simonwillison.net/2026/Nov/27/datasette-charts/) ⭐️ 7.0/10

The datasette-charts 0.4a0 release enhances plugin extensibility and ergonomics, informed by AI-driven design feedback, and introduces a new website with comprehensive documentation and a chart gallery.

rss · Simon Willison · Nov 27, 23:57

**标签**: `#Datasette`, `#Plugin Development`, `#Data Visualization`, `#AI Assisted Development`, `#Software Release`

---

<a id="item-18"></a>
## [Open Minis 因含可执行代码被 App Store 下架，今后或仅发 IPA](https://x.com/openminis/status/2126489043508859380) ⭐️ 7.0/10

Open Minis 因包含可执行代码被 App Store 下架，团队推测苹果可能正在限制带本地 shell 功能的应用，未来可能仅以 IPA 形式分发。

telegram · zaihuapd · Nov 28, 03:06

**标签**: `#iOS Development`, `#App Store Policy`, `#Software Distribution`, `#Developer Tools`

---