---
title: "使用 MATLAB 在现场图像上叠加矢量图"
date: "2026-01-28 10:38:18"
updated: "2026-01-28 10:38:00"
categories:
  - ["编程"]
tags: []
---

[https://optics.ansys.com/hc/en-us/articles/4406226031251-Overlaying-vector-plot-over-field-image-using-MATLAB](https://optics.ansys.com/hc/en-us/articles/4406226031251-Overlaying-vector-plot-over-field-image-using-MATLAB "https://optics.ansys.com/hc/en-us/articles/4406226031251-Overlaying-vector-plot-over-field-image-using-MATLAB")

<!-- more -->

<details>
<summary>点击查看代码</summary>

```
load(‘field_data.mat’); 
[M,h1] = contourf(X1*1e6,Z1*1e6,sqrt(real(Ex1).^2+real(Ez1).^2),50); 
colormap jet 
set(h1,‘LineColor’,‘none’)
hold on; 
h2 = quiver(X2*1e6,Z2*1e6,real(Ex2),real(Ez2)); % vector plot
xlabel(‘x(um)’); ylabel(‘z(um)’); 
set(h2,‘Color’,[1 1 1])
```
</details>
