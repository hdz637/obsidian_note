> [!info] 基于 **React 19.3 + Vite 8 + TypeScript + React Router 7 + TanStack Query 5 + Zustand 5**
> 目标：从「会 JSX」到「能写一个完整的中后台/内容站」。
> 前置：[[JavaScript 学习笔记]]、[[TypeScript 学习笔记]]、[[HTML 学习笔记]]、[[CSS 学习笔记]]。
> 对照：[[Vue 学习笔记]]（两套框架的差异见文末）。

**目录**

- [[#一、React 是什么]]
- [[#二、创建项目]]
- [[#三、JSX]]
- [[#四、组件与 props]]
- [[#五、state 与不可变更新]]
- [[#六、事件、表单与 ref]]
- [[#七、Effect 与数据请求]]
- [[#八、性能：memo、useMemo、useCallback]]
- [[#九、Context 与 useReducer]]
- [[#十、自定义 Hook]]
- [[#十一、React 19 新特性]]
- [[#十二、路由：React Router 7]]
- [[#十三、服务端状态：TanStack Query]]
- [[#十四、客户端状态：Zustand]]
- [[#十五、样式与 UI 库]]
- [[#十六、性能与代码分割]]
- [[#十七、测试]]
- [[#十八、Next.js 16 入门]]
- [[#十九、项目结构与路线]]
- [[#二十、常见坑]]
- [[#二十一、React vs Vue]]

---

# 一、React 是什么

React 是一个**声明式、组件化**的 UI 库：

- 你描述「状态对应的 UI 长什么样」，React 负责更新 DOM。
- 组件是函数，输入 props/state，输出 JSX。
- 单向数据流：父传子用 props，子传父用回调。

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

> [!tip] React 不是框架
> 路由、数据请求、状态管理、构建工具都要自己选（本笔记用 React Router、TanStack Query、Zustand、Vite）。

---

# 二、创建项目

## 2.1 环境

Node **22.12+ / 24 LTS**（Vite 8 要求），npm/pnpm 均可。

```bash
npm create vite@latest react-demo -- --template react-ts
cd react-demo
npm install
npm run dev
```

目录：

```
react-demo/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── components/
    ├── pages/
    ├── hooks/
    ├── api/
    └── stores/
```

## 2.2 入口

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

> [!warning] StrictMode 会双调用
> 开发环境会故意执行两次 effect/渲染，用来暴露副作用问题；生产不会。不要因此删掉 StrictMode。

## 2.3 常用脚本

```bash
npm run dev
npm run build
npm run preview
npm run lint
```

---

# 三、JSX

## 3.1 基本规则

```jsx
const name = "张三";
const element = <h1 className="title">你好，{name}</h1>;
```

- 属性用 camelCase：`className`、`htmlFor`、`onClick`。
- 表达式用 `{}`；不能写 `if/for` 语句，用三元/`map`。
- 必须有**一个根节点**，或用 Fragment `<>...</>`。
- 标签必须闭合。

```jsx
function App() {
  return (
    <>
      <Header />
      <main>{content}</main>
    </>
  );
}
```

## 3.2 条件渲染

```jsx
{isLoading && <Spinner />}
{error ? <ErrorView error={error} /> : <List data={data} />}
{count > 0 && <Badge count={count} />}
```

> [!warning] `0 &&` 会渲染 0
> `{count && <Badge />}` 当 count 为 0 时页面出现 `0`；用 `{count > 0 && ...}`。

## 3.3 列表与 key

```jsx
<ul>
  {users.map(user => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>
```

`key` 必须稳定唯一；不要用数组下标（增删会错位/丢状态）。

## 3.4 样式

```jsx
<div className={isActive ? "card active" : "card"} />
<div style={{ color: "red", fontSize: 14 }} />
```

---

# 四、组件与 props

## 4.1 函数组件

```tsx
type UserCardProps = {
  name: string;
  age?: number;
  onSelect?: (name: string) => void;
  children?: React.ReactNode;
};

function UserCard({ name, age = 0, onSelect, children }: UserCardProps) {
  return (
    <article className="card" onClick={() => onSelect?.(name)}>
      <h3>{name}</h3>
      <p>年龄：{age}</p>
      {children}
    </article>
  );
}
```

## 4.2 组合

```tsx
function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <Header />
      <main>{children}</main>
      <Footer />
    </>
  );
}
```

- props 只读，不要修改。
- 需要「插槽」用 `children` 或具名 props（`header={<.../>}`）。

## 4.3 组件命名

- 组件用 PascalCase；文件同名。
- 一个文件一个主组件；小组件可同文件。
- 避免在组件内部定义组件（每次渲染都是新类型，状态丢失）。

---

# 五、state 与不可变更新

## 5.1 useState

```tsx
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);

setCount(count + 1);
setCount(c => c + 1);        // 依赖旧值时用函数式
```

> [!tip] 函数式更新
> 连续多次 `setCount(count + 1)` 可能只加一次；用 `setCount(c => c + 1)`。

## 5.2 不可变更新

```tsx
// 对象
setUser({ ...user, name: "李四" });

// 数组
setItems([...items, newItem]);
setItems(items.filter(i => i.id !== id));
setItems(items.map(i => i.id === id ? { ...i, done: true } : i));
```

> [!warning] 不要直接改 state
> `user.name = "x"`、`items.push(x)` 不会触发更新，还会导致难查的 bug。

## 5.3 派生状态

```tsx
// ✅ 渲染时算
const total = items.reduce((s, i) => s + i.price, 0);

// ❌ 不要用 effect 同步
useEffect(() => setTotal(...), [items]);
```

能算出来的不要放进 state。

## 5.4 状态提升

多个组件共享状态时，把 state 提到共同父级，通过 props + 回调传递。

```tsx
function Parent() {
  const [keyword, setKeyword] = useState("");
  return (
    <>
      <Search value={keyword} onChange={setKeyword} />
      <List keyword={keyword} />
    </>
  );
}
```

---

# 六、事件、表单与 ref

## 6.1 事件

```tsx
function Button() {
  function handleClick(e: React.MouseEvent<HTMLButtonElement>) {
    e.preventDefault();
    console.log("clicked");
  }
  return <button onClick={handleClick}>点我</button>;
}
```

- React 事件是合成事件，API 与原生类似。
- 传参：`onClick={() => remove(id)}`，不要 `onClick={remove(id)}`（会立即执行）。

## 6.2 受控表单

```tsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    login({ email, password });
  }

  return (
    <form onSubmit={onSubmit}>
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <input type="password" value={password}
             onChange={e => setPassword(e.target.value)} />
      <button type="submit">登录</button>
    </form>
  );
}
```

## 6.3 非受控 + useRef

```tsx
function Upload() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handle() {
    const file = inputRef.current?.files?.[0];
    if (file) upload(file);
  }

  return (
    <>
      <input ref={inputRef} type="file" />
      <button onClick={handle}>上传</button>
    </>
  );
}
```

## 6.4 ref 转发（React 19）

React 19 起 `ref` 可以直接作为 prop，不再必须 `forwardRef`：

```tsx
function Input({ ref, ...props }: React.ComponentProps<"input">) {
  return <input ref={ref} {...props} />;
}
```

> [!tip] ref 不要滥用
> 能通过 state/props 解决就不要直接操作 DOM。

---

# 七、Effect 与数据请求

## 7.1 useEffect

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);   // 清理
}, []);
```

依赖数组：

- `[]`：只在挂载/卸载执行。
- `[a, b]`：a/b 变化时执行。
- 不写：每次渲染都执行（很少需要）。

> [!warning] 依赖不要撒谎
> 漏依赖会读到旧值；把 effect 里用到的响应式值都列上，或用 `useEffectEvent`。

## 7.2 请求数据

```tsx
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch(`/api/users/${id}`, { signal: controller.signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      setUser(await res.json());
    } catch (e) {
      if ((e as Error).name !== "AbortError") setError(e as Error);
    }
  }

  load();
  return () => controller.abort();
}, [id]);
```

> [!warning] 竞态
> 快速切换 id 时，旧请求可能后返回覆盖新数据；用 AbortController 或请求序号。

## 7.3 什么时候不用 effect

| 需求 | 不用 effect 的做法 |
|---|---|
| 根据 props 算值 | 渲染时直接算 |
| 响应点击 | 事件处理函数 |
| 数据请求 | TanStack Query/SWR |
| 同步外部 store | `useSyncExternalStore` |

---

# 八、性能：memo、useMemo、useCallback

```tsx
const MemoChild = memo(function Child({ value }: { value: number }) {
  return <div>{value}</div>;
});

const sorted = useMemo(() => [...items].sort(cmp), [items]);
const handleClick = useCallback(() => doSomething(id), [id]);
```

| API | 作用 | 何时用 |
|---|---|---|
| `memo` | props 不变跳过渲染 | 纯展示、渲染贵 |
| `useMemo` | 缓存计算结果 | 计算贵/引用稳定 |
| `useCallback` | 缓存函数引用 | 传给 memo 子组件/依赖 |

> [!warning] 不要无脑加 memo
> 缓存本身有成本；先测性能，再优化。React Compiler 可自动做部分优化。

## 8.1 React Compiler

React 19 时代可启用 React Compiler（Babel/SWC 插件）自动 memo 化；新项目可关注，但不要依赖它掩盖状态设计问题。

---

# 九、Context 与 useReducer

## 9.1 Context

```tsx
const ThemeContext = createContext<"light" | "dark">("light");

function App() {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  return (
    <ThemeContext.Provider value={theme}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={theme}>...</div>;
}
```

> [!warning] Context 变化会让所有消费者重渲染
> 把 value 拆小、用 `useMemo` 稳定引用；频繁变化的大对象不适合 Context。

## 9.2 useReducer

```tsx
type State = { count: number };
type Action = { type: "inc" } | { type: "dec" } | { type: "reset"; payload: number };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "dec": return { count: state.count - 1 };
    case "reset": return { count: action.payload };
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

复杂状态/多个子值用 reducer 更清晰。

---

# 十、自定义 Hook

```tsx
function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}
```

```tsx
const keyword = useDebounce(input, 500);
```

约定：`use` 开头；内部可以调用其他 Hook；不要条件调用。

```tsx
function useLocalStorage<T>(key: string, initial: T) {
  const [value, setValue] = useState<T>(() => {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) : initial;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

---

# 十一、React 19 新特性

## 11.1 Actions 与表单

```tsx
import { useActionState } from "react";

async function createUser(prevState: string | null, formData: FormData) {
  const name = String(formData.get("name"));
  if (!name) return "姓名不能为空";
  await api.createUser({ name });
  return null;
}

function Form() {
  const [error, formAction, isPending] = useActionState(createUser, null);

  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>提交</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

`useFormStatus`（从 `react-dom`）读取父表单提交状态：

```tsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>保存</button>;
}
```

## 11.2 useOptimistic

```tsx
const [optimisticTodos, addOptimistic] = useOptimistic(
  todos,
  (state, newTodo: Todo) => [...state, newTodo],
);

async function addTodo(formData: FormData) {
  const todo = { id: crypto.randomUUID(), title: String(formData.get("title")) };
  addOptimistic(todo);
  await api.createTodo(todo);
}
```

提交时先显示，失败再回滚。

## 11.3 use()

```tsx
import { use, Suspense } from "react";

function User({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);   // 配合 Suspense
  return <div>{user.name}</div>;
}

<Suspense fallback={<Spinner />}>
  <User userPromise={fetchUser(1)} />
</Suspense>
```

## 11.4 其他

- `ref` 作为普通 prop（不再必须 `forwardRef`）。
- 文档元数据可直接写在组件里（`<title>`、`<meta>`）。
- `<Activity>`（19.2）：保留/隐藏子树状态。
- `useEffectEvent`（19.2）：在 effect 中读最新值但不触发重跑。

```tsx
const onTick = useEffectEvent(() => {
  console.log(count);   // 总是最新 count
});

useEffect(() => {
  const id = setInterval(onTick, 1000);
  return () => clearInterval(id);
}, []);
```

---

# 十二、路由：React Router 7

## 12.1 安装

```bash
npm install react-router
```

React Router 7 统一到 `react-router` 包；`react-router-dom` 是兼容层。

## 12.2 配置

```tsx
import { createBrowserRouter, RouterProvider } from "react-router";
import Home from "./pages/Home";
import User from "./pages/User";
import NotFound from "./pages/NotFound";

const router = createBrowserRouter([
  { path: "/", element: <Home /> },
  { path: "/users/:id", element: <User /> },
  { path: "*", element: <NotFound /> },
]);

createRoot(document.getElementById("root")!).render(
  <RouterProvider router={router} />,
);
```

## 12.3 跳转与参数

```tsx
import { Link, NavLink, useNavigate, useParams, useSearchParams } from "react-router";

const { id } = useParams();
const [params] = useSearchParams();
const navigate = useNavigate();

<Link to="/users/1">用户</Link>
<NavLink to="/about" className={({ isActive }) => isActive ? "active" : ""}>关于</NavLink>

navigate("/login");
navigate(-1);
```

## 12.4 loader / action

```tsx
const router = createBrowserRouter([
  {
    path: "/users/:id",
    element: <User />,
    loader: async ({ params }) => {
      const res = await fetch(`/api/users/${params.id}`);
      if (!res.ok) throw new Response("Not Found", { status: 404 });
      return res.json();
    },
  },
]);
```

```tsx
import { useLoaderData } from "react-router";
const user = useLoaderData() as User;
```

- `loader`：进入路由前取数据。
- `action`：表单提交处理。
- `errorElement`：路由错误页。

> [!tip] 数据路由 vs 客户端请求
> 简单项目用 TanStack Query；需要路由级预加载/表单 action 时用 Router 的 loader/action。

---

# 十三、服务端状态：TanStack Query

## 13.1 安装与 Provider

```bash
npm install @tanstack/react-query
```

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
});

<QueryClientProvider client={queryClient}>
  <App />
</QueryClientProvider>
```

## 13.2 查询

```tsx
import { useQuery } from "@tanstack/react-query";

function User({ id }: { id: number }) {
  const { data, isPending, error } = useQuery({
    queryKey: ["user", id],
    queryFn: async () => {
      const res = await fetch(`/api/users/${id}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return res.json() as Promise<User>;
    },
  });

  if (isPending) return <Spinner />;
  if (error) return <ErrorView error={error} />;
  return <div>{data.name}</div>;
}
```

## 13.3 修改

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function useCreateUser() {
  const qc = useQueryClient();

  return useMutation({
    mutationFn: (input: CreateUser) =>
      fetch("/api/users", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(input),
      }).then(r => r.json()),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ["users"] });
    },
  });
}
```

> [!tip] 服务端状态交给 TanStack Query
> 缓存、重试、失效、并发去重都帮你做了；不要手写一堆 `useEffect + useState`。

---

# 十四、客户端状态：Zustand

## 14.1 Store

```ts
import { create } from "zustand";

type CounterState = {
  count: number;
  inc: () => void;
  reset: () => void;
};

export const useCounter = create<CounterState>((set) => ({
  count: 0,
  inc: () => set(s => ({ count: s.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

```tsx
function Counter() {
  const count = useCounter(s => s.count);
  const inc = useCounter(s => s.inc);
  return <button onClick={inc}>{count}</button>;
}
```

## 14.2 选型

| 状态 | 方案 |
|---|---|
| 局部 UI | `useState` |
| 跨层少量 | Context |
| 服务端数据 | TanStack Query |
| 全局客户端状态 | Zustand |
| 大型复杂应用 | Redux Toolkit（团队规范） |

> [!warning] 不要把所有状态都放全局
> 页面级状态放组件；全局只放用户、主题、购物车等真正共享的。

---

# 十五、样式与 UI 库

| 方案 | 说明 |
|---|---|
| CSS Modules | `*.module.css`，局部作用域 |
| Tailwind CSS | 原子类，快速 |
| CSS-in-JS | styled-components/emotion（运行时成本） |
| UI 库 | Ant Design、MUI、shadcn/ui、Radix |

```tsx
import styles from "./Card.module.css";
<div className={styles.card} />
```

> [!tip] 新项目
> 中后台：Ant Design；设计自由度高：Tailwind + shadcn/ui；不要同时引入多套 UI 库。

---

# 十六、性能与代码分割

```tsx
import { lazy, Suspense } from "react";

const Chart = lazy(() => import("./Chart"));

<Suspense fallback={<Spinner />}>
  <Chart />
</Suspense>
```

- 路由级懒加载。
- 大依赖（图表、编辑器）按需加载。
- 长列表虚拟化（TanStack Virtual）。
- 图片懒加载/正确尺寸。
- React DevTools Profiler 找瓶颈。

> [!warning] 先测量
> 不要凭感觉加 `memo/useMemo`；用 Profiler 看渲染次数和耗时。

---

# 十七、测试

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import Counter from "./Counter";

describe("Counter", () => {
  it("increments", async () => {
    render(<Counter />);
    await userEvent.click(screen.getByRole("button", { name: /\+1/ }));
    expect(screen.getByText("1")).toBeInTheDocument();
  });
});
```

- 测行为，不测实现细节。
- 网络用 MSW mock。
- E2E 用 Playwright。

---

# 十八、Next.js 16 入门

React 只是库；需要 SSR/SEO/全栈时用 Next.js。

## 18.1 创建

```bash
npx create-next-app@latest my-app --typescript --eslint --app
cd my-app
npm run dev
```

## 18.2 App Router

```
app/
├── layout.tsx        # 根布局
├── page.tsx          # 首页
├── users/
│   └── [id]/
│       └── page.tsx  # 动态路由
└── api/
    └── users/
        └── route.ts  # Route Handler
```

```tsx
// app/users/[id]/page.tsx
export default async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const res = await fetch(`https://api.example.com/users/${id}`, { next: { revalidate: 60 } });
  const user = await res.json();
  return <h1>{user.name}</h1>;
}
```

## 18.3 Server / Client Components

- 默认 Server Component：可直接读数据库/文件、减少 JS。
- 需要 state/effect/事件时加 `"use client"`。
- Server Actions 处理表单提交。

> [!warning] 不要把密钥带到客户端
> 只有 `NEXT_PUBLIC_` 前缀的环境变量会暴露给浏览器。

---

# 十九、项目结构与路线

```
src/
├── main.tsx
├── App.tsx
├── router.tsx
├── pages/
├── components/
│   ├── ui/            # 基础组件
│   └── feature/       # 业务组件
├── hooks/
├── api/               # 请求封装
├── stores/            # Zustand
├── lib/               # 工具
└── types/
```

## 19.1 学习路线

1. JSX/组件/props/state。
2. 事件/表单/effect。
3. 路由 + 请求 + loading/error。
4. 状态管理/性能。
5. 测试/工程化。
6. Next.js/SSR。

## 19.2 练手项目

1. 待办清单（state/localStorage）。
2. 用户管理（Router + TanStack Query + 表单）。
3. 博客前台（Markdown + 分页 + 搜索）。
4. 后台管理（Ant Design + 权限路由）。

---

# 二十、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 直接改 state | 不更新/难查 | 不可变更新 |
| 2 | key 用 index | 列表错乱 | 唯一 id |
| 3 | 条件调用 Hook | 报错/状态错乱 | Hook 顶层调用 |
| 4 | effect 漏依赖 | 读到旧值 | 补依赖/useEffectEvent |
| 5 | effect 里请求无清理 | 竞态/泄漏 | AbortController |
| 6 | 派生状态放 state | 不同步 | 渲染时计算 |
| 7 | `0 &&` | 页面出现 0 | `count > 0 &&` |
| 8 | 受控/非受控切换 | 警告 | 固定一种 |
| 9 | Context 大对象 | 全量重渲染 | 拆分/memo |
| 10 | 滥用 useMemo | 更慢 | 先测量 |
| 11 | 在组件内定义组件 | 状态丢失 | 提到外部 |
| 12 | `dangerouslySetInnerHTML` | XSS | 消毒/避免 |
| 13 | 忘记 cleanup | 内存泄漏 | return 清理 |
| 14 | 路由懒加载缺失 | 包太大 | lazy/Suspense |
| 15 | 服务端状态手写 | 重复造轮子 | TanStack Query |

---

# 二十一、React vs Vue

| 维度 | React | Vue |
|---|---|---|
| 模板 | JSX（JS 里写 UI） | SFC 模板（HTML 里写逻辑） |
| 响应式 | 显式 setState/不可变 | Proxy 自动追踪 |
| 状态 | useState/useReducer/Zustand | ref/reactive/Pinia |
| 生态 | 最大，选择多 | 官方全家桶更统一 |
| 上手 | 需要理解 JS 函数式 | 模板更接近 HTML |
| 灵活度 | 高（自己选库） | 中（官方推荐） |
| 适合 | 大前端/跨端/React Native | 中后台/快速交付 |

> [!tip] 先学一个
> 两个都学会「组件、状态、路由、请求、性能」这套心智；语法差异一周能补。
> Vue 见 [[Vue 学习笔记]]。

> [!success] 最后
> React 的核心是：**UI = f(state)**。把状态设计对，组件自然简单。
> 先写业务，再谈性能。
