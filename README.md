# Mochi Xmas Tree

一粒粒光盘成的圣诞树：先是一个写着名字的信封，点开后光点从地面升起，盘成一棵螺旋粒子树，树顶星、地面光环、心形流光，配色在金 / 玫瑰 / 冰蓝 / 青碧 / 松绿 / 紫夜间循环。纯静态单文件，无需构建。

## 开启在线访问（只需做一次）

仓库里的代码已经齐了，剩下只需把 Pages 打开（这个开关只能由仓库主人在网页上点，API 无权限开）：

1. 打开 `https://github.com/happyfix73/christmas-tree/settings/pages`
2. **Source** 选 `Deploy from a branch`
3. **Branch** 选 `main` + `/ (root)` → `Save`

等 1 分钟左右，访问 **https://happyfix73.github.io/christmas-tree/** 即可。

> 也可以直接双击 `index.html` 本地打开，效果完全一样。

## 自定义

右上角滑块图标 → 设置面板，可改：

- **文字**：名字、相识日期（自动算已相识天数）、祝福语
- **配色**：自动循环 / 暖金 / 玫瑰 / 冰蓝 / 青碧 / 松绿 / 紫夜，或自由拖动色相
- **粒子**：密度、旋转速度、螺旋圈数、飞散幅度
- **特效**：星芒、心形、星空背景、地面光环、开场音效

设置会自动存在浏览器本地。点「复制分享链接」会带全参数，对方打开即同样效果。

## URL 参数

不打开面板也能直接传参，适合生成定制版链接：

```
?name=小晴&since=2020-02-14&sub=圣诞快乐&pal=rose&hue=330
density=1.4&speed=1&turns=9&wobble=8&star=1&heart=1&bg=1&base=1&sound=1
```

- `pal`：`auto` / `gold` / `rose` / `blue` / `teal` / `green` / `violet`，拖过色相后为 `custom`
- `since`：`YYYY-MM-DD`，当天为 1 号时只显示年月
- 开关项：`1` 开、`0` 关

## 实现

Canvas 2D 逐帧绘制，无第三方运行时依赖（字体走 CDN，失败时回退系统字体）。星点用预渲染精灵贴图合成，避免上万次渐变开销。
