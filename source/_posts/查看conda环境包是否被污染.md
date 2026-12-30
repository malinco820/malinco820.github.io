---
title: "查看conda环境包是否被污染"
date: "2026-11-18 14:32:13"
updated: "2026-11-18 14:32:00"
categories:
  - ["编程"]
tags: []
---

## 检查环境健康状况

`conda doctor`

## 查看变更历史（重要！）

`conda list --revisions`

## 示例输出：

<details>
<summary>点击查看代码</summary>

```
# 2023-03-01 10:00:00  (rev 10)
#   +numpy-1.21.0
#   -pandas-1.3.0 (冲突)
```

</details>

<!-- more -->
