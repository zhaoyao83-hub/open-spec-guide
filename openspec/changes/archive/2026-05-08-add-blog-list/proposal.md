# add-blog-list Proposal

## Why

当前工程需要一个博客列表页面来展示文章内容，提供用户浏览博客的入口，作为后续博客详情、创建、编辑等能力的基础页面。需要遵循 OpenSpec 规范驱动开发，确保页面行为可验收、可追溯。

## What Changes

- 新增一个博客列表页面，展示博客标题、摘要、发布日期、作者等基本信息
- 新增 Mock 数据渲染，模拟从后端获取博客列表的场景
- 新增列表加载态（loading）与空状态展示
- 新增响应式布局，支持移动端与桌面端浏览

## Impact

- 受影响 capability：`blog-list`（新增差分规范与实现映射）
- 兼容性风险：
  - 本变更新增页面与交互，不修改既有功能，因此不构成 BREAKING
  - Mock 数据仅用于前端演示，不对接真实 API
- 回滚策略：
  - 回滚代码与页面入口
  - 清理本变更引入的组件文件

## Out of Scope

- 博客详情页、创建页、编辑页
- 真实后端 API 对接与数据持久化
- 搜索、筛选、分页（作为独立 change 处理）
- 评论、点赞、分享等互动功能

## Acceptance

- `openspec/changes/add-blog-list/specs/blog-list/spec.md` 中定义的所有场景均可回放通过
- 页面在移动端与桌面端均可正常展示与交互
- 严格校验通过：`openspec validate add-blog-list --strict`
