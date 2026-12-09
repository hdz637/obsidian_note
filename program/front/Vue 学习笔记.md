> [!info] 基于 **Vue 3.5 + Vite 7 + Node 22 LTS + TypeScript**
> 写给有 HTML/CSS/JavaScript 基础、想系统学 Vue 3 的人；从「能跑」到「能上线」。
> 前置：[[TypeScript]]（会基本类型即可）、HTML/CSS/JS 基础。
> 说明：Vue 3.6 的 Vapor Mode 还在 RC，本笔记以稳定版 **Vue 3.5** 为准；3.6 正式发布后大部分写法不变。

**目录**

- [[#一、Vue 是什么]]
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

---

# 一、Vue 是什么

## 1.1 一句话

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

```bash
npm create vue@latest
```

按提示选择：

```
✔ Project name: my-vue-app
✔ Add TypeScript? … Yes
✔ Add JSX Support? … No
✔ Add Vue Router for Single Page Application development? … Yes
✔ Add Pinia for state management? … Yes
✔ Add Vitest for Unit Testing? … Yes
✔ Add an End-to-End Testing Solution? … No
✔ Add ESLint for code quality? … Yes
✔ Add Prettier for code formatting? … Yes
```

```bash
cd my-vue-app
npm install
npm run dev
```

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
  </div>
</template>

<style scoped>
.hello {
  padding: 16px;
}
</style>
```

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

---

# 四、模板语法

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

## 4.2 v-bind：绑定属性

```vue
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

---

# 五、响应式：ref、reactive、computed、watch

## 5.1 ref：基本类型/任意类型

```vue
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
const user = ref<{ name: string } | null>(null)

function inc() {
  count.value++          // JS 里要 .value
  user.value = { name: '张三' }
}
</script>

<template>
  <p>{{ count }}</p>      <!-- 模板自动解包 -->
</template>
```

## 5.2 reactive：对象

```ts
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  user: { name: '张三' },
})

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
import { ref, computed } from 'vue'

const price = ref(100)
const count = ref(2)

const total = computed(() => price.value * count.value)

// 可写 computed
const fullName = computed({
  get: () => `${firstName.value} ${lastName.value}`,
  set: (v: string) => {
    const [f, l] = v.split(' ')
    firstName.value = f
    lastName.value = l
  },
})
```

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

---

# 六、组件通信

## 6.1 props：父传子

```vue
<!-- UserCard.vue -->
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
<script setup lang="ts">
const emit = defineEmits<{
  (e: 'search', keyword: string): void
  (e: 'clear'): void
}>()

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
const count = ref<number>(0)
const user = ref<User | null>(null)
const list = ref<User[]>([])
```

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
defineProps<{
  items: T[]
}>()
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">{{ item }}</li>
  </ul>
</template>
```

## 11.5 类型检查

```bash
npm run type-check    # vue-tsc --noEmit
```

> [!tip] 不要用 any 糊弄
> 接口返回值、props、store 都写类型；`any` 会让 IDE 和编译检查失效。

---

# 十二、样式、UI 库与表单

## 12.1 scoped 样式

```vue
<style scoped>
.card { padding: 16px; }
</style>
```

深度选择器：

```vue
<style scoped>
:deep(.el-input__inner) { border-radius: 8px; }
</style>
```

## 12.2 CSS Modules

```vue
<style module>
.title { color: red; }
</style>

<template>
  <h1 :class="$style.title">Hello</h1>
</template>
```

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
    expect(wrapper.text()).toContain('1')
  })
})
```

```bash
npm run test:unit
```

## 13.3 构建

```bash
npm run build
```

产物在 `dist/`。`vite.config.ts` 可配：

```ts
export default defineConfig({
  base: '/app/',          // 部署在子路径
  build: {
    outDir: 'dist',
    sourcemap: false,     // 生产一般关
    chunkSizeWarningLimit: 800,
  },
})
```

## 13.4 Nginx 部署

```nginx
server {
    listen 80;
    server_name app.example.com;
    root /var/www/vue-app;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # history 路由必须
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> [!warning] history 模式刷新 404
> `createWebHistory` 需要 Nginx `try_files ... /index.html`；否则刷新子路由会 404。

## 13.5 Docker

```dockerfile
FROM node:22-alpine AS build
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

---

# 十四、性能优化

| 手段 | 说明 |
|---|---|
| 路由懒加载 | `() => import(...)` |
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
