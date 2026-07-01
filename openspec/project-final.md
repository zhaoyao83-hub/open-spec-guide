# OpenSpec 完整实践参考（Vue3 前端）

适用范围：本项目 Vue3 前端全生命周期开发。所有对外可观测行为的变更必须规范先行，以 OpenSpec 工件作为唯一协作入口与评审依据。

优先级：当本文与 `openspec/config.yaml`、`openspec/AGENTS.md` 存在冲突时，以 `openspec/config.yaml` 与 `openspec/AGENTS.md` 为准。接口契约基线见 `openspec/specs/api-contract/spec.md`。

## 1. 目录结构与职责

```text
openspec/
  specs/                      # 已上线稳态能力规范（事实真相）
  changes/                    # 未上线变更提案 + 差分规范（迭代中）
    <change-name>/            # 单次变更容器（proposal/specs delta/design/tasks）
    archive/                  # 已完成变更归档（由归档动作生成）
  config.yaml                 # 规范写作与校验规则（强约束）
  AGENTS.md                   # Agent 必须遵循的工作流总则（强约束）
  project-quick-start.md      # 新成员快速启动（精简版）
```

## 2. 关键概念（用于沟通对齐）

- 对外可观测行为：用户或外部系统可观察到的变化（路由/API/错误/权限/数据结构/事件/SLA/关键 UI 状态）。
- capability：单一聚焦能力的规范目录（kebab-case），例如 `auth-login`、`api-contract`。
- change：一次可追踪的变更单元（动词开头 + kebab-case），例如 `add-login-page`。
- specs：稳态事实真相，只记录“已对外承诺/已上线”的能力规范。
- specs delta：变更内的差分规范（计划变更），位于 `openspec/changes/<change>/specs/`，归档后回写到稳态 specs。
- proposal：变更入口摘要，用于评审“做不做、做多大、影响谁、风险与边界”。
- DoR / DoD：进入实现前的门槛 / 变更完成可归档的条件。
- BREAKING：对已存在对外承诺的不兼容变更，必须显式标注并给迁移与回滚策略。

## 3. 命名规范

- capability：kebab-case，例如 `auth-login`、`user-profile`
- change：动词开头 + kebab-case，例如 `add-login-page`、`update-auth-flow`、`remove-legacy-endpoint`

## 4. 工作流（标准闭环）

下面是推荐的最小闭环节奏，适用于新增页面、交互流程、接口与契约变更等：

1. 明确边界：写清目标、非目标、对外可观测行为清单
2. 创建 change：创建 `openspec/changes/<change>/`，补齐 proposal 初稿
3. 评审提案：先评审 proposal（是否值得做、范围是否合理、是否 BREAKING、影响面是否完整）
4. 补齐规范与设计：完成 specs delta + design + tasks
5. 严格校验：规范严格校验通过后，才进入实现
6. 实现与验收：按 tasks 逐项落地，验收以 specs 的 Scenarios 与 tasks 的产物为准
7. 归档回写：完成后归档 change，并将差分规范回写到稳态 `openspec/specs/`

## 5. 工件说明与最小模板

### 5.1 proposal.md（变更提案）

定位：变更入口摘要，负责对齐 Why/What/Impact/边界，作为评审第一门禁。

最小模板：

- Why：1–2 句话说明问题/机会（为什么现在做）
- What Changes：列出对外可观测行为的新增/修改/移除；如有破坏性变更标注 **BREAKING**
- Impact：受影响 capability、兼容性风险、迁移步骤、回滚策略
- Out of Scope（可选）：明确本次不做什么
- Acceptance（可选）：高层验收口径（细化验收放在 specs 场景与 tasks 产物中）

### 5.2 specs delta（差分规范）

定位：描述系统必须做到什么（Requirements + Scenarios），作为实现与验收依据。

建议拆分：

- 前端行为能力：例如 `auth-login`（路由、表单、UI 状态、重定向规则）
- 接口契约能力：例如 `auth-api`（请求/响应、错误模型、字段约束）

最小结构（以 `openspec/config.yaml` 约束为准）：

```markdown
# <Capability> Specification

## Requirements

### Requirement: <一句话强约束>

#### Scenario: <具体场景>

- **GIVEN** ...
- **WHEN** ...
- **THEN** ...
- **AND** ...
```

### 5.3 design.md（设计）

定位：记录关键决策、权衡与替代方案，避免“只存在聊天记录的关键需求”。

最小结构：

- Goals / Non-Goals
- Key Decisions（含选择理由）
- Data Flow / Interaction Notes（可选）
- Alternatives Considered（可选）

### 5.4 tasks.md（任务清单）

定位：把变更拆解为可执行、可验收、可追溯的步骤；每项必须有可验证产物。

最小结构：

- 分级编号（1.1、1.2…）
- 每项包含：动作描述 + 关联的 specs/design 条目 + 产物与验收标准

## 6. 门禁（合并前最小要求）

对外可观测行为变更时，必须满足：

- 工件齐全：`openspec/changes/<change>/` 下至少包含 proposal/specs delta/design/tasks
- 严格校验：必须提供严格校验通过的证据（本地输出或 CI 记录）
- BREAKING：proposal 的 What Changes 必须标注 **BREAKING**，Impact 必须包含迁移与回滚策略

推荐评审顺序：

- proposal → specs delta → design → tasks → 实现代码

## 7. DoR / DoD（可执行口径）

### 7.1 DoR（进入实现前）

- specs：每个 Requirement 至少包含一个 Scenario，且关键路径均有场景覆盖
- design：关键策略明确（例如会话策略、路由守卫、错误展示/映射策略）
- tasks：每项任务可执行、可验收、可追溯，且产物类型明确
- validate：严格校验通过

### 7.2 DoD（完成并可归档）

- tasks：所有任务完成且验收通过
- specs：变更规范可回放、可审阅、可追踪；严格校验通过
- archive：变更已归档，差分规范回写到稳态 `openspec/specs/`

## 8. 校验与归档

CLI 可用时：

```bash
openspec validate --specs --strict
openspec validate <change-name> --strict
openspec archive <change-name>
```

CLI 不可用时：使用 Trae 中的 OpenSpec 工作流能力完成创建、校验与归档，并确保团队至少存在一种可复现的严格校验路径。

## 9. Change 结构示例（登录页）

```text
openspec/
  changes/
    add-login-page/
      proposal.md
      design.md
      tasks.md
      specs/
        auth-login/
          spec.md
        auth-api/
          spec.md
```

## 10. 实现侧映射建议（Vue3）

- capability 与代码组织建议保持可对应：避免“规范与实现找不到映射关系”。
- 验收口径以 specs 的 Scenarios 与 tasks 的产物为准；实现阶段至少提供可回放验证方式（手工用例清单或自动化测试）。

## 11. 示例与细则（合并自 craft）

### 11.1 明确变更边界（MVP）

以“新增登录页面”为例：

- 目标（示例）：登录页 + 登录动作 + 成功后进入受保护区域（如 `/`），失败展示统一错误
- 非目标（示例）：注册、找回密码、多因素、第三方 OAuth
- 对外可观测行为清单（按需勾选）：路由与跳转、接口端点、错误码/错误结构、权限/会话、事件埋点、SLA

说明：该步骤是 proposal 的输入，并应回写到 proposal 的 What Changes / Out of Scope / Impact 中，作为评审与后续验收依据。

### 11.2 proposal 补充说明

- 什么是 proposal：变更入口摘要，用于在实现前对齐共识（为什么做、改什么、影响谁、风险与边界），不替代 specs/design/tasks。
- 什么时候创建 proposal：只要涉及对外可观测行为变化，就必须创建；纯内部重构且确认不改变对外行为时可简化，但仍建议留存以便追踪决策。

### 11.3 tasks 拆解示例（登录页）

- 1.1 定义 `auth-login` 的 specs delta（产物：spec.md）
- 1.2（如需）定义 `auth-api` 的端点与错误规范差分（产物：spec.md，需符合 api-contract）
- 1.3 补齐 design：状态机、路由守卫、会话策略（产物：design.md）
- 1.4 建立页面路由与受保护路由规则（验收：未登录访问 protected 必定跳转且带 redirect）
- 1.5 实现登录页 UI + 校验 + 提交态（验收：行为与 specs 场景一致）
- 1.6 对接登录服务（mock 或 API）+ 统一错误映射（验收：错误处理与规范一致）
- 1.7 最小回归验证清单（产物：手工用例列表或自动化测试）

### 11.4 校验时机与失败处理

- proposal 初稿完成后：先评审范围与影响（先对齐做不做、做多大）
- specs/design/tasks 补齐后：必须严格校验通过，才允许进入实现
- 归档前：再次严格校验，确保差分规范可回写为事实真相
- 校验失败时：优先修复规范结构与格式（Requirement/Scenario、GIVEN/WHEN/THEN/AND、命名与契约约束），避免带着未对齐规范进入实现

### 11.5 评审检查清单（最小集）

- proposal：Why/What Changes/Impact 清晰；Out of Scope 明确；BREAKING 已标注（如适用）
- specs delta：关键路径（成功/失败/回跳/路由守卫）均有 Scenario；术语一致；对外契约符合 api-contract
- design：会话策略、路由守卫策略、错误展示/映射策略已明确；关键权衡与替代方案可解释
- tasks：每项任务可执行、可验收、可追溯；产物类型清楚（代码/测试/脚本/用例清单）
