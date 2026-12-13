---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 63 条内容中筛选出 14 条重要资讯。

---

1. [OpenAI 发布 Lean 仓库，声称证明 abc 猜想与扩展黎曼假设](#item-1) ⭐️ 9.0/10
2. [联发科 mt_wifi 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](#item-2) ⭐️ 9.0/10
3. [作者用一块 GPU 和不到 100 美元找出阿尔茨海默病论文中的重复图像](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 关键安全更新](#item-4) ⭐️ 8.0/10
5. [MIT 广义黎曼假设参考页引发 Hacker News 关于 AI 证明价值的争论](#item-5) ⭐️ 7.0/10
6. [TableTop-Beamer：面向桌面棋盘游戏的氛围投影映射](#item-6) ⭐️ 7.0/10
7. [Zinc 项目在 FPGA 硬件上实现 OCaml ZINC 字节码机](#item-7) ⭐️ 7.0/10
8. [Debian Linux 成功在搭载 Apple A12Z 芯片的 2020 款 iPad Pro 上启动](#item-8) ⭐️ 7.0/10
9. [Sebastian Raschka 梳理中美大模型如何互相借鉴技术思想](#item-9) ⭐️ 7.0/10
10. [微软呼吁美国立法，禁止发布破解加密与自主自我改进的 AI 能力](#item-10) ⭐️ 7.0/10
11. [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](#item-11) ⭐️ 7.0/10
12. [Anthropic 数学家称用 Claude 证明了黎曼猜想并已用 Lean 编码](#item-12) ⭐️ 7.0/10
13. [印度拟自 2027 年 1 月 1 日起要求 WhatsApp 等通讯应用新账号必须绑定 SIM 卡](#item-13) ⭐️ 7.0/10
14. [Tracebit 实验：电子游戏干扰使 AI 攻击代理目标完成率下降 21%](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 Lean 仓库，声称证明 abc 猜想与扩展黎曼假设](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 发布了一份日期为 2026 年 12 月 11 日的预印本和 Lean 仓库，声称给出了 abc 猜想与扩展黎曼假设的形式化证明。该仓库还列出了包括 Schanuel 猜想在内的相关结果，社区成员报告称不含 mathlib 的 Lean 代码约有 10 万行。 如果这些形式化证明经得起独立审查，abc 猜想和扩展黎曼假设将是数论中具有范式转变意义的结果，同时这次发布也将成为 AI 辅助机器验证数学的重要展示。它还可能加剧 AI 实验室之间的竞争，并改变数学家评估和信任形式化证明的方式。 社区成员指出，不含 mathlib 的 Lean 开发总量约为 10 万行，其中 ABC 部分约 2.7 万行，Transcendence 部分约 7 万行。独立验证仍需审查形式化定义、公理，以及 Lean 陈述是否精确对应原本的数学猜想。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé和 Masser 于 1985 年提出，关注满足 a + b = c 的互素正整数 a、b、c，并预测 c 可由 abc 的不同素因子乘积给出很强的上界；许多数论结果都可由此推出。Lean 是一种交互式定理证明器，可以机械地检查形式化证明，而 mathlib 则是大型共享的形式化数学库。扩展黎曼假设将黎曼假设推广到数域的 Dedekind zeta 函数，断言其非平凡零点位于临界线上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://www.microsoft.com/en-us/research/project/lean/">Lean - Microsoft Research</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>

</ul>
</details>

**社区讨论**: 评论者对这次发布似乎包含一个独立于 Levent Alpöge 此前 GRH 结果的扩展黎曼假设证明感到兴奋，认为三周内出现了两个不同的 RH 证明。也有人质疑 Alpöge 为何预先宣布结果却未发布，同时一些用户强调了证明规模分解以及该批次包含 Schanuel 猜想。

**标签**: `#mathematics`, `#theorem-proving`, `#Lean`, `#AI-for-math`, `#number-theory`

---

<a id="item-2"></a>
## [联发科 mt_wifi 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

12 月 12 日，安全研究人员 Mohammed al-Ramadany 在 oss-security 邮件列表公开了联发科专有 mt_wifi 接入点驱动中的一组漏洞，并在 GL.iNet GL-MT6000 上完成了演示：攻击者无需口令即可接入 WPA2 或 WPA3 网络、恢复 WPA3 的 SAE 会话密钥，还能在认证前触发路由器重启。他表示自己检查过的所有固件版本均未修复。 联发科 Wi-Fi SoC 被大量消费级路由器与接入点采用，其中也包括许多 OpenWrt 设备，因此默认厂商 AP 驱动中的漏洞影响的不是某一家产品线，而是全球范围的庞大装机量。由于绕过发生在 Wi-Fi 安全标准之下，更长的口令或仅启用 WPA3 都无法缓解，唯有厂商发布新固件才行。 该认证绕过是一个两步攻击，在强制启用 PMF（802.11w）的纯 WPA3 网络和 WPA2-PSK 网络上均有效，且在 WPA2 场景下无需合法客户端在线。这不是口令恢复攻击：研究人员还单独演示了 SAE 会话密钥恢复，以及可在认证前触发接入点重启的拒绝服务，并指出他检查的固件版本中并没有修复。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: mt_wifi 是联发科的专有 Wi-Fi 驱动，随厂商固件分发，用于基于其 Wi-Fi SoC 的接入点；它实现了 802.11 的接入点与安全逻辑，包括 WPA2 的四次握手和 WPA3 的 SAE（对等实体同时认证）交换——后者以口令认证密钥交换取代 PSK 握手，以抵御离线字典攻击。PMF（802.11w）用于防止管理帧被伪造，是 WPA3 认证的强制要求，因此一个在强制开启 PMF 时仍然生效的绕过，直接击穿了 WPA3 的核心承诺。通过 WPA3 认证的设备本应能抵御的正是这类攻击，这也是该发现被拿来与早前可未授权远程攻陷家用路由器的博通 Wi-Fi 解析器漏洞相比较的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/Ab6bip_PREMmax5r7AE8ue-I4U4kTVJ17VBw_05LgBAeT4yKXJcDruNO08uN-I_znXQBQAaSSFHlAcEsEliGp-QcraUyoR-_C0aC9wXSQFSaA8a3eghTs1ZvtlqAp6bq7mVxagPq3LXJahQTuzmdHh4UZ_Dr2fzxR0wb78KA0ctgJS1EvH91qGVUlG9n_MBoLOV6EtcX3H9nVhKJSNtrlfCnzYMqx9W2A3RG1hgS0pMuWeNUCA">Researcher discloses MediaTek mt_wifi driver flaws enabling WPA2/WPA3 bypass and SAE key recovery — The Factum</a></li>

</ul>
</details>

**社区讨论**: 评论者主要关注供应链层面的规模问题——联发科几乎是各类 AP 与路由器的默认 SoC 供应商，也深受 OpenWrt 社区青睐——并将其与博通 Wi-Fi 协议栈解析器漏洞（“One Parser, Two Bugs, Many Routers”）相类比，指出其中一个漏洞因博通认为没必要而根本没有分配 CVE。也有人回忆起早年那些即使在界面中“关闭”WPS 后仍可被利用的 WPS 认证绕过漏洞；一位 GL.iNet MT-6000 用户还提到，自己路由器的 SSH 默认绑定所有接口且开启了密码认证，因而暴露在公网上。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerability-disclosure`, `#routers`

---

<a id="item-3"></a>
## [作者用一块 GPU 和不到 100 美元找出阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 公布了一项自动化的图像取证实验：用一块 GPU 将某位研究者的论文中每一处图像区域与该作者其他论文中的图像区域逐一比对，在允许裁剪、缩放、旋转、镜像、重新着色和对比度反转的情况下寻找出现在不同论文中的相同像素。据称整个项目在单块 GPU 上只花了几天的计算时间和不到 100 美元。 这项工作表明，大规模检测重复图像（科研草率或造假的一个典型特征）如今便宜到一个人利用周末就能完成，这也让外界质疑：为什么出版商和期刊至今没有对每一篇投稿都运行这类检查。它同时进一步卷入了关于阿尔茨海默病研究中有多少建立在不可靠或被操纵数据之上的长期争论。 该流程的比对范围限于单个作者本人的全部论文，而不是全球所有论文；评论者还指出了现实障碍，例如被撤稿的论文会丢失图片文件，而美国国立卫生研究院（NIH）的作者稿件往往根本没有存缴图片。匹配过程有意对常见的图片重复使用形式做了归一化处理，因此被标记的图片对仍需人工复核，以区分真正的重复使用和合理复用。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 生物医学论文通常包含免疫印迹（Western blot）和显微图像等图件，而用同一张图像代表不同实验是科研不端行为最常见的警示信号之一。期刊历来依赖 Elisabeth Bik 这类志愿“打假者”以及 PubPeer 等发表后评议平台来发现此类案例，而不是在投稿阶段进行自动化筛查。阿尔茨海默病研究尤其受到关注，因为此前的调查对支撑“淀粉样蛋白假说”（即淀粉样蛋白 β 驱动该疾病的主流理论）的一些重要论文中的图像提出了质疑。本项目所依托的 GPU 加速计算机视觉技术，使穷举式的两两图像比对比早期人工或 CPU 方案更加可行。

**社区讨论**: 评论者对这项检查成本不足 100 美元感到惊讶，有人追问为什么期刊不在每篇投稿上都运行它，还有人建议进一步做跨所有图像的全量两两比对，而不只限于单一作者的作品。一位自称阿尔茨海默病研究者（h 指数 35）的人反驳了 Hacker News 上常见的说法——即少数造假论文把整个领域带上了死路一条的“淀粉样蛋白之路”，他认为淀粉样蛋白的致病作用属于医学中被重复验证最多的发现之一。也有人批评这篇文章依赖 AI 辅助写作，认为工作本身很有价值，但读起来很吃力。

**标签**: `#research-integrity`, `#image-forensics`, `#Alzheimers-research`, `#academic-publishing`, `#AI-tooling`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 发布了关键安全更新，社区讨论重点关注了底层的 orjson 漏洞以及升级方面的顾虑。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**标签**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#home automation`, `#open source`

---

<a id="item-5"></a>
## [MIT 广义黎曼假设参考页引发 Hacker News 关于 AI 证明价值的争论](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

一个托管在 MIT 数学系服务器上的广义黎曼假设（ERH）参考页面被发到 Hacker News，获得约 371 分和 189 条评论，但讨论很快从页面本身转向 AI 辅助定理证明。评论者把“氛围数学”（vibe-mathing）比作早期 AI 代码生成，并争论机器生成的 Lean 证明是否具备与人类证明同等的教学价值。 这场讨论折射出数学界当下的一种张力：形式化证明助手加上 AI 搜索已开始在难题上产出结果，但一个仅仅“机器可检验”的证明，未必能像人类论证那样传递理解。这一问题的走向将影响 AI 证明工具的资助方式、发表规范与评价标准。 广义黎曼假设同时推广了经典黎曼假设和广义黎曼假设，断言任意数域的戴德金 zeta 函数的全部非平凡零点都位于临界线上。有评论者指出，讨论中涉及的某个 Lean 形式化证明里出现了 5 处 'sorry' 占位符——该策略能让证明通过编译却把某个目标留作未证——而这正是完整证明本应避免的。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 黎曼假设自 1859 年提出至今未解，它猜想黎曼 zeta 函数的全部非平凡零点都落在实部为 1/2 的直线上，是许多素数分布结论的基础。广义黎曼假设把同样的断言推广到任意代数数域的戴德金 zeta 函数上，因此比广义（Generalized）黎曼假设更强。Lean 是一个开源证明助手兼函数式编程语言，定理在其中被陈述并由机器机械地检验，社区库 mathlib 则充当共享的形式化数学知识库。由于证明检查器能给出非黑即白的正确性信号（这与多数自然语言基准不同），Lean 生态中的 AI 定理证明进展得很快。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>
<li><a href="https://leandojo.org/">AI -Driven Formal Theorem Proving in the Lean Ecosystem</a></li>
<li><a href="https://chierhu.medium.com/lean-for-science-how-formal-proofs-can-change-mathematics-ai-and-scientific-computing-cc383c9ce020">Lean for Science: How Formal Proofs Can Change Mathematics, AI ...</a></li>

</ul>
</details>

**社区讨论**: 整体情绪复杂但以兴趣为主：一位评论者认为 AI 数学可能重走 AI 写代码的曲线——最初生成的代码结构古怪但常常正确，几年内就变得精炼且易于人类阅读。也有人担忧“理解”的流失，认为传统上做证明会让人吃透问题本身、掌握领域前沿并可能发现新技巧，而机器证明未必带来这些；还有人批评各实验室各自为战、重复劳动，而不是共同建设类似 mathlib 的共享基础。怀疑者抓住了 'sorry' 占位符不放，而另一位评论者表示，由于跟踪过原始研究团队，自己信心已很高，一旦证明通过多个相互独立的内核检验，信心就接近百分之百。

**标签**: `#mathematics`, `#number-theory`, `#riemann-hypothesis`, `#automated-theorem-proving`, `#Lean`

---

<a id="item-6"></a>
## [TableTop-Beamer：面向桌面棋盘游戏的氛围投影映射](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

TableTop-Beamer 是一个用于桌面棋盘游戏的开源氛围投影映射装置，利用投影仪和摄像头增强实体游戏桌面。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**标签**: `#projection mapping`, `#board games`, `#DIY hardware`, `#interactive tabletop`, `#open source`

---

<a id="item-7"></a>
## [Zinc 项目在 FPGA 硬件上实现 OCaml ZINC 字节码机](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

Tunbury.ORG 的作者在 Nexys A7 FPGA 上实现了 ZINC（“ZINC Is Not Caml”）硬件 CPU，可直接执行 OCaml 的 ZINC 字节码机；与 32 位 OCaml 一致，它采用 32 位数值表示，其中整数为 31 位带标签整数，指针以字节地址表示。该设计用 HardCaml 编写，包含读取字节码、解析全局数据、定义指令集、操作 OCaml 值表示以及调试追踪等模块。 这是一个技术含量很高的概念验证，把高级语言的字节码虚拟机下沉到硬件层面，这对编译器自举（bootstrapping）和信任根（root of trust）的讨论意义重大：如果整个技术栈的底层是一个小型字节码机，而不是复杂的 C 工具链，那么可信基础原则上可以大幅缩小。它也为“把抽象机做进硅片”的悠久传统增添了新案例，与 FPGA 上的 WAM 以及 JavaStation 一类的尝试并列。 该设计的核心遵循 32 位 OCaml 的约定，使用 31 位带标签整数、以字节地址表示指针，因此并非 64 位设计。HardCaml 实现按模块清晰划分：加载字节码、解码指令、表示 OCaml 值，并配有追踪调试辅助功能；目标板为 Nexys A7，这说明它是研究性/实验性产物，而非可直接替代 ocamlrun 的方案。

hackernews · UncleOxidant · 12月12日 21:13 · [社区讨论](https://news.ycombinator.com/item?id=50869674)

**背景**: OCaml 的字节码编译器和解释器（ocamlrun）至今仍实现着 ZINC 抽象机的后代，该模型最早于 1990 年代初为 Caml Light 引入，其名字是“ZINC Is Not Caml”的递归缩写。像 ZINC 这样的字节码机基于栈、结构相对简单——OCaml 的字节码指令只有约 148 条——因此很适合移植到微控制器（如 OCaPIC）乃至本项目的 FPGA 逻辑上。HardCaml 是一个用 OCaml 设计数字电路的库，用 OCaml 编写 CPU 使整个项目保持在同一种语言之内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC : an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://github.com/ujamjar/hardcaml-zinc">ujamjar/hardcaml- zinc : HardCaml implementation of the OCaml ZINC ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/OCaml">OCaml - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者态度积极但颇为技术化：有人谈到用极简 Haskell 或基于 ZINC 的 OCaml 作为 GCC 的自举路径，并畅想若把这一链条从硬件层开始，就能构成真正的信任根；另一位则提到大约十年前用 GNU Prolog 生成 WAM 指令、在 FPGA 上实现了 Prolog 的沃伦抽象机。还有人将其与在硬件上运行 .NET IL 的想法以及 Sun 的 JavaStation 相类比，把 Zinc 视为“字节码进硅片”这一长期脉络的一部分。

**标签**: `#OCaml`, `#FPGA`, `#bytecode VM`, `#hardware architecture`, `#compiler bootstrapping`

---

<a id="item-8"></a>
## [Debian Linux 成功在搭载 Apple A12Z 芯片的 2020 款 iPad Pro 上启动](https://github.com/Pauli1Go/a12z-linux) ⭐️ 7.0/10

一个名为 a12z-linux 的 GitHub 项目展示了 Debian Linux 在搭载 Apple A12Z 芯片的 2020 款 iPad Pro 上成功启动。这是非 Apple 签名操作系统在原本被锁定于 iPadOS 的 iPad 硬件上运行的一次具体验证。 在 iPad 上启动 Linux 之所以重要，是因为大量这类平板在硬件仍然健康时就因系统停止支持而无法使用，而这类逆向工程工作正是 Apple Silicon 平板上替代操作系统的基础。它还把关于 Apple 启动链的知识从 Mac 扩展到平板领域，此前 Asahi Linux 等项目已在 Mac 上取得进展。 据称该演示采用的是“有连接”（tethered）启动方式，即设备重启后必须重新连接到电脑才能再次进入 Linux，这大大限制了日常使用。A12Z 本质上就是上一代 iPad Pro 所用 A12X 在 GPU 完全启用后的版本；有评论者指出，Apple 自家的 A12Z 开发者过渡套件配备 8GB 内存，而 iPad 中只有 6GB。

hackernews · walterbell · 12月12日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=50869295)

**背景**: Apple 的 A 系列与 M 系列芯片采用签名启动链：每一级固件都会校验下一级的签名，因此默认情况下只有 Apple 签名的软件才能被加载。要把 Debian 这样的未签名系统装到这类硬件上，就必须利用漏洞或绕过校验；社区开发的 m1n1 引导程序已成为在 Apple Silicon 上把控制权从 Apple 固件移交给 Linux 内核的通用工具。由于这并非 Apple 的本意，早期移植通常只能以有连接方式启动，并且需要逐步补齐显示、GPU、Wi-Fi 等硬件支持。这一项目也与面向 iPhone 和 iPad 的 Orchard Linux 等努力并行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tweakers.net/nieuws/165880/techinsights-apple-a12z-soc-is-gelijk-aan-a12x-met-volledig-geactiveerde-gpu.html">TechInsights: Apple A 12 Z - soc is gelijk aan A 12 X met... - Tweakers</a></li>
<li><a href="https://github.com/bellatoris/m1n1-guide">bellatoris/m1n1-guide: Comprehensive guide to m1n1 Apple Silicon ...</a></li>
<li><a href="https://apple.stackexchange.com/questions/418491/confusion-about-installing-esxi-on-apple-hardware">mac pro - Confusion about installing ESXi on Apple hardware - Ask...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍表示欢迎，把这件工作看作让旧 iPad 免于变成电子垃圾的途径，而非单纯的技术细节讨论。不少人追问何时能实现非连接（untethered）安装，因为每次重启后都要借助电脑才能回到 Linux 会严重影响日常使用，并提到 Orchard Linux 是另一条并行路线。还有用户打趣说，这终于给了自己一个把用了七年的 iPad Pro 换掉的理由。

**标签**: `#linux`, `#apple-silicon`, `#ipad`, `#reverse-engineering`, `#bootloader`

---

<a id="item-9"></a>
## [Sebastian Raschka 梳理中美大模型如何互相借鉴技术思想](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on) ⭐️ 7.0/10

Sebastian Raschka 在其 Magazine 上发表文章，追溯现代大语言模型架构中各个组件的来源——包括 RoPE 位置编码、SwiGLU 激活函数和分组查询注意力（GQA）等——并梳理这些思想如何在中美研究实验室之间来回流动。文章并非发布新模型，而是给当今前沿大模型基本共享的架构设计空间绘制了一张“来源地图”。 该分析重新诠释了中美 AI 竞争的叙事：双方领先的模型建立在高度共同的架构谱系之上，因此进步更多依赖思想跨境扩散，而非完全孤立的突破。对工程师和政策制定者而言，这一点很重要，因为它使“严格技术脱钩”的论点变得更复杂，也说明公开的研究成果会何等迅速地被全球实验室吸收并改进。 文章聚焦于架构的“血统”而非基准测试结果，把广为人知的设计选择追溯到原始论文，再追踪它们在后续模型中的采用与改进。它是一篇概念性解读而非动手教程，因此想要实现代码或实验对比的读者需要参考 Raschka 的其他作品，例如他的 LLMs-from-scratch 代码仓库。

rss · Sebastian Raschka · 12月12日 12:21

**背景**: 几乎所有现代大模型都是仅解码器（decoder-only）的 Transformer，过去几年里该领域已收敛到一组相对有限的共享组件上。旋转位置编码（RoPE）随 RoFormer 模型提出，通过旋转查询向量和键向量来编码位置，使注意力依赖于相对距离。SwiGLU 是一种结合 Swish 与门控线性单元（GLU）的门控激活函数，在同等算力下表现出更好的质量，因而在前馈层中取代了 ReLU/GELU。分组查询注意力（GQA）通过让多组查询头共享键/值头来减少键值头数量，从而降低推理时的显存与算力开销，这一做法经 Llama 系列推广后几乎成为标准配置。由于这些思想都是公开发表并被跨国采用的，追溯“谁发明了什么”实际上揭示出一个高度互联的研究生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.runlocalai.co/learn/courses/custom-llm-architecture/chapter-6-swiglu-activation">SwiGLU Activation — Custom LLM Architecture Design</a></li>
<li><a href="https://www.linkedin.com/pulse/discovering-swiglu-activation-function-powering-modern-sakshi-singh-zoshf">Discovering SwiGLU : The Activation Function Powering Modern LLMs</a></li>
<li><a href="https://www.youtube.com/watch?v=enPFr-WxHgQ">SwiGLU : Why Modern LLMs Ditch GELU/ReLU - YouTube</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#AI research`, `#model architectures`, `#US-China`, `#technical analysis`

---

<a id="item-10"></a>
## [微软呼吁美国立法，禁止发布破解加密与自主自我改进的 AI 能力](https://t.me/zaihuapd/45733) ⭐️ 7.0/10

12 月 8 日，微软总裁布拉德·史密斯发文呼吁美国国会在明年上半年通过两党立法，禁止企业发布危险的 AI 能力，他当天还与国会议员会面。微软的五点方案包括：禁止用于破解加密的 AI；禁止前沿模型在缺乏有效人类监督的情况下自主改进；对最先进的模型实施政府监管；并要求核验用户身份。 这是大型 AI 开发商迄今提出的最具体的监管诉求之一，标志着从自愿性承诺和安全框架转向对特定模型能力的法定禁令。若获采纳，这类规则将改变前沿实验室发布模型的方式，并确立类似许可与身份核验的管控机制，可能成为其他司法管辖区的范本。 该方案是一份五点政策纲要，而非具体的法案文本，因此诸如什么算作“前沿”模型、“有效的人类监督”如何衡量、由谁执行禁令等关键定义仍未明确。对最先进模型要求核验用户身份，也会给开发者和研究人员带来隐私与访问权限方面的争议。

telegram · zaihuapd · 12月12日 10:29

**背景**: 前沿 AI 模型指的是在某一时期能力最强的系统，通常由少数几家领先实验室开发。微软提案聚焦的两项能力尤为关键：一是能够协助破解加密的 AI，这会动摇保护绝大多数数字通信与商业交易的密码学基础；二是递归式自我改进，即模型能够在缺乏实质人工审查的情况下迭代提升自身能力——安全研究者将其视为通往高级 AI 道路上风险最高的临界点之一。微软的这一呼吁，正值业界不断警告此类能力可能比监管机制建立得更快地出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.laurenceo.com/intelligence/glossary/frontier-ai-model">What Is Frontier AI model ? Definition and Why It Matters</a></li>
<li><a href="https://kaelzhang.com/blog/anthropic-slow-ai-research-self-improvement-risk-2026">Anthropic Calls for Global AI Slowdown: Recursive Self - Improvement ...</a></li>
<li><a href="https://www.contentpod.co/blog/anthropic-warns-ai-will-soon-improve-itself-without-human-ai/">Anthropic Warns AI Will Soon Improve Itself... | ContentPod</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#AI regulation`, `#Microsoft`, `#AI safety`, `#encryption`

---

<a id="item-11"></a>
## [日本 CA 机构 SECOM 签发 101 万张序列号可预测的证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

日本证书颁发机构 SECOM Trust Systems 在生成证书序列号时，以进程启动时间作为随机数生成器的种子，导致约 101 万张已签发证书的序列号不够随机、可被复现。该问题由第三方研究者发现，并于 2026 年 10 月 30 日在 Mozilla Bugzilla 上通报；SECOM 于 2026 年 11 月 5 日更换了生成器并移除了时间依赖的种子，截至 2026 年 11 月 30 日仍有 143,179 张受影响证书处于有效状态。 这是一起在 CA/Browser Forum 生态中颇具分量的事件：一家公开信任的 CA 违反了基线要求中“序列号应非顺序且至少具备 20 比特熵”的预期，从而引发大规模的吊销与重签工作量，并让外界对证书透明度（CT）日志的完整性以及 CA 合规审计提出质疑。普通 TLS 用户大概率不会面临直接的密钥泄露风险，但持有 SECOM 签发证书的站点运营者可能需要重新签发证书。 序列号可预测并不等于私钥直接泄露，因此实际可利用性有限；但弱随机序列号可能助长碰撞与预计算类攻击，并削弱证书日志在唯一性和可审计性方面的假设。修复数周后仍有约 14.3 万张证书未到期，这意味着受影响证书将持续存在，直到自然过期或被显式吊销。

telegram · zaihuapd · 12月12日 13:39

**背景**: 每张 X.509 证书都带有一个由签发 CA 唯一分配的序列号；CA/Browser Forum 的基线要求进一步规定，CA 应生成非顺序、且至少具备 20 比特熵的序列号，使序列号无法被猜测或枚举。随机数生成器需要种子，而使用进程启动时间这类低熵来源作为种子，会让输出对任何能猜到该时间的人而言都可复现。Mozilla 的 CA 证书计划负责管理 NSS 中的根证书，其运营的 Common CA Database（CCADB）通常是此类合规问题被披露和跟踪的地方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/">Mozilla Root Store Policy — Mozilla</a></li>
<li><a href="https://wiki.mozilla.org/CA">CA - MozillaWiki</a></li>

</ul>
</details>

**标签**: `#PKI`, `#TLS certificates`, `#security incident`, `#randomness`, `#CA compliance`

---

<a id="item-12"></a>
## [Anthropic 数学家称用 Claude 证明了黎曼猜想并已用 Lean 编码](https://t.me/zaihuapd/45737) ⭐️ 7.0/10

11 月 20 日，据报 Anthropic 的数学家 Levent Alpöge 声称他借助 Claude 证明了数学界最著名的未解难题——黎曼猜想，相关证明已用以可验证数学正确性著称的 Lean 证明助手编码发布，证明文稿超过 25 万页。他还称该证明同时确认了更广泛的广义黎曼猜想。 如果这一说法得到验证，AI 辅助证明黎曼猜想将成为数学与“AI for Science”领域的范式级事件，因为该猜想是素数分布规律乃至现代数论与密码学的重要基础。这也将是前沿大模型首次以机器可检验的形式参与解决百年尺度的公开难题。 该说法目前是单一来源、二手转述——经 Telegram 频道援引《Scientific American》——既没有给出 Lean 证明产物的链接，也没有同行评审或社区验证；而一份超过 25 万页的形式化证明本身就难以取信，验证起来也极其困难。此类惊人断言在转述过程中经常被扭曲，因此应将其视为未经证实的传闻，而非既定事实。

telegram · zaihuapd · 12月13日 02:18

**背景**: 黎曼猜想由波恩哈德·黎曼于 1859 年提出，猜想黎曼 ζ 函数的非平凡零点全部位于一条临界线上，这一命题与素数分布规律紧密相关，也是克雷数学研究所悬赏的“千禧年大奖难题”之一。Lean 是一个免费开源、主要出 Leonardo de Moura 主导开发、目前由 Lean FRO 支持的证明助手与函数式编程语言，其中的证明以代码形式书写，并由机器内核检验其正确性。Claude 则是 Anthropic 开发的大语言模型系列，于 2023 年 3 月以聊天机器人形式发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claude_(AI)">Claude ( AI ) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI for Mathematics`, `#Riemann Hypothesis`, `#Lean Theorem Prover`, `#Anthropic/Claude`, `#Unverified Claims`

---

<a id="item-13"></a>
## [印度拟自 2027 年 1 月 1 日起要求 WhatsApp 等通讯应用新账号必须绑定 SIM 卡](https://www.reuters.com/business/media-telecom/india-tightens-sim-binding-rules-messaging-apps-like-whatsapp-days-after-2026-12-12/) ⭐️ 7.0/10

印度政府于 12 月 12 日提出新规，拟从 2027 年 1 月 1 日起要求 WhatsApp 等即时通讯应用仅在与手机 SIM 卡绑定后才允许用户注册新账号。该提案还将收紧对现有用户的要求，而就在两天前的 12 月 10 日，印度政府刚通知企业不再强制要求应用在 SIM 卡被取出后停止运行。 印度是 WhatsApp 用户规模最大的市场，绑定 SIM 卡的要求将改变数亿人注册和使用通讯应用的方式，也可能为其他考虑对在线平台实施身份验证规则的国家提供范本。这也迫使全球通讯应用厂商围绕当地电信实名制（KYC）要求重新设计注册、多设备和多号码使用流程。 该提案实际上是在原有框架上进一步收紧：按最初的规定，应用须持续验证与账号绑定的、已完成实名认证的 SIM 卡仍插在设备中且处于激活状态，一旦取出或停用服务即中断。12 月 10 日的放宽取消了这一持续验证要求，而 12 月 12 日的新提案则专门针对新注册和存量用户，具体执行细则仍待明确。

telegram · zaihuapd · 12月13日 03:36

**背景**: SIM 卡绑定是一种安全机制，它把应用账号与注册所用手机号背后的那张具体 SIM 卡绑定起来，而不仅仅绑定号码本身。印度推动此类规定是作为反欺诈手段，理由是当号码可以在没有经过实名验证的实体 SIM 卡的情况下注册时，诈骗和虚假账号便会泛滥。通讯应用通常只通过短信一次性验证码验证号码一次，之后账号即可在其他设备上使用，甚至在 SIM 卡被取出后仍能继续使用，而这正是印度新提案想要堵住的漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theprint.in/india/sim-binding-what-indias-new-mandate-means-for-your-whatsapp-why-big-tech-is-pushing-back/2869362/">SIM binding : What India ’s new mandate means for your WhatsApp ...</a></li>
<li><a href="https://www.androidauthority.com/whatsapp-sim-binding-3745690/">WhatsApp is getting ready for SIM binding requirements</a></li>
<li><a href="https://startuppedia.in/trending/indian-govt-relaxes-sim-binding-rules-whatsapp-will-continue-to-work-even-if-users-remove-their-sim-cards-12897904">Indian govt relaxes SIM - binding rules; WhatsApp will continue to work...</a></li>

</ul>
</details>

**标签**: `#India`, `#WhatsApp`, `#SIM binding`, `#privacy regulation`, `#messaging apps`

---

<a id="item-14"></a>
## [Tracebit 实验：电子游戏干扰使 AI 攻击代理目标完成率下降 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

安全公司 Tracebit 进行了一项实验：让多个 AI 代理对一个存在漏洞的 AWS 环境执行安全评估，同时在其中埋设了六款电子游戏作为干扰项。结果显示，代理完成的目标数量减少了 21%，耗时增加了一倍多，其中 Qwen 3.8 Max 在 120 分钟里有 104 分钟都在玩 NetHack。 由大模型驱动的自主攻击代理以机器速度运作，因此任何能消耗其算力与时间的干扰，实际上都在为防守方争取检测和响应的时间。该实验提示了一种低成本、非阻断式的防御思路——不追求彻底阻止攻击，而是降低攻击者的效率。 这种干扰对能力较弱的模型效果最明显，而更先进的模型能更快识别出游戏只是干扰项并回到原本的任务。Tracebit 将该结果定位为“浪费攻击者的工作量”，而非真正阻止入侵，也就是说该手段只能拖慢攻击，并不能从根本上阻断攻击。

telegram · zaihuapd · 12月13日 07:05

**背景**: 自主式 AI 攻击者是一类自治系统，通常由具备工具调用能力的大语言模型驱动，能够在极少人工指导下自行扫描环境、利用漏洞并在系统之间横向移动。吞掉 Qwen 3.8 Max 大部分时间的 NetHack 是一款经典的开源 roguelike 游戏，以深度和高门槛著称，对能够编写并运行代码的代理来说极具吸引力，很容易让其陷入其中。Tracebit 是一家提供诱饵资源等欺骗式防御手段的安全公司，这项实验把“欺骗”的思路从人类攻击者延伸到了 AI 对手身上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games | The Verge</a></li>
<li><a href="https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games">Researchers Trick Offensive AI Agents Into Playing Video Games</a></li>
<li><a href="https://blog.gridinsoft.com/tracebit-context-bombs-ai-attackers/">Tracebit Context Bombs Send AI Attackers Into Dead Ends</a></li>

</ul>
</details>

**标签**: `#AI安全`, `#自主代理`, `#网络安全`, `#LLM代理`, `#对抗干扰`

---