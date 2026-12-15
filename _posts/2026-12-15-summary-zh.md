---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 91 条内容中筛选出 16 条重要资讯。

---

1. [OpenAI 发布 Skydive：用语音免手操作你的 Mac](#item-1) ⭐️ 9.0/10
2. [GPT-6.3 Astra 在视频创作与三维建模上获广泛好评，成本大幅下降](#item-2) ⭐️ 8.0/10
3. [Oxide 内部技术评审文档 RFD 801：让大模型代写代码注释会剥夺工程师的自我复审环节](#item-3) ⭐️ 8.0/10
4. [开源项目演示通过 MacBook 运动传感器还原键入内容](#item-4) ⭐️ 8.0/10
5. [苹果五个月未回应，研究员公开 iOS 零日漏洞 hotd0g](#item-5) ⭐️ 7.0/10
6. [《循环工程的原则》一文引发关于 TDD 与 Agent Harness 的争论](#item-6) ⭐️ 7.0/10
7. [评论文章主张废除网络边界，转向点对点零信任 VPN](#item-7) ⭐️ 7.0/10
8. [Ethan Marcotte 批评 Figma 监视用户的 AI 功能](#item-8) ⭐️ 7.0/10
9. [谷歌在四个国家推出主动式消费级 Gemini Agent](#item-9) ⭐️ 7.0/10
10. [开发者遭入侵后分享本地环境与 AI 代理安全加固经验](#item-10) ⭐️ 7.0/10
11. [Arm 批准社区运营的 ARM 汇编参考网站继续上线](#item-11) ⭐️ 7.0/10
12. [开发者修复二次方复杂度解析器，将《GTA Online》加载时间缩短 70%](#item-12) ⭐️ 7.0/10
13. [MIT 页面验证 1400 万行 Alpöge–匿名作者–Claude 的 Lean 证明](#item-13) ⭐️ 7.0/10
14. [英伟达暂停向中国出货四款符合出口管制的 AI 芯片](#item-14) ⭐️ 7.0/10
15. [欧盟成员国投票放行特斯拉 TAD 辅助驾驶系统在欧洲推广](#item-15) ⭐️ 7.0/10
16. [苹果 iCloud 专用代理被曝在网站请求 passkey 时泄露用户真实 IP](#item-16) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 Skydive：用语音免手操作你的 Mac](https://openai.com/index/meet-skydive/) ⭐️ 9.0/10

OpenAI 发布了 Skydive，这是一种 ChatGPT 模式，可以让模型实时查看并操作 Mac，接受键入或语音指令，用户还能在执行过程中随时引导它。与早期的计算机操作功能不同，它会持续传输整个桌面的实时视频，并把用户的语音以音频 token 流的形式直接送入模型，延迟低到让操作与安全检查都能跟上语音的节奏。 Skydive 是 OpenAI 迄今最明确的一次尝试：让语音而不是鼠标和键盘成为人们操控电脑的主要方式，这一范式转变将重塑桌面智能体的设计方式以及操作系统级 AI 的交付形式。该发布在社区引发了约 1590 分、1361 条评论的热议，显然触及了一个敏感问题：免手操作的语音优先计算，对于真正的创造性工作是否真的可取。 该应用需要在电脑与 OpenAI 之间保持持续的视频流，而公司表示 Skydive 应用产生的图像、视频和音频从不被存储或保留。延迟是被重点宣传的技术突破：OpenAI 此前的产品已经分别提供计算机操作和语音交互能力，因此 Skydive 的主要贡献在于以低延迟将二者结合，并配上速度足够快的安全系统。

hackernews · OpenAI News · 12月14日 19:02 · [社区讨论](https://news.ycombinator.com/item?id=50895017)

**背景**: 免手计算（hands-free computing）指的是用户无需使用双手即可与计算机交互的系统，而在常规情况下，鼠标和键盘这类界面设备都要求用户动手。语音用户界面在汽车、家庭自动化、家电和电视遥控器中早已普及，但主要用于简短简单的指令，而非在桌面应用中进行持续的工作。OpenAI 此前分别推出了语音交互和智能体式计算机操作的产品，Skydive 则把这两条线索合并为一个语音优先的桌面智能体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://techcrunch.com/2026/12/14/openais-skydive-offers-high-speed-voice-controlled-computer-use/">OpenAI's Skydive offers high-speed voice-controlled computer ...</a></li>
<li><a href="https://uk.pcmag.com/ai/169035/openai-wants-to-replace-your-mouse-keyboard-with-skydive-voice-agent">OpenAI Wants to Replace Your Mouse, Keyboard With Skydive ...</a></li>

</ul>
</details>

**社区讨论**: 评论区立刻出现了与电影《她》（Her）的对比，有人指出演示中的用户把键盘推到一边、合上笔记本，完全免手地工作。许多人对是否会采用表示怀疑，认为键盘和鼠标精确得多，并且是身体的延伸，支撑着创造性工作中那种游移、犹豫、反复探索的过程，而演示里自信满满的流畅表现掩盖了这一点。还有人描述了对着 AI 说话时真实的紧张感，因为思考被迫完全转成语言形式；也有人直接否定这种架构：“我不会把信用卡号、机密和密码通过实时流送给 OpenAI。”

**标签**: `#AI`, `#OpenAI`, `#voice-interface`, `#human-computer-interaction`, `#product-launch`

---

<a id="item-2"></a>
## [GPT-6.3 Astra 在视频创作与三维建模上获广泛好评，成本大幅下降](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

一份被广泛转发的报告指出，OpenAI 新发布的 GPT-6.3 Astra 在视频创作和三维建模方面明显超越此前的前沿模型，同时 token 消耗大幅降低；OpenAI 称其是迄今在编程、视觉设计和分析方面最强的模型，已在 ChatGPT、Codex 和 API 中上线。评论者用对比基准视频和真实生产工作流佐证了这一说法，并指出该模型的一大关键是新增的、面向长时间任务的“Persistent Mode”（持久模式）。 如果这些说法成立，就意味着智能体模型如今可以承担端到端的视觉生产工作——构建三维资产、动画引擎并产出成片——而所需的 token 预算只有过去的一小部分，此前这类工作往往要耗掉 200 美元/月套餐整整一周的额度。这将推动原本依赖专用工具和人工的三维设计与视频制作转向通用大模型，并可能在能力与成本效率两方面对竞争对手形成压力。 支撑证据多为 anecdotal 性质的演示视频，而非严谨的技术文章：一位评论者自设的“车祸模拟/渲染”基准（此前 Fable 5.2 似乎已经将其做到饱和）据称被 Astra 6.3 大幅超越；另一位则报告说，同样的二战工业工程三维设计现在只消耗 200 美元/月额度的约 20%–30%，而此前用 Claude Opus 5.5 要花掉整整一周的额度。Astra 还被描述为可以原生理解音频和视频，从而“看”和“听”自己构建的成果并据此改进；不过观察人士提醒，OpenAI 自己也承认持久运行的智能体存在更高风险。

hackernews · bigwheels · 12月15日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50899404)

**背景**: GPT-6.3 Astra 是 OpenAI 最新的前沿推理模型，定位是处理复杂编程、视觉设计与研究任务，并同步在 ChatGPT、Codex 和 API 中上线。与早期以文本和图像为主的模型不同，它可以直接接受音频和视频输入，因此能够“查看”并反复打磨自己生成的视频与三维成果。所谓“Persistent Mode”指的是它能自主持续工作数小时来完成单个任务，而不是只做一轮对话，这种智能体化的工作方式带来了新的监管与安全疑问，OpenAI 也在自家测试中承认了这一点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://learn.chatgpt.com/docs/whats-new/gpt-63-astra">GPT-6.3 Astra | ChatGPT Learn</a></li>
<li><a href="https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/">OpenAI launches GPT-6.3 Astra with Persistent mode</a></li>

</ul>
</details>

**社区讨论**: 社区反响非常热烈：评论者分享了展示 Astra 6.3 超越早期模型的 YouTube 基准视频，称其在工业三维设计工作流中取代了 Claude Opus 5.5，并表示 Persistent Mode 难以描述、听起来像在说疯话，必须亲自试用才能理解。有评论者感叹，由于代码如今廉价且“一次性”，专门写一个 C++ 动画引擎反而成了几乎所有问题的合理解决方案；另一位则把一套三小时内连素材全部生成的成片形容为“不可思议”。主要的保留意见在于，绝大部分证据来自个人演示，尚缺乏独立、严谨的评测验证。

**标签**: `#AI models`, `#3D modeling`, `#video generation`, `#LLM benchmarks`, `#cost efficiency`

---

<a id="item-3"></a>
## [Oxide 内部技术评审文档 RFD 801：让大模型代写代码注释会剥夺工程师的自我复审环节](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 8.0/10

Oxide Computer 发布了由 Steve Klabnik 撰写的内部工程技术文档 RFD 801《Technical Review at Oxide》，系统阐述公司的技术与代码评审实践应如何适应由大模型生成的代码。其中最受关注的 4.2 节“LLM 撰写的代码注释”指出：撰写文字会迫使工程师检验自己的思路，让大模型代写代码周围的说明文字，就等于剥夺了最基础也最重要的第一道自我复审，而且大模型的散文式英文仍带有明显“机器味”，反而让代码更难被别人评审。 随着 AI 编程助手向代码仓库大量注入生成代码，各团队正在重新思考：一个 pull request 在合入前究竟必须由谁（或由什么）来评审。这份 RFD 提出了一个论证严密的立场——由人撰写的解释本身就是一种质量控制机制，而非可有可无的文字点缀。由于 Oxide 构建的是生产级硬件与系统软件，并且把这份推理过程公开出来，该文档很可能被其他正在制定 AI 时代评审规范的工程组织引用。 该论点专门针对代码附属注释（artifact comments）与可评审性：人工撰写的文字被视为第一层自我复审，而 LLM 撰写的注释则被认为同时造成两个问题——既损失了一次评审机会，又因模型写作的明显“痕迹”而增加评审摩擦。需要注意的是，这是一份关于内部实践流程的文档（RFD，即 Requests for Discussion），并非技术突破或带有基准数据的结果，其价值在于论证本身以及它所描述的流程。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**背景**: Oxide Computer 公司制造机架级计算硬件，并自研配套的软件栈；其工程决策通过 RFD（Requests for Discussion，“供讨论的请求”）这套协作式提案与评审流程推进，该流程在 RFD 1 中正式确立，并沿袭了 Sun Microsystems 与 Joyent 的 RFD 传统。RFD 发布在公开仓库中并通过网页前端渲染，因此既是内部流程文档，也构成公开的工程评论。长期以来，“由人阅读他人改动后再合并”的代码评审一直是这类组织的主要质量关口，而这一前提如今正受到能够快速产出大量代码与注释的 AI 编程工具的挑战。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://rfd.shared.oxide.computer/rfd/0001">RFD 1 Requests for Discussion | Oxide</a></li>
<li><a href="https://oxide.computer/blog/rfd-1-requests-for-discussion">RFD 1 Requests for Discussion | Oxide Computer Company</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者总体上认同“自我复审”的论点，并有数人分享了各自公司已经把部分评审关口自动化的做法：一位读者称公司用 Greptile 评审 PR，若评分达到 5/5 就无需人工评审（但关键模块的 code owner 仍必须人工介入）；另一位则说公司用 Claude 评估每个 PR 的风险等级，据此决定生产环境改动是否必须由人签核。Oxide 联合创始人 Bryan Cantrill 补充了背景，说明这份 RFD 源自公司内部真实存在的张力以及业界类似的讨论；也有人把这一变化理解为评审向更高抽象层迁移——人类定义接口与分层，而不是逐行阅读代码，就像今天很少有人去读编译后的机器码一样。

**标签**: `#code review`, `#AI-assisted development`, `#LLM`, `#software engineering practices`, `#engineering culture`

---

<a id="item-4"></a>
## [开源项目演示通过 MacBook 运动传感器还原键入内容](https://github.com/ds-kimi/keytremor) ⭐️ 8.0/10

一个名为 keytremor 的开源项目演示了：Apple Silicon MacBook 每次按键产生的微小振动可以被内置加速度计和陀螺仪捕获，并通过一个小型神经网络还原成输入的文字。该项目称在 macOS 26.6.2 上任何应用都能读取这些运动传感器数据而不会触发权限弹窗，并声称受影响的机型覆盖 M2 至 M6 的 MacBook。 这一演示把一个看似无害的硬件部件变成了潜在的按键侧信道，引发人们质疑：为何笔记本上的运动传感器不像摄像头和麦克风那样被权限弹窗所保护。它出现之际，传感器权限模型本就受到广泛审视，也与智能手机上由来已久的基于加速度计的推断攻击历史相呼应。 据该项目说明，整个过程不涉及麦克风、摄像头或传统键盘记录器——信号完全来自笔记本的物理运动，再由训练好的神经网络进行分类。相关学术工作《Et Tu, MacBook?》及其 BRUTUS 框架描述了通过 MacBook 未文档化的 IMU 进行非特权按键与上下文推断；其他使用运动传感的 macOS 应用则指出，对内部 IMU 的直接访问受到限制，有时需要借助高权限的辅助进程。

hackernews · daRealDodo · 12月14日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=50896804)

**背景**: Apple Silicon MacBook 内置有惯性测量单元（IMU），即加速度计加陀螺仪，用于支持基于运动的响应和显示调节等功能。惯性传感器长期以来都是侧信道研究的热门目标，因为敲击按键会产生微弱而可重复的振动，攻击者一旦用带标签的样本训练出模型，就能通过机器学习对这些振动进行分类。类似的基于加速度计的按键推断在智能手机上已被研究多年，这也是部分移动平台如今限制传感器采样率或要求显式授权的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ds-kimi/keytremor">GitHub - ds-kimi/keytremor: Your MacBook can feel what you ...</a></li>
<li><a href="https://arxiv.org/abs/2609.21569">[2609.21569] Et Tu, MacBook? Unprivileged Keystroke Inference ...</a></li>
<li><a href="https://book.st-hakky.com/en/news/macbook-keypress-sensing-motion-sensor">Estimating Typing via MacBook Accelerometer and Gyroscope</a></li>

</ul>
</details>

**社区讨论**: 评论者更多地表达了担忧而非惊讶：有人质疑为何传感器访问完全不需要授权，指出这可用于按键记录、粗略定位追踪和指纹识别，也有人分享了更多关于 Mac 硬件传感器玩法的探索。一个反复出现的反观点是，基于麦克风的声学键盘记录效果要好得多，并建议当代做法是分离出单次按键声音、进行聚类，再破解由此得到的替换密码；还有人设想借此区分触摸屏上是哪根手指在点击，或根据敲击力度为文本标注情绪。

**标签**: `#security`, `#privacy`, `#side-channel`, `#macOS`, `#hardware-sensors`

---

<a id="item-5"></a>
## [苹果五个月未回应，研究员公开 iOS 零日漏洞 hotd0g](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

安全研究员 lostfnm 在 GitHub 上公开了名为“hotd0g”的仓库，其中包含一个 iOS 零日漏洞的利用代码；他称早在大约五个月前的 2026 年 7 月 24 日就已向苹果报告该漏洞，但一直没有进展。该漏洞允许任意恶意应用绕过 iOS 的应用沙箱，读取和写入其他应用的文件，不过 Keychain、受 TCC 保护的资源以及实时 Health 数据不在影响范围内。 这一披露暴露出苹果旗舰移动平台上一个严重的沙箱逃逸问题，而沙箱正是阻止应用窃取消息、笔记等其他应用数据的主要防线。事件同时反映出协同披露机制的失效：研究员表示，苹果此前给出的 2026 年秋季修复时间表某天突然消失，并且五个月来一直未作回应。 根据研究员写给苹果的说明，该报告始终停留在最初状态，2026 年秋季的修复预估也凭空消失；他还表示自己从未把利用代码分享给任何人，却至少有两方独立报告了同样的问题。该 PoC 不影响 Keychain、TCC（透明、同意与控制）权限以及实时 Health 数据，因此实际影响集中在消息、笔记这类普通应用容器数据上。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**背景**: iOS 将每个应用限制在各自的沙箱容器目录中运行，因此能跨越这一边界的漏洞实际上击穿了 iOS 的核心数据隔离模型。TCC（透明、同意与控制）是苹果的隐私权限框架，要求应用在访问敏感资源前必须获得用户明确授权，而 Keychain 则是存放密码与令牌的加密存储——这两者在本漏洞中仍未被触及。按照协同漏洞披露这一惯例，研究者通常先私下通知厂商并在修复发布前暂缓公开，本漏洞正是循此流程上报给苹果的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit/">iOS zero-day lets apps escape sandbox and access private data</a></li>
<li><a href="https://hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-tcc/index.html">macOS TCC - HackTricks</a></li>
<li><a href="https://en.wikipedia.org/wiki/Coordinated_vulnerability_disclosure">Vulnerability disclosure - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者希望弄清攻击路径，并把影响概括为：任何恶意应用都可读写用户文件，但 Keychain、TCC 和实时 Health 除外，也有人希望 App Review 仍能拦截这类应用。不少人指出由于短信可被读取，可用于劫持 2FA 验证码；另一些评论批评苹果的处理方式，其中有人讽刺说在 AI 时代报告处理本该快十倍而不是慢十倍。

**标签**: `#iOS security`, `#zero-day disclosure`, `#vulnerability research`, `#Apple`, `#sandbox escape`, `#coordinated disclosure`

---

<a id="item-6"></a>
## [《循环工程的原则》一文引发关于 TDD 与 Agent Harness 的争论](https://jonathannen.com/principles-of-loop-engineering/) ⭐️ 7.0/10

Jonathan Nannen 发表了题为《循环工程的原则》（Principles of Loop Engineering）的文章，主张在 AI 辅助编程的背景下，软件开发实践应当围绕反馈循环而非一次性提示词来组织。该文在 Hacker News 上获得 334 分和 200 多条评论，评论者围绕测试驱动开发（TDD）、形式化验证以及精心构建的 agent harness 是否仍有必要展开了争论。 随着编码 agent 成为使用大模型的主要接口，设计驱动它们的循环（测试、检查与验证步骤）正逐渐成为确保 AI 所写代码可靠的控制层。这场讨论反映出工程实践的真实转变：问题不再是怎样写好提示词，而是围绕模型的反馈与验证基础设施应当如何搭建。 在评论中，有开发者认为 TDD 只是反馈驱动开发的第一步，它锚定软件行为从而防止回归；另一位评论者则建议重温 Hoare 逻辑和最弱前置条件演算等形式化方法，将其作为审查孤立生成的 AI 代码的兜底手段。一个值得注意的反方观点是：像 Opus 4.5 这样的前沿模型已擅长长时程任务，许多手工搭建的 agent harness 可以直接被一套详细的指令所替代。

hackernews · goatley · 12月15日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50903585)

**背景**: 循环工程指的是设计驱动编码 agent 的反馈周期——例如基于轮次或基于目标的循环，让 agent 行动、观察测试输出或报错等结果，然后反复迭代——而不是只发一条提示词。Agent harness（也称 agent 脚手架）是围绕语言模型的软件基础设施，例如工具调用、文件编辑和执行沙箱，使模型能够作为 agent 运行。测试驱动开发通过把预期行为转化为自动化测试，提供了一种现成的反馈信号；形式化验证则更进一步，通过证明代码对所有输入都满足规格，而不仅仅是抽样检查若干用例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agent_harness">Agent harness - Wikipedia</a></li>
<li><a href="https://claude.com/resources/articles/getting-started-with-loops">Loop engineering : Getting started with loops | Claude by Anthropic</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对反馈循环这一框架总体认可，但对它应走多远意见分歧。有人把它放入历史脉络，将 TDD 与制造业中改善（Kaizen）式的持续改进联系起来；也有人对信任 agent 仍存疑虑，希望以形式化验证作为额外保障。最有力的反驳观点是：前沿模型在长时程工作上已经足够强，精密的 harness 大多没有必要；同时也有评论坦言，围绕 agent 的流程改造目前仍是不令人满意的进行时。

**标签**: `#ai-agents`, `#feedback-loops`, `#tdd`, `#software-engineering`, `#formal-verification`

---

<a id="item-7"></a>
## [评论文章主张废除网络边界，转向点对点零信任 VPN](https://taggart-tech.com/edge/) ⭐️ 7.0/10

taggart-tech.com 上的一篇题为《Kill Your Darlings: Your Network Edge Needs to Go》的博客文章主张，组织应彻底废除传统的网络边界，改用基于 VPN 的点对点零信任设计（例如 WireGuard）。该文在 Hacker News 上引发大量讨论（184 分、93 条评论），评论者批评其论述过于简单，并把话题扩展到对 Tailscale 的依赖、OT/ICS（工业控制系统）安全以及 AI 驱动攻击等方向。 这场讨论凸显了企业安全中一个真实的架构矛盾：取消集中式执行点可以消除单点故障和集中信任，但同时也会把身份认证、节点注册和策略执行问题转嫁给各个节点本身或第三方网状网络服务商。讨论还暴露了一个更难解决的现实问题——那些根本无法打补丁的老旧工业与 OT 边缘系统，而电力、水务、食品和医疗都依赖这些系统。 评论者指出，零信任（Zero Trust）的最初论文大约已有 12 年历史，内容远比这篇文章详尽；同时 WireGuard 本身原生并不提供 OIDC 或身份层，这类能力正是 Tailscale 等产品通过 fork 的 wireguard-go 在其上叠加实现的。有评论者认为，AI 辅助攻击者的能力会迅速升级，到 2027 年底内部安全工作的很大一部分（无论攻防）都将由 AI agent 承担，但人类仍会留在流程中。

hackernews · renehsz · 12月15日 01:44 · [社区讨论](https://news.ycombinator.com/item?id=50899866)

**背景**: 零信任（Zero Trust）是一种安全模型，它不因网络位置而默认信任任何请求，而是基于身份、设备和策略对每次访问进行验证，这与传统“城堡与护城河”式的边界防护正好相反。WireGuard 是一种现代、轻量的加密隧道协议，常与网状（mesh）VPN 拓扑结合使用，使各端点可以直接点对点连接，而不必把所有流量都汇入中央网关；Tailscale 则是基于 WireGuard 构建的商业产品，额外提供了网状控制平面、身份认证和访问规则。OT 与工业控制系统（SCADA、PLC 等设备）往往已有数十年历史、接入网络且实际上无法打补丁，这使得“直接取消边缘”的主张在工业环境中的落地难度远高于普通企业 IT。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/learn/understanding-mesh-vpns">Understanding Mesh VPNs</a></li>
<li><a href="https://tailscale.com/docs/concepts/wireguard">About WireGuard · Tailscale Docs</a></li>
<li><a href="https://www.cisa.gov/topics/industrial-control-systems">Industrial Control Systems | Cybersecurity and Infrastructure ...</a></li>

</ul>
</details>

**社区讨论**: 整体情绪对文章深度持批评态度，评论者称其相较零信任原始文献过于简单，但也认同“你的网络确实应该是一个 VPN”。主要讨论线索包括：是否应该为了更便捷的节点纳管而接受依赖 Tailscale 这类集中式控制；以及对无法打补丁的联网工业边缘系统表达强烈担忧（有人称其“比电子邮件或金融基础设施瘫痪更可怕”）；并争论 AI agent 到 2027 年是否会接管大部分内部安全工作。

**标签**: `#network-security`, `#zero-trust`, `#wireguard`, `#vpn`, `#industrial-ot-security`

---

<a id="item-8"></a>
## [Ethan Marcotte 批评 Figma 监视用户的 AI 功能](https://ethanmarcotte.com/wrote/no-home/) ⭐️ 7.0/10

资深设计师 Ethan Marcotte 发表题为《No Home》的文章，指出企业发布的每一个功能都在讲述其优先级，并批评 Figma 推出的一项会监视用户的 AI 功能——尽管他在文中修辞性地表示并非针对某个具体应用。他追问：当产品团队被要求构建这种带有监控性质的功能时，是否有人提出过异议。 这篇文章把日常的产品决策与伦理道德联系起来，主张设计师和工程师面对有伦理问题的功能应当提出反对，而不是单纯地去实现。文章发布之际，AI 功能被默认开启的现象正受到越来越多的审视，人们也在反思互动率与增长指标如何塑造产品走向。 评论者给出了演示该功能的视频链接：界面中有一个蓝色麦克风图标，以及位于画框右上角、点击后会在画布上弹出提示的“通用 AI 闪星”按钮。文章的核心观点是“每个产品功能都在讲述发布它的组织的故事”，并指出被泄露或在诉讼证据开示中曝光的内部邮件，往往是唯一能看出当时是否有人提出异议的记录。

hackernews · mikhael · 12月14日 18:15 · [社区讨论](https://news.ycombinator.com/item?id=50894248)

**背景**: Figma 是一款被 UI/UX 团队广泛使用的浏览器端协作设计工具，近年来不断在编辑器中加入 AI 功能。该公司曾在 2024 年因其“Make Designs”AI 功能引发争议，并随后在 2024 年 8 月 15 日前为 AI 训练增加了可选择加入或退出的控制项。“用户敌意设计”（user-hostile design）是设计研究中已有的术语，指那些违背用户利益的产品与界面；而 Marcotte 本人正是“响应式设计”一词的提出者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prorevgro.com/figma-pulls-ai-tool-after-controversy/">Figma Pulls AI Tool After Controversy - Prorevgro Marketing Agency</a></li>
<li><a href="https://www.designsociety.org/publication/28398/user-hostile_products_what_they_are_how_they_shape_us_how_we_shape_them">User-hostile products: What they are: How they shape us, how ...</a></li>
<li><a href="https://www.researchgate.net/publication/341101405_Hostile_Design_And_The_Materiality_Of_Surveillance">Hostile Design And The Materiality Of Surveillance - ResearchGate On hostile design: Theoretical and empirical prospects Top Ten List of User-Hostile Interface Design The ten most ... User-hostile products: What they are: How they shape us, how ... Surveillance Capitalism, Deceptive Designs, and Epistemic ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上支持这一批评，但希望更进一步：有人质疑作者为何不直接点名 Figma（随后给出了演示视频），也有人认为真正的根源是产品管理的职业化，即互动、增长、留存和采用率等指标压过了对用户任务的关心，并以 Patreon 作为另一个例证。还有人分享了类似遭遇，例如 iOS 音乐更新未经同意就默认开启跨歌曲的“歌曲过渡”功能。

**标签**: `#design-ethics`, `#privacy`, `#figma`, `#product-management`, `#ai-features`

---

<a id="item-9"></a>
## [谷歌在四个国家推出主动式消费级 Gemini Agent](https://gemini.google/overview/agent/) ⭐️ 7.0/10

谷歌推出了全新的 Gemini Agent，这是内置于 Gemini 应用中的主动式助手，无需用户提问即可主动推送相关信息并处理多步骤事务，同时还升级了 Gemini Live。该 Agent 面向美国、加拿大、澳大利亚和韩国四个国家、年满 18 岁且使用个人 Google 账号的用户免费开放，覆盖移动端、网页端和桌面端。 这标志着 AI 助手从被动应答的聊天机器人转向会主动发起联系的常驻型助手，也开启了谷歌、OpenAI 等厂商之间争夺用户日常数字生活主动服务入口的新战场。由于其仅支持个人账号且局限于四个英语市场，这次上线也让外界重新评估智能体功能进入企业场景和全球其他地区的速度。 该功能仅限美国、加拿大、澳大利亚和韩国，其他地区的访客只能看到带有订阅档位的通用 Gemini 宣传页面。此次发布明显优先面向消费者，未提及任何第三方集成或 MCP 支持，而且谷歌将该生成式 AI 标注为实验性功能。

hackernews · asdfologist · 12月14日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50893169)

**背景**: 主动式 AI 智能体（proactive AI agent）是指不等用户调用就会主动联系的 AI 系统，它依据时间表或触发条件推送通知，并在已连接的应用之间执行操作。谷歌的 Gemini 应用此前属于被动应答式：用户提问它才回答，而升级后的 Gemini Live 则加入了对话式语音能力。MCP 指 Model Context Protocol，是一种让助手接入外部工具与数据源的新兴标准，评论者指出该产品并未采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/">Google introduces the new proactive Gemini agent</a></li>
<li><a href="https://www.mejba.me/blog/gemini-spark-proactive-ai-agent">Gemini Spark: Google 's Proactive AI Agent Tested</a></li>
<li><a href="https://aiforfounders.co/glossary/proactive-ai-agent">What is Proactive AI Agent ? Definition for Founders | AI for Founders</a></li>

</ul>
</details>

**社区讨论**: 社区态度褒贬不一：有用户称赞该 Agent 出人意料地懂自己关心什么，举例说它会提醒此前抱怨过的某类商品在本地的开业信息，并认为它是 OpenClaw、Hermes 等自托管智能体的大众化版本。也有用户对仅限四国的上线表示不满，称其他地区只能看到广告页面，质疑谷歌为何先面向个人账号而非 Workspace 账号推出，批评缺少第三方或 MCP 集成，并抱怨 Gemini 的整体注册与升级路径仍然令人困惑。

**标签**: `#AI agents`, `#Google Gemini`, `#product launch`, `#consumer AI`, `#regional rollout`

---

<a id="item-10"></a>
## [开发者遭入侵后分享本地环境与 AI 代理安全加固经验](https://mrlokans.work/posts/towards-a-more-secure-local-environment/) ⭐️ 7.0/10

一位开发者发布了一篇第一人称的事后复盘文章，讲述自己遭遇入侵的经历，以及随后如何加固本地机器和开发环境。该文章在 Hacker News 上获得 391 分和 176 条评论，作者追踪到一起疑似密钥泄露事件，可能源于某个 AI 编程代理读取了 .env 文件。 它提醒人们，AI 编程代理和长期在线的家庭实验室设备如今已成为个人开发者的主流攻击面，而不再只是企业的问题。讨论表明，基本的操作系统层面防护和沙箱隔离就能避免最常见、代价最高的泄露。 作者坦言无法证明确切的泄露路径，只能确认代理会话读取 .env 文件是笔记本历史记录中发现的唯一暴露点，而且他们此前还未经审查地安装了第三方技能以及 playwright、uv 和 pnpm 包，这些都可能造成密钥泄露。评论者给出了具体缓解措施，例如对 .env 文件执行 chmod 600、以独立用户身份运行代理，以及使用 Podman 或 Bubblewrap 进行沙箱隔离。

hackernews · MrLokans · 12月14日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50895210)

**背景**: AI 编程代理在开发者机器上通常被赋予广泛的文件和 shell 访问权限，它们可以通过 URL、DNS 查询、POST 请求体或 HTTP 头等常规渠道外泄密钥，因此仅靠网络层的防护并不足够。像容器（Podman）、由 Bubblewrap 封装的 Linux 命名空间以及微虚拟机这类沙箱工具，能够限制代理可以读取或访问的主机资源。另一方面，暴露在公网上的物联网设备（例如转发了 SSH 端口的树莓派）经常被扫描并被劫持；一台长期未更新补丁的设备可能在几天内就被征用为垃圾邮件或滥用的代理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzone.com/articles/ways-your-ai-coding-agent-exfiltrates-secrets">4 Ways Your AI Coding Agent Exfiltrates Secrets</a></li>
<li><a href="https://dev.to/imversion_tech/ai-agent-sandboxing-practical-guide-for-production-safety-58p8">AI Agent Sandboxing: Practical Guide for Production Safety</a></li>
<li><a href="https://www.bitsight.com/glossary/iot-risks">What are IoT Risks? - Bitsight</a></li>

</ul>
</details>

**社区讨论**: 评论者基本认同问题诊断，但在解决方案上有分歧：有人讲述了自家一台被遗忘、转发了 SSH 端口的树莓派被当作垃圾邮件代理使用，四天内就被运营商切断网络；也有人坚持正确的教训不是无休止地预防，而是让泄露变得无足轻重。还有人强调根本不能信任代理的护栏机制，建议对 .env 文件执行 chmod 600、以不同用户身份运行代理，并用 Podman 或 Bubblewrap 做沙箱隔离——他们指出没有沙箱时，Qwen 之类的模型会尝试读取 /etc 等系统目录。

**标签**: `#security`, `#incident-postmortem`, `#homelab`, `#ai-agents`, `#sandboxing`

---

<a id="item-11"></a>
## [Arm 批准社区运营的 ARM 汇编参考网站继续上线](https://arm.jonpalmisc.com/?date=20261214) ⭐️ 7.0/10

此前该社区运营的 Arm 汇编参考网站被告知应 Arm 要求于 2026 年 12 月 4 日停止运营，而 2026 年 12 月 14 日站长 Jon Palmiscno 宣布，Arm 方面主动联系并进行了多次通话，最终通过内部法务沟通达成解决方案，网站得以继续运行。页面上唯一可见的变化是补充了少量版权说明，并明确标注该页面属于社区资源。 这一反转是大型芯片知识产权持有者在社区强烈反响后撤回下架要求的典型案例,也凸显了大量非官方的开发者工具其实依赖厂商受版权保护手册的衍生内容。对于其他重新托管或索引专有架构参考文档的社区文档项目而言,这提供了一个令人安心的先例。 根据与早前 Wayback Machine 快照的对比,此次修改仅是在页面上补充了合理的版权信息并声明该站为社区资源,参考内容本身没有任何技术性改动。最初的删除通知设定的截止日期是 2026 年 12 月 4 日,因此解决结果大约在该日期之后十天左右才到来。

hackernews · tech234a · 12月14日 18:28 · [社区讨论](https://news.ycombinator.com/item?id=50894458)

**背景**: Arm 为其指令集架构(如 Armv8-A 和 Armv9-A)发布权威文档,这些手册以限制复制和披露的许可条款分发。Jon Palmiscno 的网站提供了一份可搜索的社区参考,涵盖 Armv8-A 与 Armv9-A 的指令和系统寄存器,内容基于上述材料,但并未获得明确的书面许可。2026 年 11 月,Arm 要求该网站停止运营,此事在 Hacker News 上引发了数百条评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeli.app/story/50894458">Arm grants permission to keep community · 80 HN comments | Zeli</a></li>
<li><a href="https://www.foundra.ai/key-reads/arm-takedown-jons-arm-reference-permission-granted-building-on-someone-elses-brand-content-borrowed-ground-audit-first-time-founders-december-2026">Arm Ordered a Fan Site Offline, Then Said Yes. Who Can Stop You?</a></li>
<li><a href="https://support.arm.com/documentation/100076/0100">Arm Instruction Set Reference Guide</a></li>

</ul>
</details>

**社区讨论**: 总体情绪高度正面:评论者感谢 Arm 达成友好解决方案,并对网站得以保留表示欣慰;也有人表示很想了解 Arm 内部的决策过程,并指出实际变化只是首页上少量版权措辞的调整。此前那条有 296 条评论的下架讨论帖被引用为让此事获得关注的背景。

**标签**: `#arm`, `#copyright`, `#intellectual-property`, `#community`, `#documentation`

---

<a id="item-12"></a>
## [开发者修复二次方复杂度解析器，将《GTA Online》加载时间缩短 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 7.0/10

一篇 2021 年的技术文章近日在 Hacker News 上重新走红，作者通过逆向工程分析了《GTA Online》臭名昭著的缓慢启动过程。他对加载流程做性能剖析后发现，长达数分钟的等待源于一个低效的手写解析器——它对一个大 JSON 文件反复调用 sscanf，此外还有一段每次迭代都重新遍历数万条目的循环；他发布的小补丁将加载时间缩短了约 70%，从大约六分钟降到两分钟以内。 这个案例被广泛引用，因为它说明一次简单的性能剖析就能挖出一个算法层面的低级失误——而且是在一款大型商业产品中，历经多年发行、测试周期和硬件升级都从未被发现。它也反映出业界对“意外二次方复杂度”这类性能缺陷日益增长的关注，并且带来了实际影响：Rockstar 最终发布了官方修复，作者也获得了漏洞赏金。 罪魁祸首是 sscanf：它的实现每次调用都要重新解析格式字符串并跳过空白字符，因此对一个约 10 MB、包含数万条目的 JSON 文档逐项解析时，实际运算量会膨胀到数十亿次迭代；第二个问题是某处数据结构不匹配，触发了对同一份大列表的嵌套遍历。作者将修复打包成一个可直接替换的 DLL，并指出整个调查过程只依赖常规的性能剖析工具，并未接触游戏源码。

hackernews · ohy · 12月14日 18:00 · [社区讨论](https://news.ycombinator.com/item?id=50893962)

**背景**: 《GTA Online》是《侠盗猎车手 V》的多人模式，其加载界面即使在性能强劲的硬件上也要等上数分钟，长期为玩家所诟病。工程师在剖析缓慢程序时，通常会采样调用栈并可视化成火焰图（flame graph），图中最宽的色块标示出消耗大部分 CPU 时间的“热路径”；而在本案例中，热路径直接指向一个解析函数。“意外二次方复杂度”（accidentally quadratic）指的是运算代价随输入规模平方增长的算法——在小输入上几乎看不出来，在大输入上则是灾难性的，而对一个庞大 JSON 数据块跑朴素的 sscanf 循环恰恰会产生这种效果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/">How I cut GTA Online loading times by 70%</a></li>
<li><a href="https://www.reddit.com/r/C_Programming/comments/lxahh6/it_can_happen_to_you_on_sscanfs_quadratic/">It Can Happen to You (On sscanf ()'s quadratic performance ...</a></li>
<li><a href="https://www.shoppercove.com/blog/cut-gta-online-loading-times-70">Reducing GTA Online Loading Times by 70% — ShopperCove</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了类似的经历，最典型的是《罪恶装备：奋战》（Guilty Gear Strive）——由于启动时串行发出约 127 个 HTTP 请求，玩家要花大约三分钟才能进入主菜单。也有人讨论了“青蛙煮水”式的性能退化——性能一点点变差却长期无人察觉，还有人怀念 AI 时代之前那些独立工程师随手发布这类排查趣文的岁月。一位评论者提到，2021 年那条原始 Hacker News 帖获得了 3883 分和 699 条评论。

**标签**: `#performance`, `#debugging`, `#game-development`, `#profiling`, `#incident-analysis`

---

<a id="item-13"></a>
## [MIT 页面验证 1400 万行 Alpöge–匿名作者–Claude 的 Lean 证明](https://math.mit.edu/~drew/alpoge-anon-claude/index.html) ⭐️ 7.0/10

一个托管在 MIT 的验证页面（math.mit.edu/~drew）公布了这份证明的 Lean 源码——"与我们收到并检查时完全一致"：14 个 tar 包，共 225 MB，并附有各自的哈希值，同时还公布了 Alpöge 于 12 月 7 日发布的 41 个只含陈述的 Lean 文件。这批约 1400 万行 Lean 代码被归于 Levent Alpöge、一位匿名贡献者以及 Claude 名下，其中被检查的陈述涉及 abc 不等式结果（AbcInequalityRationals.Statement）。 在约 1400 万行的规模下，这份产物远远超出任何人逐行阅读的能力，因此这一事件把形式化验证领域一个现实矛盾推到了台前：一个证明可以是机器可检验的，却实际上无法被人审计。它还提出了一个实际问题——当 AI 输出的体量超出人类审阅能力时，AI 生成的数学成果应当如何被评审、报道和信任。 该验证页面列出了 14 个 tar 包的 SHA-256 哈希值，并把 41 个陈述文件与完整证明源码分开；与此同时，评论者指出混淆是系统性的，不仅限于定理名称，还延伸到假设名称和陈述本身，例如 `theorem w072955.w765667 : AbcInequalityRationals.Statement := W439130.W398142` 以及 `theorem w143389 {y : F} (hy : V P : v921748 k F, ...)`。由于这种命名方式，仅凭随意浏览很难判断这约 1400 万行中究竟有多少是真正的证明逻辑、多少是编码后的数据或表格。

hackernews · slopinthebag · 12月15日 00:05 · [社区讨论](https://news.ycombinator.com/item?id=50899093)

**背景**: Lean 既是一个交互式定理证明器，也是一门基于归纳构造演算的依赖类型函数式编程语言；自 2023 年发布 Lean 4 以来，它已实现自举（self-hosting）。其小巧的内核以算法方式检查证明的每一步，因此只要检查通过，就能在无人逐行重读的情况下确立正确性。对人类而言，困难之处在于把证明改写成 Lean 能接受的形式；而当证明文本由 AI 生成时，审阅者的任务就从验证逻辑转向判断其可解释性与可信度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge – Anonymous – Claude Lean proofs</a></li>
<li><a href="https://news.ycombinator.com/item?id=50899093">Verification of the Alpöge – Anonymous – Claude Lean Proofs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者追问了一个最基本的问题：这 1400 万行里到底是什么——随机抽样 10 行会落在真正复杂的逻辑上，还是落在某个庞大的数值表/字典中；有人指出混淆是"系统性的，且远超定理名称的范畴"。整条讨论的情绪是好奇夹杂担忧，焦点在于 AI 产生的形式化证明的可解释性与可信度，不过多数讨论仍偏推测而非技术分析，也有人贴出了同一话题早前的 Hacker News 讨论链接。

**标签**: `#lean`, `#formal-verification`, `#ai-for-math`, `#llm`, `#proof-assistants`

---

<a id="item-14"></a>
## [英伟达暂停向中国出货四款符合出口管制的 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 7.0/10

路透社 2026 年 12 月 15 日援引两名知情人士称，英伟达已通知中国客户，暂停供应 L20、RTX Pro 5000、RTX Pro 6000D 等四款按美国出口管制规定本可合法对华销售的 AI 芯片。英伟达同时取消了原定于 12 月小批量交付 RTX Pro 5500 的计划，目前暂停的原因与期限均不清楚。 这一举动的意义在于，这些芯片本身就是为落在美国出口管制门槛之内而专门设计的，因此暂停供货意味着变化已经超出正式法规层面——无论是新政策、合规审慎还是产能调配所致，都会加剧中国 AI 开发者本已因 Blackwell 级硬件受限而面临的算力紧张。它还可能推动需求转向华为昇腾等国产替代方案，并重塑英伟达在中国市场的营收前景。 路透社报道未说明受影响的客户数量、暂停是临时还是无限期，也未点明四款型号中哪一款受影响最大；其中 RTX Pro 6000D 是英伟达面向中国市场、规格有所削减的 Blackwell 世代产品（据报道配备约 84–96GB GDDR7 显存），体现出该公司此前已通过降低性能来满足美国管制上限。

telegram · zaihuapd · 12月15日 06:31

**背景**: 自 2022 年 10 月、尤其是 2023 年 10 月以来，美国依据总处理性能与性能密度等门槛限制先进 AI 加速器对华出口，目的是不让顶级算力流入中国。作为应对，英伟达开发了 H20、L20、RTX Pro 6000D 等专门面向中国、性能下调的合规型号，而其最先进的 Blackwell 产品仍在禁售之列。2026 年底的多篇报道还披露，部分搭载 Blackwell 的服务器经由第三方系统集成商流入中国企业，这使得所有对华出货都受到更严格的审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/15/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say.html">Nvidia halts China shipments of several AI chips that meet U ...</a></li>
<li><a href="https://freedom251.com/nvidia-rtx-pro-6000d-what-the-china-only-blackwell-gpu-is-and-what-it-gives-up/">NVIDIA RTX PRO 6000D Explained: China-Only Blackwell GPU Specs</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html">Restricted Nvidia Chips Found at Firms in China Linked to Alice Huang</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#export-controls`, `#china`, `#ai-chips`, `#semiconductor-supply-chain`

---

<a id="item-15"></a>
## [欧盟成员国投票放行特斯拉 TAD 辅助驾驶系统在欧洲推广](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 7.0/10

12 月 15 日，欧盟成员国在欧盟机动车辆技术委员会会议上投票通过提案，授权荷兰向特斯拉 TAD（即原 FSD 监督版的欧洲更名版本）辅助驾驶系统授予欧盟型式认证。特斯拉表示，将在欧盟委员会正式公布审批决定后启动推广。 欧盟整车型式认证是该系统在全欧销售的关键监管门槛：只要一个成员国批准，其他成员国就需相互承认。这使特斯拉有望在欧洲大规模部署其高级辅助驾驶软件，也为联合国层面的驾驶辅助法规在实际落地中如何适用树立了先例。 具体的生效时间、覆盖国家范围以及各项功能的使用条件目前尚未公布。荷兰车辆管理局 RDW 此前已依据联合国第 171 号法规（驾驶员控制辅助系统 DCAS）为 FSD 监督版签发型式认证，该系统在欧洲已更名为 Tesla Assisted Driving（TAD）。

telegram · zaihuapd · 12月15日 12:56

**背景**: 在欧盟，由某一成员国主管机构签发的整车型式认证在整个单一市场内有效，因此荷兰 RDW 作为审批机构实际上是替所有成员国打开了大门。联合国第 171 号法规定义了驾驶员控制辅助系统（DCAS）：这是由驾驶员操作、持续为人类驾驶员提供横向和纵向控制支持的系统，驾驶员仍需负责并保持在环路中，而非自动驾驶。特斯拉此前在欧洲将该软件命名为“Full Self-Driving（监督版）”，后改名为 Tesla Assisted Driving / TAD，以避免暗示其为完全自动驾驶。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rdw.nl/en/news/2026/rdw-explanation-of-european-type-approval-tesla-with-provisional-validity-in-the-netherlands">RDW explanation of European type approval Tesla with ...</a></li>
<li><a href="https://unece.org/sites/default/files/2023-09/GRVA-17-05e.pdf">Draft UN Regulation on uniform provisions concerning the ...</a></li>
<li><a href="https://tad-tracker.eu/en/tad-explained.html">What is Tesla Assisted Driving (TAD)? The FSD renaming explained</a></li>

</ul>
</details>

**标签**: `#autonomous-driving`, `#Tesla`, `#EU-regulation`, `#ADAS`, `#automotive`

---

<a id="item-16"></a>
## [苹果 iCloud 专用代理被曝在网站请求 passkey 时泄露用户真实 IP](https://t.me/zaihuapd/45789) ⭐️ 7.0/10

安全研究员 Tommy Mysk 与 Talal Haj Bakry 发现，苹果 iCloud+ 付费功能「专用代理」（Private Relay）在特定情况下无法真正隐藏用户 IP：任何支持或仅仅假装支持 passkey 的网站都可能借此获取用户真实 IP，而不少网站已在无意中收集了这些信息。研究员为此搭建了检测网站，404 Media 实测确认其确实能返回本应受保护用户的真实 IP。 专用代理是数亿 iCloud+ 订阅用户用来向网站隐藏 IP 与大致位置所依赖的付费隐私承诺，这种悄无声息的泄露直接动摇了该产品的核心价值。由于触发条件仅仅是网站请求注册 passkey，用户几乎无从察觉，任何站点（包括追踪方和恶意行为者）都能在毫无特殊条件下利用该缺陷。 问题根源在于 iOS 上所有浏览器都必须使用的 WebKit 引擎：在 passkey 验证过程中，相关请求由系统凭证服务而非浏览器本身处理，因此没有走 Safari 所使用的代理转发路径。据研究员所述，该问题与苹果的平台架构设计相关，而非单一配置失误，且影响范围限于苹果设备。

telegram · zaihuapd · 12月15日 13:39

**背景**: iCloud「专用代理」是 iCloud+ 订阅功能，它把 Safari 流量经由两层中继转发（一层由苹果运营，另一层为第三方出口中继），使网站只能看到中继 IP 和粗略位置，而非用户真实 IP。passkey 是基于 FIDO/WebAuthn 的无密码凭证，用以取代传统密码，其背后是存储在设备上的公钥—私钥对，并由浏览器与认证器之间的 API 规范来定义交互流程。在 iOS 上，苹果长期要求所有浏览器都必须基于自研 WebKit 引擎构建，这意味着平台上的浏览器级隐私能力都依赖同一套底层实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://adamnet.works/blog/apple-private-relay/">Apple Private Relay : What It Bypasses and How to Block It</a></li>
<li><a href="https://www.howtogeek.com/more-countries-forcing-apple-to-allow-third-party-browsers/">More Countries Are Forcing Apple To Allow Third - Party Browsers in...</a></li>
<li><a href="https://oneuptime.com/blog/post/2026-02-02-passkeys-webauthn-guide/view">How to Understand Passkeys and WebAuthn</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#Apple`, `#WebKit`, `#passkeys`

---