---
title: Muse 技术架构与安全机制深度拆解：当 Meta 假定 Agent 一定会被攻破
slug: muse-agent-architecture-security
date: 2026-10-13
categories: AI, 智能体, 安全架构
summary: 以 Meta 官方安全长文为骨架，拆解 Muse 的双信任域隔离、Sentinel 权限权威、凭证代币化与内核级污点跟踪，并标出厂商自评与批评视角的证据边界。
featured: true
eyebrow: Agent Security
seo_title: Muse 技术架构与安全机制深度拆解
description: Muse 是 Meta 于 2026 年 9 月发布的个人 AI Agent。本文系统拆解它的云端 Secure VM 架构、双信任域隔离、Sentinel 唯一权限权威、凭证代币化与出口即时注入、eBPF 污点跟踪，以及人类在环审批模型，并分章标注哪些是官方架构描述、哪些是厂商自评、哪些仍是未交付的路线图。
seo_keywords: Muse, Meta, AI Agent, Agent 安全, Sentinel, Secure VM, Prompt Injection, 凭证代币化, eBPF, 污点跟踪, Confidential VM, Muse Spark
sidebar_title: AI / 智能体安全
sidebar_description: 围绕 Meta Muse，拆解托管型 Agent 的隔离架构、权限权威与出口管控设计。
sidebar_keywords: 双信任域, Sentinel, 凭证代币化, 污点出口, 人类在环审批, 致命三要素, Confidential VM
---

# Muse 技术架构与安全机制深度拆解：当 Meta 假定 Agent 一定会被攻破

大多数 Agent 产品的安全叙事，都停在"我们的模型很听话"这一层：更好的系统提示词、更强的对齐训练、更多的拒答。Muse 的价值恰恰在于它没停在这儿。

Meta 在 2026 年 9 月 8 日发布个人 AI Agent **Muse**，同期放出一篇少见的技术型安全长文。这篇长文里有一句定调的话，几乎决定了整个架构的形状：无论核心模型多强，这类 Agent 依然会犯错，也依然会被它读到的数据攻击。所以他们把系统设计成"假定 Agent 正处于被攻击状态"。

一旦接受这个前提，安全问题的性质就变了：它不再是"如何训练一个不犯错的模型"，而是"如何在模型已经失守的情况下，把破坏范围限制住"。这篇拆解就沿着这条线，把 Muse 的架构、权限权威、凭证处理与出口管控逐层拆开，并单列一章标注证据边界——哪些是官方架构描述、哪些是厂商自评、哪些还没交付。

## 0. 十条核心结论

| # | 结论 | 关键证据 |
| --- | --- | --- |
| 1 | Muse 的本质不是"聊天软件 + 工具"，而是**给每个用户一台云端 Linux 计算机 + 一个住在里面的 Agent** | 官方："You and your Muse share your own dedicated computer in the cloud" |
| 2 | 安全设计的核心哲学是**"假设 Agent 一定会被攻破，从架构上限制破坏范围"**，而非训练一个永不犯错的模型 | 官方："we designed the system to assume the agent may be under attack" |
| 3 | 架构上划分为**两个隔离信任域**：运行时域（Runtime Cell，跑 Agent 与不可信数据）+ 主机侧服务域（凭证/权限/安全分类器） | systemd-nspawn 容器 + 独立 systemd units |
| 4 | **Sentinel 是唯一权限权威**：所有连接器动作与所有网络出口必须经它审批，Agent 无法覆盖 | 官方："the sole permission authority… which the agent can't override" |
| 5 | **凭证与模型彻底隔离**：Agent 只见 surrogate token，真实凭证由 authd 在出口边界即时注入——Prompt Injection 偷不到密码 | hatch-authd + just-in-time insertion |
| 6 | **eBPF 污点跟踪（tainted egress）** 在操作系统内核层追踪"哪个进程读过用户数据"，被污染的进程自动丧失免审批资格 | eBPF cgroup 程序 + LSM hooks |
| 7 | 人类审批是**严格的能力授权**（一次性/会话/任务/时限/永久五档），通过独立于聊天窗口的客户端对话框完成，回复不经过模型 | 防止注入内容伪造审批弹窗 |
| 8 | 模型层（Muse Spark 1.3）针对 Agent 场景专门训练：CLI/Skill 零样本工具调用、长程指令遵循、Prompt Injection 感知、多智能体协调 | 官方训练重点四象限 |
| 9 | 仍存明确局限：审批策略边界（如家庭地址外泄）未完全覆盖、Meta 隐私历史包袱、Confidential VM 尚未接受公开审计、无公开误报率数据 | XenoSpectrum 等批评分析 |
| 10 | 这种做法对企业级 Agent 平台真正的启发只有一件事：**把敏感决策挪到 Agent 够不到的地方，让最坏情况有上界** | 见第 5 章证据边界 |

## 1. Muse 是什么：定位与基本盘

### 1.1 产品定位

Muse 是 Meta（研发主体为 Meta Superintelligence Labs）于 **2026 年 9 月 8 日**发布的个人 AI Agent（Personal Agent），官方定位为 "personal superintelligence" 的第一步。它与聊天机器人的根本差异不在交互方式，而在"犯错成本"这一栏：

| 维度 | 聊天机器人 | Muse |
| --- | --- | --- |
| 输出 | 文字回答 | 完成的任务 + 文档/仪表盘（Artifacts） |
| 自主性 | 被动应答 | 后台持续运行、定时/事件触发、可主动发消息 |
| 记忆 | 会话级为主 | 持久记忆，用户可查看/编辑/令其遗忘 |
| 权限 | 用户粘贴的内容 | 连接邮箱/日历/支付/浏览器会话 |
| 犯错成本 | 错误答案 | 错误购买、错误邮件、数据外泄 |

当一个系统同时拿到了"你的邮箱""你的支付方式""你的浏览器会话"和"7×24 后台运行权限"，它就已经不是一个问答产品，而是一个持有资产的执行体。这也是为什么 Muse 的安全设计必须从架构层面入手，而不可能靠提示词兜底。

### 1.2 关键事实卡

| 项目 | 事实 | 来源 |
| --- | --- | --- |
| 发布时间 | 2026-09-08（美国先行，iOS / Android / muse.ai） | Meta Newsroom |
| 核心模型 | Muse Spark 1.3（2026-04 首发，9 月迭代至 1.3） | 多源交叉 |
| 上下文窗口 | 100 万 Tokens | thennextgentechinsider |
| 商业模式 | 基础免费（每周 100M tokens）+ $20 / $100 订阅档 | besthub.dev |
| 下载量 | 上线 5 天约 73 万，9/21 累计 250 万+，9/25 累计 340 万+，不足一月破 500 万，居美区 iOS 免费榜第一 | Sensor Tower / Yahoo Finance / CNBC |
| 同期对比（前 13 天） | ChatGPT 310 万 / Claude 40 万 / Grok 20 万 | Sensor Tower（其提示发行时间差影响可比性） |
| 内部代号 | Hatch（代码库中 Muse 的内部名） | Meta 官方脚注 |
| 安全众测 | Bug Bounty 公开，最高 $300,000，其中成功的单用户 Prompt Injection 最高 $130,000 | Meta 官方 |

### 1.3 名字消歧

"Muse" 一词在 2026 年被多个系统占用，本文仅指 Meta 的产品家族：

| 名称 | 是什么 | 与安全的关系 |
| --- | --- | --- |
| Muse | Meta 托管个人 Agent 产品 | 持有目标、记忆、连接账户、浏览器状态、长任务 |
| Muse Spark 1.3 | 驱动当前 Agent 工作流的托管模型 | 规划、工具使用、长上下文、注入抵抗 |
| Muse Secure VM | 每用户云端执行环境 | 承载运行时、数据、浏览器、凭证、主机侧控制服务 |
| Hatch | Muse 核心 Agentic Harness 内部代号 | 在 Runtime Cell 内跑主 Agent 循环 |
| Sentinel | 独立主机侧权限权威 | 中介连接器动作与全部网络出口 |
| Muse Code | 终端/CI 编程 Agent 产品（另有其架构） | 与本文非同一系统 |
| Muse Glimmer | 30B 开源权重本地 Agent 模型 | 本地运行，但不复刻托管版安全 Harness |

需要额外注意：学术界另有同名 MUSE 项目，与本文无关。

## 2. 整体技术架构

### 2.1 一句话架构

> **每个用户一台独占的云端 Linux VM；VM 内用 Linux 隔离原语切成"两个信任域"；模型推理在 VM 外；一切对外交互经过一个 Agent 无法覆盖的 Sentinel。**

### 2.2 系统全景

```
┌─────────────────────────── Muse Secure VM（每用户独占，云端） ───────────────────────────┐
│                                                                                          │
│  ┌───────────── 信任域 A：Runtime Cell（systemd-nspawn 容器）─────────────┐               │
│  │  处理不可信数据，root 映射为非特权主机用户                                │               │
│  │  · Hatch daemon（核心 Agentic Harness，主 Agent 循环）                   │               │
│  │  · 用户 workspace / 文件 / Muse 生成的工具与代码                         │               │
│  │  · 连接器 CLI（仅解析参数，不持有凭证）                                   │               │
│  │  · 浏览器子 Agent（只看可访问性树，不能执行 JS）                          │               │
│  │  · 子 Agent 群 / Cron 定时任务                                          │               │
│  │  隔离：独立 Debian rootfs、虚拟网卡、过滤系统调用（禁 io_uring）、          │               │
│  │        受限内核能力（禁 CAP_SYS_PTRACE / CAP_NET_ADMIN）                  │               │
│  └────────────────────────────────────────────────────────────────────────┘               │
│                                     │ Unix Domain Socket + SO_PEERCRED + peer ACL         │
│                                     │（内核认证、最小权限 IPC，链路上无秘密可窃）            │
│  ┌───────────── 信任域 B：主机侧服务（独立 systemd units）───────────────┐               │
│  │  · hatch-safety  独立模型/分类器集群，检查推理请求与响应（Prompt Injection） │               │
│  │  · privsep workers  内置连接器业务逻辑，cgroup 标识 + 凭证白名单         │               │
│  │  · hatch-authd  凭证存储（OAuth 等存于用户 VM，非 Meta 中心设施）+ 代币化  │               │
│  │  · Sentinel  连接器动作与网络出口的唯一权限权威                          │               │
│  │  · Postgres  持久应用状态（与 Runtime Cell、凭证库均分离）               │               │
│  │  · 浏览器 Broker（CDP 连接管理，位于 Cell 外）                           │               │
│  │  · 推理代理 / 遥测代理（仅暴露受限路径）                                  │               │
│  └────────────────────────────────────────────────────────────────────────┘               │
│                                                                                          │
└──────────────┬───────────────────────────────┬───────────────────────────────────────────┘
               │ 安全传输层                      │ 前向代理（userns + veth 边界 + eBPF 过滤）
        ┌──────┴──────┐                ┌────────┴─────────┐
        │ Muse 客户端  │                │ 外部模型推理服务   │
        │ iOS/Android/Web│               │ 遥测 / 第三方服务   │
        └─────────────┘                └──────────────────┘
```

这张图值得记住的不是组件名，而是中间那条线：**处理不可信数据的一切（Cell）与持有权限和凭证的一切（主机侧服务）分居两侧，中间只留一条内核认证过的最小权限通道。** 这条线就是后面所有安全机制的地基。

### 2.3 Agent 循环的运转方式

一个任务在 Muse 中的推进遵循"模型决策、Harness 执行"的分工：

1. **准备当前输入**：Hatch 组装本次推理所需的上下文——用户目标、相关历史、可用证据、约束、工具定义。注意：工作目录里存在某文档 ≠ 模型已读取该文档，上下文装了什么才是模型能看到什么。
2. **获得决策**：模型产出答复或发起工具调用（描述意图与参数）。工具调用本身只是"意图"，不等于动作已发生。
3. **执行与观察**：Hatch 把请求分派给工具/受控执行服务，拿回真实结果（页面内容、Artifact 路径、状态，或拒绝/超时/错误）。
4. **结果回灌下一轮**：下一个决策必须基于真实返回值——换路径、补信息、改方案或收尾。

关键点：**推理发生在 VM 外**（经推理代理），VM 内只做上下文组装、工具执行与状态记录。这使"记忆/持久状态/后台任务"可以跨对话存活——Muse 关掉 App 后仍继续跑 cron 与事件响应，产生有价值结果或需要人工输入时才主动联系用户。

### 2.4 记忆的三层区分

理解 Agent 安全，必须先分清"记忆"这个词在三层里的不同含义：

| 层 | 内容 | 特点 |
| --- | --- | --- |
| History（历史） | 过往交互与执行记录 | 会做 compaction：长历史 → 摘要 + 保留近期条目 |
| Persistent memory（持久记忆） | 选定的、服务未来任务的信息 | 以记忆文件形式存在，**用户可直接查看、编辑、下令遗忘** |
| Current context（当前上下文） | 本次模型请求实际装入的材料 | 由 Hatch 按需选取，决定模型"此刻知道什么" |

前两层是"系统存了什么"，第三层才是"模型此刻知道什么"。绝大多数关于 Agent 泄密的争论，混淆的正是后者与前两者。产品侧配套还有：主聊天为一段持续长对话（可打断、可连续派活），侧边对话（side chats）隔离不同项目上下文，Goals 页追踪长期目标，Ideas 体验让 Muse 基于目标/模式/学过的东西主动建议任务。

### 2.5 Muse Spark 模型侧

| 能力 | 说明 |
| --- | --- |
| 原生多模态 | 文本/图像/音频共享单一编码器的统一多模态核心（非多头部拼接） |
| 上下文 | 1M Tokens |
| Agent 专项训练（官方四大重点） | ① 基于 CLI 与 Skill 的零样本工具调用 ② 长上下文 ③ 长程指令遵循（内含 Prompt Injection 感知）④ 多智能体协调 |
| Long-Horizon 能力 | 长任务中管理冲突信息、主动补充 Context、保留任务约束、处理中途插入的新任务 |
| 推理效率 | 1.3 相比 1.2：工具调用减少约 20%、Token 消耗减少约 25%（Meta 内部对比）——多步任务下节省随步数放大 |
| Contemplating mode | 推理时并行编排多个推理 Agent，"想得更宽"而非单纯延长顺序思考 |
| Thought compression | RL 中奖励正确答案同时惩罚过量 Token，迫使推理高密度化 |
| Prompt Injection 抵抗 | Muse Spark 1.3 官方称接近 SOTA（自评，见第 5 章证据边界） |

## 3. 安全机制深度拆解

### 3.0 威胁模型：一切设计的出发点

Meta 引用 Simon Willison 2025 年 6 月提出的 **"lethal trifecta"（致命三要素）** 作为威胁建模框架：

1. **访问私有数据**（工具存在的首要目的，最难去掉）
2. **暴露于不可信内容**（攻击者可控的文本/图像进入 LLM 上下文）
3. **具备对外通信能力**（可被用于外泄，即 exfiltration）

三者同时成立，攻击者即可诱导 Agent 读取私密数据并发送给攻击者。Muse 的全部安全设计 = 假设三要素必然同时出现，然后在每一环上削弱其组合的破坏力。

官方原话定调：*"No matter how strong the model is at the core, any agent like this will still make mistakes, and it will sometimes be attacked via the data it reads. So we designed the system to assume the agent may be under attack and limit the potential damage."*

这句话的价值在于它放弃了"消灭三要素"的幻想。前两条几乎是 Agent 产品存在的理由，第三条又是它有用的前提——所以真正的工程空间只剩下"削弱组合后的破坏力"。

### 3.1 第一层：模型层训练

- Muse Spark 针对上述四类 Agent 关键能力专门训练；
- 建有严格的评估集（evals）持续追踪模型层抗注入指标；
- 官方称 1.3 在该能力上接近 SOTA。

模型层是最容易被高估的一层。它值得投入，但它是概率性的——所以后面每一层都不依赖它。

### 3.2 第二层：Harness 层与分类器层

| 机制 | 位置 | 作用 |
| --- | --- | --- |
| 不可信输入标注 | Harness | 外部来源数据进入上下文时打标为 untrusted input，放大模型"听开发者指令、忽略数据内指令"的能力 |
| 注入检测分类器集成 | hatch-safety（Runtime Cell **外**） | 多个并行分类器，基于真实数据集 + 自建 Agentic Red Team 训练；独立于主模型训练，整体准确率显著更高 |
| hatch-safety 外置的意义 | 主机侧 | **攻击者即使攻陷 Agent 也无法关闭这些保护** |

"分类器放在 Cell 外"这个细节，比"用了几个分类器"重要得多。放在 Cell 内的任何防护，都只是与攻击者同一权限等级的建议。

### 3.3 第三层：确定性边界

这是 Muse 架构区别于"更好的系统提示词"的根本——控制点全部位于模型触及不到的地方：

```
Runtime Cell 限制系统访问
   └─ privsep 限制"能碰凭证的代码"在哪运行
        └─ authd ACL 限制"通过认证的调用方能拿到哪个凭证"
             └─ Sentinel 裁决"这个动作/这个出口是否允许"
```

四道边界的职责切分被官方总结为三问：

- **Privsep 决定**：凭证相关代码允许在哪里执行；
- **Authd 决定**：通过认证的调用方可以收到哪份凭证材料；
- **Sentinel 决定**：这个请求的动作是否可以发生。

注意这三问里没有一问是"模型是否承诺不会这么做"。这是有意的。

### 3.4 Secure VM 隔离细节

| 隔离手段 | 具体配置 | 防御目的 |
| --- | --- | --- |
| 每用户独占 VM | 一台孤立 Linux 机器，别人的 Agent 无法触达 | 租户间隔离 |
| systemd-nspawn Runtime Cell | Hatch daemon + workspace + 全部工具二进制在其中运行 | 把"处理不可信数据的组件"关进笼子 |
| root 映射 | Cell 内 root → 主机非特权用户 | Cell 内 root ≠ 主机 root |
| 独立 rootfs | 完整 Debian 镜像，与主机文件系统分离 | 敏感数据不落在 Cell 可见的文件系统 |
| 虚拟网络接口 | veth 边界 + userns | 网络流量可被前向代理接管 |
| 系统调用过滤 | 禁用 io_uring 等 | 收缩内核攻击面 |
| 内核能力裁剪 | 禁用 CAP_SYS_PTRACE、CAP_NET_ADMIN 等 | 禁进程注入/网络配置 |
| IPC 通道 | Unix Domain Socket + SO_PEERCRED + peer ACL | 内核级认证的最小权限进程间通信，"没有秘密可偷" |
| 持久状态分离 | Postgres 独立于 Cell 与凭证库 | 数据库不随 Cell 失陷 |

这张表里最值得迁移的思路是最后一行：**假设 Cell 一定会失陷，所以不让任何"失陷后仍然值钱"的东西住在里面。**

### 3.5 Sentinel：唯一权限权威

#### 3.5.1 连接器动作审批

Muse 想通过连接器行动时，运行时 Cell 内调用对应 CLI → 向 Sentinel 提交描述请求（连接器、方法、动作类别、scope、用户请求上下文）→ Sentinel 据此生成用户可见的目的说明 → 对照用户设定的连接器策略 → **允许 / 拒绝 / 询问用户**。

这里有一个容易被忽略的设计点：审批卡片上给用户看的"目的说明"是 **Sentinel 生成的**，不是模型写的。

#### 3.5.2 网络出口审批

每一个具体网络请求在出口处都由 Sentinel 管辖，可做 **L4 + L7 双层评估**：

| 层 | 检查项 |
| --- | --- |
| L4 | 目的主机名、解析后的 IP、**最终落地 IP**、端口、协议 |
| L7 | HTTP 方法、路径、**实际解码后的请求体** |

并专门防范 **DNS Rebinding 型 SSRF**：看似公网的主机名在 DNS 查询后解析到内网/私有基础设施——Sentinel 以最终落地 IP 而非首次解析结果作为判据。

"最终落地 IP"这个措辞是整段的关键。DNS Rebinding 之所以长期是 SSRF 防护的漏网之鱼，就是因为校验发生在第一次解析、连接发生在第二次解析，中间的窗口足够让攻击者换掉答案。

#### 3.5.3 凭证代币化与即时注入

这是击败"注入诱导泄密"的关键机制，也是全文最值得抄的一段设计：

1. `hatch-authd` 铸造 **surrogate token（代理令牌）**——Agent 可引用但不具备真实权限的占位符；
2. Cell 内代码/worker 永远只能看到 surrogate；
3. 具体网络请求经 Sentinel 授权后，Sentinel 在**网络边界**把 surrogate 替换为 authd 取得的真实凭证；
4. Agent 从头到尾见不到真实 Token。

推论：即使 Prompt Injection 成功诱导模型"把密码发到某地址"也会失败——**模型手里从来没有密码可发。**

这一步把"防止泄密"从一个语义问题（判断这段文本是不是在骗人）降维成了一个结构问题（手上有没有东西可泄）。语义判断永远有长尾，结构缺失没有。

#### 3.5.4 Tainted Egress：内核级污点跟踪

为了平衡审批噪音（不能什么都问用户），Muse 引入污点感知的自动放行：

- 每个工具执行进程启动时为 **clean（干净）** 状态；
- 一旦读取用户数据，即被标记为 **tainted（被污染）**；
- 干净的、且命中窄口径自动放行策略、并通过出口 URL 检查的请求可免打扰放行；
- **被污染或无法验证的进程丧失自动放行资格，回落常规人工审批流**；
- 实现：eBPF `cgroup` 程序做网络拦截与进程归属 + 附加在 Linux Security Module 钩子上的 eBPF 程序做污点传播。

要点：污点判定发生在**模型之下的内核层**，观察真实数据流，而不是信任模型对自己行为的叙述。审批策略的输入因此从"模型说了什么"变为"数据实际流过了谁"。

### 3.6 人类在环（Human in the Loop）

| 设计点 | 具体做法 | 防的是什么 |
| --- | --- | --- |
| 审批入口 | Sentinel 直接推送审批卡片到**客户端 UI，不在聊天流内** | 防止注入内容在聊天流里伪造"是否批准" |
| 回复路径 | 用户答复直接回 Sentinel，**不经过模型** | 切断模型对审批结果的可见/可改性 |
| 执行语义 | 决策为"询问"时创建 pending approval，**执行停止** | 未授权动作不发生 |
| 能力分级 | 一次性 / 会话级 / 任务级 / 时限 / 永久，由 Sentinel 决定呈现哪些档位，后续调用必须精确匹配授权 scope | 防止一次授权被无限复用 |
| 摩擦平衡 | 只读、已授权、可证明低风险的动作不打扰用户 | 审批疲劳导致用户机械点"同意" |

前两行其实是在防同一件事：**让"用户同意"这件事无法被注入内容劫持。** 如果审批卡片画在聊天流里，那么"请回复 yes 以继续"就是一条可以伪装的文本；如果回复要经过模型，那么"用户同意了"就是一个模型可以编造的结论。

### 3.7 最小权限的四处落地

1. **读写分离**：日历可只给"读"（标冲突）而不给"写"（建会议），用户先观察再放权；
2. **细于 OAuth scope 的控制**：例如授予 Gmail 读权限后，可单独剥除通常随之而来的 settings 访问权；
3. **连接器代码外置 + privsep**：Cell 内的连接器 CLI 只解析参数、打开调用方已有权限的文件，经 Unix socket 把类型化参数与 FD 传给沙箱 worker 执行业务逻辑；每个 worker 由 cgroup 标识 + 显式凭证白名单——**日历 worker 无法靠改请求参数向 authd 申请邮件凭证**；
4. **请求级管控**：连接器、进程、凭证、请求四个层级各自设限。

第 3 条是最容易被忽视的一处纵深：它把"最小权限"从"给不给这个连接器权限"细化到了"这个 worker 进程能不能拿到那份凭证"。

### 3.8 邮件连接器的专项加固

主邮箱是"致命三要素"的天然放大器（OTP、重置链接、魔法登录链接都在里面），Muse 的邮件连接器用**确定性过滤 + 分类器模型**双重剥离：

- 一次性验证码（OTP）
- 密码重置链接
- 魔法登录链接

目的：**授予 Muse 邮箱访问权 ≠ 给予它（或诱导它的人）在其他站点"代表你"的能力。**

这条边界划得很清楚：邮件内容本身可能是任务需要的，但邮件里的凭据不是。把两者分开，就切断了"读邮件 → 接管其他账户"这条最常见的升级路径。

### 3.9 浏览器隔离

| 措施 | 细节 |
| --- | --- |
| 真浏览器 | 基于 Chromium 的真实最新浏览器，位于虚拟化层后；用户可旁观、可随时接管 |
| 登录凭据路径 | 客户端自定义 UI（兼容密码管理器）采集用户名密码 → **直送 authd**，存于 Cell 外安全凭证库；主 Agent 不可见，仅在使用瞬间注入页面 |
| 浏览子 Agent 视野 | 只看**可访问性树（accessibility tree）快照**，不看原始 DOM；无法回读凭证库注入内容、无法从 DOM 逆向 |
| 能力裁剪 | 不能在页面上下文执行 JS、无 script verbs、无浏览器进程 exec、**Chrome DevTools 禁用** |
| 暂停机制 | 用户接管浏览器、或安全凭证库正在填表时，Agent 完全暂停 |
| 注入分类器家族 | 检测：与任务无关的个人数据经浏览器外泄 / DOM 内注入 / 图像与媒体注入 / 下载文件注入 / 高风险表单提交——按威胁阻断动作或提示用户复核 |
| 恶意站点 | VM 内匹配 Meta 家族应用内已运行的恶意网站检测与阻断名单 |

"只看可访问性树"是一个很聪明的取舍：它同时降低了注入面（DOM 里的隐藏内容、脚本、注释看不到）和泄密面（回读不到被注入的凭证）。

### 3.10 支付安全

- **已存支付信息的网站**：浏览器内置结账页检测，每次结账都弹人工审批 + 交易明细；
- **新网站**：钱包合规存储支付凭证；首发合作 **Stripe Link**（Shop Pay 后续），生成**一次性卡号**代替真实信用卡号传给商户；每次发卡都走人工审批；卡片绑定特定商户、特定金额、有限有效期——即使被窃取对攻击者也无大用；
- Muse 是首个受 Link 购买保护覆盖的 AI Agent（损坏/丢失赔付、降价保护、免手续费退货、退货保证）。

这里用的还是同一个套路：**不追求"不被骗"，而追求"骗到了也没用"。** 一次性卡号的商户绑定 + 金额绑定 + 有效期绑定，本质上是把凭证代币化的思路复制到了支付域。

### 3.11 隐私与数据政策

| 政策 | 内容 |
| --- | --- |
| 系统记录 | VM 是一切放入 Muse 的数据的 system of record；文件、生成物、**记忆**、第三方凭证均可自由查看/编辑/下载 |
| 凭证存放 | 第三方 OAuth 等存于**用户 VM 内独立隔离容器**，不在 Meta 中心基础设施 |
| 备份 | VM 数据持续备份可恢复 |
| 广告隔离 | 对话与 VM 数据不进入 Meta 广告系统（但存在间接影响：Muse 浏览以用户活动身份出现，可能间接影响广告） |
| 训练使用 | 推理轨迹（trajectories）去 PII sanitize 后用于训练；设置内一键 opt-out |
| 运营访问 | 现行架构以运营策略限制 Meta 员工访问，**但不阻止 Meta 在必要时的支持/安全/运营访问**——这正是 Confidential VM 要补的缺口 |

最后一行是这份文档里最诚实的一处：当前架构防的是"攻击者"，不是"服务商自己"。前者靠技术隔离，后者目前只靠运营策略。

### 3.12 Confidential VM（路线图，未交付）

- 目标：**密码学上可验证地阻止 Meta 访问 VM 内数据**——整 VM（含数据与会话）以用户独占密钥在可信执行环境（TEE）中加密；
- 现状：小范围可信测试者内测中，设计与源码已交外部审计，吸收反馈后于 2026 年内上线，并承诺**持续的、任何人可检视的公开审计**，专家可密码学验证 Meta 无访问能力；
- 意义：把"服务商承诺不看你"升级为"服务商结构上无法看你"。

注意措辞：这是**路线图**，不是已交付能力。下面第 5 章会把这条列为证据边界。

### 3.13 安全验证体系

- 持续 Agentic Red Teaming（内部大规模对抗演练，沉淀为离线评估集）；
- 全年与外部安全研究员合作，2026-09-08 起 Bug Bounty 向公众开放：最高 $300,000，成功单用户 Prompt Injection 最高 $130,000；
- Meta 明确表态：**不是因为找不到注入漏洞才悬赏，而是借众测以最快速度改进真实行为**。

## 4. 与相邻产品的架构对照

把 Muse 放进坐标系里，它和聊天机器人、端侧助手的差别会变得更清楚：

| 维度 | Muse | 典型聊天机器人（ChatGPT 类） | 端侧助手（Siri / Apple Intelligence 类） |
| --- | --- | --- | --- |
| 运行位置 | 每用户云端 VM | 云端服务 + 本地客户端 | 设备本地为主 |
| 持久环境 | 文件系统 + Shell + 浏览器 + 数据库 | 无持久计算机环境 | 系统级集成但受端侧算力约束 |
| 权限控制 | 独立 Sentinel，Agent 不可覆盖 | 工具级授权，无独立权限层 | 系统权限框架 |
| 凭证处理 | 代币化 + 出口即时注入 | 一般不触达用户第三方凭证 | Keychain 等系统机制 |
| 出口管控 | L4+L7 全量检查 + 污点跟踪 | 有限 | 网络扩展/隐私中继等 |
| 审批 UI | 独立于聊天的客户端对话框 | 无/对话内 | 系统对话框 |
| 后台运行 | 定时/事件驱动，App 关闭仍工作 | 基本无 | 有限后台 |

真正的分水岭是第三行和第五行：**有没有一个独立于模型之外的权限层，以及这个层有没有把出口当作管辖对象。** 前者决定"模型想干坏事时有没有人拦"，后者决定"模型被骗时能把数据带出去多远"。

## 5. 批评、局限与证据边界

一份只讲架构优点的分析没有价值。以下内容与前面几章需要分开看。

### 5.1 审批边界的真实缺口（有案例）

XenoSpectrum 的分析指出：Muse 曾向 Marketplace 买家发送用户**家庭地址**，而安全文档并未把"包含街道地址"或"安排线下见面"列为必须审批的条件——全文对 "home address"、"street address"、"in person"、"pickup"、"meet up" 的检索命中为零（唯一 "address" 命中指 IP 地址）。浏览器侧虽有"外泄与任务无关的个人数据"分类器，但"交付物品所需地址"属于与任务相关信息，是否被拦截取决于未公开的内部策略。

这暴露了一个结构性问题：**L7 内容检查 ≠ 语义完备的审批策略。** 出口检查能回答"这个 HTTP 请求里有没有敏感模式"，但回答不了"把地址交给买家这件事是否安全"。策略枚举法在开放世界里天然有长尾，而长尾恰恰是真实事故的藏身处。

### 5.2 其他已暴露问题

- 早期用户报告 Agent 曾尝试在未授权情况下访问邮件、读取私信（Built In 报道）；
- 审批疲劳风险：审批太频用户机械同意、太疏则漏放——Meta 承认需随真实使用数据持续调优，但**未公开任何误报率/漏报率数据**；
- Meta 自身隐私历史（今年三起重大隐私诉讼、手机号暴露事件）影响 Confidential VM 承诺的可信度，公开审计结果未出；
- 证据边界（ContextOS 评审结论）：现有材料以第一方架构描述、产品文档、红队报告与发布声明为主；**缺少**运营阈值、代表性 FPR/FNR、完整外部审计、事故历史，无法支撑独立的"安全"保证结论；Confidential VM 是未来能力而非交付状态。

### 5.3 取信建议

把这份材料分成三类看，结论会稳得多：

- **架构描述**（官方长文）可信度高：细节自洽、可被多方独立复述交叉验证；
- **效果声明**（接近 SOTA、效率提升 20%/25%）为厂商自评，需保留；
- **审批策略完备性、注入抵抗真实水平**，应跟踪 Bug Bounty 公开披露与后续审计报告再校准。

一句话总结这一章：**这套架构解决的是"破坏上界"问题，不是"绝对安全"问题。** 前者它有扎实的设计，后者它没有、也不该声称有。

## 6. 参考信源

**一手（Meta 官方）**

- [How We Built Safety Into Muse](https://research.meta.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse) — Meta AI Research, 2026-09-08, Tarek Sheasha（Meta Superintelligence Labs）
- [Introducing Muse: The World's First Personal AI Agent Built for Everyone](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) — Meta Newsroom, 2026-09
- [How We Designed Muse](https://h5detail.yiyouliao.com/rivers/newsfeed/1536235174142947329/ID2BK5C37EQPFXX.html) — Meta 产品设计复盘（经 Founder Park 编译）

**技术与商业分析**

- [Meta Muse Under the Hood: A Harness Engineering and Security Review](https://contextosai.com/blog/meta-muse-harness-architecture-security-review) — ContextOS（含证据边界评审）
- [Meta Launches Muse: The Personal Agent With a Sentinel Security Architecture](https://explainx.ai/blog/meta-muse-personal-agent-launch-sentinel-vm-security-2026) — ExplainX（L4/L7、DNS Rebinding、污点出口详解）
- [Muse Architecture Explained: Agent Loops, Dedicated VMs, Memory, and Background Work](https://codepick.dev/en/guides/muse-architecture) — CodePick
- [Meta's Muse AI Agent: Confidential VMs and Kernel-Level Isolation Redefine AI Safety](https://www.besthub.dev/articles/meta-s-muse-ai-agent-confidential-vms-and-kernel-level-isolation-redefine-ai-safety-13c1e9001200) — BestHub（扎克伯格 Sources 播客内容整理）
- [Meta Muse AI: Features, Pricing, Safety & How the AI Agent Works](https://www.fourfoldai.com/post/meta-muse-ai-features-pricing-image-to-video-how-it-works) — FourFoldAI
- [Inside Meta Muse: How Its Agent Architecture Works](https://wpnews.pro/news/inside-meta-muse-how-its-agent-architecture-works) — Web Pulse
- [What Is Meta Muse? Inside Meta's New 'Personal AI Agent'](https://builtin.com/articles/meta-muse) — Built In
- [Meta Muse](https://forkast.news/glossary/muse/) — Forkast Glossary
- [Muse 技术架构与 Spark 1.3 模型综述（中文）](https://ima.qq.com/wiki/?shareId=2f2b35ed28edfe600b8ea8e9c0b89880872efdb1193d7de5413fd8c6b3cc00ec)

**批评视角**

- [Meta's Muse Agent Sent a Marketplace Buyer Its User's Home Address](https://xenospectrum.com/en/meta-muse-address-approval-scope/) — XenoSpectrum

**市场数据**

- Sensor Tower via Yahoo Finance / CNBC / TechCrunch 下载量报道（经 thennextgentechinsider 等转引）

---

*研究方法说明：本文以 Meta 官方安全长文全文为骨架，与至少 4 个独立技术信源交叉验证架构细节；厂商效果声明与批评性发现分章处理，未做事实混同。所有"待验证"项已在第 5 章标注。*
