---
title: "当 IDE 降格为 agent 的 I/O 视图：ADE（Agentic Development Environment）2026 全景拆解——agent 发起 40% 的 PR、编排层 16 个月死一茬、同模型成本差 5.4 倍"
date: 2026-12-04T21:30:00+08:00
categories: ["技术"]
tags: ["LLM", "Agentic", "ADE", "AI Coding", "IDE", "Agent"]
pin: false
toc: true
draft: false
---
> 作者：SkySeraph  
> 原始链接：[ade](https://skyseraph.github.io/posts/2026/ade)  
> 报告日期：2026-12-05  
> 研究主题：ADE（Agentic Development Environment，面向智能体的开发环境）——以**发展历史、主流工具详解、对比分析**为核心，辅以市场格局、架构解剖、开源生态、评测体系、企业落地与 2027 趋势的系统性洞察。

---

## 一、核心结论

1. **ADE 是 Warp 造的词、Claude Code 们逼出来的品类**。Warp 2025-06 首创术语（四支柱：Code/Agents/Terminal/Drive），思想源头是 Yegge《Revenge of the Junior Developer》（2025-03）；品类定义者 Amp 却刻意不用这个词。**判别标准不看自称看架构**：是否把「多 agent 并行编排 + 人工监督界面 + agent 运行时」当第一性原理。
2. **2026 年形态大趋同**：终端派补 GUI（Claude Code/Codex 桌面版）、GUI 派补 CLI（Antigravity CLI、Air Gateway）、所有派补云端（Orbs/cloud tasks/background agents）。「终端 vs GUI」之争以**每个产品都长成全形态**告一段落——ADE 的本质不是某个 UI，而是「agent 运行时 + 监督界面 + 算力/计费层」这套结构。
3. **市场三层分化**：harness 层（Claude Code ARR ~$2.5B、Cursor$3-4B、Codex 800 万活跃）、**独立编排器层**（2025H2 起爆发：Orca 155k★、T3 89k★、Herdr 54k★，devtools.sh 收录 68 个）、平台编排层（GitHub Agent HQ 做所有 agent 的任务控制台+治理）。分发看 Copilot（5000 万），收入看 Cursor（**2026-06 被 SpaceX/xAI 以 $60B 全股票收购、品牌过渡 Grok Build**——AI IDE 独立时代落幕），编排层是增长最快也死得最快的一层。
4. **编排层是被低估的结构性力量，但窗口正在关闭**：标准形态已收敛（BYO harness + worktree 隔离 + 状态聚合 + 移动监督），三轴分化（runtime 化/全端覆盖/审查流重构），两头被挤压（harness 厂商内置编排、模型收敛）。16 个月已死一茬（Vibe Kanban/Terragon/Crystal），Conductor 被 Meta 收购、Delta 直攻 GitHub review 生态是两条已验证出路。
5. **架构上 ADE 相对传统 IDE 有 7 个结构性差异**（§八）：权限沙箱基石化、窗口管理→token 管理、settings→自然语言配置文件、UI 插件→模型消费的协议（MCP/Skills/Hooks/ACP）、标签页→线程/子代理、同步→异步评审、反馈闭环工程化。核心一句：**IDE 围绕「人在编辑缓冲区里操作」组织一切，ADE 围绕「受权限约束、吃 token 预算、可并行可异步的 agent 循环」组织一切**。
6. **生态定型为「闭源运行时 + 开放能力格式」的半开放结构**：运行时锁定（模型绑定无法绕开）、能力层可携带（SKILL.md 27+ agent 支持、MCP ~15,930 个 server、插件已 npm 化：8,351 插件/2,018 marketplace）。anthropics/skills 204k★ 超过产品本身——闭源产品的开源周边反超产品，是本领域最大信号。
7. **评测体系正在失灵**：SWE-bench Verified 退役（前两名同解 396/500）、100 行 harness 拿 65%——**分数主要由 harness 而非模型决定**（同模型不同 harness 成本差 5.4 倍）；度量转向私有评测集与 merge/revert rate。METR 时长城 ~3.6 个月翻倍，2027「数天级自治」进入可信区间。
8. **商业模式集体换轨**：无限订阅→用量/积分（Cursor/Claude Code/Windsurf/智谱四家同向）、BYOK 免费化（Amp Free Agent）、企业为治理付高价（Air Governance、$16K/年起）、中国验证「低价跑量→涨价」路径（智谱涨价 30% 仍售罄）。利润池从席位转向「算力+治理」。
9. **风险侧三个已实战化的攻击面**：成本黑箱（会话 66k token 起步、实际成本 10 倍于直觉）、质量债（复用率 -70%、每 PR 事故 +23.5%）、供应链（Shai-Hulud 蠕虫、Nx s1ngularity、OpenCode 入侵——攻击者已把本机 agent 当侦察工具）。
10. **被高估 vs 被低估**：高估——「2027 全自动化」叙事（与已饱和基准同源）、multi-agent 默认论（绝大多数任务单 agent 更优）、1M 超长上下文（生态实际走向「更小」：compaction/隔离/渐进披露）；低估——**harness/评测层企业资产、验证层（AI 审 AI）、工具链供应链安全**。

---

## 二、概念界定：从 IDE → AI IDE → ADE

### 2.1 术语考古：这个词是谁造的

- **品牌权属：Warp（2025-06-24）**。Warp CEO Zach Lloyd 发布 Warp 2.0 时首次将其定位为 "the first Agentic Development Environment"，给出 ADE 四大支柱：**Code**（编码 agent）、**Agents**（多线程管理 UI + 权限/自治配置）、**Terminal**（保留一流命令行）、**Drive**（团队知识库供人机共用）；并明确宣称 AI IDE 和 CLI agent（如 Claude Code）都「没打中要害」——把 agent 拴在编辑器聊天面板上或塞进 CLI 里都是错的。Latent Space 为此做了专题播客。（warp.dev/blog/reimagining-coding-agentic-development-environment）
- **品类定义者却拒绝用这个词**：Sourcegraph Amp 官网（2026-11 抓取）自述为 "Coding agent and dev environment built for the frontier"，强调 Orbs（每个 agent 一台云电脑）、Spaces、Automations、多端、~90 次/天部署——产品形态已是完整 ADE，但全程不用 "ADE" 一词。第三方（kyrolabs/awesome-ade 清单）普遍把 Amp 归入 ADE 品类，并与 **Z.ai ZCode** 等并列收录。
- **思想源头**：Steve Yegge《Revenge of the Junior Developer》（Sourcegraph 博客，2025-03）——预言 IDE 死亡、开发者转型 agent「指挥家」（「我不再造车，我在运营一个造车工厂」）。其本人后续文章《Software Survival 3.0》自称预言 10 个月后兑现（orchestrators 普及）。
- **2026 年成为品类共识**：JetBrains Air（2026-03 独立 ADE 公测 → 2026-09 升格伞形品牌）与 Google Antigravity（自称 "agentic development platform"）让该词进入主流。但**业界尚无公认标准定义**，只有共识性描述。

### 2.2 演进框架（被广泛引用的四段论）

```
Classic IDE          →  AI-assisted IDE      →  Agentic IDE           →  ADE
（人打字，工具辅助）     （补全/聊天挂在编辑器）    （编辑器内自治 agent）      （以多 agent 编排为第一性原理）
                                                                   编辑器退化为众多面板之一
```

对照定义（Augmentcode，被广泛转引）：

- **Agentic IDE** = 在现有编辑器里加自治 AI（Cursor、Copilot 属此列）；
- **ADE** = 以多 agent 编排为第一性原理的 native 平台——"organized around directing AI coding agents rather than writing code yourself"（GitKraken）、"editor as one panel among several"（OpenChamber）。

### 2.3 判别标准：不看自称，看架构

判断某产品是否 ADE，不要看它是否自称 ADE（Warp 挂嘴边、Amp 刻意回避、Cursor 从不用），要看它是否把「**多 agent 并行编排 + 人工监督界面 + agent 运行时**」作为第一性架构。Amp 的 Orbs/Spaces、Antigravity 的多 agent 编排、JetBrains Air、Warp 2.0、Claude Code 桌面版（多并行会话）都符合。

### 2.4 「IDE 已死」之争与 2026 形态大趋同

**「IDE 已死」阵营**：Yegge（2025-03）→ Warp（2025-06）→ Quinn Slack 持续嘲讽 IDE 形态 → Boris Cherny「we're not building an IDE」（终端优先）。

**「IDE 重生」阵营**：Zed CEO Nathan Sobo 与 Yegge 公开辩论（2025-08）：「The IDE is dead. Long live the IDE. Or maybe the IDE needs to be reinvented in some very fundamental ways」；JetBrains CEO Kirill Skrygan（2026-09）：「IDE remains important」——IDE 是 agent 的**监督界面**。双方共识：现有 IDE 架构不适配 agent 产出量级（diff/review 工具根本没为每分钟千行变更设计）。

**争论的终局是「形态大趋同」**（2026 年事实层面的溶解）：


| 动作         | 证据                                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| 终端派补 GUI   | Claude Code 桌面版（2026-04，多并行会话侧边栏）、Codex 桌面 app（2026-02）、Amp 全客户端矩阵（Mac/iOS/Android/Web/终端）、Warp 反向出 Agent CLI |
| GUI 派补 CLI | Antigravity CLI（2026-06-18 起 Gemini CLI 用户强制迁移）、JetBrains Air Gateway、GitHub Agent HQ                         |
| 所有派补云端     | Codex cloud tasks、Amp Orbs、Cursor background agents                                                           |


**结论**：agent 是后端，前端形态按任务情境（写、审、手机上瞄一眼）动态切换，没有唯一入口。**ADE 的本质不是某个 UI，而是「agent 运行时 + 监督界面 + 算力/计费层」这套结构**。

---

## 三、ADE 发展历史：从补全到舰队的二十年

### 3.1 前史：经典 IDE 时代（~2021）

IDE 围绕「人在编辑缓冲区里打字」优化一切：语法高亮、补全、重构、调试器。VS Code（2015）以「编辑器 + 扩展市场」成为事实标准——其插件生态的 npm 化组织形态，是日后 ADE 协议生态（MCP/Skills/市场）的预演。三粒种子在此埋下：TabNine（2019）证明「模型当补全器」可行；GitHub Copilot 内测（2021-06，Codex 模型）把 ghost text 推向主流；OpenAI API（2020-06）把 LLM 变成可编程构件。

### 3.2 时代一：AI 辅助补全（2021–2023）

- GitHub Copilot GA（2022-06）；Copilot Chat（2023）把对话搬进 IDE；ChatGPT（2022-11）训练了全人类「用自然语言提需求」的习惯。
- **范式**：模型是「更聪明的输入法」；交互单元 = 光标处的补全；人写 100% 的代码，AI 只省打字。

### 3.3 时代二：AI IDE 与对话式编辑（2023–2024）

- Cursor（2023，VS Code fork）：cmd-K inline edit、chat 面板升为主界面——编辑器第一次为 AI 改造自身骨架；Windsurf/Cascade 同路线。
- Aider（2023）在终端确立「diff 编辑 + git 自动提交」范式——后来所有 agent 的改动交付语法。
- GitHub Copilot Workspace（2024-04）：首次试水「issue→计划→PR」任务级自治，**2025-05 关停**——方向对、时机早，成为博物馆一号展品。
- **范式**：交互单元 = 一次编辑指令；AI 写局部，人逐 diff 审查。

### 3.4 时代三：自治 agent 觉醒（2024–2025H1）

- Devin（2024-03，Cognition）：「首个 AI 软件工程师」demo 引爆叙事——早期屡屡翻车，但定义了方向：任务级委托、计划-执行-修复循环。
- 学术侧：SWE-bench（2023-10）把「agent 改真仓库」变成可度量科学；SWE-agent（2024-04，~100 行 harness）的高分揭示 **harness 权重 > 模型权重**——这个规律两年后成为评测危机的根源。
- 协议底座落位：MCP（Anthropic 2024-11 开源）统一工具接入。
- **范式**：交互单元 = 一个任务；人从写码者退为验收者。

### 3.5 时代四：CLI agent 大爆发与 ADE 诞生（2025）

- **2025-02** Claude Code research preview——模型厂亲自下场做 harness，终端优先；**2025-04** OpenAI Codex CLI 与 Gemini CLI 同月扎堆（四仓一年半冲上 10 万+ stars，GitHub 史上增速最快品类）。
- 思想定调：Yegge《Revenge of the Junior Developer》（2025-03）——「我不再造车，我在运营一个造车工厂」。
- 品类命名：**Warp 2.0 首提 ADE（2025-06-24）**，四支柱 Code/Agents/Terminal/Drive，并断言 AI IDE 与 CLI agent 都「没打中要害」。
- 生态构件集中就位：ACP（Zed，2025-08）、anthropics/skills 仓（2025-09-22）、MCP Registry preview（2025-09-08）、GitHub Agent HQ（2025-11）、Google Antigravity（2025-11-18，随 Gemini 3）。
- 「IDE 已死」大辩论：Yegge vs Zed CEO Sobo（2025-08）。
- **范式**：交互单元 = 一个会话线程；人监督、随时打断。

### 3.6 时代五：形态趋同、编排层与平台收编（2025H2–2026）

- **终端派补 GUI**：Codex 桌面 app（2026-02）、Claude Code 桌面重建（2026-04，多并行会话侧边栏）。
- **独立编排器层爆发**：Paseo（2025-10）→ T3 Code（2026-02）→ Orca/Herdr（2026-03）→ Superset/Paradev（2025-10 建、2026-10 更名）……devtools.sh 编排类目达 68 个；同期死一茬：Terragon（2026-02）、Vibe Kanban（2026-04）、Crystal 换代；Conductor 被 Meta 收购（2026-11）。
- **平台收编**：JetBrains Air（2026-03 公测→2026-09 伞形体系）；Gemini CLI 并入 Antigravity CLI（2026-06-18）；Amp Free Agent BYOK 免费（2026-09）；Delta 把 PR 换成共享线程（2026-09，Zed）。
- **评测危机显性化**：SWE-bench Verified 退役（2026），terminal-bench/Harbor 接棒。
- **格局重排（已官宣）**：SpaceX（已并 xAI）以 $60B 全股票收购 Anysphere/Cursor（2026-06-16，Reuters），10 月起并入 X Subscription、品牌过渡为 Grok Build——AI IDE 一哥的独立时代结束。

### 3.7 中国线：平行演化，滞后半拍

通义灵码/Trae/CodeBuddy 起于「AI IDE 时代」逻辑（插件/IDE 形态、免费跑量）；字节内部强制切换 Trae 并禁 Cursor/Windsurf（2025-06）；智谱以 GLM Coding Plan 低价兼容 16 个 agent 工具跑量，2026-01 港交所上市、2026-02 涨价 30% 仍售罄；ZCode 演进为 GLM 系官方 ADE；心动公司开源 Cindy（2026-07）——中国团队首次在「编排器层」与全球同步入场。

### 3.8 范式转移一览

```
时代          交互单元          人机分工                     代表
─────────────────────────────────────────────────────────────
补全          光标处若干行       人写 100%                    Copilot（2022）
编辑指令      一次 cmd-K        AI 写局部，人审 diff          Cursor / Aider（2023）
任务          一个 issue→PR     人提需求 + 验收               Devin（2024）/ Workspace†
会话线程      一个 agent 线程    人监督、随时打断              Claude Code（2025）
舰队          N 个并行线程      人做调度与审查                Orca / Agent HQ（2026）
─────────────────────────────────────────────────────────────
† Copilot Workspace 2025-05 关停——方向对、时机早
```

每次跃迁的本质：**执行单元越来越自治，人的介入点越来越靠后**（写 → 审 → 派 → 调度）。

---

## 四、主流 ADE 工具详解

按「谁提供 agent 运行时」分三型：**大厂 harness 型**（自带模型生态，产品即 harness）、**独立编排器型**（不自建 harness，把别家 harness 当可插拔引擎，做舰队管理与监督界面）、**平台编排型**（面向组织治理与任务流）。每款档案统一：定位 / 演化 / 核心机制 / 交互范式 / 生态与定价 / 规模 / 强项与短板。

### 4.1 大厂 harness 型

#### 4.1.1 Claude Code（Anthropic）——GUI 完成度最高的会话指挥台

- **演化**：2025-02-24 CLI research preview → v2.0（2025 末，自动 checkpoints + `/rewind`）→ 2026-01 Cowork 独立应用 + `/teleport`（云端会话拉回本地）→ **2026-04-14 桌面应用完全重构**（同发 Routines）→ 2026 年中 Cowork 折叠回 Claude 桌面应用（Chat/Cowork/Code 三标签）→ 2026-08 `/design` 研究预览。
- **核心机制**：① 多会话侧边栏——每会话绑定项目文件夹与独立聊天史，Cmd+N/Ctrl+Tab/分屏/多窗，PR 合并自动归档，**跨会话指挥**（「告诉 payments 会话 schema 变了」，带 attribution 卡片）；② 并行隔离 = 分屏 + Git worktrees（`.claude/worktrees/`）；③ 云会话——关掉 app 任务继续，claude.ai/code 与手机可监控；④ checkpoints 分级回滚（对话/代码/两者分别恢复）；⑤ 工作区面板可拖拽（chat/diff/browser/terminal/plan/tasks/subagent/iOS Simulator）；⑥ diff 行内评论、`/code-review`、PR 监控 + Auto-fix + "Merge when ready"；⑦ 浏览器面板 + Computer Use 三级（view-only/click-only/full）；⑧ 权限五档（Manual/Accept edits/Plan/**Auto（分类器把关）**/Bypass）× 四环境（Local/Cloud/SSH/WSL）。
- **生态与定价**：MCP/skills/plugins/定时任务；VS Code 与 JetBrains 扩展与桌面共享配置；随 Claude 订阅（Pro/Max/Ultra/Team/Enterprise），Computer Use 限付费高档。
- **规模**：ARR $1B（2025-11）→ ~$2.5B（2026 年初，第三方口径）；39% 职业开发者工作中使用（JetBrains 2026 调查）。
- **强项**：CLI agent 全能力做成可并行、可回滚、可远程的指挥台；架构细节见 §七（本报告以它为解剖标本）。
- **短板**：全栈绑定 Anthropic 订阅，用量门槛与成本对个人偏高；Computer Use 被社区批「安全噩梦」。

#### 4.1.2 OpenAI Codex——ChatGPT 捆绑的 agent 指挥中心

- **演化**：2025-04 CLI → **2026-02-02 Mac 桌面 app** / 2026-03-04 Windows → 2026-04-16 大更新（computer use、浏览器圈注、Memory、90+ 插件）。
- **核心机制**：① agent 跑在按项目组织的独立线程，并行多任务互不丢上下文；可从 CLI/IDE 扩展导入会话历史；② 内建 git worktree——多 agent 同仓库各用隔离副本；③ 本地/云双模式 + **Automations**（按计划后台跑 issue 分诊/CI 失败摘要/发版简报，结果进 review 队列）；线程可复用、长期任务自动唤醒；④ 线程内审 diff/行内评论/一键进编辑器手改；SSH 连远程 devbox；⑤ Mac computer use（多 agent 并行互不干扰）；内建浏览器 comment mode（页面上直接圈注下指令）；⑥ harness 开源为 **App Server**（codex-rs，Item/Turn/Thread 原语，见 §7.1）。
- **生态与定价**：Skills/Plugins（Atlassian Rovo、CircleCI、CodeRabbit 等 90+）/MCP；用量捆绑 ChatGPT Plus/Pro/Business/Enterprise，可买加量包。
- **规模**：300 万+ WAU（2026-04 官方）→ 800 万活跃（2026-07 官方口径）。
- **强项**：线程+worktree+automations 的量产流与 ChatGPT 账单合一，上手成本最低；harness 开源度高。
- **短板**：单一 OpenAI 模型栈；Windows/WSL 配置痛点、长会话质量退化、沙箱配置复杂。

#### 4.1.3 Google Antigravity——编排体验最「平台化」

- **演化**：2025-11-18 随 Gemini 3 发布（VS Code fork + Agent Manager）→ 2026 年 2.0 重构：**移除编辑器能力、聚焦 Agent Manager**（社区批迁移混乱）→ 2026-06-18 起 Gemini CLI 日落、由 Antigravity CLI（`agy`，闭源）接替 → 2026 年末 Gemini 4 系列（Hydrogen/Neon/Carbon/Argon/Orchestrator）上架、免费层转 GA。
- **核心机制**：① **四个 surface**：桌面 App / CLI `agy`（TUI，`/diff` `/resume` `/agents`，auto/plan/default/accept-edits 四模式）/ IDE 扩展（VS Code、JetBrains、Zed、Xcode 等 8 平台 + 独立 IDE）/ Python SDK；② **Agent Manager** 是 mission control：跨编辑器/终端/浏览器并行指挥多 agent；Projects 定义仓库边界与安全权限；③ 云任务：Remote Agents 云 VM 关机继续 + 定时任务 + Remote Control 远程接管；④ **Artifacts 审查**：任务清单/实施计划/walkthroughs/截图/浏览器录像等可验证产物（Ctrl+R 审查界面）；⑤ `/browser` 把 UI 测试委派给浏览器 subagent；⑥ **迁移器**：一键从 Claude Code/Codex/Cursor/Gemini CLI 导入 MCP servers、skills、rules。
- **生态与定价**：免费 GA（仅 Gemini 4 Hydrogen，周额度）；Google AI Pro（5 小时刷新 + Claude Sonnet 5.5/Opus 5.5）；Ultra（社区口径 $200/月）；企业 Gemini Enterprise$30/seat/月起。
- **规模**：**240 万 WAU**（Pichai，Alphabet 2026 Q2 财报电话会）。
- **强项**：免费起步 + 多模型 + 并行 Agent Manager + 浏览器级验证。
- **短板**：配额黑箱且模型降级不透明；一年一次推倒重构持续消耗老用户信任。

#### 4.1.4 Sourcegraph Amp（Amp Labs）——全云原生闭环

- **演化**：2025-04 内测 → 2025-12-02 从 Sourcegraph 分拆为独立公司（Amp Frontier Corporation）→ 2026 年初**砍掉 VS Code/Cursor 扩展**，转全自有客户端（web/桌面/iOS/Android/CLI）+ 云 → 2026-09-13 "Free Agent"（BYOK 免费）。~90 次部署/天的内部文化。
- **核心机制**（ADE 词汇表最丰富的一家）：① **Threads**——"Threads are the new PR"，可保存/分享/跨端续接；长线程用 **Handoff**（打包上下文进新线程，取代有损 compaction）；② **Spaces**——团队协作中枢，聊天即派活：Amp 自动并行 spawn threads（每条是实时状态卡片），可绑 Slack；③ **Orbs**——每线程一台预配云机（合上笔记本继续跑），**可自托管（免费）**；Portals 给 orb 内应用生成活 URL（手机直接测）；macOS Satellite 支持 iOS 构建上 TestFlight；④ **Boxes**——常驻云机托管你构建的内部软件（agent 写 `box.yaml` 自己部署、查日志、修数据，失败自动回滚），$18-100/月；⑤ **Puck**——短信/电话调度的协调 agent（"What needs me?"）；⑥ Automations（定时/webhook/Linear/CI 失败触发）；⑦ **Oracle**——深度推理只读 subagent（独立上下文+组合多模型，卡壳时给第二意见）+ Librarian 检索 subagent；⑧ Tune Modes——为每个角色分别指定模型与 reasoning effort；⑨ Multiplayer/Huddle 多人实时共入一个 thread。
- **生态与定价**：Hobby 免费（BYOK/订阅登录，自托管 orb 免费）；Megawatt $20/月；Gigawatt$200/月；Teams 不加价；Enterprise（SCIM/审计/网络控制）。
- **规模**：「独立开发者到 20,000+ 开发者团队」；客户 Intel、Westpac（数仓迁移 ~A$70M→~A$35M）、Indeed。
- **强项**：把「派活→验收→上线」整闭环做成产品（orb 干活、box 上线）；Handoff 是对 compaction 范式的替代性创新。
- **短板**：形态一年数变（砍扩展、停 Free），存量用户持续付迁移成本。

#### 4.1.5 Warp——终端基因的「软件工厂」

- **演化**：2025-06-24 Warp 2.0 首提 ADE（Code/Agents/Terminal/Drive 四支柱，入选 TIME 2025 最佳发明）→ **2026-04-28 客户端开源（AGPL）**，开发流程改为「Oz 云端编排 agent 干活、社区提 issue、团队审合并」→ 2026-08-04 **Agent CLI 拆分**为独立产品（可跑在 Ghostty/iTerm2/VS Code）→ 2026-09-05 "The Factory Stack"，公司定位改口「软件工厂基础设施平台」→ 2026-12-02 Factory Blueprints（工厂即代码）。营销层 ADE 叙事已被「软件工厂」覆盖，仓库仍自称 ADE。
- **核心机制**：① Warp Terminal（开源 Rust 客户端）：AI 终端 + 内建 coding agent + 可调外部 CLI agent（Claude Code/Codex 等）+ 云 agent（Free 档 100 并发）；② **Agent CLI**：agent 会话多路复用（mux）、`!` 跑 shell、subagent 编排监控 UI、**跨 harness 委派**（指挥 Claude Code/Codex）、按任务复杂度自动路由模型；③ **Factories**：`factory.yaml` 定义工厂（agents/models/repos/secrets/MCP/blueprint），Foreman 编排 agent 分派 worker（triage→plan→implement→review），每次运行打分（WarpBench）、observer agent 自动给工厂配置提 PR 的**自我改进**；托管/自托管/混合；④ Drive 团队知识库（workflows/notebooks/prompts），企业主打。
- **生态与定价**：MCP、BYOK（Free 档可用；&gt;10 人组织限 Business 起）；模型池覆盖 Claude/GPT/Gemini/GLM/Kimi/DeepSeek；Slack/Linear/Jira 集成。双轨定价：终端线 Free/$20/$200/Business $50；Factories 线$3.50/agent 小时起。
- **强项**：终端基因 + 全 SDLC 工厂编排 + 开源客户端，八家里企业叙事最完整。
- **短板**：一年两跳的定位（ADE→软件工厂）与多线产品、双轨定价，个人用户难以跟上重点；开源后仍强制登录被诟病。

#### 4.1.6 JetBrains Air——最开放的「反押注」

- **演化**：2026-03 JetBrains Central（后更名 Air Governance）→ 2026-09-22 官宣 JetBrains Air（CEO 称「26 年历史上最重要一步」）→ IDE 2026.3 起 Air in IDEs 内嵌（2026-11 GA，Junie Lite 免费）。
- **核心机制**：不押单一 agent，用 **ACP（Agent Client Protocol）把 80+ agent 装进五层体系**：① **Air in IDEs**——IDE 内跟踪多项目并行 agent（未读更新/变更文件/outgoing commits）、自动发现本机兼容 agent、在 IDE 语境里审查（会话 diff + 行内评论 + IDE 工具验证）、BYOK、Air Context 语义索引降低 agent 探索成本；② **Air Teams**——共享项目 + 专属云环境 + 六类官方 Automations（AGENTS.md updater/Auto-rebaser/Code-reviewer/Documentation/Issue triage/Lint checker）+ 集中 MCP；③ **Air Governance**——组织级模型/agent 规则、花费上限、用量分析；④ **Air Gateway**——终端 CLI 网关，一个 JetBrains 账号跑 Claude Code/Codex/Junie CLI；⑤ 移动端 App 遥控 IDE 里的 agent。Junie 为自家 agent（「最具性价比」），全形态受支持。
- **生态与定价**：AI Free（3 credits/30 天）/AI Pro $10（10 credits）/AI Ultimate$30（35 credits），1 credit≈$1 用量；Teams/Governance 定价未公开。
- **强项**：开放协议 + 符号级代码智能，把「任意 agent」纳入治理——路线最开放，是对「押错 harness」风险的免疫打法。
- **短板**：五形态齐头并进但整体尚在 Alpha；HN 对 JetBrains AI 执行力的不信任；自家博客承认 agent-first 实战「远不如预期顺利」。

#### 4.1.7 Cursor → Grok Build——AI IDE 一哥的终局

- **演化**：2023 VS Code fork 起家 → 2026-01 Cursor 2.4（subagents + Agent Skills）→ 2026-05 Cursor 3（**并行 Agents 面板成为一等公民**）→ **2026-06-16 SpaceX（已并入 xAI）$60B 全股票收购 Anysphere（Reuters）** → 2026-08~11 密集交付期（Cloud Agents 免 GitHub 起步、Projects beta 协调「成千上万 subagents」、Rollouts + Security Review ship 机器人、self-hosted 机器池、iOS 遥制、Origin App Marketplace、Agent SDK GA、Voice Chat）→ 2026-10-12 并入 X Subscription，**品牌过渡为 "Grok Build"**（首页横幅、定价页 308 至 grok.com/pricing）。
- **核心机制**：① 并行 agent 面板：同项目多 agent（研究/构建/测试/审查 archetype），各配模型/审批策略/工作集；② 自研 Composer 2 模型（subagent 默认用它跑）、Composer 多文件编辑改「先预览再批准」单 diff 流；③ Cloud Agents 舰队 + Canvases + Environments API（单环境 300 仓库）；④ 代码库检索双轨：语义索引服务器端 + regex 本地（见 §7.6）。
- **定价**（X Subscription，2026-10-12 起）：Free / Plus $8（**Cursor 仅限 Grok 模型**）/ Premium$30（SuperGrok + Cursor Pro + X Premium+ 三合一）/ Super $100（15× 用量）/ Ultra$200（50× 用量）；旧档停售可沿用；全部改周刷新用量池。
- **强项**：编辑器内多 agent 并行 + 模型路由灵活 + 高频交付，如今还有 SpaceX 算力背书。
- **短板**：Cursor/Grok Build/X Subscription 三套品牌叠加，个人用户正为并购整合买单；第三方模型按 API list price 转嫁计费。

#### 4.1.8 Z.ai ZCode——GLM 一体化 + 本土触达

- **演化**：智谱官方「GLM-5.4 Agent Harness」，自称新一代 vibe coding 工具/ADE → 2026-08-11 **用户破 100 万**（同日上线 Goal、Subagents、Remote Control、闲时任务，缓存优化使 Coding Plan 有效额度 +30%）→ 2026-11-23 GLM-5.4 发布（首个 Loop Transformer：复用 GLM-5 底座 28 层跑两轮，750B 参数对标 2-3T 模型；1M 上下文，闲时最高 200 token/s）→ 桌面 App v4.1.2。
- **核心机制**：① **Goal Mode**（`/goal` 长程任务：规划-执行-验证循环直至完成）；② Subagents + Dynamic Workflows；③ 浏览器自动化 + Computer Use（操作原生桌面应用）；④ Memory、定时任务、**闲时任务**（闲置算力免费跑）；⑤ Edit History、远程开发、Remote Control（手机远程接管）；⑥ Skills/Plugins/MCP/Commands/Hooks + 敏感操作安全确认；⑦ **Bot 通道：微信/飞书/Telegram 远程触发并续接同一工作区任务**（本土触达独一份）。
- **生态与定价**：登录绑定 BigModel 账号；Coding Plan 全档可用 GLM-5.4 且额度 1.5×；国内 Lite ¥118/月（促销 ¥94.4，周 10,000 积分）/ Pro ¥538 / Max ¥1,078；国际 $18/$80/$168；闲时半价；免费试用每日 800 万 token。Coding Plan 兼容 Claude Code/Cline/OpenCode/Codex 等 20+ 工具——ZCode 是官方钦定的 GLM 最佳 harness。
- **规模**：用户 100 万+（2026-08 官方）；海外独立深度评测尚缺。
- **强项**：模型-工具垂直一体（1M 上下文、闲时半价、Goal 长程交付）+ 微信/飞书 Bot 触达。
- **短板**：能力圈定在自家 GLM 生态，模型选择面窄、海外公信力数据不足。

### 4.2 独立编排器型（资料核实：2026-12-04）

#### 4.2.1 Orca（Stably AI，YC）——本层 stars 之王

MIT 开源 ADE，跑 10-100 个 agent 的「bot fleet」：BYO 订阅（Claude Code/Codex/Grok/Antigravity 等）、桌面+移动+远程 runtime、worktree 隔离、**agent「赛马」**（多 agent 同题竞争取优）；2026-11-19 Orca Bots：从 Slack/Linear/GitHub 直接派活给托管 agent 会话。155.5k★，本层最高、增速最猛。**强项**：舰队管理+赛马机制；**短板**：从 AI 测试 pivot 而来，品牌与工程延续性待验证。

#### 4.2.2 T3 Code（Theo/pingdotgg）——注意力问题的第一个爆款答案

开源 control plane（桌面/Web+手机批准），统一管理本机 Claude Code/Codex/Gemini CLI/Cursor/OpenCode，**直接复用用户已有订阅、不产生新 API 费**；解决 Theo 命名的 "The Agentic Code Problem"（注意力被多个 agent 终端撕碎）。89k★，3 人团队靠 YouTube 渠道起量。**强项**：零额外成本+极低门槛；**短板**：有 GDPR/隐私争议帖（上传哈希化账号数据等指控，未证实）。

#### 4.2.3 Herdr（YC F26，$6M Bessemer）——「agent 的操作系统运行时」

定位 "the runtime your coding agents live on"：Rust 常驻 runtime（herdr-core），agent 跑在后台服务器，**合上笔记本/断 SSH/休眠会话不死**；自动探测 tmux pane 里的 agent 进程并读输出判断状态；桌面端（herdr-app）按「空间」组织、标出「哪些 agent 需要你」；**桌面 UI 本身可被 agent 修改**。54.2k★（core）。**强项**：本层唯一融到钱并做厚成 runtime 的；**短板**：常驻 runtime 的资源占用与运维心智。

#### 4.2.4 Rex（Mitchell Hashimoto/Superlogical）——agent 专用持久终端（地基，非编排器）

基于 libghostty 的持久化终端/多路复用器（tmux 下一代）：会话跨重启恢复、CLI 与协议原生为 agent 设计（`--json` 输出、Claude Code/Codex 的 session-start hooks、官方 agent skill）。2026-10 macOS 公测，30k+★。「用 Rex 管理 agent」实际指其上层衍生：**axel.md**（named agents + durable sessions 编排 Claude Code/Codex/OpenCode）与 **RexIDE**（按 repo 分组单窗口管理所有会话 + diff/PR/CI）。**强项**：地基质量（Hashimoto 的终端工程声誉）；**短板**：不做舰队 UI，编排要靠衍生生态。

#### 4.2.5 Paseo（boudra，单人项目）——端覆盖最全

Apache-2.0 开源 ADE：本地 daemon 管理多 agent（各占 git worktree），**桌面/iOS/Android/Web/CLI 五端**；插件跑在 daemon 上全端共享；语音控制；远程访问走 E2E 加密 relay；支持 harness 最全（Claude Code/Codex/Copilot/OpenCode/Pi/Antigravity/Gemini CLI/Cursor）。27.1k★。**强项**：单人维护做到全端+全 harness；**短板**：bus factor=1，license 近期有变动迹象。

#### 4.2.6 Delta（Zed Industries）——攻击 GitHub 而非做窗口管理器

「the code forge built for agents」：**把 PR/code review 流程换成共享线程**——多人直接加入 agent 会话对话、共享 worktree、可起隔离子线程（复制 worktree + 原 agent 全部上下文）提修改；底层 **DeltaDB**（在 Git 模型上加增量 delta 版本化，保持 Git 兼容）；CLI 可把 Claude Code 会话同步进 Delta 线程。2026-09-16 公测；**Zed 已在自己仓库关闭 PR、全部用 Delta 落了 570 个变更**。**强项**：审查流重构是本层最厚护城河；**短板**：要求团队整体迁移协作方式，网络效应门槛高。

#### 4.2.7 Paradev（3 位 ex-YC CTO，$11.5M 种子）——「agent 军团」量产

前身 Superset（2026-10 更名）：本机或云端并行跑 Claude Code/Codex/OpenCode 军团，worktree 隔离，宣称 100+ 并行、iOS/Android 移动端；自称「开源版 Codex App」。17.1k★。**强项**：并行规模+移动端；**短板**：与 harness 内置编排正面竞争，差异化窗口有限。

#### 4.2.8 Cindy（心动公司 XD Inc.）——中国团队的同步入场

Apache-2.0 开源「开箱即用的 AI Agent」：本地优先，**Claude Code/Codex/Pi 三 harness 统一进一个工作区、任务中途可切换**；共享记忆/技能/工具；「你的电脑就是你的服务器」——设备互联（桌面开始手机继续、远程桌面全屏接管）。11.0k★（开源一个月 2,200+）。**强项**：多 harness 热切换+本地优先；**短板**：通用个人 agent 定位，舰队管理不如 Orca/Paseo 专注。

### 4.3 平台编排型（组织级）

- **GitHub Agent HQ**（2025-11 Universe）：把 Anthropic/OpenAI/Google/xAI/Cursor 各家 agent 接入 GitHub 做「任务控制台+治理」——fleet of agents + mission control。GitHub 2026-09 口径：agent 发起约 40% 的 PR、单仓 5000 并发 agent（单一来源）。**本质：握住任务流与代码托管这一层，向上兼容所有 agent。**
- **Devin/Cognition**：「agent 舰队」企业叙事；run-rate $500M（2026 年中）→ ~$1.4B（2026 底，单一来源）；收购 Windsurf 融合进 Devin Desktop。Scott Wu 称内部代码 50% 由自家 AI 完成。
- **Factory（Droid）**：叙事从 coding agent 转向「软件工厂」全生命周期；官方把 Droid CLI 定义为 "frontier harness"；$1.5B 估值（2026-04，客户 Nvidia/Adobe/Bayer），后传$5B 新轮；ARR ~$50M（估算）。
- **Conductor → Meta**（2026-11）：$22M A 轮的 Mac 原生编排器被 Meta 收购、云服务 11-20 关停——**大厂开始收购编排能力内化**的第一个明确信号。

### 4.4 淘汰博物馆（每件展品都是一条规律）


| 展品                       | 生卒                   | 死因诊断                                                                          |
| ------------------------ | -------------------- | ----------------------------------------------------------------------------- |
| GitHub Copilot Workspace | 2024-04 → 2025-05    | **方向对、时机早**：任务级自治在 2025 模型下不成立，被 agent mode + coding agent 取代                 |
| Aider                    | 2023 → 2026-05 停滞    | **范式过时**：第一代「AI 编辑文件、人看 diff」，榜单停在 2025-11                                    |
| Vibe Kanban（BloopAI）     | \~2025 → 2026-04     | **公司关停**：28.9k★ 也救不了商业模式，转社区维护                                                |
| Terragon（Superconductor） | 2025 → 2026-02       | 云端 multiplayer 工作台，差异化不足                                                      |
| Crystal → Nimbalyst      | 2025 → 换代            | 最早的 Claude Code 并行 GUI，被更完整产品取代                                               |
| Windsurf                 | 2025 → 被折叠           | OpenAI 收购告吹、Google $2.4B 挖走管理层、Cognition 接盘后折入 Devin Desktop——**组织动荡比产品死亡更快** |
| Gemini CLI               | 2025-06 → 2026-06 收编 | 严格说是「收编」：109k★ 的开源产品被并入 Antigravity CLI（闭源）——大厂开放性的试金石                        |


---

## 五、对比分析

### 5.1 大厂 harness 型八款横评


| 产品                | 基因     | 形态覆盖                    | 并行单元           | 杀手锏机制                                   | 模型面             | 入门价                    | 公开规模        | 开源度                |
| ----------------- | ------ | ----------------------- | -------------- | --------------------------------------- | --------------- | ---------------------- | ----------- | ------------------ |
| Claude Code       | 终端→桌面  | CLI+桌面+云+IDE 扩展+手机      | 会话×worktree    | 跨会话指挥、checkpoints 分级回滚、权限五档             | 仅 Claude        | 随 Claude 订阅（Pro $20 起） | ARR \~$2.5B | 仓库开源（产品闭源）         |
| Codex             | CLI→桌面 | CLI+桌面+云+IDE 扩展         | 线程×worktree    | Automations、harness 开源（App Server）      | 仅 OpenAI        | 随 ChatGPT（Plus $20 起）  | 800 万活跃     | harness Apache-2.0 |
| Antigravity       | IDE→平台 | 桌面 App+CLI+8 平台扩展+SDK   | agent×Projects | Agent Manager、Artifacts 验证、迁移器          | Gemini 4+Claude | 免费 GA                  | 240 万 WAU   | CLI 闭源             |
| Amp               | 云原生    | web+桌面+iOS/Android+CLI  | thread×Orb     | Handoff、Spaces、Boxes、Oracle             | 多家+BYOK         | 免费（BYOK）/$20           | 20k+ 团队     | 闭源（orb 可自托管）       |
| Warp              | 终端     | 终端+Agent CLI+云          | agent×工厂       | Factories 编排、Drive、跨 harness 委派         | 多家+BYOK         | Free/$20               | 未公布         | 客户端 AGPL           |
| JetBrains Air     | IDE    | IDE 内嵌+Teams+Gateway+手机 | agent×项目       | ACP 开放协议、Governance、语义索引                | 80+ agent/BYOK  | AI Pro $10             | 未公布         | 协议开放               |
| Cursor→Grok Build | 编辑器    | IDE+云+CLI+iOS           | agent×面板       | 并行 agents 面板、Composer 2、Cloud Agents 舰队 | Grok+第三方        | Plus $8（仅 Grok）        | $60B 收购对价   | 闭源                 |
| ZCode             | 模型厂一体  | 桌面+手机遥控+Bot 通道          | Goal×Subagents | Goal Mode、闲时任务、微信/飞书 Bot                | 仅 GLM           | Lite ¥118/$18          | 100 万用户     | 闭源                 |


**读表法：基因决定形态**——终端基因的补 GUI（Claude Code/Codex/Warp），编辑器基因的补云舰队（Cursor），云原生的一开始就没有本地包袱（Amp），传统 IDE 厂走开放协议反押注（Air），模型厂垂直一体（ZCode）。没有谁「赢了形态之争」，而是各自把基因长到极致。

### 5.2 独立编排器八款横评


| 产品      | 形态               | 可管 harness     | 隔离          | 独占机制                   | 开源/★         | 商业化     | 适合谁            |
| ------- | ---------------- | -------------- | ----------- | ---------------------- | ------------ | ------- | -------------- |
| Orca    | 桌面+移动+远程         | BYO 全家         | worktree    | 赛马、Orca Bots           | MIT/155.5k   | 未明      | 要舰队+移动派活       |
| T3 Code | 桌面+Web+手机批准      | 5 家本机          | 本机          | 零额外费用、最简上手             | MIT/89.0k    | 免费      | 已有订阅的个人        |
| Herdr   | 常驻 runtime+桌面    | 任意（自动探测）       | 后台服务器       | 会话不死、UI 可被 agent 改     | Apache/54.2k | $6M 融资  | 重度长任务          |
| Rex     | 持久终端             | 原生 hooks       | pane/会话     | 持久多路复用                 | MIT/30k+     | 免费      | 终端原教旨          |
| Paseo   | 五端               | 最全（8 家）        | worktree    | 插件 daemon、语音、E2E relay | Apache/27.1k | 捐赠      | 全端覆盖需求         |
| Delta   | forge（web/桌面/移动） | Claude Code 同步 | 共享 worktree | PR→共享线程、DeltaDB        | 闭源           | 免费公测→付费 | 想换 review 流的团队 |
| Paradev | 桌面+移动+云          | 3 家            | worktree    | 100+ 并行军团              | MIT/17.1k    | $11.5M  | 大规模并行          |
| Cindy   | 桌面+手机互联          | 3 家（可热切换）      | 本地          | harness 中途切换、设备互联      | Apache/11.0k | 公司开源    | 个人多引擎用户        |


### 5.3 三型价值逻辑对比


| 型            | 价值来源              | 护城河             | 主要风险                          | 代表                      |
| ------------ | ----------------- | --------------- | ----------------------------- | ----------------------- |
| 大厂 harness 型 | 模型+运行时一体体验        | 模型迭代速度、订阅捆绑     | 模型绑定=锁定：自家模型落后即全产品落后          | Claude Code、Codex、ZCode |
| 独立编排器型       | 多 harness 异构的统一管理 | 分发渠道、runtime 厚度 | 两头挤压（harness 内置编排 / 模型收敛）     | Orca、Herdr、Delta        |
| 平台编排型        | 组织级任务流+治理         | 代码托管/协作网络效应     | 被更上游重构绕开（如 Delta 直攻 review 流） | Agent HQ、Devin          |


### 5.4 场景选型建议

- **个人轻度（&lt;10 任务/周）**：不需要编排器——Claude Code / Codex 桌面版 / ZCode 单品即可，多会话侧边栏已够用；中国环境优先 ZCode（订阅性价比 + 微信/飞书 Bot）。
- **个人重度并行（多 agent 常态）**：harness 订阅 + **T3 Code**（零成本起步）→ 需要移动派活升级 **Orca**；长任务不断线上 **Herdr/Rex**；终端原教旨直接 **Rex + axel.md**。
- **小团队（5-30 人）**：**Amp Spaces**（聊天派活+线程卡片）或 **JetBrains Air Teams**（已重仓 JetBrains 者）；想换 review 流直接试 **Delta**。
- **企业（治理优先）**：**Air Governance**（组织级策略/花费上限）或 **GitHub Agent HQ**（多 agent 任务控制台）；审计合规要求高加 OTel 管道（见 §7.3）。
- **通用原则**：① 编排器是消耗品，harness 内置编排成熟即弃用；② 资产沉淀在可携带层（skills/AGENTS.md/hooks/评测集）；③ 混用 2 家以上 harness 是编排器的唯一刚需——已收敛到单一 harness 的话，先删编排器。

---

## 六、市场格局与玩家全景

### 6.1 玩家全景速览（含未进入第四章详解的玩家）


| 玩家                         | 定位/形态                   | 最新动态（时点）                                                                                                                                                |
| -------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cursor → Grok Build**    | AI IDE → agent 平台（已被收购） | 2026-06-16 被 SpaceX/xAI $60B 全股票收购，品牌过渡 Grok Build；自研 Composer 2；2026-10 X Subscription 四档（$8/$30/$100/$200，Plus 档仅限 Grok 模型）                           |
| **Claude Code（Anthropic）** | 终端 agent → 桌面 IDE 化     | 2026-04-15 重建桌面版（多并行会话、服务器预览、PR 监控）；Cowork 处理 Dispatch/长时任务                                                                                             |
| **OpenAI Codex**           | CLI + 桌面 + 云端并行         | 2026-02 桌面 app → 用户 6 倍增长；2026-07 达 800 万活跃（官方口径）；绑 ChatGPT 订阅                                                                                          |
| **Google Antigravity**     | agent-first IDE/平台      | 2025-11-18 随 Gemini 3 发布；2026-06-18 起 Gemini CLI/Code Assist 统一迁往 Antigravity CLI；I/O 2026 发布专用编码模型；Jules 独立运营                                          |
| **Sourcegraph Amp**        | 事实 ADE、名义 coding agent  | 2026-09-13 "Free Agent"：BYOK 免费 + orbs 云电脑计费 + 零保留数据扩展全员；Cody 2027-01-31 EOL 让位                                                                         |
| **Zed**                    | 高性能编辑器 + agent          | MCP-first；公开 Agent Metrics 仪表盘（84.4 万会话数据）；Sequoia 口径用量第二 AI IDE                                                                                        |
| **Windsurf（Cognition）**    | AI IDE → 折叠进 Devin      | 2025-07 OpenAI 收购告吹、Google $2.4B 反向授权带走管理层、Cognition 接盘（~$82M ARR）；Windsurf 2.0 融合 Devin，正被折叠进 Devin Desktop                                            |
| **JetBrains（Junie + Air）** | 传统 IDE 厂的 ADE 回答        | 2026-03 Air 独立 ADE 公测（可并排跑 Claude/Codex/Gemini/Junie）；2026-09 Air 升格伞形体系（in IDEs / Teams / Governance / Gateway / 移动端）；2026-11 in IDEs GA、Junie Lite 免费 |
| **GitHub Copilot**         | 平台编排层                   | 2025-11 Universe 发布 Agent HQ：接入 Anthropic/OpenAI/Google/xAI/Cursor 各家 agent 做「任务控制台+治理」；Copilot Workspace（2024 预言产品）已于 2025-05 关停                       |
| **Devin / Cognition**      | agent 舰队企业叙事            | Scott Wu 称内部代码 50% 由自家 AI 完成；run-rate $500M（2026 年中）→ ~$1.4B（2026 底，单一来源）；估值口径 $26B-$78B 冲突未证实                                                          |
| **Factory（Droid）**         | 「软件工厂」全生命周期             | 2026-04 $150M C 轮/$1.5B 估值（客户 Nvidia/Adobe/Bayer），后传 $5B 新轮；ARR ~$50M（估算）                                                                               |
| **Z.ai（智谱）ZCode**          | GLM 系官方 agent harness   | 2026-01-08 港交所上市；GLM Coding Plan 2025 ARR 破 1 亿元，2026-02 涨价 30% 仍售罄，2026-07 改积分制；已进入 awesome-ade 品类清单                                                   |
| **字节 Trae**                | 国内 AI IDE               | 2025-06-30 起字节内部强制切换、禁 Cursor/Windsurf；2025 底注册 600 万+/MAU 160 万（单一来源）；开源 trae-agent CLI                                                                |
| **阿里 Qoder**               | 独立 AI IDE               | 2026-05-20 通义灵码改名升级 Qoder CN（repo 知识图谱、自动选模型、Credits 配额）                                                                                                |
| **腾讯 CodeBuddy**           | IDE/插件/CLI 三形态          | 国际版接 Claude/GPT/Gemini，国内版接混元/DeepSeek；2026-04 企业旗舰版涨价 78→198 元/人/月；CSDN 称国内三分天下：CodeBuddy 28% / 灵码 26% / Trae 24%（单一来源）                                |


### 6.2 市场数据盘点（公开数字，注明时点与可信度）


| 产品          | 用户/规模                                                                                     | 时点              | 可信度                               |
| ----------- | ----------------------------------------------------------------------------------------- | --------------- | --------------------------------- |
| Cursor      | ARR $100M→$500M→\~$1.2B→$3B→$4B；估值$9.9B（2025-06）→$29.3B（2025-11）→收购对价 **$60B\*\*（2026-06） | 2025-01→2026 年中 | 前三段与收购已证实（Reuters）；$3B/4B 单一来源    |
| Claude Code | ARR \~$2.5B（年内翻倍以上）；周活 \~200 万                                                            | 2026 年初         | $2.5B 较可信（SaaStr 等）；「$8B 八个月」单一来源 |
| Codex       | 1M（2026-02）→5M WAU（2026-06）→8M（2026-07）；「25M」说存疑                                          | 官方链路            | 已证实（官方+The New Stack 交叉）          |
| Copilot     | 5000 万用户（2026-07，上年同期 2000 万）；470 万付费（2026-01，+75% yoy）；90% Fortune 100                   | 2026            | 已证实（微软口径）                         |
| Cognition   | run-rate $73M→$500M→\~$1.4B（2026 底目标$1.5B+）                                               | 2025-2026       | 中段已证实（CEO 公开），后段单一来源              |
| Windsurf    | 被收购时 \~$82M ARR、350+ 企业客户                                                                 | 2025-07         | 已证实                               |
| Zed         | \~15 万 MAU（2025-08）；Rust 开发者渗透 1%→9%                                                      | 2025-08         | 已证实（官方/Sequoia）                   |
| 智谱          | 2025 营收 7.24 亿元（+132%）；2026H1 9.54 亿元（+400%）；市值一度 \~$71B                                  | 2026-08         | 已证实（招股/财经报道）                      |
| Trae        | 注册 600 万+/MAU 160 万                                                                       | 2025 底          | 单一来源（中文媒体）                        |
| Factory     | ARR \~$50M（估算）                                                                            | 2026            | 单一来源估算                            |
| **行业总量**    | GitHub 2026-09：agent 发起约 **40% 的 PR**、单月 1.1 亿个 agent PR、单仓 5000 并发 agent                 | 2026-09         | 单一来源（转述 GitHub 数据），方向可信、数字未复核     |


采用率口径（JetBrains 2026 调查，1.5 万+ 开发者）：**39% 工作中使用 Claude Code**（此前 18%）；Codex 采用率 3%→16%（5 倍）；Stack Overflow 口径 Codex 65.5% vs Claude Code 29.5%（口径差异源于「用过」vs「工作主力」）。Menlo Ventures：Claude Code + Codex 合计占 AI coding 工具市场 ~70%。

### 6.3 商业模式集体换轨（2025→2026 四条主线）

**A. 无限量订阅退潮，全面转向用量/积分**：

- Cursor 2026-10 改 X Subscription 四档共享周用量池，重度 agent 用户月账单 $300+ 抱怨普遍；
- Claude Code 2026-05 限额翻倍 → 2026-09 结束 +50% 促销代之以永久 +25%（净降 ~17%）——典型「补贴退坡」；
- Windsurf 2026-03 废 credits 改 quota（Free/$20/$40/Max $200）；
- 智谱 GLM Coding Plan 2026-07 改「透明积分+周限额」（Lite/Pro/Max = $18/$80/$168）。

**B. BYOK 成为获客武器**：Amp "Free Agent"（2026-09）——自带模型订阅/API key 即免费，无 token 抽成，收入转向 orbs 云算力与企业合同。「agent 环境免费化、算力收费化」的最激进样本。

**C. 企业层 = 治理 + 平台费**：JetBrains Air Governance（策略/模型准入/花费上限/审计）、GitHub Agent HQ（多 agent 统一任务管理+治理）、Sourcegraph 企业版 $16K/年起——**企业为治理、审计、零保留数据付高价**。

**D. 中国特有：低价订阅跑量 → 涨价**：智谱以超低价 GLM Coding Plan 拉渗透（兼容 Claude Code 等 16 个 agent 工具）→ 2026-02 涨价 30% 仍售罄——中国 agent 编码需求价格弹性低于预期。

**共同逻辑**：agent 任务消耗不可预测，按席包月必然亏钱或被滥用；利润池从「席位」转到「算力 + 企业治理」。

### 6.4 格局分层判断

- **分发量级**：Copilot 5000 万（最大渠道）&gt; Trae 600 万注册 ≈ Codex 800 万活跃 > Claude Code 200 万周活；
- **收入量级**：Cursor $3-4B > Claude Code ~$2.5B ≈ Cognition ~$1.4B run-rate > Copilot ~$1B（估算）&gt; Factory ~$50M；
- **编排层 vs 环境层已分层，市场给编排层更高溢价**：GitHub Agent HQ 证明平台方想做「所有 agent 的任务控制台」；若 40% PR 由 agent 发起属实，开发者工具的环境之争会降维成「**谁的编排层握住任务流**」。

### 6.5 第二梯队：独立编排器/新势力（逐款档案见 §4.2）

这是 2025H2–2026 增长最快的新品类：不碰模型、不碰 prompt，把各家 harness 当可插拔执行引擎，只做舰队管理与监督界面（devtools.sh 编排类目收录 68 个）。点名八款（Orca/T3/Herdr/Rex/Paseo/Delta/Paradev/Cindy）的逐个档案见 §4.2，淘汰规律分析见 §6.6。

**同层其它值得知道的名字**：Vibe Kanban（BloopAI，28.9k★，公司 2026-04-10 关停转社区维护）、Conductor（$22M A 轮，2026-11 被 Meta 收购）、Claude Squad（~8.8k★，tmux+worktree 的 TUI 派）、Emdash（YC W26，已 pivot 云团队产品）、Sculptor（Imbue，Docker 沙箱并行 UI）、Omnara（3.5k★，自托管替代 Claude Managed Agents）、Crystal→Nimbalyst（最早的 Claude Code 并行 GUI，已换代）、Superconductor/Terragon（2026-02 关停）、cmux、CodeAgentSwarm 等。

### 6.6 编排层的三轴分化、两头挤压与淘汰逻辑

**收敛的标准形态**：「BYO harness + git worktree 隔离 + 状态聚合 + 移动/远程监督」。差异化只剩三轴：

1. **runtime 化**：Herdr 常驻会话、Rex 持久终端——解决「合上笔记本 agent 就死」；
2. **端的全覆盖**：Paseo/Orca/T3 的桌面+手机+Web——人在哪审批就在哪；
3. **审查流重构**：Delta 直接把 PR 换成共享线程——走得最远、护城河最厚。

**两头挤压**：编排器赚的是「多 harness 异构」的钱（赌开发者永远混用各家引擎）。但 harness 厂商正把 subagents/agent teams/swarm 内置回本体（Anthropic/OpenAI/Google 三家都在做），而模型层一旦出现明显赢家、开发者收敛到单一 harness，编排层价值即塌缩。

**商业模式先天偏弱**：不产生 token 消耗、用户自带订阅，只能收「编排费」（Conductor $50/mo、Paradev$20/人/月）或「算力费」（云 microVM）。已验证的出路两条：**被收购**（Conductor→Meta）与**做厚成 runtime/基础设施**（Herdr 的「agent 操作系统运行时」叙事）。

**淘汰逻辑已经清晰**（16 个月死了一茬：Vibe Kanban、Terragon、Crystal）：

- **最先死**：纯 GUI 壳——无 runtime、无独占工作流、闭源收费；
- **活下来的三种**：超大分发（T3 靠 YouTube 渠道+89k★、Orca 靠 155k★ OSS 飞轮）、拿了钱做 runtime（Herdr/Paradev/Emdash）、被大厂收编做前沿实验（Delta、Conductor→Meta）；
- **窗口正在关闭**：harness 厂商每多内置一个编排功能，「换个 agent 就得装一个第三方窗口管理器」的需求就少一分。

---

## 七、架构解剖：ADE 到底改了什么

### 7.1 Agent Harness：系统提示词是「运行时拼装的条件编译」

Claude Code 泄露源码的实证拆解（Drew Breunig, 2026-04）显示其系统提示词不是静态文本，而是**固定段 + 环境段 + 条件段**的运行时拼装：

```
固定段    Intro（"You are an interactive agent..."）
          System Rules（工具使用/权限/注入防御/压缩策略）
          Doing Tasks（先读后改、不过度设计、最小改动）
          Executing Actions with Care（按「可逆性×爆炸半径」权衡危险操作）
          Using Your Tools（有专用工具就禁止用 Bash）
环境段    cwd / 平台 / shell / git 状态
条件段    subagent、skills、memory、token budget 各自按开关注入
```

两个关键工程细节：**Cache Boundary Marker**（`__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__`）把稳定段与每轮变化段隔开、专服务 prompt cache 命中率；MCP server 指令因可能变化每轮重算。社区拆解资产：Piebald-AI/claude-code-system-prompts（v2.1.333 全量+token 计数）、VILA-Lab/Dive-into-Claude-Code（v2.1.88 源码级分析，~1,900 个 TS 文件 51 万行）。

**Codex 的答案：harness 是一个库 + 运行时**（官方《Unlocking the Codex harness》）：agent 循环在 Rust 的 `codex-rs/core`（管理线程生命周期/持久化/认证/沙箱化工具执行/MCP+Skills 扩展），对外暴露 **App Server**（双向 JSON-RPC over stdio），三个原语：**Item**（原子类型化 I/O 单元，`started→delta→completed`）、**Turn**（工作单元）、**Thread**（持久会话容器，可 create/resume/**fork**/archive），服务器可反向请求 approval 并暂停回合。社区拆解：~54.9 万行 Rust，含 "Guardian" AI 审批器。官方已把这套方法论命名为 **Harness Engineering**，并提出 "Codex as a platform"——**harness 本身被当成平台产品运营**。

**上下文管理**：auto-compact（逼近 `autoCompactThreshold` 阈值自动摘要替换历史）、`/compact` 可附指令定向保留、Gemini CLI 的 `tokenBudget`+`/compress`、Zed 的 `auto_compact`+摘要播种新线程；源码里约十几种 compaction/offload/summarize 方法——**compaction 已是常规操作而非应急机制**。

**记忆持久化**：CLAUDE.md 层级记忆（`@`-imports + 路径级记忆）；**agents.md 开放标准**（"a README for agents"，自称 6 万+ 开源项目采用，Codex 原生读取）；2025 末 Claude Code v2.1.277 起支持 **AGENTS.md fallback**——指令文件跨厂商收敛。

**任务规划双轨**：TodoWrite（会话内 ephemeral 清单，占工具调用 5-10%——规划被做成可观测的显式动作）× Task/subagents（独立上下文窗口的完整 agent，Markdown+YAML frontmatter 定义，主代理按 description 决定委派；Cursor 用几乎相同格式）。

### 7.2 扩展协议生态：四层协议栈


| 协议               | 扩展什么         | 核心机制                                                                                                           | 状态（2026-12）                               |
| ---------------- | ------------ | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| **MCP**          | 工具/资源        | 2026-07-28 规范（社区称 2.0）：核心协议**无状态化**（server 可水平扩展）、新能力以 extensions 发布、官方 Registry 承担发布/发现                       | SDK 月下载 6.45 亿次；下一版定档 2027-03-30          |
| **Agent Skills** | 程序性知识        | SKILL.md **渐进披露三级加载**：启动只载 frontmatter 的 name/description（\~30-50 token/skill）→ 任务相关载全文 → 按需读参考文件/脚本。官方定位「目录页」 | 27+ agent 支持；anthropics/skills 204k stars |
| **Hooks**        | 确定性控制        | shell 命令挂生命周期事件：PreToolUse（检查入参可 deny，流式中也可拦截）/PostToolUse（自动 format/lint/记录）等                                 | 「用确定性代码兜住概率性模型行为」——prompt 约束做不到的层         |
| **ACP**          | 编辑器↔agent 通信 | Zed 2025-08 推出，"agents 的 LSP"：任何 ACP agent 可嵌入任何 ACP 编辑器                                                       | JetBrains 已采纳                             |


关键判断：**MCP 扩展「工具」，Skills 扩展「程序性知识」，Hooks 提供确定性控制，ACP 解耦编辑器与 agent**——扩展的最终消费者是 LLM，因此接口都是 token 友好且 schema 严格的，而不是传统 IDE 插件的事件回调与 DOM。

### 7.3 权限与安全模型

**沙箱：OS 级原语直接进工具链**：

- Claude Code sandboxed Bash：文件系统读写路径 + 网络域名双限制，覆盖 Bash/PowerShell/Monitor 及子进程；官方称内部使用使**权限弹窗减少 84%**——「把许可问题从事前问询变成事后兜底」。实现：macOS Seatbelt / Linux Landlock+seccomp+bubblewrap。已知边界：沙箱只罩 shell（文件/MCP 工具可能绕过）、仍可读本机凭证、沙箱失败后可无沙箱重试的逃逸口（v2.1.309/325 补了部分强制缺口）。
- Codex 双轴模型：**approval modes**（untrusted/on-request/on-failure/never）× **sandbox modes**（read-only/workspace-write/danger-full-access）。

**权限分级**：Claude Code permission modes（default/acceptEdits/plan/bypassPermissions）+ 企业 managed policy 锁死 + 按工具×路径粒度的 allow/deny 规则。权限系统是**分层 pipeline**（一般规则→allowlist→hook 决策），不是单次检查。

**Prompt injection 是 agent 化后最大的新攻击面**（实证案例已批量出现）：恶意 repo 文件（README/rules）劫持会话窃 API key（Check Point）；间接注入致完全接管（Mozilla）；一条恶意 GitHub issue 劫持 claude-code-action；一周内 7 个 coding agent CVE。防御共识：repo 内容按数据处理 + hooks 硬阻断 + 沙箱限权 + 压缩外传通道。

**企业审计**：OpenTelemetry 为一等审计通道（metrics/事件日志，每个事件带身份属性，可把工具调用、MCP 活动归到人）；Elastic/BlinkOps 已有 SIEM 落地方案。

### 7.4 并行与异步：两种标准并行单元的分化


| 单元              | 代表                                                                                                                                                                                    | 特征               |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| **本地 subagent** | Claude Code Task/subagents（新版默认后台运行）、Zed Worktree Isolation                                                                                                                           | 共享文件系统、快、独立上下文窗口 |
| **云端容器/VM**     | Codex cloud tasks（每任务一个预载 repo 隔离容器，支持 best-of-n 多候选择优）、Cursor background agents（每任务一台 Ubuntu VM，自定义 Docker 镜像，从编辑器/web/Slack/手机派发）、Amp **Orbs**（每 thread 一台远程机器，「发个 prompt 就能合上笔记本」） | 隔离机器、异步、跨设备      |


Amp 的完整体系：Orbs（云电脑）+ Boxes（部署机）+ Puck（agent 协调器）+ Spaces/Portals/macOS Satellites + **shared threads**（「same agent, same threads everywhere」——CLI/桌面/iOS/Android/web 只是 thread 的视图）+ **Oracle**（只读 subagent，由最强前沿模型驱动，供咨询/规划/难题复核）。异步评审流：claude-code-action 挂 GitHub Actions，`@claude` mention 触发 PR 评审；`@codex review` 同理——**PR 成为异步协作的交接界面**。

### 7.5 人机交互范式

- **Plan mode**：只读研究→编号实施计划→可编辑→批准执行。但 Armin Ronacher 展示实际系统提示词证明：**plan mode 是指令级约束而非硬强制**（可被绕过，需 hooks 兜底）。
- **可中断/可回退成为编辑器原语**：Claude Code checkpoints（每次改动前自动存档，双击 Esc 回滚，可只回滚代码/对话/两者）；Zed 消息可编辑重发、Queueing、**Steer**（在下一个 step boundary 注入指令而非等回合结束）；Zed Review Changes（multibuffer diff 逐 hunk 接受/拒绝）。
- **Spec-driven development**：GitHub spec-kit 的 `/specify → /plan → /tasks → /implement → /converge` 流水线 + `/constitution`（项目级原则宪法）——**规格是给 agent 消费的，不再是给人看的死文档**。
- **反馈闭环三层产品化**：用量遥测（OTel/analytics）→ 行为约束（hooks 的 deny 数据）→ 能力回归（terminal-bench 类评测）。研究证明**分数主要由 harness 而非模型决定**（newmind.ai），Artificial Analysis 已引入 harness 维度——**同模型不同 harness 每任务成本差 5.4 倍**。

### 7.6 编辑器层改造：GUI 为 agent 让路

- **Zed multibuffer**：核心抽象 Buffer（单文件，Rope/SumTree）→ MultiBuffer（多文件非连续 excerpt 组成一个可编辑逻辑 buffer，改动经 excerpt 写回原文件）；搜索结果、diff、协作视图全部渲染为 multibuffer，agent 改动审查直接复用该原语。Agent Panel 一等公民：第一方 + 任意 ACP 外部 agent、多线程并发、Worktree Isolation、`@` 引用文件/符号/诊断/skills/线程。
- **Cursor**：agent panel 为默认主界面；代码库检索双轨——语义索引在服务器端（语法分块→embeddings），regex 索引纯本地保新鲜度；新版本宣称不再上传代码建索引。（注：Cursor 已于 2026-06 被 SpaceX/xAI $60B 收购、品牌过渡为 Grok Build，文档体系并入 Grok 域——早前的 docs 重定向观察即此次整合的表现。）
- **Amp**：彻底去 GUI 中心化，多端只是 thread 的视图；产品原则「no backward compatibility, no legacy features」——一切为当前最强 agent 模式让路。

---

## 八、ADE 相对传统 IDE 的 7 个结构性差异

1. **权限与沙箱成为架构基石，而非附件**。传统 IDE 的安全模型只有「进程沙箱+崩溃对话框」；ADE 把 permission modes × sandbox modes 做成每一步工具调用的强制管线，用 OS 原语（Seatbelt/Landlock/seccomp/bubblewrap）兜底——许可从「事前问人」转为「事前分级+事后隔离」（Claude Code 沙箱使弹窗减 84%）。
2. **上下文是受管理的稀缺资源：窗口管理让位于 token 管理**。auto-compact/tokenBudget/渐进披露/记忆分层注入 + 专为 prompt cache 设计的系统提示词分段边界。
3. **配置载体从 settings 变为仓库内自然语言文件**。CLAUDE.md/AGENTS.md/GEMINI.md/SKILL.md 取代部分 settings.json 职能：指令即配置、随 git 版本化、人机双读，且跨厂商收敛。
4. **扩展点从「UI 插件给 widget」变为「协议+工具给模型消费」**。MCP/Skills/ACP/App Server JSON-RPC——接口 token 友好且 schema 严格，不是事件回调和 DOM。
5. **执行单元从「标签页/窗口」变为「线程/任务/子代理」**。subagent、可 fork/resume/share 的 thread、worktree 隔离、容器即任务——并行开发不再靠多人，而是一人编排多个隔离执行体。
6. **工作流异步化、评审界面化**。PR 变成 agent 的交接 API；人从「写代码」移到「派发任务—审 diff—引导重试」。
7. **反馈闭环工程化：harness 本身成为被度量、被迭代的对象**。用量遥测、行为约束反馈、能力回归三层闭环 + hooks 确定性层与 LLM 概率层的显式分工（"deterministic guardrails around a probabilistic core"）。

**核心一句话**：IDE 围绕「人在编辑缓冲区里操作」组织一切；ADE 围绕「一个受权限约束、吃 token 预算、可并行可异步的 agent 循环」组织一切——编辑器、终端、PR、聊天窗全部降格为这个循环的 I/O 视图。

---

## 九、开源生态与标准战争

### 9.1 开源 ADE / agent CLI 全景（2026-12-04 快照）


| 项目                         | Stars\* | License     | 活跃度                  | 定位                                    |
| -------------------------- | ------- | ----------- | -------------------- | ------------------------------------- |
| sst/opencode（已迁 anomalyco） | 230,978 | MIT         | 极活跃                  | 开源 coding agent，client/server 架构、模型无关 |
| anthropics/claude-code     | 158,066 | 无（产品闭源）     | 极活跃（16k open issues） | 事实标准闭源 ADE；仓库仅为 issues/文档载体           |
| openai/codex               | 137,303 | Apache-2.0  | 极活跃                  | 本地 CLI + 桌面 app + 云端并行任务，绑 ChatGPT 订阅 |
| google-gemini/gemini-cli   | 109,586 | Apache-2.0  | 极活跃                  | 免费额度最大；正被收编进 Antigravity 体系           |
| All-Hands-AI/OpenHands     | 94,868  | MIT         | 活跃                   | 平台化 AI-Driven Development             |
| cline/cline                | 72,057  | Apache-2.0  | 活跃                   | SDK / IDE 扩展 / CLI 三形态                |
| block/goose                | 57,296  | Apache-2.0  | 活跃                   | 通用执行 agent（超出代码），MCP 扩展，桌面端           |
| Aider-AI/aider             | 50,364  | Apache-2.0  | **停滞（push 2026-05）** | 经典 AI pair programming（第一代范式遗存）       |
| charmbracelet/crush        | 29,271  | FSL-1.1-MIT | 活跃                   | Charm 风格 TUI agent                    |
| getAsterisk/opcode         | 22,488  | AGPL-3.0    | 降温（push 2026-11-06）  | Claude Code 的 GUI 工具包（原 claudia）      |


\* 2026-12-04 GitHub API 快照。

**四个关键观察**：

1. **史上最快增速梯队**：OpenCode / claude-code(仓库) / codex / gemini-cli 四仓创建时间集中在 2025-04 前后，一年半全部冲上 10 万+ stars——ADE 是 GitHub 历史上增速最快的品类，没有之一。
2. **Aider 的结构性淘汰**：最后提交 2026-05，polyglot 排行榜停在 2025-11-20。第一代「AI 编辑文件、人看 diff」范式在 agent 化浪潮中整体让位——**工具的代际更替以「范式」而非「功能」为单位**。
3. **OpenCode 的信任危机样本**：2026-10-17 Console 被入侵，约 1.4% 用户的 OpenAI/Anthropic/Google API key 泄露并被盗刷（TechCrunch 2026-10-19）；此前还被批静默修复 MCP OAuth RCE（恶意 MCP server 可在 Windows/WSL 登录时执行代码）。开源 ADE 的安全责任边界尚无行业共识。
4. **Google 线收编**：Gemini CLI 正并入 Antigravity（agent-first IDE/CLI 体系），第三方对比文已按「Gemini CLI → Antigravity CLI」表述——大厂把 CLI 视为 ADE 体系的入口组件而非独立产品。

### 9.2 「闭源运行时 + 开放能力格式」的半开放结构

这是 2026 年 ADE 生态最重要的结构性事实：

- **anthropics/skills：204,228 stars**（2025-09-22 创建）——闭源产品的开源周边讨论热度反超产品本身。Agent Skills 规范（`SKILL.md`）2025-12 由 Anthropic 开放为 vendor-neutral 标准（agentskills.io），追踪站口径 **27+ 个 agent 已支持**。
- **skills.sh** 成为社区事实分发渠道（一条命令安装、安装量排行）；claude-plugins.dev 收录 6,000+ 公开 skills；2026 年一项 arXiv 实证研究统计到 **8,351 个插件、2,018 个 marketplace、77,773 次提交**——插件生态已经「npm 化」。
- **MCP**：官方 reference servers 仓库 92,524 stars；官方 Registry 2025-09-08 上线 preview；2026 年跨四大 registry 索引的 server 约 **15,930 个**。NSA 已发布 MCP 安全设计指引，DSN 2026 收录系统性安全分析（arXiv 2510.16558）。
- **社区实践库**：hesreallyhim/awesome-claude-code 59,361 stars。

**判断**：生态收敛为「**运行时锁定，能力层可携带**」——模型绑定无法绕开（Claude Code→Claude、Codex→ChatGPT），但 SKILL.md（27+ agent）与 MCP（开放协议+官方 registry）显著压低了 skills/工具层迁移成本。用户资产沉淀在能力层，这是对供应商锁定的唯一制衡。

---

## 十、评测基准：能力度量正在失灵


| 基准                        | 现状        | 关键事实                                                                                                                          |
| ------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| SWE-bench Verified (500题) | **退役/饱和** | OpenAI 以饱和+污染为由下线；arXiv《Coding Agents Have Converged》证明前两名同解 396/500，已无区分度；100 行的 mini-SWE-agent 即可拿 65%——**harness 权重远大于模型** |
| SWE-bench Pro (Scale AI)  | 接棒者       | 1,865 题、41 个商业级仓库；首发时 frontier 仅 \~23%（公开榜过拟合的实证）；「Pro V2 头部 99.4%」为低可信第三方数据                                                  |
| Terminal-Bench            | 当前最被认可    | Stanford/Laude 维护，迁到 Harbor 框架；TB3.0 最佳 \~34% → 4.0/4.1 头部 \~65-71%（中等可信）；靠快速换代+可更新 verifier 对抗饱和                             |
| Aider polyglot            | **已过时**   | 榜单停在 2025-11-20；现代 agent 不靠 diff 编辑格式取胜                                                                                       |
| LiveBench                 | 转型        | 2.0 转向 contamination-free **长时程**基准                                                                                           |
| METR 时长城                  | 趋势线       | 50% 成功率任务时长 \~7 个月翻倍（2025-03），2026 年后续研究加速至 **\~3.6 个月**                                                                      |


**四个判断**：

1. **公开榜已不能区分头部产品**——分数同解、数据污染、harness 敏感性三者叠加。
2. **「模型分」与「产品分」混淆**是当前评测最大方法论漏洞：同一模型换个 harness 分数差 30+ 个点。
3. **度量重心转向私有内部评测集与真实落地指标**：merge rate、revert rate、incident rate。
4. METR 加速翻倍若成立，2027 年「数天级自治任务」进入可信区间——这是所有 2027 预测的定量锚点。

---

## 十一、企业落地模式

1. **Headless/CI 集成已成标准动作**：`claude -p` + `--output-format stream-json` + `--allowedTools` 白名单；Agent SDK（TS/Python）把 agent loop 嵌入自建系统；社区有完整 GitHub Actions 模板。安全要点：headless 默认无 shell/GitHub 权限，须显式授权。
2. **并行 agent 编排**：git worktree 每任务一棵树 + tmux 多会话是个人级套路；组织级以 **GitHub Agent HQ** 为代表（fleet of agents + mission control，统一指派/追踪/治理多来源 agent）。
3. **「The harness is the product」共识形成**：模型能力趋同后，企业差异化在 runtime 层——权限、遥测、审计、内部评测集。自建路线三分：托管平台 vs 开源 harness vs 完全自研。
4. **行为数据回流**：评测即反馈闭环（Anthropic《Demystifying evals》）；DX AI Measurement Framework、DORA 指标体系成主流度量框架。
5. **Agent-first 公司政策扩散**：Shopify（Lütke 备忘录：AI 是 baseline expectation）、Duolingo、Salesforce（Agentforce + 工程招聘冻结）、Klarna/Box——组织变革先于技术成熟。

---

## 十二、风险与争议

### 12.1 成本黑箱

- 官方口径企业平均 **~$13/开发者/天**；实测更糟：插件+系统提示词在用户输入前就吃掉 ~66k tokens，会话实际成本约 10 倍于直觉；输出价 ~5 倍输入价；1M 上下文 GA 后长会话输入费进一步放大。

### 12.2 代码质量与信任

- GitClear 2.11 亿行分析：**重复率翻倍、重构减半**；GitClear+GitKraken 6.23 亿变更（2023-2026）：**代码复用率降 70%**、churn 从 3.1% 接近翻倍；Cortex 2026 基准：**每 PR 事故 +23.5%**；Gartner 预测 2026 年 75% 企业达到「中度以上 AI 技术债」。

### 12.3 供应链安全（已发生的攻击，非假设）


| 事件                  | 时间             | 机制                                                                        |
| ------------------- | -------------- | ------------------------------------------------------------------------- |
| Nx "s1ngularity"    | 2025-08        | 恶意 postinstall 调用受害者本机 Claude Code/Gemini CLI 扫密外传；4.3M 周下载中 \~1,000+ 受影响 |
| Shai-Hulud npm 蠕虫   | 2025-09 起 5+ 波 | 自复制供应链蠕虫，425-630+ 包、\~26k 仓库，波及 @tanstack 80+ 包并蔓延 PyPI；CISA 警报           |
| OpenCode Console 入侵 | 2026-10        | API key 泄露盗刷（见 §6.1）                                                      |
| MCP/skills 供应链      | 持续             | NSA 指引 + DSN 2026 论文点名；8,351 插件/2,018 marketplace 的审计基础设施几乎空白             |


**攻击者已把本机 agent 当作攻击面与侦察工具**——防御侧投入与攻击演化速度严重不对称。

### 12.4 对初级工程师的冲击

- 入门级 tech 岗 2024 年 -46%，有数据集预计 2026 底 -53%（方法论存疑、学界证据混合）；AI 面试工具已接管筛查环节。

### 12.5 锁定结构

- 「运行时锁定 + 能力层开放」：模型绑定无法绕开；但 SKILL.md 与 MCP 让 skills/工具资产可携带——社区明确以「写一次、处处运行」作为反锁定卖点。

---

## 十三、趋势判断与 2027 展望

### 13.1 头部判断（注意：与已饱和的基准同源）

- Dario Amodei：2027 年软件工程「完全自动化」、~0.01% 工程师手写代码；2026-01 称 6-12 个月内 AI 可替代软件工程师。
- Boris Cherny（Claude Code 创造者）：「编码已被解决」，Anthropic 80-90% 代码由 Claude 写。
- Karpathy + Cherny + Brockman（Sequoia AI Ascent 2026）共识 "coding is solved"，但 **Karpathy 强调人类留在验证/监督位**。

### 13.2 官方路线图信号

- Anthropic《2026 Agentic Coding Trends Report》八大趋势：multi-agent 协作团队（人做监督）、长时程 agent、**agentic quality control（AI 审 AI）成标配**、agent 化外溢到非工程职能。
- 产品动作：Claude Cowork（2026-01）→ 与 Claude Chat 合并为 AI superapp（2026-09）；AWS AI Factories 支持本地部署 + Claude Managed Agents。
- **环境即产品**：RL environments 成为独立品类与「新 scaling law」——「environment is no longer a passive test harness. It is a data engine」（arXiv 2511.09586）；Mechanize、Mercor、Prime Intellect、Surge 等新玩家卡位训练/验证环境层。

### 13.3 三个被低估的方向

1. **Harness/评测层作为企业核心资产**：权限/遥测/内部评测集 + 行为数据回流微调——护城河远高于公众讨论热度。
2. **验证层（hooks、generator-verifier、AI 审 AI）**：质量数据（GitClear/Cortex）说明瓶颈不在「写」而在「验」，但产品化和讨论量严重不足。
3. **Agent 工具链供应链安全**：攻击已实战化，防御基础设施几乎空白——不对称本身就是机会。

### 13.4 三个被高估的方向

1. **「2027 全自动化/编码已解决」叙事**：预测与已饱和基准同源，落地数据反向（复用率 -70%、churn 翻倍、SWE-bench Pro 首发 frontier 仅 ~23%）——市场把演示能力外推成了交付能力。
2. **Multi-agent 编排作为默认生产力模式**：社区实证一致——绝大多数任务单 agent 更优；multi-agent 有明确触发条件与 8 类典型失败模式（agent 间噪音、token 放大、上下文不一致）。
3. **超长上下文（1M tokens）路线**：生态实际演化方向相反——compaction、subagent 上下文隔离、SKILL.md 渐进披露，即在「更小」而非「更大」的上下文里做工程；1M 窗口的隐藏开销说明它更多是定价与营销事件。

---

## 十四、对个人工作流的启示

（面向个人开发者与小团队，含中国环境选型）

1. **工具栈采用「harness + 编排器」两层组合**：执行引擎用 ZCode/Claude Code（吃订阅），监督台可试用开源编排器（T3/Orca/Paseo 三选一起步：T3 最简单、Orca 舰队能力最强、Paseo 端覆盖最全）；重度并行时关注 **Rex**（持久终端，会话不死是并行 agent 的真刚需）。编排器全开源/免费，试错成本低，但要有「harness 内置后随时弃用」的预期——不要在编排层沉淀工作流资产。
2. **skill 资产是唯一可靠的可携带层**：SKILL.md 已是 27+ agent 的事实标准（含 OpenAI 采纳）。把自己沉淀的方法论（调研、评测、发布流水线等）写成符合 agentskills.io 规范的 SKILL.md（frontmatter 元数据 + 渐进披露结构），做到「写一次、处处运行」——这是对供应商锁定的唯一制衡。
3. **最值得补的一块是验证层**：质量数据（GitClear 复用率 -70%、Cortex 每 PR 事故 +23.5%）指向同一结论——瓶颈不在「写」而在「验」。给自己的 agent 流水线加 hooks 质量门禁（PreToolUse deny + PostToolUse lint/validate→fix→retry）+ 小型私有回归集（以 merge/revert 率而非榜单分数度量），成本极低、符合 Anthropic 官方「agentic quality control 成标配」的趋势判断。
4. **安全底线三条**：repo/网页内容一律按不可信数据处理（prompt injection 已实战化）；安装 skill/MCP 前查来源（8,351 插件的审计基础设施几乎空白）；API key 与 agent 环境隔离（OpenCode/Nx 事件的教训）。
5. **观察哨清单**（判断 ADE 下一步演化的五个信号）：① harness 厂商内置编排的节奏（Claude Code agent teams / Antigravity swarm）；② Delta 共享线程能否真的替代 PR（Zed 自用 570 变更是第一个样本）；③ METR 时长城是否维持 ~3.6 个月翻倍；④ skills.sh 安装量品类结构变化（research 已第一，下一个刚需品类是什么）；⑤ Cursor→Grok Build 并购整合的实际成效（$60B 对价能否转化为 xAI 的开发者入口）。
6. **一句话**：个人开发者的最优策略不是选边（终端派/GUI 派/大厂/独立），而是**把资产沉淀在可携带的能力层（skills/AGENTS.md/hooks/评测集），把界面当消耗品随时换**。

---

## 附：主要来源（按主题分组，均为调研期实读）

**术语与概念**：warp.dev/blog/reimagining-coding-agentic-development-environment（2025-06-24）· ampcode.com（2026-11 抓取）· sourcegraph.com/blog/revenge-of-the-junior-developer（2025-03）· zed.dev/blog/death-of-the-ide（2025-08）· augmentcode.com（Agentic IDE vs ADE 对照）· github.com/kyrolabs/awesome-ade · agentsroom.dev/agentic-ide

**市场与商业**：macrumors.com（2026-04-15 Claude Code 桌面版）· openai.com/index/codex-for-knowledge-work · thenewstack.io（GPT-5.6 Codex 用户激增、JetBrains Air、Zed Delta）· antigravity.google/blog · developers.googleblog.com（Gemini CLI→Antigravity 迁移）· ampcode.com/news/free-agent（2026-09-13）· blog.jetbrains.com（Air 体系、2026-09-22/2026-11）· blog.github.com（Agent HQ）· cursor.com/docs（X Subscription、定价）· devin.ai/blog（Windsurf pricing）· docs.z.ai / zcode.z.ai（GLM Coding Plan 积分制）· blog.jetbrains.com/research/2026/08（采用率调查）· finance.yahoo.com（Amodei 2026-01 表态）

**独立编排器层**：github.com/pingdotgg/t3code · t3.codes · github.com/stablyai/orca · orca.dev/bots · github.com/getpaseo/paseo · paseo.sh · github.com/herdrdev/herdr · herdr.dev · mindstudio.ai（Rex/Hashimoto）· zed.dev/blog/delta-public-beta（2026-09-16）· github.com/paradevai/paradev · paradev.com · github.com/makecindy/cindy · cindy.app · devtools.sh/categories/orchestration（68 个编排工具）· vibekanban.com/blog/shutdown · conductor.build（Meta 收购公告）· producthunt.com/products/axel-3

**产品档案（§四/§五 专项）**：reuters.com（SpaceX $60B 收购 Anysphere，2026-06-16）· x.ai/news/x-subscription · zcode.z.ai/en/docs/welcome · z.ai/blog/glm-5.4 · venturebeat.com（GLM-5.4 Loop Transformer）· antigravity.google（docs/pricing/blog，含 Alphabet 2026 Q2 财报 WAU 口径）· ampcode.com（pricing/docs：spaces/boxes/oracle；news/free-agent）· sourcegraph.com/blog（Amp 独立公告，2025-12-02）· warp.dev（pricing + blog：reimagining-coding-agentic-development-environment、the-factory-stack、factory-blueprints、introducing-the-warp-agent-cli）· github.com/warpdotdev/warp/discussions/9240（开源公告）· jetbrains.com/air · jetbrains.com/store/ai · openai.com/index/introducing-the-codex-app（2026-02-02）· openai.com/index/codex-for-almost-everything（2026-04-16）· venturebeat.com（Claude Code 桌面重构 + Routines，2026-04-14）· code.claude.com/docs/en/desktop

**架构解剖**：dbreunig.com（How Claude Code Builds a System Prompt，2026-04）· github.com/Piebald-AI/claude-code-system-prompts · github.com/VILA-Lab/Dive-into-Claude-Code · openai.com/index/unlocking-the-codex-harness · developers.openai.com/blog/codex-as-a-platform · openai.com/index/harness-engineering · code.claude.com/docs（context-window/sandboxing/permission-modes/hooks/sub-agents/monitoring-usage）· anthropic.com/research（claude-code-sandboxing、equipping-agents-with-agent-skills）· agentskills.io/specification · modelcontextprotocol.io（2026-07-28 规范 changelog/roadmap）· zed.dev/acp · agentclientprotocol.com · lucumr.pocoo.org/2025/12/17/what-is-plan-mode · github.com/github/spec-kit · zed.dev/docs（multibuffers、agent-panel）· ampcode.com/docs（Orbs/Boxes/Puck/Oracle）· newmind.ai/research/harness-bench（harness 决定分数）

**开源生态与评测**：GitHub API 实读（opencode/claude-code/codex/gemini-cli/goose/crush/aider 等仓库，2026-12-04）· techcrunch.com（2026-10-19 OpenCode 入侵）· cisa.gov（Shai-Hulud 警报）· nx.dev（s1ngularity 报告）· swebench.com · tbench.ai · livebench.ai · metr.org（时长城研究）· arXiv 2609.17394（Coding Agents Have Converged）· arXiv 2510.16558（MCP 安全分析）· arXiv 2511.09586（RL environments 综述）· gitclear/GitKraken（6.23 亿变更质量分析）· getdx.com · datadoghq.com（AI 时代度量）