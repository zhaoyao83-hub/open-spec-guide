# OpenSpec 实践项目

基于 OpenSpec 规范驱动工作流的 Vue3 前端开发实践，包含规范文档仓库和示例代码仓库。

## 项目结构

```
trae_projects/
├── openspec/                # 规范文档仓库 — OpenSpec 工作流规范、模板、指南
│   ├── AGENTS.md            # Agent 工作流总则
│   ├── config.yaml          # 规范写作与校验规则
│   ├── step-by-step.md      # 分步实践指南（含 AI prompt 模板）
│   ├── project-quick-start.md  # 快速入门
│   └── project-final.md     # 完整实践参考
│
└── vue3-vite-openspec/      # 前端示例代码 — Vue3 + Vite + TypeScript
                              # 按 openspec 规范开发的登录页示例
```

## 快速开始

1. 阅读规范：[`openspec/step-by-step.md`](openspec/step-by-step.md) 或 [`openspec/project-quick-start.md`](openspec/project-quick-start.md)
2. 参考示例代码：[`vue3-vite-openspec/`](vue3-vite-openspec/)
3. 在团队项目中按规范跑一次完整闭环

## 核心理念

**契约先行、规范驱动** — 所有对外可观测行为变更必须先创建 change 工件，禁止直接编写业务代码。

## License

MIT
