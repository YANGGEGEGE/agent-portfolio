# Cloudflare Pages 免费部署流程

## 目标

用全免费方式上线个人博客和作品集：

- GitHub 存代码
- Cloudflare Pages 自动部署
- 免费域名使用 `*.pages.dev`
- 每次 push 到 `main` 自动更新

## 第一次部署

1. 打开 Cloudflare Dashboard。
2. 进入 Workers & Pages。
3. 选择 Create application。
4. 选择 Pages。
5. 选择 Connect to Git。
6. 授权 GitHub，并选择 `agent-portfolio` 仓库。
7. 构建配置：
   - Framework preset: Astro
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Production branch: `main`
8. 点击 Save and Deploy。

## 后续更新

```bash
git add .
git commit -m "update site"
git push
```

Cloudflare Pages 会自动构建并更新线上站点。

## 免费域名

不买域名也能上线，地址形态类似：

```text
https://agent-portfolio.pages.dev
```

如果后续希望更专业，再考虑购买自定义域名。第一阶段不需要。

## 注意事项

- 不要上传 `.env`、密钥、账号配置和公司内部材料。
- 私有项目只写抽象案例，不把源码公开。
- Cloudflare Pages 的 GitHub 授权需要用户本人在浏览器里确认。
