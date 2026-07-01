# OpenSpec Quick Start（Vue3 前端）

本文件用于新成员快速上手：用最少信息完成一次变更闭环。所有对外可观测行为变更必须规范先行，禁止直接编码。

更多约束与写作规则以 `openspec/config.yaml` 与 `openspec/AGENTS.md` 为准；接口契约基线见 `openspec/specs/api-contract/spec.md`。

## 开始前（30 秒）

- 变更命名：`<verb>-<scope>` 的 kebab-case，例如 `add-login-page`
- 规范落点：
  - 稳态事实：`openspec/specs/`
  - 计划变更：`openspec/changes/<change>/`（proposal/specs delta/design/tasks）

## 工作流（5 步）

1. 定边界：写清目标、非目标、对外可观测行为清单（路由/API/错误/权限/会话等）
2. 建 change：创建 `openspec/changes/<change>/`，补齐 proposal 初稿（Why/What/Impact/Out of Scope）
3. 写 specs delta：在 `openspec/changes/<change>/specs/` 下补齐 Requirements + Scenarios（GIVEN/WHEN/THEN/AND）
4. 写 design/tasks：只写关键决策与权衡；把实现拆成可验收任务（每项有产物）
5. 校验→实现→归档：严格校验通过后再实现；完成后归档并回写稳态 specs

## 门禁（合并前最小要求）

- 对外可观测行为变更：PR 必须包含 `openspec/changes/<change>/` 下的 proposal/specs delta/design/tasks
- 校验：必须提供严格校验通过的证据（本地输出或 CI 记录）
- BREAKING：在 proposal 标注 **BREAKING**，并给出迁移与回滚策略

## 校验与归档

CLI 可用时：

```bash
openspec validate --specs --strict
openspec validate <change-name> --strict
openspec archive <change-name>
```

CLI 不可用时：使用 Trae 中的 OpenSpec 工作流能力完成创建、校验、归档，并确保团队至少存在一种可复现的严格校验路径。

## 附录：变更目录示例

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

## 附录：Scenario 示例

```markdown
#### Scenario: 登录成功流程

- **GIVEN** 用户未登录
- **WHEN** 输入合法账号密码并提交
- **THEN** 系统标记为已登录状态
- **AND** 携带 redirect 参数时自动回跳
```

## 附录：proposal 最小模板

- Why
- What Changes（如有破坏性变更标注 **BREAKING**）
- Impact（受影响 capability、兼容性、迁移/回滚）
- Out of Scope（可选）

## 更多信息

- 完整版约定与最佳实践：`openspec/project-final.md`
- 写作与校验规则：`openspec/config.yaml`
- Agent 工作流总则：`openspec/AGENTS.md`
