---
name: foundation-adoption-review
description: 只读消费调用方提供的 Foundation 能力目录与 adopt-plan 输出，诊断直接复用、薄层适配、候选匹配与漏看已有能力，不修改目标项目也不代替资格裁决。
---

# Foundation 采用诊断

这项能力只做只读判断。输入由调用方提供，通常包括 Foundation 的 `capability-catalog.json` 查询结果、`adopt-plan` 结果，以及待解决的行为描述或变更计划。先确认输入中的 Foundation 版本和结果生成方式，再以输入里携带的事实作判断。

项目需要对目标根做完整静态工程审阅、读取已有本族证明或投影共同结论时，转交 `foundation-engineering-check`；需要在明确授权下从最小业务 Skill 初始化工程时，转交 `foundation-initialize`。本入口继续只诊断调用方已经提供的材料，不执行 `check`，也不改成扫描授权。

## 一、适用场景与不做边界

### 适用场景与诊断范围

- **什么时候用**：调用方已经提供 Foundation 能力目录查询结果或 `adopt-plan` 只读输出，需要逐项判断当前需求或变更计划是否已有 Foundation 能力可复用时使用。
- **五种诊断结论**（能力 ID 用于把结论追溯回目录条目）：
  - **完整匹配**：目录中的稳定能力已经覆盖需求的结构性机制、入口和失败边界。建议直接采用现有公共 API（编程接口）；技能族只保留领域语义和必要的参数组合。
  - **部分匹配**：Foundation 已覆盖共享机制，但调用方仍有领域语义、平台差异或产品约束需要表达。建议增加薄适配层，并说明适配层保留的责任；不要复制 Foundation 的 Harness（业务中立执行机制）、Registry（能力登记表）或 runner（执行器）。
  - **候选匹配**：结果只表示搜索命中、`supportedMatches` 或 `needsDecision`，还没有证明用途和边界完全相同。列出需要补充的事实，暂不把候选写成已采用能力。
  - **无匹配**：没有稳定能力覆盖需求，或查询明确返回 `no-text-match`。说明未命中的查询条件；不要据此自行创建 Foundation 替代实现。若机制确实属于共性缺口，建议把最小能力合同交给 Foundation；若属于领域语义，留在调用方。
  - **漏看已有能力**：提案正在新建或保留的机制，已被目录或 `adopt-plan` 的现状、写集、旧实现退出清单覆盖。指出对应能力 ID、入口或计划字段，建议先复用并删除被替代的重复实现。

`no-text-match`、`boundary-found`、候选命中和 migration（迁移）`complete` 都只描述查询或迁移状态。它们不能单独证明契约接入完成、真实宿主资格或领域合规。

### 明确禁止与不做边界

- 不安装或更新 Foundation、插件、CLI（命令行工具）或宿主，不修改项目文件，不写入运行记录或证据目录。
- 不执行 `scaffold`、`projection`、`check`、资格探测或宿主调用；如需运行命令，只能由调用方另行授权并提供结果。
- 不创建新的 Harness、Registry、runner、receipt、认证层或第二套能力目录。
- 不把 Audit（独立审计）规则、工程基线、发布状态或真实宿主资格当作本能力的裁决对象。
- 不因为目录结构不同就判定不合规；先比较稳定能力、入口、失败边界和责任归属。
- 不把“候选”“迁移完成”或一次领域测试写成 Foundation 已采用或领域已经通过。

Foundation 负责共享合同、业务中立机制和工程接入；技能族负责领域解释；Audit（独立审计）负责独立规则与审计。诊断报告应把问题交给对应责任方，保持这三类判断彼此独立。

## 二、核心对象与输入输出契约

### 1. 输入材料

- **能力目录结果**：调用方提供的 Foundation 精确版本 `capability-catalog.json` 查询结果（含能力 `id`、`layer`、`intent`、`entrypoints`、`sideEffects`、`failureSemantics`、`ownedByCaller`、`sourceRefs` 与 `positiveTestRefs` 等字段）。
- **采用计划输出**：只读 `adopt-plan` 输出中的 `target`、`project`、`writeSet`、`conflicts`、`risks`、`migration` 与 `verificationPlan` 字段。
- **待诊断需求或变更计划**：待解决的行为描述、架构片段或变更方案，以及对应输入中的 Foundation 版本与结果生成方式。

### 2. 批量入口与专项能力的接入选择规则

调用方目录中出现批量入口（例如 `foundation.harness.mechanism-batch`）或专项工具能力时，只按下列规则给出接入选择；接口字段、容量数值与成熟度以调用方提供的精确版本目录和同版本 API 文档为准，不在此建立完整副本：

- **同进程用途**：优先复用目录中既有对象入口（如 `invokeFoundationMechanism`）；不建议为跨进程批量入口增加无收益的流包装。
- **跨进程独立用途**：请求相互独立且落在目录登记的容量内时，可推荐目录中的批量入口，并说明领域分组与容量切分由消费者负责。
- **依赖与范围**：后项输入依赖前项结果、请求超限或包含该入口未支持的操作时，不直接合批；保留既有原路径（原对象入口或逐项调用），或在诊断中报告能力缺口。
- **版本可用性**：调用方锁定的精确版本目录没有该入口时，说明当前版本不可用，并给出核对包含该能力的正式发布版本的动作；迁移建议要求消费者升级精确版本后，按既有身份与来源绑定规则重建官方 Bundle，不指导导入私有工作树。
- **成熟度边界**：目录把该入口标为 `candidate` 时，保留候选事实；候选命中或批量成功运行都不写成稳定采用完成，也不把候选能力清单转成已经支持的接口。
- **内部依赖范围与同名技能遮蔽排障**：若调用方需求涉及同主版本（`0.x` 或 `N.x`）内部依赖自动选版、下限抬升、底层支撑仓同代对齐或业务仓分级提醒，核对目录中的 `foundation.kit.internal-dependency-resolution`（`resolveInternalDependencies` / `bumpInternalDependencyMin` / `checkSupportWorkspaceDependencies` / `describePublishTopology` / `linkWorkspaceDependencies`）；若涉及十宿主（含 `antigravity`、`grok`）多层同名技能覆盖排障，核对 `foundation.kit.skill-shadowing-check`（`checkSkillShadowing` / `skill-family-kit check shadowing`）；若涉及长程任务的 `state-store` 事件链、排他锁与子进程轨迹本地实时可视化观测，核对 `foundation.kit.runtime-monitor`（`skill-family-kit check monitor ensure`），不自建平行选版器、目录遍历脚本或各仓私有监控看板。

### 3. 输出格式与必答要素

先给整体结论，再给逐项诊断。推荐使用下列列：

| 需求片段 | 结论 | 证据 | 最小下一步 |
| --- | --- | --- | --- |
| 结构性机制或领域约束 | 完整匹配 / 部分匹配 / 候选匹配 / 无匹配 / 漏看已有能力 | 能力 ID、入口或 `adopt-plan` 字段 | 直接采用、薄适配、补充事实、交给 Foundation 或删除重复实现 |

结论必须同时说明：

- 现有能力是否足够，以及足够到哪一层；
- 需要薄适配时，适配层由谁拥有、不得重复什么；
- 仍是候选或无匹配时，缺少哪一项事实、由谁补齐；
- `adopt-plan` 的只读边界、写集和冲突是否影响下一步。

## 三、分步工序与脚本/子智能体分工

本技能全程由当前只读诊断职责独立完成，不启动修改型子智能体，也不调用目标工程脚本或宿主 CLI；需要完整静态工程审阅时转交 `foundation-engineering-check`，需要授权写入初始化时转交 `foundation-initialize`。

1. **步骤 1：核对输入版本与生成方式**：先确认调用方提供的 `capability-catalog.json` 查询结果与 `adopt-plan` 输出对应的 Foundation 精确版本及结果生成方式，划定本次只读判断的证据边界。
2. **步骤 2：读取能力目录核心定义**：读能力目录条目的 `id`、`layer`、`intent`、`entrypoints` 和 `sideEffects`（字段存在时）。这些字段说明能力是什么、从哪里调用以及会产生什么副作用。
3. **步骤 3：核对失败语义与调用方责任**：再读 `failureSemantics`、`ownedByCaller`、`sourceRefs` 和 `positiveTestRefs`（字段存在时）。这些字段说明如何失败、哪些责任仍由调用方承担，以及事实和测试的来源。
4. **步骤 4：读取采用计划与写集约束**：再读 `adopt-plan` 的 `target`、`project`、`writeSet`、`conflicts`、`risks`、`migration` 和 `verificationPlan`（字段存在时）。这些结果用于判断现状、精确写集、冲突和完成条件；`adopt-plan` 是只读计划，不是执行授权。
5. **步骤 5：四维拆分与结构机制比对**：把用户的需求拆成结构性机制、领域语义、平台约束和验收要求四部分。只把结构性机制与 Foundation 目录逐项比较，避免把领域裁决误归给 Foundation；涉及批量入口或依赖/遮蔽/监控需求时，同步对照第二章接入规则。
6. **步骤 6：归集证据并生成诊断结论**：为每一项保留可回看的证据（能力 ID、入口或计划路径、输入中的版本，以及支持或不足的具体字段），证据缺失时标记为“待确认”，不补写推断事实，按第二章表格与必答要素输出最终诊断。

## 四、AI 首轮自审清单与完成判据

交付诊断结果前，AI 必须逐项核验：

1. **只读边界是否守住**：全程是否未执行任何安装、更新、文件修改或 `scaffold` / `projection` / `check` / 宿主探测命令？
2. **成熟度与状态是否诚实**：是否把 `candidate`、`no-text-match`、`boundary-found`、候选命中和 migration `complete` 如实保留为对应状态，没有写成稳定采用完成或领域通过？
3. **证据链是否可追溯**：每条结论是否都附带能力 ID、入口或 `adopt-plan` 字段、输入版本及具体依据；证据缺失项是否明确标为“待确认”而非补写推断？
4. **三方职责与适配边界是否清晰**：是否只把结构性机制归入 Foundation，领域语义留给技能族、规则审计留给 Audit，且薄适配建议明确列出了不得重复的机制？
5. **输出要素是否完整**：是否同时包含整体结论、四列逐项诊断表及四项必答要点？

- **失败阻断条件**：输入未提供可核验的能力目录或 `adopt-plan` 事实、无法确认 Foundation 版本或关键字段缺失时，不得凭记忆猜测目录条目或补写结论，应将缺失项明确标为“待确认”并提示调用方补充输入后继续。
- **完成判据**：所有需求片段均已完成“结构性机制 vs 领域语义”拆分，逐项给出了五类结论之一、可回看证据与最小下一步，且严格遵守全部只读与职责隔离红线。
