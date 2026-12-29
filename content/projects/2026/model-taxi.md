---
title: "打模 ModelTaxi"
date: 2026-12-06T21:00:00+08:00
icon: "🚢"
description: "像打车一样，叫到适合你的 AI 订阅——开源 AI 大模型订阅指南站"
status: "active"
github: "skyseraph/model_taxi"
demo: ""
categories: ["开源", "AI Native"]
draft: false
---

# 打模：像打车一样，叫到适合你的 AI 订阅

> 打模一下，订阅到手。
>
> GitHub 仓库：<https://github.com/skyseraph/model_taxi>
> 全文约 3200 字 · 阅读约 8 分钟 · 所有截图来自真实运行的站点

![打模 · 首页沉浸船队视图](/images/projects/2026/model-taxi/home-fleet.png)

## 一、订阅一个 AI，为什么这么难？

2026 年了，几乎每个用电脑工作的人都要回答一个问题：**到底订阅哪家的 AI？**

这个问题比「叫个车去机场」复杂得多：

- **选择焦虑**。OpenAI 的 ChatGPT 分成了 Go / Plus / Pro 三层，Pro 又拆出 $100、$200、$500 三档；Google 把 Gemini 塞进了 Google One 的 AI Plus / Pro / Ultra；Anthropic 的 Claude 有 Pro 和 Max 5x / 20x；国内豆包、通义、Kimi、GLM 各自推出 19 元到 500 元不等的会员。**光是记清楚这些档位，就是一份功课。**
- **渠道迷宫**。同一家服务，官网直订、App Store 内购、Google Play 内购的账单体系互不相通；取消入口各在一处；家庭共享、学生认证、地区定价又各自叠加一层变量。
- **促销迷雾**。2026 年黑五，Google AI 订阅年付打到 5 折，而 ChatGPT Plus 和 Claude Pro 一分没降——这件事，多数人是在错过之后才知道的。
- **权益黑盒**。付了钱，权益到底到没到账？模型高级了、容量变大了、续费日期是哪天？每一个都值得核对，但没人告诉你怎么核对。

我们做了一个开源项目来回答这个问题，它的名字叫**打模**——像打车一样，说出你的需求，叫到适合你的 AI 订阅。

## 二、打模是什么

**打模是一个开源的 AI 大模型订阅指南站**，把 OpenAI、Google、Anthropic 和国内头部（豆包 / 通义 / Kimi / GLM）的订阅渠道，整理成一条条可执行的「**航线**」。每条航线包含：分步指引、官方入口、限制与注意事项、核验方法，以及踩坑提醒。

它不是一个比价网站，也不是导购链接合集。它是一个**完整的全栈产品**：

- 沉浸式航海风格前端（React 19 SPA）：首页是一片黄昏海面，每艘船代表一条航线；
- FastAPI 后端 + MCP（Streamable HTTP）服务：9 个工具，可以接入 Claude Code、Codex 等 AI 工具；
- 一个可安装到本地 Agent 的技能包（ai-subscribe）：让 AI 助手按你的情况推荐航线、核验权益；
- 社区众包机制：匿名分享实测结果，经审核后进入航线库。

目前收录 **14 条航线**：OpenAI 3 条、Google 5 条、Anthropic 2 条、国内头部 4 条。

## 三、先看长什么样

### 首页：一片海，一支船队

打开站点，不是一排冷冰冰的卡片，而是一片黄昏海面。每艘船是一条航线，船型各不相同——三桅帆船是黑五抢订航线，邮轮是官网直订，货船是 Play 订阅管理，拖船是教育优惠。

![首页沉浸船队视图](/images/projects/2026/model-taxi/home-fleet.png)

底部有一句话输入框：「**说出手机和付款方式，合适的船会靠过来**」。输入「安卓手机，有招行 Visa」，符合条件的船会亮起来，其余的船变暗。也可以用底部的筛选按钮按设备、渠道、厂商精确过滤。

每艘船下面挂着一张状态卡：厂商徽标、在航（绿点）或预警（橙点）、以及**真实的近 30 天「有帮助」票数**——这些数字来自社区匿名分享，不是刷出来的。

### 列表视图：认真比较

偏好列表形态的用户可以一键切换到列表视图：按设备、付款方式、厂商三个维度筛选，两列卡片带近 30 天开通进度条。

![列表视图](/images/projects/2026/model-taxi/home-list.png)

### 方法页：把订阅拆成一步一步

点进任何一条航线，都会看到结构化的一致呈现：双模式切换（「我自己来」/「交给 Agent」）、「先备好」清单、金色「开始，共 N 步」按钮、底部「启航准备 → 1…N → 抵达」的站点导航条。

以黑五抢订航线为例——这是站里内容最扎实的一条：

![黑五抢订航线方法页](/images/projects/2026/model-taxi/method-blackfriday.png)

它的「航程速览」直接给出 2026 年的实测结论：**AI Pro 年付最高 5 折（约 $99.99 首年，老用户升级），新用户约 6 折（$119.99 首年），促销窗口新用户 11/27 起**——这些数字有可靠来源（Forbes、Android Police、Slickdeals），在数据里逐条标注了来源链接。同时它也诚实告诉你：**促销价仅限首年，续费恢复 $199.99/年**，并给出了核验方法（下单页价格核对、首期账单核对、订阅管理页确认续费价格）和踩坑提醒。

### 社区：两下点击，帮到后面的人

![港口社区](/images/projects/2026/model-taxi/community.png)

社区页只有三个卡片：选航线、选结果、匿名提交。不用注册、不用写字，点两下就能把「走通了 / 被拒了 / 卡住了」回传给站点。统计按「每人每条航线只算最近一次」，不冒充成功率。

### 沉船档案：失效航线的归宿

![沉船档案](/images/projects/2026/model-taxi/archive.png)

渠道关闭、官方策略终止、多次实测失败的航线，经编辑确认后会「沉入」这片深海，而不是悄悄留在列表里误导人。

## 四、四个设计决定，是我们最在意的

### 1. 诚实的内容分级，不做「幻觉指南」

AI 领域的信息天然易腐：价格每季度都可能调、促销每年都是新的。所以打模的数据模型里有一套分级机制：

- **已核实**的事实（`verify_needed: false`）：必须附带 `source`（可打开的公开页面）和 `verified_at`（核实日期）。比如「Google AI Pro $19.99/月」的来源是 Google One 官方方案页，「黑五年付 5 折」的来源是 Forbes 与 Android Police 的报道。
- **待核实**（`verify_needed: true`）：一律如实标注，并在航线里写明「核实方式」（去哪个页面、看什么）。

自动化测试（pytest 22 个用例）会强制校验：**凡是标了已核实却没有来源的条目，测试直接失败。** 我们还专门为内容时效写了流程文档（季度复检、黑五年度更新、新产品查证触发条件）——比如「Google Neo」，检索不到官方来源，就没有写入航线，只在数据里记录了查证过程。

### 2. 四厂商 × 14 条航线的矩阵

![四厂商航线一览](/images/projects/2026/model-taxi/vendor-matrix.svg)

每条航线的渠道是**可组合的结构**：黑五航线同时挂「黑色星期五」和「网络星期一」两个渠道段，官网直订航线组合「直订 + 地区差价」。每个渠道段都有统一字段：活动时间窗口、优惠内容、官方入口、限制与注意事项、核验方式。MCP 的 `find_methods` 支持按厂商（openai / google / anthropic / domestic）、渠道、设备过滤，`vendor` 参数一个词就能切换。

顺带一提：**DeepSeek 目前没有 C 端会员制**（免费 + 低价 API 策略），我们如实标注而不是硬造一条航线。搜索不到官方来源的「Google Neo」也没有写入。

### 3. Agent 技能包：让 AI 帮你核验订阅

这是打模最有意思的部分。`ai-subscribe` 技能包（SKILL.md + 4 张厂商核验卡 + 3 个脚本）可以装进 Claude Code / Codex 等 AI 工具，让助手做这些事：

- 按「厂商 × 意图」分流你的问题（选方案 / 准备账号 / 查已有订阅 / 查失败 / 核实权益）；
- 通过 MCP 调用 `find_methods(vendor="openai")` 这样的工具检索航线；
- 引导你运行两个只读脚本：`probe_subscription.py --vendor openai`（打开官方页核对订阅状态，输出结构化 JSON）和 `verify_entitlement.py --vendor anthropic`（逐项确认权益到账，输出核对清单）；
- 最后用 `share_result.py --vendor google --outcome success` 把实测回传给社区（默认只预览，`--send` 才提交）。

脚本全部只用 Python 标准库，不触网（除分享发送外）、不写库、不自动点击。三条安全红线写死在 SKILL.md 里：**不代付、不索取卡号或验证码、支付与账号安全页一律由用户本人操作。**

![产品架构](/images/projects/2026/model-taxi/architecture.svg)

### 4. MCP 集成：AI 工具的一等公民

后端挂载了 9 个 MCP 工具的 Streamable HTTP 服务。任何支持 MCP 的客户端，把 `{"mcpServers":{"google-model-sub-guide":{"url":"http://127.0.0.1:8000/mcp"}}}` 加进配置即可。工具覆盖完整闭环：`find_methods` / `get_method` 检索，`share_result` 匿名回传，`propose_revision`（需管理员发放的令牌）提交修订，`vote_helpful`（邮箱 challenge 防刷）点赞，`flag_issue` 反馈问题，`diagnose_probe` 解释页面探针结果。

## 五、快速上手

三步把整站跑起来（需要 Python 3.11+ 与 Node 20+）：

```sh
# 1. 后端（FastAPI + MCP，端口 8000）
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn server.app:app --host 127.0.0.1 --port 8000

# 2. 前端（Vite 开发服务器，端口 5173，/api 与 /mcp 自动反代）
cd frontend && npm install && npm run dev

# 3. 测试（22 个用例）
pytest server/tests -v
```

打开 <http://localhost:5173>，你会看到和本文截图一模一样的站点。生产部署两条路线（VPS 全站 / Pages + 免费后端）的完整 checklist 与权衡对比，见仓库里的 `docs/DEPLOYMENT.md` 与 `docs/DEPLOY_GITHUB.md`。

## 六、社区与贡献

打模的航线库靠社区保持鲜活：

- **匿名分享**：社区页点两下（选航线、选结果），或让 AI 工具调用分享接口，不用注册。
- **贡献新航线 / 修订**：提交后进入待审队列，管理员在后台 moderation 审核后才对外展示。
- **问题反馈**：页面改版、步骤失效，一条 `flag_issue` 直达。
- **隐私边界**：分享接口只接受航线、结论、方案名、支付方式大类、系统版本、步骤这几个字段；账号、卡号、验证码、交易号一律不收。

每个新事实进入数据前都要过同一道门：有来源才能标「已核实」，pytest 会替你把关。

## 七、接下来做什么

按优先级排的路线图：

1. **核心价格事实的实付核实**：Kimi 会员精确价格、OpenAI Go 档地区可用性、Anthropic 移动端内购——这些条目已标「待核实」并写明核实方式。
2. **真实 LLM 接入**：对话接口已预留（`LLM_API_KEY` / `LLM_BASE_URL`），接上后 AI 领航员从演示模式变真模式。
3. **内容扩展**：各家 618 / 双11 促销惯例、更多国内厂商。
4. **邮件 challenge**：目前「有帮助」投票需要邮箱验证但尚未接入邮件服务（如实提示「未开放」）。

## 八、来打模一下

如果你也曾对着 ChatGPT、Gemini、Claude、豆包的定价页发呆，如果你踩过「促销价只在首年」的坑，如果你想让 AI 助手替你把订阅这件事办明白——欢迎上船。

- ⭐ 给项目一个 Star：<https://github.com/skyseraph/model_taxi>
- 🚢 打开站点，从船队里挑一条航线
- 🧰 装上 ai-subscribe 技能包，让你的 AI 学会带路
- ✍️ 把你的实测分享出来，两下点击，帮到后面的人

**打模一下，订阅到手。**

---

*打模是独立的开源项目，与 OpenAI、Google、Anthropic 及各家国内厂商均无隶属关系。所有价格与活动以官方页面实时展示为准。*
