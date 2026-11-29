# LoopForge Local 与平台版的对应关系

> 目的：先读懂 Local 的两种模式，再用它们去理解平台版。Local 自身的两种模式见 [classic_vs_portable.md](classic_vs_portable.md)。
>
> 依据：Local 的源码；平台一侧核对了 `migrations/seed/001_public_catalog.sql` 里的内置 SOP、`internal/engine` 的调度和节点执行代码、提示词和门禁代码、`internal/runtime` 的资产落盘代码，另外读了 `CHANGELOG.md`。平台源码没有通读，也没有在平台上量过一次运行，没核实的部分列在第 6 节。
>
> 整理日期 2026-11-26，对应仓库当前 main（已合入 v0.4.1）。下文说 Local 时以 Portable 为主，Classic 不一样的地方单独注明。
>
> 2026-11-29 复核：仓库合入 v0.4.3 和其后的上游 main 之后，有五处和正文不同，见第 7 节。

## 0. 先说结论

1. **谱系上 Local 在前。** CHANGELOG 到 0.3.0 才出现 "platform edition"，同一版把原有工作流收进了 `local/`。更早的 0.1.0 和 0.2.x 只有 Local。2026-11-19 上游又把 Local 整体标成了 Legacy。
2. **开发范式是同一套。** 内置的三个代码交付 SOP 都是 8 个节点，其中需求、设计、实现、评审、测试五个环节和 Local 的阶段逐个对得上，环节之间传递的也都是 Markdown 报告。
3. **实现是另一套。** 平台不运行 Local 的任何文件。谁来编排、一次执行是什么、上游产物怎么传、结论怎么提交、怎样返工，做法都不一样。
4. **先读 Local，能帮你看懂平台“在做什么”，帮不上它“怎么做”。** 流程和产物可以对照着理解。机制要单独读引擎，第 5 节给了一条路线。
5. **多出来的不只是可视化配置。** 设计器只是编辑入口，实质多了一层运行时：沙箱、租约、门禁、事件、触发方式和交付，见第 4 节。反过来，内置模板比 Local 薄，Local 有的四样东西没有带过来，见 2.3。

## 1. 谱系

| 版本 | 和这个问题有关的改动 |
|---|---|
| 0.1.0、0.2.x | 只有 Local。0.1.0 的记录里已经同时有 Classic 和 Portable 两种 edition |
| 0.3.0 | 第一次出现 "platform edition"。同一版写了 "Integrate the original workflows as LoopForge Local under `local/`" |
| 0.4.0 | 交付类 SOP 增加「发起 MR」节点，对应迁移 `033_generic_sop_mr_node.sql` |
| 2026-11-19 | 提交 `451d38c8` 把 LoopForge Local 标为 Legacy。文档给出的方向是用 MCP 连接一个运行中的 LoopForge 实例 |

出处都是 `CHANGELOG.md` 和 `docs/local/usage.md`。哪种 edition 出现得更早，仓库里没有写。

还有一处旁证。Local 的产物叫 `tech-design.md`、`change-report.md`、`review-report.md`、`test-report.md`、`knowledge.md`，这五个名字在平台的 Go 源码里都能找到。它们都出现在同一份“不应进入代码改动”的名单里（`internal/gitwork/exclude.go`），`change-report.md` 还出现在门禁命令的改写规则里（`internal/domain/verification.go:44`），`knowledge.md` 是平台认的知识沉淀产物的文件名。名单里同时有不少仓库里别处没出现过的文件名，所以只能说同名，不能据此断定每一处都来自 Local。

## 2. 流程对应

### 2.1 内置模板

新装的平台带四个内置 SOP，都在 `migrations/seed/001_public_catalog.sql` 的 `generic_templates` 里。每个模板是一张 SOP 图加一组 Agent。Agent 用的是 CodeBuddy 执行器，各挂一条通用规则，没有挂技能和 MCP。

| 模板 | 名称 | 节点顺序 |
|---|---|---|
| `issue-fix-production` | 通用缺陷修复 SOP | 需求定型 → 方案设计 → 开发实现 → 独立评审 → 测试验证 → 人工验收 → 发起 MR → 交付汇总 |
| `generic-backend-delivery` | 通用后端交付 SOP | 同上 |
| `generic-frontend-delivery` | 通用前端交付 SOP | 同上 |
| `generic-product-delivery` | 通用产品方案 SOP | 需求定型 → 方案设计 → 独立评审 → 人工验收 → 交付汇总 |

三个代码交付模板的图完全一样，只有每个角色提示词开头那句“工作领域”不同。下面以 `issue-fix-production` 为例。它是一条直线，7 条边都是 `when: success`；7 个 Agent 节点都是 `maxAttempts: 2`，各声明一个必需产物；人工验收是 approval 节点，`rejectTo` 指向开发实现。

部署里项目下的 SOP 是从模板复制出去的副本。迁移 033 的注释写明，已经采用的项目副本不会被改写。所以副本可能和内置模板不一样，以你平台界面上看到的为准。

### 2.2 阶段与节点对照

| 环节 | Local（Portable） | 平台内置 SOP | 不一样的地方 |
|---|---|---|---|
| 需求 | REQUIREMENT，协调者本人做，写 `requirement-report.md` | `clarify` 需求定型，一个 Agent，写 `requirement.md` | 两边都要求先定范围和验收标准，都不许开始编码。平台没有“用户确认”这一步 |
| 设计 | DESIGN，架构师写 `tech-design.md` 和 `execution-plan.md` | `design` 方案设计，写 `design.md` | 内容相近：最小方案、影响、风险、验证计划。Local 多一份给执行者分工用的执行计划 |
| 实现 | IMPLEMENT，开发者写 `change-report.md` | `implement` 开发实现，写 `implementation.md` | 内容相近：按需求和方案做，范围最小 |
| 评审 | REVIEW，审查员写 `review-report.md` | `review` 独立评审，写 `review.md` | 内容相近：独立审查，按严重程度列问题，阻断问题必须写明。评审不通过之后的走向不同，见 3.4 |
| 测试 | TEST，测试工程师写 `test-report.md` | `test` 测试验证，写 `test-report.md` | 内容相近：跑项目真实的测试和构建，报告命令、结果和未验证范围。谁能改生产代码不同，见 2.3 |
| 人工停点 | 需求报告之后必停；manual 模式下设计、评审、测试也各停一次 | `accept` 人工验收，在测试之后、发起 MR 之前；拒绝就回到开发实现 | 位置不同：Local 停在前头，平台停在后面 |
| 知识沉淀 | KNOWLEDGE，可选阶段 | 没有这个节点 | 见 2.3 |
| 汇总 | SUMMARY，协调者写 `workflow-summary.md` | `deliver` 交付汇总，写 `delivery.md` | 内容相近 |
| 交付代码 | 不提交。Classic 另有 `/git-commit` 命令，在流程之外单独用 | `mr` 发起 MR：提交、推送、开 MR/PR，写 `mr-body.md` | 平台多一个节点，配了两道门禁 |

### 2.3 内置模板没有带过来的四样东西

1. **知识沉淀阶段。** Local 有可选的 KNOWLEDGE 阶段，由知识工程师判断有没有值得沉淀的知识，有就写报告。内置 SOP 没有这个节点，内置 Agent 也没打开知识库开关。平台上另有一套做法：给 Agent 打开“团队知识库”开关后，它会拿到一个只读的知识库 MCP 和一条使用规范，规范要求把新知识写到工作区根目录的 `knowledge.md`。这个文件会被平台认作知识候选，经人工提交、审核后才写回知识库。代码在 `internal/knowledge/rules.go` 和 `internal/domain/knowledge.go`。
2. **评审不通过自动回到实现。** 见 3.4。
3. **测试角色不碰生产代码。** Local 两种模式都规定测试角色只能改测试和测试报告，发现生产缺陷就让阶段失败，交回实现。平台测试节点的提示词是“必要时修复问题并复测”，没有限定只能改测试文件。
4. **动手之前的需求确认。** Local 在需求报告之后必须停下来等用户确认。内置 SOP 是提交 pass 就进入设计，人工停点挪到了测试之后。

## 3. 机制对应

平台跑一次 SOP 的过程是：入口创建一个 run，引擎为这个 run 起一个调度循环，就绪的节点各自走一遍执行管线，产物和事件写进数据库。下面按概念逐项对照。

### 3.1 对照表

| 概念 | Local | 平台版 | 代码位置 |
|---|---|---|---|
| 流程定义 | Portable 是 `config/workflow.json` 按任务大小给出的一条线性阶段序列，每个阶段之后的去向写死。Classic 是 `routing_table` 里的转移规则 | 一张有向无环图。节点有 `agent`、`script`、`command`、`approval`、`sop` 五类，边表示上游成功后才能开始，不允许成环 | `internal/engine/workflow_graph.go` |
| 谁来编排 | 宿主的主线程，也就是模型。它按技能说明调用 `workflow_state.py`，决定下一步派谁 | Go 引擎，没有模型参与调度。每个 run 一个 goroutine，依赖都成功的节点才会被调度，互不依赖的节点并行 | `node_execute.go:16`、`workflow_graph.go:11` |
| 角色是什么 | 清单里的逻辑角色：3 行角色文件，加核心规则和阶段规则 | 目录里的一个 Agent：执行器、模型、提示词、规则、技能、MCP、门禁、Loop | `internal/engine/assets.go` |
| 一次执行是什么 | 宿主的一个 subagent，直接在项目目录里工作 | 沙箱里一次独立的编码 CLI 会话。内置 10 种执行器，CodeBuddy、Codex、Claude Code 等。同一个 run 的所有节点共用一个工作区 | `internal/repo/catalog.go`、`internal/runtime/runner.go`、`run_environment.go` |
| 任务提示词怎么组成 | `build_stage_prompt.py` 生成阶段任务书，规则、角色边界、上游交接都写在任务里 | 引擎生成节点任务书。规则和技能不写在任务里，落进工作区后作为系统提示词传给 CLI | `build_stage_prompt.py`、`internal/engine/prompt.go` |
| 上游产物怎么传 | 脚本从上游报告里抽出指定章节，正文写进提示词 | 产物文件挂到 `.agentflow/inputs/<节点>/`，提示词里只列路径、哈希和大小，并写明正文不内联。直接上游节点的最终回复会内联 | `artifacts.go:25`、`prompt.go:114` |
| 规则怎么到执行者手里 | Portable 随提示词内联。Classic 是装进仓库的 `.claude/rules/`，由宿主自己加载 | 每次调用把规则、技能、MCP 写进沙箱工作区的 `.agentflow/`，再由各 CLI 的适配器接到自己的配置入口 | `internal/runtime/materialize.go:34` |
| 结论怎么提交 | 协调者跑 `workflow_state.py finish`，结果是 completed 或 failed | 执行者自己调用 MCP 工具 `submit_gate_result`，四选一：`pass`、`rework`、`fail`、`human` | `internal/engine/gate_submit.go`、`internal/gatemcp/server.go` |
| 客观校验 | `finish` 时校验产物格式和结论文字 | 产物契约只检查声明的文件存在。其余靠配置的门禁：`command` 门禁跑命令，`mr` 门禁由引擎去托管平台查证 | `artifacts.go:240`、`gate_mr.go:40` |
| 返工 | 阶段失败：评审回到实现，其余阶段原地重做；同一阶段失败 2 次后流程 blocked | 门禁策略为 `loop` 时带着失败原因再调用一次执行者；`rework` 结论和人工验收的拒绝都按 `rejectTo` 打回上游 | `node_execute.go:848`、`node_outcome.go:50`、`run_ops.go:271` |
| 人工介入 | `approve`。需求报告必须用户确认；manual 模式下设计、评审、测试也各停一次 | approval 节点，可以拒绝并打回；执行者提交 `human` 时暂停；自纠轮次用完转人工 | `node_outcome.go:13`、`run_ops.go:140` |
| 状态与记录 | `workflow-state.json`，一个本地文件 | 数据库里的 run、节点运行、事件和遥测。每个节点记录 token 用量 | `internal/engine/observability.go:31` |
| 中断之后 | `resume` 读状态文件，告诉协调者从哪里继续 | 租约加心跳。进程重启后由 `ResumeInterruptedRuns` 接着跑，节点可以续用上次的 CLI 会话 | `run_recovery.go:83`、`:107` |
| 怎么触发 | 用户在宿主里输入 | 手动运行、Issue 派发、定时任务、对话工作区，SOP 节点里还可以嵌套子 SOP | `run_start.go:37`、`internal/httpapi/dispatch.go:213`、`schedule.go:457` |
| 交付代码 | 不提交。Classic 的 `/git-commit` 在流程之外 | 在工作分支上提交、推送、开 MR/PR，两道门禁查证 | `internal/engine/gate_mr.go`、`docs/learning/mr.md` |

### 3.2 提示词的组成

两边的任务提示词骨架很像，都是“角色和规则、上游交接、要交什么、怎么算完成”。下表左列是 Portable 的 `build_stage_prompt.py` 生成的各节，右列是平台引擎生成的各节。

| Portable 阶段任务书 | 平台节点任务书 |
|---|---|
| 标题行：角色、执行主体、写入级别、项目根目录、产物根目录 | `# 节点任务书`：执行角色、任务说明 |
| `## 强制规则`，核心规则全文，8 条 | 不在任务里。规则全文写进系统提示词 `agent-system.md` |
| `## 当前阶段规则` | 没有单独的阶段规则，内容就在角色提示词那一段里 |
| `## 自动选择的专项规则` | 没有对应物 |
| `## 角色边界` | 系统提示词里只有角色名 |
| `## 精简上游交接`，从上游报告里抽出来的章节正文 | `## 上游节点输出`，直接上游节点的最终回复；`# Upstream artifacts`，祖先产物的路径清单 |
| `## 允许输入` | 同上这份清单，文件在 `.agentflow/inputs/<节点>/` 下 |
| `## 必需输出`，路径和模板 | `## 交付物` 和 `# Required artifact contract`，只有路径，没有模板 |
| `## 执行要求` | 没有对应物 |
| `## 完成前自检`，让执行者自己跑一遍校验脚本 | 没有。执行者结束后由引擎校验 |
| `## 上下文与工具预算` | 没有对应物 |
| 没有对应物 | `## 失败反馈与重试`、`# Workspace layout`、`# 必须提交节点终态` |

厚度相差很大：

- 平台内置角色自己写的提示词只有一段话。普通角色的正文是 65–196 个字符，「发起 MR」是 815–821 个，后面都接同一段 67 个字符的结尾。规则是一条 184 个字符的通用规则。
- 引擎在每个节点前后固定拼上的部分，任务书标题、交付物、产物清单、产物契约、提交终态的说明，大约是 1,200–2,300 个字符。系统提示词，也就是角色名、规则全文和 MCP 用法提示，大约 480 个字符。这些数是把源码里的字符串按缺陷修复 SOP 的三个节点拼出来的，不是从真实运行里抓的。
- Portable 的固定部分实测是 74–122 行、约 2,600–4,900 个字符，内容几乎全是方法论：核心规则、阶段规则、角色边界、执行要求。
- Classic 的 7 个角色文件是 91–261 行，另有 9 个规则文件。

也就是说，平台内置模板里属于方法论的内容，只剩角色那一段话和一条规则，其余都是格式和交付方式的说明。Local 里那些具体的做法，比如评审怎么分级、测试怎么选层级、计划里的测试不能推给测试阶段，都没有带过来。我的理解是模板只是通用起点，项目要自己改。但“流程搬到了平台”并不意味着这些做法会自动出现。

**用 Claude Code 做执行器时，平台是这样调用的**（`internal/runtime/provider_claude.go`）：以无交互模式运行；`--setting-sources user` 只加载用户级设置；`--system-prompt-file` 指定 `agent-system.md` 作为本次会话的系统提示词；有技能时用 `--plugin-dir` 挂载；权限是 `bypassPermissions`。Local 是把资产装进仓库的 `.claude/` 目录，由 Claude Code 自己发现。两种方式走的是不同的入口。

### 3.3 上游产物怎么传

Portable 用脚本从上游报告里抽章节，正文写进提示词。issue 49 存下来的五份阶段提示词里，这部分是 13,738–58,725 个字符，占各份提示词的 68%–91%。

平台不把正文放进提示词。祖先节点的产物文件挂在 `.agentflow/inputs/<节点>/` 下，提示词里每个产物只占大约 220 个字符，像这样（字节数是示意）：

```
## clarify / clarify

- path: `.agentflow/inputs/clarify/requirement.md`
- sha256: `…`
- bytes: 5231

Read this file; the body is not inlined in the prompt.
```

执行者要自己读文件。另外，直接上游节点的最终回复会整段内联在 `## 上游节点输出` 里。同一个 run 的节点共用一个工作区，前面节点写在根目录的报告通常还在原地；工作区被重建过的话，引擎会把归档的产物补回来。

两边的取舍不同。Local 是把抽出来的章节全量放进提示词，平台是按需读取。对上下文和 token 的影响方向应该不一样，但平台上的实际用量没有量过。

### 3.4 结论、门禁与返工

这一部分差别最大。

**Local（Portable）。** 执行者交回报告后，协调者跑 `workflow_state.py finish`。`--result completed` 时脚本校验产物：必需的文件都在，必填章节齐全，没有残留的 `{{...}}` 占位符，审查报告的结论必须明确是通过，产物在 `prepare` 之后有过改动。校验不过，协调者就提交 `--result failed`。阶段失败后的去向是写死的：评审失败回到实现，其他阶段原地重做；同一个阶段失败 2 次，整个流程变成 blocked。另外，协调者还会用追加消息的方式让同一个执行者返工，这种返工状态文件不记录。

**平台。** 执行者做完后自己调用 MCP 工具 `submit_gate_result`，提交一个结论：

| 结论 | 引擎的处理 |
|---|---|
| `pass` | 继续做客观校验，通过后流转到下游 |
| `rework` | 打回到这个节点的 `rejectTo`。目标节点和它的下游全部重置，理由作为反馈带给目标节点。节点没配 `rejectTo` 时按 `fail` 处理 |
| `fail` | 节点失败。内置节点是 `maxAttempts: 2`，第一次失败会带着原因重跑一次，再失败 run 才结束 |
| `human` | 暂停等人确认，必须写明 `actionRequired` |

客观校验分两步。产物契约只检查声明的文件存在、是普通文件、不超过 1 MiB。然后是配置的门禁：`command` 门禁跑一段命令，`mr` 门禁由引擎去托管平台查证。门禁不过时按门禁自己的策略走，`loop` 是把失败原因写进提示词再调用一次执行者，`reject` 是打回，`fail` 是失败，`human` 是转人工。每一步都记成事件和遥测。

**内置模板里，评审不通过不会自动回到实现。** 这一点可以在代码里核对：

1. 评审节点没有配 `rejectTo`，也没有门禁。它唯一受检查的是 `review.md` 这个文件存在。
2. 引擎不读 `review.md` 的内容。非测试的 Go 源码里没有解析 REJECT 的地方，`review.md` 这个文件名一次都没有出现过。
3. 所以评审员提交 `fail` 时走的是上表第三行：先重跑一次评审，再失败就整个 run 失败，等人来重试或打回。

也就是说，内置模板里评审发现问题之后，要么评审员提交 `human` 暂停，要么 run 失败后由人打回。想补上“评审不通过自动回到实现”，有两种配法：

- 给评审节点配 `rejectTo: implement`。评审员才能选 `rework`，引擎才会自动打回。自动打回的默认预算是 1 次，用完转人工，可以用 `maxReworks` 调整。
- 给评审节点加一条 `command` 门禁，去 `review.md` 里查结论行。引擎里已经有针对 `ALL_GREEN = true`、`NEED_HUMAN = true` 这类结论行的防呆改写（`internal/engine/gate_bind.go`），说明这种配法是有人在用的。

**「发起 MR」是内置模板里唯一配了门禁的节点。** 它有两道门禁。`mr-pushed` 是一段 1,194 个字符的脚本，逐个仓库检查没有未提交的改动、当前在工作分支上、HEAD 已经推到远端。`mr-opened` 由引擎去查 MR。节点开了 Loop，最多 2 轮，用完转人工。

这道门禁查的是仓库和远端的真实状态。Local 的校验只看报告的格式和结论文字，测试是不是真的跑了、代码是不是真的推了，没有机器检查。

## 4. 平台多出来的能力

Local 没有、平台有的东西，集中在运行时这一层：

- **执行环境。** 节点在沙箱里跑，内置模板用的是 Docker 沙箱。Local 直接在项目目录里改代码。
- **触发方式。** 手动运行、Issue 派发、定时任务、对话工作区，SOP 里还能嵌套子 SOP。
- **中断恢复。** run 有租约和心跳，进程重启后能接着跑。
- **可观测。** 每个节点记录 token 用量，包括输入、输出、缓存读写和成本；事件和遥测入库。Local 的 token 用量要自己去翻宿主的会话文件。
- **门禁和交付。** 命令门禁、MR 查证、工作分支和「发起 MR」节点。
- **团队知识库。** 见 2.3。

## 5. 读平台源码的路线

按这个顺序读，每一步都能和 Local 的某处对上。`docs/learning/` 下已经有五篇平台侧的笔记，最后一列给出对应的位置。

| 顺序 | 读什么 | 对应 Local 的哪一部分 | 已有笔记 |
|---|---|---|---|
| 1 | `migrations/seed/001_public_catalog.sql` 里 `generic_templates` 的 `Workflow.nodes`、`edges` 和 `Agents` | Portable 的 `config/workflow.json`、`agents/manifest.json` | 无 |
| 2 | `internal/engine/workflow_graph.go`：`readyNodes`、`validateNode`、`validateDAG` | 阶段的先后和去向 | `code-reading-guide.md` 主题三 |
| 3 | `internal/engine/node_execute.go:16` 的 `execute`，到 188 行：心跳、租约、并行调度 | 协调者“看状态，派下一个” | `node_execute.md` 2.1、`engine.md` 第三节 5、`code-reading-guide.md` 主题三 |
| 4 | 同一文件的 `executeNode`，319 行起：一个节点的 15 步管线 | `prepare`、`assign`、`start`、`finish` | `node_execute.md` 2.4 |
| 5 | `internal/engine/prompt.go` 和 `artifacts.go`：任务书怎么拼，上游产物怎么挂 | `build_stage_prompt.py` | `engine.md` 第三节 4 和 8 |
| 6 | `internal/engine/gate_submit.go`、`node_outcome.go`，以及 `run_ops.go` 的 `Approve`、`Reject`、`Retry` | `workflow_state.py` 的 `command_finish`、`command_approve` | `node_execute.md` 3.5、`engine.md` 第三节 6 和 7、`code-reading-guide.md` 主题一和主题三 |
| 7 | `internal/runtime/materialize.go` 和 `provider_claude.go`：Agent 定义怎样落到工作区 | Local 的安装器 | `code-reading-guide.md` 主题四 |
| 8 | `internal/engine/gate_mr.go`：MR 门禁 | 无 | `mr.md`、`code-reading-guide.md` 主题一 |

run 是怎么创建的，见 `docs/learning/run_start.md`，对应 Portable 的 `init`。

种子文件里还有一个不依赖模型的示例流程「平台验收 · 脚本与审批」，是脚本、人工审批、脚本三个节点，描述写着“无需模型密钥”。第一次想看清 approval 节点和 `rejectTo` 的行为，用它最省事。

## 6. 没有核实的部分

- 平台上没有量过一次运行的 token 用量和耗时。3.3 节对上下文的判断只是方向上的。
- 3.2 节平台一侧的字符数是按源码字符串拼出来的，不是从真实运行里抓的提示词。
- 3.4 节的结论来自读代码和读种子文件。评审提交 `fail` 会先重跑一次、自动打回的预算是 1 次、Loop 每轮是重新调用执行者，都没有在真实运行里观察过。
- 用 Claude Code 做执行器时，仓库里自己装的 Local 资产会不会被加载，是按 `--setting-sources user` 的参数含义推断的，没有实测。
- 种子文件是内置模板。平台上的项目副本可能已经改过节点、门禁和角色提示词。
- 平台源码只读了和流程、提示词、门禁直接相关的部分。对话工作区、需求澄清、定时集成、预览这些没有看。
- 1 节里那些同名的文件是不是都来自 Local，没有找到说明。

## 7. 2026-11-29 复核：合入 v0.4.3 之后的变化

正文是按 v0.4.1 时的代码写的。仓库合入 v0.4.3 和其后的上游 main 之后，我重新核对了内置模板的种子文件，有五处不同：

1. **模板名称。** v0.4.3 起内置模板改叫「通用缺陷修复 LOOP」等，界面上的「SOP」也改叫「LOOP」（迁移 `043_loop_terminology.sql`）。图的形状和角色提示词没有变，2.2 的对照仍然成立。
2. **知识沉淀（2.3 第 1 条）。** v0.4.3 还是正文写的那样。上游 main 在 v0.4.3 之后又改了一次（#1434，尚未发版）：知识库改为每位用户自己接入只读连接器，并且可以绑定到 LOOP 的节点和对话上；`knowledge.md` 那一套挪进了 legacy 代码。这部分以 `docs/KNOWLEDGE_ARCHITECTURE.md` 为准，我没有细读。
3. **评审不通过（2.3 第 2 条、3.4）。** 三个代码交付模板的评审节点仍然没有配 `rejectTo`，结论不变。上游在 v0.4.3 里给「通用产品方案 LOOP」单独补了一条迁移 `044_product_delivery_review_rework.sql`，它的注释和 3.4 的结论一致：评审节点没有 `rejectTo` 时，REJECT 会让整个 run 失败。
4. **示例流程的沙箱。** 第 5 节提到的「平台验收 · 脚本与审批」，v0.4.3 起改用 `generic-docker` 沙箱，不再是 `local`。
5. **提示词字符数。** 3.2 里的数是按 v0.4.1 时的内置角色提示词量的。v0.4.3 只改了「发起 MR」提示词里的一个词，多 1 个字符，其余角色没变。
