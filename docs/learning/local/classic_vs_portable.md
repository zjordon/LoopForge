# LoopForge Local：Classic 与 Portable 两种 Edition 的比较

> 整理自 2026-11-25 至 11-26 对源码与配置文件的核对。
> Classic 的样本：`examination-system` 项目里 `npx loopforge-cli@0.2.2 install claude` 的安装结果（本文引用的角色、规则、运行时说明和 skill 文件与仓库 `local/.claude/` 一致），以及一个跑完的真实任务（issue 48，`size_class: large`）。
> Portable 的样本：LoopForge 仓库 `local/skills/` 下的源码与配置（本机安装的版本在角色、规则、模板和提示词脚本上与它一致），以及一个跑完的真实任务（issue 49，`size_class: large`）。两个任务的 token 数据都取自本机的 Claude Code 会话记录。
> 环境为 Windows 11、Claude Code 2.1.325、Python 3.13。

## 0. 先说结论

1. **两者产品目标相同，阶段流程几乎一致**（都是需求 → 设计 → 实现 → 审查 → 测试 → 知识 → 汇总），使用者的主干体验差别不大。
2. **运行方式有实质差别，不只是目录结构**。最根本的一条：Classic 是纯提示词驱动，状态读写全靠模型遵守文字约定；Portable 多了一层 Python 脚本来管理生命周期和校验产物。
3. **没有证据表明换 edition 本身能省 token**。两次真实运行，Portable 用了 1.79 亿，Classic 用了 3.55 亿。但 Classic 那次的代码改动量约是两倍，还断过电；按每千行改动折算，两次在同一水平（见第 7 节）。
4. **角色划分一样，提示词里的规则大体同源，不一样的是组织方式**（见 2.2）。Classic 的 7 个 agent 在 Portable 里都有对应的角色。Classic 每个角色开工前要读 437–735 行指令，分散在 4–7 个文件里；Portable 由脚本拼成一份 74–122 行的提示。会改变实际行为的差别有 6 处。
5. **综合看 Portable 更好，但两种模式都已被上游标为 Legacy**（见第 8 节）。它好在定义清晰、流程可控，不在省钱，也不在交付质量更高。

## 1. 相同的部分

| | 说明 |
|---|---|
| 阶段流程 | 小任务走单 agent 精简路径；中大型任务走 7 阶段 |
| 需求确认 | 都要求用户确认需求报告后才能进入设计 |
| 产物位置 | 都落在 `artifacts/{task_slug}/` |
| 产物种类 | 需求报告、技术方案、执行计划、变更报告、审查报告、测试报告、知识报告、总结 |
| 审查回退 | 审查有阻断问题时都打回实现阶段重做 |
| 角色划分 | architect、developer、code-reviewer、test-engineer、knowledge-engineer、汇总、solo-developer，两边一一对应 |
| 需求阶段 | 都由主线程自己做，不派子 agent；用户确认后才能进设计 |
| 审查判定 | P0 / P1 / P2 三级，有 P0 或 P1 就打回 |
| 测试原则 | 按风险选层级、沿用项目现有测试体系、只能改测试文件、区分 passed / failed / blocked / not-run |
| 对宿主的要求 | 中大型任务的设计、实现、审查、测试都要用独立的子 agent 执行 |

## 2. 运行方式的差别

### 2.1 状态管理：文字约定 vs 脚本强制

**Classic**

状态怎么读写，全部写在 `.claude/runtime/workflow-state-spec.md` 里，是给模型看的文字约定：哪些字段、谁能写哪些、状态怎么流转、哪些字段不可变。没有任何代码保证模型照做。

实际任务里的表现：各角色按约定自由追加 `decisions[]`，一个任务下来积累 48 条，字段名有 41 种；状态文件约 49KB。

**Portable**

有一组 Python 脚本（`scripts/workflow_state.py` 等）管理生命周期。主线程每个阶段调用：

```
prepare --emit-prompt   →  生成产物模板、记录基线、输出该阶段的提示词
start                   →  标记阶段开始
finish                  →  校验并标记结束
```

状态文件模板里每个阶段的字段是固定的（`executor_role`、`executor_type`、`executor_id`、`artifact_baseline`、`helpers` 等）。

代价是多了一层依赖：主线程必须正确调用脚本，而且必须有可用的 Python。`SKILL.md` 写明 Python 不可用时要降级到手工模式（`references/manual-runtime.md`）。

### 2.2 角色：7 个独立 agent vs 2 个通用执行器

先说结论：**角色是一样的，提示词里的规则也大体同源；不一样的是规则放在哪里、怎么送到模型面前。** 另外有 6 处差别会改变实际行为，列在本节最后。

#### 角色对照

**Classic** 在 `.claude/agents/` 放 7 个 Claude Code agent，每个角色一份定义文件：

`solo-developer`、`architect`、`developer`、`code-reviewer`、`test-engineer`、`knowledge-engineer`、`leader`

**Portable** 只装 2 个 Claude Code agent：

| agent | 作用 | 权限 |
|---|---|---|
| `devflow-stage-executor` | 通用阶段执行器，每次扮演一个逻辑角色 | 可写 |
| `devflow-research-helper` | 只读调研 | 只读 |

逻辑角色定义在 skill 内部的 `agents/manifest.json` 里，由 `build_stage_prompt.py` 在运行时按阶段拼成提示词，再交给 `devflow-stage-executor`。也就是说 Portable 的「角色」是动态组装的提示词，不是 Claude Code 层面的独立 agent。manifest 里列了 10 个逻辑角色：8 个阶段角色和 2 个只读助手。

逐个对下来，Classic 的 7 个 agent 在 Portable 里都有对应：

| 阶段 | Classic | Portable 逻辑角色 |
|---|---|---|
| 需求 | 主线程 + `brainstorming` skill，另派一个只读 explorer 做代码调研 | `requirement-owner`，主线程执行，调 `devflow-clarify-requirements` skill，可派只读助手 |
| 设计 | `architect`，调 `tech-design` skill | `architect` |
| 实现 | `developer`，可再派 sub-developer | `developer` |
| 审查 | `code-reviewer` | `code-reviewer` |
| 测试 | `test-engineer` | `test-engineer` |
| 知识 | `knowledge-engineer`，调 `knowledge-distillation` skill | `knowledge-engineer` |
| 汇总 | `leader`，独立 agent | `summarizer`，主线程执行 |
| 小任务 | `solo-developer`，独立 agent | `solo-developer` |
| 只读调研 | Claude Code 内置的 `explorer` 类型 | `code-explorer`、`knowledge-retriever` |

需求阶段两边都规定由主线程自己做、不派子 agent。Portable 只是给「主线程做需求」起了个名字（`requirement-owner`），Classic 没有为它单独建角色文件。汇总则相反：Classic 派独立的 leader agent，Portable 规定由主线程兼任。

#### 提示词放在哪里、有多长

**Classic** 的角色提示词分三层：

1. 角色文件本身。7 个文件合计 986 行，最长的 developer 有 261 行。
2. 角色文件「启动协议」要求它去读的文件：`runtime/workflow-state-spec.md`（下表的「状态规范」，166 行）、`rules/global.md`（145 行）、本角色的规则文件，以及要调用的 skill 或 checklist。
3. 主线程派发时现写的几句话，必含内容规定在 `/start-devflow` 的 4.2 节。

把前两层按角色文件的「启动协议」加起来：

| 角色 | 角色文件 | 另外要读的 | 合计 |
|---|---|---|---|
| architect | 138 行 | 状态规范、global、architect、tech-design skill 及模板 | 693 行 |
| developer | 261 行 | 状态规范、global、developer、lang-golang、sql-standard | 735 行 |
| code-reviewer | 174 行 | 状态规范、global、code-review、sql-standard、lang-golang、审查 checklist | 719 行 |
| test-engineer | 91 行 | 状态规范、global、tester（语言规则按需，未计） | 437 行 |
| knowledge-engineer | 112 行 | 状态规范、global、knowledge-engineer、knowledge-distillation skill | 562 行 |
| leader | 105 行 | 状态规范、global、leader | 445 行 |
| solo-developer | 105 行 | 状态规范、global、developer、lang-golang、sql-standard | 579 行 |

合计 437–735 行，约 1.0 万–1.7 万字符，分散在 4–7 个文件里。其中流程协议占了不小的比重：状态规范整篇是 `workflow-state.json` 的读写说明；角色文件正文里，「启动协议」、写回状态、dispatch 这几段约占四分之一（按非空行算）。

实际读多少由模型决定。issue 48 的状态文件里，角色自己记录的 `rules_loaded` 显示 architect 读了 6 个规则文件，角色文件只点名了 `global` 和 `architect` 两个。

**Portable** 每个阶段的提示词由脚本一次拼好，角色自己的说明只有 3 行：

| 段落 | 内容 | 来源 |
|---|---|---|
| 任务头 | 角色、执行主体、写入级别、项目根目录、状态文件、产物目录 | manifest 和状态文件 |
| 强制规则 | 8 条核心规则，每个阶段都一样 | `rules/core.md` |
| 当前阶段规则 | 本阶段的 3–7 条规则 | `rules/stages/<阶段>.md` |
| 自动选择的专项规则 | 前端、后端、Go、SQL、设计稿，命中才带 | `rules/manifest.json` |
| 角色边界 | 一段话 | `agents/devflow-<角色>.md` |
| 精简上游交接 | 从上游产物里抽出的章节，见 2.3 | 脚本抽取 |
| 允许输入、必需输出 | 输入清单；输出文件和对应模板 | manifest |
| 执行要求、完成前自检、上下文与工具预算 | 固定文字和自检命令 | 脚本写死 |

我在临时目录里用脚本把每个阶段的提示词都生成了一遍（不含上游交接）。固定部分是 74–122 行、约 2,600–4,900 字符：SUMMARY 最短（74 行），命中 3 个专项规则的 DESIGN 最长（122 行）。检索助手的提示也由脚本生成，约 35 行。

按字符算，Portable 的固定部分是 Classic 的 20%–45%，多数角色在四分之一上下。差距主要来自流程协议：Classic 的角色要自己读写 `workflow-state.json`、记录加载了哪些规则、完成后向主线程发事件，这些说明每个角色文件里都有一遍；Portable 把它们交给脚本，提示里只剩一句「不得修改 workflow state」。

#### 提示词内容逐角色对比

先看规则写在哪、有几条：

| 角色 | Classic | Portable |
|---|---|---|
| 需求 | 没有专门的规则文件，写在 `/start-devflow` 的 Step 3.5 和 `brainstorming` skill 里 | 5 条阶段规则，加专用的 `devflow-clarify-requirements` skill |
| architect | `architect.md` 5 条，角色文件里的 Step 1–6，`tech-design` skill | 6 条，加模板 |
| developer | `developer.md` 4 条，角色文件里的 Step 1–7 | 7 条，加模板 |
| code-reviewer | `code-review.md` 6 条，角色文件里的 Step 0–5，38 行的审查 checklist | 7 条，加模板 |
| test-engineer | `tester.md` 6 条 | 6 条，加模板 |
| knowledge-engineer | `knowledge-engineer.md` 5 条，`knowledge-distillation` skill | 4 条，加模板 |
| 汇总 | `leader.md` 5 条 | 3 条，加模板 |
| 小任务 | 复用 `developer.md`，角色文件里的 7 步 | 4 条，加模板 |

Portable 的阶段规则大多能把 Classic 对应角色的规则逐条对上，测试这一段最明显：`tester.md` 的 6 条和 `rules/stages/test.md` 的 6 条讲的是同一套东西。所以「提示词大致相同」在规则这一层是成立的。

逐角色看，相同的和不同的如下：

| 角色 | 相同 | 不同 |
|---|---|---|
| 需求 | 主线程做；用户确认后才能进设计；不写 `docs/superpowers/specs`，不提交 git，不调 `writing-plans` | Classic 用通用的 `brainstorming` skill（164 行，英文）：一问一答，需求再清楚也要问一次，还带一个可选的浏览器可视化工具。Portable 用专用的澄清 skill（62 行）：先把问题分成「证据已解决、安全默认值、需用户决定」三类，每轮最多问 3 个，报告校验通过后做一次总确认 |
| 设计 | 先读需求报告再调研代码；产出技术方案和执行计划；API 有变动必须把 `api-docs.md` 列进计划；不写代码 | Classic 的技术方案用通用模板，9 章 169 行，含现状分析、上线方案、灰度策略、排期；执行计划是 YAML `parallel_tasks`，每个任务带绝对路径白名单、至少 5 行伪代码和验收项，任务之间不许有依赖。Portable 的技术方案模板 7 节 30 行，只保留背景、证据、方案、影响、风险、回滚、验证；执行计划是 Markdown 任务块，写依赖、目标文件、动作、完成证据，允许有依赖；另外要求先盘点项目已有的测试能力 |
| 实现 | 只做计划内的事；最小修改，不顺手重构；不硬编码凭据；API 有变动要出接口文档；产出变更报告 | 谁写测试：Classic 留给 test-engineer，Portable 要求实现时就把计划要求的测试写完。并行：Classic 一个 developer 再派最多 6 个 sub-developer，Portable 一个执行者按批做，每批最多 3 个任务。接口文档：Classic 的角色文件里内嵌了约 80 行的格式要求，Portable 用 21 行的模板 |
| 审查 | P0 / P1 / P2 三级；有 P0 或 P1 就打回；只审不改；核对计划的验收项是否都通过；接口文档缺失或不一致都阻断 | 接口文档缺失时 Classic 记 P0，Portable 记 P1，结果都是打回。Portable 要求每条问题写明位置、触发条件、影响和证据，并检查验收标准是否落在合适的测试层级。Classic 的判定规则在角色文件、规则文件、checklist 里各写了一遍，Portable 只有一处 |
| 测试 | 按风险选层级；沿用项目现有体系，不引入新框架；只能改测试文件，发现生产缺陷打回 developer；真实执行，区分 passed / failed / blocked / not-run | Portable 多一张「验收标准 → 测试层级 → 用例 → 结果」的覆盖矩阵，产物只有 `test-report.md`；Classic 还要一份 `added-cases.md` |
| 知识 | 质量标准相同：可复用、具体、结论导向、精简，不重复已有内容 | Classic 必做，写到全局目录 `artifacts/knowledge/{task_slug}.md`，按业务知识、技术决策、踩坑记录等分类。Portable 是条件阶段，写到任务目录的 `05-knowledge/knowledge-report.md`，分事实、决策、经验、来源四节 |
| 汇总 | 读各阶段产物，写 `workflow-summary.md` | Classic 是独立的 agent；Portable 由主线程兼任，`finish` 时脚本会把所有阶段的产物重新校验一遍 |
| 小任务 | 串行做完计划、实现、自检、报告；超限就上报 | Classic 是独立的 agent，白名单最多 5 个文件，自己写总结，还要写至少 3 条知识。Portable 的小任务路由默认合并在一个上下文里做，规定不超过 3 个文件、不涉及接口和数据模型；后面还有单独的 SUMMARY 阶段，不做知识沉淀 |

#### 会改变实际行为的 6 处差别

1. **谁写测试。** Classic 的 architect 角色文件写明「测试文件由 TASK-04 test-engineer 补充，不放入 TASK-03 的实现白名单」。Portable 要求实现时就把计划要求的测试写完，不能推给 TEST 阶段。
2. **执行计划的格式和并行度。** Classic 是无依赖的并行任务清单，靠文件白名单保证互斥；Portable 是允许有依赖的任务块，遇到共享文件或迁移就串行。
3. **需求澄清的问法。** 一问一答、至少问一次，对比先分类、每轮最多问 3 个。这会改变和用户的对话轮数。
4. **知识沉淀是不是必做。** Classic 每次都做，并写进跨任务的全局目录；Portable 先判断有没有值得沉淀的新知识，没有就跳过。
5. **专项规则怎么选。** Classic 写死在角色文件里；Portable 由脚本扫描项目来定，比如有 `go.mod` 才带 Go 规则。issue 49 的 DESIGN 阶段命中了前端、后端、SQL 三个专项规则。
6. **状态和门禁由谁把关。** Classic 的角色自己读写 `workflow-state.json`，门禁靠角色自检，`rules/leader.md` 还规定 leader 逐阶段他审。Portable 的角色不碰状态，每个阶段结束由脚本校验产物，占位项没填、必要章节缺失、审查结论没写「通过」都不能 `finish`。

#### 两边各自的问题

**Classic**

- 同一件事写在多处，还会互相矛盾。`devflow-leader.md` 写明 leader「不审核各阶段产物报告」，`rules/leader.md` 却要求它做「全阶段门禁他审」。issue 48 里 leader 自己写了 8 条 `*_review` 决策，记录加载了 8 个文件，是按后者执行的。
- 规则加载清单写死在角色文件里。developer、code-reviewer、solo-developer 三个角色无条件要求加载 `lang-golang`，而 `lang-golang.md` 开头写着「仅当被改仓库主语言为 Go 时加载」。样本项目是 Python 项目，没有 `go.mod`，issue 48 里 code-reviewer 和 test-engineer 仍记录加载了它。
- 有一些失效的引用。角色文件指向的 `code-review.mdc`、`tester.mdc`、`runtime-adapter.md`，以及 brainstorming 和 knowledge-distillation 里的 `DevFlow Override` 段落，在 Claude Code 版的安装目录里都不存在。

**Portable**

- 角色说明只有 3 行，具体做法全压在阶段规则里。Classic 角色文件里那些手把手的步骤（比如 developer 的接口文档格式、sub-developer 的派发方式）在 Portable 里没有对应物。
- 交接按顶层章节选取，章节下面的小节原样带上，压缩效果不稳定。issue 49 的 DESIGN 提示词里，交接占了需求报告的 94%（见 2.3）。
- 拼出来的提示里也有和当前阶段无关的固定文字。例如 REQUIREMENT 由主线程自己执行，提示末尾却仍然写着「最多用 8 个要点向协调者返回」；核心规则里关于 DESIGN 和 SUMMARY 的条目，也会原样发给 TEST、REVIEW 这些阶段。

### 2.3 上游产物的传递方式

这一条和 token 消耗直接相关。

**Classic**：角色文件要求「读取上游方案」全文。例如 developer 的启动协议是读 `tech-design.md` + `execution-plan.md`。实际任务里 `tech-design.md` 有 1352 行、约 8.6 万字符，每次派发 developer 都要重新读一遍。

**Portable**：`workflow-contract.md:60` 写明「提示生成器从已验证产物中确定性提取当前角色所需章节作为精简交接；Agent 默认不再打开上游全文，只有交接缺失或矛盾时才读」。manifest 里为每个角色声明了精确的 `input_artifacts` 列表，提取哪些章节写死在 `build_stage_prompt.py` 的 `HANDOFF_HEADINGS` 里：

| 阶段 | 带进提示词的章节 |
|---|---|
| DESIGN | 需求报告 7 节里的 6 节，只去掉「目标与背景」 |
| IMPLEMENT | 执行计划 5 节全带；技术方案 7 节里的 4 节 |
| REVIEW | 变更报告 6 节全带；需求报告 3 节；执行计划 3 节 |
| TEST | 需求报告 1 节；执行计划 1 节；审查报告 3 节 |
| KNOWLEDGE | 技术方案 2 节；审查报告 1 节；测试报告 4 节 |

交接只按顶层章节挑选，章节下面的小节会原样带上，所以能省多少取决于被排除的章节有多大。issue 49 跑完后，主线程把五份阶段提示词留在了 `.devflow/stage-prompts/`，实际大小如下：

| 阶段 | 提示词 | 其中交接 | 各上游文件带进提示词的字符数（该文件现有的字符数） |
|---|---|---|---|
| DESIGN | 429 行 | 13,738（68%） | 需求报告 13,657（14,549） |
| IMPLEMENT | 825 行 | 49,071（87%） | 技术方案 27,202（47,068）、执行计划 21,787（24,170） |
| REVIEW | 1,097 行 | 58,725（88%） | 需求报告 6,297（14,549）、执行计划 20,810（24,170）、变更报告 31,535（38,665） |
| TEST | 522 行 | 25,587（76%） | 需求报告 3,688（14,549）、执行计划 6,603（24,170）、审查报告 15,213（17,340） |
| KNOWLEDGE | 822 行 | 55,078（91%） | 技术方案 28,550（47,068）、审查报告 5,227（17,340）、测试报告 21,218（25,755） |

括号里是上游文件现在的字符数。变更报告、审查报告、测试报告在提示词生成之后还被回填过，当时比现在小。

所以准确的说法是：**Portable 把「读哪些上游内容」从模型判断改成了脚本决定，Classic 没有这一层；但交接不是一小段摘要，压缩幅度因阶段而异。** DESIGN 几乎没有压缩，只去掉了「目标与背景」一节；REVIEW 少带两成多，IMPLEMENT 和 KNOWLEDGE 少带三到四成，TEST 少带一半多。

交接对总消耗的影响有限。提示词最多 6 万多字符，而各执行者的上下文后来到了 23–48 万 token（见第 7 节）。

### 2.4 并行度与嵌套派发

| | Classic | Portable |
|---|---|---|
| 并行子任务上限 | 6（`max_parallel_sub_developers: 6`） | 3（`max_batch_tasks: 3`） |
| 子 agent 能否再派发子 agent | 能。developer 角色「并行 dispatch N 个 sub-developer」 | 不能。适配器文档写明「不得让阶段 subagent 嵌套创建 helper」 |

### 2.5 失败与回退

**Classic**：`devflow.defaults.yaml` 的 `routing_table` 列了 16 条转移规则，包括 `*_failed → 原执行角色`、`CODE-REVIEW_failed → developer`。`workflow-state-spec.md` 规定 `failed` 时 `retry_count < 2` 重试，否则暂停报告。

**Portable**：`config/workflow.json` 里是 `max_stage_failures: 2`。回退规则写在契约文档里：`REVIEW`「阻断问题为零；否则回到 `IMPLEMENT`」（`workflow-contract.md:71`）。没有 Classic 那样的完整转移表。

### 2.6 人工确认门禁

| | Classic | Portable |
|---|---|---|
| 需求确认 | 要求确认，但靠提示词约束 | `required_approval_gates: ["REQUIREMENT"]`，`auto` 和 `manual` 都不能跳过 |
| 其他门禁 | `manual_gates` 配了 3 个（方案完成、审查通过、测试完成） | `manual_gates: ["DESIGN", "REVIEW", "TEST"]`，仅 `manual` 模式生效；`auto` 模式连续流转 |

### 2.7 知识沉淀：必做 vs 条件

**Classic**：TASK-05 必定执行。

**Portable**：KNOWLEDGE 是条件阶段。先判断有没有「新增且跨任务可复用的知识」，没有就执行 `decide-knowledge --decision skip --reason ...` 跳过并留下依据。

### 2.8 产物校验

**Classic**：没有脚本校验。靠角色自检和 leader 的门禁审核。

**Portable**：每个阶段的提示词末尾会附带一条「完成前自检」命令，调用 `validate_artifacts.py` 等脚本检查产物格式。设计阶段额外校验执行计划和设计稿。

### 2.9 单阶段操作

**Classic** 有 12 个斜杠命令，可以单独跑某一阶段：`/analyze-requirement`、`/design-solution`、`/develop-code`、`/review-code`、`/run-tests`、`/distill-knowledge`，以及 `/start-devflow`、`/status-devflow`、`/resume-devflow`、`/abort-devflow`、`/git-prepare`、`/git-commit`。

**Portable** 只有 `/devflow`。恢复任务是 `/devflow resume <slug>`。

### 2.10 可观测看板

只有 CodeBuddy 的 Classic 版有本地看板。Claude Code 的 Classic 版虽然装了 `agent-observability` 技能文件，但接线是断的（详见 `claude-devflow.md` 第 5.2 节）。Portable 的两个技能里没有这个组件。

## 3. 安装结果的差别

以 Claude Code 为宿主，装进项目 `.claude/` 的内容：

| 目录 | Classic | Portable |
|---|---|---|
| `agents/` | 7 个角色文件 | 2 个执行器文件 |
| `commands/` | 12 个命令文件 | 无 |
| `rules/` | 9 个规则文件 | 无 |
| `skills/` | `agent-observability`、`brainstorming`、`knowledge-distillation`、`tech-design`、`writing-plans` | `devflow`、`devflow-clarify-requirements` |
| `assets/`、`runtime/`、`checklists/`、`workflows/` | 有 | 无 |

Classic 的规则、角色、命令都是展开的项目文件；Portable 把这些收进了 `skills/devflow/` 一个目录里（它自带 `rules/`、`templates/`、`agents/`、`scripts/`、`references/`）。

## 4. 状态文件不兼容

| | Classic | Portable |
|---|---|---|
| `version` | `1.3` | `2.0` |
| 阶段名 | `PHASE-0`、`SOLO`、`TASK-01`～`TASK-05`、`CODE-REVIEW` | `PHASE-0`、`SOLO`、`REQUIREMENT`、`DESIGN`、`IMPLEMENT`、`REVIEW`、`TEST`、`KNOWLEDGE`、`SUMMARY` |
| 路由字段 | `last_event` + `next_target`（查 `routing_table`） | `route` 数组 + `next_stage` |
| 审计记录 | `decisions[]`（自由追加，字段不固定） | `events[]` |

两者互相不认。切换 edition 后，旧的任务不能用新 edition 恢复。

## 5. 产物目录名的差别

| 阶段 | Classic | Portable |
|---|---|---|
| 需求 | `01-requirement/` | `01-requirement/` |
| 小任务 | `01-solo/` | `01-solo/` |
| 设计 | `02-design/` | `02-design/` |
| 代码 | `03-code/` | `03-code/` |
| 测试 | `04-e2e/` | **`04-test/`** |
| 知识 | `05-knowledge/` | `05-knowledge/` |

只有测试目录名不同。同一个项目切换 edition 后，新旧任务的产物目录结构会不一致。

## 6. 汇总表

| | Classic | Portable |
|---|---|---|
| 阶段流程 | 7 阶段 | 7 阶段 |
| 状态管理 | 提示词约定 | Python 脚本 |
| 产物格式校验 | 无脚本 | 每阶段自检脚本 |
| Claude Code agent 数 | 7 | 2 |
| 每个阶段的固定指令 | 437–735 行，分散在 4–7 个文件 | 74–122 行，脚本拼成 1 份提示 |
| 专项规则 | 写死在角色文件里 | 按项目证据自动选择 |
| 谁写计划要求的测试 | 测试阶段（test-engineer） | 实现阶段（developer），测试阶段补齐 |
| 上游产物传递 | 读全文 | 提取所需章节 |
| 并行度 | 6 | 3 |
| 嵌套派发 | 允许 | 禁止 |
| 需求确认 | 靠提示词约束 | 硬性 |
| 知识沉淀 | 必做 | 条件 |
| 斜杠命令 | 12 个，其中 6 个可单独跑某一阶段 | 无 |
| 适配的宿主 | 4 个 | 7 个（按仓库当前代码） |
| 失败回退 | 16 条路由规则 | 停在原地重做；连续失败 2 次任务阻塞 |
| 运行时依赖 | 无 | Python 3.8+ |
| 测试产物目录 | `04-e2e/` | `04-test/` |
| 状态文件版本 | 1.3 | 2.0 |
| 真实运行的 token（issue 48 / 49，任务不同） | 3.55 亿 | 1.79 亿 |

## 7. 两次真实运行的对比

两个样本来自同一个仓库、同一个模型（glm-5.4），都是 large 任务：issue 48 用 Classic，issue 49 用 Portable。

### 7.1 结果

| | Classic（issue 48） | Portable（issue 49） |
|---|---|---|
| 任务 | 组卷线、统计、打印 5 个页面 SPA 化，加 5 个管理端 JSON 端点 | 考试作答页 1 个页面 SPA 化，后端零改动 |
| 代码改动 | 新增 7,963 行：后端 808、前端 2,811、测试 3,560、脚本 784 | 新增 3,826 行：后端 50、前端 922、测试 2,227、脚本 627 |
| 审查 | 3 轮。第 1 轮不通过（1 个 P1、9 个 P2），第 2、3 轮通过 | 首轮通过（0 个 P0、0 个 P1、5 个 P2），另有 1 次只看文档改动的复核 |
| 测试 | 全量 473 例全部通过；中途补测过一轮 | 全量 500 例，499 通过，失败的 1 例是既有的抖动用例；没有补测 |
| agent 数 | 16 个，另有 10 次追加消息 | 5 个，另有 6 次追加消息 |
| 用时 | 断电前约 6 小时，恢复后约 3 小时 40 分 | 约 5 小时 40 分 |
| 交付状态 | 已提交、推送并建 PR（#54），已合并 | 改动留在工作区，未提交（Portable 不自动提交） |

两次运行都不是一遍走完的。

**Classic** 跑到测试阶段时机器断电，5 个半小时后恢复。断电前那个测试员已经用了 4,906 万，上下文随断电丢了；恢复时新开的测试员又用了 3,105 万才把测试阶段做完。测试做完之后，developer 在回填 PR 草稿时发现一处取整不一致，改了生产代码，于是又加了第 3 轮审查和一轮全量补测。

**Portable** 没有断电，实现阶段因 API 网络错误中断过一次，同一个执行者从断点续做。审查一次通过。状态文件里各阶段的 `retry_count` 都是 0，但这不代表没有返工：主线程用追加消息的方式让同一个执行者返工（设计修订 1 次、实现追加 4 次、审查复核 1 次），这些在状态机里不算阶段失败。

Portable 的知识沉淀除了任务目录里的 `knowledge-report.md`，还在 `artifacts/knowledge/` 下追加了一份全局知识文件，格式照着 issue 48 留下的那份。全局知识文件是 Classic 的约定，Portable 的规则里没有要求。

### 7.2 token 消耗

数字取自本机的 Claude Code 会话记录，每次 API 响应计一次，合计 = 输入（含缓存读取）+ 输出。两次运行用同一个脚本统计，只算运行本身，不含运行前建分支和运行后提交、建 PR。

| | Classic（issue 48） | Portable（issue 49） |
|---|---|---|
| API 调用次数 | 1,482 | 686 |
| 输入，未命中缓存 | 1,103 万 | 536 万 |
| 输入，缓存读取 | 34,140 万 | 17,269 万 |
| 输出 | 252 万 | 113 万 |
| 合计 | 3.55 亿 | 1.79 亿 |
| 每次调用的平均上下文 | 23.8 万 | 26.0 万 |
| 每千行代码改动 | 4,457 万 | 4,684 万 |

按环节拆开，单位是万：

| 环节 | Classic | Portable |
|---|---|---|
| 主线程 | 3,171 | 3,403 |
| 需求调研 | 21 | 无 |
| 设计 | 3,244 | 2,638 |
| 实现 | 13,265 | 6,760 |
| 审查 | 3,902 | 1,078 |
| 测试 | 10,235 | 3,441 |
| 知识 | 961 | 596 |
| 汇总 | 694 | 计入主线程 |

再把每个环节拆成首轮和返工：

| | Classic | Portable |
|---|---|---|
| 首轮 | 20,337 万（57%，870 次调用） | 15,920 万（89%，631 次调用） |
| 返工与恢复 | 15,157 万（43%，612 次调用） | 1,998 万（11%，55 次调用） |

### 7.3 怎么读这些数字

1. **Portable 的总量约是 Classic 的一半，但不能算作 edition 带来的节省。** issue 48 的代码改动量约是 issue 49 的两倍。按每千行改动折算，两次运行在同一水平。样本只有两个，任务也不同，这个折算只能说明量级相近。
2. **每次调用的上下文大小两边差不多，差距来自调用次数。** Classic 多出来的调用，一部分来自 6 个并行的 sub-developer（234 次、4,241 万），一部分来自断电恢复和后期的返工（612 次、15,157 万）。
3. **返工占的比重差别最大。** Classic 有 43% 花在返工和恢复上，Portable 是 11%。原因是具体事件：断电、审查打回、测试之后才发现的缺陷。这些事件和 edition 没有直接关系。

### 7.4 两次运行里都存在的现象

- **消耗约等于调用次数乘以上下文大小。** 上下文随着工作累积，agent 后期每次调用都要带上几十万 token，两次运行的输入里 97% 是缓存读取。Classic 的 developer 首轮里，有 80 次调用是在 24 万到 48 万的上下文下做的，占它首轮消耗的近八成。
- **上下文撑爆过。** Classic 自动压缩了 5 次，Portable 1 次。两边最大的上下文都到了 48 万左右。
- **上下文是被工作过程撑大的，不是被提示词撑大的。** 各 agent 的工具输出里，约四分之三的字符来自读文件，命令输出不到四分之一。Portable 实现阶段的提示词有 5.6 万字符，执行者的上下文最高到了 48 万 token。
- **给上下文已经很大的 agent 追加消息很贵。** Portable 的实现执行者首轮用了 2,163 万，之后 4 轮追加用了 4,597 万。其中两轮只改文档，平均上下文 29 万和 35 万，各用了 261 万和 815 万。Classic 回填用的那个 developer 共 4,088 万，其中修取整缺陷的一轮约 1,300 万，其余约 2,780 万是文档回填和注释整理。
- **主线程的成本相近，而且不小。** 3,171 万对 3,403 万，分别占两次总量的 9% 和 19%。Portable 的需求阶段由主线程自己做，用了 853 万；Classic 的 TASK-01 只用了 255 万，因为代码调研交给了只读的 Explore agent（21 万）。

### 7.5 和之前估计的出入

- issue 48 当时估计用了约 5 亿。按会话记录统计，运行本身是 3.55 亿，加上运行前建分支、运行后提交并建 PR 是 3.61 亿。差的三成原因没有查到：Claude Code 在会话文件里自己记的累计用量和逐次统计对不上，本文没有用它；服务商后台的口径我看不到。
- 之前列的几个消耗来源，有的没有得到数据支持。测试日志不是主因，命令输出只占工具输出的两成左右。主要来源是调用次数多、上下文大、返工多。

## 8. 评价：哪种更好

**Portable 更好。** 它好在定义清晰、流程可控，不在省钱，也不在交付质量更高。另外，两种模式已经被上游整体标成了旧版。

这个判断只适用于 Claude Code 宿主，依据是两边的源码、各一次真实运行和上游文档。

| 维度 | 更好的是 | 依据 |
|---|---|---|
| 定义的一致性和可维护性 | Portable | 角色、规则、模板各只有一处。Classic 的 Claude Code 版有失效引用，leader 的两份定义互相矛盾，还在 Python 项目里加载了 Go 规范（见 2.2） |
| 状态与门禁 | Portable，但没那么硬 | 需求确认不能跳过，产物没填完不能结束。但主线程用追加消息返工时状态文件不记录（见 7.1） |
| token | 分不出 | 每千行改动 4,457 万对 4,684 万（见 7.2） |
| 交付质量 | 分不出 | 各一个样本，都交付了；代码质量没有评估 |
| 实现阶段的速度 | Classic | issue 48 的 6 个 sub-developer 并行，约 35 分钟跑完，用了 4,241 万 token。Portable 在 Claude Code 上只有一个执行者，按批次串行 |
| 易用性 | Classic | 有 12 个斜杠命令，其中 6 个可以单独跑某一阶段，另有建分支和提交命令。Portable 只有 `/devflow`，提交要自己做，还要装 Python |
| 适配范围 | Portable | 按仓库当前代码，Portable 支持 7 个宿主，Classic 4 个；Pi、DeepSeek Harness、Hermes 只有 Portable 支持 |
| 长期前景 | 都不是 | 上游在 2026-11-19 把 Local 整体标为 Legacy（#1068） |

Legacy 标注在 `docs/local/usage.md` 开头。同一份文档把通过 MCP 连接运行中的 LoopForge 实例列为替代方式。本机安装的 npm 0.2.2 版 Portable 只有前 4 个宿主的适配器，另外 3 个是之后加的。

### 8.1 Portable 的短板

- 事后不好查。追加消息式的返工不进状态文件，要还原过程只能翻会话记录。
- 上下文更容易撑大。执行者不能再派助手，调研和实现都堆在一个上下文里。issue 49 的实现执行者上下文到了 48 万 token，中途自动压缩了一次。
- 需求阶段更贵。主线程自己做调研，用了 853 万；Classic 把调研交给只读助手，只用了 255 万（见 7.4）。
- 给角色的指引很少。角色说明只有 3 行，更依赖模型自己的发挥。

### 8.2 Classic 适合谁

想要并行更快、想用单阶段命令和 git 命令、不想依赖 Python 的时候，Classic 更合适。它也是安装器的默认 edition。

Classic 的参考实现在 CodeBuddy 版，Claude Code 版是脚本生成的，所以问题最多。Classic 在 CodeBuddy 上的表现没有验证过。

### 8.3 建议

1. **继续用 Portable。** 在意成本和流程可控的话，它的脚本门禁和集中的规则更方便调整。
2. **长期以平台版为主线。** 上游把 Local 标为 Legacy，把连接 LoopForge 服务端作为替代。Local 当作补充，不要在上面做重度定制。
3. **回填文档时新开一个小的执行者。** 不要追加给上下文几十万的实现执行者。issue 49 里两轮只改文档的回填用了一千多万 token（见 7.4）。

## 9. 没有验证的部分

- 第 8 节的评价只基于 Claude Code 宿主和各一次真实运行。Classic 的参考实现在 CodeBuddy 版，没有在那上面验证过。
- 第 7 节只有两个样本，任务不同，Classic 那次还断过电。这些数字说明不了 edition 本身的差异。
- issue 48 估计的 5 亿和统计出来的 3.55 亿差在哪里，没有查清。
- 结果只比了审查轮次、测试数字和改动规模，没有评估两次交付代码的质量。
- token 数是原始数量，没有折算费用。缓存读取的计价可能和未命中的输入不同。
- 两边的提示词长度都是按字符数的，没有折算成 token。
- 本文对 Portable 的描述来自读源码和配置。状态机脚本只在临时目录里验证过少数几条门禁。
