---
title: "全免费个人博客与作品集方案"
description: "为什么我选择 Astro + GitHub + Cloudflare Pages，而不是一开始就上复杂 CMS 或自定义域名。"
pubDate: 2026-04-26
tags: ["Astro", "Cloudflare Pages", "GitHub", "Portfolio"]
draft: false
---

## 结论

当前最适合个人技术博客和作品集的免费方案是 Astro + GitHub + Cloudflare Pages。GitHub 存代码，Cloudflare Pages 托管静态站，推送代码后自动构建和部署。

## 为什么不是先买域名

自定义域名能提升专业度，但不是上线必要条件。全免费方案可以直接使用 `*.pages.dev` 二级域名。对面试展示来说，第一阶段更重要的是内容质量、项目清晰度和持续更新。

## 为什么选择 Astro

Astro 对内容站很友好，Markdown/MDX 写作体验自然，静态输出快，维护成本低。个人站不需要一开始就引入数据库、登录、后台 CMS 或复杂服务端逻辑。

## 后续计划

先把项目、文章和 GitHub 展示闭环跑通，再逐步补在线演示、RSS、站内搜索、OpenGraph 图片和简历下载。
