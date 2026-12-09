> [!info] 现代 JavaScript（ES2020+，浏览器 + Node）
> 目标：掌握语言核心、异步、DOM 与浏览器 API，能独立写交互。
> 前置：[[HTML 学习笔记]]、[[CSS 学习笔记]]；类型系统见 [[TypeScript 学习笔记]]；框架见 [[Vue 学习笔记]]、[[React 学习笔记]]。

**目录**

- [[#一、JavaScript 是什么]]
- [[#二、变量、类型与相等]]
- [[#三、函数、作用域与闭包]]
- [[#四、this 与对象]]
- [[#五、类与原型]]
- [[#六、数组、Map、Set]]
- [[#七、解构、展开与可选链]]
- [[#八、异步：事件循环、Promise、async/await]]
- [[#九、DOM 与事件]]
- [[#十、浏览器 API]]
- [[#十一、模块与工程化]]
- [[#十二、错误处理与调试]]
- [[#十三、现代语法速查]]
- [[#十四、常见坑]]
- [[#十五、练习]]

---

# 一、JavaScript 是什么

- **动态类型、解释执行**（JIT 优化）的脚本语言。
- 浏览器里操作 DOM/BOM；Node.js 里做服务端/工具。
- 标准是 ECMAScript（ES），每年更新；本笔记用 ES2020+。

```html
<script src="main.js" defer></script>
```

```js
console.log("hello");
```

> [!tip] 严格模式
> ES Module 默认严格模式；普通脚本可加 `"use strict";`。严格模式下未声明变量、`this` 指向等行为更安全。

---

# 二、变量、类型与相等

## 2.1 声明

```js
const name = "张三";     // 常量（引用不可变，内容可变）
let age = 18;            // 可重新赋值
var old = 1;             // 老写法，函数作用域，避免

// age = 19;
// name = "李四";        // ❌ TypeError
```

优先 `const`，需要改再用 `let`；不要用 `var`。

## 2.2 类型

```js
typeof "a"        // "string"
typeof 1          // "number"
typeof true       // "boolean"
typeof undefined  // "undefined"
typeof null       // "object"（历史 bug）
typeof {}         // "object"
typeof []         // "object"
typeof function(){} // "function"
typeof 10n        // "bigint"
typeof Symbol()   // "symbol"
```

| 类型 | 说明 |
|---|---|
| `string` | 文本 |
| `number` | 双精度浮点（含整数） |
| `bigint` | 大整数（`10n`） |
| `boolean` | true/false |
| `undefined` | 未定义 |
| `null` | 空值（typeof 为 object） |
| `object` | 对象/数组/函数 |
| `symbol` | 唯一标识 |

## 2.3 相等

```js
1 == "1"        // true（隐式转换，别用）
1 === "1"       // false（推荐）
Object.is(NaN, NaN)   // true
NaN === NaN           // false
```

> [!warning] 永远用 ===
> `==` 的类型转换规则反直觉；只有 `x == null` 同时判断 null/undefined 的写法可接受。

## 2.4 类型转换

```js
Number("42")      // 42
Number("")        // 0
Number("abc")     // NaN
parseInt("42px")  // 42
String(42)        // "42"
Boolean(0)        // false
Boolean("0")      // true
```

> [!warning] 浮点数
> `0.1 + 0.2 === 0.3` 为 false；比较用 `Math.abs(a-b) < 1e-9`，金额用整数分/字符串。

---

# 三、函数、作用域与闭包

## 3.1 定义

```js
function add(a, b = 0) { return a + b; }      // 声明（会提升）
const mul = function (a, b) { return a * b; }; // 表达式
const sub = (a, b) => a - b;                   // 箭头函数

const sum = (...nums) => nums.reduce((s, n) => s + n, 0);
```

## 3.2 参数

```js
function createUser(name, { age = 18, role = "user" } = {}) { ... }

createUser("张三", { age: 20 });
```

## 3.3 作用域

```js
const global = 1;

function outer() {
  const a = 2;

  function inner() {
    const b = 3;
    console.log(global, a, b);   // 都能访问
  }

  // console.log(b);              // ❌ 作用域外
}
```

- `var` 函数作用域；`let/const` 块级作用域。
- 变量提升：`var` 声明提升、值为 undefined；`let/const` 有暂时性死区（TDZ）。

## 3.4 闭包

```js
function counter() {
  let n = 0;
  return () => ++n;
}

const c = counter();
console.log(c(), c());   // 1 2
```

闭包捕获外部变量，常用于：

- 私有状态
- 防抖/节流
- 函数工厂
- 模块模式

```js
function debounce(fn, delay = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

> [!warning] 闭包与循环
> `var` 循环里创建的函数共享同一个变量（都拿到最后值）；用 `let` 或局部变量。ES2015+ 的 `let` 每次迭代新建绑定。

---

# 四、this 与对象

## 4.1 this 的指向

```js
const user = {
  name: "张三",
  greet() { return `hi ${this.name}`; },
};

user.greet();              // 方法调用，this = user

const fn = user.greet;
fn();                      // 普通调用，this = undefined（严格）/window

const bound = user.greet.bind(user);
bound();                   // 绑定后 this = user
```

| 调用方式 | this |
|---|---|
| `obj.method()` | `obj` |
| `fn()` | `undefined`（严格）/ 全局 |
| `new Fn()` | 新对象 |
| `fn.call(obj)` / `apply` | 指定对象 |
| 箭头函数 | 外层 `this`（不绑定） |

> [!tip] 回调里用箭头函数
> `setTimeout(() => this.load(), 100)` 保留外层 this；普通函数会丢。

## 4.2 对象

```js
const user = {
  name: "张三",
  age: 18,
  greet() { return this.name; },
  get info() { return `${this.name} (${this.age})`; },
  set nickname(v) { this._nickname = v; },
};

user.name;
user["age"];
"name" in user;
Object.keys(user);
Object.values(user);
Object.entries(user);
Object.hasOwn(user, "name");   // 推荐
```

## 4.3 拷贝

```js
const shallow = { ...user };            // 浅拷贝
const deep = structuredClone(user);     // 深拷贝（现代浏览器/Node 17+）
```

> [!warning] 展开/assign 是浅拷贝
> 嵌套对象仍共享引用；需要深拷贝用 `structuredClone`（不支持函数/DOM）或库。

## 4.4 冻结

```js
const config = Object.freeze({ env: "prod" });
config.env = "dev";        // 静默失败（严格模式抛错）
```

---

# 五、类与原型

## 5.1 class

```js
class Animal {
  #name;                   // 私有字段

  constructor(name) {
    this.#name = name;
  }

  speak() { return `${this.#name} makes a sound`; }

  get name() { return this.#name; }

  static create(name) { return new Animal(name); }
}

class Dog extends Animal {
  constructor(name) {
    super(name);
  }

  speak() { return `${this.name} barks`; }
}

const d = new Dog("旺财");
d.speak();
```

- `extends` 继承，`super()` 调父构造器。
- `#field` 真正私有（外部访问报错）。
- `static` 属于类，不属于实例。

## 5.2 原型

```js
function Person(name) { this.name = name; }
Person.prototype.greet = function () { return `hi ${this.name}`; };

const p = new Person("张三");
p.greet();
Object.getPrototypeOf(p) === Person.prototype;
```

`class` 是原型继承的语法糖。

> [!warning] 不要修改内置原型
> `Array.prototype.foo = ...` 会污染所有数组，和库冲突。

---

# 六、数组、Map、Set

## 6.1 常用方法

```js
const nums = [1, 2, 3, 4];

nums.map(n => n * 2);          // [2,4,6,8]
nums.filter(n => n % 2 === 0); // [2,4]
nums.reduce((s, n) => s + n, 0); // 10
nums.find(n => n > 2);         // 3
nums.findIndex(n => n > 2);    // 2
nums.some(n => n > 3);         // true
nums.every(n => n > 0);        // true
nums.includes(3);              // true
nums.at(-1);                   // 4
nums.findLast(n => n < 4);     // 3（ES2023）
```

## 6.2 增删改

```js
const arr = [1, 2, 3];
arr.push(4);          // 尾加
arr.pop();            // 尾删
arr.unshift(0);       // 头加
arr.shift();          // 头删
arr.splice(1, 1);     // 从索引 1 删 1 个（会改原数组）
arr.slice(1, 3);      // 截取（不改原数组）
arr.concat([4, 5]);
```

## 6.3 排序

```js
const nums = [10, 2, 1];
nums.sort();                  // [1,10,2] 默认按字符串！
nums.sort((a, b) => a - b);   // [1,2,10]

const sorted = nums.toSorted((a, b) => a - b);  // 不改原数组
```

> [!warning] sort 会修改原数组
> 需要保留原数组用 `toSorted` 或 `[...nums].sort()`。

## 6.4 Map / Set

```js
const map = new Map();
map.set("a", 1);
map.get("a");
map.has("a");
map.delete("a");
map.size;

const set = new Set([1, 2, 2, 3]);
set.add(4);
set.has(2);
[...set];              // [1,2,3,4]
```

Map 的 key 可以是任意类型；对象做 key 时用 Map 而不是普通对象。

## 6.5 迭代

```js
for (const n of nums) { }
for (const [k, v] of map) { }

const it = nums[Symbol.iterator]();
it.next();
```

> [!warning] for...in 遍历的是 key（含原型链）
> 数组用 `for...of`；对象用 `Object.keys/entries`。

---

# 七、解构、展开与可选链

```js
const user = { name: "张三", age: 18, address: { city: "北京" } };

const { name, age = 0 } = user;
const { address: { city } } = user;

const [first, second = 2, ...rest] = [1];

const copy = { ...user, age: 20 };
const merged = [...arr1, ...arr2];

user.address?.city;          // 安全访问
user.getName?.();            // 安全调用
const value = user.age ?? 18; // 只有 null/undefined 才用默认值
```

> [!warning] `||` vs `??`
> `0 || 18` 得 18；`0 ?? 18` 得 0。需要保留 0/空字符串时用 `??`。

---

# 八、异步：事件循环、Promise、async/await

## 8.1 事件循环

```
调用栈（同步代码）
  ↓ 清空后
微任务队列（Promise.then、queueMicrotask、MutationObserver）
  ↓ 清空后
宏任务（setTimeout、setInterval、I/O、UI 事件）
  ↓
渲染
```

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");

// 1 4 3 2
```

> [!tip] Promise 是微任务
> 它比 `setTimeout` 先执行；大量微任务会阻塞渲染。

## 8.2 Promise

```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("ok"), 1000);
});

p.then(v => console.log(v))
 .catch(err => console.error(err))
 .finally(() => console.log("done"));
```

## 8.3 async/await

```js
async function loadUser(id) {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error(err);
    throw err;
  }
}
```

`async` 函数总是返回 Promise；`await` 等待 Promise 结果。

## 8.4 并发

```js
const [user, orders] = await Promise.all([
  fetchUser(1),
  fetchOrders(1),
]);

const results = await Promise.allSettled(tasks); // 不因单个失败中断
const first = await Promise.race(tasks);          // 最先完成
const firstOk = await Promise.any(tasks);        // 最先成功
```

> [!warning] 不要串行 await
> ```js
> const a = await fetchA();  // 等完
> const b = await fetchB();  // 再等
> ```
> 无依赖时用 `Promise.all` 并行。

## 8.5 取消请求

```js
const controller = new AbortController();

fetch("/api/slow", { signal: controller.signal })
  .catch(err => {
    if (err.name === "AbortError") { /* 已取消 */ }
  });

controller.abort();
```

## 8.6 定时器

```js
const id = setTimeout(() => {}, 1000);
clearTimeout(id);

const tick = setInterval(() => {}, 1000);
clearInterval(tick);
```

> [!warning] 循环里 setTimeout 不等于间隔
> 回调耗时会累积偏差；需要稳定间隔用 `setInterval` 或递归校正。

---

# 九、DOM 与事件

## 9.1 查询

```js
const el = document.querySelector(".card");
const list = document.querySelectorAll(".item");   // NodeList
const byId = document.getElementById("app");
```

## 9.2 创建/修改

```js
const card = document.createElement("article");
card.className = "card";
card.dataset.id = "42";
card.textContent = "标题";          // 安全，防 XSS

card.innerHTML = "<h3>标题</h3>";   // 仅用于可信 HTML
parent.append(card);                 // 插入
card.remove();                       // 删除
```

> [!warning] innerHTML + 用户输入 = XSS
> 用户内容用 `textContent`；必须渲染 HTML 时先消毒（DOMPurify）。

## 9.3 样式与类

```js
el.classList.add("active");
el.classList.remove("active");
el.classList.toggle("active");
el.classList.contains("active");

el.style.setProperty("--progress", "60%");
```

## 9.4 事件

```js
button.addEventListener("click", (e) => {
  e.preventDefault();
  e.stopPropagation();
  console.log(e.target);
});

document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") close();
});
```

事件流：捕获（capture）→ 目标 → 冒泡（bubble）；`addEventListener(type, fn, { capture: true })`。

## 9.5 事件委托

```js
list.addEventListener("click", (e) => {
  const btn = e.target.closest("button[data-id]");
  if (!btn) return;
  console.log(btn.dataset.id);
});
```

优点：动态元素也能响应、只绑一个监听器。

## 9.6 表单

```js
const form = document.querySelector("form");
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const data = new FormData(form);
  const name = data.get("name");
});
```

## 9.7 加载时机

```js
document.addEventListener("DOMContentLoaded", () => { ... });
window.addEventListener("load", () => { ... });
```

`defer` 脚本在 DOM 解析后执行，通常不需要再等 `DOMContentLoaded`。

---

# 十、浏览器 API

## 10.1 fetch

```js
const res = await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "张三" }),
});

if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();
```

> [!warning] fetch 只在网络错误时 reject
> 404/500 不会自动 reject，必须检查 `res.ok`。

## 10.2 URL / URLSearchParams

```js
const url = new URL("/search", location.origin);
url.searchParams.set("q", "vue");
url.searchParams.set("page", "2");
console.log(url.toString());

const params = new URLSearchParams(location.search);
params.get("q");
```

## 10.3 存储

```js
localStorage.setItem("theme", "dark");
localStorage.getItem("theme");
localStorage.removeItem("theme");

const user = JSON.parse(localStorage.getItem("user") || "null");
localStorage.setItem("user", JSON.stringify(user));
```

- `localStorage` 持久、同源、约 5MB。
- `sessionStorage` 标签页会话。
- 不要存 token/密码（XSS 可读）。

## 10.4 Cookie

```js
document.cookie = "theme=dark; path=/; max-age=31536000; SameSite=Lax";
```

- JS 读不到 `HttpOnly` Cookie（服务端设置）。
- 认证优先 HttpOnly + Secure + SameSite。

## 10.5 观察器

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) loadImage(e.target);
  });
}, { rootMargin: "200px" });

io.observe(img);

const ro = new ResizeObserver((entries) => { ... });
ro.observe(el);
```

## 10.6 WebSocket / SSE

```js
const ws = new WebSocket("wss://example.com/ws");
ws.addEventListener("open", () => ws.send("hello"));
ws.addEventListener("message", (e) => console.log(e.data));
ws.close();

const es = new EventSource("/api/events");
es.onmessage = (e) => console.log(e.data);
```

## 10.7 Web Worker

```js
// main.js
const worker = new Worker("/worker.js", { type: "module" });
worker.postMessage({ n: 1e7 });
worker.onmessage = (e) => console.log(e.data);

// worker.js
self.onmessage = ({ data }) => {
  let sum = 0;
  for (let i = 0; i < data.n; i++) sum += i;
  self.postMessage(sum);
};
```

CPU 密集任务放 Worker，避免阻塞 UI。

---

# 十一、模块与工程化

## 11.1 ES Module

```js
// math.js
export const PI = 3.14;
export function add(a, b) { return a + b; }
export default function multiply(a, b) { return a * b; }

// main.js
import multiply, { PI, add } from "./math.js";
import * as math from "./math.js";
```

- `type="module"` 脚本默认严格模式、延迟执行。
- 浏览器需要服务器（`file://` 会 CORS 失败）。

## 11.2 动态导入

```js
const { default: Chart } = await import("chart.js");
```

按需加载/代码分割。

## 11.3 包管理

```bash
npm init -y
npm install lodash
npm run dev
```

`package.json` 的 `dependencies` / `devDependencies`；锁文件 `package-lock.json` 提交。

---

# 十二、错误处理与调试

## 12.1 try/catch

```js
try {
  const data = JSON.parse(text);
} catch (err) {
  if (err instanceof SyntaxError) { ... }
} finally {
  cleanup();
}
```

## 12.2 自定义错误

```js
class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.name = "HttpError";
    this.status = status;
  }
}
```

## 12.3 全局错误

```js
window.addEventListener("error", (e) => { ... });
window.addEventListener("unhandledrejection", (e) => { ... });
```

## 12.4 DevTools

- Console：`console.log/table/time/group`。
- Sources：断点、Watch、Call Stack。
- Network：请求、状态码、耗时。
- Performance：火焰图、长任务。
- Application：Storage/Cookie/Service Worker。

---

# 十三、现代语法速查

| 语法 | 说明 |
|---|---|
| `?.` | 可选链 |
| `??` | 空值合并 |
| `**` | 幂 |
| `Array.at()` | 负索引 |
| `Object.hasOwn()` | 安全 hasOwnProperty |
| `structuredClone()` | 深拷贝 |
| `Array.prototype.findLast` | 从后找 |
| `toSorted/toReversed/toSpliced` | 不改原数组（ES2023） |
| `Promise.withResolvers()` | 手动控制 Promise（ES2024） |
| `Set.prototype.union/intersection` | 集合运算（ES2025） |
| `Array.fromAsync()` | 异步转数组 |

```js
const { promise, resolve, reject } = Promise.withResolvers();
const union = new Set([1, 2]).union(new Set([2, 3])); // Set {1,2,3}
```

> [!warning] 新语法看目标环境
> 老浏览器/旧 Node 可能不支持；用 Babel/esbuild 或查 caniuse。

---

# 十四、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | `typeof null` | "object" | `x === null` |
| 2 | `NaN` 比较 | 永远 false | `Number.isNaN` |
| 3 | `==` 隐式转换 | 意外相等 | `===` |
| 4 | 浮点精度 | 0.1+0.2 | 整数/误差范围 |
| 5 | `this` 丢失 | 回调里 undefined | 箭头/bind |
| 6 | 闭包循环 | 都拿最后值 | `let`/局部变量 |
| 7 | sort 改原数组 | 原数据乱序 | `toSorted`/拷贝 |
| 8 | forEach 里 async | 不等完成 | `for...of` + await/Promise.all |
| 9 | innerHTML 用户输入 | XSS | textContent/消毒 |
| 10 | 事件监听没移除 | 内存泄漏 | `removeEventListener`/AbortSignal |
| 11 | `Array(3).fill({})` | 共享同一对象 | `Array.from({length:3},()=>({}))` |
| 12 | `parseInt` 无基数 | 老浏览器 octal | `parseInt(x, 10)` |
| 13 | `for...in` 数组 | 遍历到额外属性 | `for...of` |
| 14 | 删除数组元素 | 留下空洞 | `filter`/`splice` |
| 15 | `JSON.parse` 不 try | 一个坏数据崩页面 | try/catch |
| 16 | fetch 404 不 reject | 以为成功 | 检查 `res.ok` |
| 17 | localStorage 存对象 | 变成 "[object Object]" | `JSON.stringify` |
| 18 | 定时器未清理 | 组件卸载后仍跑 | `clearTimeout/Interval` |

---

# 十五、练习

1. 写一个待办清单：增删改查 + localStorage。
2. 写一个搜索框：防抖 + fetch + loading/error。
3. 写一个图片懒加载：IntersectionObserver。
4. 写一个表单校验：必填、邮箱、手机号，错误提示。
5. 写一个分页列表：fetch + URLSearchParams。
6. 用 Promise.all 并发请求三个接口，处理部分失败。
7. 用事件委托实现表格行删除。

> [!success] 下一步
> 原生 JS 熟练后，学 [[TypeScript 学习笔记]] 加类型，再选 [[Vue 学习笔记]] 或 [[React 学习笔记]] 做组件化。
