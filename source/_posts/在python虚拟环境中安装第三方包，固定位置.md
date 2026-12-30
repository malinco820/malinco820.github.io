---
title: "在python虚拟环境中安装第三方包，固定位置"
date: "2026-02-11 15:04:28"
updated: "2026-02-11 15:04:00"
categories:
  - ["编程"]
tags: []
---

想要在python虚拟环境中安装第三方包，位置在：虚拟环境名/Lib/site-packages下
首先查看当前pip安装的包默认位置：

<details>
<summary>点击查看代码</summary>

```
pip show pip
```
</details>

若非需要安装的位置，则使用：

<!-- more -->

<details>
<summary>点击查看代码</summary>

```
pip install [package_name] --target [my_packages_address]
```
</details>
