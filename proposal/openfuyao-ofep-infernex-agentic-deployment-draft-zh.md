---
title: InferNex 智能部署 Harness Plugin
ofep-number: NNNN
authors:
  - "@Zishan11"
  - "@Jiawenliu"
  - "@zifanma"
  - "@ds_13571877104"
owning-sig: sig-ai-inference
participating-sigs:
  - agentic-ops
status: provisional
creation-date: 2026-08-18
reviewers:
  - TBD
approvers:
  - TBD
see-also: []
replaces: []
replaced-by: []
stage: alpha
latest-milestone: TBD
milestone:
  alpha: TBD
  beta: TBD
  stable: TBD
feature-gates:
  - name: InferNexAgent
    components:
      - infernex-agent
disable-supported: true
metrics:
  - infernex_agent_workflow_total
  - infernex_agent_diagnosis_total
  - infernex_agent_tool_call_total
---

# oFEP-NNNN：InferNex 智能部署 Harness Plugin

> 状态：Draft for author review，尚未提交 openFuyao 社区。
>
> 正式提交位置：`openFuyao/ofep/ofeps/sig-ai-inference/NNNN-ofep-infernex-agent.md`。提案通过后，在
> `openFuyao/InferNex` 建立关联 Issue、里程碑和分阶段实现 PR。

## 1. 发布签核清单

- [ ] 在 InferNex 建立增强 Issue，并关联本 oFEP；
- [ ] oFEP 获得 SIG AI Inference 审批，状态变为"可实施"；
- [x] 已形成需求、产品边界、架构和安全设计草案；
- [x] 已完成独立候选验证和部分纵向能力开发；
- [ ] 与 InferNex 最新主线完成干净合入演练；
- [ ] 完成 openEuler aarch64、Ascend NPU 和 PD 分离真实环境验收；
- [ ] 完成生产可用性审查、用户文档和维护者交接。

## 2. 摘要

InferNex 已经能够把 Kubernetes、Gateway、Hermes Router、vLLM/vLLM-Ascend、Mooncake、
PD-Orchestrator、弹性伸缩和可观测组件组合成完整推理服务。然而，在真实的新模型部署和加速特性演进过程中，操作者仍需人工完成环境发现、参数组合、跨组件日志关联、配置对比、warmup、性能评测、稳定性观察和状态回退。该流程横跨管理节点、多个 Kubernetes 节点、Pod、container、NPU、CANN/HCCL/HiXL 和服务路由，知识门槛高、重复劳动多，且现场证据容易在 Pod 替换后丢失。

本提案建议把InferNex Deployment Agent建设为 InferNex 原生管理能力，即构建一个智能部署Agent/Harness Plugin：用户在已有管理节点或引导节点安装并配置一个 OpenAI-compatible 模型接口后，即可通过自然语言完成"发现环境—部署模型—验证服务—诊断部署异常—单特性实验—性能对比—稳定部署—持续升级"的闭环。

本提案的核心设计借鉴 DeepSeek Harness 工程提出的 effect/coeffect 类型系统，将部署全流程建模为一组严格的状态转移。每一个状态在向前推进时，必须声明其 effect（对系统产生的可观测变更）和coeffect（系统为支持该状态转移所需的前提条件与逆向恢复能力）。effect 描述"做了什么"，coeffect描述"需要什么前提"以及"如何原路回退"。通过在类型层面强制每一步转移都绑定 effect 与 coeffect，确保任何中间状态发生异常时，都能安全、完备地回退到之前任意已验证的稳定状态，而不会留下半完成配置、悬空资源或不可重现的中间态。

该能力不复制 InferNex 控制器，也不要求在业务集群常驻一个高权限 Agent Pod。它复用 InferNex、openFuyao 和 Kubernetes 已有 API、Helm Chart、状态、Event、metrics、日志与运维接口，并以Policy、Evidence、Configuration Version 和 Change Journal 把 AI 推理过程限制在可审计、可回退的工程边界内。

## 3. 动机与急迫性

### 3.1 "安装成功"距离"稳定推理服务"仍有较长路径

Pod Running 或 desired replicas 达标，不代表模型服务已经可用。生产部署至少要继续验证：

1. InferNex/Bridge/LWS 等控制面状态与实际拓扑一致；
2. vLLM-Ascend 各 rank 正常初始化，NPU、CANN、HCCL/HiXL 和 PFC 链路正常；
3. Gateway、Hermes Router、Prefill/Decode、Mooncake 等服务路径可达；
4. OpenAI-compatible 流式和非流式请求正确，无乱码、中断或异常 tool-call 行为；
5. warmup、单轮/多轮 EvalScope、并发、长稳和恢复验证通过；
6. TPS、TTFT、TPOT、错误率和资源占用相对稳定基线没有回归。

这些检查目前通常由运维人员在多个终端中人工完成。状态异常后还要跨 Node、Pod、container 和组件按时间线重新取证，容易遗漏关键的首发信息。从 Harness 的视角看，这正是缺乏显式状态记录和状态回退保障约束的后果：每一步操作既没有声明对系统做了什么变更，也没有预置如何撤销变更，导致人工操作天然不可回退、不可重现。

### 3.2 特性组合增长使人工试验不可持续

InferNex 推理栈中的模型、拓扑、并行策略、vLLM/vLLM-Ascend 版本、PD 分离、Mooncake、KVCache、路由策略、批处理、量化、通信协议和硬件版本会形成大量组合。生产团队通常不会同时打开所有特性，而是从上一份稳定配置出发，一次只增加一个变量，观察 readiness、warmup、性能和长稳结果后再决定晋级或回退。

该方法本身正确，但依靠人工执行会带来三个问题：实验周期长；测试口径和证据不一致；失败配置、稳定配置和结论无法可靠复用。随着支持模型和加速能力增加，成本会近似随组合数增长，自动化已经从"效率优化"变为保障发布质量的必要能力。而自动化的关键不在于"更快地执行"，而在于"每一步都有显式的 effect 和 coeffect"——只有当系统能自动记录做了什么、需要什么前提、如何回退时，才能安全地从稳定基线出发逐项验证特性。

### 3.3 公开问题已经反映出部署链路的复杂性

InferNex 社区已有问题覆盖 PD-Orchestrator 部署卡住、vLLM-Ascend 多 DP 部署不通过、检查器与实际
驱动兼容性判断不一致等场景：

- [开启 PD-Orchestrator 后部署卡住](https://gitcode.com/openFuyao/InferNex/issues/40)；
- [默认 vLLM-Ascend 配置部署 Qwen3-8B 多 DP 失败](https://gitcode.com/openFuyao/InferNex/issues/53)；
- [检查器提示驱动不匹配但实际可部署](https://gitcode.com/openFuyao/InferNex/issues/79)。

这些问题不意味着某个组件质量不足，而是说明推理集成部署天然存在版本、配置、状态和环境的交叉影响。仅增加静态 FAQ 或单点 checker 无法覆盖部署执行中不断出现的新组合，需要一个能观察当前环境、执行确定性工具、保留证据并围绕稳定基线迭代的 Agent/Harness Plugin——一个每步操作都带有 effect/coeffect约束、从而保证任意时刻可安全回退的 Agent/Harness Plugin。

### 3.4 通用 Agent 或 Skill 不能单独完成这一闭环

通用 coding/operations Agent 可以提供 TUI、模型循环、Session、MCP 和基础 Kubernetes 工具，这些能力应直接复用，不应由 InferNex 重复实现。Skill 也适合承载 CANN、vLLM-Ascend 等领域知识。但只有通用 Agent + Skill 时，每次任务仍需重新发现 InferNex 组件接口、推断 owner 关系、拼接命令、判断成功语义并设计回退。
提示词不能可靠地强制快照、批准、资源版本前置条件和恢复验证；上下文压缩或替换模型后，这些约束还可能消失更根本的是，通用 Agent 的工具调用缺乏任何程序对系统effect层面的约束：它无法保证每一步对系统的修改都有对应的逆操作，也无法保证回退路径的完备性。这正是 InferNex 原生Agent 的价值所在——通过 Harness Plugin 将社区 insight 固化为带类型的 effect/coeffect 契约：

- InferNex/openFuyao 组件关系和 capability discovery；
- 面向部署、检查、评测和恢复的 typed tools，每个 tool 声明其 effect 与 coeffect；
- 推理服务专用的 readiness/warmup/eval/soak 成功门槛；
- 一次增加一个特性的稳定基线实验，每步实验附带完整的 effect 链与 coeffect 回退链；
- 配置版本、变更记录、人工批准和状态回退，均由 effect/coeffect 类型系统保证正确性；
- vLLM-Ascend、Mooncake、CANN、HCCL/HiXL、NPU 的专项证据与诊断接口；
- 来自真实部署问题的兼容矩阵和回归用例。

通用 Agent Runtime 可以替换，专项诊断 Subagent 也可以替换，但上述由 effect/coeffect 类型系统保障的领域内核应由 InferNex 社区维护，才能随 InferNex 接口和发布版本持续演进。

## 4. 目标与非目标

### 4.1 目标

1. 在管理节点提供安装后可用的自然语言部署入口，自动发现已有 openFuyao/InferNex 环境；
2. 复用 InferNex 现有部署接口，完成模型服务规划、预检、部署、warmup、评测、验收和报告；
3. 从稳定配置开始逐项开启特性，统一记录变量、证据、性能和结论；
4. 在部署异常或性能回归时，先复用 Kubernetes、InferNex、CANN 等现有 insights 完成通用诊断，
   再按需调用专业 insights 和算法完成高可信、高精度的专项诊断；
5. 以 effect/coeffect 类型系统为核心，对修改执行"预览—快照—批准—应用—验证—提交/回退"的确定性事务，保证任何中间状态都可安全回退到之前任意已验证状态；
6. 支持长期运维中的异常解释、配置漂移、性能回归和版本升级辅助；
7. 以可选、可禁用、低侵入方式合入 InferNex 主仓和发布流程。

### 4.2 非目标

1. 不复制或替代 InferNex、Bridge、PD-Orchestrator、Hermes Router、Eagle Eye 等控制器；
2. 不建设第二套 Kubernetes 资源模型或长期 reconcile 的私有集群真相；
3. 不建设独立于现有 insights、检查器和可观测系统的重复诊断体系，不默认向每个业务 Pod 注入
   sidecar，也不默认持续抓取全部底层日志；
4. 不允许模型通过任意 shell、任意 YAML patch 或裸 kubeconfig 绕过 Policy 和 effect/coeffect 约束；
5. 不把模型生成的建议直接视为部署成功、异常根因或可恢复快照；
6. 不在 alpha 阶段承诺无人值守修改生产集群。

## 5. 用户故事

### 5.1 部署新模型

作为推理平台运维人员，我希望只描述模型路径、目标规模和服务目标，由 Agent 自动发现集群与现有InferNex 能力，生成部署计划和配置差异；经我批准后完成部署，并通过实际 serving path、warmup、EvalScope 和稳定性观察确认服务。部署过程中每一步都有显式的 effect 和 coeffect 声明，我可以在任意时刻选择回退到之前的状态，系统保证回退的完备性和正确性。

### 5.2 演进加速特性

作为性能工程师，我希望从当前稳定版本复制候选配置，每次只增加一个加速特性，在相同模型、拓扑、数据集和并发条件下比较 TPS、TTFT、TPOT、错误率和资源占用；达标则晋级为新稳定版本，否则自动保留失败证据并恢复基线。每个特性实验都由 effect 描述对系统的变更，由 coeffect 描述回退所需的基线快照和前置条件，确保回退路径永远可达。

### 5.3 部署异常的专项诊断

作为 vLLM-Ascend/NPU 诊断开发者，我希望通过有版本的诊断接口获得授权范围内的拓扑、Event、current/previous logs、Pod exec 固定探针、节点与硬件采集材料，并返回引用原始 Evidence 的结构化报告，而不需要接管部署权限或耦合主 Agent 的 UI 与模型 Runtime。

### 5.4 长期运维

作为值班人员，我希望 Agent 了解已验证的稳定配置和历史记录。当非升级窗口发生 Pod 异常重建、性能回归或服务不可达时，Agent 能及时保存必要证据、解释影响并提出恢复方案；任何实际修改仍遵守当前 Policy 和人工批准。基于 effect/coeffect 的变更日志，我可以清晰地看到每一次状态转移的来龙去脉，并确信系统能够安全回退到任意历史稳定点。

## 6. 提案

### 6.1 总体架构：基于 effect/coeffect 类型系统的 Harness Plugin

本提案的架构核心是借鉴 DeepSeek Harness 工程提出的 **effect/coeffect 类型系统**，将整个
部署流程建模为一组严格的状态转移，确保每一步推进都带有完备的"做了什么"（effect）和"如何回退"（coeffect）声明。

```mermaid
flowchart TB
    User["运维人员 / API"] --> UX["TUI / CLI / Dashboard"]
    UX --> Runtime["可替换 Agent Runtime\n意图、规划、上下文、Session"]
    Runtime --> Core["InferNex Agent Core\n（effect/coeffect 类型系统）"]
    Core --> Discovery["环境与能力发现"]
    Core --> Policy["Policy / Approval / Budget"]
    Core --> Deploy["部署与实验工作流"]
    Core --> Evidence["Evidence / Report / Memory"]
    Core --> Version["Config Version / Change Journal / Rollback"]
    Deploy --> Existing["InferNex / Helm / Bridge / K8s APIs"]
    Discovery --> Existing
    Core --> Handoff["Diagnostic Handoff"]
    Handoff --> Specialist["vLLM-Ascend / NPU Subagent"]
    Specialist --> Restricted["受限诊断 MCP"]
    Restricted --> Policy
    Restricted --> Evidence
    Restricted --> Existing
    Existing --> Stack["Gateway / Router / vLLM-Ascend /\nMooncake / CANN / NPU / Eagle Eye"]
```

**effect/coeffect 类型系统的核心约束：**

| 概念 | 定义 | 在部署中的作用 |
| --- | --- | --- |
| **effect** | 一个状态转移对系统产生的可观测变更 | 部署中每一步操作（创建资源、修改配置、重启服务）必须声明其对系统的 effect，如"创建 InferNexService X"、"修改 Helm values Y"、"重启 Pod Z" |
| **coeffect** | 一个状态转移所需的前提条件及其逆操作 | 每步操作必须声明 coeffect：执行前需要满足的前提（如"基线快照已保存"）以及逆向操作（如"删除 InferNexService X"、"回滚 Helm values 到版本 N-1"） |
| **状态转移** | 从状态 A 到状态 B 的原子步骤 | 每个转移绑定 effect + coeffect 对，保证向前推进时可审计、回退时可复原 |

**关键不变量：** 任何状态转移只有在 coeffect 中的前提全部满足时才能执行；任何已执行的 effect 都有对应的 coeffect 逆操作，确保回退路径的完备性。这保证了：无论部署进行到哪一步，无论发生何种异常，系统都能安全回退到之前任意已验证的稳定状态，不会留下半完成配置或悬空资源。

各层职责如下：

| 层 | 职责 | 边界 |
| --- | --- | --- |
| InferNex/openFuyao | 资源模型、Chart、控制器、部署编排和实例生命周期 | 不依赖模型供应商或 Agent Session |
| Agent Core | discovery、领域工具、Policy、Evidence、配置版本、变更和回退，**所有状态转移受 effect/coeffect 类型系统约束** | 不复制控制器，不把推测写成集群事实 |
| Agent Runtime | 自然语言规划、模型调用、上下文压缩、Session 和工具循环 | 不直接接触 kubeconfig，不绕过 Core 修改集群 |
| Experience | TUI、CLI、Dashboard 和未来 API | 不持有唯一安全状态 |
| Diagnostic Subagent | 某一领域的异常推理和证据化报告 | 不拥有部署、配置修改或回退权限 |

### 6.2 管理节点优先、集群内可选

默认形态运行在运维人员本来就使用的管理节点或引导节点，继承其受控 kubeconfig 和必要的宿主机权限。安装 Agent 不改变已有 InferNex 实例，也不要求在业务集群常驻高权限 Agent Pod。

当某些环境强制由 Kubernetes 管理生命周期时，可提供集群内部署形态，但必须采用最小 RBAC、独立Secret、NetworkPolicy 和短期凭据。两种形态共享同一 Agent Core 和工具契约，不形成两套产品。

### 6.3 部署闭环与 effect/coeffect 状态机

一次部署任务按以下状态推进，每个状态转移都严格绑定 effect 和 coeffect：

```text
[稳定基线 S0] ←coeffect: 基线快照已保存, 逆操作: 无（已是起点）→
  理解目标
  → 自动发现集群、InferNex 形态和可用组件
  → 生成候选配置和 canonical diff
      effect: 记录候选配置 diff
      coeffect: 需要基线快照 S0；逆操作: 丢弃候选 diff，回到 S0
  → preflight/checker
      effect: 生成预检报告
      coeffect: 需要候选 diff；逆操作: 丢弃预检结果，回到 S0
  → 人工批准绑定 diff hash 与目标 resourceVersion
      effect: 标记批准状态
      coeffect: 需要预检通过；逆操作: 撤销批准，回到 S0
  → 通过 InferNex/Helm/Bridge 稳定入口应用
      effect: 创建/更新 Kubernetes 资源
      coeffect: 需要批准 hash + resourceVersion 匹配；逆操作: Helm rollback / 资源删除，回到 S0
  → rollout/readiness
      effect: 部署生效
      coeffect: 需要应用步骤完成；逆操作: 回退到 S0
  → serving path/warmup/eval/soak
      effect: 生成验证报告
      coeffect: 需要 readiness 通过；逆操作: 回退到 S0
  → 成功：晋级为新稳定基线 S1
      effect: 更新稳定基线指针
      coeffect: 需要所有验证通过；逆操作: 回退到 S0
  → 异常：诊断委派、保留证据、回退到 S0 并再次验证
      effect: 记录异常证据
      coeffect: 需要异常已被捕获；逆操作: 执行 S0 恢复，验证 serving
```

模型负责理解、规划和解释；**状态机、effect/coeffect 约束、权限、快照、批准、超时、成功门槛和回退由确定性代码负责。** coeffect 中的逆操作不是"建议"，而是类型系统强制绑定的确定性代码路径，保证回退的完备性和正确性。

### 6.4 单特性实验与性能优化

Agent 为每次实验记录：基线版本、唯一变量、InferNex/vLLM-Ascend/CANN 等版本、模型与拓扑、测试
数据、并发条件、时间窗、Evidence 和指标。只有候选通过正确性、性能和稳定性门槛后才能标记为
stable。比较口径不同或证据不完整时，Agent 不自动得出"性能提升"结论。

**在 effect/coeffect 框架下，单特性实验的状态转移链为：**

```text
S0（稳定基线）
  → effect: 保存 S0 快照；coeffect: 无额外前提，逆操作: 恢复 S0 快照
  → effect: 应用特性 delta；coeffect: S0 快照已保存，逆操作: 回滚 delta，恢复 S0
  → effect: 执行 warmup + eval；coeffect: delta 已应用，逆操作: 回滚 delta，恢复 S0
  → effect: 收集性能指标；coeffect: eval 通过，逆操作: 回滚 delta，恢复 S0
  → 成功: 晋级为 S1；coeffect: 所有指标达标，逆操作: 回退到 S0
  → 未达标: 回退到 S0；effect: 保留证据，coeffect: S0 快照可用，逆操作: 无（已回退）
```

目标不是自动搜索所有参数，而是先把生产团队已经采用的稳健方法标准化：从最近稳定配置出发，
一次改变一个可解释变量，未达标即恢复基线。后续可在预算内增加受约束的自动实验策略。

### 6.5 两阶段部署异常回退能力

部署异常和回退能力采用分层、渐进增强的建设路径。两阶段共享 Diagnostic Handoff、Evidence、Policy 和报告
契约，不形成两套相互割裂的诊断入口。主 Agent 在部署、warmup、EvalScope 或 soak 异常后创建
Diagnostic Handoff，至少包含：

- deployment/change/configuration version ID；
- 本次唯一特性 delta；
- 模型、拓扑、组件版本和异常阶段；
- namespace、目标 UID 和异常时间窗；
- 已有 Evidence 索引、允许的采集通道与时间、容量、并发预算。

在 effect/coeffect 框架下，部署异常的发现和定位本身也是一种状态转移：

- effect: 采集证据并生成报告；
- coeffect: 需要 Diagnostic Handoff 授权 + 容量预算；逆操作: 丢弃临时采集数据和报告（诊断不修改集群状态，因此逆操作是清理而非回滚）。

诊断完成后，若需要执行恢复操作（如回退配置），则进入 6.3 中定义的标准回退路径，受相同的
effect/coeffect 约束。

#### 6.5.1 第一阶段：复用现有 insights，建立通用诊断闭环

第一阶段不以新增复杂诊断算法为前提，优先盘点、注册和编排社区已有能力：

- Kubernetes：API discovery、资源状态、owner 关系、Event、current/previous logs、调度与网络状态；
- InferNex：Chart/values、Bridge、LWS、Gateway、Router、PD-Orchestrator、Mooncake、cache-indexer 的
  状态与既有检查逻辑；
- 推理与硬件栈：vLLM/vLLM-Ascend、CANN、HCCL/HiXL、NPU 工具已有的日志特征、检查项
  和处置知识；
- 可观测系统：infernex-checker、Eagle Eye、Prometheus 及环境中已部署的日志平台。

上述能力通过版本化 insight/typed-tool contract 接入。每个 insight 应声明适用组件与版本、所需输入、
权限级别、资源预算、输出 schema、证据来源和失效条件。诊断编排按"现象分类—证据采集—规则或检查器
匹配—跨组件关联—结论与建议"执行，并在报告中区分已验证事实、推断、置信度、缺失证据和建议操作。

第一阶段的交付目标是覆盖常见部署、启动、路由、通信和资源类异常，建立稳定的输入输出契约与可重复
评测集，并证明复用优先能够减少重复建设。无法得到充分证据时必须明确返回"证据不足"或建议升级，
不得把模型推测包装成根因。

#### 6.5.2 第二阶段：接入专业 insights 和算法

第二阶段在第一阶段契约稳定后，接入专业诊断组沉淀的领域 insights、特征库、关联规则和诊断
算法，处理跨节点通信异常、复杂 CANN/HCCL/HiXL 问题、性能退化和多因素叠加等场景。专业能力以
可替换的 Diagnostic Provider 或受限 Subagent 方式接入，不直接获得部署控制权。

专业诊断结果除满足统一报告契约外，还应提供算法或规则版本、候选根因排序、置信度及其校准信息、
关键证据引用、反证或排除项和建议的下一步验证动作。进入推荐路径的专业能力应在脱敏数据集和
注入验证环境中评测，并以准确率、误报率、漏报率、Top-K 根因命中率及证据完整率作为准入和回归指标；
不同类别分别统计，避免用单一总体准确率掩盖薄弱场景。

专项 Provider 可在授权范围内读取跨 Node/Pod/container 的日志、Event 和拓扑，调用固定 Pod/host/
SSH 探针，或启动有时限和容量上限的 plog/CollectorRun。原始材料先存入 Evidence Store，Provider
通过 glob、grep、过滤、分页和 SHA-256 引用渐进读取。任何配置修改、重启、重新部署或回退仍由主
Agent 根据 Policy 和 effect/coeffect 约束发起并执行。

#### 6.5.3 阶段边界与降级行为

- 第一阶段是可独立使用的基线能力，不依赖第二阶段才可发布；
- 第二阶段通过同一 provider contract 增量启用，可按领域、版本或租户关闭；
- 专业 Provider 不可用、超时或置信度未达阈值时，系统保留第一阶段结论并明确降级状态；
- 不同 Provider 给出冲突结论时，不自动执行变更，而是展示证据、差异和待验证项；
- 两阶段的 insight、规则、算法和评测集均需版本化，保证结果可追溯、可回归、可回滚。

### 6.6 日志采集时机

默认策略是 `event-triggered-burst`，不是安装后持续采集：

- 正常状态只读取健康、拓扑、关键指标和必要日志；
- 已批准 rollout 期间只采集部署验收所需证据；
- 非升级情况下出现 Pod restart、unexpected deletion/replacement、节点异常或性能回归时，触发短时
  previous logs、plog 和底层诊断采集；
- 操作者或集群策略可显式启用持续采集，但必须单独配置保留期、容量和敏感数据策略；
- 若已经存在 Eagle Eye、Prometheus、Loki、hostPath 或其他日志平台，优先登记和查询已有证据。

**在 effect/coeffect 框架下，日志采集也是一个带类型的状态转移：effect 为"采集并保存证据"，
coeffect 为"有触发条件 + 容量预算"，逆操作为"清理临时采集数据"。** 容器内未外置的 plog 在 Pod
完全删除后无法恢复，因此异常观察器需要在 terminating/replacement 阶段尽早留证。这是物理限制，
不能通过事后 Agent 分析弥补。

### 6.7 长期运维与记忆

Agent 的长期能力分为四类，不使用一段不可审计的"模型记忆"代替：

1. Session：用户任务、消息、工具事件和 token 使用；
2. Semantic Memory：经用户确认或工具验证的环境事实、procedure 和配置含义；
3. Evidence Store：不可变原始日志、Event、评测结果、报告和 SHA-256；
4. Safety State：Configuration Version、Change Journal、批准和回退状态。

Safety State 是 effect/coeffect 类型系统的持久化载体： 每个 Configuration Version 记录一个
稳定状态点及其所有 coeffect 逆操作；Change Journal 记录每一步状态转移的 effect 和 coeffect，
形成完整的变更链。这保证了：
- 任何历史稳定状态都可精确重现；
- 从任意中间状态回退到之前任意状态都有确定性的执行路径；
- 回退的正确性由类型系统保证，而非依赖模型推理。

所有长期记录必须可查看、过期、导出和删除；模型推测不能直接进入长期事实。执行下一次部署前，
Agent 仍需重新验证可能变化的集群状态。

### 6.8 effect/coeffect 的形式化约束

为确保回退的完备性和正确性，effect/coeffect 类型系统遵循以下形式化约束：

1. **effect 完备性**：每个状态转移必须声明其对系统的所有可观测变更（effect），不允许存在未声明的
   副作用；
2. **coeffect 完备性**：每个状态转移必须声明其所有前提条件，不允许隐式依赖；
3. **逆操作确定性**：每个 effect 必须有一个确定性的逆操作（coeffect 的一部分），该逆操作由代码
   而非模型推理执行；
4. **状态一致性**：回退操作执行后，系统状态必须与目标历史状态一致（通过 post-check 验证）；
5. **级联阻断**：若回退后 post-check 未通过，立即停止自动操作并请求人工接管，不进行级联回退；
6. **批准绑定**：高风险状态转移的批准与 effect hash 和 resourceVersion 绑定，漂移时批准自动失效。

## 7. 与 InferNex 现有能力的关系

本提案遵循"复用而非重做"：

| 现有能力 | Agent 使用方式 |
| --- | --- |
| InferNex Helm Chart / examples | 作为配置来源、部署入口和版本对象，不复制模板 |
| InferNexService / Bridge / KServe | 通过 discovery 和公开 API 读取、创建或观察，不复制 controller |
| LWS / PD-Orchestrator | 读取 owner、generation、status、Event 和实际拓扑，作为部署 gate |
| infernex-checker | 复用确定性预检，并把结构化结果纳入计划与报告 |
| Hermes Router / Gateway | 验证真实 serving path、路由和流式/非流式请求 |
| vLLM/vLLM-Ascend | 维护版本 capability profile、参数兼容矩阵和 runtime 诊断工具 |
| Mooncake / cache-indexer | 验证 KVCache 链路、配置与性能，不重写缓存管理 |
| Eagle Eye / Prometheus | 优先使用已有指标和长期观测数据，避免重复采集 |
| CANN/HCCL/HiXL/NPU 工具 | 通过版本化固定 profile 和专项 Subagent 使用，不开放任意 shell |

若目标集群不存在某个预期 CRD 或组件，Agent 应展示 discovery 事实并降级能力，而不是把整个环境判定
为"非 InferNex 集群"。openFuyao 管理面/业务面、主 Chart 和 Bridge/KServe 形态均是一等兼容目标。

所有上述能力的接入都通过 effect/coeffect 类型化的 typed tool contract 实现： 每个 tool 声明其
effect（调用后对系统产生什么变更）和 coeffect（调用前需要满足什么前提、如何逆向恢复），确保
Agent 对 InferNex 现有能力的使用始终在可审计、可回退的边界内。

## 8. Policy、安全与回退

### 8.1 读宽写严

- Kubernetes GET/LIST、API discovery、日志与指标读取默认允许，但受当前 RBAC、scope、脱敏和预算约束；
- Pod exec、宿主机、SSH 和硬件检查属于 `active-read`，只能调用版本化固定 profile；
- Secret payload、任意 shell、任意路径读取和任意资源 patch 不提供给模型；
- create/update/delete、Helm upgrade/rollback、重启和性能压测按照风险要求人工批准。


在 effect/coeffect 框架下，"读宽写严"是类型层面的约束： 读操作不产生 effect（不修改系统状态），
因此默认允许；写操作必须声明 effect 并绑定 coeffect 逆操作，因此需要额外的 Policy 和批准。

### 8.2 Mode 与 Policy

建议提供 `detect`、`diagnose`、`modify`、`install` 和 `recover` 模式。Mode 只是权限上限，实际决策还
要结合 operator、namespace/target、action class、数据风险、时间/容量/并发预算、是否具有快照、
批准 hash 和 post-check。高权限模式应支持 TTL，超时自动退回只读模式。

**不同模式允许的 effect 类型不同：** detect 模式只允许无 effect 的读操作；modify 模式允许声明
effect 的写操作但需人工批准；recover 模式允许执行 coeffect 逆操作但必须基于已批准的回退计划。

### 8.3 配置版本与回退

任何修改前必须捕获可恢复基线，包括 Helm history、用户/effective values、Chart digest、相关非 Helm
资源、路由和验证报告引用。Secret 采用加密备份或外部引用；无法证明可恢复时阻断高风险变更。

批准绑定候选配置 hash、目标 UID/resourceVersion 和配置版本。应用后发生漂移时批准失效。异常发生后
先保留 Evidence，再恢复前一稳定版本并重新执行 serving 验证；恢复失败时停止级联自动操作并
请求人工接管。

配置版本是 effect/coeffect的核心持久化对象： 每个 Configuration Version 记录：
- 该版本对应的 effect 链（从基线到当前版本的所有变更）；
- 每步 effect 对应的 coeffect 逆操作；
- 基线快照引用和 post-check 条件。

这使得任意两个版本之间的差异和回退路径都可以精确计算和执行，而非依赖模型推理。

## 9. API 与兼容性原则

1. 优先提供版本化 typed tool/MCP contract，每个 tool 声明 effect 和 coeffect；
2. 新增可选字段保持向后兼容；不兼容变更提升 `apiVersion`；
3. alpha 阶段不要求新增 Kubernetes CRD，任务、Evidence 和变更状态可先保存在管理节点；
4. 如后续确需多实例协调或 Kubernetes-native 生命周期，再单独评审 CRD，而非把实现细节提前固化；
5. Pi、OpenCode 或其他 Runtime 只是适配器，替换 Runtime 不丢失 Policy、Evidence、版本和回退能力；
6. Agent 版本声明兼容的 InferNex、openFuyao、Kubernetes、vLLM-Ascend、CANN 和模型接口矩阵；
7. 未安装或禁用 Agent 时，InferNex 原有安装和推理路径完全不变。

## 10. 当前验证与开发状态

社区正式接受本提案之前，提案发起方已进行独立候选验证，以降低概念风险。当前原型已完成：

- 管理节点一键在线/离线安装，支持 linux/amd64、linux/arm64 和 openEuler 使用方式；
- 自动发现 Kubernetes、Helm、openFuyao 主 Chart 与 Bridge 形态；
- OpenAI-compatible 模型配置、CLI/TUI、上下文压缩、长输出和 Session 基础能力；
- Kubernetes/Helm/InferNex 只读诊断、Node/Pod/container 日志与受控 active-read；
- 本地历史日志 glob/grep/分页、噪声过滤、Evidence 和 Markdown 报告；
- 部分 plog、PFC、HCCL/CANN 采集 profile 与 CANN/HiXL Skill；
- 独立诊断 Subagent MCP 端点，具备 Token、namespace 和资源预算边界；
- Agent 自有变更记录、部分部署/渐进实验、安装恢复点和回退纵向切片；
- effect/coeffect 类型系统原型：每个部署步骤声明 effect 与 coeffect，回退路径可验证；
- Go 单测/vet、Helm render、Kind 冒烟、微型模型部署/推理、离线重装和双架构制品流水线。

这些结果只证明架构可以实现，不代表已达到生产可用。仍需社区确认接口边界，并完成 InferNex 主线
合入、A2/NPU、PD 分离、Mooncake、EvalScope、注入验证和恢复演练。

建议在正式 PR 中附上当前原型仓库、验证流水线和设计文档链接，但不要求社区直接接受全部原型代码。
代码应按可独立评审的纵向切片逐步贡献。

## 11. 分阶段实施计划

### 11.1 Alpha：原生只读内核与部署验证

- 在 InferNex 主仓建立可选 Agent 目录、owner 和构建边界；
- 合入 environment/capability discovery、只读 typed tools（声明 effect/coeffect）、Evidence 与基础报告；
- 对齐主 Chart、Bridge、LWS、Gateway 和 checker 接口；
- 完成管理节点安装、禁用开关、双架构构建和离线制品；
- 使用现有 InferNex 示例完成部署、warmup 和 serving-path E2E。

### 11.2 Beta：受控部署、实验、诊断和回退

- 完成 Configuration Version Manager 与 Change Journal（effect/coeffect 持久化）；
- 合入主 Chart values/history/render/diff/upgrade/rollback typed workflow，每个步骤绑定 effect/coeffect；
- 完成一次一个变量的实验、EvalScope、性能基线和 soak gate；
- 完成 Diagnostic Handoff、专项 Subagent 联调和异常事件短时留证；
- 完成 openEuler aarch64 与真实 Ascend PD 分离环境测试；
-*验证 effect/coeffect 类型系统下的完整回退链：从任意中间状态回退到任意历史稳定状态。

### 11.3 Stable：长期运维与生产准备

- mode/policy profile、TTL、统一审计和多租户 scope；
- 性能回归、配置漂移和异常 replacement 检测；
- 与 Eagle Eye/日志平台集成，明确数据保留和隐私策略；
- 升级/降级、备份恢复、注入验证和生产可用性审查；
- 建立 InferNex/vLLM-Ascend/CANN 兼容矩阵和社区维护流程。

## 12. 测试计划

### 12.1 单元与契约测试

- Policy allow/deny/approval/snapshot/defer 决策；
- Secret 脱敏、scope、日志/时间/token/并发预算；
- typed tool schema 与兼容性；
- effect/coeffect 类型约束验证：每个 tool 的 effect 和 coeffect 声明与实际行为一致；
- coeffect 逆操作正确性：执行 effect 后再执行逆操作，系统状态与 effect 前一致；
- Evidence hash、分页、截断、噪声过滤和报告引用；
- Configuration Version、change 状态机、失败回退和重启恢复；
- OpenAI-compatible streaming、tool-call parser、重试与上下文压缩。

### 12.2 集成测试

- Kind：主 Chart/Bridge discovery、Helm render、部署、warmup、验证和回退；
- 安装：在线/离线、升级、卸载、失败恢复、amd64/arm64；
- Diagnostic Subagent：鉴权、scope、跨 Pod 日志、预算、报告和越权拒绝；
- Runtime：不同 OpenAI-compatible 模型、长工具循环、空流和长报告；
- 端到端回退验证：在部署的每个阶段注入异常，验证回退到任意历史稳定状态的正确性。

### 12.3 真实环境 E2E

- openEuler aarch64 + Ascend NPU；
- 聚合和 PD 分离部署；
- vLLM-Ascend、Mooncake、Hermes Router、Gateway 和 Eagle Eye；
- 新模型部署、单特性实验、EvalScope 单轮/多轮和性能对照；
- Pod 异常重建、rank 启动异常、通信异常、服务不可达和性能回归注入验证；
- 基线恢复后确认业务服务可用且配置、路由和指标回到预期状态。

## 13. 毕业标准

### 13.1 Alpha

- 默认关闭或只读启用，不影响现有 InferNex 安装；
- 在支持矩阵内能自动发现环境并生成准确的部署/诊断报告；
- 管理节点在线和离线安装、禁用、卸载通过；
- 不向模型暴露 kubeconfig、Secret payload 或任意 shell；
- 所有只读 typed tools 正确声明 effect（无）和 coeffect。

### 13.2 Beta

- 至少完成聚合与 PD 分离各一条真实部署闭环；
- 部署异常能关联 Evidence、调用专项诊断并恢复稳定基线；
- 至少一个新模型完成"部署—warmup—eval—soak—报告"；
- 至少一个加速特性完成可重复的单变量 TPS/TTFT 对比；
- 所有修改均可关联批准、配置版本、change ID 和 post-check；
- effect/coeffect 类型系统通过全部契约测试，回退链在所有测试场景下验证通过。

### 13.3 Stable

- 支持矩阵和升级策略明确，关键兼容组合进入 CI/E2E；
- 完成生产可用性、安全、数据保留和灾难恢复审查；
- Agent/模型/诊断 Subagent 异常不影响已运行的 InferNex 服务；
- 现场部署时间、人工操作数、首因定位时间和恢复验证时间达到约定改进目标。

## 14. 可观测性与成功指标

建议采集以下产品指标，默认不包含模型输入、Secret 或原始业务内容：

- deployment workflow 成功率、各阶段耗时和人工交互次数；
- 从任务开始到首个有效 serving response 的时间；
- 从异常发生到 Evidence 保存、初步诊断和恢复的时间；
- 自动发现覆盖率、工具失败率、被 Policy 拒绝/请求批准的操作数；
- 回退成功率和恢复后 serving-path 验证成功率；
- 单特性实验可重复率、稳定版本晋级率；
- effect/coeffect 契约覆盖率：声明了 effect/coeffect 的 typed tool 占比；
- 回退路径覆盖率：可从任意中间状态回退到任意历史稳定状态的测试通过率；
- 模型调用、tool-call、上下文压缩和 token 使用；
- 用户采纳、修改或拒绝 Agent 建议的比例。

社区应在真实环境基线建立后确定具体 SLO，草案阶段不虚构提升百分比。

## 15. 风险与缓解措施

1. **模型错误建议或循环调用**：使用 typed tools（带 effect/coeffect）、预算、确定性 gate、tool-loop
   上限和人工批准；
2. **高权限造成集群风险**：读宽写严，active-read 固定 profile，高风险 Mode 使用 TTL，修改前强制快照；
3. **日志泄露或上下文膨胀**：脱敏、Evidence 本地化、hash/分页、容量和保留期限制；
4. **Agent 与 InferNex 版本漂移**：capability discovery、版本兼容矩阵和 N-1/N+1 契约测试；
5. **形成第二套控制面**：不复制 controller/CRD，不保存需 reconcile 的集群真相，写操作走现有稳定入口；
6. **依赖某个通用 Agent Runtime**：Core 与 Runtime 分层，Pi/OpenCode 等只作可替换适配器；
7. **默认持续采集成本过高**：默认事件触发短采，复用 Eagle Eye/Loki/hostPath，持续采集显式启用；
8. **回退扩大影响**：coeffect 逆操作为确定性代码而非模型推理，回退只针对已记录版本和目标，恢复
   失败立即停止并请求人工接管。

## 16. 替代方案

### 16.1 只维护部署文档和 FAQ

成本最低，但无法根据当前集群状态选择路径，也不能自动保留证据、比较实验或安全回退。适合作为知识
来源，不足以完成部署闭环。**尤其无法提供 effect/coeffect 级别的回退保证。**

### 16.2 只提供 checker 和脚本集合

确定性强，适合单项预检；但用户仍需决定何时、在哪些节点/Pod、以什么顺序执行，并人工关联结果。
本提案应复用 checker 和脚本，把它们注册为可版本化、可测试的 typed tools，**并绑定 effect/coeffect，
使每个检查和修复步骤都可审计、可回退**。

### 16.3 通用 Agent + Kubernetes MCP + Skill

可以快速验证交互，但缺少 InferNex 配置版本、部署状态机、专项成功门槛和恢复事务。该组合适合作为
Runtime 和知识载体，不应成为安全内核。**通用 Agent 无法提供 effect/coeffect 类型系统保障，回退
路径的正确性只能依赖模型推理，而非确定性代码。**

### 16.4 默认常驻采集所有日志

有利于事后分析，但存储、性能、隐私和运维成本高，并与已有 Eagle Eye/日志平台重复。本提案选择
必要指标常规观测 + 异常事件短时留证 + 显式持续采集。

### 16.5 新建独立于 InferNex 的长期项目

短期迭代灵活，但容易形成第二套组件模型、发布节奏和部署入口。本提案允许在社区评审前独立验证，
但第一优先级是按 InferNex 目录、接口、版本和 CI 规范分阶段上游贡献。

## 17. 所需基础设施与社区协作

- InferNex 主仓 Issue、组件 owner、评审者和分阶段里程碑；
- SIG AI Inference 负责 InferNex 接口、部署成功标准和发布兼容性评审；
- 建议邀请 AgenticOps SIG 参与 Agent Runtime、MCP、Policy、审计和安全边界评审；
- vLLM-Ascend/NPU 诊断团队通过版本化 Subagent contract 解耦贡献；
- 社区提供可重复的 Ascend 测试窗口或现有 CI/E2E 接入方式；
- 发布流水线复用 InferNex 的版本、SBOM、许可证、双架构和离线制品规范。

## 18. 实施历史

- 2026-08-17：简要需求描述和规划
- 2026-08-18：形成 oFEP 草案；明确部署为产品主线，专项诊断服务于部署闭环；引入 DeepSeek Harness
  的 effect/coeffect 类型系统作为架构主线，确保所有状态转移可审计、可回退；明确默认按事件短时
  采集而非持续采集；记录已有候选验证和分阶段上游贡献方案。

## 19. 待社区决策事项

1. 该能力作为 `component/InferNex-Agent` 进入 InferNex 主仓，还是采用其他社区命名与目录；
2. owning SIG 是否为 SIG AI Inference，AgenticOps SIG 是否作为 participating SIG；
3. alpha 阶段首批合入范围：建议只读 Core、Evidence、安装和部署验证，暂不合高风险修改；
4. InferNex 主 Chart、Bridge/KServe 两条部署入口的稳定 API owner 与兼容承诺；
5. Ascend/PD 分离真实环境的验收资源、测试数据和验证注入范围；
6. Agent 随 InferNex 主版本发布，还是先保留独立 alpha feature gate；
7. 模型接口、日志和长期记忆在社区环境中的数据治理要求；
8. **effect/coeffect 类型系统的具体 schema 和契约格式是否需要与 AgenticOps SIG 对齐。**

## 附录 A：术语

| 术语 | 含义 |
| --- | --- |
| Deployment Agent | 以部署稳定推理服务为目标，能够规划、执行、验证和回退的主 Agent |
| Diagnostic Subagent | 受限的专项分析角色，只返回证据和建议，不拥有部署控制面 |
| Effect | 一个状态转移对系统产生的可观测变更（如创建资源、修改配置） |
| Coeffect | 一个状态转移所需的前提条件及其逆操作（如基线快照已保存、回滚到版本 N-1） |
| Evidence | 带来源、时间、目标 UID 和 SHA-256 的原始日志、Event、指标、评测或报告 |
| Configuration Version | 可比较、可恢复的 InferNex/Helm/相关资源配置版本，包含完整的 effect 链和 coeffect 逆操作 |
| Change Journal | 记录计划、批准、应用、验证、提交或回退的追加写事件，每条记录绑定 effect 和 coeffect |
| Stable Baseline | 已通过 readiness、serving、eval 和 soak 的稳定配置及其验证证据 |
| Active-read | 可能进入 Pod/节点或产生有限负载、但不修改 desired state 的固定诊断动作 |
| Event-triggered burst | 异常或验证失败时启动的有界短时证据采集策略 |
