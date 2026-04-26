---
title: "WPS CoWork Agent 链路梳理"
subtitle: "围绕 CoWork/KSO-Agent 的前端真实工作，扩展到 Go Agent 后端、流式链路、MCP 工具和 RAG 服务的全链路理解。"
status: "公司项目经验抽象"
role: "前端主责 + 全链路梳理"
stack: ["Vue/React", "SSE", "DataStream", "Go", "Eino ADK", "MCP", "RAG"]
highlight: "从 AI 对话前端扩展到 Agent 主链路，形成可防守的全栈面试叙事。"
links: []
order: 2
---

## 背景

WPS CoWork 是面向企业协作的 AI Agent 产品，前端需要承接用户意图、文件和云文档上下文，并把模型输出以稳定、低延迟的形式展示出来。随着业务演进，单纯前端视角不足以解释完整系统，需要理解后端 Agent 编排、工具调用和上下文治理。

## 方案

我把真实前端工作作为基本盘，系统梳理 Go API、Eino ADK、MCP Server、OpenSandbox、Redis Stream 断线恢复、Python RAG 服务和 DataStream/SSE 返回链路之间的关系。

## 工程要点

- 用户输入、文件上下文、云文档上下文在前端侧被结构化提交。
- Go Agent 编排模型调用、工具选择、MCP 服务和沙箱执行。
- RAG 服务承担企业文档检索增强，减少模型凭空回答。
- DataStream/SSE 承担流式响应、错误恢复和前端渲染体验。

## 面试可讲点

重点不是把整个后端说成个人全包，而是从“我负责的前端入口”自然延伸到“我如何理解并参与关键链路”。这类叙事更真实，也更能体现 Agent 工程岗位需要的系统视角。
