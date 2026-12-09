> [!info] 现代 CSS（2026）
> 目标：能独立还原设计稿，写响应式、可维护的样式。
> 前置：[[HTML 学习笔记]]；交互见 [[JavaScript 学习笔记]]；框架样式方案见 [[Vue 学习笔记]]、[[React 学习笔记]]。

**目录**

- [[#一、CSS 是什么]]
- [[#二、选择器与优先级]]
- [[#三、盒模型]]
- [[#四、单位、颜色与函数]]
- [[#五、display、定位与层叠]]
- [[#六、Flexbox]]
- [[#七、Grid]]
- [[#八、响应式与容器查询]]
- [[#九、自定义属性、嵌套与现代选择器]]
- [[#十、文字、背景与效果]]
- [[#十一、过渡、动画与变换]]
- [[#十二、组织与工程化]]
- [[#十三、性能]]
- [[#十四、常见布局]]
- [[#十五、常见坑]]
- [[#十六、练习]]

---

# 一、CSS 是什么

CSS（Cascading Style Sheets）负责页面的**表现**：布局、颜色、字体、间距、动画。

## 1.1 引入方式

```html
<!-- 外部样式（推荐） -->
<link rel="stylesheet" href="/styles/main.css">

<!-- 内部样式（单页/邮件） -->
<style>
  .card { padding: 16px; }
</style>

<!-- 内联样式（少用，优先级高、难维护） -->
<div style="color: red">...</div>
```

## 1.2 层叠（Cascade）

同一个元素被多条规则命中时，按顺序决定：

1. **来源与重要性**：用户代理 < 用户 < 作者；`!important` 反转。
2. **优先级（specificity）**。
3. **出现顺序**：后面的覆盖前面的。

> [!warning] 少用 !important
> 它会破坏层叠，后期只能继续加 `!important`。优先调整选择器或结构。

## 1.3 继承

文字相关属性（`color`、`font-*`、`line-height`）会继承；布局属性（`margin`、`border`、`display`）不会。

```css
body {
  color: #1f2937;
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  line-height: 1.6;
}
```

---

# 二、选择器与优先级

## 2.1 基础选择器

```css
* { box-sizing: border-box; }          /* 通配 */
p { margin: 0; }                       /* 元素 */
.card { padding: 16px; }               /* 类 */
#app { min-height: 100dvh; }           /* id（少用） */
a[href^="https"] { color: green; }     /* 属性 */
```

## 2.2 组合器

```css
.card .title { }        /* 后代 */
.card > .title { }      /* 直接子元素 */
.title + .desc { }      /* 紧邻兄弟 */
.title ~ .desc { }      /* 后续兄弟 */
```

## 2.3 伪类与伪元素

```css
a:hover { }
a:focus-visible { outline: 2px solid #2563eb; }
li:first-child { }
li:nth-child(2n) { }
input:disabled { }
.card:has(img) { }              /* 包含 img 的卡片 */
:is(h1, h2, h3) { line-height: 1.2; }
:where(.card, .panel) { padding: 16px; }   /* 优先级为 0 */

.title::before { content: "→ "; }
.title::after { content: ""; display: block; }
p::first-line { font-weight: 600; }
```

| 伪类 | 作用 |
|---|---|
| `:hover` | 鼠标悬停 |
| `:focus` | 获得焦点 |
| `:focus-visible` | 键盘焦点（推荐） |
| `:active` | 按下 |
| `:disabled` / `:checked` | 表单状态 |
| `:nth-child()` | 第 n 个 |
| `:not()` | 排除 |
| `:has()` | 父级选择（现代浏览器） |
| `:is()` / `:where()` | 分组，后者不增加优先级 |

## 2.4 优先级

| 类型 | 权重 |
|---|---|
| 内联 style | 1000 |
| id | 100 |
| class / 属性 / 伪类 | 10 |
| 元素 / 伪元素 | 1 |
| `*` / 组合器 | 0 |

```css
#nav .item a:hover   /* 100 + 10 + 1 + 10 = 121 */
.nav .item a         /* 10 + 10 + 1 = 21，输 */
```

> [!tip] 低优先级优先
> 用类选择器、避免 id；` :where()` 可写零优先级样式，方便覆盖。

---

# 三、盒模型

## 3.1 四层

```
margin（外边距）
  border（边框）
    padding（内边距）
      content（内容）
```

```css
.box {
  width: 200px;
  padding: 16px;
  border: 1px solid #ddd;
  margin: 24px;
}
```

## 3.2 content-box vs border-box

```css
/* 默认：width 只算 content，实际宽 = 200 + 32 + 2 = 234 */
.box { box-sizing: content-box; }

/* 推荐：width 包含 padding + border */
*, *::before, *::after { box-sizing: border-box; }
```

> [!tip] 全局 border-box
> 写布局时不用心算 padding/border，几乎所有项目都这么做。

## 3.3 margin 合并（collapse）

相邻块级元素的上下 margin 会合并，取较大值；父子 margin 也可能合并。

```css
/* 解决父子合并 */
.parent { display: flow-root; }   /* 或 padding/border/overflow */
```

## 3.4 溢出

```css
.box { overflow: hidden; }        /* 裁剪 */
.box { overflow: auto; }          /* 需要时滚动 */
.box { overflow-x: auto; overflow-y: hidden; }
```

> [!warning] 文字溢出省略
> ```css
> .ellipsis {
>   overflow: hidden;
>   white-space: nowrap;
>   text-overflow: ellipsis;
> }
> ```
> 多行：`display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;`

---

# 四、单位、颜色与函数

## 4.1 长度单位

| 单位 | 说明 | 场景 |
|---|---|---|
| `px` | 像素 | 边框、细线 |
| `rem` | 根字号倍数 | 字号/间距（推荐） |
| `em` | 当前元素字号倍数 | 组件内相对尺寸 |
| `%` | 父元素比例 | 宽高 |
| `vw/vh` | 视口宽高 1% | 全屏 |
| `dvh/svh` | 动态/小视口高度 | 移动端全屏（推荐） |
| `ch` | 字符宽度 | 文本宽度 |
| `fr` | Grid 剩余空间 | 网格 |

```css
:root { font-size: 16px; }
h1 { font-size: 2rem; }       /* 32px */
.card { padding: 1rem; }
```

## 4.2 颜色

```css
:root {
  --brand: #2563eb;
  --brand-soft: color-mix(in oklab, var(--brand) 15%, white);
  --text: #111827;
  --bg: #ffffff;
}

/* 现代写法 */
.title { color: oklch(45% 0.18 250); }
```

- 十六进制、`rgb()`、`hsl()`、`oklch()` 都可用。
- 用 CSS 变量统一色板。
- `color-mix()` 做深浅变体。

## 4.3 函数

```css
.box {
  width: min(100% - 32px, 1200px);
  padding: clamp(16px, 2vw, 32px);
  margin-inline: auto;
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  height: calc(100dvh - 64px);
}
```

| 函数 | 作用 |
|---|---|
| `min()` / `max()` | 取小/大 |
| `clamp(min, preferred, max)` | 流体尺寸 |
| `calc()` | 混合单位计算 |
| `color-mix()` | 混色 |
| `var()` | 自定义属性 |

---

# 五、display、定位与层叠

## 5.1 display

```css
.block { display: block; }
.inline { display: inline; }
.inline-block { display: inline-block; }
.flex { display: flex; }
.grid { display: grid; }
.none { display: none; }        /* 不占位、不可访问 */
```

| 值 | 特点 |
|---|---|
| `block` | 独占一行，可设宽高 |
| `inline` | 不换行，宽高无效，垂直 margin 无效 |
| `inline-block` | 不换行，可设宽高 |
| `flex` | 一维布局 |
| `grid` | 二维布局 |
| `none` | 不渲染 |

`visibility: hidden` 占位但不可见；`display:none` 不占位。

## 5.2 position

```css
.parent { position: relative; }
.child {
  position: absolute;
  top: 0;
  right: 0;
}
.fixed { position: fixed; top: 0; left: 0; }
.sticky { position: sticky; top: 0; }
```

| 值 | 参照 |
|---|---|
| `static` | 默认 |
| `relative` | 自身原位置 |
| `absolute` | 最近的非 static 祖先 |
| `fixed` | 视口 |
| `sticky` | 滚动到阈值后固定（父容器内） |

> [!warning] absolute 找不到定位祖先
> 会相对初始包含块（视口）定位，常导致「飞到页面左上角」。

## 5.3 z-index 与层叠上下文

```css
.modal {
  position: fixed;
  z-index: 1000;
}
```

- `z-index` 只对定位元素/ flex/grid item 生效。
- `transform`、`opacity < 1`、`filter`、`will-change` 会创建**层叠上下文**，子元素 z-index 被限制在父上下文内。
- 不要用 `z-index: 999999` 互相压，建立层级规范（如 10/100/1000）。

---

# 六、Flexbox

一维布局（一行或一列），最适合导航、工具栏、卡片内部对齐。

## 6.1 容器属性

```css
.row {
  display: flex;
  flex-direction: row;          /* row | column */
  justify-content: space-between; /* 主轴 */
  align-items: center;          /* 交叉轴 */
  flex-wrap: wrap;              /* 换行 */
  gap: 16px;
}
```

| 属性 | 作用 |
|---|---|
| `justify-content` | 主轴对齐：flex-start/center/space-between/space-around/space-evenly |
| `align-items` | 交叉轴对齐：stretch/center/flex-start/flex-end |
| `align-content` | 多行时交叉轴分布 |
| `flex-wrap` | 是否换行 |
| `gap` | 间距 |

## 6.2 子项属性

```css
.item {
  flex: 1 1 200px;   /* grow shrink basis */
  align-self: flex-end;
  order: 2;
}
```

- `flex-grow`：剩余空间分配比例。
- `flex-shrink`：空间不足时收缩比例。
- `flex-basis`：初始尺寸。
- 常用简写：`flex: 1`（可伸缩）、`flex: none`（不伸不缩）。

## 6.3 常见布局

```css
/* 水平垂直居中 */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100dvh;
}

/* 导航：logo 左，菜单右 */
.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* 卡片底部按钮贴底 */
.card {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.card .body { flex: 1; }
```

> [!warning] flex 子项文字溢出
> flex item 默认 `min-width: auto`，长文本会把容器撑破；加 `min-width: 0` 再配 `overflow: hidden`/省略号。

---

# 七、Grid

二维布局，适合页面骨架、卡片网格、后台布局。

## 7.1 基础

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-rows: 64px 1fr;
  gap: 16px;
}
```

## 7.2 常用函数

```css
/* 自适应卡片网格 */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
}

/* 固定 + 自适应侧栏 */
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
}
```

| 值 | 说明 |
|---|---|
| `repeat(n, ...)` | 重复列 |
| `auto-fit` | 尽量多列，空列合并 |
| `auto-fill` | 尽量多列，保留空列 |
| `minmax(min,max)` | 尺寸范围 |
| `1fr` | 剩余空间一份 |
| `min-content` / `max-content` | 内容宽度 |

## 7.3 网格区域

```css
.page {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 240px 1fr;
  grid-template-rows: 64px 1fr 48px;
  min-height: 100dvh;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

## 7.4 对齐

```css
.grid {
  justify-items: center;   /* 单元格内水平 */
  align-items: center;     /* 单元格内垂直 */
  place-items: center;     /* 简写 */
  justify-content: center; /* 整个网格在容器内 */
}
```

## 7.5 subgrid

```css
.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 3;
}
```

让子网格共享父网格轨道，适合卡片内容对齐（现代浏览器支持）。

---

# 八、响应式与容器查询

## 8.1 媒体查询

```css
/* 移动优先 */
.container {
  padding: 16px;
}

@media (min-width: 768px) {
  .container { padding: 24px; }
}

@media (min-width: 1200px) {
  .container { max-width: 1200px; margin-inline: auto; }
}
```

断点建议：`480 / 768 / 1024 / 1280`，按设计稿调整，不要盲目堆。

## 8.2 容器查询

组件根据自身容器宽度响应，而不是视口：

```css
.card-wrap {
  container-type: inline-size;
}

@container (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 120px 1fr;
  }
}
```

适合可复用组件（侧栏/主内容都能用）。

## 8.3 响应式图片/字体

```css
img { max-width: 100%; height: auto; }

h1 { font-size: clamp(1.75rem, 4vw, 3rem); }
```

---

# 九、自定义属性、嵌套与现代选择器

## 9.1 CSS 变量

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-4: 16px;
  --radius: 12px;
  --brand: #2563eb;
}

.card {
  padding: var(--space-4);
  border-radius: var(--radius);
  border: 1px solid color-mix(in oklab, var(--brand) 20%, white);
}
```

- 变量可继承、可局部覆盖。
- 主题切换：给 `html[data-theme="dark"]` 覆盖变量。

```css
html[data-theme="dark"] {
  --bg: #0f172a;
  --text: #e5e7eb;
}
body { background: var(--bg); color: var(--text); }
```

## 9.2 原生嵌套

```css
.card {
  padding: 16px;

  & .title { font-weight: 600; }

  &:hover { box-shadow: 0 8px 24px rgb(0 0 0 / 0.08); }

  @media (min-width: 768px) {
    padding: 24px;
  }
}
```

现代浏览器已支持；老构建工具可能需要 PostCSS。

## 9.3 现代选择器

```css
/* 表单有非法输入时，给整个表单加样式 */
form:has(input:invalid) { border-color: #dc2626; }

/* 只在支持 hover 的设备 */
@media (hover: hover) {
  .btn:hover { background: #1d4ed8; }
}

/* 深色模式 */
@media (prefers-color-scheme: dark) { ... }
```

---

# 十、文字、背景与效果

## 10.1 字体

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", "PingFang SC",
               "Microsoft YaHei", sans-serif;
  font-size: 16px;
  line-height: 1.6;
  letter-spacing: 0.01em;
}

h1, h2, h3 {
  line-height: 1.2;
  font-weight: 700;
}
```

> [!tip] 系统中文字体栈
> `system-ui` + `PingFang SC` + `Microsoft YaHei` 覆盖 Mac/Windows；正文行高 1.5～1.7。

## 10.2 背景

```css
.hero {
  background-image: linear-gradient(135deg, #2563eb, #7c3aed);
  background-size: cover;
  background-position: center;
}

.cover {
  background: url("cover.jpg") center / cover no-repeat;
}
```

## 10.3 边框、圆角、阴影

```css
.card {
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.05),
              0 8px 24px rgb(0 0 0 / 0.08);
}
```

## 10.4 渐变

```css
background: linear-gradient(90deg, #2563eb, #06b6d4);
background: radial-gradient(circle at top, #fff, #e5e7eb);
```

---

# 十一、过渡、动画与变换

## 11.1 transition

```css
.btn {
  transition: background-color 0.2s ease, transform 0.2s ease;
}
.btn:hover { background-color: #1d4ed8; }
.btn:active { transform: scale(0.98); }
```

> [!warning] 不要 transition: all
> 会意外动画化布局属性，性能差；只写需要的属性。

## 11.2 transform

```css
.box { transform: translateX(10px) rotate(3deg) scale(1.05); }
```

`transform` 不触发重排，性能好；常配合 `opacity` 做动画。

## 11.3 keyframes

```css
@keyframes fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.toast {
  animation: fade-in 0.25s ease-out both;
}
```

## 11.4 减少动画

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

# 十二、组织与工程化

## 12.1 命名

**BEM**：

```css
.card { }
.card__title { }
.card--featured { }
```

- Block：组件。
- Element：`__`。
- Modifier：`--`。

优点：扁平、可读、避免嵌套过深；缺点：类名长。

## 12.2 方案对比

| 方案 | 说明 | 适合 |
|---|---|---|
| 原生 CSS / BEM | 简单直接 | 小项目 |
| CSS Modules | 局部作用域 | React/Vue 组件 |
| Tailwind CSS | 原子类 | 快速迭代、设计系统 |
| CSS-in-JS | 样式写 JS | 动态主题（有运行时成本） |
| Sass/Less | 预处理器 | 老项目/复杂样式 |

> [!tip] 不要混用太多方案
> 选一个主方案 + 少量全局变量/工具类即可。

## 12.3 Reset / Normalize

```css
*, *::before, *::after { box-sizing: border-box; }
* { margin: 0; }
body { min-height: 100dvh; -webkit-font-smoothing: antialiased; }
img, picture, video, canvas, svg { display: block; max-width: 100%; }
input, button, textarea, select { font: inherit; }
p, h1, h2, h3, h4, h5, h6 { overflow-wrap: break-word; }
```

现代 reset 不需要 huge 框架，十几行够用。

---

# 十三、性能

| 点 | 做法 |
|---|---|
| 减少重排 | 动画只改 `transform/opacity` |
| 避免布局抖动 | 批量读、再批量写 |
| 图片 | 正确尺寸、`loading=lazy`、现代格式 |
| 字体 | `font-display: swap`、子集化 |
| 长列表 | 虚拟滚动 |
| 首屏 | 关键 CSS 内联、懒加载非关键 |
| 渲染 | `content-visibility: auto`（长页面） |
| 动画 | `will-change` 慎用，用完移除 |

```css
.long-section {
  content-visibility: auto;
  contain-intrinsic-size: 800px;
}
```

> [!warning] will-change 不要滥用
> 每个 `will-change` 都会占 GPU 内存；只在动画前加，结束后移除。

---

# 十四、常见布局

## 14.1 水平垂直居中

```css
/* Grid 最简 */
.center {
  display: grid;
  place-items: center;
  min-height: 100dvh;
}
```

## 14.2 粘性页脚

```css
body {
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}
main { flex: 1; }
```

## 14.3 侧栏 + 内容

```css
.layout {
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr);
  gap: 24px;
}
```

`minmax(0, 1fr)` 防止内容撑破网格。

## 14.4 卡片网格

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
}
```

## 14.5 圣杯布局（三栏）

```css
.holy {
  display: grid;
  grid-template: auto 1fr auto / 200px 1fr 200px;
  grid-template-areas:
    "header header header"
    "left   main   right"
    "footer footer footer";
  min-height: 100dvh;
}
```

---

# 十五、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 没设 border-box | 宽度超出 | 全局 border-box |
| 2 | margin 合并 | 间距不对 | flow-root/padding |
| 3 | 高度 100% 无效 | 父级没高度 | 用 `min-height:100dvh`/flex |
| 4 | flex 子项溢出 | 文本撑破 | `min-width:0` |
| 5 | z-index 无效 | 没定位/层叠上下文 | 检查 position/transform |
| 6 | absolute 飞了 | 父级没 relative | 给父级定位 |
| 7 | 100vh 移动端 | 地址栏遮挡 | `100dvh` |
| 8 | specificity 战争 | 只能 !important | 降优先级/重构 |
| 9 | display:none 动画 | 无法过渡 | 用 opacity/visibility 或 JS |
| 10 | inline-block 空隙 | 元素间有空白 | flex/grid 或 font-size:0 |
| 11 | 图片变形 | 宽高不匹配 | `object-fit: cover` |
| 12 | 移动端点击延迟/缩放 | 体验差 | viewport + touch-action |
| 13 | 字体闪烁 | FOUT/FOIT | font-display |
| 14 | 过渡 all | 卡顿 | 指定属性 |
| 15 | 颜色对比不足 | 可访问性差 | 4.5:1 |

---

# 十六、练习

1. 用 Flex 写一个响应式导航（移动端汉堡菜单）。
2. 用 Grid 写一个后台布局：顶栏 + 侧栏 + 内容 + 底部。
3. 用 `repeat(auto-fit, minmax())` 写卡片列表。
4. 用 CSS 变量实现亮/暗主题切换。
5. 用 `@container` 让卡片在窄容器里竖排。
6. 用 `clamp()` 做流体字号。
7. 用纯 CSS 实现一个加载动画。

> [!success] 下一步
> 样式会写后，学 [[JavaScript 学习笔记]] 让页面动起来；再用 [[Vue 学习笔记]] 或 [[React 学习笔记]] 组件化。
