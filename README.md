# 菀墨 malinco 的博客

个人博客源码，基于 **Hexo 8** + **Redefine 主题**，通过 **GitHub Actions** 自动构建并发布到 **GitHub Pages**。

- 博客地址：<https://malinco820.github.io>
- 仓库地址：<https://github.com/malinco820/malinco820.github.io>

## 技术栈

| 组成 | 选型 | 说明 |
| --- | --- | --- |
| 博客框架 | [Hexo 8](https://hexo.io/zh-cn/) | 静态站点生成器 |
| 主题 | [Redefine 2.9](https://redefine.ohevan.com) | 通过 npm 安装，不放入 `themes/` 目录 |
| 站内搜索 | hexo-generator-searchdb | 供 Redefine 导航栏搜索使用 |
| 部署 | GitHub Actions + GitHub Pages | 推送到 `main` 自动构建发布 |
| 运行时 | Node.js 22（本地 v22.23.4） | 见 `package.json` |

## 目录结构

```text
.
├── .github/workflows/pages.yml   # 自动构建 + 部署到 GitHub Pages
├── scaffolds/                    # 新建文章 / 页面的模板
├── source/
│   ├── _posts/                   # 文章（Markdown）
│   ├── about/                    # 关于页
│   ├── categories/               # 分类页
│   ├── tags/                     # 标签页
│   └── images/                   # 站点图片（头像、favicon 等）
├── _config.yml                   # Hexo 站点主配置
├── _config.redefine.yml          # Redefine 主题个性化配置（只写需要覆盖的项）
├── package.json                  # 依赖与脚本
├── package-lock.json             # 依赖锁文件（勿删除，CI 用 npm ci）
└── README.md
```

> 主题的完整默认配置在 `node_modules/hexo-theme-redefine/_config.yml`，本项目的覆盖项全部写在根目录 `_config.redefine.yml`，Hexo 会自动深度合并。

## 本地开发

首次使用先安装依赖（需要 Node.js 20+）：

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
description: 一句话摘要，会显示在首页列表与 SEO 描述中
---
```

正文直接使用 Markdown。文章内引用图片时，把图片放到 `source/images/` 下，然后写 `![描述](/images/图片名.png)`。

新建独立页面（例如友链）：

```bash
npx hexo new page friends
```

## 修改站点与主题

- 站点标题、副标题、作者、网址、菜单文案等：改 `_config.yml`
- 主题色、首页横幅、导航栏、侧栏、文章样式、页脚等：改 `_config.redefine.yml`
- 评论系统默认关闭。想启用时推荐 Giscus（基于 GitHub Discussions）：在仓库开启 Discussions 后，用 <https://giscus.app> 生成配置，填入 `_config.redefine.yml` 的 `comment` 段并把 `enable` 改为 `true`

## 部署

### 自动部署（当前方案）

1. 本地提交并推送到 `main` 分支
2. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**（首次需要手动选一次）
3. 之后每次 `git push` 到 `main`，Actions 会自动执行 `npm ci` → `hexo generate` → 部署，约 1~2 分钟生效

工作流文件：`.github/workflows/pages.yml`。可在仓库 **Actions** 页查看每次构建日志。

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

项目默认使用 npm 镜像源即可，例如：

```bash
npm install --registry=https://registry.npmmirror.com
```

`package-lock.json` 中的依赖地址为官方源，npm 会自动按本机 registry 配置替换主机名，不影响安装。

### 3. 改了主题配置不生效？

先执行 `npm run clean` 再 `npm run build`；本地预览记得重启 `npm run server`。
