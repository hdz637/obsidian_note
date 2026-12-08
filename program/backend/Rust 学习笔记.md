# 安装
1. windows 环境
2. linux
3. mac
```bash
brew install rust
```

# 工具
## rustup
rustup 是 rust 的工具链。
```bash
# 查看 Rustup 版本
rustup --version

# 查看已安装的工具链
rustup show # 这会显示当前默认工具链、已安装的版本及目标平台。

# 安装稳定版工具链（默认）
rustup install stable

# 安装测试版 /nightly 版
rustup install beta    # 测试版
rustup install nightly #  nightly 版（开发版，含最新特性）

# 安装指定版本：
rustup install 1.70.0  # 安装 1.70.0 版本

# 切换默认工具链
rustup default nightly  # 设置 nightly 为默认
rustup default stable   # 切回稳定版

# 临时切换工具链（仅当前终端会话）
rustup override set nightly  # 为当前项目设置临时工具链
rustup override unset        # 取消临时设置

# 查看可用组件
rustup component list

# 安装组件
rustup component add clippy    # 代码检查工具
rustup component add rustfmt   # 代码格式化工具
rustup component add rust-docs # 本地文档

# 更新组件
rustup component update

# 查看已安装的目标平台
rustup target list --installed

# 安装目标平台（用于交叉编译）
rustup target add wasm32-unknown-unknown  # WebAssembly 目标
rustup target add x86_64-pc-windows-gnu  # Windows 交叉编译目标

# 使用目标平台编译
cargo build --target wasm32-unknown-unknown

# 更新 Rustup 本身
rustup self update

# 更新已安装的工具链
rustup update stable  # 更新稳定版
rustup update         # 更新所有已安装的工具链

# 卸载 Rustup 及所有工具链
rustup self uninstall

# 查看本地文档
rustup doc           # 打开 Rust 标准库文档
rustup doc std::vec  # 直接打开 Vec 的文档

# 清理旧版本
rustup cleanup       # 删除未使用的工具链和组件
```
## cargo
cargo 是 rust 的包管理器。
```shell
# 创建项目
cargo new my_project

# 创建库项目
cargo new my_library --lib

# 构建项目
cargo build            # 开发模式（debug），生成 target/debug/ 下的可执行文件
cargo build --release   # 发布模式（优化编译），生成 target/release/ 下的可执行文件

# 运行项目
cargo run            # 编译并运行开发模式
cargo run --release  # 编译并运行发布模式

# 添加依赖
cargo add serde      # 自动添加最新稳定版
cargo add rand@0.8   # 指定版本

# 更新依赖
cargo update         # 更新所有依赖到兼容版本
cargo update -p rand # 仅更新指定依赖

# 运行测试
cargo test                   # 运行所有测试
cargo test -- --nocapture    # 显示测试中的打印输出

# 生成文档
cargo doc            # 生成项目及依赖的文档（target/doc/）
cargo doc --open     # 生成文档并自动在浏览器打开

# 代码检查
cargo check          # 快速检查代码是否可编译，比 build 快
cargo clippy         # 更严格的代码检查（需先安装：rustup component add clippy）

# 代码格式化
cargo fmt            # 自动格式化代码（需先安装：rustup component add rustfmt）

# 发布到官方库
cargo publish        # 发布库到官方仓库（需先注册账号并登录）

# 查看项目信息
cargo info           # 显示项目依赖信息
cargo tree           # 显示依赖树

# 清理构建物
cargo clean          # 删除 target/ 目录
```

# 注释&注解
注释
```rust
// 这是一个行注释

/*
这是一个块注释
可以跨越多行
*/

/// 计算两个数的和
/// # 参数
/// * `a` - 第一个数
/// * `b` - 第二个数
```
属性是 Rust 编译器的指令，用于修改代码的行为、添加元数据或启用特定功能。语法有两种形式：
1. 外部属性：`#[...]`，应用于其后的项
2. 内部属性：`#![...]`，应用于包含它的项（如 crate、模块）

3. 派生注解（Derive）：最常用的属性之一，自动为类型实现指定的 trait
```rust
// 自动实现 Debug 和 Clone trait
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}
```
常用内置派生 trait（直接可用，无需额外依赖）

|              |                                                                  |                                               |
| ------------ | ---------------------------------------------------------------- | --------------------------------------------- |
| **派生 trait** | **核心功能**                                                         | **适用类型**                                      |
| `Debug`      | 提供调试格式输出（`println!("{:?}", obj)`）                                | 结构体、枚举、元组结构体等                                 |
| `Clone`      | 提供深拷贝方法（`obj.clone()`），基于 `Copy`实现浅拷贝或深拷贝                        | 大部分类型（需所有字段 / 成员都实现 `Clone`）                  |
| `Copy`       | 实现**按值拷贝**（赋值 / 传参时不转移所有权，直接复制内存）                                | 简单类型（标量、无堆内存的复合类型，需所有成员都实现 `Copy`）            |
| `PartialEq`  | 提供部分相等判断（`==`/`!=`），处理无法完全比较的场景（如 `f32` 的 `NaN`）                 | 所有可比较类型（需所有成员都实现 `PartialEq`）                 |
| `Eq`         | 提供完全相等判断，是 `PartialEq`的强化版（要求类型无 “不可比较” 的状态）                     | 必须先实现 `PartialEq`，且所有成员都实现 `Eq`               |
| `PartialOrd` | 提供部分比较（`<`/`>`/`<=`/`>=`），支持排序、比较大小                              | 需所有成员都实现 `PartialOrd`，且先实现 `PartialEq`        |
| `Ord`        | 提供完全有序比较，基于 `PartialOrd`，支持 `sort()`等排序操作                        | 必须先实现 `PartialEq`和 `PartialOrd`，所有成员都实现 `Ord` |
| `Default`    | 提供默认值创建（`Type::default()`或 `let obj: Type = Default::default()`） | 需所有字段 / 成员都实现 `Default`，用于创建默认实例              |
| `Hash`       | 提供哈希值计算（`std::collections::HashMap`的键类型必需）                       | 需所有成员都实现 `Hash`，且先实现 `PartialEq`              |

4. 条件编译（Conditional Compilation）
```rust
// 仅在 Linux 系统下编译
#[cfg(target_os = "linux")]
fn linux_specific() {
    println!("Running on Linux!");
}

// 仅在调试模式下编译
#[cfg(debug_assertions)]
fn debug_only() {
    println!("Debug mode!");
}
```
5. 测试相关注解
```rust
// 标记测试函数
#[test]
fn test_add() {
    assert_eq!(add(2, 3), 5);
}

// 忽略测试
#[test]
#[ignore]
fn expensive_test() {
    // 耗时的测试
}

// 预期测试会 panic
#[test]
#[should_panic(expected = "divide by zero")]
fn test_divide_by_zero() {
    let _ = 1 / 0;
}
```
6. 可见性注解
```rust
// 使项对外部 crate 可见
pub struct PublicStruct;

// 仅对当前 crate 可见（Rust 2018+）
#[doc(hidden)]
pub(crate) struct CrateStruct;

// 仅对指定模块可见
pub(in crate::module) struct ModuleStruct;
```
7. 废弃注解
```rust
#[deprecated(since = "1.0.0", note = "Use new_function instead")]
fn old_function() {
    // 旧实现
}
```
8. 编译器告警控制
```rust
// 允许未使用的变量
#[allow(unused_variables)]
fn example(x: i32) {
    // 不使用 x 也不会警告
}

// 禁止特定警告
#[deny(unused_mut)]
fn no_mut() {
    // let mut y = 5; // 会报错
}
```
9. 自定义注解
```rust
#[my_custom_attribute]
fn my_function() {
    // 自定义处理
}
```

# 格式化输出
打印操作由 _std::fmt_ 里面定义的一系列宏来处理。
```rust
// format! 格式化文本到字符串
let s:String = format!("Hi~ {user}", user="Tom");

// print! 和 println! 把文本输出到控制台 io::stdout
println!("{}", s);

// eprint! 和 eprintln! 把文本输出到标准错误 io::stderr
```
_std::fmt_ 包含多种 _trait_：
```text
fmt::Debug 使用 {:?} 标记
fmt::Display 使用 {} 标记

rust 也通过 {:#?} 来提供美化打印功能
```
所有的类型，若想用 `std::fmt` 的格式化打印，都要求实现至少一个可打印的 `traits,` 所有 `std` 库类型都天生可以使用 `{:?}` 来打印。
```rust

#![allow(unused)]
fn main() {
    // 这个结构体不能使用 `fmt::Display` 或 `fmt::Debug` 来进行打印。
    struct UnPrintable(i32);
    
    // `derive` 属性会自动创建所需的实现，使这个 `struct` 能使用 `fmt::Debug` 打印。
    #[derive(Debug)]
    struct DebugPrintable(i32);
}
```

# 数据类型
## 标量类型
rust 的原生类型有**有符号整数**、**无符号整数**、**浮点数**、**字符**、**布尔型**和**单元类型**。

1. 有符号整数：i8、i16、i32、i64、i128 和 isize
2. 无符号整数：u8、u16、u32、u128 和 usize
3. 浮点数：f32、f64
4. 字符：'a'
5. 布尔型：true、false
6. 单元类型：()
```rust
fn main() {
    // 不可变声明
    let p1:i64  = 1;
    let p2:bool = false;
    let p3:String = "hello".to_string();
    let p4:f64 = 3.14159;
    println!("{} {} {} {}", p1,p2,p3,p4);

    // 可变声明
    let mut p5:i64 = 100;
    p5 += 1;
    println!("{}",p5);
}
```
## 复合类型
rust 的复合类型有**数组**和**元组**。

数组为通常的定义，固定大小，通过下标编辑等等；

元组和 python 类似，可以有不同的类型，也可以通过下标编辑元素；

1. 数组：[1,2,3]
```rust
fn main() {
    let sz:[i64;10] = [1,2,3,4,5,6,7,8,9,10];
    for i in 0..sz.len() {
        print!("sz[{}]: {}", i, sz[i]);
    }

    // 这里使用{:?}是因为，数组没有实现Display trait
    println!("sz: {:?}", &sz[1..8]); 
}
```
2. 元组：(1,true)
```rust
fn main() {
    let mut yz:(i64,i64,i64,&str,bool,bool,char) = (1,2,3,"str",false,true,'A');

    // 从下标选择元素
    println!("{}",yz.1);

    // 按照下标更改元素
    yz.1 = 1;
    println!("{}",yz.1);
}
```
## 自定义类型
### 结构体
```rust
#[derive(Debug)]
struct People{
    id: u64,
    name:String,
}

fn main() {
    let ps:People = People{
        id: 1,
        name: "People".to_string(),
    };

    println!("{:#?}",ps);
}
```
### 枚举
```rust
#![allow(dead_code)]

#[derive(Debug)]
enum Season{
    Spring,
    Summer,
    Autumn,
    Winter,
    Month(u8),
}

fn main() {
    let s = Season::Spring;
    println!("{:?}", s);

    spect(s);

    let s1 = Season::Month(1);
    println!("{:?}", s1);
}


fn spect(season:Season) {
    match season {
        Season::Spring => println!("Spring"),
        Season::Summer => println!("Summer"),
        Season::Autumn => println!("Autumn"),
        Season::Winter => println!("Winter"),
        Season::Month(n) => println!("Month({})", n),
    }
}
```
### 类型别名
```rust
#[derive(Debug)]
struct People{
    id: u64,
    name:String,
}

type P  = People;

fn main() {
    let ps:P = P{
        id: 1,
        name: "People".to_string(),
    };

    println!("{:#?}",ps);
}
```
### 常量
rust 有两种常量，可以在任意的区域声明。

1. const：不可改变的值；
2. static：具有 static 声明周期的，可以是可变的变量（static mut）；
## 变量绑定
未初始化的变量允许在"任意作用域"内初始化一次，只要在第一次使用前完成即可。
## String 和 &str
|   |   |   |
|---|---|---|
|**特性**|**`String`**|**`&str`**|
|所有权|拥有所有权（可修改、可转移）|无所有权（只读引用）|
|内存形态|堆上分配的可变 UTF-8 字节缓冲区|对 UTF-8 字节序列的**不可变视图**|
|可变性|可增删改（`push`/`insert`/`truncate`）|不可变（只能读，不能改内容）|
|大小|动态大小（堆内存可扩容）|动态大小（DST），只能通过引用使用|
|空值安全|非空（`String::new()`是空字符串，非 `null`）|非空（`&str` 无 `null`变体）|
|核心用途|动态操作字符串（创建、修改、拼接）|只读访问字符串（函数参数、字面量）|
## 类型系统
1. 使用 `as` 关键字
```rust
fn main() {
    let decimal = 65.4321_f32;
    let integer = decimal as u8;
    let character = integer as char;

    println!("Casting: {} -> {} -> {}", decimal, integer, character);
}
```
2. 字面量
3. 类型推断
```rust
fn main() {
    let elem = 5u8;
    let mut vec = Vec::new();
    vec.push(elem);
    println!("{:?}", vec);
}
```
4. 别名
## 类型转换
rust 的类型转换分为**安全的显式转换**和**不安全的强制转换**两大类。

1. 安全类型转换
    • `From` 和 `Into Trait`：这是 Rust 中最推荐的类型转换方式，安全且符合 Rust 习惯。
```rust
// 字符串转 String
let s: String = "hello".into(); // 使用 Into
let s: String = String::from("hello"); // 使用 From

// 自定义类型示例
#[derive(Debug)]
struct Number(i32);

impl From<i32> for Number {
    fn from(value: i32) -> Self {
        Number(value)
    }
}

let num = Number::from(10);
let num: Number = 20.into(); // 自动获得 Into 实现
println!("{:?}", num); // 输出: Number(20)
```
2. `TryFrom` 和 `TryInto`
```rust
use std::convert::TryFrom;

// i32 转 u8，可能溢出
let big_number = 300;
let result = u8::try_from(big_number);

match result {
    Ok(v) => println!("转换成功: {}", v),
    Err(e) => println!("转换失败: {}", e), // 输出: 转换失败: out of range integral type conversion attempted
}

// 使用 TryInto
let result: Result<u8, _> = big_number.try_into();
```
3. `ToString` 和 `FromStr`
```rust
fn main() {
    let s1 = "hello world!".to_string();
    let s2 = String::from("hello world!");
}
```
4. 集合类型转换
```rust
// Vec 转 HashSet
let vec = vec![1, 2, 3, 2];
let set: std::collections::HashSet<_> = vec.into_iter().collect();

// Iterator 转 Vec
let nums = (1..=5).collect::<Vec<i32>>();
```
5. 智能指针转换
```rust
use std::rc::Rc;
use std::sync::Arc;

// Rc 转 Arc（需要克隆）
let rc = Rc::new(5);
let arc = Arc::new((*rc).clone());

// Box 转裸指针
let boxed = Box::new(10);
let ptr = Box::into_raw(boxed);
let boxed_again = unsafe { Box::from_raw(ptr) };
```
6. 字符串解析
```rust
let num_str = "42";
let num: i32 = num_str.parse().unwrap(); // 成功解析

let float_str = "3.14";
let float: f64 = float_str.parse().unwrap();

// 处理失败情况
let invalid_str = "not_a_number";
match invalid_str.parse::<i32>() {
    Ok(v) => println!("{}", v),
    Err(e) => println!("解析失败: {}", e),
}
```
7. 基本类型的 `as` 转换
```rust
// 安全转换
let a: i32 = 10;
let b: u32 = a as u32; // i32 -> u32

let c: f64 = 3.14;
let d: i32 = c as i32; // f64 -> i32（小数部分被截断）

// 注意：跨范围转换会导致未定义行为！
// let e: u8 = 300 as u8; // 不推荐，会产生错误值
```
## 集合
### 向量 Vec
```rust
fn main() {
    // 新建一个空的 vector
    let _v: Vec<i32> = Vec::new();
    // 使用宏创建
    let mut v2  = vec![1,2,3,4,5];

    // 添加元素
    v2.push(1);

    // 通过下标访问
    println!("{:?}", v2[0]);

    // 遍历
    for i in &v2 {
        println!("value: {}", i);
    }
}
```
### 字符串
```rust
fn main() {
    // 新建字符串
    let mut _str1 = String::new();
    let mut _str2 = "111".to_string();
    let mut str3 = String::from("hello world!");
    println!("{}", str3);

    // 更新字符串
    str3.push_str(" ,hallo world");
    println!("{}", str3);

    // 字符串拼接
    let mut _str4 = _str2 + &_str1;
    println!("{}", _str4);

    // 下标访问
    println!("{}",&_str4.chars().nth(0).unwrap());
}
```
### 哈希
```rust
use std::collections::HashMap;

fn main() {
    // 新建hash map
    let mut mp:HashMap<String,String> = HashMap::new();
    mp.insert(String::from("a"),String::from("a"));
    mp.insert(String::from("b"),String::from("b"));

    // 访问hash中的值
    let s1 =  mp.get(&String::from("a")).unwrap();
    println!("{}", s1);

    // 更新
    mp.insert(String::from("b"),String::from("bbbb"));
    let s2 = mp.get(&String::from("b")).unwrap();
    println!("{}",s2);

    // 只在键尚不存在时插入键值对
    mp.entry(String::from("c")).or_insert(String::from("ccc"));
    let s3 =  mp.get(&String::from("c")).unwrap();
    println!("{}", s3);

    // 删除
    mp.remove(&String::from("c")).unwrap();
}
```
## 泛型
```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };

    println!("p.x = {}", p.x());
}
```
## Trait
trait 定义了某个特定类型拥有可能与其他类型共享的功能。可以通过 trait 以一种抽象的方式定义共同行为。可以使用 _trait bounds_ 指定泛型是任何拥有特定行为的类型。
```rust
trait Printer{
    fn print(&self);
}

struct Node{
    x:i32,
    y:i32,
    z:i32,
}

impl Printer for Node{
    fn print(&self) {
        println!("{},{},{}",self.x,self.y,self.z);
    }
}

fn main() {
    let n1 = Node{x:1,y:2,z:3};
    n1.print();
}
```
运算符重载
```rust
// 导入 Add trait
use std::ops::Add;

// 定义二维坐标点结构体
#[derive(Debug, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

// 为 Point 实现 Add trait，重载 + 运算符
impl Add for Point {
    // 关联类型：指定 + 运算的返回值类型为 Point
    type Output = Point;

    // 核心方法：定义 self（左操作数）和 rhs（右操作数，right hand side）的运算逻辑
    fn add(self, rhs: Self) -> Self::Output {
        Point {
            x: self.x + rhs.x, // 左操作数 x + 右操作数 x
            y: self.y + rhs.y, // 左操作数 y + 右操作数 y
        }
    }
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 3, y: 4 };
    
    // 直接使用 + 运算符，底层会调用 Point::add(p1, p2)
    let p3 = p1 + p2;
    
    println!("p1 + p2 = {:?}", p3); // 输出：p1 + p2 = Point { x: 4, y: 6 }
    assert_eq!(p3, Point { x: 4, y: 6 }); // 验证结果正确性
}
```
## 智能指针
### `Box<T>`装箱指针
box 允许你将一个值放在堆上而不是栈上。留在栈上的则是指向堆数据的指针。
它们多用于如下场景：
1. 当有一个在编译时未知大小的类型，而又想要在需要确切大小的上下文中使用这个类型值的时候
2. 当有大量数据并希望在确保数据不被拷贝的情况下转移所有权的时候
3. 当希望拥有一个值并只关心它的类型是否实现了特定 trait 而不是其具体类型的时候
```rust
fn main() {
    // 在栈上分配了一个box，然后指向堆，堆里面放了值 5
    let b1 = Box::new(5);
    println!("b1: {}", b1);
}
```
### `Rc<T>`引用计数器指针
`Rc<T>`（Reference Counted）允许多个所有者共享数据的只读访问，通过引用计数管理生命周期。
```rust
use std::rc::Rc;

#[derive(Debug)]
struct Data {
    value: i32,
}

// 创建 Rc 指针
let data = Rc::new(Data { value: 42 });
println!("引用计数: {}", Rc::strong_count(&data)); // 输出: 1

// 克隆 Rc（增加引用计数）
let data1 = Rc::clone(&data);
println!("引用计数: {}", Rc::strong_count(&data)); // 输出: 2

// 在不同作用域中使用
{
    let data2 = Rc::clone(&data);
    println!("内部引用计数: {}", Rc::strong_count(&data)); // 输出: 3
    println!("data2: {:?}", data2);
}
println!("外部引用计数: {}", Rc::strong_count(&data)); // 输出: 2

// 原始数据不可变
// data.value = 100; // 编译错误：Rc 只提供只读访问
```
### `Arc<T>` 原子引用计数指针
`Arc<T>`（Atomic Reference Counted）是 `Rc<T>` 的线程安全版本，用于多线程环境下的共享所有权。
```rust
use std::sync::Arc;
use std::thread;

let data = Arc::new(42);
let mut handles = Vec::new();

for i in 0..5 {
    let data_clone = Arc::clone(&data);
    let handle = thread::spawn(move || {
        println!("线程 {}: 数据 = {}", i, data_clone);
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}
```
### `RefCell<T>` 内部可变性容器
`RefCell<T>` 允许在拥有不可变引用的同时修改内部数据（内部可变性），但只能用于单线程环境。
```rust
use std::cell::RefCell;

#[derive(Debug)]
struct Data {
    value: i32,
}

let data = RefCell::new(Data { value: 42 });

// 不可变借用
let borrow = data.borrow();
println!("数据: {:?}", borrow);

// 可变借用（需要先释放不可变借用）
drop(borrow); // 释放借用
*data.borrow_mut() = Data { value: 100 };
println!("修改后的数据: {:?}", data.borrow());

// 运行时借用检查（违反规则会 panic）
// let borrow1 = data.borrow();
// let borrow_mut = data.borrow_mut(); // panic: already borrowed: BorrowError
```
### `Mutex<T>` 和 `RwLock<T>` - 线程安全的可变性
1. `Mutex<T>`：提供互斥锁，确保同一时间只有一个线程能访问数据
2. `RwLock<T>`：读写锁，允许多个读线程或一个写线程访问
```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));
let mut handles = Vec::new();

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap(); // 获取锁
        *num += 1;
        // 锁自动释放（MutexGuard 离开作用域）
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("最终计数: {}", *counter.lock().unwrap()); // 输出: 10
```
### `Weak<T>` - 弱引用
`Weak<T>` 是 `Rc<T>` 或 `Arc<T>` 的弱引用，不增加引用计数，用于避免循环引用。
```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;

#[derive(Debug)]
struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>, // 弱引用父节点
    children: RefCell<Vec<Rc<Node>>>,
}

let parent = Rc::new(Node {
    value: 1,
    parent: RefCell::new(Weak::new()),
    children: RefCell::new(vec![]),
});

let child = Rc::new(Node {
    value: 2,
    parent: RefCell::new(Rc::downgrade(&parent)), // 创建弱引用
    children: RefCell::new(vec![]),
});

parent.children.borrow_mut().push(Rc::clone(&child));

// 升级弱引用
if let Some(p) = child.parent.borrow().upgrade() {
    println!("子节点的父节点值: {}", p.value); // 输出: 1
}

println!("父节点强引用计数: {}", Rc::strong_count(&parent)); // 输出: 1
println!("子节点强引用计数: {}", Rc::strong_count(&child)); // 输出: 2
```
### 智能指针的选择指南
|           |                                  |
| --------- | -------------------------------- |
| **场景**    | **推荐使用的智能指针**                    |
| 堆上分配数据    | `Box<T>`                         |
| 单线程多所有权共享 | `Rc<T>` + `RefCell<T>`           |
| 多线程多所有权共享 | `Arc<T>`+ `Mutex<T>`/`RwLock<T>` |
| 避免循环引用    | `Weak<T>`                        |
| 单线程内部可变性  | `RefCell<T>`                     |
| 多线程内部可变性  | `Mutex<T>`/`RwLock<T>`           |
## 迭代器
## 宏
## 输出
```rust
// 输出
print!("123");
println!("345");
```
## 断言
```rust
// 相等
assert_eq!("s1","s2");

// 不相等
assert_ne!("s1", "s2");
```
## 恐慌
```rust
panic!("this is a panic.");
```

# 错误处理
## 不可恢复
rust 有两种不可恢复的错误：（1）程序运行错误；（2）主动调用 panic! 宏；
```rust
fn main() {
    panic!("panic!");
}
```
## 可恢复
rust 使用 Result 来处理可恢复的异常。
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```
**传播错误**

当函数的实现中调用了可能会失败的操作时，除了在这个函数中处理错误外，还可以选择让调用者知道这个错误并决定该如何处理。这被称为传播（_propagating_）错误，这样能更好的控制代码调用，因为比起你代码所拥有的上下文，调用者可能拥有更多信息或逻辑来决定应该如何处理错误。

1. 使用 match
```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
        if error.kind() == ErrorKind::NotFound {
            File::create("hello.txt").unwrap_or_else(|error| {
                panic!("Problem creating the file: {error:?}");
            })
        } else {
            panic!("Problem opening the file: {error:?}");
        }
    });
}
```
2. 使用 **?** 表达式
```rust
fn read_username_from_file() -> Result<String, io::Error> {
    let mut username_file = File::open("hello.txt")?;  // 等价于上面的 match
    let mut username = String::new();
    username_file.read_to_string(&mut username)?;
    Ok(username)
}
```

# 所有权
Rust 的所有权系统旨在确保：

1. 数据在被读取时从不被修改
2. 数据在被修改时从不被读取
3. 数据被销毁后不再被访问

4. 堆与栈
```plain
在很多语言中，你并不需要经常考虑到栈与堆。不过在像 Rust 这样的系统编程语言中，值是位于栈上还是堆上在更大程度上影响了语言的行为以及为何必须做出这样的抉择。我们会在本章的稍后部分描述所有权与栈和堆相关的内容，所以这里只是一个用来预热的简要解释。

栈和堆都是代码在运行时可供使用的内存，但是它们的结构不同。栈以放入值的顺序存储值并以相反顺序取出值。这也被称作 后进先出（last in, first out）。想象一下一叠盘子：当增加更多盘子时，把它们放在盘子堆的顶部，当需要盘子时，也从顶部拿走。不能从中间也不能从底部增加或拿走盘子！增加数据叫做 入栈（pushing onto the stack），而移出数据叫做 出栈（popping off the stack）。栈中的所有数据都必须占用已知且固定的大小。在编译时大小未知或大小可能变化的数据，要改为存储在堆上。

堆是缺乏组织的：当向堆放入数据时，你要请求一定大小的空间。内存分配器（memory allocator）在堆的某处找到一块足够大的空位，把它标记为已使用，并返回一个表示该位置地址的 指针（pointer）。这个过程称作 在堆上分配内存（allocating on the heap），有时简称为 “分配”（allocating）。（将数据推入栈中并不被认为是分配）。因为指向放入堆中数据的指针是已知的并且大小是固定的，你可以将该指针存储在栈上，不过当需要实际数据时，必须访问指针。想象一下去餐馆就座吃饭。当进入时，你说明有几个人，餐馆员工会找到一个够大的空桌子并领你们过去。如果有人来迟了，他们也可以通过询问来找到你们坐在哪。

入栈比在堆上分配内存要快，因为（入栈时）分配器无需为存储新数据去搜索内存空间；其位置总是在栈顶。相比之下，在堆上分配内存则需要更多的工作，这是因为分配器必须首先找到一块足够存放数据的内存空间，并接着做一些记录为下一次分配做准备。

访问堆上的数据比访问栈上的数据慢，因为必须通过指针来访问。现代处理器在内存中跳转越少就越快。继续类比，假设有一个服务员在餐厅里处理多个桌子的点菜。在一个桌子报完所有菜后再移动到下一个桌子是最有效率的。从桌子 A 听一个菜，接着桌子 B 听一个菜，然后再桌子 A，然后再桌子 B 这样的流程会更加缓慢。出于同样原因，处理器在处理的数据彼此较近的时候（比如在栈上）比较远的时候（比如可能在堆上）更高效。

当你的代码调用一个函数时，传递给函数的值（包括可能指向堆上数据的指针）和函数的局部变量被压入栈中。当函数结束时，这些值被移出栈。

跟踪哪部分代码正在使用堆上的哪些数据，最大限度的减少堆上的重复数据的数量，以及清理堆上不再使用的数据确保不会耗尽空间，这些问题正是所有权系统要处理的。一旦理解了所有权，你就不需要经常考虑栈和堆了，不过明白了所有权的主要目的就是管理堆数据，能够帮助解释为什么所有权要以这种方式工作。
```
5. 所有权规则
    • Rust 中的每一个值都有一个所有者（owner）
    • 值在任一时刻有且只有一个所有者。
    • 当所有者离开作用域，这个值将被丢弃。
## 引用
有两种类型的引用：

1. 共享的引用：`&`允许你读取值，但不允许修改它
2. 可变引用：`&mut`允许你读取并修改值

它们遵守以下规则：

3. 一个引用的生命周期不能超过它所引用对象的生命周期
4. 一个可变的引用不能有别名

这就是引用所遵循的整个模型。
## 作用域
## 引用与借用

# 流程控制
## if/else
```rust
fn main() {
    let n = 5;

    if n < 0 {
        print!("{} is negative", n);
    } else if n > 0 {
        print!("{} is positive", n);
    } else {
        print!("{} is zero", n);
    }

    let big_n =
        if n < 10 && n > -10 {
            println!(", and is a small number, increase ten-fold");

            // 这个表达式返回一个 `i32` 类型。
            10 * n
        } else {
            println!(", and is a big number, half the number");

            // 这个表达式也必须返回一个 `i32` 类型。
            n / 2
            // 试一试 ^ 试着加上一个分号来结束这条表达式。
        };
    //   ^ 不要忘记在这里加上一个分号！所有的 `let` 绑定都需要它。

    println!("{} -> {}", n, big_n);
}
```
## loop
```rust
fn main() {
    let mut count = 0u32;

    println!("Let's count until infinity!");

    // 无限循环
    'first_loop: loop {
        'second_loop: loop {
            if count == 5 {
                break 'second_loop;
            }
            count += 1;
        }
        if count == 5 {
            break 'first_loop;
        }
    }
}
```
## while
```rust
fn main() {
    // 计数器变量
    let mut n = 1;

    // 当 `n` 小于 101 时循环
    while n < 101 {
        if n % 15 == 0 {
            println!("fizzbuzz");
        } else if n % 3 == 0 {
            println!("fizz");
        } else if n % 5 == 0 {
            println!("buzz");
        } else {
            println!("{}", n);
        }

        // 计数器值加 1
        n += 1;
    }
}
```
## for 区间
```rust
fn main() {
    // `n` 将在每次迭代中分别取 1, 2, ..., 100
    for n in 1..101 {
        if n % 15 == 0 {
            println!("fizzbuzz");
        } else if n % 3 == 0 {
            println!("fizz");
        } else if n % 5 == 0 {
            println!("buzz");
        } else {
            println!("{}", n);
        }
    }
}
```
Rust 中有五种类型的区间：

1. `1..5`：半开区间。包含从 1 到 4 的所有数字。不包括最后一个值，即 5。
2. `1..=5`：包含结束值的区间。包含从 1 到 5 的所有数字，包括最后一个值，即 5。
3. `1..`：开放式区间。从 1 开始，理论上到整数最大值的所有数字（实际上是直到整数类型的上限）。
4. `..5`：从整数类型的最小值开始，到 4 的所有数字。不包括最后一个值，即 5。
5. `..=5`：从整数类型的最小值开始，到 5 的所有数字。包括最后一个值，即 5。
## for 迭代
```rust
fn main() {
    let names = vec!["Bob", "Frank", "Ferris"];

    for name in names.iter() {
        match name {
            &"Ferris" => println!("There is a rustacean among us!"),
            _ => println!("Hello {}", name),
        }
    }
}
```
## match 匹配
```rust
fn main() {
    let number = 13;
    // 试一试 ^ 将不同的值赋给 `number`

    println!("Tell me about {}", number);
    match number {
        // 匹配单个值
        1 => println!("One!"),
        // 匹配多个值
        2 | 3 | 5 | 7 | 11 => println!("This is a prime"),
        // 试一试 ^ 将 13 添加到质数列表中
        // 匹配一个闭区间范围
        13..=19 => println!("A teen"),
        // 处理其他情况
        _ => println!("Ain't special"),
        // 试一试 ^ 注释掉这个总括性的分支
    }

    let boolean = true;
    // match 也是一个表达式
    let binary = match boolean {
        // match 分支必须覆盖所有可能的值
        false => 0,
        true => 1,
        // 试一试 ^ 将其中一条分支注释掉
    };

    println!("{} -> {}", boolean, binary);
}
```
## if let
```rust
if let 匹配模式 = 待匹配值 {
    // 匹配成功时执行的逻辑
} else {
    // 可选：匹配失败时执行的逻辑（等价于 match 的 _ 分支）
}
```
```rust
fn main() {
    let some_num = Some(5);
    let none_num: Option<i32> = None;

    // 1. 用 if let 匹配 Some(x)
    if let Some(x) = some_num {
        println!("匹配到Some，值为：{}", x); // 输出：匹配到Some，值为：5
    }

    // 2. 加 else 处理 None 情况
    if let Some(x) = none_num {
        println!("匹配到Some，值为：{}", x);
    } else {
        println!("匹配失败，是None"); // 输出：匹配失败，是None
    }

    // 对比：用 match 实现同样逻辑（冗余）
    match some_num {
        Some(x) => println!("匹配到Some，值为：{}", x),
        _ => {} // 必须写 _ 处理 None，否则编译报错
    }
}
```
## while let
```rust

#![allow(unused)]
fn main() {
    // 将 `optional` 设为 `Option<i32>` 类型
    let mut optional = Some(0);
    
    // 重复运行这个测试。
    loop {
        match optional {
            // 如果 `optional` 解构成功，就执行下面语句块。
            Some(i) => {
                if i > 9 {
                    println!("Greater than 9, quit!");
                    optional = None;
                } else {
                    println!("`i` is `{:?}`. Try again.", i);
                    optional = Some(i + 1);
                }
                // ^ 需要三层缩进！
            },
            // 当解构失败时退出循环：
            _ => { break; }
            // ^ 为什么必须写这样的语句呢？肯定有更优雅的处理方式！
        }
    }
}

 
  

fn main() {
    // 将 `optional` 设为 `Option<i32>` 类型
    let mut optional = Some(0);

    // 这读作：当 `let` 将 `optional` 解构成 `Some(i)` 时，就
    // 执行语句块（`{}`）。否则就 `break`。
    while let Some(i) = optional {
        if i > 9 {
            println!("Greater than 9, quit!");
            optional = None;
        } else {
            println!("`i` is `{:?}`. Try again.", i);
            optional = Some(i + 1);
        }
        // ^ 使用的缩进更少，并且不用显式地处理失败情况。
    }
    // ^ `if let` 有可选的 `else`/`else if` 分句，
    // 而 `while let` 没有。
}
```

# 函数
## 函数
1. 有参函数
```rust
fn main() {
    let mut a:i64 = 1;

    println!("原始值：{}",a);
    add_one(&mut a);
    println!("现在值：{}",a);
}

fn add_one(x:&mut i64) {
    *x = *x + 2;
}
```
```rust
fn main() {
    let mut s1 = [1,2,3,4,5,6,7,8,9];

    println!("原始值：{:?}",s1);
    all_add_one(&mut s1);
    println!("现在值：{:?}",s1);
}

fn all_add_one(x:&mut [i32;9]) {
    for i in 0..x.len() {
        x[i]+=1;
    }
}
```
2. 有返回值函数
```rust
fn main() {
    println!("{:#?}",return_one());
    println!("{:#?}",return_two());
}

fn return_one()->i32{
    return 1;
}

fn return_two()->(i32,i32){
    return (1,2);
}
```
3. 匿名函数
```rust
fn main() {
    let a = |x:i32,y:i32|->i32{
       return x+y;
    };

    println!("{}", a(1, 2));
}
```
## 方法
```rust
#[derive(Debug)]
struct People{
    id : u32,
    name : String,
    age : u32,
}

impl People {
    // 静态方法
    fn new(id: u32, name : String, age : u32) -> People{
        People{id, name, age }
    }

    // 方法
    fn show_id(&self){
        println!("People ID: {}", self.id);
    }
}
```

# 并发
## 多线程
rust 使用线程实现并发，标准库使用 `1:1` 模型的线程实现，这代表程序的每一个语言级线程使用一个系统线程。
```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

fn main() {
    let (sender, receiver) = mpsc::channel();
    let shared_receiver = Arc::new(Mutex::new(receiver));

    let mut handles = Vec::new();

    // 创建生产者线程
    for i in 0..5 {
        let tx = sender.clone();
        let handle = thread::spawn(move || {
            println!("生产者 {}: 盛饭", i);
            tx.send(i).unwrap();
        });
        handles.push(handle);
    }

    // 创建消费者线程
    for i in 0..5 {
        let rx = Arc::clone(&shared_receiver);
        let handle = thread::spawn(move || {
            let mut receiver = rx.lock().unwrap();
            if let Ok(meal) = receiver.recv() {
                println!("消费者 {}: 吃线程 {} 盛的饭", i, meal);
            }
        });
        handles.push(handle);
    }

    // 等待所有线程完成
    for handle in handles {
        handle.join().unwrap();
    }
}
```
通过第三方库实现（如 `tokio`、`async-std`），这类协程（通常称为 `task`）同样是用户级别的，采用 M:N 调度或 N:1 调度，轻量且支持百万级并发。
## 异步编程
Rust 异步编程的关键元素是 futures 和 Rust 的 `async` 与 `await` 关键字。_future_ 是一个现在可能还没有准备好但将在未来某个时刻准备好的值。`async` 关键字可以用于代码块和函数，表明它们可以被中断并恢复。在一个 async 块或 async 函数中，可以使用 `await` 关键字来 _await 一个 future_（即等待其就绪）。async 块或 async 函数中每一个等待 future 的地方都可能是一个 async 块或 async 函数中断并随后恢复的点。检查一个 future 并查看其值是否已经准备就绪的过程被称为轮询（polling）。

**串行异步**
```rust
use tokio;
use std::time::{Duration};
use chrono::{Local};

async fn async_task(sec:u64)  {
    tokio::time::sleep(Duration::from_secs(sec)).await;
}

#[tokio::main]
async fn main() {
    println!("开始执行异步任务");
    println!("t1: {:?}",Local::now());
    async_task(1).await;
    async_task(2).await;
    async_task(4).await;
    async_task(3).await;

    println!("t2: {:?}",Local::now());
}

// 这个是挨个执行，会等待 10s
```
**并行异步**
```rust
use tokio;
use std::time::{Duration};
use chrono::{Local};

async fn async_task(sec:u64)  {
    tokio::time::sleep(Duration::from_secs(sec)).await;
}

#[tokio::main]
async fn main() {
    println!("开始执行异步任务");
    println!("t1: {:?}",Local::now());

    tokio::join!(
        async_task(1),
        async_task(2),
        async_task(4),
        async_task(3)
    );
  
    println!("t2: {:?}",Local::now());
}

// 这个并行执行，会等待 4s
```
## 流

# 模块
模块系统包括：包、Crates、模块和路径。

1. packages：Cargo 的一个功能，它允许你构建、测试和分享 crate。
2. crates ：一个模块的树形结构，它形成了库或可执行文件项目。
3. modules、use：允许你控制作用域和路径的私有性。
4. path：一个为例如结构体、函数或模块等项命名的方式。

crate 是 Rust 在编译时最小的代码单位。即使你用 `rustc` 而不是 `cargo` 来编译一个单独的源代码文件，编译器还是会将那个文件视为一个 crate。crate 有两种形式：二进制 crate 和库 crate。

包（package）是提供一系列功能的一个或者多个 crate 的捆绑。一个包会包含一个 Cargo.toml 文件，阐述如何去构建这些 crate。Cargo 实际上就是一个包，它包含了用于构建你代码的命令行工具的二进制 crate。其他项目也依赖 Cargo 库来实现与 Cargo 命令行程序一样的逻辑。
## 可见性
一些常见的可见性修饰符包括：

1. `pub`：使实体**公开**，即在定义它的模块之外也能访问，可能还允许其他 crate 访问。
2. `pub(crate)`：在同一个**crate**内部公开实体，但不允许外部访问。
3. `pub(super)`：在父模块中公开实体。
4. `pub(in path::to::module)`：在指定的模块中公开实体。
## 同文件下的 mod
```rust
pub mod calculate{
    pub fn add(x:i32,y:i32)->i32{
        x+y
    }

    pub mod other{
        pub fn other1()->String{
            "hello world".to_string()
        }
    }
}



fn main(){
    print!("res {}", calculate::add(1, 2));
    print!("\n{}\n",calculate::other::other1());


    use calculate::add;
    use calculate::other::other1;
    print!("res {}", add(1, 2));
    print!("\n{}\n",other1());
}
```
## 同目录下的 mod
```plain
-src
    - lib.rs
    - main.rs
```
```rust
// lib.rs

pub mod calculate{
    pub fn add(x:i32,y:i32)->i32{
        x+y
    }

    pub mod other{
        pub fn other1()->String{
            "hello world".to_string()
        }
    }
}
```
```rust
// main.rs


fn main(){
    print!("res {}", http_demo::calculate::add(1, 2));
    print!("\n{}\n",http_demo::calculate::other::other1());


    use http_demo::calculate::add;
    use http_demo::calculate::other::other1;

    print!("res {}", add(1, 2));
    print!("\n{}\n",other1());
}
```
## 跨目录下的 mod
1. 使用 mod.rs
```plain
- src
    - calculator
        - advanced.rs
        - mod.rs
    main.rs
```
```rust
// src/caculator/advanced.rs

pub fn mul(a: i32, b: i32) -> i32 {
    a * b
}

pub fn div(a: i32, b: i32) -> i32 {
    a / b
}

pub fn sub(a: i32, b: i32) -> i32 {
    a - b
}

pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```
```rust
// src/caculator/mod.rs

pub mod advanced;
```
```rust
// src/main.rs

mod calculator;

use calculator::advanced::{mul, div,sub};

fn main() {
    println!("10 - 3 = {}", sub(10, 3)); // 7
    println!("4 * 5 = {}", mul(4, 5));   // 20
    println!("8 / 2 = {}", div(8, 2));   // 4
}
```
2. 使用父模块
```plain
- src
    - calculator
        - advanced.rs
    caculator.rs
    main.rs
```
```rust
// src/caculator/advanced.rs

pub fn mul(a: i32, b: i32) -> i32 {
    a * b
}

pub fn div(a: i32, b: i32) -> i32 {
    a / b
}

pub fn sub(a: i32, b: i32) -> i32 {
    a - b
}

pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```
```rust
// src/caculator.rs

pub mod advanced;
```
```rust
// src/main.rs

mod calculator;

use calculator::advanced::{mul, div,sub};

fn main() {
    println!("10 - 3 = {}", sub(10, 3)); // 7
    println!("4 * 5 = {}", mul(4, 5));   // 20
    println!("8 / 2 = {}", div(8, 2));   // 4
}
```

# 测试

# Demo
## 猜数字
```rust
use rand::Rng;
use std::io;
use std::io::Write;

fn main(){
    println!("这是一个猜数字的游戏，请输入0到99范围内的数字。");

    // 生成一个随机数字
    let rand_num = rand::thread_rng().gen_range(0..=100);

    let mut chance:i32 = 1;

    loop{
        print!("第{}次尝试：", chance);
        io::stdout().flush().unwrap(); // 刷新缓冲区，让标准输出打印出来
        // 用户输入
        let mut user_input:String = String::new();
        let _ = io::stdin().read_line(&mut user_input);
        // 类型转换
        let user_input_num:i32 = user_input.trim().parse().unwrap();

        if user_input_num>rand_num{
            println!("大了");
        }else if user_input_num<rand_num{
            println!("小了");
        }else{
            println!("Woooooo~");
            break;
        }
        
        chance = chance + 1;
    }
}
```
## 计算器
```rust
use std::io;

/// 获取运算符优先级：* / 优先级为2，+ - 优先级为1，括号优先级为0
fn op_priority(op: &str) -> u8 {
    match op {
        "*" | "/" => 2,
        "+" | "-" => 1,
        "(" | ")" => 0,
        _ => 0,
    }
}

/// 执行单次运算：从数字栈弹出两个数，从运算符栈弹出一个运算符，计算后压回数字栈
fn calculate(nums: &mut Vec<i32>, ops: &mut Vec<String>) -> Result<(), io::Error> {
    if nums.len() < 2 || ops.is_empty() {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "运算数不足"));
    }

    // 注意：栈是后进先出，弹出顺序是 右操作数 → 左操作数
    let b = nums.pop().unwrap();
    let a = nums.pop().unwrap();
    let op = ops.pop().unwrap();

    let res = match op.as_str() {
        "+" => a + b,
        "-" => a - b,
        "*" => a * b,
        "/" => {
            if b == 0 {
                return Err(io::Error::new(io::ErrorKind::InvalidInput, "除数不能为0"));
            }
            a / b
        }
        _ => return Err(io::Error::new(io::ErrorKind::InvalidInput, format!("不支持的运算符：{}", op))),
    };

    nums.push(res);
    Ok(())
}

/// 解析带括号的表达式，返回数字栈+运算符栈（用于调试），同时返回最终计算结果
fn parse_and_calculate(expr: String) -> Result<((Vec<i32>, Vec<String>), i32), io::Error> {
    // 1. 预处理：去除所有空格
    let expr = expr.replace(" ", "");
    if expr.is_empty() {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "表达式为空"));
    }

    let mut num_stack = Vec::new();    // 数字栈（最终求值用）
    let mut op_stack = Vec::new();     // 运算符栈（包括括号）
    let mut current_num = String::new(); // 临时拼接多位数
    let mut bracket_count = 0; // 括号计数器，校验括号是否匹配

    // 2. 遍历表达式字符
    for c in expr.chars() {
        if c.is_ascii_digit() {
            // 数字：拼接多位数
            current_num.push(c);
        } else if c == '(' {
            // 左括号：入运算符栈，重置括号计数
            bracket_count += 1;
            op_stack.push("(".to_string());
        } else if c == ')' {
            // 右括号：先处理括号内的数字，再计算括号内的表达式
            bracket_count -= 1;
            if bracket_count < 0 {
                return Err(io::Error::new(io::ErrorKind::InvalidInput, "右括号多于左括号"));
            }

            // 先把当前拼接的数字入栈
            if !current_num.is_empty() {
                let num: i32 = current_num.parse().map_err(|e| {
                    io::Error::new(io::ErrorKind::InvalidInput, format!("数字解析失败：{}，原因：{}", current_num, e))
                })?;
                num_stack.push(num);
                current_num.clear();
            }

            // 计算括号内的表达式（直到遇到左括号）
            while let Some(op) = op_stack.last() {
                if op == "(" {
                    op_stack.pop(); // 弹出左括号，结束括号内计算
                    break;
                }
                // 执行一次运算
                calculate(&mut num_stack, &mut op_stack)?;
            }
        } else if c == '+' || c == '-' || c == '*' || c == '/' {
            // 四则运算符：处理优先级，再入栈
            // 先把当前拼接的数字入栈
            if current_num.is_empty() {
                return Err(io::Error::new(
                    io::ErrorKind::InvalidInput,
                    format!("非法表达式：运算符 '{}' 前无有效数字", c)
                ));
            }
            let num: i32 = current_num.parse().map_err(|e| {
                io::Error::new(io::ErrorKind::InvalidInput, format!("数字解析失败：{}，原因：{}", current_num, e))
            })?;
            num_stack.push(num);
            current_num.clear();

            // 处理优先级：如果栈顶运算符优先级 ≥ 当前运算符，先计算
            while let Some(top_op) = op_stack.last() {
                if op_priority(top_op) >= op_priority(&c.to_string()) {
                    calculate(&mut num_stack, &mut op_stack)?;
                } else {
                    break;
                }
            }

            // 当前运算符入栈
            op_stack.push(c.to_string());
        } else {
            // 非法字符
            return Err(io::Error::new(
                io::ErrorKind::InvalidInput,
                format!("非法字符：{}（仅支持数字、+-*/和()）", c)
            ));
        }
    }

    // 3. 处理最后一个数字
    if !current_num.is_empty() {
        let num: i32 = current_num.parse().map_err(|e| {
            io::Error::new(io::ErrorKind::InvalidInput, format!("最后一个数字解析失败：{}，原因：{}", current_num, e))
        })?;
        num_stack.push(num);
    }

    // 4. 校验括号是否匹配
    if bracket_count != 0 {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "括号不匹配（左括号多于右括号）"));
    }

    // 5. 计算剩余的运算符
    while !op_stack.is_empty() {
        calculate(&mut num_stack, &mut op_stack)?;
    }

    // 6. 最终结果校验：数字栈应只剩一个结果
    if num_stack.len() != 1 {
        return Err(io::Error::new(io::ErrorKind::InvalidInput, "表达式格式错误，无法计算出唯一结果"));
    }

    let final_result = num_stack[0];
    // 返回（拆分后的数字栈/运算符栈，最终计算结果）—— 拆分栈仅用于调试
    Ok(((num_stack.clone(), op_stack.clone()), final_result))
}

// 测试示例
fn main() {
    // 测试用例1：带括号的表达式
    let expr1 = "(10+20)*30".to_string();
    match parse_and_calculate(expr1) {
        Ok(((nums, ops), res)) => {
            println!("测试用例1 成功：");
            println!("最终数字栈（仅保留结果）：{:?}", nums);
            println!("运算符栈（已清空）：{:?}", ops);
            println!("计算结果：{}", res); // 输出：900
        }
        Err(e) => println!("测试用例1 失败：{}", e),
    }

    println!("---");

    // 测试用例2：带空格+优先级的表达式
    let expr2 = "50 - 15 / 3 + 8".to_string();
    match parse_and_calculate(expr2) {
        Ok(((nums, ops), res)) => {
            println!("测试用例2 成功：");
            println!("最终数字栈（仅保留结果）：{:?}", nums);
            println!("运算符栈（已清空）：{:?}", ops);
            println!("计算结果：{}", res); // 输出：53（50-5+8=53）
        }
        Err(e) => println!("测试用例2 失败：{}", e),
    }

    println!("---");

    // 测试用例3：非法表达式（括号不匹配）
    let expr3 = "(10+20*30".to_string();
    match parse_and_calculate(expr3) {
        Ok(_) => println!("测试用例3 成功（预期失败）"),
        Err(e) => println!("测试用例3 失败（符合预期）：{}", e),
    }

    println!("---");

    // 测试用例4：除零错误
    let expr4 = "10 / (5 - 5)".to_string();
    match parse_and_calculate(expr4) {
        Ok(_) => println!("测试用例4 成功（预期失败）"),
        Err(e) => println!("测试用例4 失败（符合预期）：{}", e),
    }
}
```
## 文本处理工具