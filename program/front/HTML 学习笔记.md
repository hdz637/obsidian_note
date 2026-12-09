> [!info] HTML Living Standard（2026）
> 目标：写出**语义正确、可访问、对 SEO 友好**的页面结构。
> 前端三件套：HTML（结构）→ [[CSS 学习笔记]]（表现）→ [[JavaScript 学习笔记]]（行为）。
> 框架：[[Vue 学习笔记]]、[[React 学习笔记]]。

**目录**

- [[#一、HTML 是什么]]
- [[#二、文档骨架]]
- [[#三、语义化标签]]
- [[#四、文本与内容]]
- [[#五、链接、图片与媒体]]
- [[#六、表单]]
- [[#七、表格]]
- [[#八、全局属性与 data-*]]
- [[#九、可访问性（a11y）]]
- [[#十、SEO 基础]]
- [[#十一、HTML5 API 与 Web Components]]
- [[#十二、常见坑]]
- [[#十三、练习]]

---

# 一、HTML 是什么

HTML（HyperText Markup Language）描述网页的**结构和语义**，不负责样式（CSS）和行为（JS）。

```html
<h1>商品列表</h1>
<p>共 3 件商品</p>
```

浏览器把标签解析成 DOM 树，CSS 负责怎么显示，JS 负责交互。

> [!tip] 先语义，后样式
> 不要一上来全用 `<div>`；语义标签让屏幕阅读器、搜索引擎、维护者都能理解页面。

---

# 二、文档骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>商品列表 - 我的商城</title>
  <meta name="description" content="查看全部商品，支持筛选和排序。">
  <link rel="icon" href="/favicon.ico">
  <link rel="stylesheet" href="/styles/main.css">
</head>
<body>
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
  <script src="/scripts/main.js" defer></script>
</body>
</html>
```

| 部分 | 作用 |
|---|---|
| `<!DOCTYPE html>` | 标准模式，必须第一行 |
| `lang` | 页面语言（中文 `zh-CN`），影响朗读/翻译/SEO |
| `charset` | 编码，统一 UTF-8 |
| `viewport` | 移动端视口，响应式必备 |
| `title` | 浏览器标签/搜索结果标题 |
| `description` | 搜索结果摘要（不保证显示） |
| `defer` | 脚本延迟到 DOM 解析后执行 |

> [!warning] 不要省略 viewport
> 没有 `<meta name="viewport" content="width=device-width, initial-scale=1">`，移动端会按 980px 缩放，页面看起来很小。

---

# 三、语义化标签

## 3.1 页面骨架

```html
<body>
  <header>
    <a href="/" class="logo">我的商城</a>
    <nav aria-label="主导航">
      <ul>
        <li><a href="/">首页</a></li>
        <li><a href="/products">商品</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h1>全部商品</h1>
    <section aria-labelledby="hot-title">
      <h2 id="hot-title">热门</h2>
      ...
    </section>
  </main>

  <aside aria-label="侧边栏">...</aside>
  <footer>© 2026 我的商城</footer>
</body>
```

| 标签 | 语义 |
|---|---|
| `header` | 页头/区块头 |
| `nav` | 导航 |
| `main` | 页面主内容（每页一个） |
| `article` | 独立可复用的内容（文章、卡片） |
| `section` | 有主题的内容分区（通常带标题） |
| `aside` | 侧边/补充内容 |
| `footer` | 页脚/区块脚 |
| `h1`~`h6` | 标题层级 |

> [!warning] `section` 不是万能容器
> 没有标题、只是布局用途时用 `div`；`section` 应该表达「一个主题区块」。

## 3.2 标题层级

```html
<h1>页面主标题</h1>
  <h2>章节</h2>
    <h3>小节</h3>
```

- 一个页面通常一个 `h1`。
- 不要为了字号跳过层级（`h2` 直接到 `h4`）。
- 样式用 CSS 改，不要用标题标签凑大小。

## 3.3 其他语义标签

```html
<figure>
  <img src="chart.png" alt="2026 年销售趋势">
  <figcaption>图 1：2026 年销售趋势</figcaption>
</figure>

<time datetime="2026-12-08">2026 年 12 月 8 日</time>

<address>联系：support@example.com</address>

<details>
  <summary>配送说明</summary>
  <p>满 99 元包邮。</p>
</details>
```

`details/summary` 自带折叠交互，不需要 JS。

---

# 四、文本与内容

## 4.1 段落与换行

```html
<p>第一段。</p>
<p>第二段。<br>这是同一段里的换行。</p>
<hr>
```

`<br>` 只用于诗歌/地址等真正需要换行的地方，不要用它控制段落间距（用 CSS margin）。

## 4.2 强调

```html
<p>请<strong>务必</strong>在 24 小时内付款。</p>
<p>我<em>真的</em>很喜欢这个设计。</p>
```

- `strong`：重要性。
- `em`：语气强调（朗读会重读）。
- 纯样式用 CSS `font-weight`，不要滥用 `b/i`。

## 4.3 代码与引用

```html
<p>使用 <code>npm install</code> 安装依赖。</p>

<pre><code>function hello() {
  console.log("hello");
}</code></pre>

<blockquote cite="https://example.com">
  <p>简单是可靠的前提。</p>
</blockquote>
```

`pre` 保留空白，常和 `code` 搭配。

## 4.4 列表

```html
<ul>
  <li>苹果</li>
  <li>香蕉</li>
</ul>

<ol>
  <li>打开页面</li>
  <li>点击登录</li>
</ol>

<dl>
  <dt>HTTP</dt>
  <dd>超文本传输协议</dd>
</dl>
```

- 导航/菜单用 `ul`（列表语义）。
- 步骤用 `ol`。
- 术语表用 `dl`。

---

# 五、链接、图片与媒体

## 5.1 链接

```html
<a href="/products/1">商品详情</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">外部链接</a>
<a href="#reviews">跳到评价</a>
<a href="mailto:support@example.com">发邮件</a>
<a href="tel:+8613800138000">打电话</a>
```

- `target="_blank"` 配 `rel="noopener noreferrer"`，防 `window.opener` 攻击。
- 链接文字要能说明去向，不要写「点击这里」。
- 下载：`<a href="/file.pdf" download>下载 PDF</a>`。

## 5.2 图片

```html
<img src="product.jpg" alt="白色运动鞋，侧面图" width="600" height="400" loading="lazy">

<picture>
  <source srcset="hero.avif" type="image/avif">
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="首页横幅">
</picture>

<img
  src="small.jpg"
  srcset="small.jpg 480w, medium.jpg 800w, large.jpg 1200w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="商品图">
```

要点：

- `alt` 必填：描述图片内容；纯装饰图用 `alt=""`。
- 写 `width/height` 防布局跳动（CLS）。
- `loading="lazy"` 懒加载首屏外图片。
- `srcset/sizes` 让浏览器选合适尺寸。

> [!warning] 不要把文字做成图片
> 搜索、朗读、缩放都不友好；必须用时给 `alt`。

## 5.3 视频/音频

```html
<video controls width="640" poster="cover.jpg">
  <source src="demo.mp4" type="video/mp4">
  <track kind="captions" src="demo.zh.vtt" srclang="zh" label="中文字幕">
  你的浏览器不支持 video。
</video>

<audio controls src="podcast.mp3"></audio>
```

## 5.4 iframe

```html
<iframe
  src="https://example.com/embed"
  title="地图"
  width="600"
  height="400"
  loading="lazy"
  referrerpolicy="no-referrer">
</iframe>
```

`title` 是可访问性要求；注意第三方页面的安全/隐私。

---

# 六、表单

表单是前端最容易被忽视、又最容易出无障碍问题的部分。

## 6.1 基本结构

```html
<form action="/api/users" method="post">
  <fieldset>
    <legend>基本信息</legend>

    <label for="name">姓名</label>
    <input id="name" name="name" type="text" required maxlength="20"
           autocomplete="name">

    <label for="email">邮箱</label>
    <input id="email" name="email" type="email" required
           autocomplete="email">

    <label for="age">年龄</label>
    <input id="age" name="age" type="number" min="1" max="120">

    <label for="bio">简介</label>
    <textarea id="bio" name="bio" rows="4"></textarea>

    <label for="city">城市</label>
    <select id="city" name="city">
      <option value="">请选择</option>
      <option value="bj">北京</option>
      <option value="sh">上海</option>
    </select>

    <label>
      <input type="checkbox" name="agree" required>
      同意用户协议
    </label>

    <button type="submit">提交</button>
    <button type="reset">重置</button>
  </fieldset>
</form>
```

## 6.2 input 类型

| type | 用途 | 移动端键盘/校验 |
|---|---|---|
| `text` | 普通文本 | 普通 |
| `email` | 邮箱 | 邮箱键盘、格式校验 |
| `password` | 密码 | 掩码 |
| `number` | 数字 | 数字键盘 |
| `tel` | 电话 | 电话键盘 |
| `url` | 网址 | URL 键盘 |
| `search` | 搜索 | 搜索键 |
| `date/time/datetime-local` | 日期时间 | 日期选择器 |
| `checkbox` / `radio` | 多选/单选 | — |
| `file` | 文件 | 相册/文件 |
| `range` | 滑块 | — |
| `color` | 颜色 | — |
| `hidden` | 隐藏字段 | — |

## 6.3 label 的两种写法

```html
<!-- 显式 for/id（推荐） -->
<label for="email">邮箱</label>
<input id="email" type="email">

<!-- 包裹 -->
<label>邮箱 <input type="email"></label>
```

`for` 必须等于 input 的 `id`；点击 label 会聚焦输入框，屏幕阅读器也能关联。

## 6.4 校验属性

```html
<input type="email" required>
<input type="text" minlength="2" maxlength="20">
<input type="number" min="0" max="100" step="1">
<input type="text" pattern="^1[3-9]\d{9}$" title="11 位手机号">
```

> [!warning] 前端校验 ≠ 安全
> 浏览器校验可被绕过；后端必须重新校验。

## 6.5 表单提交

```html
<form action="/api/users" method="post" enctype="multipart/form-data">
  <input type="file" name="avatar" accept="image/*">
  <button type="submit">上传</button>
</form>
```

| 属性 | 说明 |
|---|---|
| `method` | `get`（参数在 URL）/ `post`（body） |
| `action` | 提交地址 |
| `enctype` | 文件上传用 `multipart/form-data` |
| `novalidate` | 关闭浏览器校验（自定义校验时） |
| `autocomplete` | `on/off` 或字段语义（`email`、`current-password`） |

> [!warning] button 默认 type 是 submit
> 表单里的 `<button>` 不写 `type` 会提交表单；普通按钮写 `type="button"`。

---

# 七、表格

```html
<table>
  <caption>2026 年季度销售</caption>
  <thead>
    <tr>
      <th scope="col">季度</th>
      <th scope="col">销售额</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Q1</th>
      <td>120 万</td>
    </tr>
    <tr>
      <th scope="row">Q2</th>
      <td>150 万</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>合计</td>
      <td>270 万</td>
    </tr>
  </tfoot>
</table>
```

- `caption` 是表格标题。
- `th scope` 说明表头方向。
- 表格只用于**数据**，不要用来布局。

---

# 八、全局属性与 data-*

| 属性 | 作用 |
|---|---|
| `id` | 唯一标识（页面内唯一） |
| `class` | 样式类（可多个） |
| `style` | 内联样式（少用） |
| `title` | 悬浮提示（不能替代 label） |
| `hidden` | 隐藏元素 |
| `tabindex` | 键盘焦点顺序（0/负值） |
| `data-*` | 自定义数据 |
| `contenteditable` | 可编辑 |
| `draggable` | 可拖拽 |
| `lang` / `dir` | 语言/方向 |

```html
<button data-action="delete" data-id="42">删除</button>
```

```js
const btn = document.querySelector('[data-action="delete"]');
console.log(btn.dataset.action); // delete
console.log(btn.dataset.id);     // 42
```

> [!warning] id 必须唯一
> 重复 id 会导致 `getElementById`、label、aria 关联错乱。

---

# 九、可访问性（a11y）

## 9.1 最低要求

- 所有图片有 `alt`（装饰图 `alt=""`）。
- 表单控件有 `label`。
- 标题层级合理。
- 键盘可操作（Tab/Enter/Esc）。
- 颜色对比度足够（正文 ≥ 4.5:1）。
- 不要只靠颜色传达信息。

## 9.2 键盘与焦点

```html
<button type="button">可聚焦</button>
<a href="/x">可聚焦</a>
<div tabindex="0" role="button">自定义按钮</div>
```

> [!warning] 优先用原生元素
> `<button>` 自带键盘/语义；用 `div` 模拟按钮要补 `role`、`tabindex`、键盘事件，容易漏。

## 9.3 ARIA

```html
<nav aria-label="主导航">...</nav>
<button aria-expanded="false" aria-controls="menu">菜单</button>
<div id="menu" hidden>...</div>
<div role="alert">保存成功</div>
```

ARIA 原则：**能用原生语义就不用 ARIA**；ARIA 只补原生表达不了的信息。

## 9.4 屏幕阅读器测试

- macOS：VoiceOver（`Cmd+F5`）。
- Windows：NVDA。
- 浏览器 Accessibility 面板查看可访问树。

---

# 十、SEO 基础

```html
<title>商品列表 - 我的商城</title>
<meta name="description" content="查看全部商品，支持筛选和排序。">
<link rel="canonical" href="https://shop.example.com/products">
<meta name="robots" content="index,follow">

<!-- Open Graph（社交分享） -->
<meta property="og:title" content="商品列表">
<meta property="og:description" content="查看全部商品">
<meta property="og:image" content="https://shop.example.com/og.png">
<meta property="og:url" content="https://shop.example.com/products">
<meta property="og:type" content="website">
```

要点：

- 每页唯一 `title`/`description`。
- 语义化标题（`h1` 与页面主题一致）。
- 链接可爬取（`<a href>`，不要只用 JS 跳转）。
- 图片 `alt`、结构化数据（JSON-LD）。
- 单页应用（SPA）要考虑 SSR/预渲染（见 [[React 学习笔记]] 的 Next.js、[[Vue 学习笔记]] 的 Nuxt）。

---

# 十一、HTML5 API 与 Web Components

## 11.1 data-* 与 dataset

见上文。

## 11.2 存储

```js
localStorage.setItem("theme", "dark");
const theme = localStorage.getItem("theme");
localStorage.removeItem("theme");
```

- `localStorage`：持久、同源共享、约 5MB。
- `sessionStorage`：标签页会话级。
- 不要存 token/密码等敏感信息（XSS 可读）。

## 11.3 dialog

```html
<dialog id="confirm">
  <form method="dialog">
    <p>确认删除？</p>
    <button value="cancel">取消</button>
    <button value="ok">删除</button>
  </form>
</dialog>
```

```js
const dialog = document.getElementById("confirm");
dialog.showModal();
```

原生模态框，自带焦点管理/ESC 关闭。

## 11.4 template 与 Web Components

```html
<template id="user-card">
  <article class="card">
    <h3></h3>
    <p></p>
  </article>
</template>

<script>
  class UserCard extends HTMLElement {
    connectedCallback() {
      const tpl = document.getElementById("user-card");
      const node = tpl.content.cloneNode(true);
      node.querySelector("h3").textContent = this.getAttribute("name") || "";
      this.appendChild(node);
    }
  }
  customElements.define("user-card", UserCard);
</script>

<user-card name="张三"></user-card>
```

Web Components 适合跨框架的基础组件；业务项目里 Vue/React 组件更常用。

## 11.5 其他

| API | 用途 |
|---|---|
| `canvas` | 2D 绘图/游戏 |
| `svg` | 矢量图 |
| `IntersectionObserver` | 懒加载/曝光统计 |
| `ResizeObserver` | 尺寸变化 |
| `MutationObserver` | DOM 变化 |
| `history.pushState` | SPA 路由 |
| `WebSocket` | 双向实时通信 |
| `Web Worker` | 后台线程 |

---

# 十二、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 全用 div | 无 SEO/无障碍 | 语义标签 |
| 2 | 图片没 alt | 屏幕阅读器跳过/SEO 差 | 描述性 alt |
| 3 | label 没关联 | 点击文字不聚焦 | `for` + `id` |
| 4 | button 没 type | 意外提交表单 | `type="button"` |
| 5 | id 重复 | JS/aria 错乱 | 唯一 id |
| 6 | 标题跳级 | 结构混乱 | h1→h2→h3 |
| 7 | 用 br 控制间距 | 难维护 | CSS margin |
| 8 | 表格布局 | 不响应式 | Flex/Grid |
| 9 | 缺 viewport | 移动端缩放 | meta viewport |
| 10 | 编码不是 UTF-8 | 中文乱码 | charset |
| 11 | `target="_blank"` 没 rel | 安全风险 | `rel="noopener"` |
| 12 | 表单前端校验当安全 | 被绕过 | 后端校验 |
| 13 | 嵌套错误 | 浏览器修复后结构意外 | 用校验器 |
| 14 | 只靠颜色 | 色盲不可用 | 图标/文字辅助 |
| 15 | 点击 div 当按钮 | 键盘不可用 | 用 button |

> [!tip] 用校验器
> W3C Nu HTML Checker、浏览器 Lighthouse/Accessibility 面板能发现大部分结构问题。

---

# 十三、练习

1. 写一个语义化的个人主页：header/nav/main/article/footer。
2. 写一个注册表单：label、required、pattern、autocomplete、错误提示。
3. 用 `picture` + `srcset` 做响应式图片。
4. 用 `details/summary` 做 FAQ。
5. 用 `dialog` 做删除确认框。
6. 用 Lighthouse 检查一个页面的 SEO/可访问性并修复。

> [!success] 下一步
> 结构写好后，学 [[CSS 学习笔记]] 做布局与样式，再学 [[JavaScript 学习笔记]] 加交互。
