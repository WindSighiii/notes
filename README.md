# WindSigh 的笔记

这是一个基于 GitHub Pages 和 Jekyll 的 Markdown 笔记博客。

## 写新文章

在 \`_posts/\` 下创建文件：

~~~text
_posts/YYYY-MM-DD-title.md
~~~

文件开头：

~~~yaml
---
layout: post
title: "文章标题"
date: 2026-12-09 18:00:00 +0800
categories: [分类]
tags: [标签1, 标签2]
---
~~~

提交到 \`main\` 分支后，GitHub Actions 会自动构建并发布。
