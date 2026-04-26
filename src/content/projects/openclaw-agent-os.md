---
title: "OpenClaw 多 Agent 提效系统"
subtitle: "面向个人与团队效率的多 Agent 控制层，串联飞书、WPS 365、Codex CLI、Claude Code 和本地工作区。"
status: "真实建设中"
role: "个人架构与落地"
stack: ["Agent Runtime", "MCP", "Codex CLI", "Claude Code", "Feishu", "WPS 365"]
highlight: "把聊天入口、工具调用、定时任务和本地代码执行收敛到统一控制面。"
links: []
order: 1
---

## 背景

日常研发和学习中有大量重复动作：从手机发起任务、让本机 Agent 执行、检查结果、沉淀到知识库、再触发下一轮自动化。单点工具能解决局部问题，但真正影响效率的是多个 AI 工具、消息通道和本地工作区之间缺少统一编排。

## 方案

我把 OpenClaw 作为个人 Agent 控制层，接入飞书和 WPS 365 通道，并通过 MCP Bridge 暴露 agent、message、cron、channels、sessions、models 等能力。Codex CLI 与 Claude Code 作为执行后端，负责代码修改、审查和长任务推进。

## 工程要点

- 按通道拆分 Feishu 与 WPS 365，避免不同账号上下文互相污染。
- 将长期规则、工具环境、踩坑笔记沉淀到工作区记忆，而不是只留在聊天记录。
- 用定时任务驱动内容生产、工作流巡检和后续可审计的自动化。
- 对外部工具引入设置评估协议，避免高权限工具直接进入默认工作流。

## 面试可讲点

这个项目不是单个 AI Demo，而是围绕“企业级 Agent 如何变成可控生产力”做的缩小版实验：身份、通道、工具权限、记忆、执行后端、任务状态和复盘机制都需要工程化治理。
