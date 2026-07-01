# add-login-page Design

## Goals

- 提供一个可复用的登录页实践案例：账号/密码输入、前端校验、错误提示、记住我、Mock 登录成功/失败
- 与 `auth-login` specs delta 一一对应，实现可按场景回放验收
- 在不引入后端与复杂依赖的前提下，给出清晰的状态模型与交互策略

## Non-Goals

- 不实现真实鉴权（Token/Session）与服务端对接
- 不实现注册/找回密码/OAuth/MFA
- 不引入路由守卫与跨页面跳转规则

## Key Decisions

- 页面形态：以单一 Vue SFC 实现登录页（作为页面或可复用组件），由宿主决定入口渲染方式
- 校验触发：
  - 提交时必须进行全量校验，校验不通过必须阻止提交
  - 字段失焦后可做增量校验以提升反馈速度（以 touched 为准）
- 错误模型：
  - 字段级错误：按字段 key 管理（account/password）
  - 表单级错误：用于 mock 登录失败的统一错误提示
  - 失败后清空 password 输入以降低肩窥与复用风险
- “记住我”策略：
  - localStorage 仅保存 `rememberMe` 与 `account`
  - password 不得写入任何持久化存储
  - 推荐键名：
    - `authLogin.rememberMe`：`"true" | "false"`
    - `authLogin.account`：账号字符串
- Mock 登录策略：
  - 使用纯前端函数模拟校验，返回成功/失败
  - 固定延迟模拟网络：400–800ms 的随机延迟
  - 固定一组允许的账号密码（可在实现中集中声明），失败统一映射为“账号或密码错误，请重试”
- 可访问性与键盘交互：
  - 输入框必须有可读 label
  - 校验失败字段设置 `aria-invalid="true"` 并展示可读错误文案
  - Enter 键触发表单提交与点击登录按钮一致
- 响应式策略：
  - 容器最大宽度（例如 420–480px）并居中
  - 小屏下按钮占满宽度，输入区垂直排列，留足点击热区

## Data Flow / Interaction Notes

- 初始化：
  - 读取 `authLogin.rememberMe`；若为 true，则读取 `authLogin.account` 回填账号，并保持勾选
  - 若为 false 或不存在，清空账号并取消勾选
- 输入与校验：
  - 用户输入更新字段值
  - 字段失焦后若 touched=true 才即时显示该字段错误
  - 点击登录时执行全量校验；任何字段错误都必须阻止提交
- 提交：
  - 提交开始：submitting=true，禁用输入与按钮
  - 调用 mockLogin：
    - 成功：进入已登录态（例如显示成功提示/欢迎语并隐藏表单）
    - 失败：显示表单级错误；submitting=false；清空 password
- “记住我”：
  - 勾选：写入 rememberMe=true，并写入 account
  - 取消勾选：写入 rememberMe=false，并删除 account

## Alternatives Considered

- 引入表单库与校验库：降低手写成本但增加依赖与学习曲线，不符合本次“轻依赖示例”的目标
- 直接持久化整表单：实现简单但会误存 password，不符合安全约束
