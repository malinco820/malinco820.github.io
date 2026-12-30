---
title: 你好，世界 —— 博客开张了
date: 2026-12-30 11:30:00
tags:
  - 随笔
  - Hexo
categories:
  - 生活
description: 第一篇文章：记录这个小站的诞生，也记录此刻的心情。
cover: /images/covers/hello-world.svg
thumbnail: /images/covers/hello-world-thumb.svg
---

这里是菀墨 malinco 的小站，今天正式开张了。

<!-- more -->

## 为什么想写博客

一直觉得，学过的东西如果不写下来，过不了多久就会忘得一干二净。
搭一个属于自己的小站，把这些零散的想法收拢起来，既是整理，也是督促。

这里大概会写三类内容：

- **技术笔记**：遇到的问题、解决的办法，以及背后的原理；
- **学习记录**：读书、看课、做项目时的思考；
- **生活随笔**：一些和代码无关的日常。

## 这个站点是怎么搭起来的

技术栈很朴素：

| 组成 | 选型 |
| --- | --- |
| 博客框架 | Hexo |
| 主题 | Icarus |
| 托管 | GitHub Pages |
| 自动部署 | GitHub Actions |

写作流程也很简单：在 `source/_posts/` 下新建一个 Markdown 文件，提交并推送到 GitHub，剩下的构建和发布交给 Actions 完成。

```bash
# 新建一篇文章
npx hexo new "文章标题"

# 本地预览
npm run server

# 提交并推送后自动部署
git add . && git commit -m "post: 新文章" && git push
```

## 写在最后

> 慢慢来，比较快。

希望自己能坚持写下去。下一篇见。
