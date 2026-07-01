# Step by Step

本文件作为工程总则/实践案例，给出一个可复用的最小闭环路径：从 proposal → specs delta → design → tasks → 实现 → 校验/归档。示例以“响应式登录页（账号密码 + 表单校验 + 错误提示 + 记住我 + Mock 登录）”为例。

## 0. 前置约束（必须遵守）

- 所有对外可观测行为变更（页面流程、路由、错误提示、权限会话等）必须先走 change 工件流程，禁止直接写业务代码。
- 不是所有变更都需要四件套，按影响面分级选择（详见 `AGENTS.md` 变更分级表）：
  - **小改动**（文案、样式）→ 只需 `proposal.md` 一句话
  - **中等改动**（交互调整）→ `proposal.md` + `tasks.md`
  - **大改动**（新页面/API/路由）→ 四件套完整流程
- 稳态事实规范在 `openspec/specs/`；计划中的变更与差分规范在 `openspec/changes/`。
- 规范写作与校验规则以 `openspec/config.yaml` 与 `openspec/AGENTS.md` 为准。

## 1. 极简流程（推荐）

### 1) 明确边界（作为 proposal 输入）

- 目标：响应式登录页；账号/密码输入；前端表单校验；错误文案提示；“记住我”；Mock 登录成功/失败流程
- 非目标：注册、找回密码、第三方 OAuth、多因素认证
- 对外可观测行为清单（用于 proposal 的 What Changes）：页面与交互状态、（如有）路由与跳转、错误提示策略、会话/记住我策略

### 2) 创建 change（唯一变更单元）

- 目录：`openspec/changes/add-login-page/`
- 工件四件套（必须齐全）：`proposal.md` / `specs/` / `design.md` / `tasks.md`

#### 提示词（创建 change）

```text
你是一个严格遵循 OpenSpec 工作流的资深前端工程师。请在当前仓库中创建一个新的 change，必须符合 openspec/AGENTS.md 与 openspec/config.yaml 的强制约束：禁止跳过 change/proposal/specs/design/tasks；specs 必须按 Requirement/Scenario 且使用 GIVEN/WHEN/THEN/AND 项目符号；用强制性措辞（必须/应当/SHALL/MUST）。

变更命名（动词开头+kebab-case）：add-login-page

目标：开发一个响应式登录页面，包含账号/密码输入、前端表单校验、错误文案提示、“记住我”选项、以及模拟登录校验（mock 成功/失败）。
非目标：注册、找回密码、OAuth、多因素。
对外可观测行为：页面表单交互状态、错误提示策略、记住我持久化（不存密码）、提交态、防重复提交、mock 登录成功/失败展示与后续状态。

请你执行以下动作并输出最终文件内容（不要只给大纲）：
1) 创建目录：openspec/changes/add-login-page/
2) 生成四件套工件（文件必须存在且内容完整）：
   - openspec/changes/add-login-page/proposal.md
   - openspec/changes/add-login-page/design.md
   - openspec/changes/add-login-page/tasks.md（使用 1.1、1.2… 分级编号；每项写清“产物/验收标准/可追溯到哪个 spec/design”）
   - openspec/changes/add-login-page/specs/auth-login/spec.md（至少 6 个 Scenario，覆盖：空值校验、格式校验、提交态、mock 成功、mock 失败、记住我刷新恢复；每个 Requirement 至少 1 个 Scenario）

约束与偏好：
- 不要引入后端真实 API，mock 登录即可（可在 design 里定义 mock 规则，例如固定账号/密码与延迟）。
- 错误提示不要泄露敏感信息。
- 记住我只保存 account 与 rememberMe，不保存 password。
- 文档语言使用中文。
- 输出时按文件路径分段展示，便于我直接粘贴到仓库。
```

### 3) 完善工件（proposal/specs/design/tasks）

- proposal.md：Why / What Changes（含 **BREAKING**）/ Impact / Out of Scope
- specs delta：Requirement/Scenario 结构；步骤使用 **GIVEN**/**WHEN**/**THEN**/**AND**；强制性措辞（必须/应当/SHALL/MUST）
- design.md：关键决策（状态模型/校验与错误策略/记住我存储/Mock 规则/可访问性与键盘交互）
- tasks.md：分级编号（1.1、1.2…）；每项可执行、可验收，且可追溯到 spec/design

### 4) 严格校验（DoR 门禁）

- 进入实现前必须严格校验通过：`openspec validate add-login-page --strict`
- 校验不通过时，先修复规范结构/格式与术语一致性，再进入编码

#### 提示词（严格校验）

```text
你是严格遵循 OpenSpec 工作流的规范审查员。请对当前仓库的 change：openspec/changes/add-login-page/ 执行“严格校验（strict）”并输出校验结果报告。

校验范围（必须逐项检查并在报告中给出 PASS/FAIL 与证据位置）：
1) proposal.md 是否包含 Why / What Changes（含 BREAKING 标注规则）/ Impact / Out of Scope
2) specs/auth-login/spec.md 是否满足 openspec/config.yaml：
   - 每个 ### Requirement 至少包含一个 #### Scenario
   - 每个 Scenario 的步骤是否全部使用 - **GIVEN**/**WHEN**/**THEN**/**AND** 的项目符号格式
   - 需求是否使用强制性措辞（必须/应当/SHALL/MUST），避免“可能/建议”
3) tasks.md 是否满足 openspec/config.yaml：
   - 使用分级编号（1.1、1.2…）
   - 每项任务是否可执行、可验收，且包含产物与验收标准
   - 是否能追溯到对应的 spec/design 条目
4) design.md 是否明确关键决策、权衡与替代方案，并与 specs 不冲突

输出要求：
- 先给出总览：是否通过 DoR（可进入实现）
- 再按文件分段给出：检查项 → 结论（PASS/FAIL）→ 证据（行号或引用片段）→ 修复建议（如 FAIL）
- 如果环境中存在 openspec CLI，请执行并贴出完整命令与输出：
  - openspec validate add-login-page --strict
  否则进行等价的人工严格校验并明确说明“CLI 不可用”。
```

### 5) 实现与场景回放（以 specs 为准）

- 实现时严格对照 specs 的 Scenario 回放验收

#### 提示词（按 change 生成实现代码）

```text
你是严格遵循 OpenSpec 工作流的资深前端工程师。请基于已存在的 change：openspec/changes/add-login-page/ 生成并直接修改仓库代码完成实现（不是只给建议）。你必须先完整阅读并以其为唯一依据：proposal.md、design.md、tasks.md、specs/auth-login/spec.md；实现必须逐条满足 spec 的 Requirements/Scenarios（GIVEN/WHEN/THEN/AND）。

实现约束：
- 项目为 vue3-vite-openspec（Vue3 + TS + Vite），不要引入新依赖（不加路由/表单库/校验库）。
- 只实现登录页与 mock 登录，不接真实后端 API。
- “记住我”只持久化 account 与 rememberMe，不得保存 password；localStorage 键使用 design 约定：authLogin.rememberMe / authLogin.account；取消勾选要清理。
- 校验规则必须与 spec 一致：账号 4–32、字母开头、仅字母/数字/下划线；密码 8–64 且至少包含 1 个字母与 1 个数字；空值分别提示“请输入账号/请输入密码”；格式错误提示“账号格式不正确/密码格式不正确”。
- 提交态：submitting=true 时禁用输入与按钮并展示“登录中…”或等效 loading；防重复提交；Enter 提交与点击按钮一致。
- mock 失败：展示表单级错误“账号或密码错误，请重试”，不得泄露“账号不存在/密码错误”等细节；失败后清空密码输入框；退出提交态。
- mock 成功：展示“登录成功”并进入已登录态（例如隐藏表单并展示欢迎信息）；退出提交态。
- 响应式：窄屏（<480px）单列可用，按钮易点击；桌面端居中且有最大宽度（约 420–480px）。
- 输出形式：直接对仓库应用代码变更（创建必要的 Vue 组件/样式，并更新 App.vue 作为入口渲染登录页）；改动尽量小且可运行。
- 完成后执行并报告：npm run build（或等效验证），确保无 TS/Vue 报错。
```

### 6) 完成门禁（DoD：实现完成后再次严格校验）

#### 提示词（DoD 再次严格校验）

```text
你是严格遵循 OpenSpec 工作流的 DoD 审查员。请对已实现完成的 change：openspec/changes/add-login-page/ 执行“完成门禁（DoD）再次严格校验”，并输出可用于归档的校验报告。

你必须先阅读并交叉核对以下内容：
- openspec/changes/add-login-page/proposal.md
- openspec/changes/add-login-page/design.md
- openspec/changes/add-login-page/tasks.md
- openspec/changes/add-login-page/specs/auth-login/spec.md
- 实现代码（至少包含当前登录页入口与组件实现；从仓库中定位对应文件）

DoD 校验范围（逐项给出 PASS/FAIL + 证据）：
1) 任务完成度：tasks.md 中 2.x/3.x 的实现与验收任务是否均已完成，且每项有对应产物/证据（文件路径、命令输出或回放记录）
2) 规范一致性：实现是否逐条满足 auth-login/spec.md 的 Requirements/Scenarios（包含：
   - 空值提示文案“请输入账号/请输入密码”
   - 格式规则与文案“账号格式不正确/密码格式不正确”
   - submitting 提交态、禁用、防重复提交、Enter 提交一致
   - mock 成功“登录成功”+ 已登录态
   - mock 失败“账号或密码错误，请重试”+ 不泄露细节 + 清空密码 + 退出提交态
   - 记住我仅持久化 account/rememberMe（不存 password），刷新恢复与取消清理
   - <480px 响应式可用与按钮可触达
）
3) 设计一致性：localStorage 键名与行为是否符合 design 约定（authLogin.rememberMe/authLogin.account），且无与 specs 冲突
4) 工程可用性：必须提供并贴出验证命令输出（至少一个）：
   - 在 vue3-vite-openspec 目录执行：npm run build
5) 严格校验（如 CLI 可用）：执行并贴出完整输出
   - openspec validate add-login-page --strict
   若 CLI 不可用，明确说明“CLI 不可用”，并给出等价人工严格校验的证据位置（行号/截图描述/文件引用）

输出格式要求：
- 先给出 DoD 总结：是否可归档（Yes/No）
- 再按“任务完成度/规范一致性/设计一致性/工程验证/严格校验”分段列出 PASS/FAIL、证据与待修复项清单（如有）
```

### 7) 归档与回写（archive）

#### 提示词（归档 / archive）

```text
你是严格遵循 OpenSpec 工作流的发布与归档执行者。请在确认 change 已满足 DoD 后，对当前仓库的 change：openspec/changes/add-login-page/ 执行归档（archive），并输出归档结果报告（含回写到稳态 specs 的位置）。

前置条件（必须先确认并在报告中引用证据）：
- DoD 已通过：任务完成、场景回放通过、工程验证（至少 npm run build）通过
- 若存在 openspec CLI，必须先严格校验通过：openspec validate add-login-page --strict

执行要求：
1) 如果环境存在 openspec CLI：
   - 执行并贴出完整输出：openspec validate add-login-page --strict
   - 执行并贴出完整输出：openspec archive add-login-page
2) 如果 openspec CLI 不可用：
   - 明确说明“CLI 不可用，无法执行自动归档”
   - 给出等价的归档准备清单与回写指引（包含：需要回写到 openspec/specs/ 的 capability 列表与目标路径）

输出格式要求：
- 先给出结论：是否已完成归档（Yes/No）
- 再给出明细：执行的命令与输出（如适用）、归档产物位置（如 changes/archive/）、稳态 specs 回写位置与文件列表
```

## 2. 手工流程（实践案例：登录页）

### Step 1：明确边界（作为 proposal 输入）

- 目标：响应式登录页；账号/密码输入；前端表单校验；错误文案提示；“记住我”；Mock 登录成功/失败流程
- 非目标：注册、找回密码、第三方 OAuth、多因素认证
- 对外可观测行为清单（用于 proposal 的 What Changes）：页面与交互状态、（如有）路由与跳转、错误提示策略、会话/记住我策略

### Step 2：创建 change（唯一变更单元）

- 目录：`openspec/changes/add-login-page/`
- 工件四件套（必须齐全）：`proposal.md` / `specs/` / `design.md` / `tasks.md`

### Step 3：编写 proposal.md（先评审做不做、做多大）

- Why：为什么需要登录页（业务/安全/体验动机，1–2 句）
- What Changes：逐条列出对外可观测行为（UI/路由/错误/会话/存储策略）；如有不兼容改动标注 **BREAKING**
- Impact：受影响 capability（建议至少 `auth-login`）；兼容性风险；迁移与回滚策略
- Out of Scope：锁定不做的项，避免范围膨胀

### Step 4：编写 specs delta（实现与验收依据）

- 建议路径：`openspec/changes/add-login-page/specs/auth-login/spec.md`
- 规范要求：
  - 每个 Requirement 至少一个 Scenario
  - Scenario 步骤使用 **GIVEN**/**WHEN**/**THEN**/**AND**
  - 使用强制性措辞（SHALL/MUST 或中文等价表达）
- 建议覆盖的 Scenario（最小集）：
  - 字段校验：账号/密码为空、格式不合法时的错误文案与触发时机（输入/失焦/提交）
  - 提交态：点击登录后 loading/禁用/防重复提交；回车提交行为
  - Mock 成功：进入“已登录态”（可定义为 UI 状态变化或成功提示）
  - Mock 失败：统一错误文案（避免暴露敏感信息）；错误清理与重试行为
  - 记住我：仅持久化账号与勾选状态；刷新后恢复；取消勾选时清理（不存密码）
  - 响应式：移动端与桌面端布局/间距/按钮区域可用

### Step 5：编写 design.md（关键决策可评审）

- 表单状态模型：values / errors / touched / submitting
- 校验策略：采用的触发方式与原因（例如提交时统一校验 + 失焦补充校验）
- 错误展示策略：字段级 vs 表单级；错误映射与优先级
- 记住我策略：localStorage 字段、读写时机、清理策略（不存密码）
- Mock 登录策略：白名单账号/密码；延迟模拟；错误类型与映射规则
- 可访问性与键盘交互：label、aria-invalid、focus、回车提交

### Step 6：编写 tasks.md（可执行、可验收、可追溯）

- 任务格式：分级编号（1.1、1.2…），每项包含动作 + 关联 specs/design 条目 + 可验证产物
- 推荐拆解（示例）：
  - 1.1 产出 `auth-login` specs delta（产物：`spec.md`）
  - 1.2 产出关键设计决策（产物：`design.md`）
  - 1.3 实现登录页 UI 与响应式布局（产物：组件 + 样式）
  - 1.4 实现校验与错误文案（产物：校验逻辑 + UI 状态）
  - 1.5 实现记住我持久化（产物：localStorage 读写 + 清理）
  - 1.6 实现 Mock 登录（产物：service/逻辑）+ 错误映射 + 提交态
  - 1.7 回归验证清单（产物：手工用例或最小自动化）

### Step 7：严格校验（DoR 门禁）

- 进入实现前必须严格校验通过：`openspec validate add-login-page --strict`
- 校验不通过时，先修复规范结构/格式与术语一致性，再进入编码

### Step 8：按 tasks 实现与验收（以 specs 场景回放为准）

- 实现时严格对照 specs 的 Scenario 回放验收
- 完成后再次严格校验并归档回写：
  - `openspec validate add-login-page --strict`
  - `openspec archive add-login-page`
