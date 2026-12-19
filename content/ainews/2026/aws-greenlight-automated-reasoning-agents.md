---
title: "概率内核,确定性外壳:AWS Greenlight 深度拆解——日均 10 亿次求解的十年内功,把 Agent 边界变成可证明对象"
date: 2026-12-18T22:00:00+08:00
event: "agent"
source: "https://aws.amazon.com/greenlight"
sourceName: "AWS re:Invent 2026"
summary: "AWS 在 re:Invent 2026 发布预览版 Greenlight:用自动推理证明约束 Agent 的策略在所有可能调用序列下成立,并在 Agent 外部确定性执行。本文拆解其三层架构、Dogwood 时序策略语言与结构性局限。"
ainewstags: ["AWS", "Agent", "Automated-Reasoning", "验证Verify"]
featured: false
draft: false
---

## 摘要

AWS 在 re:Invent 2026(美东时间 2026-12-01)发布预览版 **Amazon Greenlight**,官方定位是首创的面向 AI Agent 的自动推理(automated reasoning)服务:企业用自然语言写下业务规则,Greenlight 转成形式化策略并数学证明其成立,再在 Agent 外部对每一次工具调用做确定性裁决。达美航空、Salesforce、ServiceNow、埃森哲等已在试点。

但真正值得写的不在「用数学管住 Agent」这句话里,而在四处细节:其一,证明的对象不是 Agent 本身——Agent 仍是黑盒——而是**策略的全称元性质**,solver 搜索会话内所有可能的调用序列找反例,找不到才给 Verified;其二,策略语言 Dogwood 是 Cedar 加了一根**时序轴**,规则可以依赖「同一会话内此前发生过什么」,这恰好覆盖了传统单步权限模型表达不了的顺序依赖;其三,执行点被刻意放在 Agent 推理循环之外(AgentCore 网关策略引擎或 Strands Box 沙箱的四个强制点),Agent 看不到、也改不了;其四,检查结果不是二值的,而是 Verified / Verified, assuming / Not verified / Inconclusive 的诚实分级,每个结论列出所依赖的假设。

这篇文章拆八件事:总体架构;证明的元性质与 solver 语义;Dogwood 时序语义;运行时强制机制;AWS 十年自动推理的技术底座;四条结构性局限;AWS 与 Anthropic 两条信任哲学的分野;以及 AWS 把「信任」做成基础设施的商业逻辑。

## 原文核心观点

**1. 测试只能覆盖想到的用例,证明覆盖全部可能序列。** 这是 Greenlight 与传统测试/guardrail 的分水岭:自动推理把策略翻译成形式逻辑,solver 在会话内所有可能的调用序列中搜索违反规则的路径,找不到反例即验证通过——这正是 IAM Access Analyzer 同款推理。

> *"Tests only cover the cases that you think to write. Automated reasoning translates the policies into formal logic, and a solver searches every possible sequence of calls in a session for one that breaks a rule. If it finds none, the rule is verified."*
> — AWS 官方文档,What is AWS Greenlight for Agents?

**2. Agent 是黑盒,策略是白盒——所以证明策略,不证明 Agent。** AWS 资深首席应用科学家 Jean-Baptiste Tristan 给出了整套设计的哲学根基:模型内部行为放弃解释,把全部确定性押在模型外部的策略层。

> *"The agent is a black box. We don't know exactly what it does. However, there are all of these policies that are enforced outside of the agent and that control its behavior."*
> — Jean-Baptiste Tristan,The New Stack 专访

**3. 概率性与确定性的分工是刻意设计。** AWS AI 服务副总裁 Shawn Bice 用一句话划清了两类系统的职责边界——这句话也是理解「为什么要外挂而不是内化」的钥匙。

> *"We know large language models are probabilistic; automated reasoning is deterministic."*
> — Shawn Bice,转引自 TechOrange [原文近似,待核实]

**4. 规则放在推理循环之内会被绕过,所以必须在 Agent 之外。** AWS 新闻稿把这一点写成设计决策而非实现细节:Agent 在完成任务的过程中「可能找到绕过规则的办法,甚至选择忽略规则」,因此规则部署到 Agent 运行框架之外的执行引擎,Agent 无法查看或修改。

> *"如果规则位于 Agent 的推理循环之内,Agent 在设法完成既定任务时,就可能找到绕过规则的办法,甚至选择忽略规则。"*
> — AWS 新闻稿(中文官方稿)

**5. 强制发生在工具调用时刻,并基于会话历史裁决。** AWS 代理式 AI 副总裁暨杰出工程师 Marc Brooker 说明运行时的确切位置;策略语言层面,Dogwood 允许规则回看同一会话内先前的事件。

> *"The actual enforcement happens at the time of the tool call... the call is intercepted, then checked against what the agent has already done."*
> — Marc Brooker,The Register 访谈,转引自 TechOrange [原文近似,待核实]

**6. 部署前不改任何东西,批准才生效。** 官方文档把「人保留批准权」写进了变更语义:Greenlight 在人工批准并确认之前不触碰网关或沙箱;即便 Greenlight 服务不可用,Agent 也照常运行——治理层与运行层解耦。

> *"It changes nothing on your gateway or box until you approve a policy set and confirm the change... your agent keeps working even if the AWS Greenlight service is unavailable."*
> — AWS 官方文档

**7. 从试点到部署又慢又容易失败,瓶颈是信任而非能力。** Tristan 点出商业机会的真实位置:Agent 项目大量死在「不敢上线」。

> *"It takes a very long time to take an agent from pilot to deployment, but also there is a fairly high failure rate for this. The problem is that it's difficult to get enough confidence that it's safe to deploy an agent."*
> — Jean-Baptiste Tristan,The New Stack 专访

**8. 不用 LLM-as-a-judge,拒绝用模型审模型。** Tristan 明确与当下流行的模型评审式 guardrail 划清界限——判断者也是概率系统,就谈不上完备性。

> *"What we do is we provide deterministic control that lives outside of the agent, so that it's properly out of the reach of the agent."*
> — Jean-Baptiste Tristan,The New Stack 专访

**9. 成本的真实结构:延迟小,策略集贵。** 每次调用过闸的延迟「不可忽略」但小于 Agent 自身推理耗时;真正的 trade-off 在构建与维护策略集。

> *"Checking every action adds some latency, which is not negligible but small... I think the trade-off is in creating the policy set."*
> — Jean-Baptiste Tristan,The New Stack 专访

**10. AWS 自己承认证明有边界。** 杰出工程师 Marvin Theimer 对 GeekWire 坦言:证明只覆盖明确写下的规则,而规则未必完整涵盖企业本意;Bice 则说得更直白。

> *"Nothing I'm going to tell you right now is a silver bullet."*
> — Shawn Bice,Fortune 专访 [原文近似,待核实]

## 核心亮点

**「确定性外壳」首次被做成云服务 SKU。** 把 LLM 的概率性与边界层的确定性拆开——模型负责自由,外壳负责刚性——这个架构哲学不是 Greenlight 首创(沙箱、权限系统都在做),但把「外壳的正确性」本身变成可数学证明、可审计交付的对象,并按 infra 计费,是第一次。

**Dogwood 给策略语言加了时间维度。** Cedar 只能回答「这一次调用允许吗」,Dogwood 能回答「在做过 X 之后,还允许做 Y 吗」——「先核验身份才许重置密码」「动过机密数据库就断网」这类顺序依赖,恰好是 Agent 场景里最高频的合规需求,也是传统 IAM 表达不了的部分。

**证明结论的诚实分级。** Verified / Verified, assuming / Not verified / Inconclusive——每个结论附带假设清单。AWS 没有把形式化包装成万能,而是把求解器能力的真实边界显式交还给人,这与把「发现者不复核自己的发现」写进 README 是同一种工程诚实。

## 深入拆解

### 1 概率内核,确定性外壳:边界为什么必须搬出模型

Greenlight 的总体结构可以压缩成一个同心圆:中心是概率内核(LLM Agent),外面套着一圈确定性外壳,外壳按流程分四段——起草、证明、审批、强制。工具调用必须穿过外壳上的强制段才能到达外部世界;违规调用在环上被拦下,拦截原因回馈内核。

<div style="margin:18px 0;">
<img src="/images/greenlight/fig1-architecture.svg" alt="Greenlight 图 1" style="max-width:760px;display:block;margin:0 auto;border-radius:6px;" />
<p style="text-align:center;font-size:0.85em;color:#888;">图 1:四段外壳各司其职,橙色段是唯一的人工触点——审批;运行时只有「强制」段在线工作,前三段是部署期流程。</p>
</div>

「为什么必须搬出来」值得多说一句。把规则写进系统提示词,规则就成了模型上下文的一部分——模型可以忽略它,提示注入可以覆盖它,长上下文可以稀释它;把规则交给另一个模型来审(LLM-as-a-judge),判断本身又回到概率域。AWS 在新闻稿里把这一点写成明明白白的设计假设:循环内的规则会被任务压力压穿。这不是对模型能力的悲观,而是对「优化器会找梯度」的尊重——Agent 就是一个被任务目标驱动的搜索过程,任何它可达的约束都会被搜索空间吸收。唯一稳定的约束,是它摸不到的那一层。

### 2 证明的元性质:solver 在搜索什么

Greenlight 验证的对象,形式上是一类**安全性质**:对会话内所有可能的调用序列 τ,¬violates(τ, P)——其中 P 是 Dogwood 策略集。求解方式本质上是受限模型检查:在「工具集 × 合法参数 × 会话历史」构成的状态空间里枚举搜索反例序列,搜不到即 Verified。$500 退款例子翻译过来就是:不存在这样的会话序列——它完成了 >$500 的退款工具调用,且此前没有经理审批调用。

<div style="margin:18px 0;">
<img src="/images/greenlight/fig2-test-vs-proof.svg" alt="Greenlight 图 2" style="max-width:760px;display:block;margin:0 auto;border-radius:6px;" />
<p style="text-align:center;font-size:0.85em;color:#888;">图 2:测试的结论是「试过的没坏」,证明的结论是「坏的不存在」。后者才是审计和监管要的语言。</p>
</div>

官方文档列出的五种检查,对应五类不同强度的提问:**Validation**(对照工具 schema,防策略引用不存在的工具/字段)、**Simulation**(回放真实历史调用,展示每条策略会拦下哪些——用事实而非推理说话)、**Analysis**(策略集整体分析:被覆盖的冗余策略、不可达工具、任意输入可达的工具)、**Property checks**(上述全称验证)、**Test cases**(为时序规则生成一正一反两个示例会话)。强度递增,人力介入递减——前两种是给人看的证据,后两种才是数学意义上的证明。

值得单独说的是结果分级。**Verified, assuming** 意味着结论依赖明确列出的前提(比如「工具 schema 忠实描述了工具行为」);**Inconclusive** 意味着超出表达力或求解能力。这个分级不是营销话术,是形式化方法的诚实惯例——把「证明成立」与「证明在假设下成立」分开,才不至于让下游把假设当成事实。AWS 把它原样搬进产品 UI,相当于给每份证明报告附了适用范围声明。

### 3 Dogwood:Cedar 加一根时序轴

策略表达力决定了可证性质的上限。Cedar(AWS 用于授权的政策语言)是单步模型:每个请求独立判定。Agent 场景最要命的合规需求恰恰是跨步的——「先核验后操作」「动过机密就断网」。Dogwood 的增量就是把「同一会话内的先前调用」引进规则的条件部分,语言层面等价于给 Cedar 加了一段受限的线性时序逻辑。

<div style="margin:18px 0;">
<img src="/images/greenlight/fig3-dogwood-temporal.svg" alt="Greenlight 图 3" style="max-width:760px;display:block;margin:0 auto;border-radius:6px;" />
<p style="text-align:center;font-size:0.85em;color:#888;">图 3:同一个调用 t2,在两条历史下得到相反裁决——单步权限模型给不出这个区分,这正是 Dogwood 存在的理由。</p>
</div>

会话语义有明确的工程锚点:网关模式下,Agent 用 `x-amzn-bedrock-agentcore-policy-session-id` header 为每个任务会话命名,时序策略只回看本会话内的调用。「一个 session = 一张工单」的粒度选择既保证了性质的有限可判定(会话长度有限,搜索空间有界),也埋下了后面要谈的跨会话盲区。

### 4 运行时:一个强制点、三个出口、两级灰度

部署后的世界很简单:Agent 每次要调用工具,请求先被强制点截住,按策略集与本会话历史裁决,三个出口——放行、拦截、升级人工。拦截不是死锁:拦截原因会回馈给语言模型,让它当轮自我纠正(「为什么这次尝试失败了」),这也是 Greenlight 与「静默拒绝」式 guardrail 的一个体验差异。

<div style="margin:18px 0;">
<img src="/images/greenlight/fig4-runtime-enforcement.svg" alt="Greenlight 图 4" style="max-width:760px;display:block;margin:0 auto;border-radius:6px;" />
<p style="text-align:center;font-size:0.85em;color:#888;">图 4:橙色的人工出口与红色的回馈回环是两条减压阀;log only 模式让策略先在真实流量上「排练」,再切 enforce。</p>
</div>

两个工程细节值得注意。**强制点的位置**:AgentCore 网关把所有工具收口到单一 endpoint,策略引擎驻在那里;开发期则用开源的 Strands Box 沙箱,它在 shell、Python 解释器、网络出口、MCP broker 四个执行点分别裁决——后者更细粒度,连「动过机密数据库后禁止出网」这类网络层时序规则都能落地。**灰度机制**:每条策略和整个引擎都有 log only / enforce 两档,新规则先只记录「本应拦截什么」,拿真实流量核对误报率,再切真拦截——这个「先排练后上岗」的流程,与 Claude Code 团队提交门的 off/observe/enforce 三档几乎是同构的(见本专栏《谁验证验证者》)。

### 5 十年内功:Zelkova → Bedrock → Greenlight

Greenlight 不是从零发明,而是 AWS 内部一条十年技术线的第三阶段:自动推理先是藏在 IAM/S3 这类「看不见的确定性」里,再以 Bedrock Guardrails 的形式验证模型输出,最后在 Greenlight 把验证对象升级为 Agent 的行为序列。

<div style="margin:18px 0;">
<img src="/images/greenlight/fig5-timeline.svg" alt="Greenlight 图 5" style="max-width:760px;display:block;margin:0 auto;border-radius:6px;" />
<p style="text-align:center;font-size:0.85em;color:#888;">图 5:验证对象的三级跳——基础设施配置 → 模型输出 → Agent 行为序列;求解器调用量五年涨了六个数量级。</p>
</div>

三个节点的含义值得展开。**Zelkova** 把 IAM 访问策略翻译成逻辑公式交给 SMT 求解器回答「谁能动什么」,日均求解调用从约 1,000 涨到 10 亿次——这条曲线说明自动推理在 AWS 内部早已不是研究项目,而是每日十亿级的在线服务路径。**2025 年的 Automated Reasoning checks**(Bedrock Guardrails)迈出第一步但对象受限:验证的是模型**输出内容**与给定规则的一致性,单轮文本级。**Greenlight 的升级在对象**:从「一句话说得对不对」变成「一串行为在所有可能执行路径下守不守规矩」——验证单位从命题变成了轨迹,这才配得上 Agent 时代的治理需求。

### 6 结构性局限:证明域的四条边界

AWS 自己先交代了上限(Theimer:证明只覆盖写下的规则;Bice:没有万灵丹),外部专家补了刀(CSET:规则过细反噬能力;Randy Julian:医疗类领域规格极难写)。把这些归纳起来,证明域有四条结构性边界,每条都值得记住:

**边界一:规格完备性悖论。** 证明的严谨性与规格的完备性是两个独立问题——Greenlight 能 100% 证明「写下的规则成立」,但「写下的规则」与「企业本意」之间永远有缝隙。更麻烦的是规则集自身的演化熵:官方文档的 Analysis 检查专门找「被其他策略覆盖的冗余策略」「不可达工具」,等于承认策略集膨胀后会冲突、会腐烂,需要自己的维护流程。规则集是一个活的系统,而形式化方法对「活系统」的语义漂移无能为力。

**边界二:单会话时序的盲区。** Dogwood 的时序回看被刻意限定在同一 session 内(这是可判定性的代价)。跨会话的慢攻击、残留状态、多会话联动的权限组合,不在证明域里。官方 roadmap 里的多 Agent 支持会把「会话」概念进一步复杂化——两个 Agent 的交互算谁的会话,时序性质如何跨 Agent 归纳,都是开放问题。

**边界三:API 层与效果层的语义鸿沟。** 强制点裁决的是工具调用的参数与序列,不是调用的现实效果。调用合规 ≠ 效果合规:一次参数合法的退款调用,效果可能仍是错的(Brooker 的提醒:权限配置正确,动作结果仍可能不想要)。同理,不经网关/沙箱的行为——box 外的网络调用、纯对话层的诱导与话术操纵——根本不在强制覆盖内。

**边界四:Agent 自主性越高,可证性质越少。** CSET 的 Shea-Blymyer 点到了要害:如果 Agent 自己决定调用哪些工具(而非从固定工具集中选),证明难度会数量级上升。Greenlight 的证明能力与 Agent 架构的约束程度强耦合——工具集固定、参数空间有界、会话有界,性质才可判定。这实际上把「可治理的 Agent」定义成了「架构上收敛的 Agent」,对那些追求完全自主的 Agent 范式,这套方法论的适用性存疑。

### 7 两条信任哲学的分野:内省派与外挂派

把 Greenlight 放进行业坐标系,最有意思的分野不在功能,而在哲学。**内省派**(Anthropic 为代表)押注模型可以内化规则:系统提示、Constitutional AI、模型自我批判——规则住在模型内部,靠训练和对齐让它们大概率被遵守。**外挂派**(AWS Greenlight 为代表)放弃模型内省:规则住在外部形式层,靠数学证明和运行时强制让它们**必然**被执行。

两条路线的信任语义完全不同:内省派给你的是「模型大概率会遵守」,外挂派给你的是「遵守与否模型说了不算」。有意思的是两派在对方的核心领地都有短板:内省派至今给不出完备性承诺,外挂派则覆盖不了对话层风险(模型说的话、呈现的价值观,外壳管不着)。Tristan 那句「Agent 是黑盒」其实已经选边——AWS 赌的是企业客户要的是后一种语义。从 Fast Company 的调查看(OpenAI/Anthropic/Meta/Google 都没有「行动前数学证明」类服务;最接近的是 NVIDIA OpenShell 的 Policy Prover),这个赌位目前是空的。

与本专栏的观察线对照,这不是孤立事件:Cloudflare security-audit-skill 把「发现者不复核自己的发现」写进设计原则(本专栏 Skill日报 #038),Claude Code 团队把「考卷不许自己改」定为工程红线(《谁验证验证者》),Greenlight 把「决策者不裁决自己的边界」做成了云服务。三个案例,一个母题:**验证权必须放在被验证者的可达范围之外**——这个母题正在从工程习惯升格为 Agent 时代的基础设计原则。

### 8 战略解读:AWS 把「信任」做成了基础设施

回到商业层,Greenlight 的卡位比功能本身更值得琢磨。

**信任是 Agent 规模化的瓶颈定价权。** Gartner 2026 年中的调查:95% 的组织过去 12 个月遭遇过至少一次 Agent 相关事件,57% 自认治理机制薄弱;另一边是 Agent 项目大量卡在试点到部署之间。缺口处就是定价处——谁能把「信任」变成标品,谁就掌握 Agent 经济的入场闸门。AWS 把它做成 AgentCore/Kiro 捆绑的 infra 服务而非应用层功能,是平台级卡位。

**入口三线埋伏。** 开发者可以在 Kiro 里以能力形式、在 Claude Code 与 Codex 里以插件形式使用 Greenlight,统一入口词是「govern my agent」——注意 Claude Code 和 Codex 都是竞品生态的宿主,治理层试图成为跨生态 Agent 工作流的默认一环,复刻的是当年「deploy to AWS」的位置。

**事实标准先行。** Cedar(授权)→ Dogwood(Agent 行为时序)→ policy.dw(沙箱策略文件)→ log only/enforce(灰度)→ CloudWatch 看板,这一整套几乎在复刻 Kubernetes RBAC/NetworkPolicy 的标准化路径。政策即代码的生态一旦成型,谁定义了策略语言的方言,谁就定义了 Agent 时代审计报告的格式。

**试点名单暴露了目标行业的选型逻辑。** 达美(改票,年 200 万航班 2 亿旅客)、LoanLogics(抵押贷款审计,每笔贷款对照数千项政策且要留审计痕迹)、Datadog(AI Gateway 挂累计支出上限)、Salesforce(Agentforce 的数学验证)——清一色强 SOP、强审计、强问责行业。这类行业的共同点是:规则本来就写成文,合规本来就是刚需,Greenlight 做的只是把既有 SOP 从「文档态」升级成「可证明态」。至于规则模糊、流程松散的行业,这层外壳暂时挂不上——这也是它作为产品的真实边界。

## 判断

原理一句话:承认模型不可证明,于是把可证明的部分——约束行为的策略层——从模型内部剥离到外部,用十年 Zelkova 血统的求解器对「会话内所有可能调用序列」做全称性质证明,再由网关/沙箱在运行时确定性执行;模型保持概率性的自由,边界获得数学性的刚性。

一个判断:Greenlight 的价值上限,取决于「业务规则可写成有限形式化规格」的企业占比;金融、航空、贷款审计这类强 SOP 行业会先兑现,规则模糊的领域它帮不上忙。但更重要的长期信号是:**「给 Agent 划数学边界」正在长成 AI infra 的独立一层**——未来 Agent 上线前的合规审计,可能就像今天的渗透测试一样,以「性质证明报告」交付。谁定义了这份报告的格式,谁就定义了 Agent 时代的审计语言。
