---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 95 条内容中筛选出 23 条重要资讯。

---

1. [Dirty Wrap kTLS 漏洞可提权至 root，波及 v4.20 以来所有 Linux 内核](#item-1) ⭐️ 9.0/10
2. [MIT 验证 Alpöge–Anonymous–Claude 41 条之外的更多定理](#item-2) ⭐️ 9.0/10
3. [中国团队在镧钪氢化物中实现 270K 超导，两篇论文同期登《自然》](#item-3) ⭐️ 9.0/10
4. [加拿大通过 C-22 合法访问法案，Windscribe 宣布撤出](#item-4) ⭐️ 8.0/10
5. [聚合型影子图书馆 Anna's Archive 疑似关停](#item-5) ⭐️ 8.0/10
6. [iOS 相机权限绕过漏洞 CVE-2026-86990 已在最新更新中修复](#item-6) ⭐️ 8.0/10
7. [美科技巨头游说，推动十年内禁止各州自行监管 AI](#item-7) ⭐️ 8.0/10
8. [Oracle 曝出潜伏 24 年的 Oracle24Shell 免登录远程代码执行漏洞](#item-8) ⭐️ 8.0/10
9. [“Own Your Phone”宣言呼吁保障售后设备控制权与应用非歧视](#item-9) ⭐️ 7.0/10
10. [谷歌发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1](#item-10) ⭐️ 7.0/10
11. [Redis 确认遭入侵：26 个客户数据库共 8.4 MB 备份被窃取](#item-11) ⭐️ 7.0/10
12. [Fast.ai 文章指出：AI 忽视了数十年来关于“发现问题”的研究](#item-12) ⭐️ 7.0/10
13. [Opensky：开源语音智能体，号称 OpenAI Skydive 的免费替代品](#item-13) ⭐️ 7.0/10
14. [Xorg-Server 26.1.0 发布，旧版 NVIDIA 驱动兼容性被破坏](#item-14) ⭐️ 7.0/10
15. [Meta 发布低价模型 Muse Ember 1.1，主打智能体日常任务](#item-15) ⭐️ 7.0/10
16. [开发者用调试描述文件追查 iOS“系统数据”占用之谜](#item-16) ⭐️ 7.0/10
17. [Gemini Titanium](#item-17) ⭐️ 7.0/10
18. [Allstate 承认其系统几乎持续遭受 AI 机器人攻击](#item-18) ⭐️ 7.0/10
19. [研究者用 LEAN 形式化税法，在 202 个国家税法中搜寻漏洞](#item-19) ⭐️ 7.0/10
20. [Angie Jones 谈 AI 智能体的构建、测试与安全](#item-20) ⭐️ 7.0/10
21. [Ben Thompson：Skydive 被高估，Claude Widgets 战略意义更大](#item-21) ⭐️ 7.0/10
22. [字节跳动豆包日活跃用户突破 1 亿](#item-22) ⭐️ 7.0/10
23. [小米射频团队再登 IEDM 2026，发布面向 6G 的低压氮化镓功放芯片](#item-23) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Dirty Wrap kTLS 漏洞可提权至 root，波及 v4.20 以来所有 Linux 内核](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

一个名为 "Dirty Wrap" 的 Linux 内核本地提权漏洞被公开披露，编号为 CVE-2026-145930，位于内核的 kTLS（内核态传输层安全）子系统中，影响 v4.20 以来的所有内核，漏洞代码可追溯至 2018 年 12 月。目前已有可开箱即用的 PoC 利用代码公开发布，而披露时尚未有包含修复的内核版本发布。 由于几乎所有近期的 Linux 发行版都采用了受影响的内核，且该利用只需本地非特权访问即可触发，因此这一漏洞让极其庞大的设备与服务器群体处于风险之中——研究者还报告在特定条件下可用它从 Docker 容器逃逸到宿主机。此次披露也再次提醒人们，内核态网络协议栈所暴露的攻击面有多大，这也是社区讨论中反复出现的观点。 据报道，在 Ubuntu 22.04/24.04 以及运行于 AWS 的 SUSE Linux Enterprise Server 16.1 等发行版上，TLS 模块会在开机或登录时被加载，因此受影响代码路径常常无需额外配置即可触达；Android 一般不受影响，因为它通常不启用 kTLS，而 BSD 系统的情况仍不明确，据说也更复杂。披露过程中的致谢时间线被认为有些反常，且目前尚无包含修复的上游内核版本发布。

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**背景**: kTLS 是 Linux 内核的一个子系统，它把对称 TLS 记录处理——本应在用户态完成的加解密工作——下沉到内核中执行，从而提升吞吐量并减少高性能网络协议栈中的上下文切换。由于这段代码以内核权限运行、并代表非特权进程操作页缓存与 scatter-gather 缓冲区，其中的缺陷就可能被转化为本地提权。本地提权（LPE）漏洞之所以严重，是因为任何拥有低权限账号的攻击者，或任何一个被攻陷的服务与容器，都可以借助它获取 root 权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://windowsforum.com/threads/cve-2024-0646-kernel-oob-write-in-ktls-splice-path-risks-crash.402472/">CVE-2024-0646: Kernel OOB write in kTLS splice... | Windows Forum</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2023-28466/">CVE-2023-28466: Linux Kernel Race Condition Vulnerability</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同这是一个严重的本地提权漏洞：PoC 开箱即用、尚无修复；也有人呼吁冷静（"Don't Panic"），并有人指出致谢时间线显得反常。一个热门观点认为此类利用大多经由网络协议栈发生，早该把网络协议栈从内核空间隔离出去，并质疑为何要允许 TLS 模块去修改只读页缓存的写权限。其他人补充了实际的受影响范围：Android 通常不启用 kTLS，因此大概率幸免；BSD 的暴露情况尚不明确且更复杂；还有读者表示原始的 DirtyWrap 分析文章值得一读。

**标签**: `#linux`, `#security`, `#privilege-escalation`, `#kernel-vulnerability`, `#ktls`

---

<a id="item-2"></a>
## [MIT 验证 Alpöge–Anonymous–Claude 41 条之外的更多定理](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) ⭐️ 9.0/10

MIT 的 Andrew Sutherland 发布了一个后续验证页面，整理了 Alpöge–Anonymous–Claude 的 Lean 源码中出现的、但不属于 2026 年 12 月 7 日正式公布的 41 条陈述之列的更多定理——该仓库的 README 列出了 62 条这类结果。截至 2026 年 12 月 16 日，使用 Claude Code 运行的所有检查均已完成，确认这些额外定理均由在沙箱中独立构建并比对的 Lean 项目所证明。 这表明，这项借助 AI 完成的工作产生了超出作者本人所声明的范围的、真正新颖且可由机器检验的成果，进一步支持了 Claude 等模型能够贡献全新数学而不仅仅解决已知问题的论点。对 AI 数学界而言，它也凸显了一种新的验证流程——由第三方在沙箱中检验 Lean 项目——作为裁定 AI 生成结果是否成立的现实标准。 这些额外成果并未被作者作为头号成果正式宣布，在原始源码中也未作特别强调，但仓库 README 中列举了其中的 62 条；此次验证覆盖了 2026 年 12 月 12 日收到的 15 个 Lean 项目，并与 12 月 7 日公布的陈述逐一比对。其中之一是 EllipticTorsionPolyBound，它声称数域 K 上的椭圆曲线至多有 T_4(64^300)·[K:ℚ]^1080 个挠点——这个常数为 2^(2^(2^(2^(2^1800))))，大得惊人，不过在纯数学证明中，如此巨大的数字并不罕见。

hackernews · throwway262515 · 12月16日 19:15 · [社区讨论](https://news.ycombinator.com/item?id=50924467)

**背景**: Levent Alpöge 是一位数论学家，自 2024 年起受雇于 Anthropic；他于 2026 年 11 月 20 日宣布用内部版本的 Claude 得到了黎曼假设（一个著名的未解难题、也是千禧年大奖难题之一）的 Lean 形式化证明，据称文档长达约 25 万页。此后有两个独立团队验证了这一声明，而 MIT 数学家 Sutherland 建立了一个页面，对针对 41 条已公布陈述而提交的 15 个 Lean 项目进行独立核查。这种验证之所以重要，是因为 Lean 这类形式化证明助手可以让机器逐步检查每一个推理步骤，从而区分真正被证明的定理与语言模型写出的看似合理的论证——随着 AI 输出证明的数量迅速膨胀，这一区分正变得愈发关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html">The further theorems - MIT Mathematics</a></li>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge–Anonymous–Claude Lean proofs</a></li>
<li><a href="https://www.effortlessmath.com/blog/can-we-trust-ai-math-proofs/">Can We Trust AI Math Proofs? How Lean Verifies Them</a></li>

</ul>
</details>

**社区讨论**: 评论者态度热情但也不乏反思：有人报告称 Gemini Neon（xhigh）已经独立预测出了其中若干定理，并建议直接把模型指向项目的历史记录以推演出尚未发表的结果。也有人引用陶哲轩的比喻，指出机器给出的“包袱”仍需数百页的“铺垫”才能被数学家理解，并质疑 AI 能否自行提出猜想，还指出这一模式之所以奏效，很大程度上是因为计算结果可以被验证。

**标签**: `#AI for mathematics`, `#theorem proving`, `#LLMs`, `#automated reasoning`, `#number theory`

---

<a id="item-3"></a>
## [中国团队在镧钪氢化物中实现 270K 超导，两篇论文同期登《自然》](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队各自独立在高压富氢镧钪化合物中观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队制备出笼型氢化物 LaSc2H24 并在十余组样品中重复观测到该转变，黄晓丽团队则在立方结构 La-Sc-H 体系中证实了 270K 以上的超导，并通过氢氘同位素替换（转变温度下降约 72K）验证了氢原子振动的关键作用。 这一结果把超导转变温度纪录从前人 LaH10 保持的约 250 至 260K 进一步提高，使超导温度接近水的冰点 273K，也让“近室温超导”这一目标比以往单次报道更具可信度。十余组样品的独立重复观测加上同位素替换对照，正是该领域此前最缺的验证环节，因此无论对理论研究者还是实验研究者都具有很高的参考价值。 该超导转变仍需在金刚石对顶砧产生的高压下实现，因此材料短期内无法离开实验室成为实用导体；而且高压超导通常依靠电阻测量判定，磁测量层面的迈斯纳效应验证在技术上仍然困难。LaSc2H24 的成分配比源自刘寒雨教授基于马琰铭院士设计思路的理论预测，该工作于 2024 年发表在《美国科学院院刊》上，提出将钪掺入 La-H 体系以稳定氢笼结构，理论预测其超导转变温度高于 LaH10。

telegram · zaihuapd · 12月17日 00:46

**背景**: 富氢化合物之所以被视为高温超导的主要候选材料，是因为氢原子质量轻、振动频率高，能够增强常规 BCS 超导所依赖的电子-声子耦合。从 2015 年约 203K 的 H3S 到 2019 年约 250 至 260K 的 LaH10，该领域的研究思路是向氢笼中掺入金属原子，使结构在尽可能低的压力下保持稳定。检验这一机制的标准手段是氢氘同位素替换：氘的质量约为氢的两倍，会降低声子频率，因此真正的声子媒介超导体在同位素替换后转变温度会明显下降——本次报道的约 72K 降幅正是这种效应的体现。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://icfs.jlu.edu.cn/info/1007/3191.htm">高压科学与技术团队研究成果在PNAS发表：计算设计了热力学稳定的三元...</a></li>
<li><a href="https://klmsms.jlu.edu.cn/info/1045/1419.htm">PNAS | CALYPSO再立新功，马琰铭院士团队设计出热力学稳定的三元富氢...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2083682043926426838">(纯计算)吉林大学马琰铭/刘寒雨团队Phys. Rev. B: 室温超导体LaSc2H24...</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials-science`, `#physics-research`, `#room-temperature-superconductor`, `#Nature`

---

<a id="item-4"></a>
## [加拿大通过 C-22 合法访问法案，Windscribe 宣布撤出](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

加拿大议会通过了 2026 年《合法访问法案》（Bill C-22），该法案允许公共安全部长在无需司法授权的情况下签发秘密命令，强制数字服务商在产品中内置监控能力，并将用户数据保留最长六个月。作为回应，加拿大 VPN 服务商 Windscribe 宣布不予配合，并将业务撤出加拿大。 该法案直接影响在加拿大提供 VPN、即时通讯、电信等数字服务的公司，迫使工程师和服务商在“内置强制监控接口”与“退出市场”之间做出选择。它同时开创了由部长签发的秘密命令取代司法授权的先例，隐私倡导者警告这可能使无令状监控在一个“五眼联盟”国家被常态化。 对该法案的报道称，它将加快警方和间谍机构获取基本订户信息的速度，并要求电信企业保留通话与连接记录最长六个月，同时授权部长签发秘密的系统改造命令；加拿大隐私专员指出，订户信息调取令仍需司法预授权，以符合 Spencer 案的判例。批评者援引《权利与自由宪章》第 8 条（保障免遭不合理搜查与扣押）作为潜在法律挑战的依据，且该法案遭到了所有反对党的反对。

hackernews · slopinthebag · 12月16日 23:44

**背景**: 2026 年《合法访问法案》（Bill C-22）于 2026 年 3 月提交议会，并在公众几乎不知情的情况下通过了众议院与参议院；它涵盖调取令、对互联网和电信服务商的数据保留义务等合法访问权力。这场争论与美国长期实行的 CALEA 制度相似，后者要求运营商内置标准化窃听接口——评论者指出，在 Salt Typhoon 入侵 AT&T 和 Verizon 时，这些系统恰恰成了攻击面。加拿大的《权利与自由宪章》，尤其是第 8 条，历来是制约此类监控权力的主要法律防线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://canadanewsmedia.ca/what-is-bill-c-22/">What is Bill C-22? Lawful access bill explained</a></li>
<li><a href="https://www.justice.gc.ca/eng/csj-sjc/pl/c22/index.html">Changes to laws on timely access to information (Bill C-22 ...</a></li>
<li><a href="https://theccf.ca/bill-c-22-explainer/">Explainer: Bill C-22 increases risk of surveillance state ...</a></li>

</ul>
</details>

**社区讨论**: 评论区几乎一边倒地持批评态度，Windscribe 创始人在帖中指出，该法案在媒体与公众几乎完全沉默的情况下走完了议会程序，并呼吁民众及早跟进立法动态而非事后反应。其他人则强调 CALEA 与 Salt Typhoon 的类比，认为强制访问要求会制造安全攻击面，并预测会遭遇《宪章》第 8 条的法律挑战；还有人交流了联系国会议员的经验，其中多人表示写信后未获回应。

**标签**: `#privacy`, `#surveillance`, `#canada`, `#legislation`, `#security`

---

<a id="item-5"></a>
## [聚合型影子图书馆 Anna's Archive 疑似关停](https://annas-archive.gl/) ⭐️ 8.0/10

整合 Sci-Hub、Z-Library 与 Library Genesis 内容的搜索引擎与聚合站点 Anna's Archive 似乎正在关停，其网站不再返回搜索结果，而是显示关停提示。该消息在 Hacker News 上获得约 2479 分和 604 条评论，成为这一时期讨论最为热烈的数字保存话题之一。 Anna's Archive 已成为科研人员、学生以及资源匮乏地区读者获取数千万份付费图书与论文的最便捷入口，因此它的消失即便底层馆藏仍存于别处，也意味着一个关键访问层被移除。此事还凸显出非正式、志愿者运营的存档方式在面对少数运营者依赖和种子做种不足时的脆弱性。 该站点主要做聚合而非托管内容，依赖社区做种的 BitTorrent 种子，而评论者指出真正托管这些种子的人其实相当少。参与者提到仍可使用的替代站点，如 open-slum.org（Z-Library 与 LibGen 镜像）和 WeLib（welib.gl），后者正是 Anna's Archive 自己在 2025 年的一篇博文中提到的新入场者。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**背景**: 影子图书馆是免费提供通常被付费墙或访问控制限制的数字媒体（多为学术论文与电子书）的在线资源库，处在知识公平获取与知识产权执法之间的争议地带。Anna's Archive 于 2022 年底在美国当局查封 Z-Library 域名后上线，提供对 Z-Library、Library Genesis 和 Sci-Hub 的统一检索，并自称全球最大的开源开放数据图书馆。此类馆藏的数字保存依赖去中心化的冗余副本——这与机构档案馆采用的 LOCKSS 式思路类似，即靠众多独立复制件确保任一节点消失时资料仍能存活。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Digital_preservation">Digital preservation - Wikipedia</a></li>
<li><a href="https://www.researchgate.net/publication/389809797_Decentralized_digital_preservation_the_LOCKSS_initiative_and_shadow_libraries">(PDF) Decentralized digital preservation : the LOCKSS initiative and...</a></li>

</ul>
</details>

**社区讨论**: 评论者对这个深受研究人员和普通公众珍视的资源表达了惋惜与感谢；讨论既援引 David Graeber 关于非正式甚至非法系统会在正式制度服务不足处必然出现的论述，也有对种子分类不清导致无人做种的实际抱怨。一位用户称花了约 1.1 万欧元购置配有 18 块 22TB 硬盘的 Dell R740xd2 用于下载并做种 Sci-Hub、Z-Library 和 LibGen，并提到每月约 100 欧元的电费；其他人则向读者推荐仍存活的镜像与新出现的 WeLib。

**标签**: `#digital-preservation`, `#shadow-libraries`, `#copyright`, `#open-access`, `#decentralization`

---

<a id="item-6"></a>
## [iOS 相机权限绕过漏洞 CVE-2026-86990 已在最新更新中修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一位安全研究人员公布了 CVE-2026-86990 的详细分析：在 iOS 上即使用户在相机权限弹窗中点击“不允许”，恶意 App 仍能访问相机。Apple 已于 2026 年 10 月 26 日在 iOS/iPadOS 27.2、26.7.2 和 18.7.11，macOS 27.2（Golden Gate）与 26.7.2（Tahoe），以及 visionOS 27.2 中修复了该问题。 该漏洞直击 iOS 隐私模型的根基：授权弹窗是用户控制敏感硬件的主要手段，一旦被绕过，用户明确表达的拒绝就可能被悄悄无视。由于该问题波及 iOS、iPadOS、macOS 和 visionOS，受影响设备范围极广，此次披露也重新引发了人们对系统“相机正在使用”指示灯可信度的讨论。 Apple 公告对该问题的描述非常简短，仅称“通过改进访问限制解决了一个访问问题”；该 CVE 的 CVSS 3.1 评分为 5.1（中危），EPSS 低于 1%，也未被列入 CISA 的 KEV 目录。值得注意的是，研究者的分析集中在权限弹窗本身，而非绿色指示灯，而评论者指出在较旧硬件上该指示灯历来是由 App 自行控制的。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**背景**: 在 Apple 平台上，App 对相机、麦克风、照片、通讯录等敏感资源的访问由 TCC（Transparency, Consent and Control，透明、同意与控制）框架统一管理，该框架负责弹出授权提示并记录用户的选择。当 App 首次请求相机权限时，TCC 本应在之后的每一次访问中都强制执行这一记录下来的决定。状态栏中的绿色圆点是另一套视觉提示，用于告知用户相机正在被使用；本次社区讨论质疑的正是这一提示在多大程度上由硬件而非 App 自身决定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/cve/CVE-2026-86990">CVE-2026-86990 | Tenable®</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-86990">NVD-CVE-2026-86990</a></li>
<li><a href="https://www.iosforensics.app/en/glossary/tcc">TCC (Transparency, Consent and Control) | iOS Forensics</a></li>

</ul>
</details>

**社区讨论**: 一位曾在 Apple FaceTime 团队工作的工程师称，绿色圆点的显示权限过去掌握在使用相机的那个 App 手中，因此任何具备该级别访问权限的进程都能在指示灯毫无表示的情况下采集画面；其他人则对指示灯并非硬件强制执行表示惊讶，并引用 Apple 关于安全隔区（secure enclave）的资料，指出似乎只有 iPhone 18 这类较新硬件才能让指示灯防篡改。还有几位评论者报告了看似无关的“不允许”被无视的情况（例如在 Instagram 点击 Amazon 广告却直接跳转打开 Amazon App），以及 App 在没有定位权限时似乎也能推断用户所在国家，暗示存在更广泛的授权绕过问题。

**标签**: `#iOS security`, `#CVE`, `#privacy`, `#permission bypass`, `#Apple`

---

<a id="item-7"></a>
## [美科技巨头游说，推动十年内禁止各州自行监管 AI](https://t.me/zaihuapd/45818) ⭐️ 8.0/10

亚马逊、谷歌、微软和 Meta 的游说者正在呼吁参议院通过一项为期十年的禁令，禁止各州及地方政府对人工智能模型进行监管。该条款已被写入特朗普总统的预算调节法案并在众议院获得通过，目前正等待参议院版本，共和党人计划在 7 月 4 日前完成立法。 如果该禁令落地，将优先于各州已在推进的一系列人工智能立法（涉及深度伪造、招聘算法、儿童保护等领域），实际上把美国 AI 规则的制定冻结十年，将标准制定权集中到华盛顿以及少数几家大型实验室手中。这场博弈也在检验科技行业能否借助预算快速通道程序，在 AI 治理上压过州一级的监管权限。 该条款被搭载在预算调节程序（reconciliation）中推进，这是参议院的一种快速通道程序，辩论时间有限、只需简单多数即可通过，从而可以让共和党绕过 60 票的阻挠议事门槛。提案在共和党内部存在分歧：部分参议员担心禁止州级监管会带来社会和经济动荡，支持者则认为各州规则碎片化会扼杀创新；最终，参议院在 2025 年 7 月 4 日特朗普签署法案前删除了这一禁令条款。

telegram · zaihuapd · 12月16日 15:33

**背景**: 预算调节程序（reconciliation）是《国会预算法》设立的一种特殊立法程序，允许与预算相关的立法在参议院以有限辩论、简单多数的方式快速审议，因此常被用来推动重大党派优先事项。美国的 AI 监管迄今主要由各州推动——科罗拉多、加州等地已在算法歧视、深度伪造等问题上出台或推进规则——而联邦层面尚无立法优先于这些州级 AI 法律。科技公司一直主张建立统一的全国标准而非各州各自为政的拼凑格局，特朗普政府也表示支持由联邦优先于相冲突的州级 AI 规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/ai-regulation-state-moratorium-congress-39d1c8a0758ffe0242283bb82f66d51a">House Republicans include a 10-year ban on US states ...</a></li>
<li><a href="https://www.rstreet.org/AI-moratorium-questions/">Understanding the Proposed AI Moratorium: Answers to Key ...</a></li>
<li><a href="https://www.mcdermottlaw.com/insights/no-state-ai-law-moratorium-in-one-big-beautiful-bill-act/">No state AI law moratorium in One Big Beautiful Bill Act</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#AI regulation`, `#tech lobbying`, `#US politics`, `#AI governance`

---

<a id="item-8"></a>
## [Oracle 曝出潜伏 24 年的 Oracle24Shell 免登录远程代码执行漏洞](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 2026 年 12 月关键补丁更新中修复了编号为 CVE-2026-127507 的高危漏洞（代号 Oracle24Shell），该漏洞位于 Oracle XML DB 组件，CVSS 评分高达 9.8（满分 10），攻击者无需任何账号即可远程执行系统命令。漏洞成因是解析 HTTP Authorization 请求头时缺少对用户输入的有效校验，导致整数下溢并引发越界写；该缺陷逻辑可追溯至 2002 年发布的 Oracle Database 9.2.0.1，潜伏时间约 24 年。 这是一个影响全球部署量极大的企业级数据库平台的严重免认证漏洞，不仅可经由 XML DB 的 HTTP/WebDAV 接口触发，还能通过默认的 TCP 1521 端口 TNS 监听器触发，也就是说默认配置下就可能处于暴露状态。由于存在缺陷的代码路径在任何凭据校验之前执行，且不会留下常规登录失败审计记录，修改数据库密码无法缓解该问题，检测难度也较高。 受影响版本包括 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版）；19c 与 23ai 需分别升级到 19.33 和 23.26.4 及以上版本，21c 则需安装 12 月补丁。目前尚未发现明确的在野利用，但已有技术分析和第三方利用代码流出；此外已停止支持的老旧版本（如 9.2、10.2 等）存在同源底层缺陷且无官方补丁，建议管理员尽快更新并收紧 1521 端口的访问范围。

telegram · zaihuapd · 12月16日 16:25

**背景**: Oracle XML DB 是数据库内置的 XML 存储与访问功能，会对外暴露 HTTP/WebDAV 接口，因此其 HTTP 请求头解析逻辑处在网络可达且无需认证的路径上。在网络层面，客户端通过 TNS 监听器访问 Oracle 数据库，该监听器默认在 TCP 1521 端口接受连接请求并转发给已注册的数据库服务，因此这个端口长期是攻击者和扫描器的常规目标。Oracle 通过季度性的关键补丁更新（Critical Patch Update）项目发布修复，但仅覆盖仍处于 Premier 或 Extended 支持阶段的版本，更老旧的安装实例因此拿不到官方补丁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">24-Year-Old Oracle 24Shell Database Flaw Lets Attackers Run Server...</a></li>
<li><a href="https://notcve.org/cve/CVE-2026-127507">CVE-2026-127507 - Oracle Database XML DB Authorization ...</a></li>
<li><a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html">Configuring and Administering Oracle Net Listener 1521,1522-1529 - Pentesting Oracle TNS Listener - HackTricks Oracle24Shell Pre-Auth RCE in Oracle Database (CVE-2026 ... Oracle TNS Listener — Port 1521 (TCP) | WhatPortIs CVE-2026-127507: Oracle24Shell Pre-Auth RCE | Orca Oracle24Shell (CVE-2026-127507): Oracle Database RCE</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Oracle Database`, `#CVE`, `#remote-code-execution`, `#patching`

---

<a id="item-9"></a>
## [“Own Your Phone”宣言呼吁保障售后设备控制权与应用非歧视](https://www.ownyourphone.org/) ⭐️ 7.0/10

“Own Your Phone”倡议发布了一份宣言，主张终端用户在购买设备后对代码执行应拥有与厂商相当甚至更高的控制权，并且用户行使这一控制权的选择必须受到保护，不被应用和服务歧视。该网站上线后引发社区高度关注，在 Hacker News 上获得 756 分和 237 条评论，时间恰逢 Anna's Archive 相关应用关停之际。 它把设备所有权重新定义为数字权利问题，而非小众的折腾爱好，直接针对日益普遍的应用认证与完整性校验——这类机制正把使用定制 Android 的用户排除在日常服务之外。若该原则被采纳，将限制应用厂商和平台方如何对待使用第三方操作系统的用户。 该宣言建立在两条原则之上：一是“权力对称”，即终端用户在售后对代码执行的控制权绝不应低于厂商；二是“非歧视”，即这一选择不应被应用或服务惩罚。它属于倡导与政策声明而非技术规范，因此没有提供执行机制或合规标准，不过网站通过自托管的 Rybbit 公开了访问统计面板。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**背景**: 在 Android 上，解锁 bootloader 才能让用户安装未签名代码，包括 LineageOS、GrapheneOS 等第三方 ROM，而解锁通常需要恢复出厂设置并清空全部数据。但现实中，Google 的 Play Integrity API 等认证机制会把未认证构建标记为不可信，导致银行类应用、汽车智能钥匙应用及其他服务拒绝运行。许多定制 ROM 用户因此借助 Magisk、KernelSU 或 APatch 等工具伪装成认证构建，形成猫鼠博弈，而该倡议正是希望让这种对抗变得不必要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bootloader_unlocking">Bootloader unlocking - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持支持态度，认为“权力对称”与“非歧视”这两条核心表述最有价值，还有人注意到公开的统计面板并对此表示惊喜。主要反驳意见集中在现实层面：许多人的手机通过运营商分期付款，实际上并未真正拥有硬件；而汽车智能钥匙、打车、停车等日常应用背后的私营厂商没有动力去适配第三方 Android 或 Linux。也有人认为，随着借助大模型进行实验和开发的门槛不断降低，这项倡议显得尤为紧迫。

**标签**: `#digital rights`, `#right to repair`, `#device ownership`, `#Android`, `#consumer advocacy`

---

<a id="item-10"></a>
## [谷歌发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌推出了用于生产环境语音智能体的 Gemini Live 1（gemini-live-1），可通过 Google AI Studio 和 Gemini API 使用；同时发布 Gemini Live Duplex 1（gemini-live-duplex-1），这是其首个能够同时观看、聆听和说话的全双工模型。Duplex 1 新增了屏幕共享、异步工具调用和 Google 搜索 grounding 能力，用户可在 AI Studio 中试用，或通过 Live Interactions API 基于 WebRTC 与 WebSocket 进行构建。 全双工交互加上异步工具调用，打破了早期语音智能体僵硬的轮流对话瓶颈，使模型可以在工具运行的同时继续说话，并对用户在屏幕上展示的内容做出实时反应——这正是企业在实时客服与销售智能体中所需要的行为。同时推出面向生产的 Live 1 和面向前沿试用的 Duplex 1，表明谷歌开始在可靠性与能力两个维度上，与其他厂商的实时语音 API 正面竞争。 Gemini Live Duplex 1 主要针对英语进行优化，支持 2000 多种音色；根据 Google DeepMind 的模型卡，它主要基于 Gemini 3 Pro，并扩展了 Gemini 4 Hydrogen 的部分能力。此次发布将 Duplex 1 定位为在 AI Studio 中做压力测试与协作的模型，而 Gemini Live 1 则是面向全球生产环境上线的版本。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**背景**: 传统语音助手采用半双工的轮流模式：模型等你把话说完再回应，因此打断和语音重叠处理起来很别扭。全双工模型会同时处理输入和输出音频，可以在说话的同时聆听、随时插话，并对共享屏幕等视觉上下文做出反应。异步工具调用是与之相关的思路：让语音智能体在后台函数（数据库查询、搜索等）运行时继续保持对话，研究者认为这是实现自然实时智能体的关键模式。谷歌通过 Gemini API、用于低延迟音视频流式传输的 Live API，以及 Google AI Studio 目前推荐新项目使用的 Interactions API 来提供这些能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://aistudio.google.com/docs/live-api">Gemini Live API overview - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**社区讨论**: 尝试过这些模型的评论者反馈参差不齐：有人在使用 AI Studio 几分钟后发现屏幕上的文字转录比音频超前两三句，称体验“非常诡异”；还有人用 USB 麦克风加外放音箱（不戴耳机）复现了自反馈循环，模型虽然意识到了问题，却无法分离出自己的声音。也有人表示 Live 1 的体验“还不错”，并推测此次发布连同 Gemini Titanium、Neon 一起，标志着谷歌这个“沉睡的巨人正在苏醒”。

**标签**: `#AI/ML`, `#Voice Agents`, `#Google Gemini`, `#Realtime API`, `#Product Release`

---

<a id="item-11"></a>
## [Redis 确认遭入侵：26 个客户数据库共 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 发布安全事件披露公告，确认攻击者从其开发系统中窃取了 8.4 MB 的备份文件，涉及 26 个客户数据库。公司强调此次被泄露的数据量有限，并将这份公告本身作为事件报告透明度的示范。 Redis 是大量生产系统中缓存、会话存储和队列的基础设施组件，因此厂商层面的任何入侵事件都会引发对备份产物和内部开发环境安全防护的关注。这次披露也为行业争论提供了一个少见的正面样本——此前 Okta 等厂商因事件沟通不透明而受到广泛批评。 此次事件局限于 Redis 的开发系统，而非客户的生产环境，受影响数据为 26 个客户数据库的备份文件（RDB 快照），总大小为 8.4 MB。Redis 的表述暗示数据量小限制了危害程度，但备份文件中仍可能以明文形式包含敏感的键和值。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**背景**: Redis 是一种内存键值数据存储系统，广泛用于缓存、会话管理和消息队列，并通过名为 RDB 文件的快照将数据持久化到磁盘。访问令牌（access token）是授权客户端调用受保护资源的作用域凭证，目前通常只受权限范围（scope）和有效期的约束，而不限制其可读取的数据量。事件披露规范已成为行业的争议焦点，Okta 在 2023 年入侵事件中的处理方式就遭到强烈批评，批评者认为其最初的表述淡化了事件对客户的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.token.security/glossary/access-token">Access Token | Token Security</a></li>
<li><a href="https://www.thestack.technology/oktas-breach-disclosure-debate/">Okta breach disclosure triggers animus, stone throwing, reflection</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍称赞 Redis 报告清晰透明，有人直接点名 HashiCorp/IBM 作为对比，也有人打趣说自己一开始还以为“MB”这么小的数字是笔误。最有价值的讨论建议在访问令牌中增加一个“数量”维度——与读写权限范围和有效期并列——让本意只是读取小部分数据的令牌无法下载全部历史数据，不过该评论者也承认实现起来会相当复杂。另有少数回复较为随意，例如只是反问为何不自行托管 Redis。

**标签**: `#security`, `#data breach`, `#Redis`, `#access control`, `#incident response`

---

<a id="item-12"></a>
## [Fast.ai 文章指出：AI 忽视了数十年来关于“发现问题”的研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

Fast.ai 发表了一篇日期为 2026-12-09 的文章，指出当前的人工智能模型被设计为接收一个定义清晰、约束明确的问题并输出解决方案，而来自生物学、艺术和工业设计领域数十年的研究却表明，真正的价值来自在动手前进行长时间的探索、重新界定问题和迭代。文章强调了“问题空间与解决方案空间的共同演化”，并引用了一项课堂绘画实验：一半学生花多达 50 分钟探索不同排列组合后才动笔，另一半则几乎立刻开始。 文章对以“解决问题”为主导的 AI 能力评测框架提出了质疑：如果未来的系统只在表述清晰的问题上训练和评估，它们就会错过工程与创造性工作中创造大部分价值的环节。这对 AI 实验室如何设计模型与智能体，以及教育者和知识工作者如何决定把哪些工作交给 AI，都有直接影响。 文章强调，最难的问题很少以明确界定的问题空间或解决方案空间的形式出现，并区分了“自动化某项任务”和“与系统协作”——后者应帮助用户寻找假设，而不仅仅是寻找证据。正如评论者所指出的，文章标题实际上夸大了其论点：作者主张的是 AI 忽视了这些研究，而不是 AI 削弱或否定了它们。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**背景**: 设计学与创造性过程的大量文献区分了“发现问题”与“解决问题”：专家通常在收敛到某个解决方案之前，会花不成比例的时间去探索、重新界定问题并生成候选问题，而新手则过早锁定第一个框架。设计思维研究也把迭代描述为暴露误解、重新界定问题的手段，而不仅仅是满足既定需求的过程。相比之下，当前的 AI 模型和基准测试几乎总是评估那些目标和约束都写得清清楚楚的任务，文章认为这种做法悄悄地把相反的假设写进了系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving...</a></li>
<li><a href="https://insightdigest.net/design-thinking-creative-leadership-stanford/">Design Thinking Transforms Teams: Stanford D School's Blueprint for...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者总体上认同文章实质内容，但对标题提出了质疑：gavmor 认为标题“说反了”，文章真正的论点是 AI 忽视这些研究；iainmerrick 则认为，如果你接受“找出正确的问题仍需自己完成”，那么拥有广博背景知识的前沿模型是检验假设的绝佳伙伴。也有人看重文章中“自动化与协作”的区分，把与 AI 的往返交流比作与同事讨论，并引用了学生探索长达 50 分钟的实验细节。

**标签**: `#AI`, `#problem-finding`, `#education`, `#human-AI collaboration`, `#design-research`

---

<a id="item-13"></a>
## [Opensky：开源语音智能体，号称 OpenAI Skydive 的免费替代品](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

GitHub 上的开源项目 Opensky 发布，采用 MIT 许可证，是一个免费的桌面 AI 智能体，可通过语音或文本指令操作应用程序，定位为 OpenAI Skydive 的替代方案。该项目在 Hacker News 上获得 444 分和 117 条评论，有评论者指出该仓库在大约两天内由多名贡献者累计提交了约 356 个并非琐碎的 commit。 OpenAI 的 Skydive 仅在符合条件的 Pro 和 Business 订阅用户的 ChatGPT macOS 应用内运行，因此一个可审查、可自托管、可离线运行的免费替代品直接回应了隐私与厂商锁定的担忧。这一事件也说明，如今多贡献者协作的开源项目能够多快地拼装出 proprietary 功能的可信竞争对手，尽管其质量与架构上是否真正对等仍未得到证明。 据项目官网介绍，Opensky 可借助 ChatGPT 或 Gemini Live 驱动桌面操作，也可通过 Ollama 和 Whisper 完全离线运行，并公开了延迟测量数据与测试设置。Hacker News 上的批评者指出演示视频经过了加速处理——文档称 73 秒的工作被压缩进 33 秒的视频——并事后配上了 AI 语音，同时质疑这种先转写再执行的串行流水线能否与直接消费音视频流的模型竞争。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**背景**: OpenAI 的 Skydive 是 ChatGPT macOS 桌面应用中的新界面，允许用户用语音指挥 ChatGPT，同时它会在电脑上实时操作并持续串流实时视频与音频；OpenAI 声称其响应速度至少比此前的 computer-use 技术快 17 倍，并把某项基准测试的任务耗时从约 11 分钟缩短到 2 分钟左右。Opensky 瞄准同一类语音驱动的桌面控制场景，但它是开源的，并支持通过 Whisper 进行本地语音识别、通过 Ollama 使用本地模型。这类语音转文本流水线通常先转写音频再对文本执行动作，相比原生接收音视频流的端到端模型会带来串行延迟。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://saadkamal.github.io/opensky/">Opensky — The best open - source alternative to OpenAI Skydive</a></li>
<li><a href="https://github.com/saadkamal/opensky">saadkamal/ opensky : The best open - source alternative to OpenAI ...</a></li>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>

</ul>
</details>

**社区讨论**: 社区情绪整体对开源进展的速度以及本地化、尊重隐私的推理前景表示兴奋——一位从事无障碍与语音工作流的用户表示自己 "不愿意把灵魂卖给 OpenAI"，并对开源社区推进之快感到震惊。与此同时，评论者对宣传提出了尖锐质疑：他们指出演示视频经过加速并配音，质疑串行流水线能否与直接消费音视频流的模型竞争，并认为这种计时方式 "看起来不太妙"。也有人认为贡献速度本身就值得注意，有人感叹如今多人协作能在如此短的时间内做出这种水平的项目 "相当疯狂"。

**标签**: `#open-source`, `#AI`, `#speech-recognition`, `#real-time-inference`, `#privacy`

---

<a id="item-14"></a>
## [Xorg-Server 26.1.0 发布，旧版 NVIDIA 驱动兼容性被破坏](https://lists.x.org/archives/xorg-announce/2026-December/003775.html) ⭐️ 7.0/10

X.Org 基金会发布了 Xorg-Server 26.1.0，这是该服务器五年来的首个大版本更新，覆盖 Xorg、Xephyr、Xnest、Xvfb、Xwin 和 Xquartz 等非 Xwayland 服务器。此次发布破坏了与旧版 NVIDIA 专有驱动（如 470xx 和 390xx 系列）的二进制兼容性。 这一 ABI 断裂会影响依赖 X11 的旧款 NVIDIA GPU 用户（如 Kepler 及更早型号），他们可能需要改用 XLibre 分支或采用变通方案。这也为 Xorg 向 Wayland 的整体迁移增添了紧迫性，例如 KDE Plasma 6.8 已转向仅支持 Wayland。 该版本将 Xwayland 拆分为独立项目，移除了 autoconf 构建系统，并清理了遗留代码。受影响的 NVIDIA 驱动用户可能需要使用 IgnoreABI 变通方案或转向 XLibre 分支；据报道，XQuartz 2.8.7 和 2.9.0 beta1 已使用 26.1 分支。

hackernews · marmight · 12月16日 19:55 · [社区讨论](https://news.ycombinator.com/item?id=50925118)

**背景**: Xorg 是 Linux 及其他类 Unix 系统上传统的 X11 显示服务器，负责管理显示、输入设备和客户端窗口。NVIDIA 专有驱动通过二进制 ABI 接入 Xorg，因此服务器端的 ABI 变化可能导致旧版驱动无法加载，除非使用兼容性选项。Wayland 是许多桌面环境正在采用的新显示协议，而 Xwayland 允许旧式 X11 应用在 Wayland 合成器下运行。XLibre 是 Xorg 服务器的一个社区分支，被视为需要保留旧硬件和驱动兼容性的用户的一个选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/xorg-server-26-1-0-gkbqmtonr">Xorg-Server 26.1.0 - daily.dev</a></li>
<li><a href="https://www.linuxcompatible.org/story/xorg-server-2610-release-candidate-drops-xwayland-kills-autoconf-and-strips-legacy-code/">X.Org Server 26.1.0 Release Candidate Drops Xwayland, Kills ...</a></li>
<li><a href="https://github.com/X11Libre/xserver/issues/158">Fix support for proprietary Nvidia driver v57x #158 - GitHub</a></li>

</ul>
</details>

**社区讨论**: 评论者主要关注 NVIDIA 兼容性断裂问题，有人建议使用 Kepler 及更旧硬件的用户考虑 XLibre 分支；其他人则提到 Wayland 迁移仍在推进，KDE Plasma 6.8 已仅支持 Wayland。讨论中还包含对 22 年前从 XFree86 迁移到 Xorg 的怀旧、关于 XQuartz 2.8.7 和 2.9.0 beta1 使用 26.1 分支的提示，以及用户终于从系统中移除 Xorg 的反馈。

**标签**: `#Xorg`, `#Linux`, `#Display Server`, `#Wayland`, `#Release`

---

<a id="item-15"></a>
## [Meta 发布低价模型 Muse Ember 1.1，主打智能体日常任务](https://dev.meta.ai/models/muse-ember) ⭐️ 7.0/10

Meta AI 发布了 Muse Ember 1.1，作为其效率定位档位中 Muse Ember 的继任者，输入与输出 token 价格下调约 30%，并以极高的性价比获得好评。据 Artificial Analysis 数据，它在智能指数上得分为 41，是目前得分超过 30 分的最便宜模型。 对于工具调用、路由、信息抽取、编码子任务这类需要成千上万次重复调用的智能体工作负载，一个更便宜但依然能打的模型会改变整体编排的经济性——开发者可以并行铺开大量智能体，而不用精打细算地省 token。同时它也加剧了低价档位的价格竞争，Meta 如今要直接与 DeepSeek Flash 这类廉价模型正面交锋。 Muse Ember 1.1 提供 100 万 token 上下文窗口，支持文本、图像、视频、音频和 PDF 输入，并且不论上下文长度都采用统一费率——需要注意的是，它明确定位为承担重复性智能体子任务的模型，而非前沿级推理。社区测试者称其价格约为更高档位 Muse Spark 1.3 缓存读取、输入、输出费率的 1/5/8%，并认为在自身工作负载上它的“思考锐度”甚至优于后者。

hackernews · nthypes · 12月16日 20:31 · [社区讨论](https://news.ycombinator.com/item?id=50925648)

**背景**: Meta 的 Muse 家族按能力分层：较大的 Muse Spark 系列负责重度推理，较小的 Muse Ember 系列则承担智能体全天重复执行的高频低成本任务，例如工具调用、路由决策、信息抽取和长文档解析。在多智能体架构中，通常由一个强力的“编排者”模型负责规划与审阅，多个更便宜的“工人”模型并行执行，因此工人模型的费用往往主导整体账单。正因如此，更便宜的工人模型让“暴力并行”（同一个问题同时扔给很多智能体）在经济上变得可行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/muse-ember-1-1">Meta 's Muse Ember 1 . 1 scores 41 on the... | Artificial Analysis</a></li>
<li><a href="https://anyrouter.dev/model/meta/muse-ember-1.1">Muse Ember 1 . 1 · meta · pricing & API · AnyRouter</a></li>
<li><a href="https://openrouter.ai/meta/muse-ember">Muse Ember - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: 评论者总体对它的性价比表示认可：有人对 Muse Ember 做了静态代码分析（SAST）防御方向和智能体式渗透测试方向的评测，认为以这个价格表现相当惊艳；还有人在免费 token 活动期间用更强的编排模型同时调度十几个 Ember 1.1 工人，结果发现瓶颈反而是那个编排模型。也有人指出它在编码任务上与 DeepSeek Flash 表现相当并称赞免费促销活动；不过有评论者抱怨，即使借助网页搜索，能力不错的模型也难以整理出常见基准的简单对比表格，说明该模型发布初期可用的横向评测资料仍然稀缺。

**标签**: `#LLM release`, `#AI models`, `#Model pricing`, `#Benchmarking`, `#Meta AI`

---

<a id="item-16"></a>
## [开发者用调试描述文件追查 iOS“系统数据”占用之谜](https://sebastian.io/blog/tracking-ios-storage-system-data) ⭐️ 7.0/10

一位开发者发表博客文章，详细介绍了排查 iOS“系统数据”存储类别究竟被什么占满的方法论，依靠苹果的调试描述文件与 sysdiagnose 日志分析，而非盲目删东西试错。文章展示了如何从设备上提取比“设置”应用里那根灰色条更细粒度的存储遥测数据，并指出有些文件除了恢复出厂设置再恢复备份之外根本无法删除。 “系统数据”异常膨胀是一个普遍存在、却缺乏文档说明的 iOS 痛点：有评论者称其 128GB 的 iPhone 15 Pro 上有约 64GB 被系统数据与 iOS 占据，甚至完整抹掉并恢复后仍会再次被填满，常用应用不断被卸载腾空间。一套可复现的诊断方法让这种不透明的平台行为变得可被用户和苹果工程师真正分析和讨论。 该方法依赖调试用配置描述文件（作者特别指出仅蓝牙描述文件就很有用）和 sysdiagnose 日志来逐一列举存储占用者，但作者也承认，除了恢复出厂设置再恢复备份之外，目前仍然没有受支持的方式从手机本身删除这些文件。

hackernews · skimberk1 · 12月16日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50921498)

**背景**: 在 iOS 上，“系统数据”是“设置 > 通用 > iPhone 储存空间”里的一个兜底分类，收纳系统无法归入照片、App 或媒体的所有内容——缓存、日志、Siri 语音、流媒体缓冲区以及残留的更新文件，在健康设备上通常只有 5 到 12GB 左右。底层的 APFS 文件系统又添了一层困惑：它采用写时复制（copy-on-write）并支持快照（用于备份），因此一个文件在所有引用它的快照消失前并不能真正释放，使得“可用空间”和“删除”的概念变得相当模糊。苹果面向开发者的反馈工具本身就提供配置描述文件与日志，专门用于帮助工程师诊断此类问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cleanor.app/reference/apfs-snapshots">APFS Snapshots : Hidden Storage on iPhone & Mac</a></li>
<li><a href="https://developer.apple.com/feedback-assistant/profiles-and-logs/">Profiles and Logs - Feedback Assistant - Apple Developer</a></li>
<li><a href="https://cleanor.app/blog/what-counts-as-system-data-a-plain-english-breakdown">What Counts as iPhone System Data? Plain Breakdown</a></li>

</ul>
</details>

**社区讨论**: 评论区情绪以挫败感和共鸣为主：多人报告 27 至 64GB 的不明系统占用、常用 App 不断被卸载，有人称完整抹除并恢复只能暂时缓解。也有人补充了技术背景，解释 APFS 的写时复制与备份快照如何让“已删除”和“可用空间”变得含义模糊；一位曾自己尝试用 sysdiagnose 分析的评论者表示，自己完全没想到调试描述文件这条路。

**标签**: `#iOS`, `#APFS`, `#storage`, `#debugging`, `#Apple`

---

<a id="item-17"></a>
## [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌宣布推出 Gemini Titanium，这是一款用于网络安全防御的前沿 AI 模型，并在 Hacker News 上引发关于风险分类、仅限企业受限访问以及小型开发者能否切实受益的争论。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**标签**: `#AI/ML`, `#cybersecurity`, `#Google Gemini`, `#model releases`, `#AI safety and access control`

---

<a id="item-18"></a>
## [Allstate 承认其系统几乎持续遭受 AI 机器人攻击](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate 发布服务更新公告，称其系统几乎持续不断地遭到 AI 驱动的机器人攻击，并表示已撤销滞纳金、为已失效的保单恢复效力，以免客户遭受经济损失或失去保障。该公告还承诺对受影响客户的其他损失进行补救，并在 Hacker News 上引发了关于自动化、自适应攻击正成为企业基础设施常态的大规模讨论。 这是一家大型保险公司少有的公开承认：AI 规模的机器人攻击已成为持续的运营常态，而非孤立事件；其主动补偿客户的做法，也为企业在 AI 驱动的服务中断后应如何赔付用户树立了早期先例。各行业的安全团队都在关注此事，因为这种全天候持续探测公网系统的模式已被广泛遭遇，只是公开披露的很少。 该 Hacker News 帖获得约 435 分、335 条评论，从业者表示高级机器人已越来越多地能够绕过 Cloudflare 企业级边缘防护，漏洞也正被 AI 工具动态发现并利用。评论者还提出可类比航空业在服务中断时的赔偿监管规则，同时指出该公告只是事件披露，并未给出攻击手法或受影响系统范围的技术细节。

hackernews · deroe · 12月16日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**背景**: AI 驱动的机器人攻击是由使用机器学习或生成式 AI 的软件实施的自动化恶意行为，它们能够模仿人类行为、自适应地绕过防御并规模化滥用；这与过去遵循固定脚本、可用静态特征签名拦截的旧式机器人不同。例如 Cloudflare 的机器人管理依靠机器学习和行为分析来区分恶意流量与真实用户，而自适应机器人正越来越多地专门设计用来击破这类检测。与此同时，自动化漏洞管理工具和 AI 辅助的漏洞发现也加快了攻防双方发现与利用弱点的速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/ai-powered-bot-attacks/">What Is AI - Powered Bot Attacks ? Definition & Examples</a></li>
<li><a href="https://www.cloudflare.com/products/bot-management/">Bot Management - Cloudflare</a></li>
<li><a href="https://salt.security/es/blog/apis-the-new-target-for-ai-powered-attacks">APIs Are the New Target for AI-Powered Attacks & Threats</a></li>

</ul>
</details>

**社区讨论**: 整体情绪认为这是全行业普遍现象而非 Allstate 独有，评论者称赞其比同行更透明，同时描述自己所在机构也面临持续存在、能绕过 Cloudflare 的机器人和被动态发现的漏洞。有评论提出可类比航空业中断赔偿规则的监管思路，也有人担忧 AI 可能严重破坏开放互联网；另有持怀疑态度的一方认为，暴露在公网的系统一直都被机器人持续扫描，因此用“AI”作标题更多是噱头而非真正的变化。

**标签**: `#ai-security`, `#cybersecurity`, `#bot-attacks`, `#cloudflare`, `#vulnerability-management`

---

<a id="item-19"></a>
## [研究者用 LEAN 形式化税法，在 202 个国家税法中搜寻漏洞](https://www.schneier.com/blog/archives/2026/12/hacking-the-law.html) ⭐️ 7.0/10

安全研究者 Bruce Schneier 在其博客中介绍了 Lexifina 的新工作：该团队将美国税法典（美国法典第 26 卷）翻译为 Lean 证明助手可处理的形式化表述，随后用形式化方法在 202 个国家的税法中搜索新的漏洞。据称他们检测出超过 1000 个此前未知的漏洞，并公开了一个名为 lean-us-law 的代码仓库，其中包含用 Lean 4 写成的现行美国联邦与州法律。 这项工作验证了 Schneier 在 2021 年提出的预测：AI 能够在税法这类基于规则的系统里系统地找出漏洞与利用方式；它也证明了形式化验证工具可以被用来审查法律条文，以远超人类律师的规模发现起草缺陷。这可能改变律师事务所、会计师和监管机构审查法律文本的方式，把规则手册变成可被机器检验的规约。 Schneier 强调这仍处于早期阶段：并非由 AI 自主发现漏洞并提交税表，而是由系统标出候选漏洞，再由人类“黑客”——律师和会计师——核实后才加以使用。他还指出，类似做法很可能已经在大投行的内部在进行。

rss · Schneier on Security · 12月16日 12:02

**背景**: Lean 是一个免费开源的证明助手与函数式编程语言，建立在带归纳类型的构造演算之上；它让人把数学与逻辑命题写成机器可以检验的形式，并已在工业界使用，例如用于对 AWS 的 Cedar 授权策略语言进行形式化验证。把法律条文形式化，就是把每一条法律条款翻译成这种可由机器检验的表示（尽量贴近法条原文的措辞），再用官方给出的算例（例如美国国税局表格说明中的算例）加以校验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lexifina.com/blog/formalizing-the-us-tax-code">Formalizing the US tax code - Lexifina</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://lean-lang.org/">Lean Programming Language</a></li>

</ul>
</details>

**标签**: `#formal methods`, `#AI`, `#tax law`, `#Lean theorem prover`, `#legal tech`

---

<a id="item-20"></a>
## [Angie Jones 谈 AI 智能体的构建、测试与安全](https://newsletter.pragmaticengineer.com/p/building-ai-agents-with-angie-jones) ⭐️ 7.0/10

在《The Pragmatic Engineer》通讯的访谈中，Agentic AI Foundation 副总裁 Angie Jones 谈到，Block 的工程师 AI 采用率已达到约 95%，但交付速度几乎没有提升，并分享了构建、测试和保护 AI 智能体的实用经验。她还介绍了 Agentic AI Foundation 的工作——该基金会由 Linux 基金会托管，于 2025 年 12 月宣布成立，旨在以中立治理方式推动开源智能体 AI 的发展。 近乎普及的 AI 工具使用率与并未改善的交付速度之间的落差，说明仅靠“采用”并不能带来生产力，这也促使工程管理者重新思考度量指标、流程重构以及评审与测试实践。随着智能体承担越来越多自主操作，关于测试与安全防护的建议对当下正在交付智能体功能的团队具有直接参考价值。 该条目是访谈的内容摘要而非完整逐字稿，因此 Block“95% 采用率但交付速度未变”背后的具体原因只能看到大致轮廓。Block 因开源自研智能体框架 Goose 而备受关注，也与 Agentic AI Foundation 有公开关联，这让该访谈在真实生产经验方面具有较高的参考价值。

rss · The Pragmatic Engineer · 12月16日 17:06

**背景**: 所谓智能体 AI（Agentic AI），指的是不仅能回答提示词，还能围绕目标进行规划并采取行动的 AI 系统，它通常会自主调用工具、修改代码或系统状态。与测试传统软件相比，测试和保护这类智能体更难，因为其行为具有概率性、动作空间是开放式的，从而带来了权限控制、监控与人工评审等方面的挑战。Agentic AI Foundation 于 2025 年 12 月 9 日宣布成立，是 Linux 基金会托管的一项计划，旨在以中立治理方式协调开源智能体 AI 项目——它与 CNCF、PyTorch 基金会和 OpenSSF 同属 Linux 基金会体系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Agentic_AI_Foundation">Agentic AI Foundation</a></li>
<li><a href="https://en.wikipedia.org/wiki/Agentic_AI_Foundation">Agentic AI Foundation</a></li>
<li><a href="https://block.xyz/ai">Block - AI</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#software engineering`, `#developer productivity`, `#AI adoption`, `#security`

---

<a id="item-21"></a>
## [Ben Thompson：Skydive 被高估，Claude Widgets 战略意义更大](https://stratechery.com/2026/skydive-the-transition-period-claude-widgets/) ⭐️ 7.0/10

在最新一期 Stratechery 文章中，Ben Thompson 认为 OpenAI 新推出的 Skydive——ChatGPT 桌面应用内的 computer use 界面——技术上令人印象深刻，但重要性被高估；相比之下，Anthropic 的 Claude Widgets 功能在战略上更具分量，并让 Apple 陷入尴尬境地。 这一观点把注意力从炫目的 AI 智能体演示转向平台层：如果第三方模型能够直接为用户生成放在主屏上的小组件，操作系统厂商自身个性化入口的价值就会被削弱，Apple 对 iOS 体验的掌控力也将更易被挑战。 OpenAI 称 Skydive 能以“远快于人类的时间”完成复杂的桌面任务，用户通过 ChatGPT 桌面应用左下角的新图标即可调用；而 Claude 生成小组件的功能仅限 Pro、Max 和 Ultra 订阅用户使用，并需要 iOS/iPadOS 26.4 及以上，或 Android 12 及以上并搭配 Android System WebView 140 及以上版本。

rss · Stratechery · 12月16日 11:00

**背景**: Skydive 是 OpenAI 为 ChatGPT 打造的 computer use 界面，让助手能够直接操作用户的桌面，而不仅仅是用文字作答。相比之下，Claude Widgets 允许 Claude 生成自定义手机小组件，这些小组件位于 iOS 或 Android 主屏上，并可读取用户已连接并授权的应用或网站数据。在平台经济中，谁提供主屏这一入口，谁就站在用户与操作系统之间，这正是 Thompson 对这两次发布给出不同评价的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use">OpenAI claims ChatGPT will use your computer faster than... | The Verge</a></li>
<li><a href="https://claude.com/resources/articles/make-widgets">Make your own phone widgets with Claude | Claude by Anthropic</a></li>
<li><a href="https://adigitalboom.com/tech/claude-widgets/">Claude Widgets : How to Make One for Your iPhone or Android</a></li>

</ul>
</details>

**标签**: `#AI`, `#Claude`, `#Apple`, `#platform strategy`, `#industry analysis`

---

<a id="item-22"></a>
## [字节跳动豆包日活跃用户突破 1 亿](https://t.me/zaihuapd/45810) ⭐️ 7.0/10

据援引内部人士的报道，字节跳动旗下 AI 智能助手应用豆包的日活跃用户数（DAU）已突破 1 亿大关。报道称，豆包是字节跳动历史上推广费用最低的破亿 DAU 产品。 这是中国消费级 AI 助手达到大众市场规模的一个少见且具体的里程碑，而以远低于以往的推广投入达成，说明其增长更多来自自然留存而非买量拉动。这将提高 DeepSeek、Kimi、通义千问等国产助手的竞争门槛，也意味着 AI 聊天应用正在从尝鲜工具变成主流消费品。 该消息仅为一句话报道，未披露达成日期、对比基准、收入等支撑数据，因此“推广成本最低”的说法依赖未具名的内部人士。作为背景，豆包于 2023 年 8 月上线，据报道截至 2025 年 10 月月活跃用户约 1.72 亿，并已发展为涵盖豆包 2.0 系列大模型、多端应用与智能硬件的生态体系。

telegram · zaihuapd · 12月16日 10:47

**背景**: 豆包是字节跳动推出的多功能 AI 智能助手与移动应用，2023 年 8 月上线，是其大模型领域的核心应用，重点面向个人助理场景，并衍生出豆包 AI 手机、车用助理等系统级产品。字节跳动还在火山引擎上对豆包大模型采取激进定价，例如豆包 Pro 32k 每千 tokens 定价 0.8 厘、128k 为 5 厘，以拉动企业与开发者调用。本消息提及的日活跃用户数（DAU）统计单日内活跃的去重用户，通常比月活跃用户更能反映用户的使用习惯。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/豆包_(聊天机器人)">豆包 (聊天机器人) - 维基百科，自由的百科全书</a></li>
<li><a href="https://aiqicha.baidu.com/details/ugknowledge?id=4da493d706b164e6b2e821ff998ed143">北京字节跳动科技有限公司豆包 - 爱企查</a></li>
<li><a href="https://www.tmtpost.com/7420295.html">你光看见 豆 包 火了，却没见 豆 包 背后的 大 模 型 有多卷-钛媒体官方网站</a></li>

</ul>
</details>

**标签**: `#AI`, `#ByteDance`, `#Doubao`, `#consumer AI`, `#China tech`, `#product metrics`

---

<a id="item-23"></a>
## [小米射频团队再登 IEDM 2026，发布面向 6G 的低压氮化镓功放芯片](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

12 月 16 日，小米技术披露，小米手机部联合苏州能讯高能半导体、香港科技大学完成的论文入选第 72 届国际电子器件大会（IEDM 2026），这是该团队继去年首次亮相后连续第二年获得这一顶会认可。论文率先报道了覆盖 U6G 候选频段（6.425–7.125 GHz）的高效率宽带低压氮化镓（GaN）射频功放芯片，在 10V 供电与连续波测试条件下实现 57% 功率附加效率与 39 dBm 饱和输出功率。 氮化镓器件通常需要 28V 量级的供电，与手机电池电压天然不兼容，因此这次在 10V 下实现高效率，等于移除了氮化镓进入手机射频前端的一大门槛。在上 6 GHz 频段已被 WRC-23 确定为 6G 主要候选频谱的背景下，一款覆盖 6.425–7.125 GHz 的宽带高效功放，可能影响未来 6G 手机如何实现 U6G 发射，也让小米及其国内代工伙伴在射频前端供应链中占据了先发位置。 该芯片面向 6.425–7.125 GHz 的 U6G 候选频段，在 10V 供电、连续波测试条件下给出 57% 功率附加效率与 39 dBm（约 8W）饱和输出功率。由于成果来自研究论文而非量产产品，诸如调制信号下的线性度、手机形态下的散热表现，以及机内如何产生 10V 供电轨等关键问题，仍有待商业化前解决。

telegram · zaihuapd · 12月16日 13:37

**背景**: 氮化镓（GaN）的击穿场强远高于硅和砷化镓，因此能提供很高的功率密度与效率，但这一特性也把典型工作电压推到 28V 以上——这对基站很合适，对使用约 4V 电池的手机却很不友好。功率附加效率（PAE）是衡量此类功放的标准指标，因为它把输入射频驱动功率也计入其中，而不仅仅看直流到射频的转换效率。IEDM 是半导体器件研究的顶级会议之一；6G 目前由 ITU-R 在其 IMT-2030 框架下推进标准化，其中 6.425–7.125 GHz 频段已在 WRC-23 上被确定为新增移动频谱的候选频段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Power-added_efficiency">Power - added efficiency - Wikipedia</a></li>
<li><a href="https://compoundsemiconductor.net/article/97907/GaN_beyond_the_basestation">GaN: beyond the basestation - News | Compound Semiconductor</a></li>
<li><a href="https://www.gsma.com/connectivity-for-good/spectrum/one-year-since-wrc-23-where-are-we-now-with-6-ghz/">Where are we now with 6 GHz? - Spectrum - gsma.com</a></li>

</ul>
</details>

**标签**: `#GaN power amplifier`, `#6G`, `#RF semiconductor`, `#IEDM`, `#Xiaomi`

---