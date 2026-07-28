# Project Phoenix

Project Phoenix 是一个长期学习与作品集仓库，记录我从 Java / Vue 工程师转向
AI Application Engineer 的 16 周实践过程。

这里不追求“收藏最多资料”，而是持续完成四件事：做出可运行功能、理解背后原理、
写下测试与说明、用 Git 留下真实的迭代记录。

## 为什么采用这个目录

| 目录 | 职责 | 可以类比为 |
|---|---|---|
| `notes/` | 记录概念、踩坑和技术取舍，回答“我理解了什么” | 项目文档和个人知识库 |
| `labs/` | 按主题保存小而独立的实验，回答“这个技术单独怎样工作” | Java 中的 sample / playground 模块 |
| `projects/` | 保存完整、可演示、可持续迭代的作品，回答“我能交付什么” | 正式业务项目 |
| `interview/` | 把做过的项目沉淀成能说清楚的面试答案 | 面试复盘与系统设计题库 |
| `weekly-reviews/` | 每周检查成果、困难和下一步，形成反馈闭环 | Sprint Review / Retrospective |

其中最重要的边界是：

- `labs/` 可以小、可以失败、可以用假数据，目标是验证一个概念。
- `projects/` 必须重视结构、配置、异常、测试、文档与可复现性，目标是形成作品。
- `notes/` 不复制大段教程，只记录自己的理解、证据和仍未解决的问题。

这样划分能避免把零散练习和正式项目混在一起，也能让招聘者快速看到真正的作品。

## 仓库结构

```text
project-phoenix/
├── README.md
├── notes/
├── labs/
│   ├── python/
│   ├── fastapi/
│   ├── llm/
│   ├── rag/
│   ├── agent/
│   └── mcp/
├── projects/
│   ├── ai-chat/
│   ├── enterprise-rag/
│   ├── business-agent/
│   └── capstone/
├── interview/
└── weekly-reviews/
```

详细计划见 [AI Application Engineer 16 周学习路线](notes/AI-Application-Engineer-16周学习路线.md)。

## 16 周作品主线

1. Week 1–4：AI Chat，掌握 Python、FastAPI、模型 API 与后端工程化。
2. Week 5–8：企业知识库 RAG，掌握索引、检索、引用、权限与评测。
3. Week 9–12：业务 Agent + MCP，掌握工具调用、可控工作流和人工确认。
4. Week 13–16：综合项目、源码阅读、原理补全与求职准备。

## 每个任务的完成标准

- 能从 README 从零启动。
- 正常路径和关键异常路径都有验证。
- 密钥只从环境变量读取，绝不提交到 Git。
- 有最小但有意义的自动化测试。
- 能用自己的话解释为什么这样设计。
- 用一个聚焦、可读的 Git commit 保存成果。

## 当前进度

- [x] Week 0：初始化学习仓库和目录职责
- [ ] Week 1 / Day 1：创建 FastAPI AI Chat 最小后端

下一步将在 `projects/ai-chat/backend/` 创建第一个可运行的 Python 服务。
