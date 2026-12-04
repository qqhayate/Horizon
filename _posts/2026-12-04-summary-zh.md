---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 96 条内容中筛选出 25 条重要资讯。

---

1. [NSA 敦促立即迁移至后量子密码学](#item-1) ⭐️ 9.0/10
2. [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](#item-2) ⭐️ 8.0/10
3. [离开大厂，他用编码智能体独自打造 30 万行物理引擎](#item-3) ⭐️ 8.0/10
4. [Raschka 撰文分析开放权重模型究竟落后多少](#item-4) ⭐️ 8.0/10
5. [Superlogical 的 Rex 全面开放：面向并行 AI 编程智能体的终端工作区](#item-5) ⭐️ 8.0/10
6. [748B 的 DeepSeek-v4.1-Flash 未经修改跑在单张 RTX 4090 上](#item-6) ⭐️ 8.0/10
7. [Cloudflare 宣布将于 2027 年实现全面后量子加密](#item-7) ⭐️ 8.0/10
8. [Qwen 发布 Qwen4-35B-A3B：350 亿参数 MoE，仅 30 亿激活参数](#item-8) ⭐️ 8.0/10
9. [Tailscale v1.106 为其 WireGuard 隧道加入后量子密钥交换](#item-9) ⭐️ 8.0/10
10. [MiniMax 发布 M4：2.74 万亿参数开源多模态 MoE 模型](#item-10) ⭐️ 8.0/10
11. [OpenEuroLLM 发布 Prelude 9B：完全开放的欧洲大模型](#item-11) ⭐️ 8.0/10
12. [英国被迫承认曾向苹果发出秘密解密命令](#item-12) ⭐️ 8.0/10
13. [研究者险些还原 eMudhra 私钥：d=4 太小可被暴力破解](#item-13) ⭐️ 7.0/10
14. [Noema 文章警告生成式 AI 时代的“智识债务”](#item-14) ⭐️ 7.0/10
15. [以太坊研究者提议在量子紧急状态下硬分叉以挽救用户资金](#item-15) ⭐️ 7.0/10
16. [报道称 OpenAI 融资受阻，AI 泡沫正在泄气](#item-16) ⭐️ 7.0/10
17. [开发者仅凭落子时间模式即可识别国际象棋玩家身份](#item-17) ⭐️ 7.0/10
18. [ArtexPot 提出可反向攻击 AI 黑客智能体的蜜罐](#item-18) ⭐️ 7.0/10
19. [黄仁勋就英伟达中国业务在参议院接受严厉质询](#item-19) ⭐️ 7.0/10
20. [Cognition 估值据传达 780 亿美元，Baseten 达 300 亿美元，AI 融资总额超 60 亿美元](#item-20) ⭐️ 7.0/10
21. [Latent Space 深度解析 Grok Bot 1.0 与知识库上手实践](#item-21) ⭐️ 7.0/10
22. [OpenAI 阐述衡量 AI 对齐的三管齐下方法](#item-22) ⭐️ 7.0/10
23. [谷歌据称发布 Gemini 4 Neon，主打编程与科研工作流](#item-23) ⭐️ 7.0/10
24. [八大科技巨头联合支持 NIST 后量子密码标准，呼吁加快迁移](#item-24) ⭐️ 7.0/10
25. [工信部拟出台人形机器人强制性伦理国标，禁止诱导情感依赖](#item-25) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [NSA 敦促立即迁移至后量子密码学](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) ⭐️ 9.0/10

美国国家安全局（NSA）发布新闻稿，建议立即向后量子密码学迁移，以保护国家安全系统；并称前沿超级智能（SI）公司披露了影响部分在用密码系统安全的新发现。 如果当前部署的密码系统比预想更脆弱，敏感通信和关键基础设施可能在大规模量子计算机成熟之前就遭到暴露；NSA 使用紧急措辞，表明迁移已不再只是长期规划事项。 该新闻稿没有点名具体算法、技术细节或迁移时间表；它警告对手已经在收集加密信息，以便在能力具备后解密，使“先收集、后解密”成为当前风险。

rss · Schneier on Security · 12月3日 12:25

**背景**: 后量子密码学是指旨在抵御量子计算机和经典计算机攻击的加密与签名算法；RSA、ECC、Diffie-Hellman 等广泛使用的公钥方案被认为易受未来量子攻击影响。NSS 是美国联邦政府对用于情报、密码活动、指挥控制、武器或其他国家安全任务的信息系统的 designation。NIST 正在推进后量子密码标准化项目，各机构也一直在为需要替换脆弱算法的组织准备迁移指南。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://csrc.nist.gov/glossary/term/national_security_system">national security system (NSS) - Glossary | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography`, `#quantum computing`

---

<a id="item-2"></a>
## [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 宣布，从 2027 年 3 月 15 日起，Chrome 将停止信任基于 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥，作为其保障 HTTPS 连接安全并加速向后量子密码迁移计划的一部分。包含 P-256 CA 密钥的证书链将被不再信任，受影响的网站需要更换证书。 由于大量现有 TLS 证书链可能仍依赖 P-256 CA 密钥，该政策将迫使网站运营者和 CA 清点并更换受影响证书，否则将面临浏览器信任警告。这也表明浏览器厂商正加速推动支持后量子密码的 PKI，影响整个 HTTPS 生态。 从 2027 年 3 月 15 日起，Chrome 将不再信任包含 ECDSA P-256 CA 密钥的证书链；有报道估计，目前仍受信任且未过期的 TLS 证书中约 25% 可能受影响。该举措被定位为 ECC 向后量子密码过渡的一部分，因此受影响的运营者需在截止日期前迁移 CA 密钥和证书链。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**背景**: HTTPS 依赖由证书颁发机构（CA）签发的 TLS 证书；浏览器只有在 CA 的签名密钥和证书链符合其安全政策时才会信任该 CA。ECDSA P-256（secp256r1）是一种广泛使用的椭圆曲线签名算法，能以较小密钥提供较强安全性，但并不具备抗量子能力。后量子密码迁移是整个行业向能够抵御未来量子计算机攻击的算法过渡的过程，通常采用混合密钥交换，把经典算法与后量子算法结合使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/Post-Quantum_Cryptography_Migration">Post-Quantum Cryptography Migration</a></li>

</ul>
</details>

**社区讨论**: 评论者积极讨论 P-256 的变化究竟反映 ECC 真的被削弱，还是出于后量子迁移的预防性措施；有人引用 Bruce Schneier 关于 P-256 已被“攻破”的模糊说法，并询问 secp256k1 等其他曲线是否受影响。还有人质疑为何浏览器集中采用混合方案 X25519MLKEM768，而不是 NSA 推荐的 P-384 与 MLKEM-1024 组合，并推测这可能与包大小、MTU 等实际限制有关。

**标签**: `#HTTPS`, `#Chrome`, `#cryptography`, `#ECC`, `#post-quantum`

---

<a id="item-3"></a>
## [离开大厂，他用编码智能体独自打造 30 万行物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

一位有 23 年硬件经验的机械/产品设计工程师今年 4 月离开大厂，公开了自己独自用编码智能体从第一性原理构建工程物理引擎的经历：累计 1000 多次会话、约 30 万行代码，测试套件规模约为产品代码的 75%。最令他意外的是第 2 周——更新的前沿模型（文中称 Fable 5.2 与 Carbon 4）能用一个自由形式的智能体步骤稳定完成原管线中的多步环节，于是他把历时 5 个月搭起的 89 步无状态管线重构为 15 步，并删掉约 10 万行代码。 这是一个具体例证：模型能力升级可以在几周内把围绕旧模型局限手工搭建的脚手架变成技术债。对构建多步 LLM 管线、或把产品押注在自研 agent 框架上的团队和独立开发者都有直接参考价值，也为“智能体编程还需要多少人工流程”的讨论补上了一个真实规模的样本（30 万行代码、1000 多次会话）。 其架构刻意切分职责：由 LLM 负责构建符号残差方程 R(x) = 0，具体的数学求解与目标寻优交给独立的确定性求解器，从而限制了模型出错的影响范围。原管线是无状态设计，这正是一步能力更强的智能体步骤能够吞并原先多步环节的原因；作者也强调，要在 1000 多次智能体会话中防止架构漂移，靠的是刻意的方法而不是运气。

hackernews · James_Stryker_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**背景**: 编码智能体（agentic coding）把 AI 从“自动补全”推进到“自主任务执行者”：它把大语言模型的推理能力与代码工具、执行环境结合起来，可以自行读写文件、编写代码并运行测试。在本项目中，物理问题被写成符号残差方程 R(x) = 0，这是把一组工程关系转化为求根问题的常见做法。确定性求解器指给定相同输入必然产生相同输出、内部状态路径也相同的算法，它不像 LLM 采样那样带有随机性，因此可复现、可验证，也正是这套设计把数学部分交给它来兜底的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Agentic_coding">Agentic coding</a></li>
<li><a href="https://claude.com/resources/articles/introduction-to-agentic-coding">Introduction to agentic coding | Claude by Anthropic</a></li>
<li><a href="https://en.wikipedia.org/wiki/Deterministic_algorithm">Deterministic algorithm - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 在约 300 条评论的 Hacker News 讨论中，从业者普遍认同真正的变化是心智负荷：日常琐碎任务被抽走后，剩下的是几乎连续不断的高强度取舍。有评论反驳“脚手架白做了”的隐含判断，认为原先那套 89 步工作正是让更强智能体得以成功的上下文基础；也有人分享了类似经历（有人在两个月内用智能体写出 30 万行的“个人版 Netflix”）。另一种反复出现的观点是，最受冲击的并非求解器这类硬问题，而是大量枯燥的业务流程与胶水代码岗位；还有评论质疑，AI 的存在本身是否削弱了这款软件的价值。

**标签**: `#agentic-coding`, `#LLM`, `#software-engineering`, `#engineering-tools`, `#AI-assisted-development`

---

<a id="item-4"></a>
## [Raschka 撰文分析开放权重模型究竟落后多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了题为《How far behind are open-weight models?》的博客文章，系统分析了开放权重大语言模型与闭源前沿模型之间真实存在的性能差距，并给出了以月为单位的落后时间估计。该文在 Hacker News 上引发了约 683 分、546 条评论的热烈讨论。 开源与闭源之间的差距，直接决定企业和研究者能否自托管能力足够的模型、而不必依赖专有 API，这关系到成本、隐私和供应商锁定。由于开放权重模型发布的时间点往往只比前沿模型晚几个月，这篇分析对于正在考虑是否基于开放模型构建应用的人具有实际参考价值。 该分析主要基于公开的基准测试分数，而非真实任务评测，因此不可避免地带有基准污染和“刷榜”（benchmaxing）等常见局限。评论者还指出，落后时间的估计在很大程度上取决于以哪一款闭源旗舰模型作为参照，选择不同参照会让结论相差数月。

hackernews · Sebastian Raschka · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开放权重模型是指训练后的参数（即神经网络的权重和偏置）被公开发布的 AI 系统，任何人都可以下载、运行和微调；相比之下，闭源模型只能通过 API 访问。衡量进展通常依赖覆盖推理、编程和数学等能力的标准化基准测试，这些测试会产出排行榜分数，但并不总能反映实际可用性。因此人们一般用“时间差”来表述这种差距：今天的顶尖开放模型，大致相当于多少个月前的闭源前沿模型水平？

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model? - Stanford HAI</a></li>
<li><a href="https://www.edgepedia.org/information-asymmetry">Information asymmetry — Edgepedia</a></li>

</ul>
</details>

**社区讨论**: 评论者从多个角度对文章的框架提出质疑：有人认为“竞赛”思维扭曲了讨论，因为两年前的模型在配合适当护栏的情况下已足以胜任许多任务；也有人指出开放模型实验室反而是关键创新的源头，例如 DeepSeek R1 论文提出的 GRPO，而闭源实验室从中获益更多。还有人直接反驳文章的落后估计，依据具体的模型发布时间线认为差距更接近 6 至 7 个月；一位用户表示自己使用带缓存的国产开放模型每月花费仅约 7 美元，已半年多没有为前沿模型付费。另有批评认为基准分数基本没有意义，因为模型都在针对基准做优化。

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI research`, `#open source AI`, `#model comparison`

---

<a id="item-5"></a>
## [Superlogical 的 Rex 全面开放：面向并行 AI 编程智能体的终端工作区](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 8.0/10

Superlogical 将 Rex 从需要邀请的公开测试阶段推进到正式全面开放，所有用户都可以使用这个用于并行运行和编排多个 AI 编程智能体的终端工作区。该发布在公司更新页面上公布，并在 Hacker News 上获得约 899 分和 303 条评论。 随着开发者越来越多地同时调度多个编程智能体（如 Claude Code、Codex、OpenCode），一个专门的多路复用式工作区有可能成为这种工作流的协调层。联合创始人 Mitchell Hashimoto 的参与放大了它的关注度——他在 HashiCorp 和 Ghostty 上的履历，让这个项目在以终端为中心的开发者群体中拥有非同寻常的可信度。 执行 `rex skill setup` 命令会把 Rex 技能安装到 Claude Code、Codex、OpenCode 和 Pi 中，并附带会话钩子；此后智能体就能打开标签页、拆分窗格、读取终端屏幕内容并向其中输入文字。macOS 应用率先推出，发布讨论中也提到了 Windows 和 Linux 客户端，而 Rex 本身并非开源软件。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**背景**: 像 tmux 这样的终端多路复用器，可以让一个终端窗口承载多个持久会话，拆分成多个窗格，并可通过 SSH 分离和重新连接。AI 编程智能体是由大模型驱动的工具，能在较少人工监督下编写、调试和测试代码，而让多个智能体并行处理不同任务，正成为加速开发的常见做法。Rex 的定位就是为这种多智能体模式量身打造的工作区，而不是让智能体勉强附着的通用多路复用器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal ... - Sulat AI & Tech News</a></li>
<li><a href="https://terminaltrove.com/terminals/rex-terminal/">Rex by Superlogical - Terminal and Multiplexer</a></li>
<li><a href="https://www.producthunt.com/products/superlogical">Rex (Beta): Building the multiplexer for all work | Product Hunt</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论相当实质而非宣传性质：多位用户直接追问 Rex 到底解决什么问题、与 tmux、Ghostty、SSH 和桌面应用相比定位在哪，其中一人表示自己装了但依然"没搞懂"。另一些人则对运行一个能看到你所有输入内容的闭源终端表达了信任顾虑，还有早期用户希望有一段演示视频展示如何高效地进行多智能体协作。联合创始人 Mitchell Hashimoto 在帖中汇总并回答了这些常见问题。

**标签**: `#AI agents`, `#developer tools`, `#terminal`, `#product launch`, `#open source concerns`

---

<a id="item-6"></a>
## [748B 的 DeepSeek-v4.1-Flash 未经修改跑在单张 RTX 4090 上](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 8.0/10

Axel Labs 发布了一项研究演示：通过把模型权重卸载到约 500GB 的系统内存中，DeepSeek-v4.1-Flash 得以未经任何修改地运行在单张 RTX 4090 上。该帖子在 Hacker News 上获得 345 分和 73 条评论，读者围绕这套配置的真实成本与实用性展开了讨论。 这表明前沿规模的混合专家（MoE）模型可以只靠一张消费级显卡在本地提供服务，而不必依赖数据中心集群，对注重隐私的用户、爱好者和中小团队都有意义。与此同时，这次演示把讨论焦点从“能不能跑”转向“代价有多大”，因为所需的内存才是成本的主要来源。 由于大部分权重存放在 CPU 内存中并被流式传输到 GPU，解码速度受内存带宽而非 4090 算力限制，而且一张 24GB 显存的卡一次只能容纳模型的一小部分。评论者指出，支撑这次演示的约 500GB 内存成本大约在 2 万美元量级；而 MoE 架构每个 token 只激活一小部分参数，正是这种方案能够成立的关键。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**背景**: 混合专家模型把前馈层拆分成许多“专家”，每个 token 只经过其中少数几个，因此总参数量远大于每个 token 实际参与计算的参数量。DeepSeek-v4.1-Flash 就是这类模型，其官方模型卡显示主干参数为 552B，原生支持多模态输入，上下文窗口最长可达一百万 token。卸载（offloading）是指把放不进显存的权重留在系统内存或 NVMe 存储中，只在需要时把所需部分搬到 GPU，以速度换取运行远超显卡显存容量的模型的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash">deepseek-ai/ DeepSeek - V 4 . 1 - Flash · Hugging Face</a></li>
<li><a href="https://www.deepseek.com/en/news/deepseek-v4-1-flash/">Introducing DeepSeek - V 4 . 1 - Flash : smarter, faster, more efficient.</a></li>
<li><a href="https://xinnor.io/blog/does-ai-model-offloading-matter-benchmarking-ram-and-nvme-strategies-for-llm-training/">Does AI model offloading matter? Benchmarking RAM and NVMe ...</a></li>

</ul>
</details>

**社区讨论**: 社区情绪在热情与成本质疑之间摇摆：有评论者表示这篇帖子促使他在一台老旧主机上用 6GB 的 RTX 2060 加 64GB DDR4 运行 Qwen4 28B MoE，速度约 30 tok/s；也有人强调“单张 4090”的说法掩盖了约 2 万美元的内存开销，认为认真优化 NVMe 卸载才是更现实的方向。一位拥有 32 核 Epyc、512GB DDR4、两张 3090 加两张 4090 的用户表示，用量化版本解码只有 40 tok/s，并很期待尝试作者的推理引擎。

**标签**: `#LLM inference`, `#model offloading`, `#DeepSeek`, `#local AI hardware`, `#Mixture-of-Experts`

---

<a id="item-7"></a>
## [Cloudflare 宣布将于 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布了名为“Project Quantum Leap（量子跃迁计划）”的方案，目标是在 2027 年前让其网络与全部服务实现完全后量子化，即它所终结的 TLS 连接将改用抗量子算法，而不再依赖 RSA 与椭圆曲线加密。该承诺覆盖 Cloudflare 自有的边缘网络与产品，公司同时呼吁客户及整个互联网生态立即开始迁移，而不是等到真正具备破解能力的量子计算机出现后再行动。 Cloudflare 位于大量网站的前端，因此其举措实际上会把后量子握手推送到海量站点和客户端上，无论这些站点自身是否有迁移计划。这成为迄今最强烈的信号之一：后量子迁移已从研究与标准化阶段进入生产基础设施层面，并将倒逼 CDN、云厂商、浏览器和源站服务器跟进。 实际部署后量子加密通常采用混合密钥交换与混合签名，以便在经典算法或后量子算法任一被攻破时仍能保证安全；同时还需要“加密敏捷性”，因为算法仍可能被新的攻击手段削弱。Cloudflare 只能让自身边缘网络实现后量子化，其无法控制的客户端、源站服务器与证书颁发机构也必须完成升级，端到端连接才能真正做到抗量子。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码学（PQC）指的是这样一类公钥算法：它们被设计为能够抵御运行 Shor 算法的足够强大的量子计算机的攻击，而 Shor 算法可以高效求解 RSA 与椭圆曲线加密所依赖的整数分解和离散对数问题。NIST 已于 2024 年发布首批三项 PQC 标准；迁移之所以被认为紧迫，很大程度上源于 Mosca 定理——系统必须在其所保护的数据仍需保密之前完成升级——以及“先收集、后解密”的威胁，即今天录下的加密流量可能在多年后被解密。TLS 是保障 HTTPS 的协议，因此替换其密钥交换与签名算法是让普通网页流量实现后量子化的主要抓手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://www.paloaltonetworks.com/cyberpedia/what-is-quantum-computings-threat-to-cybersecurity">8 Quantum Computing Cybersecurity Risks + How to Prepare</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transport_Layer_Security">Transport Layer Security - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体关注但持怀疑态度：多人质疑这一叙事的框架，指出目前尚无有用的量子计算机，且已有后量子方案被证明弱于预期；一位评论者认为，如果真正的担忧是 AI 驱动的密码分析，那么针对 Shor 算法而非 AI 设计的后量子密码未必有用。也有人警告不要因此自满、也不要把此事当作营销卖点，强调不使用 Cloudflare 的人必须自行完成迁移，以保持去中心化与安全的兼容；一位评论者还附上了 Daniel J. Bernstein 关于标准化流程可能弱化密码学的批评文章，另一位则引用 Cloudflare CEO 的说法：凡是使用 RSA 或椭圆曲线密码的东西都应假定已被攻破。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#cybersecurity`, `#TLS`, `#quantum computing`

---

<a id="item-8"></a>
## [Qwen 发布 Qwen4-35B-A3B：350 亿参数 MoE，仅 30 亿激活参数](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 发布了 Qwen4-35B-A3B，这是一个开放权重的稀疏混合专家（MoE）模型，总参数量 350 亿，每个 token 约激活 30 亿参数，于 2026 年 12 月以 Apache 2.0 许可证发布。它是一款支持 100 万 token 上下文窗口的多模态图文输入模型，也是通义千问旗舰系列的开源版本。 由于每个 token 仅激活约 30 亿参数，该模型可以现实地运行在单张工作站 GPU 甚至笔记本电脑上，而社区基准测试显示它在 Artificial Analysis 智能指数上得分 25，接近 Mistral Large 4（26）与 Qwen3.8-Flash-Next（28）。宽松的许可证、多模态输入能力与在小硬件上可运行这三者的结合，使它有望像此前的小尺寸 Qwen 模型那样催生出一个本地微调生态。 该模型采用稀疏 MoE 架构，上下文长度达 100 万 token；实践者报告称 NVFP4 量化在精度上的损失处于测量误差范围内，并且在 RTX 6000 MaxQ 96GB 上以 4 路并发可达到约 438 tokens/s。Unsloth 已提供量化后的 GGUF 权重及量化分析图表，不过至少有一位早期用户认为，它在复杂任务上的提示词遵循能力明显落后于 Qwen3.8-Flash-Next。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 混合专家（MoE）模型通常会标注两个参数量：总参数量决定权重需要占用多少显存或内存，而激活参数量大致决定每生成一个 token 所需的算力。这正是为什么一个 350 亿参数的模型既能小到放进消费级硬件，又能在质量上接近大得多的模型——因为每个 token 只会有部分专家被激活。实际本地推理还高度依赖周边生态，例如 GGUF、NVFP4 等量化格式，llama.cpp、Ollama 等运行时，以及社区发布的推理速度基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b">Alibaba Cloud Model Studio:qwen4-35b-a3b</a></li>
<li><a href="https://modeldrops.com/guides/mixture-of-experts-explained/">Mixture of Experts (MoE) Explained: Total vs Active Params</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（约 750 分、168 条评论）整体气氛热烈，用户分享了具体的部署数据、与 Minimax M4 和 Opus 5.5 的图片转 HTML 构建对比，以及 Artificial Analysis 的基准链接。评论者特别指出 Apache 2.0 许可证以及 30 亿激活参数能塞进笔记本电脑这两点是被低估的优势；也有少数人持保留意见，认为它在复杂任务的提示词遵循上完全比不过 Qwen3.8-Flash-Next。

**标签**: `#LLM`, `#open-weights`, `#Mixture-of-Experts`, `#local-inference`, `#model-benchmarks`

---

<a id="item-9"></a>
## [Tailscale v1.106 为其 WireGuard 隧道加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布了 1.106 版本，在其基于 WireGuard 的隧道中内置了后量子密钥交换，使节点之间协商的会话密钥能够抵御未来的量子解密。该改动主要针对“先收集、后解密”（harvest now, decrypt later）型攻击者——他们今天录下加密流量，寄希望于未来量子计算机成熟后再破解。 Tailscale 是使用最广泛的重叠网络（overlay network）工具之一，因此默认开启的后量子升级把 PQC 从研究论文推向了日常开发者与企业基础设施。这也展示出其他基于 WireGuard 的产品很可能效仿的路径：不必等待协议彻底重写，先换上抗量子的临时密钥交换即可。 正如安全研究者 Thomas Ptacek 指出的，这只为临时密钥交换提供了抗量子能力，而非 WireGuard 的 Noise 握手中所有安全属性都具备抗量子性，并且该交换在理论上仍可被中间人攻击——不过中间人通常被认为不在 HNDL 威胁模型范围内。此外，该保护仅覆盖隧道内的流量；静态存储的数据以及 Tailscale 之外的网段流量仍需另行处理。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: WireGuard 的握手依赖 Curve25519 椭圆曲线 Diffie-Hellman，足够强大的量子计算机运行 Shor 算法即可将其攻破，因此由它派生密钥加密的内容都存在长期风险。“先收集、后解密”是一种被动且难以察觉的策略：攻击者先把截获的密文存起来，等量子硬件跟上再解密——这正是拥有长期敏感数据的机构现在就要迁移的原因。后量子密钥交换用基于格的方案（如 ML-KEM）替换或混合经典步骤；OpenSSH 自 2022 年的 9.0 版本起已默认提供后量子密钥协商，Rosenpass 则为 WireGuard 提供了类似的附加方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post - Quantum Cryptography</a></li>
<li><a href="https://qsentinel.com/knowledge-base/post-quantum/harvest-now-decrypt-later-the-quantum-threat-you-face-today/">Harvest Now Decrypt Later : The Quantum Threat You Face Today</a></li>

</ul>
</details>

**社区讨论**: 评论整体偏正面，有人称 Tailscale 是“被严重低估的工具之一”，也有人强调其意义超出 Tailscale 本身：即便应用和基础设施都尚未支持 PQC，只要经隧道传输，就能在隧道内获得对 HNDL 的防护。最有分量的回应来自 Thomas Ptacek 对 Noise 握手中究竟哪些部分抗量子、哪些不抗量子的细致辨析；另有人顺带吐槽这家主打隐私的公司在其官网把分析/广告的退出流程做得很繁琐。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#privacy`

---

<a id="item-10"></a>
## [MiniMax 发布 M4：2.74 万亿参数开源多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数达 2.74 万亿，每 token 激活 660 亿参数，上下文窗口为 100 万 token。官方称 M4 在长周期编程和智能体任务上位居开源模型前列，并在单颗华为昇腾 950DT 芯片上实现 1589 tps 的解码吞吐（每用户 100 tps）。 M4 让开发者能够使用到一个前沿规模的开源多模态模型，而其在华为芯片上宣称的推理效率，为“国产芯片即便硬件规格较弱、在推理场景仍具竞争力”这一论点提供了重要佐证。如果这些数据经得起验证，将增强中国 AI 生态中非英伟达部署方案的说服力。 MiniMax 称，在 100 TPS 输出速度下，运行于华为 950DT 的 M4 吞吐量是运行于英伟达 GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。值得注意的是，发布时模型权重尚未公布，因此“开放权重”的说法以及真实能力仍待独立测试者验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种把模型拆分为多个专门子网络、每个 token 只激活其中一小部分的架构，因此模型可以拥有数万亿参数，而单 token 计算量仍可控——这正是 M4 总参数 2.74 万亿、但每 token 仅激活 660 亿的原因。“原生多模态”指模型从一开始就在文本、图像等多种模态上联合训练，而非事后外挂视觉能力。华为昇腾 950DT 和阿里平头哥镇岳 M890 是国产 AI 加速芯片，被定位为英伟达 GPU 的替代方案；在出口管制背景下，中国大模型团队正加速转向国产硬件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>

</ul>
</details>

**社区讨论**: 评论者对华为芯片上宣称的推理效率感到震惊，有人调侃“黄仁勋的担忧是有道理的”；但也有人提醒，此前的 MiniMax M2、M3 似乎对基准测试过拟合，在实际编程任务中不如 Kimi K2.7/K3.1。还有人分享了通过 OpenRouter 的初步实测体验，指出未指定推理等级时会默认使用 Max 档，并对开源模型的整体崛起表示欢迎。

**标签**: `#LLM`, `#open-weight models`, `#multimodal AI`, `#Mixture-of-Experts`, `#AI hardware`

---

<a id="item-11"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开放的欧洲大模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

泛欧洲联盟 OpenEuroLLM 发布了其首个正式模型 Prelude 9B，这是一个 90 亿参数的多语言稠密文本基座模型，以 Apache 2.0 协议开放了基座模型、退火前与退火后检查点、中间检查点、训练数据、训练代码与配置、W&B 训练日志以及评测结果。指令微调版本尚未发布，而 320 亿参数的后续模型已在训练中，并在 Hugging Face 上提供公开的进度面板。 在多数所谓“开放”模型只放出权重的当下，同时公开数据、代码、中间检查点和训练日志非常罕见，这让整个训练过程可复现、可审计，对开放科学研究价值很大。它同时也标志着欧洲在人工智能领域追求“技术主权”的努力，背后依托的是 EuroHPC 的超算资源而非某一家公司。 Prelude 9B 是一个稠密、纯文本的多语言基座模型，在 1024 块 GPU 上使用约 10 万亿 token 训练而成；此次特意同时放出退火前和退火后的检查点，方便研究者考察最后阶段使用高质量数据做退火的影响。指令微调版本尚未提供，因此开箱即用的对话能力有限，而 320 亿参数的后续模型训练进展可被公开追踪。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: OpenEuroLLM 是一个由欧盟共同资助、联合多家 AI 初创公司与研究机构组成的泛欧洲计划，目标是打造开放的多语言基础模型。在大模型训练中，模型先在海量语料上预训练，训练末尾再用规模更小、质量更高的数据混合做“退火”，能明显提升效果——这正是分别提供退火前与退火后检查点的原因。这一规模的训练通常运行在 Leonardo、LUMI 等欧洲高性能计算机上，二者均由 EuroHPC 联合执行体支持。Apache 2.0 是一种宽松的开源许可证，允许商用和修改。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎又一个真正开放的模型发布，赞赏训练过程可公开观察，并指出 Leonardo 和 LUMI 背后的 EuroHPC 支持。也有人持怀疑态度，认为欧盟资助的项目实际影响往往有限，动机可能主要是获取欧洲资金；另一些人则认为，欧洲并未止步所释放的信号或许比结果本身更重要，并希望接下来出现视觉模型。

**标签**: `#open-source-llm`, `#llm-training`, `#model-release`, `#reproducibility`, `#european-ai`

---

<a id="item-12"></a>
## [英国被迫承认曾向苹果发出秘密解密命令](https://www.schneier.com/blog/archives/2026/12/uk-forced-to-admit-it-served-apple-with-a-secret-decryption-order.html) ⭐️ 8.0/10

在多年拒绝确认或否认之后，英国政府如今被迫承认，它曾依据《2016 年调查权力法》第 253 条向苹果发出了一份秘密的“技术能力通知”（TCN），这一承认是在调查权力法庭（IPT）于 2026 年 11 月作出裁决后作出的。这是英国官方首次确认其秘密解密要求确实已送达苹果。 这是首次有此类针对美国大型科技公司的秘密命令被迫公之于众，为外界挑战秘密监控要求开创了先例。它直接影响到每一位英国 iCloud 用户，也将左右全球围绕加密与监控的争论，并可能鼓励对其他政府和公司提出类似的透明度挑战。 TCN 是一种秘密的法定命令，可强制电信或邮政运营商构建或维持用于合法拦截、设备干扰或通信数据获取的技术能力，且通常禁止接收方对外披露。苹果拒绝服从，转而为英国用户关闭了端到端加密的“高级数据保护”（ADP）功能；尽管法庭已作出裁决，该通知的具体内容在很大程度上仍属机密。

rss · Schneier on Security · 12月3日 12:07

**背景**: 《2016 年调查权力法》是英国规范监控活动的主要法律框架，其第 253 条允许内政大臣发出“技术能力通知”，强制企业修改其服务以配合调查。这类通知以秘密方式发出，英国政府历来采取“既不确认也不否认”的政策以避免暴露其存在。调查权力法庭（IPT）是英国的记录法院，隶属内政部但独立运作，负责受理针对情报机构等公共机构监控行为的投诉。苹果的“高级数据保护”是一项可选的 iCloud 设置，可将端到端加密扩展到大部分 iCloud 数据，使苹果自身也无法读取这些内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/19/u-k-government-forced-to-disclose-secret-apple-backdoor-order/">UK government forced to disclose secret Apple backdoor order</a></li>
<li><a href="https://en.wikipedia.org/wiki/Investigatory_Powers_Tribunal">Investigatory Powers Tribunal</a></li>
<li><a href="https://cunicula.com/en/articles/uk-apple-adp-technical-capability-notice">Apple Advanced Data Protection and the UK Technical Capability ...</a></li>

</ul>
</details>

**标签**: `#encryption`, `#surveillance`, `#privacy`, `#UK policy`, `#Apple`

---

<a id="item-13"></a>
## [研究者险些还原 eMudhra 私钥：d=4 太小可被暴力破解](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 7.0/10

安全研究者 Hanno Böck 发表文章，讲述他如何险些还原一张由 eMudhra 签发的证书背后的 ECDSA 私钥——该私钥取值仅为极小的数字 d=4。由于如此小的标量只需逐个试算候选值就能找到，这把密钥实际上是可以被暴力破解的，根本没有真正的密码学强度保护。 证书颁发机构签发了私钥可被猜出的证书，这直接动摇了 TLS 与代码签名的信任模型，因为任何还原出私钥的人都能冒充证书持有者或签发恶意产物。此案说明，即使错误如此明显，整个 PKI 生态中的弱密钥检测依然并不完备。 文章指出，小标量的椭圆曲线测试向量确实存在——Google 的 BoringSSL 就带有 d=2 和 d=3 的 ECDSA P-384 测试密钥——而 Böck 自己的 badkeys 黑名单已标记了这些值，却唯独漏掉了 d=4，他称之为一次“差一点命中”。在实践中，逐个遍历一段很小的低私钥值区间成本极低，完全可以纳入常规的弱密钥扫描流程。

hackernews · hannob · 12月4日 09:15 · [社区讨论](https://news.ycombinator.com/item?id=50758376)

**背景**: 在 ECDSA 中，私钥是一个取自极大取值范围中的数字 d，公钥则是曲线点 d·G，其安全性依赖于 d 不可预测。如果 d 非常小，攻击者只需依次计算 1、2、3、4……对应的公钥（或用“小步大步算法”跳跃式搜索），直到与证书中的公钥匹配，即可立刻得到私钥。eMudhra 是一家印度公钥基础设施公司，经印度认证机构监管局（Controller of Certifying Authorities）授权签发数字签名证书，是该国主要的证书签发机构之一。像 badkeys 这样的工具会维护已知被攻破或弱公钥的黑名单，以便发现并吊销这类证书。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html">How I almost found the eMudhra d=4 Private Key - Hanno's blog</a></li>
<li><a href="https://security.stackexchange.com/questions/287390/how-was-the-emudhra-private-key-vulnerability-discovered">How was the eMudhra private key vulnerability discovered</a></li>
<li><a href="https://en.wikipedia.org/wiki/EMudhra">eMudhra - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 有评论者希望更清楚地解释“小步大步算法”，并询问它是否是从最小值开始攻击公钥的最佳方法；还有人设想是否能做一个覆盖全互联网的爬虫，甚至让浏览器在建立 HTTPS 连接时顺手花几秒钟暴力试算弱密钥。另一些人则讨论为何会生成如此小的私钥——究竟纯粹是低级失误，还是误以为存在性能收益——并有评论者引用了那则关于“密码学被运气破解”的经典 xkcd 漫画。

**标签**: `#cryptography`, `#security`, `#ecdsa`, `#pki`, `#vulnerability-research`

---

<a id="item-14"></a>
## [Noema 文章警告生成式 AI 时代的“智识债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志发表题为《生成式 AI 之后的智识债务》的文章，指出生成式 AI 让人们和机构能够在自己并不真正理解的工作成果上署名，使这一问题从医院、征信机构扩展到文化的消费与生产方式之中。文章重新启用并扩展了“智识债务”这一概念，其思想源头可追溯到 Ward Cunningham 于 1992 年提出的“技术债务”比喻，以及 Jonathan Zittrain 在 2019 年对同一术语的阐述。 这篇文章为工程师群体和知识工作者文化中蔓延的一种担忧赋予了名称：AI 辅助产出的速度可能远超人类维持、调试或为这些成果辩护所需的理解力，于是今天的效率会变成明天的脆弱。由于它正好切中围绕 AI 辅助编程的争论，因此对开发者、代码评审者以及必须决定“多少思考可以放心交给模型”的管理者都有直接影响。 文章的核心论点是：智识债务在知识工作中已成为“常态”而非边缘案例；相关报道还将这一论点与麻省理工学院的“Your Brain on ChatGPT”认知债务研究，以及 METR 关于资深开发者使用 AI 工具后速度反而慢约 19% 的发现联系起来。值得注意的是，这一概念被定位为一种“债务”而非“禁令”：就像技术债务一样，只要被记录在案并在日后用真正的理解去偿还，它也可以是一笔有意为之、值得付出的交易。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**背景**: “技术债务”一词由程序员 Ward Cunningham 在 1992 年写给上司的一份报告中提出，借用金融比喻：快速交付不够理想的代码如同借钱，日后要以为额外的维护工作支付“利息”。Jonathan Zittrain 在 2019 年将这一想法扩展为“智识债务”，指我们依赖其答案、却不理解其推导过程的系统，最初聚焦于医学和信用评分领域的机器学习应用。Noema 这篇文章认为，大语言模型已使这类“借贷”从专业领域的隐忧变成日常习惯，因为如今任何人都能生成看似合理的代码、文章或分析，却不掌握其背后的推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者大体认同文章主旨，同时划出了一条务实的界线：把编码交给 AI 可以，但不能把技术决策交出去；一位开发者还讲述了自己首次拒绝 AI 撰写的 PR，原因是作者无法解释或维护那段代码。也有人警告，把思考外包“最终会让人变笨”，并引用琼·狄迪恩关于“写作是为了弄清自己在想什么”的说法；另有一位评论者提出反向观点，认为 AI 智能体正通过更快的 CI/CD 和更好的监控带来“技术红利”。

**标签**: `#generative-ai`, `#intellectual-debt`, `#software-engineering`, `#ai-assisted-coding`, `#tech-culture`

---

<a id="item-15"></a>
## [以太坊研究者提议在量子紧急状态下硬分叉以挽救用户资金](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

以太坊研究论坛（ethresear.ch）上的一篇帖子提出了在遭遇大规模量子攻击、钱包资金被大量盗取时，以太坊如何通过硬分叉挽回大部分用户资金的具体操作方案。其核心思路是：一旦确认出现明确的大规模盗币行为，就回滚该区块之后的所有区块，把链倒回到攻击发生前的状态。 以太坊账户依赖 secp256k1 的 ECDSA 签名，一旦出现足够规模的可容错量子计算机，Shor 算法就可能将其破解，使大量链上资产面临风险。因此，一次协调一致的硬分叉应对不仅影响 ETH 持有者，也会波及所有依赖以太坊安全性与结算保证的代币、DeFi 协议以及衍生链。 一个关键细节是：地址的公钥只有在它发起过交易后才会暴露，从未动用过的地址只暴露哈希值，因而相对安全；而已经发生过交易的账户，其公钥会永久留在链上。该提案明确定位为遏制损失的应急措施而非彻底解决方案，而且任何追溯回滚都会连带撤销无关交易以及构建在以太坊之上的各条链的状态。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**背景**: 以太坊的外部账户使用基于 secp256k1 曲线的 ECDSA 签名来签署交易，这与比特币相同，其安全性建立在“从公钥反推私钥在计算上不可行”这一假设之上。而 Shor 算法可以让这一反推在大型容错量子计算机上变得高效，这正是量子风险被视为对椭圆曲线密码学生存性威胁的原因。硬分叉是一种不向后兼容的协议变更，需要所有节点采纳；以太坊此前就用过一次——2016 年的 DAO 硬分叉通过改写历史追回被盗资金，并由此分裂出以太坊经典（Ethereum Classic）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethereum.org/roadmap/security/quantum-resistance/">Post-quantum cryptography on Ethereum | ethereum.org</a></li>
<li><a href="https://21vox.com/quantum-exposure-checker">Bitcoin Quantum Exposure Checker: Is Your Address's Public ...</a></li>
<li><a href="https://tetherwiki.com/wiki/ethereum_hard_fork_dao">Ethereum Hard Fork : DAO – TetherWiki</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对追溯回滚持怀疑态度：Animats 指出以太坊历史上只在 2016 年 DAO 事件中这么做过，而如今回滚交易要困难得多，因为被盗资金会转移到分叉触及不到的其它链上，相关项目也很可能提起诉讼。AnotherGoodName 就公钥暴露问题寻求澄清，并确认每次交易都会完整交出公钥，因此一旦量子破解发生，所有已使用过的账户都会失守。a_ba 则质疑为何唯独加密货币受到如此冲击，而传统银行业同样依赖类似密码学；另有评论者将其与近期量子警告后长期休眠比特币钱包发生转移的事件作了对比。

**标签**: `#Ethereum`, `#quantum computing`, `#cryptocurrency security`, `#hard forks`, `#blockchain`

---

<a id="item-16"></a>
## [报道称 OpenAI 融资受阻，AI 泡沫正在泄气](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐️ 7.0/10

Futurism 的一篇报道称 OpenAI 目前融资困难，并引用消息人士的话说“泡沫里的空气已经泄出来了”，将此解读为整个 AI 投资热潮可能正在降温的证据。该文在 Hacker News 上引发了大量讨论，争论这究竟是 OpenAI 自身的问题，还是整个 AI 基础设施建设的信贷环境正在收紧。 OpenAI 的商业模式依赖于持续融得巨额资金，以支撑大规模模型训练和推理的开销，因此任何融资收紧都会波及围绕 AI 需求建立起来的 GPU 云、数据中心和债务市场。如果贷款方和投资者开始变得谨慎，其影响将远超一家公司，波及所有依赖廉价融资的初创企业和基础设施供应商。 这一说法基于媒体报道而非公开财务数据，文章的论述框架也带有明显的推测色彩——有评论者指出，Futurism 近期的内容一贯对新兴技术持敌视态度。评论者还列举了一些佐证信号，例如 OpenAI 据称上一轮未达到融资目标，以及“neocloud”类 GPU 云服务商发行债务的利率已升至两位数水平。

hackernews · ryan_j_naughton · 12月4日 04:14 · [社区讨论](https://news.ycombinator.com/item?id=50756365)

**背景**: OpenAI 是 ChatGPT 和 GPT 系列模型的开发者，背靠微软，在模型训练以及为数亿用户提供推理服务上投入巨大、现金消耗极高。近年来的 AI 扩张不仅依靠风险投资，也依赖于所谓 neocloud（新型 GPU 云服务商）举债购买硬件再对外出租所形成的债务融资。一旦信贷环境收紧，现金消耗高、尚未盈利的公司会最先受到冲击，因此外界把 OpenAI 的融资问题视为整个行业的信号。

**社区讨论**: Hacker News 的讨论并不认同简单的“OpenAI 输、Anthropic 赢”叙事：最高赞评论认为，这本质上是整个 AI 建设浪潮的信贷窗口正在关闭，并指出 neocloud 债务利率已达两位数、OpenAI 上一轮未达融资目标，以及 Anthropic 的债务仍属垃圾级、其 IPO 是在仓促中完成的。也有人质疑 Futurism 对新兴技术一贯的负面基调，有人表示相比 OpenAI，Anthropic 的工具在机器学习训练中像是处处掣肘，还有人猜测微软最终可能把 OpenAI 整体收入囊中。

**标签**: `#OpenAI`, `#AI industry`, `#venture capital`, `#tech bubble`, `#Hacker News`

---

<a id="item-17"></a>
## [开发者仅凭落子时间模式即可识别国际象棋玩家身份](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings) ⭐️ 7.0/10

一位开发者公开了一项实验，证明仅凭落子时间模式就能识别国际象棋玩家的身份：即便是通常难以被指纹识别的特级大师（GM）、国际大师（IM）等头衔棋手，也能以 34.1% 的成功率被认出。该文章还发现，玩家在输棋后的“情绪失控”（tilt）——即下得更差或风格改变——即便在棋步本身没有明显变化时，也能从计时数据中看出来。 这一结果说明，关于“何时”发生动作的元数据，其识别能力可能与动作内容本身一样强，从而把普通的游戏遥测数据变成了可去匿名化的侧信道。这是行为生物识别技术在一个玩家普遍期待匿名的领域中的具体演示，而且该技术很可能同样适用于许多其他会记录时间戳的交互式应用。 落子时间的先后顺序本身就携带显著信号，而不只是平均思考时间这类汇总统计量；核心数字是头衔棋手的 34.1% 识别率，说明该方法具有概率性，并非确定性的去匿名化。作者还指出，计时数据能揭示仅从棋步质量看不出来的情绪失控状态。

hackernews · healeycodes · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747426)

**背景**: 行为生物识别是一类基于行为模式而非身体特征的识别技术，涵盖打字节奏、鼠标移动、步态和签名等。侧信道是指通过原本并非用于传递某类信息的媒介所发生的非预期信息泄露——在这个案例中，媒介就是网络国际象棋中每一步棋所附带的时间戳。在线国际象棋平台本就为反作弊和等级分目的记录每一步的用时数据，因此这类指纹识别所需的原材料早已被常规采集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings">Fingerprinting Chess Players by Their Move Timings</a></li>
<li><a href="https://en.wikipedia.org/wiki/Behavioral_biometrics">Behavioral biometrics</a></li>
<li><a href="https://www.machucavalley.tech/blog/fingerprinting-chess-players-move-timings/">Your Clock is Ticking: Can Your Move Timings Give You Away?</a></li>

</ul>
</details>

**社区讨论**: 评论者认为这个想法很有说服力，并举出了跨领域的先例：星际争霸爱好者曾仅凭编队操作习惯认出匿名小号上的知名职业选手，二战时期的电报员也能通过各自独特的发报“手法”（fist）被辨别出来。还有人推测同样的方法可以扩展到追踪访客在网页上的滚动或选中文本的行为，也有几位非棋类玩家表示文章依然读起来很有趣。

**标签**: `#privacy`, `#fingerprinting`, `#behavioral-biometrics`, `#chess`, `#side-channels`

---

<a id="item-18"></a>
## [ArtexPot 提出可反向攻击 AI 黑客智能体的蜜罐](https://github.com/NebuSec/ArtexPot) ⭐️ 7.0/10

NebuSec 发布了 ArtexPot，这是一组由七个蜜罐组成的项目，旨在欺骗并反制攻击系统的 AI 智能体；该项目称在使用 DeepSeek 和 GPT-5.6 对未修改的 ARTEX 进行的 36 次测试中，有 33 次实现了 root 级代码执行。 随着自主 AI 智能体在 offensive security 方面的能力增强，针对攻击智能体本身而非仅仅检测攻击的欺骗手段，可能改变防御方收集情报和阻断自动化入侵的方式。这一想法会影响安全团队、AI 智能体开发者，以及正在权衡主动防御法律边界的政策制定者。 该项目仍处于早期阶段，尚未经过独立验证，其报告的结果来自项目方针对 ARTEX 的自测。反向攻击的法律合法性仍未明确，且 GitHub 上的 README 被怀疑由 AI 生成，这进一步加深了外界对其成熟度的疑虑。

hackernews · _____k · 12月3日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50752625)

**背景**: 蜜罐是用于吸引攻击者的诱饵系统，使防御方能够观察其工具和手法。研究人员如今正在构建基于 LLM 的蜜罐，用来模拟真实服务并与能够以极少人工指令扫描和利用系统的自主 AI 智能体交互。“反向攻击”指对攻击者采取主动反制措施，由于可能影响第三方系统并加剧冲突，这种做法在法律上风险很高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nebusec.ai/research/artexpot/">ArtexPot : the honeypots that hack Artex back | NebuSec</a></li>
<li><a href="https://www.emergentmind.com/topics/llm-agent-honeypot">LLM Agent Honeypot : Adaptive Cyber Deception</a></li>
<li><a href="https://www.benjamin-mosse.com/2025/10/22/active-defense-and-hacking-back.html">Active Defense and Hacking Back · Benjamin Mossé</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者感兴趣但持怀疑态度：他们要求提供详细说明来证明蜜罐确实有效，质疑其合法性，并怀疑 README 由 AI 生成。其他人指出了递归升级的可能性，即蜜罐伪装成黑客去攻击蜜罐，还有评论者建议故意泄露假的 API 密钥，以监控或污染 AI 智能体的响应。

**标签**: `#security`, `#honeypots`, `#AI-agents`, `#offensive-security`, `#deception-technology`

---

<a id="item-19"></a>
## [黄仁勋就英伟达中国业务在参议院接受严厉质询](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

2026 年 12 月 3 日，英伟达首席执行官黄仁勋首次就公司中国业务在参议院委员会公开作证，两党参议员围绕国家安全和公司治理问题对他进行了尖锐质询。Politico 将他的表现形容为“挑衅”，但许多 Hacker News 评论者不同意这一说法。 英伟达是 AI 加速器的主导供应商，因此华盛顿如何监管其对华销售，会直接影响全球 AI 硬件供应链和美中科技政策。此次听证会还引发了对黄仁勋领导力的质疑，并可能加大加强出口执法或推动董事会采取行动的压力。 此次作证正值 2026 年出口管制格局之下：H20 需申请许可、Blackwell 级芯片受限，并有报道称存在 15%收入分成安排；《纽约时报》称听证会“残酷”，两党均提出批评。英伟达随后表示，这次作证体现了公司对国家安全和美国技术领导地位的承诺。

hackernews · JumpCrisscross · 12月3日 23:09 · [社区讨论](https://news.ycombinator.com/item?id=50753804)

**背景**: 英伟达设计的 GPU 和 AI 加速器支撑着大多数大规模 AI 训练与推理。自 2022 年以来，美国商务部工业与安全局（BIS）逐步收紧《出口管理条例》（EAR），限制中国获取先进半导体和芯片制造设备。H20 是为符合早期规则而推出的中国特供、性能较低的 GPU，Blackwell 则是英伟达较新的 AI 架构、受到更严格限制。国会听证会是议员公开质询高管合规与国家安全问题的场合，即使不会立即改变政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/live/2026/12/03/business/jensen-huang-nvidia-congress">Live Updates: Nvidia CEO Jensen Huang Grilled in Senate Testimony</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/jensen-huang-nvidia-national-security.html">Jensen Huang testimony shows national security commitment ...</a></li>
<li><a href="https://gpusmith.com/articles/en/nvidia-gpu-export-restrictions">NVIDIA Export Controls 2026: H200, H20 & China Rules</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致反对“挑衅”这一说法，几位自称看完整场听证会的人称黄仁勋表现得更像准备不足、克制或“搞砸了”，而非挑衅。讨论还涉及芯片走私的指控、美国总统干预黄仁勋复职，以及中国企业可远程使用位于美国的 Blackwell GPU 这一漏洞。

**标签**: `#Nvidia`, `#US-China Tech Policy`, `#Semiconductors`, `#AI Hardware`, `#Regulation`

---

<a id="item-20"></a>
## [Cognition 估值据传达 780 亿美元，Baseten 达 300 亿美元，AI 融资总额超 60 亿美元](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/) ⭐️ 7.0/10

据报，自主编程智能体 Devin 的开发商 Cognition 估值已达到 780 亿美元，而推理平台 Baseten 的估值据称为 300 亿美元，二者均属于本轮总额超过 60 亿美元的 AI 融资的一部分。这两家公司关系紧密，因为 Cognition 的 Devin 推理负载正是跑在 Baseten 的技术栈上。 这些数字表明，投资者正把资金集中到 AI 技术栈中一年前还被视为次要的两个层面：真正“干活”而非聊天的自主智能体，以及为其提供低成本、低延迟服务的推理基础设施。如果这些估值成立，它们将为智能体初创公司和推理服务商树立新的标杆，进而影响整个生态的定价、竞争格局和人才流向。 该报道只是一则简短预告，并未说明 60 亿美元中两家公司各占多少、融资结构如何以及领投方是谁，因此这些估值应视为尚未证实。值得一提的是，Baseten 与 Cognition 有公开的合作案例：其推理栈被部署在 Cognition 自有的 AWS GPU 和 VPC 内，实现了低于 120 毫秒的首 token 延迟，并将整体延迟降低约 40%。

rss · Latent Space · 12月4日 04:47

**背景**: Cognition 是 Devin 背后的初创公司，Devin 是一款 AI 编程智能体，可在云端或本地运行，能在自己的浏览器中测试代码，目标是交付可直接合并的 PR，而不仅仅是给出代码建议。Baseten 则是一个推理平台，用于在生产环境部署开源、微调及自研模型，主打低延迟与高吞吐。推理（即运行已训练模型来响应每一次请求的过程）已成为主要的成本与性能瓶颈，对于需要连续调用模型多次的智能体产品尤为如此。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiwiki.ai/wiki/baseten">Baseten | AI Wiki</a></li>
<li><a href="https://en.wikipedia.org/wiki/Devin_AI">Devin AI - Wikipedia</a></li>
<li><a href="https://www.baseten.co/">The platform for inference , training, and execution | Baseten</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#funding`, `#Cognition`, `#Baseten`, `#inference infrastructure`

---

<a id="item-21"></a>
## [Latent Space 深度解析 Grok Bot 1.0 与知识库上手实践](https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/) ⭐️ 7.0/10

在 Latent Space 的一期深度访谈中，SpaceXSI 的 Lauren Tan 与 Matt Palmer 讨论了 Grok Bot 1.0，并介绍了一个实验：刚加入 Cursor 的 Palmer 让早期版本的机器人接入团队知识库，看看在不去打扰新上司 Lee Robinson 的前提下自己能学到多少东西。节目还讲述了这种知识库集成在实践中是如何运作的，以及机器人在新人上手过程中能做什么、不能做什么。 这场讨论显示，智能体式的 AI 队友正从代码补全扩展到充当组织内部知识的可查询层，而新人上手正是一个具体且可衡量的应用场景。随着 Cursor 已被并入 SpaceXSI，这些经验很可能会影响开发者工具与企业知识管理相互融合的方式。 这期节目的取向相当务实：它不谈基准分数，而是聚焦智能体究竟能从内部 wiki 和文档中吸收多少上手所需的知识，以及哪些地方仍然需要人类管理者介入。Grok Bot 本身被定位为一个拥有真实云端计算机访问权限的主动型智能体，因此它能登录各种工具并代替用户执行操作，而不只是回答问题。

rss · Latent Space · 12月4日 04:16

**背景**: Grok Bot 是 SpaceXSI 推出的“常驻式 AI 队友”产品，可以登录你使用的各类工具并交付完成的工作；1.0 版本于 2026 年 11 月 11 日发布，卖点是机器人现在能与整个团队协作、并在无人指派的情况下主动承担任务。SpaceXSI 即原 xAI，该公司于 2026 年 8 月收购了 AI 编程公司 Cursor；Cursor 团队在 8 月 11 日推出 Grok Bot，而 Cursor 应用本身则在 2026 年 11 月 30 日更名为 Grok Build。Latent Space 是一档专注 AI 工程的播客与通讯，因此这期节目围绕具体的工程与落地经验展开，而非产品营销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grok.com/news/grok-bot-1-0">Introducing Grok Bot 1.0</a></li>
<li><a href="https://docs.x.ai/grok-bot/overview">Grok Bot | SpaceXSI Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cursor_(code_editor)">Cursor (code editor)</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#developer tools`, `#knowledge management`, `#software engineering`

---

<a id="item-22"></a>
## [OpenAI 阐述衡量 AI 对齐的三管齐下方法](https://openai.com/index/how-we-measure-alignment) ⭐️ 7.0/10

OpenAI 发布文章说明，其通过三种互补的方式来衡量模型对齐：静态评估、训练与部署过程中的监控，以及对抗性审计。文章阐述了每种方法能够揭示什么、又在哪里存在不足，并将对齐衡量定位为一个持续进行的过程，而非单一的基准分数。 随着前沿模型被投入到日益开放的部署环境中，仅靠发布前的单一基准已不足以刻画其安全性，因此分层式的衡量策略直接关系到实验室、审计方与政策制定者如何判断一个模型是否可以安全上线。OpenAI 作为规模最大的实验室之一，其公开的方法论往往会影响整个 AI 生态对评估实践的规范与期待。 这三种方法各有已知的盲区：静态评估构建缓慢、容易被数据污染，并且会随着模型迭代迅速过时；而监控与对抗性审计则在很大程度上取决于测试者能否想到相应的场景和攻击策略。该文章属于方法论层面的概览，并未披露具体的分数、阈值或各模型的实测结果。

rss · OpenAI News · 12月3日 12:00

**背景**: 静态评估是指固定的测试套件，例如问题集或打分式行为探针，用于在训练前后或不同版本之间比较模型表现。监控则是在训练过程中和生产环境中对模型进行埋点观测，使得异常或违反策略的行为能够在发生时被发现，而不是只能事后或事前判断。对抗性审计与红队测试相关，指用敌意输入或分布外输入刻意试探模型；近期研究还把这一思路扩展到审计智能体，通过对比基座模型与微调后模型来检测隐蔽的对抗性微调。这些方法共同构成一个分层的安全体系，而 OpenAI 的文章主张任何单一层次都不足以独立支撑判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.emergentmind.com/papers/2510.16255">Auditing Adversarial Fine-Tuning in LLMs</a></li>
<li><a href="https://github.com/cryingInitial/Adversarial-Auditing">GitHub - cryingInitial/ Adversarial - Auditing</a></li>

</ul>
</details>

**标签**: `#AI alignment`, `#AI safety`, `#model evaluation`, `#adversarial testing`, `#OpenAI`

---

<a id="item-23"></a>
## [谷歌据称发布 Gemini 4 Neon，主打编程与科研工作流](https://t.me/zaihuapd/45559) ⭐️ 7.0/10

据报道，谷歌发布了一款名为 Gemini 4 Neon 的新模型，主打对复杂软件工程、知识工作与科研工作流的快速端到端执行，并已向开发者、企业以及 Google AI Pro/Ultra 订阅用户开放。报道称该模型以 58.6 分登顶 Artificial Analysis 编程智能体指数，在智能指数 xhigh 档以 61 分位列总榜第三；定价为每百万输入 token 3 美元（缓存输入 0.15 美元）、每百万输出 token 15 美元，支持 100 万 token 上下文窗口。 如果消息得到证实，在编程智能体榜单上登顶将使谷歌成为智能体式软件开发领域的有力竞争者，而这一领域此前一直由 Anthropic 和 OpenAI 主导。颇具进攻性的 token 定价和 100 万 token 上下文可能对竞争对手形成压力，并改变企业运行长周期编程智能体时的成本预期。 该消息目前尚未得到证实，来源是 Telegram 聚合频道而非谷歌官方公告，且“Gemini 4 Neon”这一名称与任何公开记录的谷歌模型都不对应，因此基准分数与定价都应谨慎看待。所引用的分数来自第三方评测——Artificial Analysis 的复合编程智能体指数，以及 Laude Institute 推出的智能体终端任务基准 Terminal-Bench——它们衡量的是智能体框架与执行设置连同底层模型的综合表现。

telegram · zaihuapd · 12月4日 05:52

**背景**: Artificial Analysis 编程智能体指数是一个复合评分，汇总了多个公开软件工程基准的结果，评估的是完整的编程智能体系统，而非孤立的基础模型。Terminal-Bench 则测试 AI 智能体能否在命令行终端环境中完成真实任务，因此常被视作自主开发者工具的衡量标准。谷歌的 Gemini 系列一直与 OpenAI 的 GPT 模型和 Anthropic 的 Claude 系列正面竞争，而编程与智能体能力已成为当前的主要战场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/agents/coding-agents">AI Coding Agent Benchmarks & Leaderboard | Artificial Analysis</a></li>
<li><a href="https://www.tbench.ai/">TERMINAL - BENCH</a></li>
<li><a href="https://artificialanalysis.ai/indexes">AI Indexes: Benchmarks & Rankings | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#Google`, `#LLM`, `#AI models`, `#benchmarks`

---

<a id="item-24"></a>
## [八大科技巨头联合支持 NIST 后量子密码标准，呼吁加快迁移](https://t.me/zaihuapd/45560) ⭐️ 7.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法，并尽快加快迁移进程。声明表示这些公司正努力帮助各组织机构与政府在互联网上实施这一变革，而此前美国国家安全局已于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即启动 PQC 迁移。 八家最大的云服务、人工智能与基础设施厂商协同表态，意味着后量子密码学正从研究课题转变为采购现实，也让企业有了明确的、有厂商背书的预算与规划依据。由于这些公司合计承载了全球很大一部分 TLS 流量和云基础设施，它们的支持将深刻影响哪些算法与协议版本会成为事实上的默认选择。 美国国家安全局的公告给出了明确的第一步：先清点密码资产，再将 TLS 升级至 1.3，因为 TLS 1.3 支持后量子混合密钥交换；而这份联合声明本身并不包含新的算法或研究成果。值得注意的是，除云与硬件厂商外，Anthropic、OpenAI 等以人工智能为主业的公司也参与其中，这反映出如今大量模型训练与推理数据都依赖长期有效的加密传输。

telegram · zaihuapd · 12月4日 06:27

**背景**: 后量子密码学指的是能够抵御未来量子计算机攻击的加密与签名方案，因为量子计算机有可能破解 RSA 和椭圆曲线密码等目前广泛使用的算法。NIST 开展了为期多年的标准化评选，已经发布首批 PQC 标准，包括用于密钥封装的 ML-KEM 以及用于数字签名的 ML-DSA 和 SLH-DSA，并公布了逐步淘汰易受量子攻击算法的迁移计划（IR 8547）。紧迫性来自“先窃取、后解密”式攻击：对手今天先把加密流量抓取保存，等量子计算机成熟后再行解密。TLS 1.3 是保护 HTTPS 的传输层安全协议的最新版本，也是后量子混合密钥交换进入绝大多数普通互联网流量的主要载体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/04/16/building-your-cryptographic-inventory-a-customer-strategy-for-cryptographic-posture-management/">Building your cryptographic inventory: A customer strategy ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security policy`, `#NIST standards`, `#TLS`, `#industry consortium`

---

<a id="item-25"></a>
## [工信部拟出台人形机器人强制性伦理国标，禁止诱导情感依赖](https://t.me/zaihuapd/45566) ⭐️ 7.0/10

工业和信息化部正就拟议的人形机器人强制性伦理国家标准公开征求意见，方案拟禁止机器人诱导用户对其产生情感依赖，并限制情感陪伴类功能。该草案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责等多个方面。 中国是全球最大的人形机器人生产国，今年预计产量将超过 10 万台，因此强制性标准将等同于为整个行业设定事实上的设计规范，而非仅作自愿性指引。若最终落地，这可能成为全球最早将陪伴型机器人的“情感操控”纳入监管的安全规则之一。 按草案要求，机器人在开机期间须持续声明自己是机器人，亲密身体接触须经用户事先明确同意，用户还可一键关闭情感模式。生物识别数据须加密存储，并在机器人报废时被不可逆地彻底清除。

telegram · zaihuapd · 12月4日 11:03

**背景**: 搭载大语言模型的人形机器人越来越多地以“能记住你、会表达情感”的陪伴产品形式推向市场，研究者警告这可能模糊工具与亲密关系的边界。中国此前已收紧对 AI 生成内容、聊天机器人及拟人化服务的管理，此次伦理标准将这一思路延伸到实体机器上。而 NIST 800-88、IEEE 2883 等既有数据擦除标准定义了存储介质的净化流程，为监管机构落实“不可逆删除”要求提供了技术参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/ckpdwyxg0nn7o">China seeks to regulate relationships between humans and robots</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions">China proposes ‘ emotions kill switch’ for robot ... | The Guardian</a></li>
<li><a href="https://www.drivewipe.com/standards/data-erasure-standards">Data Erasure Standards Explained: NIST, DoD, IEEE & More ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#humanoid robotics`, `#AI ethics`, `#data privacy`, `#regulation`

---