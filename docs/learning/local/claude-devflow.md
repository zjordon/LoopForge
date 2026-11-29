# LoopForge Local（Claude Code 版）学习笔记：`.claude/` 目录与 `/start-devflow`

> 整理自 2026-11-25 对一个真实项目的核对：`examination-system`，安装方式 `npx loopforge-cli@0.2.2 install claude`（`classic:claude`），Claude Code 版本 2.1.325，Windows 11。
> 文中的「存在/不存在」「路径写错」都是逐个用文件系统核对过的结果，不是推断。行号以当天检出的文件为准。

## 0. 先说结论

1. `.claude/` 下的目录分两类：**Claude Code 原生识别**的（`commands/`、`agents/`、`rules/`、`skills/`）会按约定自动加载；**devflow 自己的**（`assets/`、`runtime/`、`checklists/`、`workflows/`）没有任何程序去读，全靠提示词里的文字指令。
2. `start-devflow.md` 只写了流程的**骨架**（做什么）。参数在 `assets/devflow.defaults.yaml`，数据结构在 `runtime/workflow-state-spec.md`，常驻约束在 `rules/global.md`。所以单看命令文件找不到这三个文件被「使用」，是因为它们以路径引用和自动加载的方式生效。
3. 这套文件是从 CodeBuddy/Cursor 版机械移植过来的，**有多处路径写错或指向不存在的文件**。流程能跑通，但读指令时会遇到「文件不存在」。完整清单见第 6 节。

## 1. 安装清单

安装器把 **85 个文件**写进项目，记录在 `.devflow/install-state.json`（每个文件带 sha256，更新时据此判断是否被用户改过）。

```
.claude/
├── agents/         7 个子 agent 定义
├── assets/         3 个：默认配置、状态模板、子开发提示词模板
├── checklists/     2 个门禁清单
├── commands/      12 个斜杠命令
├── rules/          9 个规则文件（全部 .md）
├── runtime/        2 个流程说明
├── skills/         5 个技能
├── workflows/      1 个（devflow.md）
├── README.md
└── .devflow-generated.json
.devflow/
└── install-state.json
```

安装器**不写** `.claude/settings.json` 或 `settings.local.json`（已核实：项目里两者都不存在，清单里唯一的 `settings` 是 `agent-observability/templates/settings-hook.json` 这个模板文件）。

## 2. 目录逐个说明

### 2.1 `commands/` — 斜杠命令（原生，按需）

每个 `.md` 文件就是一个 `/命令`，文件名即命令名。**不输入命令，内容就不进上下文**；输入后整个文件作为提示词发给模型。

| 命令 | 作用 |
|---|---|
| `/start-devflow` | 启动完整流程（主入口） |
| `/status-devflow` | 查看进度 |
| `/resume-devflow` | 恢复中断的任务 |
| `/abort-devflow` | 中止任务 |
| `/analyze-requirement` | 单独跑需求分析 |
| `/design-solution` | 单独跑方案设计（派发 architect） |
| `/develop-code` | 单独跑开发（派发 developer） |
| `/review-code` | 单独跑代码审查（派发 code-reviewer） |
| `/run-tests` | 单独跑测试（派发 test-engineer） |
| `/distill-knowledge` | 单独跑知识沉淀（派发 knowledge-engineer） |
| `/git-prepare` | 拉最新代码并建分支 |
| `/git-commit` | 暂存、提交并推送 |

文件开头的 front matter 是元数据：

```yaml
description: "启动 devflow 多智能体开发工作流"   # 输入 / 时显示的说明
argument-hint: "[需求标题] | 需求描述"           # 参数提示
```

### 2.2 `agents/` — 子 agent 定义（原生，按需）

7 个文件，文件名即 agent 名（都带 `devflow-` 前缀）：

| agent | 负责阶段 |
|---|---|
| `devflow-solo-developer` | SOLO（小任务单 agent 全流程） |
| `devflow-architect` | TASK-02 技术方案 |
| `devflow-developer` | TASK-03 代码实现 |
| `devflow-code-reviewer` | CODE-REVIEW 代码审查 |
| `devflow-test-engineer` | TASK-04 测试 |
| `devflow-knowledge-engineer` | TASK-05 知识沉淀 |
| `devflow-leader` | 最终汇总 |

主线程调用 Agent 工具点名某个 agent 时，Claude Code 才新开一个**独立上下文**，把该文件作为它的系统提示词。这就是 `start-devflow.md` Step 4「派发」的实际机制：各角色互不共享上下文，只通过产物文件和阶段报告交流。

front matter 里两个原生字段：

```yaml
model: inherit                 # 子 agent 沿用主线程的模型
permissionMode: acceptEdits    # 子 agent 编辑文件时不弹权限确认
```

`permissionMode: acceptEdits` 值得留意：安装器虽然不动 `settings.json`，但通过这个字段让这 7 个子 agent 自动获得文件编辑权限。只对它们生效，不影响主会话。

### 2.3 `rules/` — 规则（原生，两种加载时机）

**这是 Claude Code 的原生机制。** 二进制里的规则 schema 明确包含 `{ description, globs, alwaysApply }` 三个字段，`.claude/rules/*.md` 也在它的规则文件扫描范围内。

| 文件 | front matter | 加载时机 |
|---|---|---|
| `global.md` | `alwaysApply: true` | **每次对话自动加载**，常驻上下文 |
| `code-review.md` | `globs: "**/*.md"` | 匹配的文件被读取时 |
| `sql-standard.md` | `globs: "**/*.sql,**/*.go,**/*.py,**/*.java,**/*.js,**/*.ts"` | 匹配的文件被读取时 |
| 其余 6 个（`architect`、`developer`、`leader`、`tester`、`knowledge-engineer`、`lang-golang`） | `alwaysApply: false`，无 globs | **不会自动加载**，靠角色文件引用 |

最后 6 个不会自动加载，需要角色文件显式去读。实际引用情况：

| 规则 | 被谁引用 | 引用写的路径 | 结果 |
|---|---|---|---|
| `code-review` | `devflow-code-reviewer.md:174` | `../rules/code-review.mdc` | ❌ 后缀错，文件不存在 |
| `sql-standard` | `devflow-code-reviewer.md:174` | `../rules/sql-standard.mdc` | ❌ 同上 |
| `lang-golang` | `devflow-code-reviewer.md:174` | `../rules/lang-golang.mdc` | ❌ 同上 |
| `tester` | `devflow-test-engineer.md:91` | `../rules/tester.mdc` | ❌ 同上 |
| `architect` | 无 | — | 没有任何文件引用 |
| `developer` | 无 | — | 没有任何文件引用 |
| `leader` | 无 | — | 没有任何文件引用 |
| `knowledge-engineer` | 无 | — | 没有任何文件引用 |

也就是说这 8 个规则文件目前**都读不到**：4 个被引用但路径错，4 个根本没被引用。它们的约束是否生效，取决于主线程派发时有没有把规则内容放进 prompt（`start-devflow.md` Step 4.2 第 4 条要求附带「必要的 `.claude/rules/`」），这一点没有验证。

`global.md` 的内容是 8 条全局约束（G1–G8），核心几条：只能用 `.claude/` 下的资产；产物落在 `{ARTIFACTS_ROOT}/{TASK_SLUG}/`，不能跨需求复用；自动/人工模式不能中途切换；`workflow-state.json` 是唯一持久化状态；TASK-01 的澄清必须主线程亲自做，不能交给子 agent；TASK-02 之后必须用 `Agent` 派发。

### 2.4 `skills/` — 技能（原生）

5 个技能**全部由安装器管理**（都在 install-state 清单里）：

| 技能 | 来源 | 用途 |
|---|---|---|
| `brainstorming` | devflow | TASK-01 需求澄清 |
| `knowledge-distillation` | devflow | TASK-05 知识沉淀 |
| `agent-observability` | devflow | 可观测看板（**在 Claude Code 版里跑不通**，见 5.2） |
| `tech-design` | devflow | 撰写技术方案 |
| `writing-plans` | devflow | 撰写实施计划 |

`SKILL.md` 开头的 `description` 会进入上下文作为目录，模型判断任务相关时才读完整正文。

### 2.5 `assets/` — devflow 自有，靠路径引用

| 文件 | 内容 | 谁用 |
|---|---|---|
| `devflow.defaults.yaml` | 整个流程的参数表 | 见 3.1 |
| `workflow-state-template.json` | 状态文件初始模板 | Step 1 第 4 条 |
| `sub-developer-prompt.md` | 子开发提示词模板 | `devflow-developer.md:60` |

### 2.6 `runtime/` — devflow 自有，靠路径引用

| 文件 | 内容 | 谁用 |
|---|---|---|
| `workflow-state-spec.md` | 状态文件的结构定义 + 操作规程 | 见 3.2；7 个 agent 全部引用 |
| `start-workflow.md` | 流程说明（Phase 0 大小判定等） | `devflow-solo-developer.md:105` |

### 2.7 `checklists/` — devflow 自有，靠路径引用

| 文件 | 内容 | 谁用 |
|---|---|---|
| `gate-code-review.md` | 审查基准，含「前置硬校验」 | `devflow-code-reviewer.md:27, 173` |
| `gate-task-03.md` | 开发阶段门禁 | 内容已并入上一个文件，未发现对它的引用 |

### 2.8 `workflows/devflow.md` — 过时文档，可忽略

`.claude/workflows/` 是 Claude Code 的原生目录，但它放的是 `.js` 编排脚本；devflow 放的是 `.md` 且没有 front matter，不会被误认。

这个文件本身是 Codex 版的遗留，内容基本都过时了：列出的「资产路径」里有 3 项不存在，正文写着 `$devflow-codex start`、`.toml`、`.agents/skills/` 符号链接等 Codex 版的东西。`start-devflow.md` 里那句「可选读取 `.claude/workflows/devflow.md` 做恢复检查」指向的就是它，读到的会是误导性内容。

## 3. Step 0 读取的三个文件

`start-devflow.md` 第 14–20 行：

```
读取：
1. `.claude/assets/devflow.defaults.yaml`
2. `.claude/runtime/workflow-state-spec.md`
3. `.claude/rules/global.mdc`
```

### 3.1 `devflow.defaults.yaml` — 参数表

命令文件里几乎没有以 `config.xxx` 形式引用它（全仓库只有 `start-devflow.md:108` 一处 `config.multi.compact_after_brainstorming`），它是以**字面量路径**被引用的。

| 配置项 | 值 | 用在哪 |
|---|---|---|
| `artifacts.root_dir` | `{project_root}/artifacts` | Step 1 创建产物目录的依据 |
| `routing_table` | 16 条「事件 → 下一角色」 | Step 4.5 第 7 条按它调度 |
| `multi.compact_after_brainstorming` | `true` | Step 3.6 上下文压缩的触发条件 |
| `multi.auto_mode` | `true` | 决定 `run_mode` 写 `auto` |
| `manual_gates` | 3 个节点 | 需要人工确认的阶段 |
| `global_agent_rules` | 7 条 | 派发子 agent 时的全局约束 |
| `max_parallel_sub_developers` | 6 | developer 并行子开发上限 |
| `e2e.search_dirs` | 5 个目录 | test-engineer 找 e2e 测试的位置 |
| `knowledge.global_dir` | `{project_root}/artifacts/knowledge` | 知识沉淀输出位置 |

`routing_table` 最关键，它是流程的状态机转移表：

```
workflow_initialized (small)      → solo-developer
workflow_initialized (medium/large) → main
TASK-01_completed                 → architect
TASK-02_completed                 → developer
TASK-03_completed                 → code-reviewer
CODE-REVIEW_passed                → test-engineer
CODE-REVIEW_failed                → developer
TASK-04_completed                 → knowledge-engineer
TASK-05_completed                 → leader
*_failed                          → 原执行角色
```

实际任务里的例子：状态文件是 `last_event: "workflow_initialized"`、`size_class: "large"`，查表得到 `main`，所以 `next_target` 是 `main`（主线程自己执行 TASK-01），和状态文件里记录的一致。

### 3.2 `workflow-state-spec.md` — 结构定义 + 操作规程

它定义 `workflow-state.json` 长什么样、怎么读写。Step 1 到 Step 7 每一步都在操作这个 JSON，规则全在这里：

- **字段**：`current_stage`、`last_event`、`next_target`、`stages`、`decisions[]`、`summary` 等
- **阶段枚举**：`PHASE-0`、`SOLO`、`TASK-01`～`TASK-05`、`CODE-REVIEW`
- **状态流转**：`pending → in_progress → completed → passed/failed`，`failed → in_progress`
- **写权限**：Main 写顶层字段；各角色只能写自己阶段的状态；Leader 写 `decisions` 和 `summary`
- **不可变字段**：`version`、`task_id`、`task_slug`、`runtime_mode`、`created_at`
- **恢复规则**：`in_progress` 时有完整产物就进下一阶段，否则重做；`failed` 时 `retry_count < 2` 重试，否则暂停报告
- **禁止行为**：写权限外字段、跳过读写、改 decisions 历史、删 JSON、删已有产物

它确实在生效：实际任务的 `workflow-state.json` 里 `"version": "1.3"`、`stages` 的键名，都和规范完全一致。

### 3.3 `rules/global.md` — 初次核对时路径写错

初次读取时，命令第 20 行写的是 `.claude/rules/global.mdc`，而实际文件是 `global.md`。核对当天再次读取时，这一行已经是 `global.md`（不是本文作者改的）。

这个错误对 `global.md` 的影响**比对其他文件小**：因为它有 `alwaysApply: true`，本来就会自动加载，Step 0 读它是重复的。修正前的实际后果只是 Claude 去读一个不存在的路径，报一次「文件不存在」。

## 4. `/start-devflow` 的流程骨架

```
Step 0    读配置
Step 1    初始化：生成 TASK_SLUG，建 artifacts/{TASK_SLUG}/ 和阶段子目录，从模板建 workflow-state.json
Step 2    Phase 0：主线程扫代码，判定 size_class（small / medium / large）
Step 3    路由：small → SOLO；medium/large → Step 3.5
Step 3.5  TASK-01：主线程亲自做需求澄清（必须调 brainstorming，必须向用户确认一次）
Step 3.6  上下文压缩：需求已落盘，压缩主线程上下文，只留「派发交接卡」
Step 4    派发循环：TASK-02 → TASK-03 → CODE-REVIEW → TASK-04 → TASK-05 → leader 汇总
Step 5    恢复（/resume-devflow）
Step 6    状态（/status-devflow）
Step 7    完成
```

几个设计要点：

**TASK-01 不能交给子 agent。** 因为它需要和用户多轮对话，而子 agent 不能直接和用户交互。代码调研部分可以派给 explorer（限 15 次读/搜，只回 500 字摘要），但澄清对话本身必须主线程做。

**Step 3.6 的上下文压缩**是个有意思的设计。需求澄清完成后，调研摘要和对话原文都已写进 `requirement-report.md`，继续留在主线程上下文里没有价值，却会被后面 6 次以上的派发反复重放。所以进入派发循环前主动压缩，只保留一张不超过 200 字的「派发交接卡」。

**阶段报告有格式约束**（Step 4.2 第 7 条）：子 agent 返回的内容不超过 500 字，必须含 `event`、`stage`、`status`、`next_target`、`artifact_paths`，禁止回传大段源码和完整日志。

## 5. 两个已知问题

### 5.1 状态文件在哪看

```
artifacts/{TASK_SLUG}/workflow-state.json
```

看 `current_stage`、`last_event`、`next_target` 三个字段就是当前进度。各阶段的产物在同级目录的 `01-requirement/` 到 `05-knowledge/` 下。

### 5.2 可观测看板在 Claude Code 版里用不了

文档说的「内置本地可观测看板」**只给 CodeBuddy 版**。`agent-observability` 技能文件虽然被装进了 `.claude/skills/`，但接线是断的：

| 问题 | 位置 | 详情 |
|---|---|---|
| 主脚本路径写死 `.codebuddy` | `scripts/run_hook.sh:6` | 执行 `$PROJECT_DIR/.codebuddy/skills/agent-observability/scripts/main.py`，该目录不存在 |
| 变量名是 CodeBuddy 的 | `run_hook.sh:4`、`templates/settings-hook.json` | 只认 `CODEBUDDY_PROJECT_DIR`，Claude Code 提供的是 `CLAUDE_PROJECT_DIR`，`scripts/` 下没有任何地方读后者 |
| hook 没配置 | 项目无 `.claude/settings.json` | 没有任何东西会调用这些脚本 |

后果：任务运行期间 `agent-observability/logs/` 里只有一个空的 `.gitkeep`，面板没有数据源。

## 6. 移植残留清单

这套文件由 `scripts/build-classic-hosts.py --write` 从 CodeBuddy 参考实现生成，Claude Code 版有不少地方没替换干净。以下逐项核对过：

| # | 位置 | 写的 | 实际 | 影响 |
|---|---|---|---|---|
| 1 | `start-devflow.md:20` | 初次核对时是 `.claude/rules/global.mdc` | 核对当天已被改为 `global.md`（非本文作者所改） | 已修正 |
| 2 | `devflow-code-reviewer.md:174` | `../rules/code-review.mdc`、`sql-standard.mdc`、`lang-golang.mdc` | 都是 `.md` | 这三条规则读不到 |
| 3 | `devflow-test-engineer.md:91` | `../rules/tester.mdc` | `tester.md` | 读不到 |
| 4 | `start-devflow.md:136–141` | `.claude/agents/architect.md` 等 | `devflow-architect.md` 等（少了 `devflow-` 前缀） | 派发表里的路径都对不上 |
| 5 | `start-devflow.md:75–77` | `.claude/skills/superpowers/brainstorming/SKILL.md` | `.claude/skills/brainstorming/SKILL.md` | 同一段第 72 行提到 `$superpowers-brainstorming`，若该技能已注入则走不到这个分支 |
| 6 | `devflow-developer.md:25` | `../runtime/runtime-adapter.md` | 不存在 | developer 读不到这个文件 |
| 7 | `start-devflow.md:203, 212` | `$devflow-codex resume/status` | 应为 `/resume-devflow`、`/status-devflow` | Codex 的调用语法 |
| 8 | `rules/global.md:11–12` | 「`.claude/` 保留给 CodeBuddy 使用」 | 应为 `.codebuddy/` | 字面意思变成「自己不能作为自己的依赖」 |
| 9 | `devflow.defaults.yaml:59` | 「不读取 .claude 作为运行时依赖」 | 同上 | 同上 |
| 10 | `workflows/devflow.md` | 整篇 | Codex 版遗留 | 列出的路径里 `skills/superpowers/brainstorming/SKILL.md`、`agents/devflow-*.toml`、`skills/devflow-codex/SKILL.md` 不存在 |
| 11 | `checklists/gate-task-03.md` | — | 内容已并入 `gate-code-review.md`（后者标题注明「原 gate-task-03 合并」），未发现对旧文件的引用 | 被合并后留下的旧文件 |
| 12 | `agents/devflow-leader.md` description | 「通过 send_message 协同」 | Claude Code 版不用 `send_message` | 描述与实现不符 |

**要不要修**：不建议直接改。这些文件由安装器管理，下次 `loopforge update claude` 时，被改过的文件会被判定为冲突，更新会停下来。

## 7. 一处走过的弯路

记录下来是因为推断过程有代表性。

核对「`rules/` 是不是 Claude Code 原生机制」时，我最初根据 `alwaysApply`、`globs` 这组字段是 Cursor 的格式，推断「Claude Code 不认识，`global.md` 不会自动加载」。**这个结论是错的。**

后来在 Claude Code 2.1.325 的二进制里查到三处直接证据：规则 schema 包含 `{ description, globs, alwaysApply }`；`.claude/rules/*.md` 在规则文件扫描范围内；权限路径列表里有 `Edit(//**/.claude/rules/**)`。说明这个版本已经支持这套格式。

教训：判断宿主是否支持某个机制，看字段格式来源不可靠，要看宿主本身的实现。

## 8. 没有验证的部分

- 第 2.3 节里 8 个读不到的规则，其约束在子 agent 运行时是否通过主线程的 prompt 间接传达，没有验证。
- 第 6 节各项对实际运行结果的影响程度，只确认了「文件读不到」，没有逐项跑流程对比。
- 全部核对在 Windows 上进行；`run_hook.sh` 那部分即使路径修对了，在 Windows 原生环境能否运行也未测试。
