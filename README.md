# @poteto AI 使用技巧持续整理

这份文档整理了 [@poteto](https://x.com/poteto) 在 X 上发布的 AI 与 Agent 使用技巧。内容来自她本人的帖子、回复和长文，主要为简体中文总结，并保留原帖链接。日期均按 MST（America/Denver）计算。

## 文档信息

| 项目 | 内容 |
|---|---|
| 来源账号 | [@poteto](https://x.com/poteto) / lauren |
| X user_id | 2832427459 |
| 最后更新日期 | 2027-01-02 |
| 已覆盖的最新帖 ID | 2139435943148859435（2027-01-02 11:57 MST） |
| 收录条数 | 60 条 |

## 目录

- [高频心法速查表](#高频心法速查表)
- [验证与形式化（11 条）](#验证与形式化11-条)
  - [V1 · 先让 Agent 能验证自己的工作](#v1--先让-agent-能验证自己的工作)
  - [V2 · 用 /create-verification-skill 建验证技能和功能地图](#v2--用-create-verification-skill-建验证技能和功能地图)
  - [V3 · 验证技能优先做成 CLI 工具，而不是只写 Markdown](#v3--验证技能优先做成-cli-工具而不是只写-markdown)
  - [V4 · 并行优先用云端 Agent，而不是 worktree](#v4--并行优先用云端-agent而不是-worktree)
  - [V5 · 用验证 swarm 对 PR 做 fuzz](#v5--用验证-swarm-对-pr-做-fuzz)
  - [V6 · 把验证技能接进例行任务，自动复现用户反馈](#v6--把验证技能接进例行任务自动复现用户反馈)
  - [V7 · 抽象的对抗式评审大多浪费 token](#v7--抽象的对抗式评审大多浪费-token)
  - [V8 · 用 /create-formal-verification-skill 为子系统建形式化规约](#v8--用-create-formal-verification-skill-为子系统建形式化规约)
  - [V9 · 用 /statechart 缩小审查面](#v9--用-statechart-缩小审查面)
  - [V10 · 分层叠加：约束、实证验证、形式验证](#v10--分层叠加约束实证验证形式验证)
  - [V11 · 游戏项目里的验证实践清单](#v11--游戏项目里的验证实践清单)
- [代码库与左移（12 条）](#代码库与左移12-条)
  - [C1 · 有机架构：最好的规则写在代码里](#c1--有机架构最好的规则写在代码里)
  - [C2 · 代码库就是 Agent 的记忆](#c2--代码库就是-agent-的记忆)
  - [C3 · 纠正 Agent 时，让它“左移”（shift left）](#c3--纠正-agent-时让它左移shift-left)
  - [C4 · 用 /correct 把反复纠正变成架构、类型和检查](#c4--用-correct-把反复纠正变成架构类型和检查)
  - [C5 · 信任的倒金字塔：把力气放在代码库改进上](#c5--信任的倒金字塔把力气放在代码库改进上)
  - [C6 · 面向 Agent 的非结构化文字可能是负担，要用 eval 证明](#c6--面向-agent-的非结构化文字可能是负担要用-eval-证明)
  - [C7 · 审计并删减 Agent 文字的完整提示词](#c7--审计并删减-agent-文字的完整提示词)
  - [C8 · 删掉大部分代码注释，用 /no-comments 清理](#c8--删掉大部分代码注释用-no-comments-清理)
  - [C9 · 慎用“最小改动”式的快速修补](#c9--慎用最小改动式的快速修补)
  - [C10 · 确定性护栏比大量规则和技能更省 token](#c10--确定性护栏比大量规则和技能更省-token)
  - [C11 · 七层清单：把 Agent 判断推进到确定性](#c11--七层清单把-agent-判断推进到确定性)
  - [C12 · 只保留三个基础技能：原则、目标、实证研究](#c12--只保留三个基础技能原则目标实证研究)
- [提示词与表达（13 条）](#提示词与表达13-条)
  - [P1 · 间接提示：让 Agent 用自己的话复述问题](#p1--间接提示让-agent-用自己的话复述问题)
  - [P2 · /in-your-own-words 确认目标一致](#p2--in-your-own-words-确认目标一致)
  - [P3 · 缺少词汇时用 /sharpen，再用复述确认](#p3--缺少词汇时用-sharpen再用复述确认)
  - [P4 · /reframe 帮你表达已知但说不清的需求](#p4--reframe-帮你表达已知但说不清的需求)
  - [P5 · 多学词汇：只能要求你能想象的东西](#p5--多学词汇只能要求你能想象的东西)
  - [P6 · 提示词可以“异想天开”一点](#p6--提示词可以异想天开一点)
  - [P7 · 在提示词里加入“empirically”](#p7--在提示词里加入empirically)
  - [P8 · 并行生成多个版本，保留最好的](#p8--并行生成多个版本保留最好的)
  - [P9 · 拥抱“slop”：用随机原型制造多样性](#p9--拥抱slop用随机原型制造多样性)
  - [P10 · 别把提示词写得过于具体](#p10--别把提示词写得过于具体)
  - [P11 · 写作即思考，词汇是与 Agent 的接口](#p11--写作即思考词汇是与-agent-的接口)
  - [P12 · 用高风险追问测试 Agent 对建议的把握度](#p12--用高风险追问测试-agent-对建议的把握度)
  - [P13 · 用“拒绝拐杖、逼近物理极限”的性能优化提示词](#p13--用拒绝拐杖逼近物理极限的性能优化提示词)
- [规划、架构与评审（11 条）](#规划架构与评审11-条)
  - [A1 · 用 /teach、/how、/why、/recall 建立心智模型](#a1--用-teachhowwhyrecall-建立心智模型)
  - [A2 · README 驱动开发：先写使用教程再实现](#a2--readme-驱动开发先写使用教程再实现)
  - [A3 · 用原型做规划：用代码回答问题](#a3--用原型做规划用代码回答问题)
  - [A4 · /architect 的分阶段设计](#a4--architect-的分阶段设计)
  - [A5 · 不要对抗式审查抽象计划](#a5--不要对抗式审查抽象计划)
  - [A6 · 多阶段计划：每项任务都围绕证明和验证](#a6--多阶段计划每项任务都围绕证明和验证)
  - [A7 · pstack 工程原则：让 Agent 说明决策依据](#a7--pstack-工程原则让-agent-说明决策依据)
  - [A8 · pstack 上手：按预算配置，只在需要严谨时启用](#a8--pstack-上手按预算配置只在需要严谨时启用)
  - [A9 · 多个并行项目时，用 /bro 快速补课](#a9--多个并行项目时用-bro-快速补课)
  - [A10 · 定期找出仍需人工审查的瓶颈](#a10--定期找出仍需人工审查的瓶颈)
  - [A11 · Grok 5 游戏开发：先做出好玩的玩法，再提升画面](#a11--grok-5-游戏开发先做出好玩的玩法再提升画面)
- [Bot 协作与自动化（13 条）](#bot-协作与自动化13-条)
  - [B1 · 先接好常用应用，先用一个 Bot](#b1--先接好常用应用先用一个-bot)
  - [B2 · 创建高质量 Bot 的做法](#b2--创建高质量-bot-的做法)
  - [B3 · 例行任务、脚本化与像管理者一样思考](#b3--例行任务脚本化与像管理者一样思考)
  - [B4 · 把定时例行任务改成事件触发](#b4--把定时例行任务改成事件触发)
  - [B5 · 自动化从目标开始，不要把流程当目标](#b5--自动化从目标开始不要把流程当目标)
  - [B6 · 用语音脑暴交代流程，先规划再执行](#b6--用语音脑暴交代流程先规划再执行)
  - [B7 · 教 Bot 你做判断的方式，并让它自我改进](#b7--教-bot-你做判断的方式并让它自我改进)
  - [B8 · 语音口述十分钟，像给新员工做入职](#b8--语音口述十分钟像给新员工做入职)
  - [B9 · 第一英里与最后一英里，以及一个日常闭环](#b9--第一英里与最后一英里以及一个日常闭环)
  - [B10 · 用两个团队 Bot 自动化发布和 QA](#b10--用两个团队-bot-自动化发布和-qa)
  - [B11 · 多人协作的 multiplayer 项目](#b11--多人协作的-multiplayer-项目)
  - [B12 · 用例行任务为“外层循环”收集上下文](#b12--用例行任务为外层循环收集上下文)
  - [B13 · 推理模式分级路由：默认 medium，并让 Projects 协调者按规则派发](#b13--推理模式分级路由默认-medium并让-projects-协调者按规则派发)
- [主要来源](#主要来源)

## 高频心法速查表

| 遇到的情况 | 她的做法 | 条目 |
|---|---|---|
| 发现自己在纠正 Agent | 让它 shift left，把检查前移成测试、类型或 lint | [C3](#c3--纠正-agent-时让它左移shift-left) |
| 同类错误反复出现 | 用 /correct 找模式，改架构、类型和检查 | [C4](#c4--用-correct-把反复纠正变成架构类型和检查) |
| Agent 说“已完成” | 要求实证验证，并给出视频、截图或运行结果 | [V1](#v1--先让-agent-能验证自己的工作) |
| 任务开始前 | 让 Agent 用自己的话复述目标和问题 | [P2](#p2--in-your-own-words-确认目标一致) |
| 说不清自己想要什么 | 承认缺少词汇，用 /sharpen 或 /reframe | [P3](#p3--缺少词汇时用-sharpen再用复述确认) |
| 仓库里规则和文档很多 | 审计非结构化文字，用盲评 eval 决定删留 | [C7](#c7--审计并删减-agent-文字的完整提示词) |
| 准备接受第一个设计 | 先做多个原型，用代码回答未决问题 | [A3](#a3--用原型做规划用代码回答问题) |
| 回到一个并行项目 | 用 /bro 获取进展摘要和待决事项 | [A9](#a9--多个并行项目时用-bro-快速补课) |
| 把一项工作交给 Bot | 先明确目标，再用语音交代流程并要求复述 | [B5](#b5--自动化从目标开始不要把流程当目标) |
| 例行任务频繁空跑 | 改成事件触发，或降低频率并过滤事件 | [B4](#b4--把定时例行任务改成事件触发) |

## 验证与形式化（11 条）

### V1 · 先让 Agent 能验证自己的工作

**技巧要点：** 验证是最基础的 Agent 循环：让 Agent 像真实用户一样运行、操作产物来检查自己的工作。她认为如果 Agent 不能验证自己的工作，人就会一直成为瓶颈。

**具体怎么做：**

1. 给 Agent 一条能实际运行代码的路径（CLI、API、UI 都可以）
2. 要求它产出证明：工作正确、符合你的意图、并且比读整个 PR 更容易审查，UI 工作通常是视频或截图
3. 注意她的保留：并非所有领域都容易验证，验证只是近似，仍可能出错

- **适用场景：** 刚开始让 Agent 自主完成任务时；想减少人工逐行审查时
- **发布日期：** 2026-10-12（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2109436202554372476](https://x.com/poteto/status/2109436202554372476)

### V2 · 用 /create-verification-skill 建验证技能和功能地图

**技巧要点：** pstack 的 /create-verification-skill 会生成一个教 Agent 运行、操控和调试你的应用的技能，并附带“功能地图”（Feature Map）：列出应用所有功能以及从用户视角如何到达。

**具体怎么做：**

1. 运行 /create-verification-skill 生成验证技能（示例常叫 /control-app）
2. 功能地图放在 references/features 目录，README 是总览
3. 每天用 /maintain-verification-skill 更新功能地图，因为它很快会过时
4. 她把验证技能视为团队的关键基础设施

- **适用场景：** 为某个应用建立可复用的验证能力；团队多人（含非工程师）都在让 Agent 改代码时
- **发布日期：** 2026-07-30（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2082874054483255805](https://x.com/poteto/status/2082874054483255805)

### V3 · 验证技能优先做成 CLI 工具，而不是只写 Markdown

**技巧要点：** pstack 指南 Pt.1：遵循“Build the Lever”原则，给 Agent 工具而不是只给文字。做一个小而 Agent 友好的 CLI 来脚本化应用的交互与调试，更省 token，也更可复现。

**具体怎么做：**

1. 让 CLI 易于组合（深模块）
2. 有破坏性副作用的命令提供 --dry-run
3. 用子命令逐步暴露功能
4. 错误信息要说明 Agent 应该怎么做，提供丰富的 --help，输出机器可读（如 JSON）
5. 同时想好开发数据库种子、测试账号、一致的开发环境启动方式

- **适用场景：** 搭建或改进验证技能时；Agent 每次都临时写脚本去点界面时
- **发布日期：** 2026-08-31（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 1》
- **原帖：** [https://x.com/poteto/status/2094457600259842065](https://x.com/poteto/status/2094457600259842065)

### V4 · 并行优先用云端 Agent，而不是 worktree

**技巧要点：** 指南 Pt.1 建议不要为并行而加 worktree：它占用本机存储和资源。云端 Agent 有自己的电脑，能装依赖、运行应用、录视频截图，首次构建后有快照，后续启动快。

**具体怎么做：**

1. 先把开发体验做好，再配置云端 Agent 环境
2. 在 Grok Bot 中让 Bot 派生云端 Agent 去做具体编码，Bot 自己当协调者，保持上下文干净

- **适用场景：** 想同时跑多个 Agent；本机资源被 worktree 占满时
- **发布日期：** 2026-08-31（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 1》
- **原帖：** [https://x.com/poteto/status/2094457600259842065](https://x.com/poteto/status/2094457600259842065)

### V5 · 用验证 swarm 对 PR 做 fuzz

**技巧要点：** 云端 Agent 让她能大规模编排各自拥有电脑的 Agent。她建议对每一叠 PR 派生验证 /swarm 去“fuzz”，这样 Agent 可以在你睡觉时自行合并。

**具体怎么做：**

1. 每个 PR 用一组验证 Agent 运行应用、像用户一样操作
2. 指南 Pt.1 还提到 /swarm 可配合验证技能，用足够样本量确认性能提升或做 fuzz 防止回归

- **适用场景：** 希望 Agent 自主合并；需要提高对大量 PR 的信心时
- **发布日期：** 2026-08-13（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2087977008253071816](https://x.com/poteto/status/2087977008253071816)

### V6 · 把验证技能接进例行任务，自动复现用户反馈

**技巧要点：** 指南 Pt.1：验证技能可以作为新技能和例行任务的基础。把用户反馈接入 Slack 后，Bot 可以监听每条报告，让云端 Agent 自动尝试复现，验证技能和功能地图足够好时甚至可以自动修复。

**具体怎么做：**

1. 把反馈渠道接到 Bot
2. 设定例行任务或自动化，在有新反馈时触发复现
3. 持续用 /maintain-verification-skill 保持技能有效

- **适用场景：** 用户反馈量大、复现耗时的团队
- **发布日期：** 2026-08-31（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 1》
- **原帖：** [https://x.com/poteto/status/2094457600259842065](https://x.com/poteto/status/2094457600259842065)

### V7 · 抽象的对抗式评审大多浪费 token

**技巧要点：** 她认为对抗式评审（adversarial review）大多浪费 token，不如把 token 用在实证验证加形式验证上。抽象的代码评审容易陷入吹毛求疵。

**具体怎么做：**

1. 减少多轮抽象评审
2. 改为实际运行代码，或使用形式验证等确定性检查
3. 她在回复中补充：多轮抽象评审会让 PR 被“过度烹饪”，评审 Agent 不了解目标，作者 Agent 又容易照单全收

- **适用场景：** Agent 之间反复互相评审、改动越来越偏离目标时
- **发布日期：** 2026-11-03（MST）
- **来源：** 帖子（补充来自同线程回复 2117445316043825393）
- **原帖：** [https://x.com/poteto/status/2117437607940681849](https://x.com/poteto/status/2117437607940681849)

### V8 · 用 /create-formal-verification-skill 为子系统建形式化规约

**技巧要点：** pstack v0.15.27 新增元技能 /create-formal-verification-skill，类似 /create-verification-skill，会根据要验证的特性生成新技能和形式验证套件，例如用 TLA+ 建模并发状态机，或用 Kani 检查 Rust 未定义行为。

**具体怎么做：**

1. 运行该技能，为某个子系统生成验证技能
2. 她说自己用 TLA+ 建模代码，已经靠生成的技能找到多个 bug
3. 配合 /statechart 从用户视角画出状态机

**英文原提示词：**

```text
use /create-formal-verification-skill to model these state machines, one skill per subsystem. and use /statechart to visualize my most important user flows
```

- **适用场景：** 状态机、并发、跨网络或 IPC 的端到端流程
- **发布日期：** 2026-10-18（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2111926622278521253](https://x.com/poteto/status/2111926622278521253)

### V9 · 用 /statechart 缩小审查面

**技巧要点：** 她创建 /statechart 是为了把代码里隐含的状态机变得直观，从而缩小审查面，在更高层次审查：它是否符合你的意图和目标。

**具体怎么做：**

1. 让 Agent 根据 TLA+ 规约从用户视角画状态图
2. 她在做游戏时大量使用，并借此发现多个 bug
3. 模型检查（如 TLA+ 配 TLC）适合端到端检查系统性质，但规约不是实际代码，存在漂移风险，她会配合实际运行来确认

- **适用场景：** 需要确认 Agent 是否理解了产品应有的流程时
- **发布日期：** 2026-11-05（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2118416074601545968](https://x.com/poteto/status/2118416074601545968)

### V10 · 分层叠加：约束、实证验证、形式验证

**技巧要点：** 形式方法只能保证代码在某些假设下符合规约，而规约来自人的需求。近期仍需分层：约束与护栏（类型、lint、API 设计、重构）、实证验证（测试、eval、真实使用）、对真正需要的部分做形式验证。

**具体怎么做：**

1. 不要指望单一手段
2. 把三者叠起来，减少留给人审查的部分

- **适用场景：** 设计质量保障体系时；评估是否引入形式验证时
- **发布日期：** 2026-11-05（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2118416074601545968](https://x.com/poteto/status/2118416074601545968)

### V11 · 游戏项目里的验证实践清单

**技巧要点：** 她总结用 Grok Bot 和 Cursor 做游戏的做法：每发现一个代码问题就让 Bot 写一条 lint 规则；大量使用 TLA+ 找状态机 bug；把上下文写进文件路径。

**具体怎么做：**

1. 每帧或每 tick 运行的代码用 .hot.ts 后缀，lint 禁止在其中分配内存（对象字面量、闭包、new 等）
2. 模拟完全确定性，服务器重放整局来检查高分是否作弊
3. 首次下载超过预算就让构建失败
4. 让 Bot 无头运行游戏，按目标存活率调难度
5. 用 lint 禁止注释：代码需要解释时，改成更好的命名或测试

- **适用场景：** 性能敏感或需要防回归的项目；想把经验固化成规则时
- **发布日期：** 2026-11-01（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2117043478140276847](https://x.com/poteto/status/2117043478140276847)

## 代码库与左移（12 条）

### C1 · 有机架构：最好的规则写在代码里

**技巧要点：** 为 Agent 设计的代码库需要硬约束，让最弱的 Agent 也能有效贡献。重构代码库、选择类型系统和编译器诊断强的技术栈，影响远大于 AGENTS.md 和调整技能。

**具体怎么做：**

1. 用硬约束和架构引导 Agent 默认做对的事
2. 不要主要依赖风格指南加人工评审

- **适用场景：** 大量 Agent 同时向代码库提交时
- **发布日期：** 2026-07-18（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2078527882499150286](https://x.com/poteto/status/2078527882499150286)

### C2 · 代码库就是 Agent 的记忆

**技巧要点：** 她提出两点：给 Agent 验证自己工作的方法；代码库就是记忆。Agent 喜欢延续已有的东西，所以每个问题模式都要变成约束，否则会被反复复制。

**具体怎么做：**

1. 观察到 Agent 的错误或坏模式，就转成约束
2. 反复观察和修正，直到上下文很少的 Agent 也能一次写出高质量 PR
3. 更好的方向是重构或重写，让 Agent 的反模式在类别上不可能发生：利用类型系统、缩小架构搜索空间的库或框架，或自建框架

- **适用场景：** Agent 反复犯同类错误时
- **发布日期：** 2026-10-12（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2109699980248408574](https://x.com/poteto/status/2109699980248408574)

### C3 · 纠正 Agent 时，让它“左移”（shift left）

**技巧要点：** 每当你发现自己在纠正 Agent，就让它“shift left”。她后来补充：自己经常“尽可能往左移”，剩下的技能主要是教 Agent 替她做决策。

**具体怎么做：**

1. 不要只让 Agent 修掉这一次错误
2. 让它把检查前移，变成更早、更自动的检查
3. 12 月 27 日她转发了 Addy Osmani 对该说法的展开：把检查移到 bug 最早能被发现的位置，能用测试、类型或 lint 就不用文档里的一句话

- **适用场景：** 人工审查中发现 Agent 错误之后
- **发布日期：** 2026-12-20（MST）
- **来源：** 帖子（补充来自 2026-12-28 回复 2137671948754923576）
- **原帖：** [https://x.com/poteto/status/2134680206749352047](https://x.com/poteto/status/2134680206749352047)

### C4 · 用 /correct 把反复纠正变成架构、类型和检查

**技巧要点：** 容易陷入微观管理 Agent，而不是修正塑造其行为的环境。pstack 0.15.9 的 /correct：如果你总在纠正 Agent 犯的同类错误，它会找出模式，并用架构、类型和检查来修复。

**具体怎么做：**

1. 收集过去的提交和纠正记录
2. 让 /correct 与 /architect 一起找出 Agent 最常踩的坑
3. 要求给出有真实数据支撑的计划，未决问题用原型回答而不是丢回给人

**英文原提示词：**

```text
/poteto-mode create a new Project agent to refactor and rearchitect my repo so that our architecture is more agent friendly. it should use both the /correct and /architect skill to look through past commits and find the most common pitfalls that agents fall into, whether its with code quality, performance, or bugs. if relevant you can also use the /recall skill to find past conversations for context. it should make a high level plan for me to review. it should also answer its own open questions by prototyping rather than defer to me. come back to me with a plan backed by real data. once i approve the plan, use either the stack or full autopilot playbook (ask me which i want) to execute
```

- **适用场景：** 同类问题反复出现；想系统性改造代码库使其对 Agent 友好时
- **发布日期：** 2026-10-04（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2106542593656111276](https://x.com/poteto/status/2106542593656111276)

### C5 · 信任的倒金字塔：把力气放在代码库改进上

**技巧要点：** 她把提升对 Agent 产出信任的手段排成倒金字塔：代码库改进、静态分析、文字规则、人工评审。越往下越难扩展，所以大部分力气应放在上层。

**具体怎么做：**

1. 代码库改进：更好的架构、更强的类型和不变量、清晰边界，让容易的做法就是正确的做法
2. 静态分析：lint、测试、CI、TLA+ 等验证，省 token
3. 文字：注释、规则、AGENTS.md、技能，尽量少用
4. 人工评审：放在最高杠杆处，设计让 Agent 默认做对的环境

- **适用场景：** 规划团队如何在 Agent 高产出下保持质量时
- **发布日期：** 2026-10-16（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2111133080526495985](https://x.com/poteto/status/2111133080526495985)

### C6 · 面向 Agent 的非结构化文字可能是负担，要用 eval 证明

**技巧要点：** 她越来越觉得代码库里几乎所有非结构化文字都是负担。严谨的做法是跑 eval，可能会发现它反而损害模型表现。更好的是把规则写进代码，让文字变得不必要。

**具体怎么做：**

1. 对规则、技能、文档建立自己的 eval 套件
2. 比较有无这些文字时 Agent 的表现

- **适用场景：** 仓库里积累了大量 AGENTS.md、规则和技能说明时
- **发布日期：** 2026-12-03（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2128593148456898836](https://x.com/poteto/status/2128593148456898836)

### C7 · 审计并删减 Agent 文字的完整提示词

**技巧要点：** 她给出一条可直接使用的提示词：审计仓库中所有面向 Agent 的非结构化文字，尽量替换为可执行代码、类型、lint 和测试，再用盲评消融实验证明哪些文字值得占用上下文。

**具体怎么做：**

1. 盘点：列出文件和大小，把每条主张分为“复述代码或类型（删除）”“可机械执行（转成检查后删除）”“不可化约的判断（简洁才保留）”
2. 先把可执行规则移入 CI、lint、测试，再删掉失效文字
3. 盲评消融：选 1 到 2 个真实任务，事先登记删减规则，每个条件跑 3 次独立重复，比较完整文字、仅领域文字、最少根指令三组
4. 检查记录确认文件是否真的被打开，由另一个评审模型只看盲化后的 diff 和产物
5. 未通过删减规则的全部删除，反复出现的失败模式转成测试或 lint，而不是新文字

**英文原提示词：**

```text
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```

- **适用场景：** 想精简 Agent 指令、降低上下文成本时
- **发布日期：** 2026-12-03（MST）
- **来源：** 帖子（该帖是上一条的回复）
- **原帖：** [https://x.com/poteto/status/2128595523787431957](https://x.com/poteto/status/2128595523787431957)

### C8 · 删掉大部分代码注释，用 /no-comments 清理

**技巧要点：** Agent 喜欢模仿已有内容。解释临时变通做法的注释会像杂草一样扩散，成为 Agent 走捷径的工具。注释是非结构化、无法强制执行的文字。

**具体怎么做：**

1. 用 pstack 的 /no-comments 找出无用注释，保留确实需要的（如解释浏览器怪癖）
2. 更好的做法是让 Agent 把它变成 lint 规则
3. 用更强的类型、更好的 API 设计替代注释

**英文原提示词：**

```text
create a project agent that uses /poteto-mode to spawn a /swarm to use /no-comments and identify useless code comments we can prune in my repo. come back with a high level plan of which of these workarounds would be best solved by refactoring and which we can straight up delete
```

- **适用场景：** 代码库里注释和临时 workaround 越来越多时
- **发布日期：** 2026-10-13（MST）
- **来源：** 帖子（补充来自 2026-11-20 帖子 2123898792487576021）
- **原帖：** [https://x.com/poteto/status/2110149626133438732](https://x.com/poteto/status/2110149626133438732)

### C9 · 慎用“最小改动”式的快速修补

**技巧要点：** 要求 Agent 做最小、最快的改动，可能让它写出更差的代码。看似无害的补丁会被下一个 Agent 模仿并扩散。Agent 改变了成本结构，有时应该让它修根因，即使改动更大。

**具体怎么做：**

1. 区分临时补丁和根因修复
2. 在提示中允许更大范围的重构来消除问题

- **适用场景：** 修 bug 时；代码库中同类补丁开始扩散时
- **发布日期：** 2026-11-14（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2121646643124809848](https://x.com/poteto/status/2121646643124809848)

### C10 · 确定性护栏比大量规则和技能更省 token

**技巧要点：** 把约束和护栏做成确定性的，是省 token 的好办法，比一堆规则和技能便宜得多。确定性检查由代码完成而不是由 Agent 完成，创建检查是一次性的 token 成本。

**具体怎么做：**

1. 优先用类型、lint、测试等确定性手段
2. 规则和技能留给确实需要 Agent 判断的事情

- **适用场景：** Agent 用量或 token 成本偏高时
- **发布日期：** 2026-12-06（MST）
- **来源：** 回复
- **原帖：** [https://x.com/poteto/status/2129498256610832769](https://x.com/poteto/status/2129498256610832769)

### C11 · 七层清单：把 Agent 判断推进到确定性

**技巧要点：** 她从 AIE 演讲中整理了一份清单，建议交给 Agent 去研究并解释。大多数技术把 Agent 判断推进到确定性，结果更可预测、更省 token，而且是自己拥有的代码。

**具体怎么做：**

1. 代码库形态：类型系统、让非法状态不可表示、深模块、基于语法树的 codemod、删除死代码和旧 API
2. 静态分析：类型检查、自定义 lint、架构与导入边界检查
3. 测试：集成与端到端测试、golden 测试、基于性质的测试、fuzz、变异测试等
4. 形式方法：TLA+ 模型检查、Lean 或 Coq、Z3
5. 运行时：断言、不变量、确定性模拟测试、可观测性、灰度发布
6. 反馈回路：CI 门禁、可复现构建、快速测试、eval
7. Agent 判断：规则、技能、提示词和代码评审，只用于上面工具无法决定的事

- **适用场景：** 想系统提升代码库对 Agent 的友好程度时
- **发布日期：** 2026-12-07（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2130046873268334977](https://x.com/poteto/status/2130046873268334977)

### C12 · 只保留三个基础技能：原则、目标、实证研究

**技巧要点：** 她在新项目中使用三个技能：/design-principles（做决策用的持久原则）、/project-goals（如何衡量项目及子系统的成功）、/empirical-research（对照原则和技能研究新需求，并做实证检验）。

**具体怎么做：**

1. 初期由人参与，把原则和目标逐步完善
2. 积累足够并做 eval 之后，模型会更擅长替你做决策
3. 她在同日回复中说，自己尽量左移后，剩下的技能就是教 Agent 替她决策
4. 她在项目进展帖中说，新项目技能和非结构化文字很少，更多依靠机械执行和极度左移

- **适用场景：** 希望 Agent 更自主地做决策时
- **发布日期：** 2026-12-28（MST）
- **来源：** 帖子（补充来自 2026-12-29 帖子 2137749795133354178）
- **原帖：** [https://x.com/poteto/status/2137630422595231887](https://x.com/poteto/status/2137630422595231887)

## 提示词与表达（13 条）

### P1 · 间接提示：让 Agent 用自己的话复述问题

**技巧要点：** 指南 Pt.2：与其直接告诉 Agent 你要什么，不如把它从 Agent 那里“引出来”。例如 Slack 上有人报问题时，先让 Agent 读线程并用自己的话复述问题。

**具体怎么做：**

1. 迫使 Agent 把嘈杂对话压缩成结构化的问题陈述
2. 立刻发现误解，在写代码前纠正
3. 避免把自己可能错误的假设带进去，限制 Agent 的发挥

**英文原提示词：**

```text
/poteto-mode read this slack thread. restate in your own words and in plain english what you think the underlying issue is
```

- **适用场景：** 问题描述来自讨论串、信息不完整时
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### P2 · /in-your-own-words 确认目标一致

**技巧要点：** pstack 0.15.23 新增 /in-your-own-words，用来确认你和 Agent 对目标的理解一致，Agent 清楚你的意图。

**具体怎么做：**

1. 在开始执行前让 Agent 用自己的话复述目标
2. 根据复述纠正偏差

- **适用场景：** 任务开始前；需求容易被误解时
- **发布日期：** 2026-10-13（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2110047236369547621](https://x.com/poteto/status/2110047236369547621)

### P3 · 缺少词汇时用 /sharpen，再用复述确认

**技巧要点：** 她让 Grok Bot 制作介绍游戏音乐的视频时，自己没有音乐经验。有帮助的做法是告诉 Bot “我缺乏描述想要的东西的词汇”，并使用 pstack 的 /sharpen，再用 /in-your-own-words 确认它是否理解。做视频时也用了同样办法，让 Agent 先产出分镜和动态草图。

**具体怎么做：**

1. 直接承认自己缺少词汇
2. 让 /sharpen 帮你把需求问清楚、磨具体
3. 让 Agent 先交付中间产物（分镜、草图）再做完整版本

- **适用场景：** 跨领域任务，自己说不清想要什么时
- **发布日期：** 2026-11-08（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2119313621188849806](https://x.com/poteto/status/2119313621188849806)

### P4 · /reframe 帮你表达已知但说不清的需求

**技巧要点：** pstack 新增 /reframe：当你知道自己想要什么、但难以表达时使用，和 /sharpen 搭配效果好。她的概括是：你只能提示出你能想象的东西。

**具体怎么做：**

1. 说不清需求时调用 /reframe
2. 配合 /sharpen 改进提示词

- **适用场景：** 有模糊想法但缺少准确表述时
- **发布日期：** 2026-11-24（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2125029185379008573](https://x.com/poteto/status/2125029185379008573)

### P5 · 多学词汇：只能要求你能想象的东西

**技巧要点：** 她列出一组专业词汇，说明掌握更多词汇、概念和心智模型，就能更清楚地描述愿景。她也推荐用 /reframe 学习和使用这些词。

**具体怎么做：**

1. 积累领域术语，例如 coyote time、perceived latency、optimistic UI、progressive disclosure、linearizability
2. 在提示词中使用准确术语，减少歧义

- **适用场景：** 做产品、游戏、交互或分布式系统相关任务时
- **发布日期：** 2026-12-02（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2128224903812006072](https://x.com/poteto/status/2128224903812006072)

### P6 · 提示词可以“异想天开”一点

**技巧要点：** 她建议提示词可以带点不切实际的目标，推动 Agent 去做更大胆的改进。

**具体怎么做：**

1. 提出远超常规的目标，例如快 100 倍
2. 要求在不破坏功能的前提下删掉一半代码
3. 把修过的每个 bug 变成性质测试
4. 找出所有隐含不变量，形式化证明或给出反例

- **适用场景：** 性能优化、重构、加固测试时
- **发布日期：** 2026-11-28（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2126754224843473374](https://x.com/poteto/status/2126754224843473374)

### P7 · 在提示词里加入“empirically”

**技巧要点：** 她说在提示词里加入“empirical”或“empirically”是很好用的小技巧，例如“be empirical”“prove empirically”，要求 Agent 用实际证据说话。

**具体怎么做：**

1. 要求结论基于实际运行或测量
2. 要求 Agent 证明，而不是声称完成

- **适用场景：** Agent 只说“已经修好”而没有证据时
- **发布日期：** 2026-11-29（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2127183911050690606](https://x.com/poteto/status/2127183911050690606)

### P8 · 并行生成多个版本，保留最好的

**技巧要点：** 她的“rageprompt”示例：派生大量 Agent 并行做出多个版本，保留最好的，删除其余；用大量无头 Bot 去找穿墙、复制物品、崩溃等问题，并把每次崩溃保存为回放种子。

**具体怎么做：**

1. 并行生成多个方案再筛选
2. 用大量自动玩家做破坏性测试
3. 把每个 bug 变成永久的性质测试，防止再次引入
4. 要求 Agent 启动程序、实证验证，而不是口头说能用

- **适用场景：** 游戏或交互产品的探索与质量加固
- **发布日期：** 2026-12-12（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2131783153215766591](https://x.com/poteto/status/2131783153215766591)

### P9 · 拥抱“slop”：用随机原型制造多样性

**技巧要点：** 类比速写绘画先制造熵再提炼形状，她喜欢让 Agent 对架构、角色设计、UI 布局等并行产出多个原型和变体，从中挑选再打磨。

**具体怎么做：**

1. 要求列出最常见的设计方式并全部忽略
2. 做多个彼此差异很大的一次性原型，放在同一个切换器后面
3. 从奇特的方案中挖掘可用之处

**英文原提示词：**

```text
list the 10 most common ways people design [X] and ignore all of them. Build 5 rough throwaway prototypes as far from those defaults and from each other as possible, behind one switcher, so I can mine the weird ones and refine what works.
```

- **适用场景：** 早期探索、需要跳出默认方案时
- **发布日期：** 2026-12-16（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2132991639727849748](https://x.com/poteto/status/2132991639727849748)

### P10 · 别把提示词写得过于具体

**技巧要点：** 工程师有知识的诅咒，有时会把提示词写得过于具体，反而阻止模型发挥。

**具体怎么做：**

1. 说明目标和约束，少规定实现步骤
2. 给模型留下寻找更好方案的空间

- **适用场景：** 有经验的工程师写提示词时
- **发布日期：** 2026-12-14（MST）
- **来源：** 回复
- **原帖：** [https://x.com/poteto/status/2132373899623178489](https://x.com/poteto/status/2132373899623178489)

### P11 · 写作即思考，词汇是与 Agent 的接口

**技巧要点：** 她坚持自己写文档、帖子甚至提示词，因为写作就是思考。能清楚表达想要什么、知道所需词汇，会让 Agent 用得更有效。

**具体怎么做：**

1. 亲自写清楚需求
2. 积累领域词汇来指挥 Agent

- **适用场景：** 需要精确传达意图时
- **发布日期：** 2026-10-13（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2109885001584292091](https://x.com/poteto/status/2109885001584292091)

### P12 · 用高风险追问测试 Agent 对建议的把握度

**技巧要点：** 她在尝试用极端的高风险反问来检验 Agent 给出的建议：在 Agent 提出方案或推荐意见后，追问它对这些建议是否有高度把握，以及是否愿意为这些决定押上性命，借此迫使模型重新审视结论中的薄弱点或过度自信的判断。

**具体怎么做：**

1. 在 Agent 给出方案推荐或关键决策建议后，直接追加反问测试其把握度
2. 观察它是否主动修正、补充前提假设或暴露原先未说明的风险点

**英文原提示词：**

```text
do you have high conviction in your recommendations? would you be willing to risk your life for these decisions?
```

- **适用场景：** Agent 给出架构、技术选型或其他关键推荐意见，需要检验其结论是否经得起推敲时
- **发布日期：** 2026-12-30（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2138460115108057535](https://x.com/poteto/status/2138460115108057535)

### P13 · 用“拒绝拐杖、逼近物理极限”的性能优化提示词

**技巧要点：** 她分享了自己新近最喜欢的 Grok 5 性能优化提示词：要求模型做难而正确的事、拒绝权宜之计并修复根因（在代码本身足够快之前，缓存、超时、限流和上限都只是拐杖），同时在热点路径与规模化场景上逼近物理极限，绝不接受第一个“能跑通”的结果。

**具体怎么做：**

1. 做性能优化或根因重构时，直接将这两段提示词加入指令，明确禁止用缓存、超时、限流或上限掩盖底层慢代码
2. 针对热点路径与高吞吐/规模化场景，要求模型持续基准测试并迭代，不以首个可用实现收尾

**英文原提示词：**

```text
Do the hard, right thing. Reject workarounds, embrace the pain, and fix root causes. Caching, timeouts, limits, caps are a crutch until the code is fast.

Push to the limits of physics. On hot paths and scale, never accept the first working result.
```

- **适用场景：** 使用 Grok 5 或其他强推理模型做性能调优、热点路径优化、高并发扩展，防止模型用临时补丁敷衍时
- **发布日期：** 2027-01-01（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2139142978375463208](https://x.com/poteto/status/2139142978375463208)

## 规划、架构与评审（11 条）

### A1 · 用 /teach、/how、/why、/recall 建立心智模型

**技巧要点：** 指南 Pt.2：/teach 让 Agent 用直观方式解释事情，底层调用 /how 和 /why。/how 追踪运行时机制，/why 从 Git 历史、PR 评论、工单、设计文档、聊天记录等并行查找动机。/recall 从过往对话中取回上下文。

**具体怎么做：**

1. 需要理解实现方式时用 /how
2. 需要理解决策原因时用 /why
3. 新对话继续旧工作时先用 /recall
4. 让 Agent 解释给你听，也帮助 Agent 自己建立依据

**英文原提示词：**

```text
/recall the work i did yesterday on virtualization and then read this bug report on slack
```

- **适用场景：** 接手不熟悉的代码；跨多个对话的长期项目
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A2 · README 驱动开发：先写使用教程再实现

**技巧要点：** 指南 Pt.2：对共享代码或包，她主张先写 README 或教程，从使用者角度描述 API，再倒推实现和架构。为此她做了 /technical-writing，按 Diátaxis 把文档分为教程、操作指南、参考、解释四类。

**具体怎么做：**

1. 先写一份“我会如何使用这个新包”的教程
2. 把计划写成 Agent 可以对照检查的具体目标

- **适用场景：** 设计新框架、库或共享模块时
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A3 · 用原型做规划：用代码回答问题

**技巧要点：** 指南 Pt.2：规划时常见错误是接受 Agent 的第一个设计，或在没有实证依据时把计划做得过细。原型 playbook 让 Agent 做多个尝试，并用验证技能录屏截图供人挑选。

**具体怎么做：**

1. 让 Agent 做一次性草图或多个变体
2. 把两三个交互变体放在切换器后面比较
3. 让原型用实证证据自行回答未决问题

**英文原提示词：**

```text
/poteto-mode prototype a few options for <feature request>. use /control-app and take videos/screenshots for me to review and choose from
```

- **适用场景：** UI 方案、功能方案或 bug 修复方案不确定时
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A4 · /architect 的分阶段设计

**技巧要点：** 指南 Pt.2：/architect 把设计分成几个阶段：先摸清问题，再并行草拟多个候选设计，交叉评审并综合，按草图实现；如果实现中发现设计错误，就推翻重来。

**具体怎么做：**

1. 用 /how 和 /why 建立对现有系统和约束的准确认识
2. 让不同模型家族的候选 Agent 从调用方用法倒推类型和签名
3. 由不同模型的评审 Agent 按评分标准比较候选
4. 如果同一变通做法在无关调用处反复出现，或类型需要 any、强制转换，就视为架构错误的实证

**英文原提示词：**

```text
/poteto-mode we need to add rate limiting for external webhooks. /architect this first, and answer any open questions with prototypes. let me review before proceeding.
```

- **适用场景：** 新增会被其他模块依赖的子系统或服务边界时
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A5 · 不要对抗式审查抽象计划

**技巧要点：** 指南 Pt.2：她从不费心对抗式审查抽象计划，因为 Agent 会臆想理论风险，为不会发生的问题发明复杂边界情况。计划还抽象时不要过度打磨，让 Agent 通过原型和自我验证回答问题。

**具体怎么做：**

1. 少在抽象计划上反复争论
2. 把未决问题交给原型验证

- **适用场景：** 计划阶段陷入冗长讨论时
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A6 · 多阶段计划：每项任务都围绕证明和验证

**技巧要点：** 指南 Pt.2：pstack 没有专门的规划技能，但有多阶段规划 playbook，通常在设计满意后用来生成执行计划。计划中的每项任务都围绕证明和验证，只有测试不算验证，必须实际运行代码。

**具体怎么做：**

1. 设计确定后再生成执行计划
2. 把工作拆成小而独立、易审查的 PR
3. 大型项目可临时把计划提交进代码库，完成后删除

**英文原提示词：**

```text
/poteto-mode create a plan to migrate our entire UI library to StyleX. break the migration into small, verifiable PRs. each PR must have its visual regression tests and live verification steps. i want the final result to be 100% identical compared to the original - bugs included
```

- **适用场景：** 跨多文件、多 PR 的迁移或大型重构
- **发布日期：** 2026-09-09（MST）
- **来源：** 长文《The Complete Guide to pstack Pt. 2》
- **原帖：** [https://x.com/poteto/status/2097732320606507506](https://x.com/poteto/status/2097732320606507506)

### A7 · pstack 工程原则：让 Agent 说明决策依据

**技巧要点：** 她认为 pstack 最持久的部分是工程原则：每个约 10 到 20 行的简短技能。/poteto-mode 内含原则索引，并要求 Agent 在回复中点名影响决策的原则及其改变的具体选择。

**具体怎么做：**

1. 查看回复末尾的原则说明，理解决策依据
2. 需要更强控制时单独调用 /principle-<name>
3. 这些原则多从她纠正 Agent 的会话中提炼

- **适用场景：** 想让 Agent 的决策可追溯时
- **发布日期：** 2026-10-14（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2110496830429839869](https://x.com/poteto/status/2110496830429839869)

### A8 · pstack 上手：按预算配置，只在需要严谨时启用

**技巧要点：** 她给出 pstack 的 10 秒教程。pstack 是她个人用于严谨、自主工程的技能集，会持续调整和精简。

**具体怎么做：**

1. 运行 /setup-pstack 并选择预算
2. 在需要严谨完成的提示词前加 /poteto-mode
3. 不确定用哪个技能时问 /poteto-help
4. 她在回复中说不必所有任务都用 /poteto-mode，留给最难、最需要严谨的任务

- **适用场景：** 第一次使用 pstack 时
- **发布日期：** 2026-10-15（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2110757066709356851](https://x.com/poteto/status/2110757066709356851)

### A9 · 多个并行项目时，用 /bro 快速补课

**技巧要点：** 她同时运行很多 Cursor Projects（当时 16 个），最常用的提示词是让 /bro 汇报上次消息以来的全部进展，并对待决事项给出足以做决定的摘要。

**具体怎么做：**

1. 回到某个项目时先要进展摘要
2. 要求把需要你决定的事项和背景一起列出

**英文原提示词：**

```text
/bro catch me up on everything since my last message, and if there are any action items for me give me enough context (exec summary) to make a call
```

- **适用场景：** 同时推进多个 Agent 项目、频繁切换上下文时
- **发布日期：** 2026-10-10（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2109024196760305861](https://x.com/poteto/status/2109024196760305861)

### A10 · 定期找出仍需人工审查的瓶颈

**技巧要点：** 她认为关键在于定期重新审视编码流程中仍需人工审查的瓶颈或限制步骤，然后投入工作，让 Agent 或代码来驱动它。

**具体怎么做：**

1. 找出流程中人仍是瓶颈的环节
2. 为该环节补上验证或确定性检查

- **适用场景：** 想提高 Agent 自主程度时
- **发布日期：** 2026-11-25（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2125657724126138682](https://x.com/poteto/status/2125657724126138682)

### A11 · Grok 5 游戏开发：先做出好玩的玩法，再提升画面

**技巧要点：** 她分享了用 Grok 5 开发游戏的建议：放弃为旧模型定制的工作流和技能，先让 Grok 直接完成任务，尽快做出可试玩的版本，并根据任务难度控制推理档位和并行用量。

**具体怎么做：**

1. 放弃为旧模型编写的自定义工作流和技能。她认为 Grok 本身能力很强，这些技能反而可能拖慢它，并让结果变差
2. 在使用 3D 建模或其他工具之前，先让 Grok 自己处理全部工作；她认为 Grok 可以写代码来做任何事，包括创建 3D 模型
3. 玩法优先于画面：先让游戏好玩，集中打磨角色、镜头和操控（3Cs：character、camera、controls）。初期使用较基础的画面，让 Grok 更快完成，便于你尽早试玩并反馈；要求越写实，耗时越长
4. 像告诉朋友一样描述想做的游戏，细节越多越好。她建议录 5 分钟语音随意讲述，即使思路零散 Grok 也能理解；如果还不确定想法，可以让它帮忙头脑风暴、画概念图等
5. 在 Grok Build Projects 中从 medium 开始，并要求它根据任务调整思考档位，例如需要 AAA 级照片级写实效果时使用 high/max Agent
6. 不要什么都用 swarm：多个 Agent 也会像多人协作一样互相干扰，不利于节省用量。只在能从并行中受益且赶时间的任务上使用

- **适用场景：** 用 Grok 5 从零开发游戏或制作游戏原型时；升级到新模型后重新评估旧技能时；需要节省多 Agent 用量时
- **发布日期：** 2027-01-02（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2139435943148859435](https://x.com/poteto/status/2139435943148859435)

## Bot 协作与自动化（13 条）

### B1 · 先接好常用应用，先用一个 Bot

**技巧要点：** 第一次使用 Grok Bot 时，她建议先连接常用应用，让 Bot 有足够上下文和完成工作的工具，例如日历、Slack、工单系统、CRM、Google Drive。不必急着建多个 Bot。

**具体怎么做：**

1. 先连接日常工具
2. 先用一个主 Bot 做所有事
3. 之后再按专业化或组织需要增加 Bot，例如按客户分工或设置外联 Bot

- **适用场景：** 刚开始搭建 Bot 工作方式时
- **发布日期：** 2026-10-07（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2107830403549831186](https://x.com/poteto/status/2107830403549831186)

### B2 · 创建高质量 Bot 的做法

**技巧要点：** 她分享了创建高质量 Bot 和管理团队的简短指南：Bot 不需要多，少数好 Bot 可能比庞大团队更有用、更易管理。

**具体怎么做：**

1. 加入她的 Bot 设计者 Dr Eggbot
2. 让 Bot 在你交代任务时为自己创建技能，长对话中也能更一致；可让它建私有 GitHub 仓库保存技能
3. 添加连接器、使用 vault，给它工作所需工具的访问权限
4. 找出手工搬运信息的环节，问 Bot 能否代劳
5. 像带新人一样介绍自己和工作，再问它如何帮忙自动化
6. 她最喜欢的技巧：用语音或转写一次性说出大量信息，最后让 Bot “用自己的话复述”以确认理解

- **适用场景：** 搭建或改进自己的 Bot 团队时
- **发布日期：** 2026-10-31（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2116576229319233596](https://x.com/poteto/status/2116576229319233596)

### B3 · 例行任务、脚本化与像管理者一样思考

**技巧要点：** 同一指南的后续：例行任务让 Bot 更主动；能写成代码的流程应写成代码，因为比 Bot 亲自执行更省 token。

**具体怎么做：**

1. 定时例行任务，例如每天早上检查工单系统的新 bug；或订阅式例行任务，例如收到某客户邮件时自动总结并写入 Notion
2. 定时任务她建议最高频率为每小时，订阅式应先过滤事件，否则成本高
3. 让 Bot 判断哪些流程可以变成脚本和技能，并把脚本存到私有 GitHub 仓库
4. 团队版可在 Slack 分享 Bot，复用团队已有的高质量 Bot
5. 像管理者一样思考：如何让 Bot 以同等甚至更好的质量完成任务

- **适用场景：** 让 Bot 持续、自动地处理重复工作时
- **发布日期：** 2026-10-31（MST）
- **来源：** 帖子（上一条指南的后续）
- **原帖：** [https://x.com/poteto/status/2116580481236115933](https://x.com/poteto/status/2116580481236115933)

### B4 · 把定时例行任务改成事件触发

**技巧要点：** 她建议让 Bot 把例行任务转换成基于事件的任务，只在需要时唤醒，从而更高效。

**具体怎么做：**

1. 检查现有定时任务
2. 能由邮件、消息等事件触发的改为事件触发

- **适用场景：** 例行任务频繁空跑、消耗较多时
- **发布日期：** 2026-12-01（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2127826975704088770](https://x.com/poteto/status/2127826975704088770)

### B5 · 自动化从目标开始，不要把流程当目标

**技巧要点：** 长文《Automate Anything with Grok Bot》：自动化是一种思维方式，包含目标和过程。常见错误是把过程当成目标，例如填表或发邮件只是过程中的一步。

**具体怎么做：**

1. 先问这个过程服务于什么最终目标
2. 不清楚目标时，让 Bot 提问并采访你，直到目标明确
3. 不要过于执着于现有流程，Bot 可能找到更高效的做法

**英文原提示词：**

```text
Hi Potato, I'd like you to be responsible for a goal, but I'm not sure how to best describe it. Can you ask me some questions and interview me until we have a goal that I'm happy with?
```

- **适用场景：** 准备把一项工作交给 Bot 时
- **发布日期：** 2026-11-18（MST）
- **来源：** 长文《Automate Anything with Grok Bot》
- **原帖：** [https://x.com/poteto/status/2123159537016533493](https://x.com/poteto/status/2123159537016533493)

### B6 · 用语音脑暴交代流程，先规划再执行

**技巧要点：** 同一长文：交代流程最好用语音口述，把 Bot 需要知道的一切说出来，不必先整理思路。先让 Bot 复述目标和流程，确认后再执行。

**具体怎么做：**

1. 说明你通常的步骤、注意事项、使用的应用和工具
2. 说明如何检查工作是否做对、信息从哪里来、反馈从哪里来
3. 要求 Bot 先复述，不要马上执行
4. 确认后可以让它对照目标审查流程，看能否改进

**英文原提示词：**

```text
Potato, this is how I usually do this goal myself: <process>

I want you to think about how you can take this over completely from me. Before you begin, restate what you think my goal and process is in simple English so I can give you feedback and confirm it. I don't want you to start executing on this yet, let's focus on getting the process planned first.
```

- **适用场景：** 把个人或团队的既有工作流交给 Bot 时
- **发布日期：** 2026-11-18（MST）
- **来源：** 长文《Automate Anything with Grok Bot》
- **原帖：** [https://x.com/poteto/status/2123159537016533493](https://x.com/poteto/status/2123159537016533493)

### B7 · 教 Bot 你做判断的方式，并让它自我改进

**技巧要点：** 同一长文：解释流程时容易漏掉自己习以为常的判断。不必一开始解释所有情况，从几个真实例子开始，包括出错或需要特殊处理的例子。之后让 Bot 能自己获取反馈，从而提出改进。

**具体怎么做：**

1. 说明冲突信息该信哪个来源，以及什么才算真正完成
2. 让 Bot 一次问一个问题，补齐你没交代的决策方式
3. 给 Bot 接入反馈来源，例如评价、邮件
4. 跨系统数据尽量使用一致的唯一 ID，便于 Bot 关联

- **适用场景：** 流程包含大量隐性判断时；希望 Bot 持续改进时
- **发布日期：** 2026-11-18（MST）
- **来源：** 长文《Automate Anything with Grok Bot》
- **原帖：** [https://x.com/poteto/status/2123159537016533493](https://x.com/poteto/status/2123159537016533493)

### B8 · 语音口述十分钟，像给新员工做入职

**技巧要点：** 她建议给 Bot 足够上下文，并用语音口述约十分钟，像招聘后给新人做入职一样讲清工作流。发送前让它用自己的话复述，确认理解正确。

**具体怎么做：**

1. 提到你使用的具体工具，Bot 会请求连接
2. 可以让 Bot 保存自己的技能，以便按你的方式重复工作流

- **适用场景：** 第一次把复杂工作交给 Bot 时
- **发布日期：** 2026-11-17（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2122774297840398639](https://x.com/poteto/status/2122774297840398639)

### B9 · 第一英里与最后一英里，以及一个日常闭环

**技巧要点：** 她最喜欢的用法是工作的第一英里和最后一英里：先弄清该做什么，再把事情跟进到底。连接多个应用后，可以给 Bot 上下文而不是微观管理它。

**具体怎么做：**

1. 用连接器收集上下文，决定要做什么
2. 用定时或事件触发的例行任务进一步自动化
3. 最后一英里可把编码任务交给云端 Agent
4. 她每天使用的闭环：监听反馈、建工单、让云端 Agent 复现、复现则修复并用小 swarm fuzz、无问题则通知她，一小时后除非她要求修改否则变基并自动合并

- **适用场景：** 把用户反馈到修复上线串成自动流程时
- **发布日期：** 2026-10-06（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2107510472601985336](https://x.com/poteto/status/2107510472601985336)

### B10 · 用两个团队 Bot 自动化发布和 QA

**技巧要点：** 她用 Grok Bot 做了两个团队 Bot：发布经理 sandcastle 和工程师 Bot，加入 Slack 的发布频道，自动化发布与 QA。

**具体怎么做：**

1. 发布经理通知贡献者本次发布包含的 PR，并收集阻塞意见
2. 启动构建并自动监控，再启动 fuzz swarm，通常 10 个以上 Agent 像真实用户一样操作，其中一部分随机点击
3. 发现问题后让工程师 Bot 建立 Project 负责分级和修复高优先级问题
4. 按严重程度决定是否 cherry-pick 到发布分支并发布补丁

- **适用场景：** 团队发布流程繁琐、需要自动回归测试时
- **发布日期：** 2026-10-06（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2107527180263829827](https://x.com/poteto/status/2107527180263829827)

### B11 · 多人协作的 multiplayer 项目

**技巧要点：** 她认为多人协作 Agent 是 Grok Bot 和 Grok Build 最好的功能之一。团队在工作发生的地方一起协作，能直接看出完成了什么、下一步是什么，减少沟通成本。

**具体怎么做：**

1. 把相关成员放进同一个项目协作
2. 复用团队成员制作的专业 Bot，例如数据 Bot、GTM Bot，让自己的 Bot 获得高质量上下文

- **适用场景：** 多人共同推进重写、性能优化等大项目时
- **发布日期：** 2026-12-07（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2130034239722971458](https://x.com/poteto/status/2130034239722971458)

### B12 · 用例行任务为“外层循环”收集上下文

**技巧要点：** 她介绍自己的高效做法：用 Grok Bot 例行任务收集上下文，例如 Slack 上的 bug 报告、X 上的用户抱怨、新功能想法，为她决定下一步做什么提供输入。

**具体怎么做：**

1. 让例行任务持续收集反馈和想法
2. 使用 /goal、/loop、/swarm 运行 Full Autopilot playbook，让 Agent 从开始到结束负责、验证并交付任务
3. 全部运行在云端 Agent 上，电脑离线时也能继续

- **适用场景：** 需要持续发现值得做的工作时；希望任务端到端自动完成时
- **发布日期：** 2026-08-19（MST）
- **来源：** 帖子
- **原帖：** [https://x.com/poteto/status/2090141955695198633](https://x.com/poteto/status/2090141955695198633)

### B13 · 推理模式分级路由：默认 medium，并让 Projects 协调者按规则派发

**技巧要点：** 面对不同难度的任务不必一味开最高推理档位。她的默认策略是按任务难度分级路由，并可以直接把这个规则交给 Grok Build Projects 的协调者（coordinator），在派发子 Agent 时自动套用。

**具体怎么做：**

1. 日常任务默认使用 medium 推理模式
2. 只有真正困难的任务才切到 high
3. 需要最强算力/全力输出时（例如写实 3D 渲染这类高难任务）再使用 max
4. 在 Grok Build Projects 中，直接告诉你的协调者（coordinator）在派发 Agent 时按这套 medium / high / max 路由规则执行

- **适用场景：** 权衡推理成本、速度与输出质量时；在 Grok Build Projects 里用协调者批量派发多 Agent 任务时
- **发布日期：** 2027-01-01（MST）
- **来源：** 回复
- **原帖：** [https://x.com/poteto/status/2139152560208703686](https://x.com/poteto/status/2139152560208703686)

## 主要来源

- [The Complete Guide to pstack Pt. 1（验证）](https://x.com/poteto/status/2094457600259842065) — X 长文，2026-08-31
- [The Complete Guide to pstack Pt. 2（研究、规划、原型、架构）](https://x.com/poteto/status/2097732320606507506) — X 长文，2026-09-09
- [Automate Anything with Grok Bot](https://x.com/poteto/status/2123159537016533493) — X 长文，2026-11-18
- [AIE 演讲：团队如何快速交付且不牺牲质量](https://youtu.be/O_zcc6Xl12g) — YouTube，2026-11-14
- [pstack 源码（cursor/plugins）](https://github.com/cursor/plugins/tree/main/pstack) — GitHub
- [@poteto 的 X 主页](https://x.com/poteto) — X
