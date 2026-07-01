<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Blog {
  id: string
  title: string
  summary: string
  publishDate: string
  author: string
}

const blogs = ref<Blog[]>([])
const loading = ref(true)

const mockBlogs: Blog[] = [
  {
    id: '1',
    title: 'Vue 3 入门指南',
    summary: '本文介绍 Vue 3 的核心概念和新特性，帮助开发者快速上手新一代渐进式框架，掌握 Composition API 和响应式系统的底层原理。',
    publishDate: '2026-05-01',
    author: '张三'
  },
  {
    id: '2',
    title: 'TypeScript 最佳实践',
    summary: '深入探讨 TypeScript 在大型项目中的应用，分享实际项目中的经验，包括类型设计、泛型使用、装饰器模式等高级技巧。',
    publishDate: '2026-04-28',
    author: '李四'
  },
  {
    id: '3',
    title: '前端性能优化技巧',
    summary: '从渲染性能、网络请求、缓存策略等多个角度讲解前端优化，总结实际项目中验证过的优化方案和效果评估方法。',
    publishDate: '2026-04-20',
    author: '王五'
  }
]

onMounted(() => {
  setTimeout(() => {
    blogs.value = [...mockBlogs].sort(
      (a, b) => new Date(b.publishDate).getTime() - new Date(a.publishDate).getTime()
    )
    loading.value = false
  }, 800)
})
</script>

<template>
  <div class="blog-list-container">
    <h1 class="page-title">博客列表</h1>

    <div v-if="loading" class="loading-state">
      <div class="spinner"></div>
      <span>加载中...</span>
    </div>

    <div v-else-if="blogs.length === 0" class="empty-state">
      <div class="empty-icon">📭</div>
      <p>暂无博客文章</p>
    </div>

    <div v-else class="blog-grid">
      <article v-for="blog in blogs" :key="blog.id" class="blog-card">
        <h2 class="blog-title">{{ blog.title }}</h2>
        <p class="blog-summary">{{ blog.summary }}</p>
        <div class="blog-meta">
          <span class="blog-date">{{ blog.publishDate }}</span>
          <span class="blog-author">{{ blog.author }}</span>
        </div>
      </article>
    </div>
  </div>
</template>

<style scoped>
.blog-list-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 24px 16px;
}

.page-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 32px;
  color: #1a1a1a;
}

.loading-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 64px 0;
  color: #666;
  gap: 16px;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #e5e5e5;
  border-top-color: #42b983;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 64px 0;
  color: #999;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 16px;
}

.blog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}

.blog-card {
  background: #fff;
  border: 1px solid #e5e5e5;
  border-radius: 12px;
  padding: 24px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  cursor: pointer;
}

.blog-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.blog-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 12px;
  line-height: 1.4;
}

.blog-summary {
  font-size: 0.95rem;
  color: #666;
  line-height: 1.6;
  margin-bottom: 16px;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.blog-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.875rem;
  color: #999;
}

@media (max-width: 767px) {
  .blog-list-container {
    padding: 16px 12px;
  }

  .page-title {
    font-size: 1.5rem;
    margin-bottom: 24px;
  }

  .blog-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }

  .blog-card {
    padding: 20px;
  }

  .blog-title {
    font-size: 1.125rem;
  }

  .blog-summary {
    font-size: 0.9rem;
    -webkit-line-clamp: 2;
  }
}
</style>
