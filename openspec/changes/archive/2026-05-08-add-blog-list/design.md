# Blog List Design

## 设计目标

提供一个响应式博客列表页面，支持展示博客文章的基本信息，具备加载态、空状态等交互反馈。

## 关键决策

### 1. 页面结构

- 页面标题：页面顶部展示 "博客列表" 标题
- 容器：使用最大宽度（约 1200px）居中容器
- 布局：CSS Grid 或 Flexbox 实现响应式网格

### 2. 博客卡片设计

每张博客卡片包含：
- 标题：突出显示，吸引用户点击
- 摘要：2-3 行文本，概述文章内容
- 日期：格式 YYYY-MM-DD
- 作者：文章作者姓名

卡片尺寸：
- 桌面端：最大宽度约 400px
- 移动端：占满容器宽度

### 3. 状态设计

#### 加载态
- 使用加载指示器（spinner 或 skeleton loading）
- 居中显示，不遮挡其他内容
- 加载期间不得显示空内容区域

#### 空状态
- 居中显示空状态图标或插画
- 文案："暂无博客文章" 或等效提示
- 保持页面结构完整，不显示错误信息

### 4. 响应式断点

- 移动端：< 768px，单列布局
- 桌面端：>= 768px，多列网格（2-3 列）

### 5. 交互设计

- 悬停效果：卡片阴影加深或轻微上移（transform: translateY(-4px)）
- 过渡动画：使用 transition 实现平滑效果

## 技术实现

### 组件结构
```
src/components/
└── BlogList.vue      # 博客列表组件
```

### 数据模型（Mock）
```typescript
interface Blog {
  id: string;
  title: string;
  summary: string;
  publishDate: string;  // YYYY-MM-DD
  author: string;
}
```

### localStorage 键约定
本变更不涉及持久化数据，无需 localStorage 键约定。

### Mock 数据
固定 Mock 数据集，用于前端演示：
```javascript
const mockBlogs = [
  {
    id: '1',
    title: 'Vue 3 入门指南',
    summary: '本文介绍 Vue 3 的核心概念和新特性，帮助开发者快速上手...',
    publishDate: '2026-05-01',
    author: '张三'
  },
  {
    id: '2',
    title: 'TypeScript 最佳实践',
    summary: '深入探讨 TypeScript 在大型项目中的应用，分享实际项目中的经验...',
    publishDate: '2026-04-28',
    author: '李四'
  },
  {
    id: '3',
    title: '前端性能优化技巧',
    summary: '从渲染性能、网络请求、缓存策略等多个角度讲解前端优化...',
    publishDate: '2026-04-20',
    author: '王五'
  }
];
```

## 权衡与备选方案

### 方案 A（采用）：纯 CSS 响应式网格
- 优点：无需引入 UI 库，轻量级
- 缺点：复杂的瀑布流布局需要额外实现

### 方案 B：引入 UI 库（如 Element Plus）
- 优点：现成的栅格系统和组件
- 缺点：增加项目依赖，不符合最小化依赖原则

## 可访问性

- 图片使用有意义的 alt 属性（如博客配图）
- 卡片可聚焦（使用 tabindex）
- 标题层级清晰（h1 > h2 > h3）
- 颜色对比度符合 WCAG 标准
