---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> From 35 items, 14 important content pieces were selected

---

1. [Linux 内核 v4.20 及以上版本曝出提权漏洞](#item-1) ⭐️ 10.0/10
2. [加拿大通过极具争议的 C-22 法案](#item-2) ⭐️ 9.0/10
3. [拥有你的手机](#item-3) ⭐️ 9.0/10
4. [Linux 内核爆出“Dirty Wrap”漏洞](#item-4) ⭐️ 9.0/10
5. [安娜的档案宣告关闭](#item-5) ⭐️ 8.0/10
6. [iOS 相机权限绕过漏洞](#item-6) ⭐️ 8.0/10
7. [Gemini Live 1 and Gemini Live Duplex 1](#item-7) ⭐️ 8.0/10
8. [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](#item-8) ⭐️ 8.0/10
9. [字节跳动豆包日活跃用户突破 1 亿，系推广成本最低的破亿产品  字节跳动旗下 AI 应用豆包的日均活跃用户数（DAU）已突破 1 亿大关。](#item-9) ⭐️ 8.0/10
10. [🤖 OpenAI 称前沿企业每名活跃用户输出 token 数是普通企业 8.1 倍，差距半年扩大近三分之二](#item-10) ⭐️ 8.0/10
11. [Anna's Archive 被判赔偿 3.22 亿美元](#item-11) ⭐️ 8.0/10
12. [Datasette 1.0a49 版本发布](#item-12) ⭐️ 7.0/10
13. [HN 问答：如何防止自己变得越来越愚蠢](#item-13) ⭐️ 7.0/10
14. [科技巨头游说阻挠各州制定 AI 法规](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Linux 内核 v4.20 及以上版本曝出提权漏洞](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 10.0/10

研究人员披露了一个名为 DirtyWrap 的严重本地提权漏洞，该漏洞影响自 v4.20 起的所有 Linux 内核版本。目前已经出现了开箱即用的概念验证漏洞利用程序，甚至可以利用该漏洞从默认的 Docker 容器逃逸并获取宿主机的 root 权限。 该漏洞对绝大多数现代 Linux 发行版和容器化环境构成了巨大的安全风险。它凸显了关于内核空间安全性以及网络栈等复杂子系统紧密耦合的关键架构隐患。 该漏洞源于 kTLS 模块能够修改只读页缓存上的写权限这一缺陷。尽管 Android 通常因为未启用 kTLS 而不受影响，但几乎所有其他近期的 Linux 系统都需要打补丁，目前官方内核版本尚未发布修复补丁。

hackernews · MarcScott · Dec 17, 00:04

**背景**: 提权是一种网络攻击技术，攻击者通过该技术获得比最初分配更高的权限，通常是从普通用户或受限环境升级为完全的系统管理员。在 Linux 中，内核管理着所有底层硬件和系统资源，这意味着其中的任何严重漏洞都可能危及整个操作系统以及所有运行中的容器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://swisskyrepo.github.io/InternalAllTheThings/redteam/escalation/linux-privilege-escalation/">Linux - Privilege Escalation - Internal All The Things</a></li>
<li><a href="https://www.geeksforgeeks.org/ethical-hacking/privilege-escalation/">Privilege Escalation - GeeksforGeeks</a></li>

</ul>
</details>

**社区讨论**: 社区成员对内核架构表示了深深的担忧，质疑为什么允许网络栈修改只读页缓存，并讨论是否到了将网络栈移至用户空间的时候。用户们还探讨了容器逃逸的机制，指出 Android 并没有启用 kTLS，并确认该概念验证程序在现代 Ubuntu 版本上可以开箱即用。

**标签**: `#Linux`, `#Security`, `#Kernel`, `#Vulnerability`, `#Privilege Escalation`

---

<a id="item-2"></a>
## [加拿大通过极具争议的 C-22 法案](https://news.ycombinator.com/item?id=50927980) ⭐️ 9.0/10

加拿大最近通过了一项充满争议的合法访问法案 C-22，允许政府在没有司法授权的情况下，下令数字服务提供商建立秘密监控后门。对此，加拿大 VPN 提供商 Windscribe 宣布将其业务撤出该国。 这项立法代表了对数字隐私和安全的严重侵蚀，迫使企业收集并保留敏感的用户元数据。它在整个科技行业引发了对政府权力过度扩张以及强制监控漏洞固有风险的极大担忧。 根据 C-22 法案，企业可能被迫追踪长达六个月的位置数据、互动情况和应用程序使用情况。批评人士和法律专家指出，这种强制设立的访问点构成了关键的攻击面，极易被外国威胁行动者利用。

hackernews · slopinthebag · Dec 16, 23:44

**背景**: 合法访问立法赋予了执法和情报机构在刑事调查期间拦截通信和访问数字数据的特殊权力。由于涉及对防范无理搜查和扣押权利的保护，这些法案经常面临激烈的审查和宪法挑战。

**社区讨论**: Hacker News 评论者对反隐私法律的迅速且隐秘推进，以及公众在为时已晚之前普遍缺乏认识表达了深深的失望。许多人讨论了强制窃听系统开创的危险安全先例，而另一些人则讨论了将以隐私为核心的关键基础设施迁出加拿大的可行性。

**标签**: `#Privacy`, `#Legislation`, `#Surveillance`, `#Canada`, `#Security`

---

<a id="item-3"></a>
## [拥有你的手机](https://www.ownyourphone.org/) ⭐️ 9.0/10

“拥有你的手机”是一项倡议，主张终端用户对其购买的移动设备拥有绝对的代码控制权，并抗议对解锁了引导加载程序设备的歧视。 该运动解决了关于硬件所有权和数字自由的关键问题，挑战了那些阻止用户使用自定义操作系统，同时又将其排斥在银行应用程序等基本服务之外的限制。 该倡议强调了核心原则，如权力对称，确保用户对售后的代码执行拥有等于或大于制造商的控制权，以及第三方应用的不歧视原则。

hackernews · todsacerdoti · Dec 16, 19:58

**背景**: 引导加载程序解锁是解除设备引导加载程序上安全限制的过程，以允许安装自定义固件等高级自定义操作。然而，由于安全考虑，制造商和应用程序开发人员通常会限制已解锁的设备，许多用户认为这会导致被迫产生的电子垃圾。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bootloader_unlocking">Bootloader unlocking</a></li>
<li><a href="https://grokipedia.com/page/Bootloader_unlocking">Bootloader unlocking</a></li>

</ul>
</details>

**社区讨论**: 社区成员对该倡议表示强烈支持，并分享了因解锁引导加载程序而被拒绝使用银行应用程序和谷歌钱包的沮丧心情。一些评论者还指出了实际挑战，例如设备分期付款条款以及基本私有应用供应商支持第三方操作系统的意愿不足。

**标签**: `#Mobile`, `#Open Source`, `#Hardware Ownership`, `#Privacy`, `#Security`

---

<a id="item-4"></a>
## [Linux 内核爆出“Dirty Wrap”漏洞](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;m=1) ⭐️ 9.0/10

安全研究员 Juan Agustin Niccolini 公开披露了 Linux 内核 TLS 子系统中的“Dirty Wrap”本地提权漏洞（CVE-2026-145930）。该漏洞影响 Linux v4.20 至 v7.4-rc6 版本的内核，允许本地用户修改内存页缓存中的只读文件以获取 root 权限。 该漏洞波及多个主流 Linux 发行版及默认配置，带来了包括 root 提权和潜在容器逃逸在内的严重安全风险。它影响了企业级系统，需要立即进行修补或采取缓解措施。 该漏洞利用需要本机代码执行权限和已加载的 tls 模块，受影响的发行版包括 RHEL 8-10、Debian 12/13 和 Ubuntu 24.04。尽管无法直接远程利用，但启用了 tls 模块的宿主机存在从默认 Docker 容器逃逸的风险。

telegram · zaihuapd · Dec 17, 03:32

**背景**: kTLS（Kernel TLS）是一项 Linux 内核功能，它将 TLS 加密和解密操作卸载到内核空间，以提高性能并降低 CPU 开销。它允许应用程序实现零拷贝数据传输，并减少用户空间与内核空间之间的上下文切换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/ktls/">What Is kTLS? Definition & Examples - nhimg.org</a></li>
<li><a href="https://www.gnutls.org/manual/html_node/kTLS-_0028Kernel-TLS_0029.html">kTLS (Kernel TLS) (GnuTLS 3.8.13)</a></li>

</ul>
</details>

**标签**: `#Linux内核`, `#漏洞安全`, `#提权漏洞`, `#容器安全`

---

<a id="item-5"></a>
## [安娜的档案宣告关闭](https://annas-archive.gl/) ⭐️ 8.0/10

知名影子图书馆“安娜的档案”已正式停止运营。这一关闭引发了黑客和学术界关于数字保存未来的广泛讨论。 此次关闭对依赖该平台免费获取数百万图书和学术论文的开放获取倡导者和研究人员来说是一个重大打击。它突显出去中心化地下知识库面临的持续脆弱性和法律压力。 “安娜的档案”作为一个非营利开源元搜索引擎，曾索引来自 Z-Library、Sci-Hub 和 Library Genesis 的 9700 多万册图书以及 1.0 亿篇学术论文。在其关闭后，社区成员一直在分享替代网站，并讨论自建种子存档的高昂成本。

hackernews · jarboot · Dec 16, 18:58

**背景**: 影子图书馆是指向大众开放提供学术文献和图书的在线数据库，通常通过去中心化和匿名的网络在版权法之外运行。“安娜的档案”等平台的出现，旨在填补昂贵且正式的学术出版体系未能充分服务的人群的需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive</a></li>
<li><a href="https://annas-archive.is/">Anna ' s Archive | Free Ebooks & Textbooks Library</a></li>

</ul>
</details>

**社区讨论**: Hacker News 用户对失去这一宝贵资源表示痛惜，一些人详细讲述了他们为做种备份而对硬件进行的个人投资。其他人则讨论了 WeLib 和 Open Slum 等替代平台，并反思了当官方渠道让普通人失望时，非正式地下系统的社会必要性。

**标签**: `#Anna's Archive`, `#Digital Preservation`, `#Open Access`, `#Copyright`, `#Hacker News`

---

<a id="item-6"></a>
## [iOS 相机权限绕过漏洞](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一项最近披露的安全漏洞（编号为 CVE-2026-86990）显示，iOS 上的某些应用即使在用户点击“不允许”后，仍能绕过权限限制访问相机。苹果已经在多个操作系统的后续软件更新中修复了这一缺陷。 该缺陷突显了移动端权限模型中的关键安全风险，即面向用户的提示未能真正限制底层的系统功能。这削弱了用户对隐私控制的信任，并强调了建立强大的、硬件强制执行的边界的必要性。 苹果于 2026 年 10 月 26 日修复了 CVE-2026-86990，在 iOS 和 iPadOS 27.2、26.7.2 及 18.7.11 版本，以及 macOS 和 visionOS 的更新中发布了补丁。该问题涉及 CoreMedia Capture (cmcapture) 框架对相机权限的处理机制。

hackernews · MrFinch · Dec 16, 19:19

**背景**: 像 iOS 这样的移动操作系统依赖权限对话框来让用户控制相机和麦克风等敏感硬件组件。当用户拒绝权限时，系统理应完全阻止应用程序访问该资源。

**社区讨论**: 社区成员对相机指示灯并非普遍由硬件驱动感到震惊，一些人分享了他们过去在苹果关于权限控制和绿点行为方面的经历。还有人指出，在整个生态系统中，存在其他应用权限忽略用户提示的类似令人沮丧的经历。

**标签**: `#iOS`, `#Security`, `#CVE`, `#Privacy`, `#Mobile`

---

<a id="item-7"></a>
## [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google 发布了 Gemini Live 1 与 Gemini Live Duplex 1，为开发者提供实时语音交互 API 及全新的 AI Studio 功能。

hackernews · acossta · Dec 16, 20:07

**标签**: `#Google`, `#Gemini`, `#Artificial Intelligence`, `#Voice Agent`, `#API`

---

<a id="item-8"></a>
## [Using Fly Sprites as a sandboxed code execution environment for Datasette Agent (Advent Day 15)](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 8.0/10

Simon Willison 演示了使用 Fly Sprites 作为沙箱代码执行环境来为 Datasette Agent 提供支持的实践。

rss · Simon Willison · Dec 15, 23:54

**标签**: `#Sandboxing`, `#Datasette`, `#Fly.io`, `#AI Agents`

---

<a id="item-9"></a>
## [字节跳动豆包日活跃用户突破 1 亿，系推广成本最低的破亿产品  字节跳动旗下 AI 应用豆包的日均活跃用户数（DAU）已突破 1 亿大关。](https://t.me/zaihuapd/45810) ⭐️ 8.0/10

字节跳动旗下的 AI 应用豆包日活跃用户数成功突破 1 亿大关，成为该公司历史上推广成本最低的破亿产品。

telegram · zaihuapd · Dec 16, 10:47

**标签**: `#人工智能`, `#字节跳动`, `#豆包`, `#大模型`, `#产品运营`

---

<a id="item-10"></a>
## [🤖 OpenAI 称前沿企业每名活跃用户输出 token 数是普通企业 8.1 倍，差距半年扩大近三分之二](https://openai.com/signals/enterprise-data/) ⭐️ 8.0/10

OpenAI 报告显示前沿企业每活跃用户的输出 token 数是普通企业的 8.1 倍，且智能体产品占比显著上升。

telegram · zaihuapd · Dec 16, 12:35

**标签**: `#OpenAI`, `#人工智能`, `#企业应用`, `#大模型`

---

<a id="item-11"></a>
## [Anna's Archive 被判赔偿 3.22 亿美元](https://t.me/zaihuapd/45824) ⭐️ 8.0/10

美国纽约南区联邦地区法院对影子图书馆 Anna's Archive 作出缺席判决，责令其向 Spotify 及各大唱片公司赔偿 3.222 亿美元的损害赔偿，并下达了全球永久禁令。 这一巨额罚单标志着针对影子图书馆和版权侵权行为的法律打击力度大幅升级，向托管未经授权数字内容的去中心化平台发出了强烈的警告。 由于该网站运营商未出庭应诉进行辩护，法官杰德·拉克 off 批准了包括 Spotify、索尼、环球和华纳在内的原告提出的所有诉讼请求。

telegram · zaihuapd · Dec 17, 02:02

**背景**: Anna's Archive 是一个于 2022 年启动的知名影子图书馆兼搜索引擎，它汇集了元数据并提供对海量书籍和学术论文的访问。此类影子图书馆长期以来一直面临来自出版商和创作者关于知识产权的高压法律诉讼。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive</a></li>
<li><a href="https://grokipedia.com/page/Anna's_Archive">Anna's Archive</a></li>

</ul>
</details>

**标签**: `#版权法`, `#法律诉讼`, `#影子图书馆`, `#Anna's Archive`, `#数字版权`

---

<a id="item-12"></a>
## [Datasette 1.0a49 版本发布](https://simonwillison.net/2026/Dec/16/datasette/) ⭐️ 7.0/10

Datasette 1.0a49 版本已正式发布，引入了表格列提取、全新的 API 探索器以及升级的权限检查调试系统等核心功能。这些更新增强了数据组织、API 交互和安全策略管理能力。 这一预发布版本为依赖 Datasette 发布和探索结构化数据的用户改善了开发体验和数据管理工作流。全新的调试和提取工具使得维护安全且结构良好的数据库变得更加轻松。 列提取功能允许用户将表格列拆分到通过外键关联的独立表中。此外，权限调试系统现在可以追踪最近的 200 次检查，并通过仅在检查拦截实际操作时将其标记为“已使用”来过滤噪音。

rss · Simon Willison · Dec 16, 05:30

**背景**: Datasette 是由 Simon Willison 创建的一个开源工具，用于探索、分析数据并将其发布为交互式网站和 API。它被记者、研究人员和开发人员广泛使用，用于将数据库转换为可浏览的网页界面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/">Datasette: An open source multi-tool for exploring and ...</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#Python`, `#Database`, `#API`, `#Open Source`

---

<a id="item-13"></a>
## [HN 问答：如何防止自己变得越来越愚蠢](https://simonwillison.net/2026/Dec/15/hn-50906511/) ⭐️ 7.0/10

开发者兼数据记者 Simon Willison 在 Hacker News 的一个讨论串中分享了对抗技术停滞的策略，强调了保持好奇心、掌握技术栈底层以及利用 AI 加速学习的重要性。 在这个 AI 可以抽象掉复杂任务的时代，开发者面临着与基础知识脱节的风险。这些建议为保持深厚的技术能力和实现职业生涯的持续成长提供了一条实用的路径。 结合 Brad Fitzpatrick 在《Coders at Work》一书中的见解以及 Joel Spolsky 的“抽象泄漏定律”，Willison 指出，理解底层（例如数据如何在硬盘上存储）能够实现更好的优化。他还建议利用 AI 构建交互式解释器，并勇敢走出舒适区以保持谦逊。

rss · Simon Willison · Dec 15, 15:58

**背景**: 该讨论引用了 2009 年出版的著名访谈录《Coders at Work》（其中采访了多位具影响力的程序员），以及 LiveJournal 和 Memcached 的创造者 Brad Fitzpatrick。Memcached 是一个分布式内存对象缓存系统，旨在通过减少数据库负载来加速动态 Web 应用。Joel Spolsky 的“抽象泄漏定律”指出，所有非简单的抽象在某种程度上都会暴露出其底层复杂性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Memcached">Memcached</a></li>
<li><a href="https://en.wikipedia.org/wiki/Coders_at_Work">Coders at Work</a></li>
<li><a href="https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/">The Law of Leaky Abstractions - Joel on Software</a></li>

</ul>
</details>

**标签**: `#Software Engineering`, `#Learning`, `#AI`, `#Career Growth`

---

<a id="item-14"></a>
## [科技巨头游说阻挠各州制定 AI 法规](https://t.me/zaihuapd/45818) ⭐️ 7.0/10

包括亚马逊、谷歌、微软和 Meta 在内的美国科技巨头正在游说参议院，推动一项在未来十年内禁止各州制定人工智能监管法规的禁令。该提案已作为特朗普总统预算案的一部分在众议院获得通过，参议院计划在 7 月 4 日前通过其版本。 这项立法推动试图确立统一的联邦监管方法并抢先否定各州法律，从而对人工智能的未来治理产生深远影响。批评者认为，此举让大型科技公司得以巩固其行业主导地位，并可能削弱消费者保护和伦理标准。 这项为期十年的州级 AI 立法暂缓期在共和党内部引发了分歧，一些议员担心阻止各州监管会导致社会和经济动荡。支持者则坚持认为，联邦禁令对于防止各州出现碎片化的监管格局是必不可少的。

telegram · zaihuapd · Dec 16, 15:33

**背景**: 在美国，由于缺乏全面的联邦人工智能框架，多个州政府纷纷出台各自的法案来监管人工智能并解决隐私和偏见问题。大型科技公司通常更倾向于单一的联邦标准，而不是遵守相互冲突的各州碎片化法规。

**标签**: `#人工智能`, `#AI监管`, `#科技政策`, `#科技巨头`

---