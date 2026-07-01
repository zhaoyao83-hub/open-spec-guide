# add-login-page Proposal

## Why

当前工程缺少一个标准化的登录入口与示例闭环，导致账号密码输入、表单校验、错误提示与“记住我”等基础能力无法复用与验收。需要提供一个响应式登录页实践案例，作为后续鉴权能力的规范驱动落地样板。

## What Changes

- 新增一个响应式登录页面，提供账号/密码输入与“记住我”选项
- 新增前端表单校验规则与明确的错误文案展示
- 新增模拟登录（mock）校验流程，覆盖成功与失败两条路径
- 新增“记住我”本地持久化行为（仅保存账号与勾选状态，不保存密码）

## Impact

- 受影响 capability：`auth-login`（新增差分规范与实现映射）
- 兼容性风险：
  - 本变更新增页面与交互，不修改既有对外承诺，因此不构成 BREAKING
  - “记住我”引入本地存储，必须避免存储密码与敏感信息，并提供清理策略
- 回滚策略：
  - 回滚代码与页面入口
  - 清理本变更使用的 localStorage 键（见 design 中约定的键名）

## Out of Scope

- 注册、找回密码、第三方 OAuth、多因素认证
- 真实后端登录 API 对接与 Token/Session 的真实持久化
- 路由守卫与受保护页面的跳转链路（如需，作为独立 change 处理）

## Acceptance

- `openspec/changes/add-login-page/specs/auth-login/spec.md` 中定义的所有场景均可回放通过
- “记住我”仅持久化账号与勾选状态，不得保存密码
- 严格校验通过：`openspec validate add-login-page --strict`
