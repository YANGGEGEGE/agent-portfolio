---
title: "算法可视化面试工具"
subtitle: "用 Vue 3 + Vite 把常见算法题拆成分步动画，帮助面试复习时快速理解状态变化。"
status: "公开仓库"
role: "个人项目"
stack: ["Vue 3", "Vite", "JavaScript", "Visualization"]
highlight: "公开可展示，适合作为 GitHub 活跃度和前端交互能力证据。"
links:
  - label: "GitHub"
    href: "https://github.com/YANGGEGEGE/algo-viz"
order: 3
---

## 背景

算法题复习中，很多错误来自状态变化没有看清楚，例如双指针移动、滑动窗口扩张收缩、动态规划表转移。纯文字和代码讲解对部分题目不够直观。

## 方案

项目用 Vue 3 和 Vite 实现分步动画，把题目执行过程拆成可暂停、可前进、可回看的状态序列。相比静态题解，动画更适合解释“为什么这一步要这么做”。

## 工程要点

- 把算法执行过程抽象为状态流。
- UI 层只消费状态，不和算法逻辑强耦合。
- 适合后续扩展更多题型和面试讲解材料。

## 后续优化

补齐 README、在线演示、题目索引和更清晰的截图后，这个仓库可以作为 GitHub 首页 pinned 项目。
