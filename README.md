# Astro Technical Blog

一个可用于任何主题的 Astro 静态博客模板。它使用固定浅色主题、紧凑的时间线式文章列表，以及适合长篇技术文章的排版。

## v8.4.0

本版本将模板调整为可直接继续开发和发布的技术博客基线：

- 固定使用浅色主题，移除深色模式、主题切换器和双主题代码高亮。
- 建立深靛蓝、琥珀与珊瑚的语义色体系，用于导航、标题、分类、标签和提示状态。
- 使用新的终端提示符 Logo，并同步更新 favicon、PWA 主题色和生成的 OG 图片风格。
- 优化文章正文、引用、表格、ASCII 图和代码块：统一浅灰背景、细边框，并支持横向滚动。
- 扩宽长文正文并保留桌面端目录；修复移动端代码、表格和页脚导致的横向溢出。
- 添加 Categories 首页与分类归档，文章可通过 `categories` frontmatter 自动归类。
- 文章列表采用更紧凑的年份分组，移除多余分隔线。
- 首页联系区保留 GitHub，并添加开发阶段占位邮箱 `research@example.com`；发布前请替换。
- 移除仅用于样式回归的 `API_ROUTE_TRACING_METHODOLOGY` 测试文章。
- 补充 `.gitignore`，忽略环境变量、浏览器自动化产物、覆盖率报告与常见私钥文件。

## 功能

- Astro 7 静态站点与 Tailwind CSS 4。
- Markdown / MDX 内容集合及 frontmatter 类型校验。
- 文章、笔记、标签和分类归档。
- Expressive Code 代码高亮与单一 GitHub Light 主题。
- Pagefind 生产环境全文搜索与标签过滤。
- RSS、sitemap、robots.txt、Web App Manifest 和自动 OG 图片。
- 响应式布局与无障碍导航。

## 当前效果

首页展示联系入口、置顶文章与按时间排序的文章列表：

![首页效果](public/images/security-blog-home.png)

文章归档以紧凑年份分组呈现，并提供标签筛选入口：

![文章列表效果](public/images/security-blog-posts.png)

长文页面包含分类、标签、目录和分层标题：

![文章页效果](public/images/security-blog-article.png)

## 快速开始

```bash
npm install
npm run dev
```

默认开发地址为 `http://localhost:4321/`。开发服务器不会加载 Pagefind 搜索 UI；请使用生产预览验证搜索：

```bash
npm run build
npm run preview
```

构建输出位于 `dist/`；构建后会自动生成 Pagefind 搜索索引。

## 发布前配置

在 `src/site.config.ts` 替换下列站点信息：

- `url`：公开站点 URL。
- `title`、`author` 与 `description`：页面标题、署名和默认 SEO 描述。
- `lang` 与 `ogLocale`：站点语言。

同时检查：

- `src/components/SocialList.astro`：替换 GitHub 地址与占位邮箱。
- `public/icon.svg`：如需自定义品牌图标，替换后执行一次构建以重新生成 PWA 图标。
- `public/social-card.png`：替换默认社交分享图。
- `astro.config.ts`：按部署域名、站点图标和静态输出需求调整。

## 内容写作

文章放在 `content/posts/`，笔记放在 `content/notes/`，标签页放在 `content/tags/`。文件名即为 URL slug。

文章最小 frontmatter：

```yaml
---
title: "文章标题"
description: "用于搜索与社交分享的文章摘要。"
publishDate: 2026-07-31
tags: ["web development"]
categories: ["engineering"]
---
```

`tags` 与 `categories` 会自动去重并转换为小写。分类不需要单独创建文件：添加分类后，`/categories/` 和对应的 `/categories/<category>/` 归档会在构建时生成。完整的写作、搜索与发布流程见 [技术博客维护指南](content/posts/astro-security-blog-publishing-guide.md)。

## 常用命令

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 启动本地开发服务器 |
| `npm run check` | 执行 Astro 与 Biome 检查 |
| `npm run build` | 生成静态站点与 Pagefind 索引 |
| `npm run preview` | 预览 `dist/` 产物 |
| `npm run format` | 格式化项目文件 |

## 部署

推送 `main` 后，`.github/workflows/deploy-pages.yml` 会构建完整 `dist/`（包括 `dist/pagefind/`）并发布到 GitHub Pages。

仓库 `R007demo/Astro-Cactus` 的默认站点地址为 <https://r007demo.github.io/Astro-Cactus/>。首次发布时，在 GitHub 仓库 Settings → Pages 中将 Source 设为 **GitHub Actions**。

本站始终使用根路由，例如 `/posts/`、`/notes/` 和 `/categories/`；工作流不会为仓库名添加任何路径前缀。若部署到 GitHub Pages，请使用用户根站点仓库或配置自定义域名，并将 `src/site.config.ts` 的 `url` 改为实际站点地址。


## 许可

MIT
