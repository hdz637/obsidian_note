<<<<<<< HEAD
> [!info] 基于 **Vue 3.5 + Vite 7 + Node 22 LTS + TypeScript**
> 写给有 HTML/CSS/JavaScript 基础、想系统学 Vue 3 的人；从「能跑」到「能上线」。
> 前置：[[TypeScript]]（会基本类型即可）、HTML/CSS/JS 基础。
> 说明：Vue 3.6 的 Vapor Mode 还在 RC，本笔记以稳定版 **Vue 3.5** 为准；3.6 正式发布后大部分写法不变。
=======
> [!info] Vue 3.5 + Vite 8 + Node 24 LTS
> **零基础友好版**：全程使用 **Vue 3 组合式 API（`<script setup>`）**，不写 Options API（`data`/`methods` 那一套）。
> 目标：学完能独立做一个带路由、状态管理、接口请求和登录的后台页面。
> 前置：[[HTML 学习笔记]]、[[CSS 学习笔记]]、[[JavaScript 学习笔记]]；类型进阶见 [[TypeScript 学习笔记]]。
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

**目录**

- [[#一、Vue 是什么]]
<<<<<<< HEAD
- [[#二、环境与创建项目]]
- [[#三、项目结构与第一个组件]]
- [[#四、模板语法]]
- [[#五、响应式：ref、reactive、computed、watch]]
- [[#六、组件通信]]
- [[#七、组合式函数（Composables）]]
- [[#八、Vue Router]]
- [[#九、Pinia 状态管理]]
- [[#十、请求后端与 Axios]]
- [[#十一、Vue + TypeScript]]
- [[#十二、样式、UI 库与表单]]
- [[#十三、工程化、测试与构建]]
- [[#十四、性能优化]]
- [[#十五、常见坑清单]]
- [[#十六、项目实战与学习路线]]
=======
- [[#二、环境准备：从零跑起来]]
- [[#三、单文件组件与第一个页面]]
- [[#四、模板语法]]
- [[#五、响应式：ref、reactive、computed、watch]]
- [[#六、组件通信]]
- [[#七、生命周期]]
- [[#八、组合式函数（Composables）]]
- [[#九、Vue Router 路由]]
- [[#十、Pinia 状态管理]]
- [[#十一、请求后端：fetch 与 Axios]]
- [[#十二、表单与校验]]
- [[#十三、Vue + TypeScript（可选）]]
- [[#十四、样式、UI 库与布局]]
- [[#十五、项目结构与实践]]
- [[#十六、测试、构建与部署]]
- [[#十七、常见报错与排查]]
- [[#十八、三个练手项目]]
- [[#十九、进阶选读]]
- [[#二十、速查表]]
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

---

# 一、Vue 是什么

## 1.1 一句话

<<<<<<< HEAD
Vue 是一个**渐进式**前端框架：可以只在一个页面里加一点交互，也可以用它写完整的中后台系统。

核心能力：

| 能力 | 说明 |
|---|---|
| 声明式渲染 | 描述「数据长什么样」，DOM 自动更新 |
| 响应式 | 数据变了，用到它的视图自动更新 |
| 组件化 | 页面拆成可复用组件 |
| 单文件组件（SFC） | `.vue` 文件里写 template/script/style |
| 生态 | Vue Router、Pinia、Vite、VueUse、Element Plus |

## 1.2 Vue 2 与 Vue 3

- 新项目一律 **Vue 3**。
- Vue 3 推荐 **组合式 API（Composition API）** + `<script setup>`。
- 选项式 API（data/methods）仍可用，老项目常见；本笔记以组合式为主，遇到老代码能看懂即可。

## 1.3 前置知识

| 知识 | 需要到什么程度 |
|---|---|
| HTML | 标签、表单、语义化 |
| CSS | 盒模型、Flex、选择器、响应式 |
| JavaScript | 变量、函数、数组/对象、模块 import/export、Promise/async、`this` |
| TypeScript | 基本类型、interface、泛型（不会也能先写 JS） |
| Node/npm | 会装依赖、跑脚本 |

> [!tip] 不熟 JS 先补一周
> Vue 的坑一半来自 JS（`this`、闭包、解构、异步）。先把 [[TypeScript]] 和 MDN 的 JS 基础过一遍。

---

# 二、环境与创建项目

## 2.1 安装 Node

Vue 3.5 + Vite 7 需要 **Node 20.19+ 或 22.12+**，推荐 Node 22 LTS。

```bash
# macOS（Homebrew）
brew install node@22
node -v     # v22.x
npm -v
```

也可以使用 nvm/fnm 管理多版本。

## 2.2 创建项目（官方脚手架）
=======
Vue 是一个**声明式**的前端框架：你描述「数据是什么、页面应该长什么样」，Vue 负责把页面更新到正确状态。

先看一个最小例子：

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <p>当前计数：{{ count }}</p>
  <button @click="count++">点我 +1</button>
</template>
```

点按钮时：

1. `count` 从 0 变成 1。
2. Vue 发现模板里用到了 `count`。
3. 自动把页面上的 `0` 改成 `1`。

你不需要 `document.querySelector`、不需要手动改 `innerHTML`。

## 1.2 对比「命令式」写法

不用框架时，你可能会这样写：

```js
let count = 0
const p = document.querySelector('p')
const btn = document.querySelector('button')

btn.addEventListener('click', () => {
  count++
  p.textContent = `当前计数：${count}`
})
```

Vue 的写法把「数据」和「页面」绑定起来：

```vue
<p>当前计数：{{ count }}</p>
<button @click="count++">点我 +1</button>
```

数据变，页面自动变。

> [!tip] 核心心智模型
> **页面 = 数据的函数**。你只改数据，别直接改 DOM。

## 1.3 Vue 的三个核心

| 概念 | 白话解释 |
|---|---|
| 响应式 | 数据变了，用到它的地方自动更新 |
| 组件 | 把页面拆成一块块可复用的「积木」 |
| 单文件组件 | 一个 `.vue` 文件里写结构、逻辑、样式 |

## 1.4 为什么选 Vue

- 模板接近 HTML，初学者好上手。
- 官方路由、状态管理、构建工具齐全。
- 中文资料多，国内公司使用广。
- 既能做小页面，也能做大型后台。

> [!note] 关于 Options API
> 老项目里可能看到 `data()`、`methods`、`computed` 这种写法（Options API）。
> **本笔记完全不讲它**，所有例子统一用组合式 API，避免你学混。

---

# 二、环境准备：从零跑起来

## 2.1 安装 Node.js

Vue 项目需要 Node.js（自带 npm）。

1. 打开 <https://nodejs.org/>，下载 **LTS** 版本（Node 24）。
2. 安装后打开终端，输入：

```bash
node -v
npm -v
```

看到版本号就成功：

```
v24.x.x
10.x.x
```

> [!warning] 版本太低
> Vite 8 需要 Node **20.19+ 或 22.12+**；Node 24 LTS 最稳。
> 如果公司电脑不能升级，用 nvm/fnm 管理多版本。

## 2.2 创建项目

在你想放项目的目录执行：
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

```bash
npm create vue@latest
```

<<<<<<< HEAD
按提示选择：

```
✔ Project name: my-vue-app
✔ Add TypeScript? … Yes
=======
它会问一串问题。**小白推荐这样选**：

```
✔ Project name: vue-demo
✔ Add TypeScript? … No        ← 先学 JS 版，降低难度
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
✔ Add JSX Support? … No
✔ Add Vue Router for Single Page Application development? … Yes
✔ Add Pinia for state management? … Yes
✔ Add Vitest for Unit Testing? … Yes
✔ Add an End-to-End Testing Solution? … No
✔ Add ESLint for code quality? … Yes
✔ Add Prettier for code formatting? … Yes
```

<<<<<<< HEAD
```bash
cd my-vue-app
=======
然后：

```bash
cd vue-demo
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
npm install
npm run dev
```

<<<<<<< HEAD
打开 `http://localhost:5173`。

> [!tip] 包管理器
> npm/pnpm/yarn 都行；团队统一即可。pnpm 安装快、省磁盘，国内可配镜像。

## 2.3 常用脚本

```bash
npm run dev        # 开发服务器（热更新）
npm run build      # 生产构建到 dist/
npm run preview    # 本地预览构建结果
npm run test:unit  # 单元测试
npm run lint       # ESLint
npm run format     # Prettier
```

## 2.4 Vite 是什么

Vite 是构建工具：

- 开发时用原生 ESM，启动快、热更新快。
- 生产用 Rollup 打包。
- 通过 `vite.config.ts` 配置别名、代理、插件。

```ts
// vite.config.ts
import { fileURLToPath, URL } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
})
```

---

# 三、项目结构与第一个组件

## 3.1 目录

```
my-vue-app/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── src/
    ├── main.ts            # 入口：createApp、挂载 router/pinia
    ├── App.vue            # 根组件
    ├── assets/            # 静态资源
    ├── components/        # 通用组件
    ├── views/             # 页面级组件
    ├── router/            # 路由
    ├── stores/            # Pinia
    ├── composables/       # 组合式函数
    ├── api/               # 接口封装
    └── types/             # TS 类型
```

## 3.2 main.ts

```ts
=======
终端会输出：

```
VITE v8.x  ready in 300 ms
➜  Local:   http://localhost:5173/
```

浏览器打开这个地址，看到 Vue 欢迎页就成功了。

> [!tip] 想用 TypeScript
> 重来一次，第二问选 `Yes` 即可。示例默认 JS，第 13 章会讲 TS 写法，两者不冲突。

## 2.3 常用命令

```bash
npm run dev        # 开发（改代码自动刷新）
npm run build      # 打包到 dist/
npm run preview    # 本地预览打包结果
npm run test:unit  # 单元测试
npm run lint       # 代码检查
npm run format     # 格式化
```

## 2.4 推荐编辑器

- **VS Code** + 插件：
  - Vue - Official（语法高亮、类型提示）
  - ESLint
  - Prettier
- 或 WebStorm（开箱即用）。

## 2.5 目录长什么样

```
vue-demo/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js          # 入口：创建应用、挂载路由/Pinia
    ├── App.vue          # 根组件
    ├── assets/          # 图片、全局样式
    ├── components/      # 可复用组件
    ├── views/           # 页面级组件
    ├── router/          # 路由配置
    └── stores/          # Pinia 状态
```

先不用管所有文件，接下来一个一个讲。

## 2.6 入口文件

```js
// src/main.js
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'
import './assets/main.css'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')
```

<<<<<<< HEAD
## 3.3 第一个 SFC

```vue
<!-- src/components/HelloWorld.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div class="hello">
    <h1>Hello Vue</h1>
    <p>count: {{ count }}</p>
    <button @click="count++">+1</button>
=======
- `createApp(App)`：用根组件创建应用。
- `app.use(...)`：安装插件（路由、状态管理）。
- `app.mount('#app')`：挂到 `index.html` 的 `<div id="app">` 上。

---

# 三、单文件组件与第一个页面

## 3.1 一个 `.vue` 文件的三部分

```vue
<script setup>
// 1. 逻辑：数据、函数、导入
</script>

<template>
  <!-- 2. 结构：页面长什么样 -->
</template>

<style scoped>
/* 3. 样式：只作用于当前组件 */
</style>
```

- `<script setup>`：Vue 3 组合式 API 的简写，**最推荐**。
- `<template>`：HTML 结构，只能有一个根元素（或者用多个根）。
- `<style scoped>`：样式加 `scoped` 后只影响当前组件。

## 3.2 第一个组件

新建 `src/components/Counter.vue`：

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div class="counter">
    <p>当前计数：{{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="reset">重置</button>
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
  </div>
</template>

<style scoped>
<<<<<<< HEAD
.hello {
  padding: 16px;
=======
.counter {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
}
</style>
```

<<<<<<< HEAD
要点：

- `<script setup>` 里的顶层变量/函数**自动暴露给模板**。
- `ref` 在模板里自动解包，不用写 `.value`；在 JS 里要写 `.value`。
- `<style scoped>` 只作用于当前组件。

## 3.4 根组件

```vue
<!-- src/App.vue -->
<script setup lang="ts">
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <header>
    <RouterLink to="/">首页</RouterLink>
    <RouterLink to="/about">关于</RouterLink>
  </header>

  <main>
    <RouterView />
  </main>
</template>
```

=======
在 `App.vue` 里用它：

```vue
<script setup>
import Counter from './components/Counter.vue'
</script>

<template>
  <h1>我的第一个 Vue 页面</h1>
  <Counter />
</template>
```

## 3.3 你必须先理解的 `.value`

```js
import { ref } from 'vue'

const count = ref(0)

console.log(count)        // RefImpl { value: 0 }
console.log(count.value)  // 0

count.value++             // 必须 .value
```

但在模板里，Vue 会自动帮你解包：

```vue
<!-- 这里不用写 .value -->
<p>{{ count }}</p>
```

> [!warning] 最常见的错误
> 在 JS 里写 `count++` 不会更新，因为 `count` 是一个 ref 对象；要写 `count.value++`。
> 在模板里写 `count.value` 反而会多此一举（虽然不报错）。

## 3.4 为什么用 `<script setup>`

- 顶层变量/函数自动暴露给模板，不用 `return`。
- 更少的样板代码。
- 更好的类型推断（配合 TS）。
- 官方推荐写法。

## 3.5 组件命名

- 文件名用 PascalCase：`UserCard.vue`。
- 模板里用 PascalCase 或 kebab-case 都可以：
  - `<UserCard />`
  - `<user-card />`
- 一个文件一个主组件；小组件可以放同一个文件，但不要嵌套定义组件。

>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
---

# 四、模板语法

<<<<<<< HEAD
## 4.1 插值

```vue
<template>
  <p>{{ message }}</p>
  <p>{{ count + 1 }}</p>
  <p>{{ user.name }}</p>
  <p>{{ ok ? '是' : '否' }}</p>
</template>
```

> [!warning] 插值里不要写复杂逻辑
> `{{ formatPrice(price) }}` 可以，但大段计算应放 `computed`；模板只负责展示。
=======
模板是 Vue 的「HTML 扩展」，用指令把数据绑到页面上。

## 4.1 插值：显示数据

```vue
<script setup>
import { ref } from 'vue'

const name = ref('张三')
const age = ref(18)
const price = ref(99.5)
</script>

<template>
  <p>姓名：{{ name }}</p>
  <p>年龄：{{ age }}</p>
  <p>价格：{{ price.toFixed(2) }}</p>
  <p>明年：{{ age + 1 }}</p>
  <p>是否成年：{{ age >= 18 ? '是' : '否' }}</p>
</template>
```

`{{ }}` 里可以写**表达式**（能算出值的东西），不能写语句：

```vue
<!-- ❌ 不能写 if/for -->
{{ if (age > 18) { ... } }}

<!-- ✅ 用三元 -->
{{ age > 18 ? '成年' : '未成年' }}
```

> [!tip] 模板里别写复杂逻辑
> 超过一个三元/两次运算，就抽成 `computed` 或函数，页面更好维护。
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

## 4.2 v-bind：绑定属性

```vue
<<<<<<< HEAD
<template>
  <img :src="imgUrl" :alt="title" />
  <a :href="link">链接</a>
  <button :disabled="loading">提交</button>

  <!-- 布尔属性 -->
  <input :disabled="isDisabled" />
</template>
```

`v-bind` 简写 `:`；绑定对象：

```vue
<div v-bind="attrs"></div>
```

## 4.3 条件渲染

```vue
<p v-if="score >= 90">优秀</p>
<p v-else-if="score >= 60">及格</p>
<p v-else>不及格</p>

<!-- v-show：只切换 display，不销毁 DOM -->
<p v-show="visible">Hello</p>
```

| | v-if | v-show |
|---|---|---|
| 是否渲染 DOM | 条件为假不渲染 | 始终渲染 |
| 切换开销 | 高（创建/销毁） | 低（改样式） |
| 适合 | 不常切换 | 频繁切换 |

> [!warning] v-if 与 v-for 不要放同一元素
> Vue 3 里 `v-if` 优先级高于 `v-for`，会拿不到循环变量。
> 用 `<template v-for>` 包一层，或在循环内层用 `v-if`。

## 4.4 列表渲染

```vue
<ul>
  <li v-for="item in items" :key="item.id">
    {{ item.name }}
  </li>
</ul>

<!-- 带下标 -->
<li v-for="(item, index) in items" :key="item.id">
  {{ index }} - {{ item.name }}
</li>

<!-- 对象 -->
<li v-for="(value, key) in user" :key="key">
  {{ key }}: {{ value }}
</li>
```

`key` 必须是**稳定唯一**的（优先 id，不要用 index 做可增删列表的 key）。

## 4.5 事件

```vue
<button @click="count++">+1</button>
<button @click="handleClick">点击</button>
<button @click="handleClick($event, 1)">带参</button>

<form @submit.prevent="onSubmit">...</form>
<input @keyup.enter="search" />
```

常用修饰符：

| 修饰符 | 作用 |
|---|---|
| `.prevent` | 阻止默认行为 |
| `.stop` | 阻止冒泡 |
| `.once` | 只触发一次 |
| `.self` | 只处理自身触发 |
| `.enter` / `.esc` | 按键 |
| `.native` | Vue 2 用；Vue 3 已移除 |

## 4.6 v-model：双向绑定

```vue
<input v-model="name" />
<textarea v-model="desc"></textarea>
<input type="checkbox" v-model="agree" />
<select v-model="city">...</select>

<!-- 修饰符 -->
<input v-model.trim="name" />
<input v-model.number="age" type="number" />
<input v-model.lazy="name" />
```

组件上的 `v-model` 见「组件通信」。

## 4.7 class 与 style

```vue
<div :class="{ active: isActive, 'text-danger': hasError }"></div>
<div :class="['base', isActive ? 'active' : '']"></div>
<div :style="{ color: textColor, fontSize: size + 'px' }"></div>
```

## 4.8 模板里不能做什么

- 不能访问 `window`（模板作用域只暴露组件状态）；用 `onMounted` 或方法。
- 不能写 `if/for` 语句，只能用指令。
- 不要写副作用（请求、改全局状态），放生命周期/事件里。
=======
<script setup>
import { ref } from 'vue'

const imgUrl = ref('/logo.png')
const link = ref('https://vuejs.org')
const disabled = ref(true)
const isActive = ref(true)
</script>

<template>
  <img :src="imgUrl" alt="logo" />
  <a :href="link" target="_blank" rel="noopener">Vue 官网</a>
  <button :disabled="disabled">提交</button>

  <!-- class 对象写法 -->
  <div :class="{ active: isActive, 'text-danger': false }">内容</div>

  <!-- class 数组写法 -->
  <div :class="['box', isActive ? 'active' : '']">内容</div>

  <!-- style 对象 -->
  <div :style="{ color: 'red', fontSize: '14px' }">红色文字</div>
</template>
```

- `v-bind:src` 简写 `:src`。
- 不加 `:` 是普通字符串；加了 `:` 才是 JS 表达式。

> [!warning] 常见错误
> `src="imgUrl"` 会显示字符串 `imgUrl`；要写 `:src="imgUrl"`。

## 4.3 条件渲染：v-if / v-show

```vue
<script setup>
import { ref } from 'vue'

const score = ref(78)
const visible = ref(true)
</script>

<template>
  <p v-if="score >= 90">优秀</p>
  <p v-else-if="score >= 60">及格</p>
  <p v-else>不及格</p>

  <p v-show="visible">这段文字用 v-show 控制</p>
  <button @click="visible = !visible">切换</button>
</template>
```

| | `v-if` | `v-show` |
|---|---|---|
| 原理 | 条件为假时**不渲染 DOM** | 始终渲染，切换 `display:none` |
| 初始开销 | 条件为假更省 | 总要渲染 |
| 切换开销 | 高（创建/销毁） | 低 |
| 适合 | 不常切换 | 频繁切换 |

> [!warning] v-if 和 v-for 不要放同一个元素
> Vue 3 里 `v-if` 优先级更高，会拿不到 `v-for` 的变量。
> 正确写法：外面套 `<template v-for>`，或者把 `v-if` 放到子元素。

```vue
<!-- ✅ -->
<template v-for="item in list" :key="item.id">
  <p v-if="item.done">{{ item.title }}</p>
</template>
```

## 4.4 列表渲染：v-for

```vue
<script setup>
import { ref } from 'vue'

const fruits = ref(['苹果', '香蕉', '橙子'])
const users = ref([
  { id: 1, name: '张三' },
  { id: 2, name: '李四' },
])
</script>

<template>
  <ul>
    <li v-for="(fruit, index) in fruits" :key="fruit">
      {{ index + 1 }}. {{ fruit }}
    </li>
  </ul>

  <ul>
    <li v-for="user in users" :key="user.id">
      {{ user.name }}
    </li>
  </ul>
</template>
```

- `v-for` 一定要配 `:key`。
- `key` 用稳定唯一的 id，不要用数组下标（增删会错位）。
- 可以遍历数组、对象、数字、字符串。

```vue
<!-- 对象 -->
<p v-for="(value, key) in user" :key="key">{{ key }}: {{ value }}</p>

<!-- 数字：1 到 5 -->
<p v-for="n in 5" :key="n">{{ n }}</p>
```

## 4.5 事件：v-on

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const keyword = ref('')

function add(step) {
  count.value += step
}

function onSearch() {
  console.log('搜索：', keyword.value)
}
</script>

<template>
  <button @click="count++">+1</button>
  <button @click="add(5)">+5</button>

  <input v-model="keyword" @keyup.enter="onSearch" />
  <button @click="onSearch">搜索</button>

  <form @submit.prevent="onSearch">
    <button type="submit">提交</button>
  </form>
</template>
```

- `@click` 是 `v-on:click` 的简写。
- `@click="add(5)"` 传参数。
- `@click="add"` 不传参，事件对象会自动传入。
- 修饰符：
  - `.prevent` 阻止默认行为
  - `.stop` 阻止冒泡
  - `.once` 只触发一次
  - `.self` 只处理自身
  - `.enter` / `.esc` 按键

> [!warning] `@click="add(5)"` 和 `@click="add"` 不一样
> 前者是调用，后者是传函数引用。不要写 `@click="add(5)"` 又在模板里期望事件对象。

## 4.6 双向绑定：v-model

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const agree = ref(false)
const city = ref('')
const hobbies = ref([])
</script>

<template>
  <input v-model="name" placeholder="姓名" />
  <p>你输入了：{{ name }}</p>

  <textarea v-model="name" />

  <label>
    <input type="checkbox" v-model="agree" />
    同意协议
  </label>

  <select v-model="city">
    <option value="">请选择</option>
    <option value="bj">北京</option>
    <option value="sh">上海</option>
  </select>

  <label><input type="checkbox" value="reading" v-model="hobbies" /> 阅读</label>
  <label><input type="checkbox" value="music" v-model="hobbies" /> 音乐</label>
</template>
```

修饰符：

```vue
<input v-model.trim="name" />          <!-- 去首尾空格 -->
<input v-model.number="age" type="number" />  <!-- 转数字 -->
<input v-model.lazy="name" />          <!-- change 时才同步 -->
```

> [!tip] v-model 本质
> `:value` + `@input` 的语法糖；组件上用它见「组件通信」一章。

## 4.7 模板引用：拿到 DOM

```vue
<script setup>
import { ref, onMounted } from 'vue'

const inputRef = ref(null)

onMounted(() => {
  inputRef.value?.focus()
})
</script>

<template>
  <input ref="inputRef" />
</template>
```

- `ref="inputRef"` 的名字要和 JS 变量一致。
- DOM 还没挂载时是 `null`，要在 `onMounted` 后使用。
- Vue 3.5+ 也可以用 `useTemplateRef('inputRef')`。

> [!warning] 不要用 DOM 做数据同步
> 输入框的值用 `v-model`；只有聚焦、滚动、测量尺寸等才需要模板引用。
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

---

# 五、响应式：ref、reactive、computed、watch

<<<<<<< HEAD
## 5.1 ref：基本类型/任意类型

```vue
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
const user = ref<{ name: string } | null>(null)

function inc() {
  count.value++          // JS 里要 .value
  user.value = { name: '张三' }
=======
## 5.1 为什么需要响应式

Vue 要知道「哪些数据被页面用了」，数据变时才能只更新相关部分。

```js
const count = ref(0)
```

`ref` 把普通值包成一个响应式对象；你改 `.value`，Vue 就能收到通知。

## 5.2 ref：最常用

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const name = ref('张三')
const user = ref({ name: '李四', age: 20 })
const list = ref([1, 2, 3])

function change() {
  count.value++
  name.value = '王五'
  user.value.age = 21
  list.value.push(4)
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
}
</script>

<template>
<<<<<<< HEAD
  <p>{{ count }}</p>      <!-- 模板自动解包 -->
</template>
```

## 5.2 reactive：对象

```ts
=======
  <p>{{ count }} {{ name }} {{ user.age }}</p>
  <button @click="change">修改</button>
</template>
```

要点：

- 基本类型、对象、数组都能用 `ref`。
- JS 里读写要 `.value`，模板里自动解包。
- 整体替换：`user.value = { name: '新' }`；改属性：`user.value.name = '新'`。
- 数组用 `push/pop/splice` 等会触发更新。

> [!warning] 为什么模板里不用 `.value`
> Vue 编译模板时自动解包顶层 ref。嵌套在对象/数组里的 ref 不会自动解包。

## 5.3 reactive：对象专用

```vue
<script setup>
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  user: { name: '张三' },
})

<<<<<<< HEAD
state.count++             // 不需要 .value
```

> [!warning] reactive 的坑
> - 只能用于对象/数组，不能用于基本类型。
> - **解构会丢响应式**：`const { count } = state` 后 `count` 只是普通值。
> - 需要解构用 `toRefs` / `toRef`。
> - 不要整个替换 `state = {...}`，会丢响应式；用 `Object.assign(state, newObj)`。

```ts
import { reactive, toRefs } from 'vue'

const state = reactive({ count: 0, name: 'a' })
const { count, name } = toRefs(state)   // 仍是 ref
```

## 5.3 ref vs reactive

| | ref | reactive |
|---|---|---|
| 类型 | 任意 | 对象/数组 |
| 访问 | `.value` | 直接属性 |
| 替换整体 | 可以 | 不建议 |
| 模板 | 自动解包 | 直接使用 |
| 推荐 | **默认用 ref** | 表单/复杂对象 |

> [!tip] 统一用 ref 最省心
> 团队规范常用 `ref` + `toRefs`，避免 reactive 解构丢响应式的问题。

## 5.4 computed：派生状态

```ts
=======
function inc() {
  state.count++
}
</script>

<template>
  <p>{{ state.count }}</p>
  <button @click="inc">+1</button>
</template>
```

`reactive` 的坑：

```js
const state = reactive({ count: 0 })

// ❌ 解构会丢失响应式
const { count } = state

// ✅ 用 toRefs
import { toRefs } from 'vue'
const { count } = toRefs(state)
```

```js
// ❌ 整体替换会失去响应式
state = reactive({ count: 1 })

// ✅ 改属性
state.count = 1
```

> [!warning] 新手建议
> **默认用 `ref`**，需要管理一组表单字段时再用 `reactive`。
> 不要混着用导致自己都分不清。

## 5.4 ref vs reactive

| | ref | reactive |
|---|---|---|
| 支持类型 | 任意 | 对象/数组 |
| JS 访问 | `.value` | 直接属性 |
| 整体替换 | ✅ | ❌ 不推荐 |
| 模板解包 | ✅ | 直接使用 |
| 解构 | 本身是 ref | 需要 `toRefs` |

## 5.5 computed：派生数据

```vue
<script setup>
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
import { ref, computed } from 'vue'

const price = ref(100)
const count = ref(2)

const total = computed(() => price.value * count.value)
<<<<<<< HEAD

// 可写 computed
const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (v: string) => {
    const [f, l] = v.split(' ')
    firstName.value = f
    lastName.value = l
=======
const totalText = computed(() => `合计：¥${total.value.toFixed(2)}`)
</script>

<template>
  <p>{{ totalText }}</p>
</template>
```

- 有缓存：依赖不变不会重复计算。
- 不要在里面发请求、改数据（副作用）。
- 可写 computed：

```js
const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (value) => {
    const [first, last] = value.split(' ')
    firstName.value = first
    lastName.value = last
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
  },
})
```

<<<<<<< HEAD
- 有缓存：依赖不变不重新计算。
- 不要在里面做副作用（请求、改状态）。

## 5.5 watch

```ts
import { ref, watch } from 'vue'

const keyword = ref('')

watch(keyword, (newVal, oldVal) => {
  console.log(newVal, oldVal)
})

// 监听多个
watch([firstName, lastName], ([f, l]) => { ... })

// 监听对象属性（getter）
watch(() => user.value.name, (name) => { ... })

// 深度监听
watch(user, (u) => { ... }, { deep: true })

// 立即执行
watch(keyword, (v) => search(v), { immediate: true })

// 只执行一次
watch(keyword, () => { ... }, { once: true })
```

## 5.6 watchEffect

```ts
import { watchEffect } from 'vue'

watchEffect(() => {
  // 自动收集依赖
  console.log(keyword.value)
})
```

- 自动追踪依赖，适合「依赖多个值、逻辑简单」的场景。
- 默认立即执行。
- 需要旧值/精确控制时用 `watch`。

## 5.7 其他响应式 API

| API | 用途 |
|---|---|
| `shallowRef` | 只追踪 `.value` 替换，不深度追踪 |
| `shallowReactive` | 只追踪第一层 |
| `readonly` | 只读代理 |
| `markRaw` | 标记对象不转响应式（如第三方实例） |
| `toRaw` | 取原始对象 |
| `triggerRef` | 手动触发 shallowRef 更新 |

> [!warning] 大对象/图表实例
> ECharts、地图、WebGL 实例不要放进 `ref` 深监听，用 `shallowRef` + `markRaw`。

## 5.8 生命周期

```ts
import { onMounted, onUnmounted, onUpdated } from 'vue'

onMounted(() => {
  // DOM 已挂载，可以初始化图表、加事件监听
})

onUnmounted(() => {
  // 清理定时器、事件监听、WebSocket
})
```

| 组合式 API | 选项式 | 时机 |
|---|---|---|
| `onBeforeMount` | beforeMount | 挂载前 |
| `onMounted` | mounted | 挂载后 |
| `onBeforeUpdate` | beforeUpdate | 更新前 |
| `onUpdated` | updated | 更新后 |
| `onBeforeUnmount` | beforeUnmount | 卸载前 |
| `onUnmounted` | unmounted | 卸载后 |
| `onActivated` / `onDeactivated` | activated/deactivated | keep-alive |
| `onErrorCaptured` | errorCaptured | 捕获子组件错误 |

> [!tip] 清理很重要
> `setInterval`、`addEventListener`、WebSocket、ResizeObserver 都要在 `onUnmounted` 清理，否则内存泄漏。
=======
## 5.6 watch：监听变化

```vue
<script setup>
import { ref, watch } from 'vue'

const keyword = ref('')
const user = ref({ name: '张三', age: 20 })

// 监听一个 ref
watch(keyword, (newValue, oldValue) => {
  console.log('关键词变了', oldValue, '→', newValue)
})

// 监听对象的某个属性
watch(() => user.value.name, (name) => {
  console.log('名字变了', name)
})

// 深度监听整个对象
watch(user, (newUser) => {
  console.log('用户变了', newUser)
}, { deep: true })

// 立即执行一次
watch(keyword, (value) => {
  console.log('立即执行', value)
}, { immediate: true })
</script>
```

常用选项：

| 选项 | 作用 |
|---|---|
| `immediate: true` | 立即执行一次 |
| `deep: true` | 深度监听对象内部 |
| `once: true` | 只触发一次（3.4+） |
| `flush: 'post'` | DOM 更新后执行 |

清理副作用：

```js
watch(keyword, (value, oldValue, onCleanup) => {
  const timer = setTimeout(() => search(value), 300)
  onCleanup(() => clearTimeout(timer))
})
```

## 5.7 watchEffect

```js
import { watchEffect } from 'vue'

watchEffect(() => {
  console.log('keyword 变了：', keyword.value)
})
```

- 自动收集依赖，不用手写监听源。
- 默认立即执行。
- 适合简单副作用；需要旧值/精确控制时用 `watch`。

## 5.8 nextTick：等 DOM 更新

```js
import { ref, nextTick } from 'vue'

const list = ref([])
const listRef = ref(null)

async function add() {
  list.value.push('新项目')
  await nextTick()          // 等 Vue 把 DOM 更新完
  listRef.value?.scrollTo({ top: 99999 })
}
```

> [!warning] 改完数据立刻读 DOM
> 会拿到旧 DOM；需要 `await nextTick()`。

## 5.9 小练习：搜索过滤

```vue
<script setup>
import { ref, computed } from 'vue'

const keyword = ref('')
const users = ref([
  { id: 1, name: '张三' },
  { id: 2, name: '李四' },
  { id: 3, name: '张伟' },
])

const filtered = computed(() =>
  users.value.filter(user => user.name.includes(keyword.value))
)
</script>

<template>
  <input v-model="keyword" placeholder="搜索姓名" />
  <p>共 {{ filtered.length }} 人</p>
  <ul>
    <li v-for="user in filtered" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

## 5.10 响应式常见错误

| 错误 | 现象 | 正确做法 |
|---|---|---|
| `count++` | 页面不变 | `count.value++` |
| 解构 `reactive` | 页面不变 | `toRefs` |
| 解构 Pinia store | 页面不变 | `storeToRefs` |
| 整体替换 `reactive` | 丢失响应式 | 改属性 |
| `computed` 里发请求 | 重复请求/难排查 | 放 `watch`/事件 |
| `watch` 漏依赖 | 读到旧值 | 补依赖或用 getter |
| 改完数据马上读 DOM | 旧值 | `await nextTick()` |
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

---

# 六、组件通信

<<<<<<< HEAD
## 6.1 props：父传子

```vue
<!-- UserCard.vue -->
=======
组件是 Vue 的积木。父组件把数据传下去（props），子组件把事件传上来（emits）。

## 6.1 创建并使用组件

`src/components/UserCard.vue`：

```vue
<script setup>
const props = defineProps({
  name: {
    type: String,
    required: true,
  },
  age: {
    type: Number,
    default: 0,
  },
})
</script>

<template>
  <article class="card">
    <h3>{{ props.name }}</h3>
    <p>年龄：{{ props.age }}</p>
  </article>
</template>

<style scoped>
.card {
  padding: 12px;
  border: 1px solid #eee;
  border-radius: 8px;
}
</style>
```

父组件：

```vue
<script setup>
import UserCard from './components/UserCard.vue'
</script>

<template>
  <UserCard name="张三" :age="18" />
</template>
```

- 静态字符串：`name="张三"`。
- 动态值：`:age="18"`（`:` 表示 JS 表达式）。
- `<script setup>` 中导入组件后可直接用，不用注册。

## 6.2 props 详解

```js
const props = defineProps({
  // 基础类型
  title: String,

  // 多个类型
  id: [String, Number],

  // 必填
  name: {
    type: String,
    required: true,
  },

  // 默认值
  count: {
    type: Number,
    default: 0,
  },

  // 对象/数组默认值必须用函数
  tags: {
    type: Array,
    default: () => [],
  },

  // 自定义校验
  status: {
    type: String,
    validator: value => ['active', 'disabled'].includes(value),
  },
})
```

> [!warning] props 是只读的
> 子组件不能写 `props.name = 'x'`；需要改就 `emit` 事件让父组件改。
> 这叫「单向数据流」，能让数据变化可追踪。

## 6.3 emits：子传父

子组件 `SearchBox.vue`：

```vue
<script setup>
import { ref } from 'vue'

const keyword = ref('')
const emit = defineEmits(['search', 'clear'])

function onSearch() {
  emit('search', keyword.value)
}

function onClear() {
  keyword.value = ''
  emit('clear')
}
</script>

<template>
  <div>
    <input v-model="keyword" @keyup.enter="onSearch" />
    <button @click="onSearch">搜索</button>
    <button @click="onClear">清空</button>
  </div>
</template>
```

父组件：

```vue
<script setup>
import { ref } from 'vue'
import SearchBox from './components/SearchBox.vue'

const keyword = ref('')

function handleSearch(value) {
  keyword.value = value
}
</script>

<template>
  <SearchBox @search="handleSearch" @clear="keyword = ''" />
  <p>搜索：{{ keyword }}</p>
</template>
```

事件名建议用 kebab-case（模板里 `@search`）。

## 6.4 组件上的 v-model

Vue 3.4+ 用 `defineModel` 最简：

```vue
<!-- MyInput.vue -->
<script setup>
const model = defineModel({
  type: String,
  default: '',
})
</script>

<template>
  <input v-model="model" />
</template>
```

父组件：

```vue
<MyInput v-model="name" />
```

多个 v-model：

```vue
<!-- UserForm.vue -->
<script setup>
const firstName = defineModel('firstName', { type: String })
const lastName = defineModel('lastName', { type: String })
</script>

<template>
  <input v-model="firstName" />
  <input v-model="lastName" />
</template>
```

```vue
<UserForm v-model:first-name="first" v-model:last-name="last" />
```

> [!tip] v-model 的本质
> `v-model="name"` ≈ `:model-value="name"` + `@update:model-value="name = $event"`。
> `defineModel` 帮你声明并自动处理这个协议。

## 6.5 插槽 slots

子组件 `BaseCard.vue`：

```vue
<template>
  <div class="card">
    <header>
      <slot name="header">默认标题</slot>
    </header>

    <main>
      <slot />  <!-- 默认插槽 -->
    </main>

    <footer>
      <slot name="footer" :year="2026" />
    </footer>
  </div>
</template>
```

父组件：

```vue
<BaseCard>
  <template #header>
    <h2>用户信息</h2>
  </template>

  <p>这里是卡片内容</p>

  <template #footer="{ year }">
    <small>© {{ year }}</small>
  </template>
</BaseCard>
```

- `#header` 是 `v-slot:header` 的简写。
- 作用域插槽：子组件通过 `:year="2026"` 把数据传给插槽内容。
- 默认插槽不写名字，直接放内容。

## 6.6 provide / inject：跨层级

祖先组件：

```vue
<script setup>
import { provide, ref } from 'vue'

const theme = ref('light')
provide('theme', theme)
</script>
```

后代组件：

```vue
<script setup>
import { inject } from 'vue'

const theme = inject('theme')
</script>

<template>
  <p>当前主题：{{ theme }}</p>
</template>
```

- 适合主题、当前用户、i18n 等跨多层数据。
- key 建议用 Symbol 防止冲突。
- 复杂全局状态用 Pinia，不要什么都 provide。

```js
// keys.js
export const themeKey = Symbol('theme')
```

## 6.7 动态组件与 KeepAlive

```vue
<script setup>
import { shallowRef } from 'vue'
import TabA from './TabA.vue'
import TabB from './TabB.vue'

const current = shallowRef(TabA)
</script>

<template>
  <button @click="current = TabA">A</button>
  <button @click="current = TabB">B</button>

  <KeepAlive>
    <component :is="current" />
  </KeepAlive>
</template>
```

- `:is` 切换组件。
- `KeepAlive` 缓存组件实例（切回来不重新创建）。
- 被缓存的组件会用 `onActivated/onDeactivated`。

## 6.8 Teleport：传送到 body

```vue
<template>
  <button @click="open = true">打开弹窗</button>

  <Teleport to="body">
    <div v-if="open" class="modal">
      <div class="modal__content">
        弹窗内容
        <button @click="open = false">关闭</button>
      </div>
    </div>
  </Teleport>
</template>
```

解决弹窗被父级 `overflow:hidden`/`transform` 裁剪的问题。

## 6.9 组件拆分建议

- 页面级组件放 `views/`，可复用组件放 `components/`。
- 一个组件只做一件事；超过 300 行考虑拆。
- props 少而清晰；事件名用动词（`submit`、`change`）。
- 不要在组件里直接发请求 + 处理所有业务；抽 API/组合式函数。

---

# 七、生命周期

组合式 API 用 `onXxx` 注册生命周期钩子。

## 7.1 常用钩子

| 钩子 | 时机 | 常见用途 |
|---|---|---|
| `onMounted` | DOM 挂载完成 | 发请求、初始化图表、聚焦 |
| `onUnmounted` | 组件卸载 | 清定时器、移除监听、断连接 |
| `onUpdated` | 组件更新后 | 少用（读更新后的 DOM） |
| `onActivated` | KeepAlive 激活 | 刷新数据 |
| `onDeactivated` | KeepAlive 失活 | 暂停轮询 |
| `onErrorCaptured` | 捕获子组件错误 | 上报/兜底 |

```vue
<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const count = ref(0)
let timer

onMounted(() => {
  console.log('组件挂载了')
  timer = setInterval(() => {
    count.value++
  }, 1000)
})

onUnmounted(() => {
  console.log('组件卸载了')
  clearInterval(timer)
})
</script>
```

> [!warning] 清理非常重要
> 定时器、`addEventListener`、WebSocket、ResizeObserver 都要在 `onUnmounted` 里清理，否则会内存泄漏/报错。

## 7.2 生命周期的执行顺序

```
setup()
  ↓
onBeforeMount
  ↓
DOM 挂载
  ↓
onMounted
  ↓
数据变化 → onBeforeUpdate → DOM 更新 → onUpdated
  ↓
onBeforeUnmount
  ↓
onUnmounted
```

- `setup` 在组件创建时执行，此时还没有 DOM。
- 需要 DOM 的操作放 `onMounted`。

## 7.3 小例子：时钟

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const now = ref(new Date())
let timer

onMounted(() => {
  timer = setInterval(() => {
    now.value = new Date()
  }, 1000)
})

onUnmounted(() => clearInterval(timer))
</script>

<template>
  <p>{{ now.toLocaleTimeString() }}</p>
</template>
```

---

# 八、组合式函数（Composables）

组合式函数 = 把「响应式逻辑」抽成可复用的 `useXxx` 函数。

## 8.1 useMouse

```js
// src/composables/useMouse.js
import { onMounted, onUnmounted, ref } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(event) {
    x.value = event.pageX
    y.value = event.pageY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}
```

```vue
<script setup>
import { useMouse } from '@/composables/useMouse'
const { x, y } = useMouse()
</script>

<template>鼠标位置：{{ x }}, {{ y }}</template>
```

## 8.2 useFetch（带 loading/error/取消）

```js
// src/composables/useFetch.js
import { ref, watch } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const loading = ref(false)
  const error = ref(null)

  let controller

  async function load() {
    controller?.abort()
    controller = new AbortController()

    loading.value = true
    error.value = null

    try {
      const res = await fetch(url.value, { signal: controller.signal })
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      data.value = await res.json()
    } catch (e) {
      if (e.name !== 'AbortError') error.value = e
    } finally {
      loading.value = false
    }
  }

  watch(url, load, { immediate: true })

  return { data, loading, error, reload: load }
}
```

```vue
<script setup>
import { ref } from 'vue'
import { useFetch } from '@/composables/useFetch'

const url = ref('/api/users')
const { data, loading, error, reload } = useFetch(url)
</script>

<template>
  <p v-if="loading">加载中...</p>
  <p v-else-if="error">出错了：{{ error.message }}</p>
  <ul v-else>
    <li v-for="user in data" :key="user.id">{{ user.name }}</li>
  </ul>
  <button @click="reload">刷新</button>
</template>
```

## 8.3 useLocalStorage

```js
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  const value = ref(defaultValue)

  const raw = localStorage.getItem(key)
  if (raw !== null) {
    try {
      value.value = JSON.parse(raw)
    } catch {
      // 忽略坏数据
    }
  }

  watch(value, v => {
    localStorage.setItem(key, JSON.stringify(v))
  }, { deep: true })

  return value
}
```

## 8.4 useDebounce

```js
import { ref, watch } from 'vue'

export function useDebounce(source, delay = 300) {
  const debounced = ref(source.value)

  let timer
  watch(source, value => {
    clearTimeout(timer)
    timer = setTimeout(() => {
      debounced.value = value
    }, delay)
  })

  return debounced
}
```

## 8.5 规则

- 名字以 `use` 开头。
- 内部可以调用生命周期、其他组合式函数。
- 返回 ref/函数，不要返回普通值（会丢响应式）。
- 不要在组合式函数顶层做「只在特定页面才该做」的副作用，用参数控制。

---

# 九、Vue Router 路由

## 9.1 路由是什么

单页应用（SPA）只有一张 HTML，页面切换靠 JS 改 URL + 渲染不同组件。

```
/            → HomeView
/users/1     → UserView
/about       → AboutView
```

## 9.2 配置

`src/router/index.js`：

```js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '@/views/HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: HomeView,
    },
    {
      path: '/users/:id',
      name: 'user',
      component: () => import('@/views/UserView.vue'),
      props: true,
    },
    {
      path: '/about',
      name: 'about',
      component: () => import('@/views/AboutView.vue'),
    },
    {
      path: '/:pathMatch(.*)*',
      name: 'not-found',
      component: () => import('@/views/NotFoundView.vue'),
    },
  ],
  scrollBehavior() {
    return { top: 0 }
  },
})

export default router
```

- `createWebHistory`：干净的 URL（没有 `#`），需要服务器 fallback。
- `createWebHashHistory`：URL 带 `#`，部署简单。
- 懒加载 `() => import(...)`：按需加载页面。

## 9.3 在页面里用

`App.vue`：

```vue
<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <nav>
    <RouterLink to="/">首页</RouterLink>
    <RouterLink to="/about">关于</RouterLink>
    <RouterLink :to="{ name: 'user', params: { id: 1 } }">用户 1</RouterLink>
  </nav>

  <RouterView />
</template>
```

页面 `UserView.vue`：

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
const id = route.params.id
</script>

<template>
  <h1>用户详情：{{ id }}</h1>
</template>
```

如果路由配置了 `props: true`，也可以：

```vue
<script setup>
const props = defineProps({
  id: String,
})
</script>

<template>
  <h1>用户 {{ props.id }}</h1>
</template>
```

## 9.4 编程式跳转

```js
import { useRouter } from 'vue-router'

const router = useRouter()

router.push('/users/1')
router.push({ name: 'user', params: { id: 1 } })
router.replace('/login')
router.back()
```

## 9.5 query 参数

```js
// 跳转：/search?keyword=vue&page=2
router.push({ path: '/search', query: { keyword: 'vue', page: 2 } })

// 读取
const route = useRoute()
route.query.keyword
route.query.page
```

## 9.6 嵌套路由

```js
{
  path: '/admin',
  component: () => import('@/views/admin/AdminLayout.vue'),
  children: [
    { path: '', redirect: 'dashboard' },
    { path: 'dashboard', component: () => import('@/views/admin/Dashboard.vue') },
    { path: 'users', component: () => import('@/views/admin/Users.vue') },
  ],
}
```

`AdminLayout.vue` 里放 `<RouterView />` 显示子页面。

## 9.7 路由守卫：登录校验

```js
router.beforeEach((to) => {
  const token = localStorage.getItem('token')

  if (to.meta.requiresAuth && !token) {
    return {
      name: 'login',
      query: { redirect: to.fullPath },
    }
  }
})
```

```js
{
  path: '/admin',
  component: AdminLayout,
  meta: { requiresAuth: true },
}
```

> [!warning] 守卫里不要做重活
> 不要每次跳转都请求用户信息；登录态从本地/Pinia 读，必要时只校验一次。

## 9.8 路由懒加载

```js
component: () => import('@/views/UserView.vue')
```

每个页面单独打包，首屏更小。

---

# 十、Pinia 状态管理

## 10.1 什么时候需要

多个页面/组件共享的数据：

- 当前登录用户
- 权限
- 主题
- 购物车
- 全局配置

局部数据用 `ref` 就够了，不要什么都塞 Pinia。

## 10.2 定义一个 Store

```js
// src/stores/user.js
import { defineStore } from 'pinia'
import { computed, ref } from 'vue'

export const useUserStore = defineStore('user', () => {
  // state
  const token = ref(localStorage.getItem('token') || '')
  const profile = ref(null)

  // getters
  const isLoggedIn = computed(() => Boolean(token.value))
  const displayName = computed(() => profile.value?.name || '未登录')

  // actions
  function setToken(value) {
    token.value = value
    localStorage.setItem('token', value)
  }

  async function fetchProfile() {
    if (!token.value) return
    const res = await fetch('/api/me', {
      headers: { Authorization: `Bearer ${token.value}` },
    })
    if (!res.ok) throw new Error('获取用户失败')
    profile.value = await res.json()
  }

  function logout() {
    token.value = ''
    profile.value = null
    localStorage.removeItem('token')
  }

  return {
    token,
    profile,
    isLoggedIn,
    displayName,
    setToken,
    fetchProfile,
    logout,
  }
})
```

## 10.3 在组件里用

```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// 解构 state/getter 必须用 storeToRefs，否则丢响应式
const { isLoggedIn, displayName } = storeToRefs(userStore)

// action 可以直接解构
const { logout } = userStore
</script>

<template>
  <p v-if="isLoggedIn">欢迎，{{ displayName }}</p>
  <button v-if="isLoggedIn" @click="logout">退出</button>
</template>
```

> [!warning] 解构 store 的坑
> `const { isLoggedIn } = userStore` 会得到普通布尔值，不响应。
> 用 `storeToRefs`。

## 10.4 持久化

```bash
npm install pinia-plugin-persistedstate
```

```js
// main.js
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
app.use(pinia)
```

```js
export const useUserStore = defineStore('user', () => {
  // ...
}, {
  persist: {
    pick: ['token'],
  },
})
```

> [!warning] 不要持久化敏感信息
> token 可以放 HttpOnly Cookie 更安全；至少不要持久化密码。

---

# 十一、请求后端：fetch 与 Axios

## 11.1 原生 fetch

```js
async function getUsers() {
  const res = await fetch('/api/users')
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json()
}

async function createUser(data) {
  const res = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  })
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json()
}
```

> [!warning] fetch 不会因 404/500 抛错
> 必须检查 `res.ok`，否则会把错误响应当成成功。

## 11.2 Axios（推荐）

```bash
npm install axios
```

```js
// src/api/http.js
import axios from 'axios'

export const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE || '/api',
  timeout: 10000,
})

// 请求拦截：带 token
http.interceptors.request.use(config => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// 响应拦截：统一错误
http.interceptors.response.use(
  response => response.data,
  error => {
    if (error.response?.status === 401) {
      // 跳登录
    }
    return Promise.reject(error)
  },
)
```

```js
// src/api/user.js
import { http } from './http'

export function getUsers(params) {
  return http.get('/users', { params })
}

export function getUser(id) {
  return http.get(`/users/${id}`)
}

export function createUser(data) {
  return http.post('/users', data)
}
```

## 11.3 环境变量

`.env.development`：

```
VITE_API_BASE=/api
```

`.env.production`：

```
VITE_API_BASE=https://api.example.com
```

只有 `VITE_` 开头的变量会暴露给浏览器；**密钥不要放前端**。

## 11.4 开发代理

`vite.config.js`：

```js
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
})
```

前端请求 `/api/users`，Vite 转发到后端，避免开发期跨域。

## 11.5 loading / error 模板

```vue
<script setup>
import { ref, onMounted } from 'vue'
import { getUsers } from '@/api/user'

const users = ref([])
const loading = ref(false)
const error = ref('')

async function load() {
  loading.value = true
  error.value = ''
  try {
    users.value = await getUsers()
  } catch (e) {
    error.value = e.message || '加载失败'
  } finally {
    loading.value = false
  }
}

onMounted(load)
</script>

<template>
  <p v-if="loading">加载中...</p>
  <p v-else-if="error">{{ error }}</p>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

## 11.6 取消请求

```js
const controller = new AbortController()

fetch('/api/search', { signal: controller.signal })

// 组件卸载/新请求前
controller.abort()
```

搜索框场景很重要：旧请求后返回会覆盖新结果。

---

# 十二、表单与校验

## 12.1 基础表单

```vue
<script setup>
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  email: '',
  age: 18,
})

const errors = reactive({})
const submitting = ref(false)

function validate() {
  errors.name = form.name.trim() ? '' : '姓名不能为空'
  errors.email = /^[^@]+@[^@]+\.[^@]+$/.test(form.email)
    ? ''
    : '邮箱格式不正确'
  errors.age = form.age >= 1 && form.age <= 120 ? '' : '年龄不合法'

  return !errors.name && !errors.email && !errors.age
}

async function onSubmit() {
  if (!validate()) return

  submitting.value = true
  try {
    await fetch('/api/users', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form),
    })
    alert('提交成功')
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <label>
      姓名
      <input v-model.trim="form.name" />
      <span v-if="errors.name" class="error">{{ errors.name }}</span>
    </label>

    <label>
      邮箱
      <input v-model.trim="form.email" type="email" />
      <span v-if="errors.email" class="error">{{ errors.email }}</span>
    </label>

    <label>
      年龄
      <input v-model.number="form.age" type="number" />
      <span v-if="errors.age" class="error">{{ errors.age }}</span>
    </label>

    <button type="submit" :disabled="submitting">
      {{ submitting ? '提交中...' : '提交' }}
    </button>
  </form>
</template>
```

## 12.2 校验时机

- 提交时校验：简单，适合小表单。
- 失焦校验：`@blur`。
- 输入即时校验：`watch` / `computed`，注意别太吵。

> [!tip] 复杂表单用库
> Element Plus 的 `el-form` 自带 rules；或 `vee-validate` + `zod`。
> 但先手写一遍，理解「状态 + 错误信息 + 提交」的套路。

## 12.3 重置表单

```js
function reset() {
  form.name = ''
  form.email = ''
  form.age = 18
  Object.keys(errors).forEach(key => delete errors[key])
}
```

## 12.4 前端校验不是安全

后端必须重新校验；前端校验只是提升体验。

---

# 十三、Vue + TypeScript（可选）

先用 JS 把上面的例子写熟，再回来加类型。Vue 对 TS 支持很好，但类型不是学 Vue 的前置。

## 13.1 创建 TS 项目

`npm create vue@latest` 时选 **TypeScript: Yes**，会生成 `tsconfig.json`、`env.d.ts`，并把文件改成 `.ts`。

## 13.2 props 类型

```vue
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
<script setup lang="ts">
interface Props {
  name: string
  age?: number
  tags?: string[]
}

const props = withDefaults(defineProps<Props>(), {
  age: 0,
  tags: () => [],
})
</script>

<template>
<<<<<<< HEAD
  <div>
    <h3>{{ props.name }}</h3>
    <p v-if="props.age > 0">年龄：{{ props.age }}</p>
    <span v-for="tag in props.tags" :key="tag">{{ tag }}</span>
  </div>
</template>
```

```vue
<!-- 父组件 -->
<UserCard name="张三" :age="18" :tags="['VIP']" />
```

要点：

- props 是**只读**的，子组件不能直接改；需要改就 emit 事件让父组件改。
- `withDefaults` 给可选 props 默认值；数组/对象默认值要用工厂函数。
- 命名：模板用 kebab-case（`:user-name`），JS 用 camelCase。

## 6.2 emits：子传父

```vue
<!-- SearchBox.vue -->
=======
  <p>{{ props.name }} {{ props.age }}</p>
</template>
```

## 13.3 emits 类型

```vue
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
<script setup lang="ts">
const emit = defineEmits<{
  (e: 'search', keyword: string): void
  (e: 'clear'): void
}>()

<<<<<<< HEAD
function onInput(e: Event) {
  const value = (e.target as HTMLInputElement).value
  emit('search', value)
}
</script>

<template>
  <input @input="onInput" />
  <button @click="emit('clear')">清空</button>
</template>
```

```vue
<!-- 父组件 -->
<SearchBox @search="onSearch" @clear="keyword = ''" />
```

## 6.3 v-model：组件双向绑定

Vue 3.4+ 用 `defineModel`：

```vue
<!-- MyInput.vue -->
<script setup lang="ts">
const model = defineModel<string>({ default: '' })
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<!-- 父组件 -->
<MyInput v-model="name" />
```

多个 v-model：

```vue
<!-- UserForm.vue -->
<script setup lang="ts">
const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
</script>

<template>
  <input v-model="firstName" />
  <input v-model="lastName" />
</template>
```

```vue
<UserForm v-model:first-name="first" v-model:last-name="last" />
```

> [!warning] 不要直接修改 props
> `props.name = 'x'` 会警告且破坏单向数据流；用 `emit` 或 `defineModel`。

## 6.4 插槽 slots

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <header>
      <slot name="header">默认标题</slot>
    </header>
    <main>
      <slot />              <!-- 默认插槽 -->
    </main>
    <footer>
      <slot name="footer" :year="2026" />
    </footer>
  </div>
</template>
```

```vue
<!-- 父组件 -->
<Card>
  <template #header>
    <h2>用户信息</h2>
  </template>

  <p>这里是内容</p>

  <template #footer="{ year }">
    <small>© {{ year }}</small>
  </template>
</Card>
```

- 具名插槽 `#name`。
- 作用域插槽：子组件通过 `:prop` 把数据传给插槽内容。
- 默认插槽直接写内容。

## 6.5 provide / inject：跨层级

```ts
// 祖先
import { provide, ref } from 'vue'
const theme = ref<'light' | 'dark'>('light')
provide('theme', theme)

// 后代
import { inject, type Ref } from 'vue'
const theme = inject<Ref<'light' | 'dark'>>('theme')
```

- 适合主题、用户信息、国际化等「跨多层」数据。
- 用 Symbol 做 key 避免冲突；复杂全局状态用 Pinia。

## 6.6 动态组件与 keep-alive

```vue
<script setup lang="ts">
import { shallowRef } from 'vue'
import TabA from './TabA.vue'
import TabB from './TabB.vue'

const current = shallowRef(TabA)
</script>

<template>
  <component :is="current" />
</template>
```

```vue
<KeepAlive>
  <component :is="current" />
</KeepAlive>
```

`keep-alive` 缓存组件实例，配合 `onActivated/onDeactivated`。

## 6.7 组件注册

- `<script setup>` 中导入的组件**自动可用**，不用注册。
- 全局组件：`app.component('MyButton', MyButton)`（少用，影响 tree-shaking）。

---

# 七、组合式函数（Composables）

把可复用的响应式逻辑抽成 `useXxx` 函数。

## 7.1 useMouse

```ts
// src/composables/useMouse.ts
import { onMounted, onUnmounted, ref } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(e: MouseEvent) {
    x.value = e.pageX
    y.value = e.pageY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}
```

```vue
<script setup lang="ts">
import { useMouse } from '@/composables/useMouse'
const { x, y } = useMouse()
</script>

<template>鼠标：{{ x }}, {{ y }}</template>
```

## 7.2 useFetch（带取消）

```ts
import { ref, watch, type Ref } from 'vue'

export function useFetch<T>(url: Ref<string>) {
  const data = ref<T | null>(null)
  const loading = ref(false)
  const error = ref<Error | null>(null)

  let controller: AbortController | null = null

  async function load() {
    controller?.abort()
    controller = new AbortController()

    loading.value = true
    error.value = null
    try {
      const res = await fetch(url.value, { signal: controller.signal })
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      data.value = await res.json()
    } catch (e) {
      if ((e as Error).name !== 'AbortError') error.value = e as Error
    } finally {
      loading.value = false
    }
  }

  watch(url, load, { immediate: true })
  return { data, loading, error, reload: load }
}
```

> [!tip] 组合式函数约定
> 名字 `useXxx`；内部可以用生命周期；返回 ref/函数；不要在顶层做副作用（要在 mounted 或 watch 里）。

---

# 八、Vue Router

## 8.1 安装与配置

```bash
npm install vue-router@4
```

```ts
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '@/views/HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    {
      path: '/users/:id',
      name: 'user',
      component: () => import('@/views/UserView.vue'),  // 懒加载
      props: true,
    },
    {
      path: '/admin',
      component: () => import('@/views/AdminView.vue'),
      meta: { requiresAuth: true },
    },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: () => import('@/views/NotFound.vue') },
  ],
  scrollBehavior() {
    return { top: 0 }
  },
})

export default router
```

## 8.2 使用

```vue
<RouterLink to="/">首页</RouterLink>
<RouterLink :to="{ name: 'user', params: { id: 1 } }">用户</RouterLink>

<RouterView />
```

```ts
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

route.params.id
route.query.page
router.push('/users/1')
router.replace({ name: 'home' })
router.back()
```

## 8.3 嵌套路由

```ts
{
  path: '/settings',
  component: SettingsLayout,
  children: [
    { path: '', redirect: 'profile' },
    { path: 'profile', component: ProfileView },
    { path: 'security', component: SecurityView },
  ],
}
```

父组件里放 `<RouterView />` 显示子路由。

## 8.4 路由守卫

```ts
router.beforeEach((to) => {
  const auth = useAuthStore()

  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

| 守卫 | 时机 |
|---|---|
| `beforeEach` | 每次跳转前（最常用） |
| `beforeResolve` | 解析完组件前 |
| `afterEach` | 跳转后 |
| `beforeEnter` | 单个路由 |
| 组件内 `onBeforeRouteLeave` | 离开当前组件 |

> [!warning] 守卫里不要做重活
> 不要在 `beforeEach` 里发大量请求；登录态从本地/Pinia 读，必要时只校验一次。

---

# 九、Pinia 状态管理

## 9.1 定义 Store

```ts
// src/stores/counter.ts
import { defineStore } from 'pinia'
import { computed, ref } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const double = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  async function load() {
    // 可以在这里请求接口
  }

  return { count, double, increment, load }
})
```

## 9.2 使用

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
const { count, double } = storeToRefs(store)   // 保持响应式

function inc() {
  store.increment()
}
</script>

<template>
  <p>{{ count }} / {{ double }}</p>
  <button @click="inc">+1</button>
</template>
```

> [!warning] 解构 store 要用 storeToRefs
> `const { count } = store` 会丢响应式；用 `storeToRefs(store)`，方法可以直接解构。

## 9.3 什么时候用 Pinia

| 场景 | 方案 |
|---|---|
| 父子通信 | props / emit |
| 跨多层但局部 | provide/inject |
| 全局用户、权限、主题、购物车 | **Pinia** |
| 服务端数据缓存 | TanStack Query / VueUse |

> [!tip] 不要把「接口数据」全塞 Pinia
> 页面级数据放组件里；全局共享的才进 store。否则 store 会变成垃圾场。

## 9.4 持久化

```bash
npm install pinia-plugin-persistedstate
```

```ts
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

pinia.use(piniaPluginPersistedstate)

// store 里
defineStore('user', () => { ... }, {
  persist: { pick: ['token'] },
})
```

---

# 十、请求后端与 Axios

## 10.1 封装 Axios

```ts
// src/api/http.ts
import axios from 'axios'

export const http = axios.create({
  baseURL: import.meta.env.VITE_API_BASE ?? '/api',
  timeout: 10_000,
})

http.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

http.interceptors.response.use(
  (res) => res.data,
  (error) => {
    if (error.response?.status === 401) {
      // 跳登录 / 刷新 token
    }
    return Promise.reject(error)
  },
)
```

```ts
// src/api/user.ts
import { http } from './http'

export interface User {
  id: number
  name: string
}

export function getUser(id: number) {
  return http.get<User>(`/users/${id}`)
}

export function createUser(data: Omit<User, 'id'>) {
  return http.post<User>('/users', data)
}
```

## 10.2 环境变量

`.env.development`：

```
VITE_API_BASE=/api
```

`.env.production`：

```
VITE_API_BASE=https://api.example.com
```

只有 `VITE_` 前缀会暴露给客户端；**不要把密钥放前端**。

## 10.3 开发代理

`vite.config.ts` 的 `server.proxy` 把 `/api` 转发到后端，避免开发期跨域。

## 10.4 错误处理

```ts
try {
  const user = await getUser(1)
} catch (e) {
  if (axios.isAxiosError(e)) {
    if (e.response?.status === 404) { ... }
  }
}
```

> [!warning] 前端校验不等于安全
> 后端必须重新校验；前端校验只是体验。

---

# 十一、Vue + TypeScript

## 11.1 props / emits 类型

```ts
interface Props {
  title: string
  items: string[]
  onSelect?: (item: string) => void
}

const props = defineProps<Props>()

const emit = defineEmits<{
  (e: 'select', item: string): void
}>()
```

## 11.2 ref 类型

```ts
=======
function onSearch(value: string) {
  emit('search', value)
}
</script>
```

## 13.4 ref 类型

```ts
import { ref } from 'vue'

>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
const count = ref<number>(0)
const user = ref<User | null>(null)
const list = ref<User[]>([])
```

<<<<<<< HEAD
## 11.3 模板引用

```vue
<script setup lang="ts">
import { useTemplateRef, onMounted } from 'vue'

const inputRef = useTemplateRef<HTMLInputElement>('input')

onMounted(() => inputRef.value?.focus())
</script>

<template>
  <input ref="input" />
</template>
```

Vue 3.5+ `useTemplateRef`；老写法 `const input = ref<HTMLInputElement | null>(null)`。

## 11.4 泛型组件

```vue
<script setup lang="ts" generic="T extends { id: number }">
=======
```ts
interface User {
  id: number
  name: string
}
```

## 13.5 模板引用类型

```vue
<script setup lang="ts">
import { ref } from 'vue'

const inputRef = ref<HTMLInputElement | null>(null)

function focus() {
  inputRef.value?.focus()
}
</script>

<template>
  <input ref="inputRef" />
  <button @click="focus">聚焦</button>
</template>
```

## 13.6 泛型组件

```vue
<script setup lang="ts" generic="T extends { id: number; name: string }">
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
defineProps<{
  items: T[]
}>()
</script>

<template>
  <ul>
<<<<<<< HEAD
    <li v-for="item in items" :key="item.id">{{ item }}</li>
=======
    <li v-for="item in items" :key="item.id">{{ item.name }}</li>
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
  </ul>
</template>
```

<<<<<<< HEAD
## 11.5 类型检查

```bash
npm run type-check    # vue-tsc --noEmit
```

> [!tip] 不要用 any 糊弄
> 接口返回值、props、store 都写类型；`any` 会让 IDE 和编译检查失效。

---

# 十二、样式、UI 库与表单

## 12.1 scoped 样式
=======
## 13.7 类型检查

```bash
npm run type-check   # vue-tsc --noEmit
```

> [!warning] 不要用 any 糊弄
> props、接口返回值、store 都写类型；`any` 会让 IDE 提示和构建检查失效。

---

# 十四、样式、UI 库与布局

## 14.1 scoped 样式
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

```vue
<style scoped>
.card { padding: 16px; }
</style>
```

<<<<<<< HEAD
深度选择器：

```vue
<style scoped>
:deep(.el-input__inner) { border-radius: 8px; }
</style>
```

## 12.2 CSS Modules
=======
只作用于当前组件；子组件根元素会受父组件 scoped 样式影响（设计如此）。

深度修改子组件：

```vue
<style scoped>
:deep(.el-input__inner) {
  border-radius: 8px;
}
</style>
```

## 14.2 CSS 变量

```vue
<style>
:root {
  --brand: #2563eb;
  --radius: 10px;
}
</style>

<style scoped>
.button {
  background: var(--brand);
  border-radius: var(--radius);
}
</style>
```

主题切换：给 `html` 加 `data-theme`，覆盖变量。

## 14.3 CSS Modules
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

```vue
<style module>
.title { color: red; }
</style>

<template>
  <h1 :class="$style.title">Hello</h1>
</template>
```

<<<<<<< HEAD
## 12.3 UI 库

| 库 | 特点 |
|---|---|
| Element Plus | 中后台最常用，组件全 |
| Naive UI | TS 友好，轻量 |
| Ant Design Vue | 企业级 |
| Vuetify | Material Design |
| Tailwind CSS | 原子化 CSS，灵活 |

> [!tip] 选一个用熟
> 中后台直接 Element Plus；追求定制/轻量用 Naive UI + Tailwind。不要同时上三套。

## 12.4 表单

```vue
<script setup lang="ts">
import { reactive } from 'vue'

const form = reactive({
  name: '',
  email: '',
})

const errors = reactive<Record<string, string>>({})

function validate() {
  errors.name = form.name ? '' : '姓名不能为空'
  errors.email = /^[^@]+@[^@]+\.[^@]+$/.test(form.email) ? '' : '邮箱格式不正确'
  return !errors.name && !errors.email
}

function submit() {
  if (!validate()) return
  // 提交
}
</script>
```

复杂表单用 `vee-validate` + `zod`/`yup`。

---

# 十三、工程化、测试与构建

## 13.1 代码规范

- ESLint + Prettier（create-vue 已配）。
- 提交前 `lint-staged` + `husky`。
- 统一 import 顺序、组件命名（PascalCase）。

## 13.2 单元测试：Vitest + Vue Test Utils

```ts
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import Counter from '@/components/Counter.vue'

describe('Counter', () => {
  it('increments', async () => {
    const wrapper = mount(Counter)
    await wrapper.find('button').trigger('click')
=======
## 14.4 Element Plus

```bash
npm install element-plus
```

```js
// main.js
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

app.use(ElementPlus)
```

```vue
<template>
  <el-button type="primary" @click="onClick">主要按钮</el-button>

  <el-table :data="users">
    <el-table-column prop="name" label="姓名" />
    <el-table-column prop="age" label="年龄" />
  </el-table>
</template>
```

> [!tip] 生产按需引入
> 全量引入简单但包大；用 `unplugin-vue-components` + `unplugin-auto-import` 按需加载。
> 新手先用全量，能跑通再优化。

## 14.5 Tailwind CSS（可选）

Tailwind 4 + Vite：

```bash
npm install tailwindcss @tailwindcss/vite
```

```js
// vite.config.js
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [vue(), tailwindcss()],
})
```

```css
/* src/assets/main.css */
@import "tailwindcss";
```

```vue
<template>
  <button class="rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
    按钮
  </button>
</template>
```

> [!warning] 不要同时上多套 UI 方案
> Element Plus + Tailwind 可以共存（Tailwind 做布局，Element 做组件），但不要再来一套 MUI。

## 14.6 后台布局示例

```vue
<template>
  <div class="layout">
    <aside class="sidebar">菜单</aside>
    <div class="main">
      <header class="header">顶栏</header>
      <main class="content">
        <RouterView />
      </main>
    </div>
  </div>
</template>

<style scoped>
.layout {
  display: grid;
  grid-template-columns: 220px 1fr;
  min-height: 100dvh;
}
.sidebar {
  background: #1f2937;
  color: #fff;
  padding: 16px;
}
.main {
  display: flex;
  flex-direction: column;
}
.header {
  height: 56px;
  border-bottom: 1px solid #eee;
  display: flex;
  align-items: center;
  padding: 0 16px;
}
.content {
  flex: 1;
  padding: 24px;
  background: #f8fafc;
}
</style>
```

---

# 十五、项目结构与实践

## 15.1 推荐目录

```
src/
├── api/               # 接口封装（每个模块一个文件）
├── assets/            # 图片、全局样式
├── components/        # 通用组件
│   └── ui/            # 按钮、弹窗等基础组件
├── composables/       # useXxx
├── router/            # 路由
├── stores/            # Pinia
├── utils/             # 工具函数
├── views/             # 页面
│   ├── home/
│   ├── user/
│   └── admin/
├── types/             # TS 类型（可选）
├── App.vue
└── main.js
```

按功能分目录（`views/user/` 下放页面、组件、API）适合中大项目；小项目按类型分即可。

## 15.2 API 层

```js
// src/api/user.js
import { http } from './http'

export const userApi = {
  list(params) {
    return http.get('/users', { params })
  },
  detail(id) {
    return http.get(`/users/${id}`)
  },
  create(data) {
    return http.post('/users', data)
  },
  update(id, data) {
    return http.put(`/users/${id}`, data)
  },
  remove(id) {
    return http.delete(`/users/${id}`)
  },
}
```

页面只调 `userApi.list()`，不直接写 URL；以后换接口/加 mock 只改一处。

## 15.3 环境变量

```
.env.development
.env.production
.env.local        # 本地覆盖，不提交
```

```js
const baseURL = import.meta.env.VITE_API_BASE
```

> [!warning] 不要把密钥写进前端
> 浏览器代码任何人可见；密钥放后端/网关。

## 15.4 错误处理

- API 层统一处理 401/403/500。
- 页面处理业务错误提示。
- 不要每个组件都写一遍 try/catch 文案。

```js
http.interceptors.response.use(
  res => res.data,
  error => {
    const status = error.response?.status
    if (status === 401) router.push('/login')
    if (status === 403) alert('没有权限')
    return Promise.reject(error)
  }
)
```

## 15.5 命名规范

| 类型 | 规范 | 示例 |
|---|---|---|
| 组件 | PascalCase | `UserCard.vue` |
| 页面 | PascalCase + View | `UserListView.vue` |
| 组合式函数 | use + camelCase | `useUserList.js` |
| store | use + Xxx + Store | `useUserStore` |
| 事件 | kebab-case | `@update-user` |
| CSS 类 | kebab-case/BEM | `.user-card__title` |

## 15.6 权限控制

- 路由级：`meta.requiresAuth` / `meta.roles` + 守卫。
- 按钮级：`v-if="hasPermission('user:delete')"`。
- **后端必须再校验**，前端隐藏只是体验。

---

# 十六、测试、构建与部署

## 16.1 单元测试

create-vue 选了 Vitest 后：

```js
// src/components/__tests__/Counter.spec.js
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import Counter from '../Counter.vue'

describe('Counter', () => {
  it('点击后数字加一', async () => {
    const wrapper = mount(Counter)
    await wrapper.get('button').trigger('click')
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
    expect(wrapper.text()).toContain('1')
  })
})
```

```bash
npm run test:unit
```

<<<<<<< HEAD
## 13.3 构建
=======
## 16.2 构建
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

```bash
npm run build
```

<<<<<<< HEAD
产物在 `dist/`。`vite.config.ts` 可配：

```ts
export default defineConfig({
  base: '/app/',          // 部署在子路径
  build: {
    outDir: 'dist',
    sourcemap: false,     // 生产一般关
    chunkSizeWarningLimit: 800,
=======
产物在 `dist/`。

`vite.config.js`：

```js
export default defineConfig({
  base: '/app/',          // 部署在子路径时
  build: {
    outDir: 'dist',
    sourcemap: false,
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
  },
})
```

<<<<<<< HEAD
## 13.4 Nginx 部署
=======
## 16.3 Nginx 部署
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

```nginx
server {
    listen 80;
    server_name app.example.com;
    root /var/www/vue-app;
    index index.html;

    location / {
<<<<<<< HEAD
        try_files $uri $uri/ /index.html;   # history 路由必须
=======
        try_files $uri $uri/ /index.html;
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> [!warning] history 模式刷新 404
<<<<<<< HEAD
> `createWebHistory` 需要 Nginx `try_files ... /index.html`；否则刷新子路由会 404。

## 13.5 Docker

```dockerfile
FROM node:22-alpine AS build
=======
> `createWebHistory` 需要 `try_files ... /index.html`；否则刷新 `/users/1` 会 404。

## 16.4 Docker

```dockerfile
FROM node:24-alpine AS build
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

<<<<<<< HEAD
---

# 十四、性能优化
=======
## 16.5 部署检查

- [ ] `npm run build` 无报错
- [ ] 刷新子路由不 404
- [ ] 环境变量是生产地址
- [ ] 接口跨域/CORS 正常
- [ ] 静态资源路径（base）正确
- [ ] gzip/缓存配置
- [ ] HTTPS

---

# 十七、常见报错与排查

| # | 现象/报错 | 原因 | 解决 |
|---|---|---|---|
| 1 | `ref is not defined` | 没 import | `import { ref } from 'vue'` |
| 2 | 数据改了页面不变 | 忘了 `.value` | `count.value++` |
| 3 | 解构后不更新 | 丢失响应式 | `toRefs` / `storeToRefs` |
| 4 | 子组件改 props 警告 | 直接改 props | emit 让父级改 |
| 5 | `v-model` 不生效 | 组件没声明 model | `defineModel` |
| 6 | 组件不显示 | 没 import/名字错 | 检查导入与标签 |
| 7 | `v-for` 警告 key | 没写 key | `:key="item.id"` |
| 8 | 列表错乱 | key 用 index | 用唯一 id |
| 9 | `v-if` 拿不到循环变量 | 同元素 v-if/v-for | template 包一层 |
| 10 | `onMounted` 里 DOM 是 null | ref 名字不一致 | `ref="inputRef"` 对应变量 |
| 11 | 刷新子路由 404 | Nginx 没 fallback | `try_files` |
| 12 | 接口 404 | 代理/路径错 | 检查 baseURL/proxy |
| 13 | 跨域 CORS | 前端直连后端 | 代理/后端 CORS |
| 14 | `getActivePinia` 报错 | Pinia 没安装 | `app.use(createPinia())` |
| 15 | 环境变量 undefined | 没 `VITE_` 前缀 | 改名 |
| 16 | 页面空白 | base 路径错 | 配 `base`/路由 base |
| 17 | 定时器报错 | 组件卸载后仍执行 | `onUnmounted` 清理 |
| 18 | `Cannot read properties of null` | 数据还没到 | `v-if`/可选链 |
| 19 | TS 类型报错 | props/接口没类型 | 补 interface |
| 20 | 修改数据不刷新（数组） | 直接改索引/长度 | 用 push/splice/替换 |

## 17.1 排查顺序

1. 看浏览器 Console 第一条红色报错。
2. 看 Network：请求 URL、状态码、响应。
3. 看 Vue DevTools：组件树、props、Pinia。
4. 确认数据是不是响应式（`.value`/解构）。
5. 确认路由/代理/环境变量。

---

# 十八、三个练手项目

## 18.1 项目一：待办清单（单文件）

```vue
<script setup>
import { ref, computed, watch } from 'vue'

const STORAGE_KEY = 'todos'

const todos = ref(JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'))
const input = ref('')
const filter = ref('all')

const filtered = computed(() => {
  if (filter.value === 'active') return todos.value.filter(t => !t.done)
  if (filter.value === 'done') return todos.value.filter(t => t.done)
  return todos.value
})

const remaining = computed(() => todos.value.filter(t => !t.done).length)

function add() {
  const title = input.value.trim()
  if (!title) return
  todos.value.push({ id: Date.now(), title, done: false })
  input.value = ''
}

function remove(id) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function clearDone() {
  todos.value = todos.value.filter(t => !t.done)
}

watch(todos, value => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
}, { deep: true })
</script>

<template>
  <section class="todo">
    <h1>待办清单</h1>

    <form @submit.prevent="add">
      <input v-model="input" placeholder="输入待办，回车添加" />
      <button type="submit">添加</button>
    </form>

    <p>剩余 {{ remaining }} 项</p>

    <div class="filters">
      <button @click="filter = 'all'">全部</button>
      <button @click="filter = 'active'">未完成</button>
      <button @click="filter = 'done'">已完成</button>
    </div>

    <ul>
      <li v-for="todo in filtered" :key="todo.id">
        <label>
          <input type="checkbox" v-model="todo.done" />
          <span :class="{ done: todo.done }">{{ todo.title }}</span>
        </label>
        <button @click="remove(todo.id)">删除</button>
      </li>
    </ul>

    <button @click="clearDone">清除已完成</button>
  </section>
</template>

<style scoped>
.todo { max-width: 520px; margin: 40px auto; }
.done { text-decoration: line-through; color: #999; }
li { display: flex; justify-content: space-between; margin: 8px 0; }
</style>
```

练到的点：`ref`、`computed`、`watch`、`v-for`、`v-model`、事件、localStorage。

## 18.2 项目二：搜索页（请求 + loading/error）

要求：

- 输入关键词，防抖 300ms。
- 请求 `/api/search?q=...`。
- 显示加载中/错误/空结果。
- 用 `AbortController` 取消旧请求。

```vue
<script setup>
import { ref, watch } from 'vue'

const keyword = ref('')
const results = ref([])
const loading = ref(false)
const error = ref('')

let timer
let controller

watch(keyword, value => {
  clearTimeout(timer)

  if (!value.trim()) {
    results.value = []
    return
  }

  timer = setTimeout(async () => {
    controller?.abort()
    controller = new AbortController()

    loading.value = true
    error.value = ''

    try {
      const res = await fetch(`/api/search?q=${encodeURIComponent(value)}`, {
        signal: controller.signal,
      })
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      results.value = await res.json()
    } catch (e) {
      if (e.name !== 'AbortError') error.value = e.message
    } finally {
      loading.value = false
    }
  }, 300)
})
</script>
```

## 18.3 项目三：登录 + 路由守卫 + Pinia

结构：

```
src/
├── api/auth.js
├── stores/user.js
├── views/LoginView.vue
├── views/AdminView.vue
├── router/index.js
└── App.vue
```

`stores/user.js`：

```js
import { defineStore } from 'pinia'
import { computed, ref } from 'vue'

export const useUserStore = defineStore('user', () => {
  const token = ref(localStorage.getItem('token') || '')
  const isLoggedIn = computed(() => Boolean(token.value))

  function login(newToken) {
    token.value = newToken
    localStorage.setItem('token', newToken)
  }

  function logout() {
    token.value = ''
    localStorage.removeItem('token')
  }

  return { token, isLoggedIn, login, logout }
})
```

`LoginView.vue`：

```vue
<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useUserStore } from '@/stores/user'

const router = useRouter()
const route = useRoute()
const userStore = useUserStore()

const username = ref('')
const password = ref('')
const error = ref('')

async function onSubmit() {
  error.value = ''
  try {
    const res = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username: username.value, password: password.value }),
    })
    if (!res.ok) throw new Error('用户名或密码错误')
    const data = await res.json()
    userStore.login(data.token)
    router.replace(route.query.redirect || '/admin')
  } catch (e) {
    error.value = e.message
  }
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <input v-model="username" placeholder="用户名" />
    <input v-model="password" type="password" placeholder="密码" />
    <p v-if="error">{{ error }}</p>
    <button type="submit">登录</button>
  </form>
</template>
```

路由守卫见第 9.7 节。练到的点：表单、Pinia、路由跳转、登录态。

---

# 十九、进阶选读

## 19.1 响应式原理（了解）

Vue 3 用 `Proxy` 拦截对象读写：

- 读：记录「谁用了这个属性」。
- 写：通知这些依赖重新执行。

```js
const state = reactive({ count: 0 })
// 读取 state.count 时收集 effect
// 修改 state.count 时触发 effect → 更新 DOM
```

你不需要手写依赖收集，但理解它能解释：

- 为什么解构会丢响应式。
- 为什么 `ref` 要 `.value`。
- 为什么改数组要用方法/替换。

## 19.2 性能优化
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

| 手段 | 说明 |
|---|---|
| 路由懒加载 | `() => import(...)` |
<<<<<<< HEAD
| 组件懒加载 | `defineAsyncComponent` |
| `v-show` 替代频繁 `v-if` | 频繁切换 |
| `v-memo` | 大列表局部缓存（谨慎） |
| `shallowRef` | 大对象不做深响应 |
| 虚拟列表 | 长列表只渲染可视区（vue-virtual-scroller） |
| 图片懒加载 | `loading="lazy"` / 组件库 |
| 按需引入 UI 库 | 减少 bundle |
| 分析包体积 | `rollup-plugin-visualizer` |
| 缓存接口 | TanStack Query / SWR 思路 |

> [!tip] 先测量再优化
> Chrome DevTools Performance / Lighthouse 看瓶颈；不要凭感觉加 `v-memo`。

---

# 十五、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 解构 reactive | 失去响应式 | `toRefs` / 用 ref |
| 2 | 解构 store | 失去响应式 | `storeToRefs` |
| 3 | 直接改 props | 警告/数据流混乱 | emit / defineModel |
| 4 | v-if 与 v-for 同元素 | 拿不到循环变量 | template 包一层 |
| 5 | key 用 index | 列表增删错乱 | 用唯一 id |
| 6 | ref 忘记 `.value` | 改的不是响应式值 | JS 里加 `.value` |
| 7 | 路由 history 刷新 404 | Nginx 没配 fallback | `try_files` |
| 8 | 环境变量没 `VITE_` | 前端读不到 | 加前缀 |
| 9 | 把密钥放前端 | 泄露 | 后端代理 |
| 10 | watch 深度监听大对象 | 性能差 | 监听具体字段 |
| 11 | 定时器没清理 | 内存泄漏 | onUnmounted |
| 12 | 请求竞态 | 旧结果覆盖新结果 | AbortController/序号 |
| 13 | `v-html` 渲染用户输入 | XSS | 过滤/避免 |
| 14 | 直接改数组下标 | 老 Vue 2 不响应；Vue 3 可以但别依赖 | 用方法/替换 |
| 15 | 组件名与原生标签冲突 | 渲染异常 | 换名/加前缀 |
| 16 | 生产 sourcemap 公开 | 源码泄露 | 关闭或私有上传 |
| 17 | 大依赖全量引入 | 包大 | 按需引入 |
| 18 | 不写 key 的 v-for | 复用错误 | 加 key |

---

# 十六、项目实战与学习路线

## 16.1 四周计划

| 周 | 内容 | 产出 |
|---|---|---|
| 1 | 环境、模板语法、响应式 | 计数器、待办列表 |
| 2 | 组件、props/emit、插槽、路由 | 多页博客前台 |
| 3 | Pinia、Axios、表单、UI 库 | 登录 + 用户管理 |
| 4 | 工程化、测试、构建部署 | 部署到 Nginx/Docker |

## 16.2 练手项目

1. **待办清单**：增删改查、本地存储、过滤。
2. **天气查询**：Axios + 接口 + loading/error。
3. **后台管理**：登录、路由守卫、表格分页、表单弹窗（Element Plus）。
4. **个人博客**：Markdown 渲染、路由、SEO 基础。

## 16.3 进阶方向

- VueUse（常用组合式函数合集）
- Nuxt 3（SSR/SEO）
- 微前端（qiankun / Module Federation）
- 可视化（ECharts）
- 测试（Playwright E2E）

> [!success] 最后
> Vue 的核心就四件事：**响应式、组件、路由、状态**。
> 先把一个 CRUD 后台写完整，比看十篇原理文章有用。
=======
| 异步组件 | `defineAsyncComponent` |
| `shallowRef` | 大对象只追踪整体替换 |
| `markRaw` | 图表/地图实例不转响应式 |
| `v-memo` | 长列表局部缓存 |
| 虚拟列表 | 只渲染可视区 |
| `computed` | 代替模板复杂计算 |
| 避免大对象深 watch | 监听具体字段 |

## 19.3 Nuxt（需要 SEO/SSR 时）

```bash
npx nuxi@latest init my-app
```

Nuxt 提供：

- 文件路由（`pages/`）。
- SSR/SSG/ISR。
- `useFetch` 服务端取数。
- 自动导入。

纯后台系统不需要 Nuxt；内容站/官网需要 SEO 时再学。

## 19.4 Vue vs React

| 维度 | Vue | React |
|---|---|---|
| 模板 | SFC 模板 | JSX |
| 响应式 | Proxy 自动 | 显式 setState |
| 状态 | ref/Pinia | useState/Zustand |
| 路由 | Vue Router | React Router |
| SSR | Nuxt | Next.js |
| 上手 | 模板友好 | JS 要求更高 |

## 19.5 Vue 3.6 / Vapor

Vue 3.6 仍在 RC，Vapor Mode 用编译时生成更直接的 DOM 操作，减少虚拟 DOM 开销。
**生产继续用 3.5.x**，等 3.6 正式发布再评估。

---

# 二十、速查表

## 20.1 模板指令

| 指令 | 作用 |
|---|---|
| `{{ }}` | 插值 |
| `v-bind` / `:` | 绑定属性 |
| `v-if` / `v-else-if` / `v-else` | 条件渲染 |
| `v-show` | display 切换 |
| `v-for` | 列表 |
| `v-on` / `@` | 事件 |
| `v-model` | 双向绑定 |
| `v-html` | 渲染 HTML（慎用） |
| `v-once` | 只渲染一次 |
| `v-memo` | 缓存子树 |

## 20.2 组合式 API

| API | 作用 |
|---|---|
| `ref` / `reactive` | 响应式数据 |
| `computed` | 派生数据 |
| `watch` / `watchEffect` | 监听 |
| `onMounted` / `onUnmounted` | 生命周期 |
| `provide` / `inject` | 跨层级 |
| `nextTick` | 等 DOM 更新 |
| `toRefs` | 解构保持响应式 |
| `shallowRef` / `markRaw` | 性能 |

## 20.3 组件

| API | 作用 |
|---|---|
| `defineProps` | 接收 props |
| `defineEmits` | 声明事件 |
| `defineModel` | 组件 v-model |
| `defineExpose` | 暴露方法 |
| `useSlots` / `useAttrs` | 插槽/透传 |
| `defineAsyncComponent` | 异步组件 |

## 20.4 命令

```bash
npm create vue@latest
npm install
npm run dev
npm run build
npm run preview
npm run test:unit
npm run lint
npm run format
npm run type-check
```

> [!success] 最后
> Vue 入门就四件事：**响应式（ref/computed/watch）、组件（props/emits/slots）、路由、请求**。
> 先把第 18 章的待办清单和登录页亲手写完，再回头看概念，会顺很多。
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d
