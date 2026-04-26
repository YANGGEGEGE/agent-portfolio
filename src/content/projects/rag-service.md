---
title: "企业文档智能问答 RAG 服务"
subtitle: "用 Python/FastAPI/LangChain 补齐 AI 后端能力，聚焦企业文档检索、上下文组装和回答质量控制。"
status: "学习与面试项目"
role: "个人实现与方案设计"
stack: ["Python", "FastAPI", "LangChain", "RAG", "Vector Search", "API Design"]
highlight: "补齐 Agent 工程中的知识检索层，让前端、Agent 编排和 RAG 服务形成闭环。"
links: []
order: 4
---

## 背景

Agent 如果只能依赖模型参数知识，很难回答企业内部文档、项目规范和历史决策。RAG 服务是企业级 AI 应用的重要基础层，也是从前端转向 AI 工程必须补齐的能力。

## 方案

用 FastAPI 提供检索问答接口，围绕文档切分、向量检索、重排、上下文拼装、引用返回和失败兜底建立最小可讲清的 RAG 链路。

## 工程要点

- 文档切分需要兼顾语义完整性和召回粒度。
- 检索结果要带出处，方便用户判断答案可信度。
- Agent 调用 RAG 服务时，应明确工具边界和超时策略。
- 对企业场景，权限和数据隔离比 Demo 效果更重要。

## 面试可讲点

这个项目可以承接“为什么需要 RAG”“怎么降低幻觉”“怎么和 Agent 工具调用结合”“如何处理企业文档权限”几类高频追问。
