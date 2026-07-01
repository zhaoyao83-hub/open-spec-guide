# add-login-page Tasks

## 1. 规范与设计（DoR）

### 1.1 产出 `auth-login` specs delta

- 动作：补齐 `openspec/changes/add-login-page/specs/auth-login/spec.md`，确保每个 Requirement 至少 1 个 Scenario，且使用 GIVEN/WHEN/THEN/AND
- 关联：`auth-login/spec.md` 全部 Requirements/Scenarios
- 产物：`openspec/changes/add-login-page/specs/auth-login/spec.md`
- 验收标准：覆盖至少 6 个关键场景（空值校验、格式校验、提交态、mock 成功、mock 失败、记住我刷新恢复），格式满足 `openspec/config.yaml` 约束

### 1.2 产出登录页关键决策与交互策略

- 动作：补齐 `design.md`，明确校验触发策略、错误模型、记住我本地存储键、mock 登录规则、响应式策略与可访问性要点
- 关联：`design.md` 的 Key Decisions 与 Data Flow
- 产物：`openspec/changes/add-login-page/design.md`
- 验收标准：每条关键对外行为在 design 中都有明确决策与理由，且与 specs 场景无冲突

### 1.3 产出实现任务清单（可追溯）

- 动作：补齐 tasks，确保每项可执行、可验收，并标注可追溯的 specs/design 条目
- 关联：本文件 2.x/3.x
- 产物：`openspec/changes/add-login-page/tasks.md`
- 验收标准：任务编号完整、每项包含产物与验收口径、能映射到对应 spec/design

### 1.4 严格校验（进入实现前门禁）

- 动作：执行严格校验并修复所有不通过项
- 关联：proposal/specs/design/tasks 全部
- 产物：严格校验通过的输出记录（本地或 CI）
- 验收标准：`openspec validate add-login-page --strict` 通过

## 2. 前端实现（按场景回放）

### 2.1 增加登录页组件与响应式布局

- 动作：新增登录页组件（页面或组件形态），实现基础布局与响应式（移动端与桌面端均可用）
- 关联 specs：`Requirement: 页面必须响应式适配常见宽度` 的所有场景
- 关联 design：Responsive 策略
- 产物：Vue SFC + 样式（实现侧文件路径由工程约定决定）
- 验收标准：在窄屏与宽屏下布局稳定、输入与按钮可操作，且符合 spec 场景描述

### 2.2 实现字段状态与校验规则

- 动作：实现 account/password 字段状态、touched 管理、提交时全量校验、失焦增量校验（如 design 选择）
- 关联 specs：`Requirement: 登录表单必须提供账号与密码输入，并在提交前完成前端校验` 的所有场景
- 关联 design：校验触发与错误模型
- 产物：组件内状态与校验逻辑
- 验收标准：空值与格式不合法时展示对应错误文案，且校验不通过必须阻止提交

### 2.3 实现提交态与防重复提交

- 动作：实现 submitting 状态；提交中禁用输入与按钮；Enter 键提交与点击一致；防止重复触发 mockLogin
- 关联 specs：`Requirement: 提交过程必须有提交态并防止重复提交` 的所有场景
- 关联 design：提交态策略
- 产物：提交态逻辑与 UI 表现
- 验收标准：提交中不可重复提交；提交结束后状态正确恢复

### 2.4 实现 Mock 登录成功与失败处理

- 动作：实现 mockLogin（带延迟）与成功/失败分支；失败时展示统一错误并清空密码；成功时进入已登录态展示成功提示
- 关联 specs：`Requirement: Mock 登录校验必须支持成功与失败，并以统一方式提示错误` 的所有场景
- 关联 design：Mock 登录策略与错误展示策略
- 产物：mockLogin 实现 + 组件交互
- 验收标准：成功/失败均可按 spec 场景回放；错误提示不泄露敏感信息

### 2.5 实现“记住我”持久化与清理

- 动作：实现 rememberMe 勾选持久化（仅 account 与 rememberMe）；页面加载回填；取消勾选清理本地存储
- 关联 specs：`Requirement: “记住我”必须持久化账号与勾选状态且不得保存密码` 的所有场景
- 关联 design：记住我策略与键名约定
- 产物：localStorage 读写逻辑
- 验收标准：刷新后恢复账号与勾选；密码不被持久化；取消勾选后不再恢复

## 3. 验收与归档（DoD）

### 3.1 场景回放验收

- 动作：逐条回放 `auth-login/spec.md` 的场景（成功/失败/校验/提交态/记住我/响应式）
- 关联 specs：全部 Scenarios
- 产物：回放记录（手工用例清单或自动化用例）
- 验收标准：所有场景均通过，且与文案/交互一致

### 3.2 严格校验与归档回写

- 动作：再次严格校验后执行归档
- 关联：proposal/specs/design/tasks 全部
- 产物：归档后的 `openspec/changes/archive/` 记录与稳态 specs 回写
- 验收标准：`openspec validate add-login-page --strict` 通过，且变更可归档
