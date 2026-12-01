---
title: 超级智能体（Super Agent）调研：七家公司对“模型外壳”的路线分歧与 2027 年可能路径
slug: super-agent-research-2026
date: 2026-12-01
categories: AI, 智能体, 行业调研
summary: 以 DeepSeek Harness、Anthropic、OpenAI、Google、阿里巴巴、腾讯、字节跳动为样本，拆解“Model + Harness = Agent”这一公式背后的技术分歧：谁运行 agent loop、谁承担上下文与状态、谁拥有执行环境，以及超级智能体可能的四条演进路径。
featured: true
eyebrow: Super Agent Research
seo_title: 超级智能体调研：七家公司的 Harness 路线对比
description: 对比 DeepSeek Harness、Anthropic、OpenAI、Google、阿里巴巴、腾讯与字节跳动在超级智能体（Super Agent）上的观点与技术路线，并给出 2027 年的可能演进路径。
seo_keywords: Super Agent, 超级智能体, Agent Harness, DeepSeek Harness, Claude Agent SDK, OpenAI Agents API, Gemini Enterprise Agent Platform, AgentScope, WorkBuddy, 字节跳动
sidebar_title: AI / 智能体 / 行业调研
sidebar_description: 聚焦 agent harness、长程任务、托管运行时与智能体治理的路线对比。
sidebar_keywords: Harness Engineering, agent loop, 上下文管理, 沙箱, 托管运行时, 智能体治理, Model + Harness = Agent
---

# 超级智能体（Super Agent）调研：七家公司对“模型外壳”的路线分歧与 2027 年可能路径

过去两年，关于智能体的讨论基本围绕“模型够不够聪明”。但从 2025 年底开始，一个更精确的共识浮现出来：决定一个智能体能否连续工作数小时、跨越几十次上下文窗口、在真实环境里交付结果的，不是模型参数，而是围绕模型那一整层**执行系统**。

DeepSeek 在招聘信息里给出过一个极简公式，后来被官方反复引用：

> Model + Harness = Agent

这个公式值得当作本次调研的分析框架。所谓“超级智能体”，在当前工程语境里并不是某种神秘的新物种，而是**在同一次会话里能自主完成长程、多步、带工具与验证闭环的任务，并且这套能力可被稳定复现的系统**。它的上限由模型决定，但它的下限完全由 harness 决定。

下面按公司拆解：每家的核心观点、技术实现路线、以及它们各自押注的那一层系统边界。

## 先统一定义：Harness 到底包含什么

各家对 harness 的边界划分略有不同，但要素高度重合。可以归纳为七层，后文的对比都基于这个骨架：

| 层 | 解决的问题 | 典型实现 |
| --- | --- | --- |
| 循环层 | 谁决定“调用模型、执行工具、再调用模型” | agent loop、runner、runtime |
| 上下文层 | 长任务里历史如何压缩、重置、交接 | compaction、context reset、结构化交接文件 |
| 状态层 | 会话、任务、目标如何持久与恢复 | 只追加会话日志、session store、checkpoint |
| 执行层 | 代码在哪跑、权限给到多大 | 沙箱、审批、权限预设、VPC 内执行器 |
| 编排层 | 多个 agent 如何分工与协作 | 子智能体、工作流脚本、planner/evaluator |
| 能力层 | 可复用的知识与流程资产 | skills、插件、MCP、工具注册表 |
| 治理层 | 成本、审计、质量如何被度量 | 可观测中心、评估集、agent identity |

多数公司的分歧不在“要不要这七层”，而在于**这七层由谁拥有、以什么形态交付**：开源框架、SDK、托管 API，还是一个企业平台。

## DeepSeek Harness：把 harness 做成“一切皆插件”的运行时

**核心观点。** DeepSeek 在 2026 年 8 月 13 日以 MIT 协议开源 DeepSeek Harness（DSH）v0.1 开发者预览版，官方表述是把基座模型当作“大脑”，把 Harness 当作“执行神经系统”，负责调度工具、管理任务状态、执行闭环。团队从一开始确立的核心理念是“一切皆插件”：模型、工具、技能、会话、沙箱、存储、循环、调度、UI 全部由插件组合而成，开发者无需修改 harness 源码即可替换任一能力。国庆期间的新版本进一步引入实验性的 Claude Code Mods 兼容层，负责人崔添翼的解释是借此验证第三方扩展能力是否属于 DSH 架构能力的子集——这是一个很清醒的定位：**框架层要做能力的超集，而不是功能的追随者**。

**技术实现路线。** 本次调研直接读取了本机安装的 DSH v0.2.2-rc.5 的包源码说明，几个关键设计值得单独拎出来：

- **事件溯源的会话日志（append-only）。** 会话本身就是日志，模型看到的一切（系统提示词、工具 schema 变更、压缩、取消）都是可回放的事件。恢复、fork、中断修复、KV Cache 前缀复用都建立在这条日志上。
- **循环与执行解耦。** `dsh-agent-loop` 只做“收件箱—轮次—步骤”状态机，实际工具分发交给独立执行器；被取消的流会保留已经流式交付给用户的文本，未分发的工具调用会收到合成错误结果，保证下一次请求的工具历史配对完整。这类细节决定了长任务能不能“崩了再爬起来”。
- **三种子智能体形态并存。** `spawn`（全新子智能体）、`fork`（以父级日志前缀为种子的子智能体）、`workflow`（由模型编写 JavaScript 脚本扇出多个子智能体，返回结构化 JSON）。另有 `ralph` 工具，用一串全新子智能体对不可变目标迭代，每个 Round 只接收上一份有界报告与共享工作区状态。
- **持续目标（goal）。** 目标状态是事件溯源的，可在同一会话跨轮次延续；自主判断“阻塞”要求同一条件连续达到阈值（默认三轮），避免模型过早宣布放弃。
- **分级沙箱与审批是两套独立旋钮。** 沙箱提供 read-only、workspace-write、danger-full-access 三档，无法强制执行时以 `SANDBOX_UNAVAILABLE` 失败而不是放行；审批服务则对敏感操作要求一次性决策，应答者缺失时按拒绝处理。产品层再把两者打包成“权限预设”。
- **工作区即事实源。** 环境里明确提示“需要隔离整个环境时，请使用容器、microVM 或远程执行器”，即 DSH 只负责同世界内的进程约束，不假装自己是虚拟机。

**判断。** DSH 押注的是“**可组合性**”而非“开箱即用的产品力”。它最像的类比不是某个 Agent 产品，而是 agent 时代的编辑器内核：一切能力都可插拔，因此可以长成 IDE、Web、桌面、headless 任意形态。代价是对使用者的工程能力要求较高，且生态需要时间沉淀。

## Anthropic：harness design 本身是研究对象

**核心观点。** Anthropic 是唯一把 harness 当作**独立研究对象**系统性输出的公司。2025 年 11 月的《Effective harnesses for long-running agents》指出：即便前沿编码模型在具备 compaction 的 Agent SDK 上循环运行，只要提示词过于笼统，仍然构建不出生产级应用。2026 年 3 月的《Harness design for long-running apps》进一步给出方法论层面的结论：**每个 harness 组件都编码了“模型做不到这件事”的假设，模型升级后必须重新压力测试哪些组件还在承重**。

**技术实现路线。** 分两个阶段演进：

- 第一阶段（initializer + coding agent）：首轮会话由初始化 agent 建立环境——`init.sh`、进度文件、初始 git 提交，以及一份 200 多条、初始全部标记为 failing 的功能清单（刻意用 JSON 而非 Markdown，模型更不容易随意改写）。后续每个 coding agent 只推进一个功能，结束时提交并写进度摘要。这一套直接针对四类失败模式：一次性梭哈、环境脏乱、过早宣布完成、不知道如何运行。
- 第二阶段（planner + generator + evaluator）：受 GAN 启发，把“做事”和“评判”拆开，解决自评偏高问题。设计质量被拆成设计质量、原创性、工艺、功能性四个可打分维度，并明确惩罚“紫色渐变配白卡片”这类 AI 套路；evaluator 用 Playwright MCP **真实操作**页面而非看截图。同一句提示词下，单 agent 20 分钟花 9 美元产出的应用核心玩法是坏的，完整 harness 花 6 小时 200 美元却拿到了 16 个功能且能玩。
- 特别值得注意的是**回退机制**：随着 Opus 4.6 能力提升，作者删掉了 sprint 分解、上下文重置，evaluator 也退化为“任务超出模型单干能力边界时才值得付的钱”。这就是 harness 的工程纪律——不是越复杂越好，而是持续删掉过时的承重墙。

**基础设施。** 产品侧 Claude Agent SDK 把 harness 作为库交付，Claude Managed Agents 则把同一套 loop、工具执行、子智能体、上下文管理托管化，定位在“可预测、复杂度中等的 agentic 负载不必自己维护外壳”。

**判断。** Anthropic 的贡献是把“harness”从工程直觉变成了可复用的评价体系与设计原则，尤其是“生成—评估分离”和“组件假设失效审计”两点，已被整个行业吸收。

## OpenAI：把 Codex 的 harness 变成托管服务

**核心观点。** OpenAI 的路线最直白：**harness 是产品，托管即可收费**。2026 年 9 月 10 日，Agents API 进入公开测试，官方表述就是“由 OpenAI 全托管运行 Codex harness 的云端 agent”——编排、长会话、上下文管理都交给平台。

**技术实现路线。**

- 概念模型由 Agent / Environment / Session / Events 四类对象构成：应用创建会话、下发任务，平台维持长程执行。
- 托管 harness 的职责清单相当具体：在沙箱内执行命令与代码、套用 skills、通过工具或 MCP 取外部数据、中途转向（steering）、接近上限时压缩历史、把任务分给子智能体、从断点恢复。
- **harness 与执行环境刻意解耦**：可以用 OpenAI 托管沙箱，也可以自建沙箱（通过 codex exec-server 跑在本地或云厂商环境），或完全不用沙箱。这一点对企业落地很关键，它避开了“数据必须进 OpenAI 环境”的硬约束质疑。
- 模型侧同步做了原生适配：GPT-5.1-Codex-Max 被描述为“首个原生为跨多个上下文窗口训练、通过 compaction 在单任务中连贯处理数百万 token 的模型”。

**判断。** OpenAI 押注的是“**托管 harness 成为新型基础 API**”，与 Responses API、Agents SDK 形成三层栈：模型调用（你的代码跑循环）、SDK（循环在你进程内）、Agents API（循环在 OpenAI 侧）。代价是会话状态与执行编排的锁定风险——社区讨论的核心质疑正在这里。值得注意的是 AgentKit 中的 Agent Builder 计划于 2026 年 11 月 30 日停用，说明可视化编排层的形态仍在快速试错。

## Google：把 harness 写进平台，把“定义权”交给标准

**核心观点。** Google 的态度最有意思。其 Cloud 工程师 Ryan Lopopolo 被认为是“agent harness”一词的提出者，Google 给出的定义极其干脆：**Harness 是包住 LLM、但不属于模型本身的一切**。在这个定义之上，Google 的落点是平台化与标准化并行。

**技术实现路线。**

- **Gemini Enterprise Agent Platform**（Next '26 发布，Vertex AI 的进化形态）把一整条 harness 链路做成了可托管组件：ADK（图结构的多智能体框架）、Agent Studio（低代码，可导出为 ADK 全代码）、Agent Runtime（亚秒级冷启动）、Agent Sandbox（硬件隔离，用于执行生成代码与浏览器自动化）、Long-running Agents（沙箱内的长程多步流程）。
- 治理层是 Google 真正的差异点：Agent Identity（为每个 agent 签发唯一加密身份并留审计轨迹）、Agent Gateway（统一管理 agent 舰队，集成 Model Armor 防提示注入）、Agent Registry、Agent Anomaly Detection。换句话说，Google 卖的不是一个更强的 agent，而是**一群 agent 的可管治基础设施**。
- 质量闭环也做成了产品：Agent Simulation & Evaluation 对线上流量持续打分，Agent Optimizer 自动聚类失败案例并反向优化指令。
- 协议与标准层面推进 A2A（跨 agent 互通）与 MCP，并在 Workspace 一侧做 Workspace MCP Server 与 Workspace Skills；Antigravity 作为“agent-first”的开发者入口，2026 年 8 月起纳入 Gemini Enterprise 订阅，已出现 AirAsia 生产 QA 代码超过 50% 由 agent 生成的案例。

**判断。** Google 的路线是“**平台拥有 harness，标准拥有互操作**”。它比 OpenAI 更愿意把单个组件（runtime、sandbox、evaluator）切成可售卖的服务，也更早把“企业级 agent 治理”当作独立赛道。这也解释了为什么 Google 会把 Antigravity 打包进企业订阅——它要的是组织的 agent 密度，而不是单个开发者的好感度。

## 阿里巴巴：用 AgentScope 的 Harness 层做“托管智能体”底座

**核心观点。** 阿里云在开源框架上给出的答案非常清晰：AgentScope 2.0 在 ReActAgent 推理内核之上**内置了一整层 Harness**。官方表述是“把长期运行一个 agent 必备的能力统一作为 Harness 套件内置支持”：上下文管理与压缩、agent 编排、Skill 运行、沙箱内隔离的工具执行、推理规划与任务状态跟踪、IM 消息对接、工具权限管控。

**技术实现路线。**

- API 层对开发者只暴露 `HarnessAgent`：底层仍是 ReAct，但可以声明 Workspace、压缩策略、沙箱隔离配置，运行时再传用户与多租户隔离信息。
- **Workspace 被定义为“智能体进化的事实源”**，配合抽象文件系统与可插拔沙箱，使会话恢复、工具结果落盘、跨请求上下文延续不必由业务方从零实现。
- 更值得注意的是把系统刻意拆成 **Brain（推理编排）与 Hands（工具执行）**：Brain 负责下一轮推理、状态恢复、上下文管理；Hands 负责接触文件、网络与业务系统，既可以跑在平台云沙箱，也可以跑在客户 VPC 内的自托管 Worker。只要工具调用被表示为稳定的 schema、tool_use_id 与结果事件，Hands 就能迁移而不改变 Brain 中的推理循环。这是国内厂商里对“托管 agent 数据面契约”表述最工程化的一份设计。
- 模型侧同样在做端到端 agent 训练：通义 DeepResearch（30B 总参、每 token 激活约 3B）在 ReAct 模式之外提供“深度模式”，用 IterResearch 反复“综合—重构”取代无限膨胀的上下文，模型、框架、方案全开源。
- 产品侧，阿里云百炼在 2026 年 7 月发布企业级 Agent 全栈平台：Flow Agent（可视化编排）、Managed Agent（长程任务自主规划）、Agentic RAG、长期记忆。

**判断。** 阿里走的是“**开源框架 + 商业托管**”的双轨：AgentScope 负责定义契约与生态，百炼负责交付与变现。Brain/Hands 拆解意味着它已把 agent 当作分布式系统而非单进程程序来设计，这是长程任务进入生产环境的必经门槛。

## 腾讯：从“智能体平台”转向“数字员工与常驻执行”

**核心观点。** 腾讯的表述最接近“超级个体到超级组织”。2026 年 10 月底的腾讯全球数字生态大会上，腾讯云 CTO 王慧星用四道关概括企业落地 agent 的真实门槛：**跑得通、可托付、可衡量、好落地**；而 WorkBuddy 企业产品负责人给出的对比更刺眼——80% 的员工认为 AI 提升了个人效率，但只有 6% 的组织获得了显著业务回报。也就是说，腾讯把这个问题的性质定义为**组织级工程**，而不是模型能力问题。

**技术实现路线。**

- **WorkBuddy / Buddy One**：以 WorkBuddy 为工作台，打通腾讯文档、ima、腾讯设计、腾讯网盘，用统一账号、统一积分池、统一数据池让模型按任务调用工具；网盘被定位为“Agent 时代的记忆空间”。
- **开放与不绑定**：开放平台向内融合企业微信与腾讯办公生态，向外通过 MCP 接入 ERP、CRM，并支持企业自部署模型，明确“数据、上下文、记忆留在企业自己手里”。
- **受控执行**：用沙箱限定 agent 的文件、命令与网络行为，敏感资料可设为只读且误改可回滚；VPC 版首批通过中国信通院“政务领域智能体安全要求测评”；可观测中心（2026 年 10 月上线）解决“Token 到底花在哪”的问题。
- **框架与平台双层**：优图实验室开源 Youtu-Agent（思考模块 / 行动模块分层，全链路日志追踪，企业级单点登录），配合 ADP 4.0 覆盖智能体构建、评测、分发、治理全生命周期，并且平台 Skill 可一键同步到 WorkBuddy；内部“磐石小O”把 ERP 的 9 个业务、300 多个接口接入 WorkBuddy，每次调用继承员工身份与权限并保留审计。这是 harness 里“权限继承”这一层非常少见的公开实践。
- 数据上，WorkBuddy 自 3 月上线以来迭代 100 多个版本、完成 90 亿次任务请求，覆盖中国 500 强的 50%。

**判断。** 腾讯把超级智能体理解为“**数字员工**”：关键指标不是单任务得分，而是能否常驻、能否被授权、能否被度量。它同时也是国内厂商中把“权限继承 + 只读保护 + 可回滚 + 审计”讲得最具体的，这一层恰恰是多数开源 harness 的空白。

## 字节跳动：把 agent 能力收拢到豆包主干

**核心观点。** 字节的路线在 2026 年下半年发生了一次明确的收敛。2026 年 8 月，扣子（Coze）与 TRAE 团队被整体并入豆包体系，TRAE IDE 与 CLI 转为豆包品牌下的编程产品线；紧接着发布“豆包工作”，官方定位是面向生产力场景的全新 agent 产品与品牌。同期火山引擎以“1+N+X”推进企业智能体落地，其中的“1”是 AgentSphere 数字员工派遣站，把数字员工纳入统一体系经营与度量。

**技术实现路线。**

- **编码侧**：Trae Agent 以 MIT 开源，定位是“透明、模块化、可被研究者改造”的 CLI agent，并公开技术报告（arXiv 2507.23370），其论文侧重点在轨迹压缩降低 agent 成本、图引导的因果推理定位问题等工程问题——是典型的“用可复现架构换社区验证”的路线。
- **平台侧**：Coze Studio / Coze Loop 以 Apache 2.0 开源，底层抽象层基于自研 Eino 框架，可切换豆包、Qwen、DeepSeek、OpenAI、Claude、Gemini，走的是“编排层不绑定模型”的路线。
- **协同侧**：豆包工作与飞书深度打通——飞书 Aily 更名为豆包工作伙伴，豆包工作可继承飞书内的聊天记录、文档、会议纪要、日程等上下文，产出沉淀回飞书形成可复用知识库。这与腾讯的 Buddy One 是同构的思路：**agent 的胜负手在于它能继承多少组织上下文**。

**判断。** 字节押注“**主干品牌 + 协同底座**”。优势是豆包国民级认知与飞书的企业上下文，风险是此前多线并行（扣子、TRAE、Aily、HiAgent）导致的发布节奏偏慢与整合成本。技术层面它同时持有开源（Trae Agent、Coze Studio）与闭源协作产品，属于“双轨但不强行统一”的状态。

## 七家横向对比：分歧其实只在三个问题上

| 公司 | 押注的层 | 交付形态 | 循环运行在 | 上下文长程策略 | 显著特色 |
| --- | --- | --- | --- | --- | --- |
| DeepSeek | 运行时/框架 | 开源框架（MIT），一切皆插件 | 本地或自托管 | 事件溯源日志、compaction、goal 跨轮次 | 可组合性最强，四种运行模式 |
| Anthropic | 方法论 + SDK | SDK 库 + 托管服务 | 应用内或托管 | context reset 与结构化交接、generator/evaluator 分离 | harness 组件持续“减重”的方法论 |
| OpenAI | 托管 API | Agents API（Codex harness 服务端化） | OpenAI 侧 | 模型原生 compaction、子智能体、断点恢复 | harness 与执行环境解耦 |
| Google | 平台 + 标准 | Agent Platform 组件化服务 | 托管 Agent Runtime | 长程 agent、沙箱执行、评估闭环 | agent 舰队治理（Identity/Gateway/Anomaly） |
| 阿里 | 开源框架 + 托管 | AgentScope 2.0 + 百炼 Managed Agent | 自托管或云沙箱 | Workspace 为事实源、Brain/Hands 拆分 | 数据面契约与多租户隔离 |
| 腾讯 | 企业平台 + 产品 | ADP + WorkBuddy + Youtu-Agent | 企业 VPC/私有化 | 网盘作记忆空间、只读保护与回滚 | 权限继承与审计、可观测中心 |
| 字节 | 产品 + 开源双轨 | 豆包工作/Coze Studio/Trae Agent | 云端与本地 | 协同上下文继承、轨迹压缩降本 | 飞书上下文底座、开源可控 |

分歧可以归结为三个问题：

1. **谁拥有 agent loop**：自己写（DSH、AgentScope）还是托管出去（OpenAI Agents API、Claude Managed Agents、Google Agent Runtime）？这本质上是“控制权 vs 运维成本”的交换。
2. **状态在哪里**：会话日志在本地还是平台？企业 VPC 内还能不能保持同样的长程能力？阿里与腾讯给出的答案是“Brain 在上，Hands 可在客户侧”，Google 与 OpenAI 的默认答案是“整体托管但允许自定义执行环境”。
3. **质量由谁裁判**：Anthropic 主张独立的 evaluator；Google 把评估与优化做成了 SaaS；DSH 则把状态判定写进 agent 自身的 goal 机制（阻塞需连续三轮成立）。这是“外部裁判 vs 内部状态机”的路线差异。

## 2027 年前的六条可能路径

结合各家节奏，可以对“超级智能体”的下一步给出六个可检验的判断。

**路径一：harness 的减法会比加法更频繁。** Anthropic 已经用 Opus 4.6 演示了一遍——sprint 分解、上下文重置、常驻 evaluator 都随着模型变强而被移除或降级为可选。未来 12 个月，“这个组件还在承重吗”会成为 harness 维护的常规动作，谁家的组件边界清晰到可以单独摘除，谁就更抗模型迭代。

**路径二：长程任务的瓶颈从“上下文”转向“验证”。** 上下文压缩基本已被各家解决（模型原生 compaction、重置与交接、Workspace 事实源）。真正的短板是 Anthropic 所说的“Claude 默认是个糟糕的 QA agent”：它发现问题又会说服自己放过。可预期的演进是：验证（浏览器操作、测试执行、契约检查）从“提示词技巧”变成平台内置的一等能力，Google 的 Agent Simulation & Evaluation 与 Anthropic 的 sprint contract 是同一个方向的早期形态。

**路径三：托管 harness 与自建 harness 会形成“控制面/数据面”分层。** OpenAI 的 hosts-harness/sandbox-optional 设计、Google 的 Agent Runtime + Agent Sandbox、阿里的 Brain/Hands 拆分，都指向同一个协议层：工具调用以稳定 schema 与 tool_use_id 表达，于是推理循环可以留在平台、执行可以留在客户 VPC，或反之。谁先把这套契约标准化，谁就掌握了企业市场的入口。

**路径四：超级智能体的组织形态将是“小团队 + 大量常驻子智能体”。** DSH 的 spawn/fork/workflow/ralph 四种委派形态、Anthropic 的三 agent 流水线、OpenAI 的子智能体分派，都在说明一件事：未来不是“一个超级 agent 干所有事”，而是“一个编排者 + 一批被严格约束的专家”。这也意味着**编排层的可观测性**（工作流阶段、成员生命周期、成本归因）将取代单次回答质量成为核心指标。

**路径五：治理会成为智能体平台的主战场，而非附属功能。** Google 的 Agent Identity/Gateway/Anomaly，腾讯的信通院测评、只读保护、权限继承与审计，乃至 DSH 把沙箱与审批拆成两个独立旋钮，说明“敢不敢放权”是规模化落地的第一约束。国内市场的合规压力会进一步把治理前置到平台层。

**路径六：生态入口之争会从 IDE 蔓延到办公与操作系统。** Google 打包 Antigravity 进企业订阅，字节把 agent 收敛到豆包与飞书，腾讯做 Buddy One 与网盘记忆空间，阿里用百炼承接企业。**谁掌握日常上下文，谁就拥有超级智能体的默认入口**——这一点上，模型能力反而不是决定性的。

## 对构建者的实用结论

- 如果你在评估技术栈：先在 OpenAI 托管 / Google 平台 / 自建开源三者间明确“控制权边界”，再谈框架选型。三个问题的答案（谁跑循环、状态在哪、谁裁判质量）决定了未来三年的迁移成本。
- 如果你在自建 harness：优先实现事件溯源式的会话状态与分级沙箱，这两项的返工代价最高；编排与评估可以先用简单形态，随模型能力演进再增删。
- 如果你在做企业落地：把“权限继承、只读保护、可回滚、可观测、可审计”写进验收标准，这五项决定了 agent 是否敢被真正放权，而不是跑分。
- 如果你在规划组织：准备一个“harness 维护者”角色。模型每次升级，都需要有人像 Anthropic 那样重新追问——哪些组件还在承重。

## 结语

七家公司的路线差异，本质是对“代理权应该放在哪”的不同回答：DeepSeek 把代理权交给开发者，Anthropic 把代理权交给方法论，OpenAI 与 Google 把代理权收进平台，阿里把代理权拆成可迁移的契约，腾讯与字节则把代理权交给组织与协同底座。

可以肯定的是，超级智能体不会由某一次模型发布定义。它更可能由这些问题的答案定义：长任务崩了能不能复原，错了能不能被独立发现，权限给了能不能收回，成本花了能不能说清。这些问题没有一个是模型自己能解决的——这正是 harness 值得成为研究方向的原因。

## 参考与资料来源

- 上海证券报：[黑鲸出水 DeepSeek Harness 开发者预览版上线](https://m.cnstock.com/commonDetail/759632)（2026-08-13）
- C114：[DeepSeek 国庆更新大模型智能体框架 90 后负责人回应](https://www.c114.net.cn/ainews/130202.html)（2026-10-06）
- Anthropic Engineering：[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)（2025-11）
- Anthropic Engineering：[Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)（2026-03）
- Claude Blog：[Building with Claude Managed Agents](https://claude.com/blog/building-with-claude-managed-agents)（2026-06）
- C114：[OpenAI 上线 Agents API，将 Codex harness 服务端化开放](https://www.c114.net.cn/ainews/122171.html)（2026-09-11）
- OpenAI：[GPT-5.1-Codex-Max](https://openai.com/index/gpt-5-1-codex-max/)（compaction 与多上下文窗口）
- Google Cloud Blog：[Agent Factory recap: Agent harnesses, shifting left, and autonomous coding](https://cloud.google.com/blog/topics/developers-practitioners/agent-factory-recap-agent-harnesses-shifting-left-and-autonomous-coding)（2026-09）
- Google Cloud Blog：[The new Gemini Enterprise: one platform for agent development](https://cloud.google.com/blog/products/ai-machine-learning/the-new-gemini-enterprise-one-platform-for-agent-development)
- Google Cloud Docs：[Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime)
- Google Antigravity Blog：[Bringing Antigravity to Gemini Enterprise](https://antigravity.google/blog/antigravity-enterprise)（2026-08）
- AgentScope：[AgentScope 2.0 生产可用，企业级 Harness 技术全解析](https://java.agentscope.io/v2/zh/blogs/agentscope-v2-explained)
- 阿里云开发者社区：[专为 Managed Agents 而生的 Harness 底座：AgentScope 2.0](https://developer.aliyun.com/article/1753134)
- 阿里云开发者社区：[阿里云百炼产品月报（2026 年 7 月）](https://developer.aliyun.com/article/1752713)
- 通义实验室：[通义 DeepResearch 模型、框架、方案全开源](https://tongyi.aliyun.com/news)
- 央广网：[从“超级个体”到“智能驱动的新组织”，腾讯以开放生态求解 Agent 生产力](https://tech.cnr.cn/techph/20261103/t20261103_527860926.shtml)（2026-11-03）
- 新华网：[腾讯云厦门峰会：WorkBuddy 加速产业落地](http://www3.xinhuanet.com/tech/20260910/53145fe898814984a972a6112f0b7ed9/c.html)（2026-09-10）
- 第一财经：[腾讯开源智能体框架 Youtu-Agent](https://www.yicai.com/news/102805245.html)
- GitHub：[bytedance/trae-agent](https://github.com/bytedance/trae-agent)，ByteDance Software Engineering Lab
- 博客园：[字节扣子（Coze）并入豆包的路线梳理](https://www.cnblogs.com/know-data/p/23567492)
- 本机安装的 DeepSeek Harness v0.2.2-rc.5 包内说明：`dsh-agent-loop`、`dsh-tool-workflow`、`dsh-tool-ralph`、`dsh-tool-goal`、`dsh-sandbox`、`dsh-user-approval`、`dsh-permission-presets`、`dsh-plan-mode`、`dsh-tool-subagent`、`dsh-agent-team`

> 说明：文中时间与结论以 2026 年 12 月 1 日可查公开资料为准；DSH 相关细节来自本机安装的实际版本，官方文档与后续版本可能已有变化。