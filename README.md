# 菀墨 malinco 的博客

个人博客源码，基于 **Hexo 8** + **Icarus 主题**，通过 **GitHub Actions** 自动构建并发布到 **GitHub Pages**。

- 博客地址：<https://malinco820.github.io>
- 仓库地址：<https://github.com/malinco820/malinco820.github.io>
- Icarus 主题文档：<https://ppoffice.github.io/hexo-theme-icarus/>

## 技术栈

| 组成 | 选型 | 说明 |
| --- | --- | --- |
| 博客框架 | [Hexo 8](https://hexo.io/zh-cn/) | 静态站点生成器 |
| 主题 | [Icarus 7.0](https://ppoffice.github.io/hexo-theme-icarus/) | 通过 npm 安装，不放入 `themes/` 目录 |
| 渲染器 | hexo-renderer-inferno / marked / stylus | 依次用于主题 JSX、Markdown、样式编译 |
| 站内搜索 | Icarus 内置 Insight | 无需额外插件，构建时生成 `content.json` |
| 部署 | GitHub Actions + GitHub Pages | 推送到 `main` 自动构建发布 |
| 运行时 | Node.js 20+（本地 v22.23.4） | 见 `package.json` |

## 目录结构

```text
.
├── .github/workflows/pages.yml   # 自动构建 + 部署到 GitHub Pages
├── scaffolds/                    # 新建文章 / 页面的模板
├── source/
│   ├── _posts/                   # 文章（Markdown）
│   ├── about/                    # 关于页
│   ├── 404.md                    # 404 页面（生成 public/404.html）
│   └── images/                   # 站点图片
│       ├── avatar.svg            # 头像（个人资料卡）
│       ├── favicon.svg           # 站点图标
│       ├── logo.svg / logo-dark.svg   # 导航栏字标（浅色 / 深色）
│       └── covers/               # 文章封面（7:3）与缩略图（1:1）
├── _config.yml                   # Hexo 站点主配置
├── _config.icarus.yml            # Icarus 主题配置（外观、导航、侧栏组件、页脚等）
├── _config.post.yml              # Icarus 文章页配置（对所有文章生效，如 toc）
├── package.json                  # 依赖与脚本
├── package-lock.json             # 依赖锁文件（勿删除，CI 用 npm ci）
└── README.md
```

> Icarus 的主题配置写在站点根目录的 `_config.icarus.yml`，无需改动 `node_modules` 里的主题文件。
> 归档、分类、标签的聚合页（`/archives/`、`/categories/`、`/tags/`）由主题自动生成，不需要手动建页面。

## 本地开发

首次使用先安装依赖：

```bash
npm install
```

启动本地预览（默认 <http://localhost:4000>，改动后自动刷新）：

```bash
npm run server
```

生成静态文件到 `public/`：

```bash
npm run build
```

## 写文章

新建文章：

```bash
npx hexo new "文章标题"
```

会在 `source/_posts/` 下生成 `文章标题.md`，编辑头部信息即可：

```yaml
---
title: 文章标题
date: 2026-12-30 11:30:00
tags:
  - 标签一
  - 标签二
categories:
  - 分类名
description: 一句话摘要，会用于 SEO 描述
cover: /images/covers/forest.svg         # 可选：首页文章卡片封面（7:3 横幅）
thumbnail: /images/covers/forest-thumb.svg  # 可选：右栏「最新文章」方形缩略图
---
```

正文直接使用 Markdown。几个小约定：

- 首页默认展示全文，在正文想截断的位置加一行 `<!-- more -->`，首页就只显示前半部分与「阅读更多」；
- 首页文章卡片的大图由 front-matter 的 `cover` 指定，右栏「最新文章」的小图由 `thumbnail` 指定，两者都可省略（省略则不显示图片）；图片统一放 `source/images/covers/`；
- 站点自带三套配色封面（每套含 7:3 封面与 1:1 缩略图）：紫夜群山 `hello-world.svg` / `hello-world-thumb.svg`、落日峡谷 `sunset.svg` / `sunset-thumb.svg`、极光森林 `forest.svg` / `forest-thumb.svg`，可直接复用或替换成自己的图片（PNG/JPG 放进同一目录并在 front-matter 写路径即可）；
- 文章内引用图片时，把图片放到 `source/images/` 下，然后写 `![描述](/images/图片名.png)`；
- 单篇文章的 front-matter 可覆盖 `_config.post.yml` 的文章页设置，例如 `toc: false`、`comments: false`。

## 修改站点与主题

- 站点标题、副标题、作者、网址等：改 `_config.yml`
- 配色模式（light / dark / auto）、logo、导航栏菜单与图标、页脚、文章页样式（代码高亮、阅读时间、版权协议、过期提示）、插件开关、CDN 源：改 `_config.icarus.yml`
- 侧栏布局（`widgets`，参考 Icarus 官方演示站）：
  - 左栏：个人资料卡 `profile`（头像、简介、文章/分类/标签计数、关注按钮、社交图标）→ 链接 `links` → 分类 `categories`
  - 右栏：目录 `toc`（仅文章页出现）→ 最新文章 `recent_posts` → 归档 `archives` → 标签 `tags` → GitHub 贡献日历 `github_calendar`
- GitHub 贡献日历小组件在浏览器端请求 `github-contributions-api.jogruber.de` 拉取 `malinco820` 的贡献数据；若网络不可达会显示失败提示与跳转链接，不影响页面其余部分
- 文章页通用设置（目录等）：改 `_config.post.yml`
- 配置项含义与可选取值：参考 Icarus 官方文档 <https://ppoffice.github.io/hexo-theme-icarus/>，字段定义见 `node_modules/hexo-theme-icarus/include/schema/`
- 评论默认关闭。想启用时推荐 Giscus（基于 GitHub Discussions）：开启仓库 Discussions 后到 <https://giscus.app> 获取 `repoId` 与 `categoryId`，填入 `_config.icarus.yml` 中被注释的 `comment` 段即可

## 部署

### 自动部署（当前方案）

1. 本地提交并推送到 `main` 分支
2. 仓库 **Settings → Pages → Build and deployment → Source** 已设置为 **GitHub Actions**
3. 每次 `git push` 到 `main`，Actions 自动执行 `npm ci` → `hexo generate` → 部署，约 1~2 分钟生效

工作流文件：`.github/workflows/pages.yml`，构建日志见仓库 **Actions** 页。

### 手动触发

仓库 **Actions → Deploy Hexo blog to GitHub Pages → Run workflow** 可手动重新部署。

### 回滚

在 **Actions** 中找到上一次成功的部署记录，重新运行（Re-run all jobs）即可回退到当时的版本；或对本仓库执行 `git revert` 后推送。

## 常见问题

### 1. 为什么 `git init` 后 README 显示乱码？

仓库里的 `README.md` 本身是纯 UTF-8（无 BOM、LF 换行），内容并没有损坏。乱码通常来自显示端编码不一致：

- Windows 终端默认代码页是 GBK（936），而 Git 输出是 UTF-8。临时解决：在终端执行 `chcp 65001`；
- 中文文件名被显示成 `\346\226\207\344\273\266.md` 这样的八进制转义：执行 `git config --global core.quotepath false`；
- 用 PowerShell 的 `>` / `Out-File` 写文件默认是 UTF-16 LE，容易被其他工具读成乱码。建议用 VS Code / Typora 等编辑器保存为 UTF-8，或用 `Set-Content -Encoding utf8`；
- 写中文提交信息出现乱码时，可设置 `git config --global i18n.commitEncoding utf-8` 与 `git config --global i18n.logOutputEncoding utf-8`；
- 如果本机装有文档透明加密软件（如亿赛通 DLP），被加密的文档在未授权程序中打开会显示为带 `Esafenet` 头的乱码，这属于加密外壳而非文件内容损坏，提交到 Git 的仍是明文。

### 2. 依赖安装慢？

可使用国内镜像源安装：

```bash
npm install --registry=https://registry.npmmirror.com
```

`package-lock.json` 中的依赖地址为官方源，npm 会自动按本机 registry 配置替换主机名，不影响安装。

### 3. 改了主题配置不生效？

先执行 `npm run clean` 再 `npm run build`；本地预览记得重启 `npm run server`。

### 4. 页面里的图标没显示？

Icarus 使用 Font Awesome 图标类名（如 `fab fa-github`、`fas fa-envelope`），确认写的是 `fa-` 前缀的类名即可；如果 CDN 访问不稳定，可在 `_config.icarus.yml` 的 `providers` 中切换 `cdn` / `iconcdn` 来源。
