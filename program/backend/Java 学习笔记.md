> [!info] 基于《Java 核心技术 卷 I：开发基础》与《卷 II：高级特性》整理
> 面向 Java 零基础到进阶，示例基于 **JDK 21（LTS）**；新特性会标注所属版本。
> 书是第 12 版（基于 Java 17），本笔记按 Java 21 的习惯写，标注为「JDK 21+」的写法需要 21 及以上。
> 已跳过 Swing / AWT / JavaFX 等界面（GUI）内容；卷 II 中偏冷门的部分做概要介绍。
> 阅读建议：按章节顺序学，每章末尾「小结」用来复习，「易错点」用来排雷。

**目录**

- [[#一、javac、java 命令]]
- [[#二、Java 语言概述]]
- [[#三、数据类型]]
- [[#四、变量、常量与运算符]]
- [[#五、字符串 String]]
- [[#六、流程控制]]
- [[#七、数组]]
- [[#八、面向对象基础：类与对象]]
- [[#九、继承与多态]]
- [[#十、接口、抽象类与内部类]]
- [[#十一、Lambda 表达式与函数式接口]]
- [[#十二、异常处理]]
- [[#十三、泛型]]
- [[#十四、集合框架]]
- [[#十五、并发编程基础]]
- [[#十六、流（Stream）与函数式数据处理]]
- [[#十七、输入输出与文件操作]]
- [[#十八、日期与时间 API]]
- [[#十九、常用标准库速查]]
- [[#二十、反射、注解与模块（了解）]]
- [[#二十一、卷 II 其余主题概要]]
- [[#二十二、Java 新手常见坑清单]]
- [[#二十三、学习路线与资源]]

---

# 一、javac、java 命令

> `javac` 负责编译：`.java` 源码 → `.class` 字节码
> `java` 负责运行：启动 JVM 加载并执行字节码

（1）javac 命令（编译）
```bash
javac [选项] 源文件.java
```

| 场景      | 命令示例                                                   | 说明                                 |
| ------- | ------------------------------------------------------ | ---------------------------------- |
| 最简编译    | `javac HelloWorld.java`                                | 同目录生成 `HelloWorld.class`           |
| 指定输出目录  | `javac -d ./classes src/HelloWorld.java`               | `-d` 指定 `.class` 输出目录（目录需已存在）      |
| 指定类路径   | `javac -cp lib/some-library.jar -d classes MyApp.java` | `-classpath` / `-cp` 指定依赖 jar 或类目录 |
| 指定源文件编码 | `javac -encoding UTF-8 HelloWorld.java`                | 源码含中文注释时建议显式指定编码                   |

提示：`-d` 是实际开发中最常用的选项，避免 `.class` 与源码混在一起。

（2）java 命令（运行）
```bash
java [选项] 主类名 [参数...]
```

⚠️ 注意：写的是**类名**（如 `HelloWorld`），**不要**加 `.class` 后缀。

|场景|命令示例|说明|
|---|---|---|
|运行标准类|`java HelloWorld`|类中需有 `public static void main(String[] args)`|
|指定类路径|`java -cp ./classes:lib/some-library.jar com.example.MyApp`|Linux/macOS 用 `:` 分隔，Windows 用 `;`|
|运行 JAR 包|`java -jar myapp.jar`|JAR 的 `MANIFEST.MF` 中需指定 `Main-Class`|
|直接运行单文件源码（JDK 11+）|`java HelloWorld.java`|JEP 330 特性，内存中编译并执行，无需先手动编译|

（3）三个名词先分清

| 名词 | 是什么 | 作用 |
|---|---|---|
| JDK | Java Development Kit | 开发工具包，含编译器 `javac`、运行工具 `java`、调试器等 |
| JRE | Java Runtime Environment | 运行环境，只够跑程序，不能编译（JDK 9 起不再单独发布） |
| JVM | Java Virtual Machine | 虚拟机，真正执行字节码的程序；「一次编写，到处运行」靠它 |

关系：**JDK ⊃ JRE ⊃ JVM**。装 JDK 就够了。

（4）JDK 常用命令一览

```bash
java -version           # 查看版本
javac -version          # 编译器版本
java -Xmx512m MyApp     # 限制最大堆内存 512MB
java -jar app.jar       # 运行可执行 jar
jps                     # 列出当前运行的 Java 进程
jstack <pid>            # 打印线程栈（排查卡死）
jmap -heap <pid>        # 查看堆内存（排查 OOM）
javadoc -d doc src/*.java  # 生成 API 文档
```

（5）第一个程序与执行流程

```java
// 文件名必须叫 HelloWorld.java（public 类名与文件名一致）
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

执行过程：`HelloWorld.java` →（javac 编译）→ `HelloWorld.class` 字节码 →（java 启动 JVM）→ 类加载 → 解释/JIT 编译执行。

> [!tip] 快速试跑
> 不想建工程时，用 `java HelloWorld.java` 一条命令即可运行单个源文件（JDK 11+）。

---

# 二、Java 语言概述

## 2.1 Java 的技术体系

| 平台 | 用途 | 现状 |
|---|---|---|
| Java SE | 标准版，语言核心 + 标准库 | 本笔记的全部内容 |
| Java EE / Jakarta EE | 企业版，Web、EJB、消息等 | 已改名 Jakarta EE，由 Eclipse 基金会维护 |
| Java ME | 嵌入式/移动端 | 基本边缘化 |
| JavaFX | 富客户端 | 已从 JDK 中移除，需单独引入 |

**LTS（长期支持）版本**：Java 8、11、17、21、25，生产环境优先选 LTS。

| 版本 | 性质 | 时间 | 说明 |
|---|---|---|---|
| Java 17 | LTS | 2021-09 | 大量老项目仍在使用 |
| Java 21 | **LTS** | 2023-09 | 虚拟线程正式可用，本笔记的基准版本 |
| Java 25 | **LTS** | 2025-09 | 目前最新的 LTS，适合新项目 |
| Java 27 | 功能版 | 2026-09 | 非 LTS，尝鲜用，生产不推荐 |

从 Java 10 起，JDK 改为**每 6 个月一个版本**（3 月 / 9 月），每 2 年出一个 LTS。
功能版只维护 6 个月，**不要在生产环境追新**；先用 LTS，再等新特性下沉。

## 2.2 语言的特点

- **面向对象**：一切皆对象（除 8 种基本类型外）。
- **跨平台**：编译成与平台无关的字节码，由各平台的 JVM 执行。
- **强类型、静态类型**：变量必须先声明类型；类型错误在编译期就能暴露。
- **自动内存管理**：垃圾回收器（GC）负责回收对象，不需要手动 `free`。
- **生态庞大**：Maven/Gradle、Spring、Hibernate、Android 等都以 Java 为基石。

## 2.3 程序的基本结构

```java
package com.example.demo;            // 1. 包声明，必须放第一行（注释除外）

import java.util.List;               // 2. 导入，可省略同包类与 java.lang 下的类

public class Demo {                  // 3. 类声明

    private static final int VERSION = 21;   // 字段

    public static void main(String[] args) { // 4. 入口方法
        System.out.println("JDK " + VERSION);
    }
}
```

约定俗成的命名规范：

| 元素 | 规范 | 示例 |
|---|---|---|
| 包名 | 全小写，域名倒写 | `com.example.order` |
| 类/接口 | 大驼峰 | `OrderService` |
| 方法/变量 | 小驼峰 | `getUserName`、`totalCount` |
| 常量 | 全大写 + 下划线 | `MAX_RETRY_COUNT` |
| 类型参数 | 单个大写字母 | `T`、`E`、`K`、`V` |

## 2.4 编译单元与 classpath

- 一个 `.java` 文件里可以有多个类，但 **最多一个 `public` 类**，且文件名必须与 public 类名一致。
- 编译后，**每个类生成一个 `.class`**（包括内部类 `Outer$Inner.class`）。
- `classpath` 告诉 JVM/编译器「去哪里找类」：可以是目录，也可以是 jar。

---

# 三、数据类型

Java 的类型分两类：**8 种基本类型（primitive）** 和 **引用类型（reference）**。
引用类型包括：类、接口、数组、枚举、记录，以及 `null`。

## 3.1 基本类型总览

| 类型 | 关键字 | 字节 | 位数 | 取值范围 / 说明 | 默认值 |
|---|---|---|---|---|---|
| 字节型 | `byte` | 1 | 8 | -128 ~ 127 | 0 |
| 短整型 | `short` | 2 | 16 | -32768 ~ 32767 | 0 |
| 整型 | `int` | 4 | 32 | -2³¹ ~ 2³¹-1（约 ±21 亿）| 0 |
| 长整型 | `long` | 8 | 64 | -2⁶³ ~ 2⁶³-1 | 0L |
| 单精度浮点 | `float` | 4 | 32 | ±3.4×10³⁸，约 7 位有效数字 | 0.0f |
| 双精度浮点 | `double` | 8 | 64 | ±1.8×10³⁰⁸，约 15 位有效数字 | 0.0d |
| 字符型 | `char` | 2 | 16 | 0 ~ 65535，一个 UTF-16 编码单元 | '\u0000' |
| 布尔型 | `boolean` | 1（JVM 内通常） | — | 只有 `true` / `false` | false |

记忆要点：
- **整数默认 `int`，小数默认 `double`**。
- `long` 字面量要加 `L`：`long n = 10_000_000_000L;`（不加会编译报错：整数字面量超出 int 范围）。
- `float` 字面量要加 `F`：`float f = 3.14F;`。
- 基本类型**没有 `null`**，一定有默认值；引用类型默认值为 `null`。
- 局部变量**不会自动初始化**，使用前必须赋值，否则编译错误。

```java
public class Types {
    int field;              // 成员变量：自动初始化为 0
    public static void main(String[] args) {
        int a;              // 局部变量：未初始化
        // System.out.println(a);  // ❌ 编译错误：可能尚未初始化变量 a
        // System.out.println(field); // ❌ 非静态字段不能从静态方法访问
        System.out.println(0b1010);   // 10，二进制字面量（JDK 7+）
        System.out.println(0x1F);     // 31，十六进制
        System.out.println(0_000_123); // 123，下划线分隔（JDK 7+）
    }
}
```

## 3.2 整数类型

### int 最常用

```java
int a = 100;
int b = -50;
int max = Integer.MAX_VALUE;   // 2147483647
int min = Integer.MIN_VALUE;   // -2147483648
// int overflow = max + 1;     // ⚠️ 溢出会回绕成最小负数，不报错！
```

> [!warning] 整数溢出
> Java 的整数运算**不检查溢出**，`Integer.MAX_VALUE + 1` 会变成 `Integer.MIN_VALUE`。
> 需要防溢出时用 `Math.addExact(a, b)`，溢出了会抛 `ArithmeticException`。

```java
System.out.println(Integer.MAX_VALUE + 1);          // -2147483648
System.out.println(Math.addExact(Integer.MAX_VALUE, 1)); // 抛异常
```

### byte / short

- `byte` 常用于**文件与网络传输的原始字节**（`InputStream.read()` 返回值是 `int`，-1 表示结束）。
- `short` 很少用，一般直接用 `int`。

### long 与「时钟」

`System.currentTimeMillis()`、`Long`、数据库 ID、时间戳都用 `long`。

```java
long now = System.currentTimeMillis();       // 1970-01-01 至今的毫秒数
long ns  = System.nanoTime();                 // 适合测耗时，不表示绝对时间
long id  = 9_223_372_036_854_775_807L;        // Long.MAX_VALUE
```

## 3.3 浮点类型（重点：精度问题）

```java
double d = 0.1 + 0.2;
System.out.println(d);          // 0.30000000000000004 😱
System.out.println(0.1f + 0.2f); // 0.3（打印看着对，实际也不精确）
```

原因：二进制无法精确表示 0.1、0.2 这类十进制小数，与 Java 无关，IEEE 754 标准的通病。

**结论：涉及钱、精确小数，用 `BigDecimal`，绝不用 `float`/`double`。**

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

BigDecimal price = new BigDecimal("19.99");   // 用字符串构造，别用 double！
BigDecimal qty   = new BigDecimal("3");
BigDecimal total = price.multiply(qty);       // 59.97
BigDecimal taxed = total.multiply(new BigDecimal("1.13"))
                        .setScale(2, RoundingMode.HALF_UP); // 保留 2 位四舍五入
System.out.println(taxed);                     // 67.77
```

| 场景 | 选择 |
|---|---|
| 科学计算、图形、一般小数 | `double` |
| 内存敏感、精度要求低 | `float` |
| 金额、财务、精确十进制 | `BigDecimal` |

浮点特殊值：

```java
System.out.println(1.0 / 0);        // Infinity
System.out.println(-1.0 / 0);       // -Infinity
System.out.println(0.0 / 0);        // NaN
System.out.println(Double.isNaN(0.0 / 0)); // true，判断 NaN 只能用 isNaN
System.out.println(0.0 / 0 == 0.0 / 0);    // false，NaN 不等于自己
```

> [!warning] 浮点数不能用 `==` 比较
> 用 `Math.abs(a - b) < 1e-9` 判断「近似相等」，或改用 `BigDecimal` 的 `compareTo`。

## 3.4 字符类型 char 与 Unicode

`char` 是 16 位无符号整数，存的是 **UTF-16 编码单元（code unit）**，不是「一个字符」。

```java
char c1 = 'A';
char c2 = '\u4E2D';       // Unicode 转义：'中'
char c3 = '\n';           // 转义字符：换行
System.out.println(c1 + 1);        // 66，char 参与运算会提升为 int
System.out.println((char) (c1 + 1)); // B
System.out.println(Character.isDigit('5'));    // true
System.out.println(Character.isLetter('中'));   // true
System.out.println(Character.toUpperCase('a')); // A
```

常用转义字符：

| 转义 | 含义 | 转义 | 含义 |
|---|---|---|---|
| `\n` | 换行 | `\t` | 制表符 |
| `\r` | 回车 | `\b` | 退格 |
| `\\` | 反斜杠 | `\'` | 单引号 |
| `\"` | 双引号 | `\uXXXX` | Unicode 码点 |

> [!warning] 一个 emoji 可能占两个 char
> 例如 `"😀"` 在 Java 里长度是 **2**（代理对 surrogate pair），`"😀".length() == 2`。
> 想按「真正的字符」处理，用 `codePointCount()` / `codePoints()`。

```java
String emoji = "😀";
System.out.println(emoji.length());              // 2
System.out.println(emoji.codePointCount(0, emoji.length())); // 1
```

## 3.5 布尔类型 boolean

- 只有 `true` / `false`，**不能用 0/1 代替**（与 C/C++ 不同）。
- 判断相等用 `==`，但对象内容相等要用 `equals`。

```java
boolean ok = true;
// if (1) { }   // ❌ 编译错误：int 不能转 boolean
```

## 3.6 引用类型与 null

```java
String s = null;          // 引用不指向任何对象
// s.length();            // ❌ 运行时 NullPointerException
if (s != null && s.length() > 0) { }  // 短路与：s 为 null 时右边不会执行

// JDK 14+ 更好的写法：Optional
java.util.Optional.ofNullable(s).ifPresent(v -> System.out.println(v));
```

`null` 只能赋给引用类型；基本类型不能为 null。

## 3.7 装箱与拆箱（包装类）

每个基本类型都有对应的**包装类**（wrapper），用于泛型、集合、`null` 表示等场景。

| 基本类型 | 包装类 | 常用方法 |
|---|---|---|
| `byte` | `Byte` | `parseByte`、`MAX_VALUE` |
| `short` | `Short` | `parseShort` |
| `int` | `Integer` | `parseInt`、`toBinaryString`、`MAX_VALUE` |
| `long` | `Long` | `parseLong`、`MAX_VALUE` |
| `float` | `Float` | `parseFloat`、`isNaN` |
| `double` | `Double` | `parseDouble`、`isNaN` |
| `char` | `Character` | `isDigit`、`toUpperCase` |
| `boolean` | `Boolean` | `parseBoolean`、`TRUE` |

```java
Integer i = 100;        // 自动装箱：int → Integer（相当于 Integer.valueOf(100)）
int j = i;              // 自动拆箱：Integer → int（相当于 i.intValue()）

int n = Integer.parseInt("123");        // 字符串 → int，最常用
String s = String.valueOf(123);          // 任意类型 → 字符串
String bin = Integer.toBinaryString(10); // "1010"
```

> [!warning] 包装类比较的坑
> `==` 比较的是**引用**。`Integer` 缓存了 **-128 ~ 127**，此区间内 `==` 恰好为 true，超出就为 false。
> 比较包装类的值，一律用 `equals` 或先拆箱成基本类型。

```java
Integer a = 127, b = 127;
System.out.println(a == b);      // true（命中缓存）
Integer c = 128, d = 128;
System.out.println(c == d);      // false（不同对象）
System.out.println(c.equals(d)); // true ✅
```

> [!warning] 拆箱空指针
> `Integer x = null; int y = x;` 会抛 `NullPointerException`。三元表达式混用包装/基本类型时尤其容易踩。

```java
Integer x = null;
// int y = x;   // ❌ NPE
boolean flag = true;
Integer r = flag ? 1 : x;   // ⚠️ 会拆箱 x，抛 NPE（三元表达式类型统一为 int）
```

## 3.8 枚举类型 enum

枚举是**一组固定常量**，比用 `int` 常量更安全、可读性更好。

```java
public enum OrderStatus {
    CREATED, PAID, SHIPPED, DONE, CANCELLED
}

OrderStatus s = OrderStatus.PAID;
if (s == OrderStatus.PAID) { ... }        // 枚举比较推荐用 ==，天然安全
System.out.println(s.name());              // "PAID"
System.out.println(s.ordinal());           // 1，声明顺序（从 0 开始）
System.out.println(OrderStatus.valueOf("PAID")); // 字符串转枚举
```

带字段和方法的枚举（枚举本质是类）：

```java
public enum OrderStatus {
    CREATED("已创建"),
    PAID("已支付"),
    SHIPPED("已发货");

    private final String label;
    OrderStatus(String label) { this.label = label; }  // 构造器自动 private
    public String getLabel() { return label; }
}
```

> [!tip] 什么时候用枚举
> 状态、类型、星期、性别、错误码……凡是「有限个取值」的场景，都该用枚举，而不是 `int` 或 `String` 魔法值。

## 3.9 数值之间的转换

小范围 → 大范围是**自动（隐式）转换**，反过来必须**强制转换**。

```
byte → short → int → long → float → double
              char ↗
```

```java
int i = 10;
long l = i;          // ✅ 自动
double d = l;        // ✅ 自动

double pi = 3.99;
int n = (int) pi;    // ✅ 强制转换：直接截断小数，得到 3（不是四舍五入）
int r = (int) Math.round(pi); // 四舍五入：4

int big = 300;
byte b = (byte) big; // ⚠️ 溢出截断：得到 44（只保留低 8 位）
```

> [!warning] 强制转换只「截断」，不「四舍五入」，也可能溢出。
> 转换前先想清楚数据范围，需要四舍五入用 `Math.round`。

## 3.10 小结

- 8 种基本类型 + 引用类型；整数默认 `int`，小数默认 `double`。
- 钱用 `BigDecimal`，别用 `double`。
- 整型溢出静默发生；`Math.addExact` 可检测。
- 包装类比较用 `equals`；注意缓存区间 -128~127 与拆箱 NPE。
- 有限取值用 `enum`。

---

# 四、变量、常量与运算符

## 4.1 变量的声明与作用域

```java
public class ScopeDemo {
    int field = 1;                       // 成员变量（实例字段）

    public void method() {
        int local = 2;                   // 局部变量
        for (int i = 0; i < 3; i++) {    // 块级作用域：i 只在 for 内有效
            int temp = i * 2;
        }
        // System.out.println(temp);    // ❌ 超出作用域
    }
}
```

| 变量种类 | 声明位置 | 默认值 | 生命周期 |
|---|---|---|---|
| 局部变量 | 方法/代码块内 | 无，必须手动初始化 | 方法调用期间 |
| 成员变量（实例字段） | 类中、方法外 | 有零值 | 随对象 |
| 静态变量（类字段） | `static` 修饰 | 有零值 | 随类（JVM 生命周期） |
| 参数 | 方法签名 | 调用时传入 | 方法调用期间 |

## 4.2 常量 final

```java
final double PI = 3.14159;
// PI = 3.14;   // ❌ 编译错误：不能重新赋值

// 类常量（约定全大写）
public static final int MAX_RETRY = 3;
```

`final` 的三层含义：

1. **基本类型**：值不可变。
2. **引用类型**：引用不可变，但**对象内容可以变**！
3. **方法**：不可被子类重写。
4. **类**：不可被继承。

```java
final int[] arr = {1, 2, 3};
arr[0] = 100;          // ✅ 允许，改的是对象内容
// arr = new int[]{4}; // ❌ 不允许，改的是引用
```

> [!tip] 常量命名
> `static final` 常量用全大写+下划线；`final` 局部变量按普通变量命名即可。

## 4.3 运算符

### 算术运算符

```java
int a = 7, b = 3;
System.out.println(a + b);  // 10
System.out.println(a - b);  // 4
System.out.println(a * b);  // 21
System.out.println(a / b);  // 2  ⚠️ 整数除法，小数被丢弃
System.out.println(a % b);  // 1  取余
System.out.println(a / 3.0);// 2.333...

System.out.println(-7 / 3);  // -2（向零取整）
System.out.println(-7 % 3);  // -1（余数符号跟被除数一致）
```

> [!warning] 整数除法
> `1 / 2` 结果是 `0`。要得到 0.5 必须写 `1 / 2.0` 或 `1.0 / 2`。

### 自增自减

```java
int i = 5;
System.out.println(i++); // 5，先取值再 +1
System.out.println(i);   // 6
System.out.println(++i); // 7，先 +1 再取值
```

> [!warning] 别在同一个表达式里对同一变量多次自增
> `int x = i++ + ++i;` 结果取决于求值顺序，可读性极差，生产代码禁止这么写。

### 赋值运算符

```java
int x = 10;
x += 5;   // 等价 x = x + 5
x -= 3;
x *= 2;
x /= 4;
x %= 3;

byte b = 10;
// b = b + 1;    // ❌ 编译错误：int 不能赋给 byte
b += 1;          // ✅ 复合赋值自带隐式强制转换，等价 b = (byte)(b + 1)
```

### 关系运算符

```java
==  !=  >  <  >=  <=
```

结果一定是 `boolean`。**对象比较用 `equals`，`==` 比的是引用**。

### 逻辑运算符

```java
&&   // 短路与：左边 false 就不算右边
||   // 短路或：左边 true 就不算右边
!    // 非
&    // 非短路与（两边都算，少用）
|    // 非短路或
^    // 异或
```

```java
String s = null;
if (s != null && s.isEmpty()) { }  // ✅ 利用短路避免 NPE
// if (s.isEmpty() || s == null)  // ❌ 顺序反了，先 NPE
```

### 三元运算符

```java
int max = (a > b) ? a : b;
String type = score >= 60 ? "及格" : "不及格";
```

### 位运算符（了解）

```java
int x = 0b1100;      // 12
int y = 0b1010;      // 10
System.out.println(x & y);   // 8  （1000）
System.out.println(x | y);   // 14 （1110）
System.out.println(x ^ y);   // 6  （0110）
System.out.println(~x);      // -13（按位取反 = -x - 1）
System.out.println(x << 1);  // 24 （左移一位 = 乘 2）
System.out.println(x >> 1);  // 6  （右移一位 = 除 2，保留符号）
System.out.println(-8 >>> 1); // 2147483644（无符号右移，高位补 0）
```

用途：位掩码、权限标志、哈希算法、性能敏感场景。业务代码里少用，可读性优先。

### 运算符优先级（从高到低，记常用的即可）

```
()  []  .                        括号、数组、成员访问
++  --  !  ~  (强转)              一元
*  /  %                          乘除余
+  -                             加减
<<  >>  >>>                      移位
<  <=  >  >=  instanceof         关系
==  !=                           相等
&                                按位与
^                                按位异或
|                                按位或
&&                               逻辑与
||                               逻辑或
?:                               三元
=  +=  -=  *=  /=  %=            赋值（右结合）
```

> [!tip] 拿不准就加括号
> 括号不花钱，能省下同事（和未来的你）十分钟。

## 4.4 小结

- 局部变量必须初始化；成员变量有零值。
- `final` 引用不可变 ≠ 对象内容不可变。
- 整数除法会丢弃小数；`&&`/`||` 有短路。
- 复合赋值 `+=` 自带隐式强转。

---

# 五、字符串 String

Java 的字符串是**不可变（immutable）**的对象，这是理解一切字符串行为的前提。

## 5.1 创建与常用方法

```java
String s1 = "hello";                  // 字面量，来自字符串常量池
String s2 = new String("hello");      // 新对象（一般不这么写）
String s3 = "hel" + "lo";             // 编译期常量折叠，等价于 "hello"
```

| 方法 | 作用 | 示例 / 结果 |
|---|---|---|
| `length()` | 长度 | `"abc".length()` → 3 |
| `charAt(i)` | 第 i 个字符 | `"abc".charAt(1)` → 'b' |
| `substring(begin, end)` | 子串（左闭右开） | `"hello".substring(1, 3)` → "el" |
| `indexOf(str)` | 首次出现下标，没有为 -1 | `"hello".indexOf("l")` → 2 |
| `lastIndexOf(str)` | 最后一次出现下标 | `5` |
| `contains(s)` | 是否包含 | `"hello".contains("ell")` → true |
| `startsWith` / `endsWith` | 前缀/后缀判断 | `"hello".startsWith("he")` → true |
| `equals(o)` | 内容相等 | `"a".equals("a")` → true |
| `equalsIgnoreCase(s)` | 忽略大小写比较 | `"A".equalsIgnoreCase("a")` → true |
| `compareTo(s)` | 字典序比较 | 返回负数/0/正数 |
| `trim()` | 去掉两端空白（≤ U+0020） | `"  a  ".trim()` → "a" |
| `strip()` | 去掉两端 Unicode 空白（JDK 11+） | 推荐用这个 |
| `toUpperCase()` / `toLowerCase()` | 大小写转换 | 返回**新字符串** |
| `replace(a, b)` | 替换所有字面量 | `"a-b".replace("-", "_")` → "a_b" |
| `replaceAll(regex, b)` | 正则替换 | `"a1b2".replaceAll("\\d", "")` → "ab" |
| `split(regex)` | 按正则切分 | `"a,b,c".split(",")` → ["a","b","c"] |
| `isBlank()` | 是否空白（JDK 11+） | `"  ".isBlank()` → true |
| `isEmpty()` | 长度是否为 0 | `"".isEmpty()` → true |
| `toCharArray()` | 转字符数组 | `"ab".toCharArray()` → ['a','b'] |
| `chars()` | 转 IntStream | 流式处理每个字符 |
| `repeat(n)` | 重复 n 次（JDK 11+） | `"ab".repeat(2)` → "abab" |
| `toCharArray` / `getBytes` | 转数组/字节 | 注意指定 `StandardCharsets.UTF_8` |

```java
String s = "  Hello, Java  ";
System.out.println(s.strip());                     // "Hello, Java"
System.out.println(s.strip().toUpperCase());       // "HELLO, JAVA"
System.out.println("a,b,,c".split(",").length);    // 4（保留空串）
System.out.println("a,b,,c".split(",", -1).length);// 4（limit=-1 保留末尾空串）
```

## 5.2 不可变性

```java
String s = "hello";
String t = s.toUpperCase();   // 生成新对象 "HELLO"，s 本身不变
System.out.println(s);        // hello
```

为什么不可变？

- 可以安全地共享（字符串常量池）。
- 天然线程安全。
- 适合做 `HashMap` 的 key（哈希值可缓存）。
- 安全性：类名、URL、数据库连接串不会被中途篡改。

代价：**频繁拼接会产生大量临时对象**，所以有了 `StringBuilder`。

## 5.3 字符串比较：== 与 equals（高频坑）

```java
String a = "hello";
String b = "hello";
String c = new String("hello");

System.out.println(a == b);        // true（都指向常量池中同一个对象）
System.out.println(a == c);        // false（c 是堆上新对象）
System.out.println(a.equals(c));   // true ✅ 比较内容
```

> [!warning] 结论
> **比较字符串内容永远用 `equals`**（或 `Objects.equals(a, b)` 防 null）。
> `==` 只适合和 `null` 比较，或确实想判断是否同一对象。

```java
String s = null;
System.out.println("abc".equals(s));        // false，安全
// System.out.println(s.equals("abc"));     // ❌ NPE
System.out.println(java.util.Objects.equals(s, "abc")); // false，安全
```

## 5.4 字符串拼接的性能

```java
// ❌ 循环里用 +，每次生成新对象，O(n²)
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i;
}

// ✅ 用 StringBuilder，O(n)
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);
}
String result2 = sb.toString();
```

| 类 | 线程安全 | 适用场景 |
|---|---|---|
| `String` | 是（不可变） | 少量拼接、常量 |
| `StringBuilder` | 否 | **单线程拼接，首选** |
| `StringBuffer` | 是（方法加锁） | 多线程共享拼接（很少用） |

> [!tip] 编译器的优化
> 一行里的 `"a" + b + "c"` 会被 javac 优化成 `StringBuilder`（JDK 9+ 用 `invokedynamic`）。
> 但**循环内**的 `+=` 优化不了，必须手动用 `StringBuilder`。

## 5.5 格式化输出

```java
String name = "张三";
int age = 18;
double score = 95.567;

// printf / format：%s 字符串，%d 整数，%f 浮点，%n 换行
System.out.printf("姓名：%s，年龄：%d%n", name, age);
String msg = String.format("得分：%.2f", score);   // "得分：95.57"
System.out.println(msg);

// 常用占位符
// %s 任意类型  %d 十进制整数  %x 十六进制  %f 浮点  %.2f 保留两位
// %b 布尔  %c 字符  %e 科学计数  %,d 千分位  %-10s 左对齐占 10 位
System.out.printf("|%-10s|%10s|%n", "左", "右");
System.out.printf("%,d%n", 1234567);   // 1,234,567
```

## 5.6 文本块（JDK 15+）

多行字符串不用再疯狂拼 `\n`：

```java
String json = """
        {
          "name": "张三",
          "age": 18
        }
        """;
System.out.println(json);
```

规则：
- 以 `"""` 开头，**后面必须换行**。
- 以 `"""` 结尾，可以单独一行。
- 自动去掉公共缩进；结尾的 `\` 可以取消最后换行。
- 适合 SQL、JSON、HTML 模板。

## 5.7 正则表达式入门

```java
String text = "订单号 A123，金额 99.5 元";
System.out.println(text.matches(".*\\d+.*"));        // true
System.out.println(text.replaceAll("\\d+", "#"));    // 订单号 A#，金额 #.# 元

// 提取
java.util.regex.Pattern p = java.util.regex.Pattern.compile("(\\d+)\\.(\\d+)");
java.util.regex.Matcher m = p.matcher(text);
if (m.find()) {
    System.out.println(m.group(1) + " | " + m.group(2)); // 99 | 5
}
```

| 语法 | 含义 | 语法 | 含义 |
|---|---|---|---|
| `.` | 任意字符（除换行） | `\d` | 数字 |
| `\w` | 字母数字下划线 | `\s` | 空白 |
| `*` | 0 次或多次 | `+` | 1 次或多次 |
| `?` | 0 或 1 次 | `{n,m}` | n 到 m 次 |
| `^` | 行首 | `$` | 行尾 |
| `[abc]` | 字符集 | `[^abc]` | 排除 |
| `( )` | 分组 | `|`（竖线） | 或 |

> [!warning] Java 字符串里写正则要双反斜杠
> 正则 `\d` 在 Java 字符串里要写成 `"\\d"`（因为 `\` 本身要转义）。

## 5.8 小结

- `String` 不可变，拼接多时用 `StringBuilder`。
- 内容比较用 `equals`，`==` 比引用。
- 多行文本用文本块；格式化用 `printf` / `String.format`。

---

# 六、流程控制

## 6.1 if / else if / else

```java
int score = 78;
if (score >= 90) {
    System.out.println("优秀");
} else if (score >= 60) {
    System.out.println("及格");
} else {
    System.out.println("不及格");
}
```

- 条件必须是 `boolean`。
- `else` 与最近的 `if` 配对，**建议永远写大括号**，避免悬空 else。

## 6.2 switch

### 传统 switch（语句）

```java
int day = 3;
switch (day) {
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        System.out.println("工作日");
        break;                 // ⚠️ 忘了 break 会「贯穿（fall through）」
    case 6:
    case 7:
        System.out.println("周末");
        break;
    default:
        System.out.println("非法");
}
```

支持的类型：`byte/short/char/int`、对应包装类、`String`（JDK 7+）、`enum`。**不支持 long、float、double、boolean**。

### 箭头 switch（JDK 14+）

```java
String type = switch (day) {
    case 1, 2, 3, 4, 5 -> "工作日";   // 多标签逗号分隔
    case 6, 7 -> "周末";
    default -> "非法";
};
```

箭头形式**不会贯穿**，不用写 `break`，还能直接当表达式返回值。

### switch 表达式 + yield

```java
int numLetters = switch (day) {
    case 1, 2, 3, 4, 5 -> 5;        // 直接返回值
    case 6, 7 -> {
        System.out.println("周末");
        yield 2;                     // 多语句块里用 yield 返回
    }
    default -> throw new IllegalArgumentException("非法 day: " + day);
};
```

### 模式匹配 switch（JDK 21 正式）

```java
// 下面用 int[] 需要 Java 23 的「基本类型模式」（预览）；JDK 21 可去掉这一行
static String describe(Object obj) {
    return switch (obj) {
        case null -> "空";
        case Integer i when i > 0 -> "正整数 " + i;   // when 守卫
        case Integer i -> "整数 " + i;
        case String s -> "字符串，长度 " + s.length();
        default -> "其他类型";
    };
}
```

**记录模式（Record Pattern，JDK 21 正式）**：直接解构 record 的字段，配合 sealed 可以做很优雅的数据处理。

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

static String describeLine(Line line) {
    return switch (line) {
        // 嵌套解构：把 start/end 的 x、y 都取出来
        case Line(Point(int x1, int y1), Point(int x2, int y2))
                when x1 == x2 && y1 == y2 -> "退化成点";
        case Line(Point(int x1, int y1), Point(int x2, int y2))
                -> "线段 " + x1 + "," + y1 + " → " + x2 + "," + y2;
    };
}
```

> [!tip] 什么时候用 switch
> 3 个以上固定分支用 `switch`，逻辑判断（范围、组合条件）用 `if`。

## 6.3 while 与 do-while

```java
int i = 0;
while (i < 3) {
    System.out.println(i);
    i++;
}

int j = 0;
do {
    System.out.println(j);   // 至少执行一次
    j++;
} while (j < 0);
```

> [!warning] 死循环
> `while (true)` 是合法写法（常配合 `break`），但要确认退出条件。忘了 `i++` 就是经典死循环。

## 6.4 for

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

// 逗号分隔多个变量
for (int i = 0, j = 10; i < j; i++, j--) { }
```

## 6.5 增强 for（for-each）

```java
int[] nums = {1, 2, 3};
for (int n : nums) {
    System.out.println(n);
}

java.util.List<String> names = java.util.List.of("张三", "李四");
for (String name : names) {
    System.out.println(name);
}
```

> [!warning] for-each 里不能修改集合结构
> 遍历时 `add`/`remove` 会抛 `ConcurrentModificationException`。
> 需要删除用 `Iterator.remove()` 或 `removeIf`。

```java
java.util.List<Integer> list = new java.util.ArrayList<>(java.util.List.of(1, 2, 3, 4));
list.removeIf(n -> n % 2 == 0);   // ✅ 删除偶数
```

## 6.6 break / continue / 标签

```java
for (int i = 0; i < 3; i++) {
    if (i == 1) continue;    // 跳过本次
    if (i == 2) break;       // 结束整个循环
    System.out.println(i);
}

// 带标签：跳出多层嵌套（少用，可读性差）
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i * j == 2) break outer;
    }
}
```

## 6.7 小结

- 条件表达式必须是 boolean；建议总写大括号。
- 传统 `switch` 别忘了 `break`；新代码优先用箭头 `switch`。
- for-each 不能边遍历边增删。

---

# 七、数组

数组是**定长**、**同类型**元素的容器，长度在创建时确定，之后不可变。

## 7.1 声明与初始化

```java
int[] a = new int[5];                 // 默认全 0
int[] b = {1, 2, 3};                  // 字面量初始化
int[] c = new int[]{1, 2, 3};         // 完整写法
String[] names = new String[3];       // 默认全 null

System.out.println(a.length);         // 5，注意是 length 不是 length()
System.out.println(b[0]);             // 1，下标从 0 开始
```

> [!warning] 常见数组异常
> - `ArrayIndexOutOfBoundsException`：下标越界（合法范围 `0 ~ length-1`）。
> - `NullPointerException`：数组变量本身是 null。
> - 越界不会自动扩容，也不报编译错误，只在运行时炸。

## 7.2 遍历

```java
int[] nums = {10, 20, 30};

for (int i = 0; i < nums.length; i++) System.out.println(nums[i]);

for (int n : nums) System.out.println(n);

// JDK 8+ 流式
java.util.Arrays.stream(nums).forEach(System.out::println);
```

## 7.3 常用工具：Arrays

```java
import java.util.Arrays;

int[] a = {3, 1, 2};
Arrays.sort(a);                          // 原地排序 → [1,2,3]
System.out.println(Arrays.toString(a));  // "[1, 2, 3]"，直接打印数组只会看到地址
int[] copy = Arrays.copyOf(a, 5);        // 复制并扩容，多出的补 0
int idx = Arrays.binarySearch(a, 2);     // 二分查找（数组必须已排序）→ 1
boolean eq = Arrays.equals(a, copy);     // 内容比较 → false（长度不同）
int[][] m = new int[2][3];
System.out.println(Arrays.deepToString(m)); // 多维数组转字符串
```

`Arrays.asList` 的坑：

```java
java.util.List<String> list = java.util.Arrays.asList("a", "b");
// list.add("c");   // ❌ UnsupportedOperationException（固定长度视图）
java.util.List<String> mutable = new java.util.ArrayList<>(list); // ✅ 可变副本
```

## 7.4 二维数组

```java
int[][] grid = new int[3][4];               // 3 行 4 列
int[][] g2 = {
    {1, 2, 3},
    {4, 5, 6}
};
System.out.println(g2.length);      // 2（行数）
System.out.println(g2[0].length);   // 3（第 0 行的列数）

// 遍历
for (int i = 0; i < g2.length; i++) {
    for (int j = 0; j < g2[i].length; j++) {
        System.out.print(g2[i][j] + " ");
    }
    System.out.println();
}
```

Java 的二维数组本质是「数组的数组」，所以每行长度可以不同（锯齿数组）：

```java
int[][] jagged = new int[3][];
jagged[0] = new int[]{1};
jagged[1] = new int[]{1, 2};
jagged[2] = new int[]{1, 2, 3};
```

## 7.5 数组的局限与替代

| 局限 | 替代方案 |
|---|---|
| 长度固定 | `ArrayList`（动态数组） |
| 增删元素要搬移 | `LinkedList` / `ArrayList` |
| 只能按下标访问 | `HashMap`（按 key） |
| 不提供丰富方法 | 集合框架 + Stream |

> [!tip] 实际开发
> 只在「长度确定、追求性能、底层数据处理」时用数组；业务代码 90% 用 `ArrayList`。

## 7.6 小结

- 数组定长，下标 0 开始，越界抛异常。
- `Arrays.toString` / `deepToString` 打印，`Arrays.sort` 排序。
- `Arrays.asList` 返回定长视图，要可变就套 `new ArrayList<>()`。

---

# 八、面向对象基础：类与对象

## 8.1 类与对象的关系

- **类（class）**：模板/蓝图，描述「有什么属性、能做什么」。
- **对象（object / 实例）**：按模板创建出来的实体，占用内存。

```java
public class Person {
    // 字段（属性）
    String name;
    int age;

    // 方法（行为）
    void sayHello() {
        System.out.println("你好，我是 " + name);
    }
}

// 使用
Person p = new Person();     // new 创建对象，p 是引用
p.name = "张三";
p.age = 18;
p.sayHello();                // 你好，我是 张三
```

内存模型（简图）：

```
栈（Stack）              堆（Heap）
p  ───────────────────►  Person 对象 { name="张三", age=18 }
```

## 8.2 构造器（Constructor）

```java
public class Person {
    private String name;
    private int age;

    // 无参构造器：一旦手写了有参构造器，编译器就不再自动生成它
    public Person() {
        this("未知", 0);       // 调用本类另一个构造器，必须放第一行
    }

    // 有参构造器
    public Person(String name, int age) {
        this.name = name;      // this 区分字段与参数
        this.age = age;
    }
}
```

要点：
- 构造器名 = 类名，**没有返回值类型**（连 void 都不写）。
- 不写任何构造器时，编译器自动加一个**无参构造器**。
- 一旦写了有参构造器，无参构造器就没了，需要就手动补。
- `this(...)` 调用本类构造器，`super(...)` 调用父类构造器，都必须在第一行。

## 8.3 this 关键字

```java
public class Counter {
    private int count;

    public void increment() {
        this.count++;          // this 指当前对象
    }

    public Counter copy() {
        return new Counter();  // 返回新对象
    }
}
```

`this` 的用途：区分同名字段与参数、调用本类其他构造器、返回当前对象（链式调用）、作为参数传递。

## 8.4 访问修饰符与封装

| 修饰符 | 本类 | 同包 | 子类 | 任意 |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| （默认，不写） | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

封装的标准写法：**字段 private + 公共 getter/setter**。

```java
public class Account {
    private double balance;

    public double getBalance() { return balance; }

    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("金额必须为正");
        this.balance += amount;         // 可以在 setter 里做校验
    }
}
```

> [!tip] 封装的本质
> 不是「写 getter/setter 就完事」，而是**把校验、转换、副作用集中在方法里**，外部不能直接乱改字段。

## 8.5 方法重载（Overload）

同名方法、**参数列表不同**（个数/类型/顺序），与返回值无关。

```java
public class Printer {
    void print(int x)    { System.out.println("int: " + x); }
    void print(String s) { System.out.println("String: " + s); }
    void print(int x, int y) { System.out.println(x + "," + y); }

    // ❌ 只改返回值不算重载，编译错误
    // String print(int x) { return ""; }
}
```

重载解析规则：先精确匹配，再自动类型提升，最后装箱/可变参数（`...`）。

## 8.6 static 关键字

`static` 属于**类**，不属于某个对象。

```java
public class MathUtil {
    public static final double PI = 3.14159;   // 静态常量
    private static int callCount = 0;          // 静态变量，所有实例共享

    public static int square(int x) {          // 静态方法，用 类名.方法 调用
        callCount++;
        return x * x;
    }

    // static 方法里不能直接用 this / 实例字段
}
```

| 特点 | 实例成员 | 静态成员 |
|---|---|---|
| 归属 | 每个对象一份 | 类唯一一份 |
| 调用 | `对象.成员` | `类名.成员` |
| 能否访问对方 | 实例方法可访问静态成员 | 静态方法不能直接访问实例成员 |
| 常见用途 | 对象状态 | 工具方法、常量、计数器 |

> [!warning] main 为什么是 static
> JVM 调用 `main` 时还没有创建对象，所以必须是 `static`。

## 8.7 值与引用传递（Java 只有值传递）

```java
static void change(int x) { x = 100; }              // 改的是副本
static void change(Person p) { p.name = "李四"; }   // 改的是对象内容（副本引用的目标）
static void reassign(Person p) { p = new Person(); } // 改的是副本引用，外部无感
```

| 传入类型 | 效果 |
|---|---|
| 基本类型 | 传值副本，方法内修改不影响外部 |
| 引用类型 | 传引用的副本，可通过它修改对象内容；但重新赋值引用不影响外部 |

> [!tip] 一句话记牢
> **Java 永远是值传递**：基本类型传值，对象传「引用的值（地址）」的副本。

## 8.8 包（package）

```java
package com.example.order;                 // 声明包，放第一行
import com.example.user.User;              // 导入其他包的类
import java.util.*;                        // 通配符导入（只导入一层，不含子包）
```

- 包解决**命名冲突**和**访问控制**。
- 全限定名：`com.example.order.Order`。
- 包名与目录结构对应：`com/example/order/Order.java`。
- `java.lang` 下的类（`String`、`System`、`Math`、`Object`）自动导入。

## 8.9 常用 Object 方法（所有类的祖宗）

```java
Object obj = new Object();
obj.toString();     // 默认返回 类名@哈希码，建议重写
obj.equals(other);  // 默认比较引用，建议重写
obj.hashCode();     // 哈希值，重写 equals 必须同时重写 hashCode
obj.getClass();     // 运行时类信息
```

正确的 `equals` / `hashCode` 重写（或用 IDE/Lombok 生成）：

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Person person = (Person) o;
    return age == person.age && java.util.Objects.equals(name, person.name);
}

@Override
public int hashCode() {
    return java.util.Objects.hash(name, age);
}

@Override
public String toString() {
    return "Person{name='" + name + "', age=" + age + "}";
}
```

> [!warning] 重写 equals 必须重写 hashCode
> 否则对象放进 `HashMap`/`HashSet` 会「找不到自己」（散列到不同桶）。

## 8.10 记录类 record（JDK 16+）

不可变数据载体的极简写法，自动生成构造器、getter、`equals`、`hashCode`、`toString`。

```java
public record Point(int x, int y) { }

Point p = new Point(1, 2);
System.out.println(p.x());       // 1（访问器是 x() 不是 getX()）
System.out.println(p);           // Point[x=1, y=2]

// 可加校验与额外方法
public record Range(int min, int max) {
    public Range {                    // 紧凑构造器
        if (min > max) throw new IllegalArgumentException("min > max");
    }
    public int length() { return max - min; }
}
```

> [!tip] record 适合什么
> DTO、坐标、金额、返回多个值的临时容器。**不适合**可变对象或需要继承的场景（record 隐式 final）。

## 8.11 小结

- 类是模板，对象是实例；`new` 在堆上分配。
- 封装 = private 字段 + 带校验的公共方法。
- Java 只有值传递；对象传的是引用副本。
- 不可变数据用 `record`。

---

# 九、继承与多态

## 9.1 继承基础

```java
public class Animal {
    protected String name;

    public Animal(String name) { this.name = name; }

    public void eat() { System.out.println(name + " 在吃东西"); }

    public void sleep() { System.out.println(name + " 在睡觉"); }
}

public class Dog extends Animal {
    public Dog(String name) {
        super(name);              // 必须第一行调用父类构造器
    }

    @Override
    public void eat() {
        super.eat();              // 可选：先执行父类逻辑
        System.out.println(name + " 在啃骨头");
    }

    public void bark() { System.out.println(name + " 汪汪叫"); }
}
```

```java
Animal a = new Dog("旺财");   // 向上转型（自动）
a.eat();                       // 运行时调用 Dog 的 eat（多态）
// a.bark();                   // ❌ 编译期按 Animal 类型检查，看不到 bark

if (a instanceof Dog d) {      // JDK 16+ 模式匹配
    d.bark();                  // ✅ d 已自动转型
}
```

要点：
- Java **单继承**：一个类只能 `extends` 一个类。
- 所有类默认继承 `Object`。
- 子类构造器一定会调用父类构造器（不写 `super()` 则隐式调用无参构造）。
- `@Override` 让编译器帮你检查是否真的重写了，强烈建议写。

## 9.2 重写（Override）与重载（Overload）

| | 重载 Overload | 重写 Override |
|---|---|---|
| 发生位置 | 同一个类 | 子类与父类之间 |
| 方法名 | 相同 | 相同 |
| 参数列表 | 必须不同 | 必须相同 |
| 返回值 | 任意 | 相同或协变（子类型） |
| 访问权限 | 任意 | 不能比父类更严格 |
| 绑定时机 | 编译期 | **运行期（动态绑定）** |

重写规则速记：两同（方法名、参数）两小（返回值、异常）一大（访问权限）。

## 9.3 多态

「同一个方法调用，因对象实际类型不同而表现出不同行为」。

```java
Animal[] animals = { new Dog("旺财"), new Cat("咪咪") };
for (Animal a : animals) {
    a.eat();        // 同一个调用，各自执行自己的实现
}
```

多态的三个前提：
1. 有继承/实现关系。
2. 子类重写父类方法。
3. 父类引用指向子类对象。

> [!tip] 多态的价值
> 调用方只依赖父类/接口，新增子类时**不用改调用代码**（开闭原则）。

## 9.4 向上转型与向下转型

```java
// 向上转型：子类 → 父类，自动、安全
Animal a = new Dog("旺财");

// 向下转型：父类 → 子类，需要强转，可能失败
Dog d = (Dog) a;                    // ✅ 因为 a 实际是 Dog
// Cat c = (Cat) a;                 // ❌ 运行时 ClassCastException

// 安全写法：先判断
if (a instanceof Dog dd) { dd.bark(); }
```

## 9.5 final 与继承

```java
public final class Utils { }        // 类不能被继承
public class Base {
    public final void template() { } // 方法不能被重写
}
```

## 9.6 抽象类 abstract

抽象类**不能实例化**，用于表达「不完整的模板」，可以包含抽象方法和具体方法。

```java
public abstract class Shape {
    protected String name;

    public Shape(String name) { this.name = name; }

    // 抽象方法：只有签名，没有方法体，子类必须实现
    public abstract double area();

    // 具体方法：子类可直接继承
    public void print() {
        System.out.printf("%s 的面积是 %.2f%n", name, area());
    }
}

public class Circle extends Shape {
    private final double r;
    public Circle(double r) { super("圆"); this.r = r; }

    @Override public double area() { return Math.PI * r * r; }
}

public class Rectangle extends Shape {
    private final double w, h;
    public Rectangle(double w, double h) { super("矩形"); this.w = w; this.h = h; }

    @Override public double area() { return w * h; }
}
```

规则：
- 有抽象方法的类**必须**声明为抽象类。
- 抽象类**可以有构造器**（供子类调用）。
- 抽象类可以没有抽象方法（只是不允许实例化）。
- `abstract` 与 `final`、`private`、`static` 冲突（不能组合）。

## 9.7 密封类 sealed（JDK 17+）

限制「哪些类可以继承我」，常配合 switch 模式匹配做穷尽检查。

```java
public sealed interface Shape permits Circle, Rectangle, Triangle { }

public final class Circle implements Shape { }
public final class Rectangle implements Shape { }
public non-sealed class Triangle implements Shape { }  // 允许继续被继承

// 编译器知道只有这三种实现，switch 可以不写 default
static double area(Shape s) {
    return switch (s) {
        case Circle c -> Math.PI * c.r * c.r;
        case Rectangle r -> r.w * r.h;
        case Triangle t -> t.base * t.height / 2;
    };
}
```

## 9.8 组合优于继承

继承是「is-a」关系，组合是「has-a」关系。误用继承会让代码脆弱。

```java
// ❌ 为了复用代码而继承（Stack is-not-a ArrayList）
class Stack extends ArrayList<Object> { }

// ✅ 组合 + 委托
class Stack<E> {
    private final java.util.ArrayDeque<E> items = new java.util.ArrayDeque<>();
    public void push(E e) { items.push(e); }
    public E pop() { return items.pop(); }
    public boolean isEmpty() { return items.isEmpty(); }
}
```

## 9.9 小结

- `extends` 单继承；构造器链 `super(...)`。
- 多态 = 父类引用 + 子类重写 + 运行期绑定。
- 向下转型先用 `instanceof` 判断。
- 抽象类定义模板，`sealed` 限定继承，优先用组合复用代码。

---

# 十、接口、抽象类与内部类

## 10.1 接口 interface

接口定义「能做什么」（能力/契约），不关心「怎么实现」。

```java
public interface Payment {
    // 常量：隐式 public static final
    int MAX_AMOUNT = 10000;

    // 抽象方法：隐式 public abstract
    boolean pay(double amount);

    // 默认方法（JDK 8+）：有实现，子类可覆盖也可不覆盖
    default String currency() { return "CNY"; }

    // 静态方法（JDK 8+）：属于接口
    static Payment none() { return amount -> false; }

    // 私有方法（JDK 9+）：供默认方法复用
    private void log(String msg) { System.out.println(msg); }
}

public class Alipay implements Payment {
    @Override
    public boolean pay(double amount) {
        System.out.println("支付宝支付 " + amount + " 元");
        return true;
    }
}
```

要点：
- 接口**不能实例化**，但可以声明引用（多态）。
- 一个类可以 `implements` 多个接口（弥补单继承）。
- 接口中的字段自动 `public static final`。
- 接口方法不能有 `protected`/`private`（JDK 9+ 允许 private 方法，但只用于内部复用）。

## 10.2 接口 vs 抽象类

| 维度 | 接口 | 抽象类 |
|---|---|---|
| 多继承 | 可实现多个 | 只能继承一个 |
| 字段 | 只能是常量 | 可有任意字段 |
| 构造器 | 无 | 有 |
| 方法 | 抽象/默认/静态/私有 | 抽象/具体 |
| 语义 | 「is-a 能力」 | 「is-a 是什么」 |
| 适用 | 定义契约、解耦、可插拔 | 复用代码、模板方法 |

> [!tip] 选择口诀
> 表达**能力与契约**用接口；表达**共同父类 + 复用代码**用抽象类。
> 现代 Java 更推荐「接口 + 默认方法」，组合优于继承。

## 10.3 函数式接口

只有一个抽象方法的接口，可用 Lambda 实现（详见第十一章）。

```java
@FunctionalInterface
public interface Calculator {
    int calc(int a, int b);
}

Calculator add = (a, b) -> a + b;
System.out.println(add.calc(1, 2)); // 3
```

## 10.4 内部类

### 成员内部类

```java
public class Outer {
    private int x = 10;

    class Inner {                     // 非静态内部类，持有外部对象引用
        void print() { System.out.println(x); }  // 可直接访问外部字段
    }

    public void test() {
        Inner in = new Inner();       // 外部类内部创建
    }
}

// 外部创建：new Outer().new Inner()
Outer.Inner inner = new Outer().new Inner();
```

### 静态嵌套类

```java
public class Outer {
    static class Nested { }           // 不持有外部引用，推荐
}
Outer.Nested n = new Outer.Nested();  // 直接 new
```

### 局部内部类与匿名内部类

```java
// 局部内部类：定义在方法里，作用域仅限方法
public void doWork() {
    class Helper { void help() { } }
    new Helper().help();
}

// 匿名内部类：只使用一次，常用来实现接口
Runnable r = new Runnable() {
    @Override
    public void run() { System.out.println("run"); }
};
r.run();

// Lambda 是匿名内部类的语法糖（仅限函数式接口）
Runnable r2 = () -> System.out.println("run2");
```

> [!tip] 内部类怎么选
> 优先用**静态嵌套类**；需要访问外部实例状态时用成员内部类；一次性实现用 Lambda 或匿名类。

## 10.5 小结

- 接口 = 契约，可多实现；抽象类 = 模板，可复用代码。
- 默认方法让接口可以演进而不用改所有实现类。
- 内部类别滥用，静态嵌套类是默认选择。

---

# 十一、Lambda 表达式与函数式接口

## 11.1 为什么需要 Lambda

JDK 8 之前，传一段「行为」要写匿名内部类，非常啰嗦：

```java
List<String> list = new ArrayList<>(List.of("bbb", "a", "cc"));  // 假设有这么一个列表

// 旧写法
list.sort(new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.length() - b.length();
    }
});

// Lambda 写法
list.sort((a, b) -> a.length() - b.length());
```

## 11.2 Lambda 语法

```java
(参数列表) -> { 方法体 }

() -> System.out.println("无参")               // 无参
x -> x * 2                                     // 单参数可省略括号
(a, b) -> a + b                                // 多参数
(String a, String b) -> a.compareTo(b)         // 显式类型
x -> { return x * 2; };                        // 多语句 + return
```

要点：
- Lambda 只能用于**函数式接口**（只有一个抽象方法的接口）。
- 参数类型可省略（由编译器推断）。
- 捕获的局部变量必须是 `final` 或「事实上的 final」。

```java
int base = 10;
// base = 20;                     // ❌ 修改后不能再被 lambda 捕获
java.util.function.IntUnaryOperator add = x -> x + base;
```

## 11.3 四大内置函数式接口

| 接口 | 方法 | 含义 | 示例 |
|---|---|---|---|
| `Function<T,R>` | `R apply(T t)` | 转换 | `s -> s.length()` |
| `Consumer<T>` | `void accept(T t)` | 消费 | `s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | 供给 | `() -> new ArrayList<>()` |
| `Predicate<T>` | `boolean test(T t)` | 判断 | `s -> s.isEmpty()` |

扩展（避免装箱）：

| 接口 | 说明 |
|---|---|
| `IntFunction` / `LongFunction` / `DoubleFunction` | 入参为基本类型 |
| `ToIntFunction<T>` / `ToLongFunction<T>` | 返回基本类型 |
| `IntPredicate` / `IntConsumer` / `IntSupplier` | 基本类型特化 |
| `BiFunction<T,U,R>` | 两个入参 |
| `UnaryOperator<T>` | 一元运算（入参=出参） |
| `BinaryOperator<T>` | 二元运算 |

```java
import java.util.function.*;

Function<String, Integer> len = String::length;
Consumer<String> printer = System.out::println;
Supplier<java.util.List<String>> listFactory = java.util.ArrayList::new;
Predicate<String> isEmpty = String::isEmpty;

System.out.println(len.apply("abc"));   // 3
printer.accept("hi");                    // hi
System.out.println(listFactory.get());   // []
System.out.println(isEmpty.test(""));    // true
```

## 11.4 方法引用

Lambda 的简写形式，四种类型：

| 类型 | 写法 | 等价 Lambda |
|---|---|---|
| 静态方法引用 | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| 实例方法引用（特定对象） | `System.out::println` | `s -> System.out.println(s)` |
| 实例方法引用（任意对象） | `String::length` | `s -> s.length()` |
| 构造器引用 | `ArrayList::new` | `() -> new ArrayList<>()` |

```java
java.util.List<String> names = java.util.List.of("Tom", "Jerry");
names.forEach(System.out::println);             // 方法引用
names.stream().map(String::toUpperCase)         // 实例方法引用
             .forEach(System.out::println);
```

## 11.5 组合函数

```java
Function<Integer, Integer> times2 = x -> x * 2;
Function<Integer, Integer> plus3 = x -> x + 3;

System.out.println(times2.andThen(plus3).apply(5));  // (5*2)+3 = 13
System.out.println(times2.compose(plus3).apply(5));  // (5+3)*2 = 16

Predicate<Integer> positive = x -> x > 0;
Predicate<Integer> even = x -> x % 2 == 0;
System.out.println(positive.and(even).test(4));  // true
System.out.println(positive.or(even).test(-2));  // true
System.out.println(positive.negate().test(-1));  // true
```

## 11.6 闭包与变量捕获

Lambda 可以捕获外部变量，但只能捕获「不会变」的变量。

```java
List<Runnable> tasks = new ArrayList<>();
for (int i = 0; i < 3; i++) {
    final int n = i;                 // 每次循环新建一个 effectively final 变量
    tasks.add(() -> System.out.println(n));
}
tasks.forEach(Runnable::run);        // 0 1 2
```

> [!warning] 经典坑
> 直接在 lambda 里用循环变量 `i` 会编译错误（i 在变），必须复制到局部 `final` 变量。

## 11.7 小结

- Lambda = 函数式接口的简写实现。
- 四大接口：`Function` / `Consumer` / `Supplier` / `Predicate`。
- 方法引用四式：静态、特定对象、任意对象、构造器。
- 捕获变量必须 effectively final。

---

# 十二、异常处理

## 12.1 异常体系

```
Throwable
├── Error                     严重错误，程序一般无法处理（OutOfMemoryError、StackOverflowError）
└── Exception
    ├── RuntimeException      运行时异常（非受检，unchecked）
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── ClassCastException
    │   ├── ArithmeticException
    │   └── IllegalArgumentException
    └── 其他受检异常（checked）
        ├── IOException
        ├── SQLException
        └── InterruptedException
```

| 类别 | 编译期是否强制处理 | 典型 |
|---|---|---|
| `Error` | 否 | `OutOfMemoryError`、`StackOverflowError` |
| `RuntimeException` | 否（受检性 unchecked） | NPE、越界、算术异常 |
| 其他 `Exception` | **是**，必须 try-catch 或 throws | `IOException`、`SQLException` |

> [!tip] 怎么理解「受检」
> 编译器强制你处理「可预期、可恢复」的问题（文件不存在、网络断了），逼你写兜底逻辑。
> 编程错误（空指针、越界）属于 `RuntimeException`，不强制，应该靠代码质量避免。

## 12.2 try-catch-finally

```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("算术异常：" + e.getMessage());
} finally {
    System.out.println("无论如何都会执行");
}
```

执行顺序：
1. `try` 正常结束 → 跳过 catch → 执行 finally。
2. `try` 抛异常 → 匹配 catch → 执行对应 catch → finally。
3. catch 里又抛异常 → finally 仍会执行。
4. `try`/`catch` 里有 `return` → **finally 先执行，再 return**。
5. `System.exit()` 是唯一不执行 finally 的情况。

```java
static int test() {
    try {
        return 1;
    } finally {
        System.out.println("finally");
    }
}
// 输出：finally 然后返回 1
```

> [!warning] finally 里不要写 return
> 会覆盖 try 里的返回值，甚至吞掉异常，极难排查。

## 12.3 多重捕获与 try-with-resources

```java
// 多重捕获（JDK 7+），e 的类型是它们的共同父类
try {
    // ...
} catch (java.io.IOException | java.sql.SQLException e) {
    e.printStackTrace();
}

// try-with-resources（JDK 7+）：自动关闭资源，按声明的逆序关闭
try (java.io.BufferedReader br = java.nio.file.Files.newBufferedReader(
        java.nio.file.Path.of("a.txt"))) {
    System.out.println(br.readLine());
} catch (java.io.IOException e) {
    e.printStackTrace();
}
```

资源类只需实现 `AutoCloseable`（或 `Closeable`）即可。

> [!tip] 优先 try-with-resources
> 手写 `finally { close(); }` 又长又容易漏，还会掩盖原始异常。新代码一律用 try-with-resources。

## 12.4 throw 与 throws

```java
// throw：主动抛出异常对象（方法体内）
public void withdraw(double amount) {
    if (amount > balance) {
        throw new IllegalArgumentException("余额不足");
    }
    balance -= amount;
}

// throws：声明本方法可能抛出的受检异常（方法签名上），交给调用方处理
public void readFile() throws java.io.IOException {
    java.nio.file.Files.readString(java.nio.file.Path.of("a.txt"));
}
```

区别：

| | `throw` | `throws` |
|---|---|---|
| 位置 | 方法体内 | 方法签名 |
| 作用 | 抛出异常 | 声明可能抛出的异常 |
| 数量 | 一次一个 | 可声明多个，逗号分隔 |

## 12.5 自定义异常

```java
// 受检异常：调用方必须处理
public class InsufficientBalanceException extends Exception {
    public InsufficientBalanceException(String message) { super(message); }
}

// 运行时异常：调用方可以不处理
public class BizException extends RuntimeException {
    private final String code;

    public BizException(String code, String message) {
        super(message);
        this.code = code;
    }
    public String getCode() { return code; }
}
```

> [!tip] 自定义异常怎么选
> 业务上「可恢复、需要调用方兜底」用受检异常；「调用方一般处理不了、属于编程错误」用 `RuntimeException`。
> 现代业务代码更多用 `RuntimeException` + 统一全局异常处理。

## 12.6 异常处理最佳实践

```java
// ✅ 保留原始异常（链式）
try {
    loadConfig();
} catch (java.io.IOException e) {
    throw new RuntimeException("加载配置失败", e);   // 传入 cause
}

// ✅ 记录日志时带上异常对象，保留堆栈
logger.error("下单失败, orderId={}", orderId, e);

// ❌ 吞异常
try { ... } catch (Exception e) { }                 // 绝不这样

// ❌ 只打印不处理
try { ... } catch (Exception e) { e.printStackTrace(); }  // 生产环境用日志框架
```

几条硬规则：

1. **不要吞异常**，至少记录日志或包装后重抛。
2. **捕获具体的异常**，别一上来 `catch (Exception e)`。
3. **不要用异常做流程控制**（性能差、语义错）。
4. **早抛出，晚捕获**：底层发现问题立刻抛，上层统一处理。
5. **finally 里不要 return / throw**。
6. 异常信息要写**上下文**（哪个订单、哪个文件），方便排查。

## 12.7 常见异常速查

| 异常 | 原因 | 排查方向 |
|---|---|---|
| `NullPointerException` | 调用 null 的方法/字段 | 检查对象是否未初始化；用 `Objects.requireNonNull` |
| `ArrayIndexOutOfBoundsException` | 下标越界 | 检查边界，注意 `<=` 写成 `<` |
| `ClassCastException` | 强转类型不匹配 | 强转前 `instanceof` |
| `NumberFormatException` | 字符串转数字失败 | 先校验/捕获 |
| `ConcurrentModificationException` | 遍历时修改集合 | 用 `Iterator.remove` / `removeIf` |
| `UnsupportedOperationException` | 调用了不可变集合的修改方法 | `List.of` / `Arrays.asList` 返回只读视图 |
| `IllegalStateException` | 对象状态不允许该操作 | 检查调用顺序 |
| `StackOverflowError` | 递归太深 | 检查递归终止条件 |
| `OutOfMemoryError` | 内存不足 | 查内存泄漏、调 `-Xmx` |

## 12.8 小结

- 异常分 `Error` / 受检 `Exception` / 非受检 `RuntimeException`。
- 资源用 try-with-resources；finally 只做清理。
- 不要吞异常，包装时传 cause。
- 异常信息要带上下文。

---

# 十三、泛型

## 13.1 为什么需要泛型

没有泛型时，集合里什么都放，取出来要强转，错误只能运行期发现：

```java
List list = new ArrayList();
list.add("hello");
list.add(123);
String s = (String) list.get(1);   // ❌ 运行期 ClassCastException
```

有了泛型，类型错误在**编译期**就被发现：

```java
List<String> list = new ArrayList<>();
list.add("hello");
// list.add(123);                  // ❌ 编译错误
String s = list.get(0);            // 无需强转
```

## 13.2 泛型类与泛型方法

```java
// 泛型类
public class Box<T> {
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}

Box<String> box = new Box<>();
box.set("hello");
String v = box.get();

// 泛型方法：<T> 写在返回值前
public static <T> T first(List<T> list) {
    return list.get(0);
}

// 多类型参数
public class Pair<K, V> {
    private final K key;
    private final V value;
    public Pair(K key, V value) { this.key = key; this.value = value; }
    public K getKey() { return key; }
    public V getValue() { return value; }
}
```

常见类型参数命名约定：

| 字母 | 含义 |
|---|---|
| `T` | Type，通用类型 |
| `E` | Element，集合元素 |
| `K` / `V` | Key / Value，键值 |
| `R` | Result，返回值 |
| `?` | 通配符 |

## 13.3 类型擦除（关键概念）

泛型是**编译期**的语法糖，编译后类型参数会被擦除：

- `List<String>`、`List<Integer>` 运行时都是 `List`。
- 擦除后类型参数变为**上界**（默认 `Object`）。
- 因此**不能** `new T[]`、不能 `instanceof List<String>`、不能重载仅泛型参数不同的方法。

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());  // true，都是 java.util.ArrayList
```

> [!warning] 泛型数组
> `new T[10]` 不合法。需要数组时传 `Class<T>` 或 `IntFunction<T[]>`，或用 `List<T>` 替代。

## 13.4 通配符 ? 与 PECS 原则

```java
// ? extends T：上界通配符，只能「读」（生产者）
static double sum(List<? extends Number> list) {
    double total = 0;
    for (Number n : list) total += n.doubleValue();  // 读出来是 Number
    // list.add(1);   // ❌ 不能写
    return total;
}

// ? super T：下界通配符，只能「写」（消费者）
static void addInts(List<? super Integer> list) {
    list.add(1);       // ✅ 能写
    // Integer x = list.get(0);  // ❌ 读出来只能是 Object
}
```

**PECS 原则**：Producer `extends`，Consumer `super`。

| 写法 | 能读 | 能写 | 典型用途 |
|---|---|---|---|
| `List<T>` | ✅ T | ✅ T | 读写都要 |
| `List<? extends T>` | ✅ T | ❌ | 只读、求和、遍历 |
| `List<? super T>` | ⚠️ Object | ✅ T | 只写、往容器里塞 |
| `List<?>` | ⚠️ Object | ❌ | 完全未知类型 |

```java
List<Integer> ints = List.of(1, 2, 3);
List<Number> nums = new ArrayList<>();
sum(ints);          // ✅ Integer 是 Number 的子类
sum(nums);          // ✅
addInts(nums);      // ✅ List<Number> 可以接收 Integer
```

## 13.5 泛型上界与多上界

```java
// 单上界
public static <T extends Comparable<T>> T max(List<T> list) {
    T max = list.get(0);
    for (T t : list) if (t.compareTo(max) > 0) max = t;
    return max;
}

// 多上界：类必须放第一个
public static <T extends Number & Comparable<T>> T maxNum(List<T> list) { ... }
```

> [!tip] `extends` 在泛型里同时表示「继承类」和「实现接口」。

## 13.6 泛型与继承的关系

```java
List<Integer> ints = new ArrayList<>();
// List<Number> nums = ints;   // ❌ 不成立！即使 Integer 是 Number 子类
List<? extends Number> nums = ints;   // ✅ 用通配符
```

原因：如果允许，就能往「以为是 Number 的列表」里塞 Double，破坏类型安全。

## 13.7 常见限制速查

| 不能做 | 替代 |
|---|---|
| `new T()` | 传 `Supplier<T>` |
| `new T[]` | 传 `IntFunction<T[]>`，或 `List<T>` |
| `instanceof List<String>` | `instanceof List<?>` |
| `catch (MyException<T> e)` | 泛型不能用于 catch |
| 基本类型作类型参数 `List<int>` | 用包装类 `List<Integer>` |
| 静态字段用 T | 静态成员不能用类的类型参数 |

## 13.8 小结

- 泛型把类型检查提前到编译期，避免强转。
- 类型擦除：运行时没有泛型信息。
- 通配符记 PECS：生产者 `extends`，消费者 `super`。

---

# 十四、集合框架

## 14.1 整体结构

```
Iterable
└── Collection
    ├── List        有序、可重复、有下标
    │   ├── ArrayList     动态数组，查快改慢
    │   ├── LinkedList    双向链表，增删快查慢
    │   └── Vector        线程安全老类（基本不用）
    ├── Set         无序（或有序）、不重复
    │   ├── HashSet        哈希表，最快
    │   ├── LinkedHashSet  保留插入顺序
    │   └── TreeSet        红黑树，自动排序
    └── Queue       队列
        ├── ArrayDeque     双端队列，性能好
        ├── PriorityQueue  优先队列（堆）
        └── LinkedList     也可当队列用

Map（不属于 Collection）
├── HashMap          哈希表，最常用
├── LinkedHashMap    保留插入顺序
├── TreeMap          按 key 排序
├── Hashtable        线程安全老类（基本不用）
└── ConcurrentHashMap 并发场景首选
```

## 14.2 List：有序可重复

```java
import java.util.*;

List<String> list = new ArrayList<>();
list.add("a");
list.add("b");
list.add(0, "first");          // 插到下标 0
System.out.println(list);       // [first, a, b]

System.out.println(list.get(1));       // a
list.set(1, "A");                      // 修改
System.out.println(list.contains("A"));// true
System.out.println(list.indexOf("A")); // 1
System.out.println(list.size());       // 3

list.remove("a");              // 按值删除
list.remove(0);                // 按下标删除 ⚠️ 注意重载
list.clear();                  // 清空

// 遍历
for (String s : list) { }
list.forEach(System.out::println);
```

> [!warning] `remove(int)` vs `remove(Object)`
> `List<Integer>` 里 `list.remove(1)` 删的是**下标 1**，不是值为 1 的元素！
> 要按值删：`list.remove(Integer.valueOf(1))`。

### ArrayList vs LinkedList

| 操作 | ArrayList | LinkedList |
|---|---|---|
| 随机访问 `get(i)` | O(1) 快 | O(n) 慢 |
| 尾部添加 | 摊销 O(1) | O(1) |
| 头部/中间插入删除 | O(n) 要搬移 | O(1)（已定位节点时） |
| 内存 | 紧凑 | 每节点多两个指针 |
| **结论** | **90% 场景首选** | 几乎不用，除非频繁头插头删 |

## 14.3 Set：不重复

```java
Set<String> set = new HashSet<>();
set.add("a");
set.add("a");                 // 重复，不生效
System.out.println(set.size()); // 1
System.out.println(set.contains("a")); // true
set.remove("a");
```

去重是最常用场景：

```java
List<Integer> nums = List.of(1, 2, 2, 3, 3, 3);
Set<Integer> unique = new HashSet<>(nums);
System.out.println(unique);   // [1, 2, 3]
```

### 三种 Set 对比

| 实现 | 顺序 | 性能 | 适用 |
|---|---|---|---|
| `HashSet` | 无序（按哈希） | O(1) | 最常用，只关心去重 |
| `LinkedHashSet` | **插入顺序** | O(1) | 去重且要保留顺序 |
| `TreeSet` | **排序** | O(log n) | 需要自动排序/范围查询 |

## 14.4 Map：键值对

```java
Map<String, Integer> scores = new HashMap<>();
scores.put("张三", 90);
scores.put("李四", 85);
scores.put("张三", 95);          // 覆盖旧值

System.out.println(scores.get("张三"));        // 95
System.out.println(scores.getOrDefault("王五", 0)); // 0
System.out.println(scores.containsKey("张三")); // true
System.out.println(scores.size());              // 2
scores.remove("李四");

// 遍历（三种方式）
for (Map.Entry<String, Integer> e : scores.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
scores.forEach((k, v) -> System.out.println(k + "=" + v));
for (String k : scores.keySet()) { }

// 常用便捷方法（JDK 8+）
scores.putIfAbsent("王五", 60);                  // 不存在才放
scores.computeIfAbsent("赵六", k -> 0);          // 不存在则计算并放入
scores.merge("张三", 5, Integer::sum);           // 存在则合并
```

> [!tip] 统计词频模板
> ```java
> Map<String, Integer> freq = new HashMap<>();
> for (String word : words) {
>     freq.merge(word, 1, Integer::sum);
> }
> ```

### 三种 Map 对比

| 实现 | 顺序 | 性能 | 适用 |
|---|---|---|---|
| `HashMap` | 无序 | O(1) | 默认首选 |
| `LinkedHashMap` | 插入顺序（或访问顺序） | O(1) | 需要顺序，或做 LRU 缓存 |
| `TreeMap` | key 排序 | O(log n) | 需要排序/范围查询 |
| `ConcurrentHashMap` | 无序 | O(1) | **多线程** |

## 14.5 HashMap 原理（面试常考，理解即可）

1. 数组 + 链表 + 红黑树（JDK 8+）实现。
2. `put` 时用 `hashCode` 计算桶下标，冲突则挂链表。
3. 链表长度 ≥ 8 且容量 ≥ 64 时，链表转为红黑树（查询 O(log n)）。
4. 扩容：元素数 > 容量 × 负载因子（默认 0.75）时，容量翻倍并 rehash。
5. 初始容量 16；预计存 n 个元素时，用 `new HashMap<>((int)(n / 0.75) + 1)` 减少扩容。

> [!warning] 自定义对象作 key
> 必须正确重写 `equals` + `hashCode`，否则 `get` 拿不到值。
> 且 key 放入后**不要修改**参与哈希的字段。

## 14.6 不可变集合（JDK 9+）

```java
List<String> list = List.of("a", "b");        // 不可变
Set<Integer> set = Set.of(1, 2, 3);
Map<String, Integer> map = Map.of("a", 1, "b", 2);

// list.add("c");   // ❌ UnsupportedOperationException
```

> [!tip] 返回给调用方的集合
> 若不想让外部修改，返回 `List.copyOf(...)` 或 `Collections.unmodifiableList(...)`。

## 14.7 集合工具类

```java
import java.util.Collections;

List<Integer> list = new ArrayList<>(List.of(3, 1, 2));
Collections.sort(list);                  // 排序
Collections.reverse(list);               // 反转
Collections.shuffle(list);               // 洗牌
Collections.max(list);                   // 最大
Collections.min(list);

// JDK 8+ List 自带
list.sort(Comparator.naturalOrder());
list.sort(Comparator.reverseOrder());
```

## 14.8 Comparator 排序

```java
import java.util.Comparator;

class User {
    String name; int age;
    User(String name, int age) { this.name = name; this.age = age; }
    public String getName() { return name; }
    public int getAge() { return age; }
}

List<User> users = new ArrayList<>(List.of(
    new User("张三", 30), new User("李四", 25), new User("王五", 30)));

// 单字段
users.sort(Comparator.comparingInt(User::getAge));

// 多字段：先年龄升序，再姓名升序
users.sort(Comparator.comparingInt(User::getAge)
                     .thenComparing(User::getName));

// 倒序
users.sort(Comparator.comparingInt(User::getAge).reversed());

// null 安全
users.sort(Comparator.comparing(User::getName,
        Comparator.nullsLast(Comparator.naturalOrder())));
```

## 14.9 如何选择集合

| 需求 | 选择 |
|---|---|
| 按顺序存、可重复、频繁随机访问 | `ArrayList` |
| 频繁在头部插入删除 | `ArrayDeque` |
| 去重 | `HashSet` |
| 去重且保留顺序 | `LinkedHashSet` |
| 去重且排序 | `TreeSet` |
| 键值查询 | `HashMap` |
| 键值且保留插入顺序 | `LinkedHashMap` |
| 键值且按 key 排序 | `TreeMap` |
| 多线程读多写少 | `ConcurrentHashMap` |
| 多线程队列 | `BlockingQueue`（`ArrayBlockingQueue` 等） |

## 14.10 小结

- List 有序可重复，Set 去重，Map 键值。
- `ArrayList` + `HashMap` 是日常主力。
- `HashSet`/`HashMap` 依赖 `equals` + `hashCode`。
- 排序用 `Comparator`，链式组合很强大。

---

# 十五、并发编程基础

> 这是 Java 里最难也最容易出事故的部分。先掌握「线程怎么创建、怎么同步、怎么用线程池」，再深入 JUC。

## 15.1 进程与线程

- **进程**：操作系统分配资源的最小单位（一个 JVM 是一个进程）。
- **线程**：CPU 调度的最小单位，同一进程内线程共享堆内存、各自有栈。

| 共享 | 私有 |
|---|---|
| 堆（对象）、方法区（类信息） | 栈（局部变量）、程序计数器 |

## 15.2 创建线程的三种方式

```java
// 1. 继承 Thread
class MyThread extends Thread {
    @Override public void run() { System.out.println("Thread"); }
}
new MyThread().start();

// 2. 实现 Runnable（推荐，解耦任务与线程）
Runnable task = () -> System.out.println("Runnable");
new Thread(task).start();

// 3. 实现 Callable + FutureTask（有返回值）
java.util.concurrent.Callable<Integer> callable = () -> 42;
java.util.concurrent.FutureTask<Integer> ft = new java.util.concurrent.FutureTask<>(callable);
new Thread(ft).start();
System.out.println(ft.get());   // 42，get 会阻塞直到有结果
```

> [!warning] 调用 `run()` 不会开新线程
> `thread.run()` 只是普通方法调用，在当前线程执行；必须 `thread.start()`。

## 15.3 线程生命周期

```
NEW → RUNNABLE → BLOCKED / WAITING / TIMED_WAITING → TERMINATED
```

| 状态 | 含义 |
|---|---|
| `NEW` | 刚创建，还没 `start()` |
| `RUNNABLE` | 可运行（含正在运行） |
| `BLOCKED` | 等锁 |
| `WAITING` | 无限等待（`wait()`、`join()`） |
| `TIMED_WAITING` | 限时等待（`sleep(ms)`、`join(ms)`） |
| `TERMINATED` | 已结束 |

## 15.4 常用线程方法

```java
Thread t = new Thread(() -> {
    try { Thread.sleep(1000); } catch (InterruptedException e) { }
});
t.setName("worker-1");
t.setDaemon(true);          // 守护线程：主线程结束它就跟着结束
t.start();
t.join();                   // 等待 t 执行完
System.out.println(t.isAlive());

Thread.sleep(500);          // 当前线程睡 500ms（不释放锁）
Thread.currentThread().getName();
```

## 15.5 线程安全问题

多个线程同时读写共享可变状态，结果不确定。

```java
class Counter {
    private int count = 0;
    public void increment() { count++; }   // ❌ 非原子：读-改-写三步
    public int get() { return count; }
}
```

`count++` 实际是三步：读值 → 加 1 → 写回。两个线程可能同时读到旧值，导致丢失更新。

## 15.6 synchronized

```java
class SafeCounter {
    private int count = 0;

    public synchronized void increment() { count++; }  // 锁 this

    public int get() { return count; }
}

// 同步代码块：锁指定对象（粒度更细）
class SafeCounter2 {
    private final Object lock = new Object();
    private int count = 0;

    public void increment() {
        synchronized (lock) {
            count++;
        }
    }
}

// 静态方法同步：锁 Class 对象
public static synchronized void staticMethod() { }
```

要点：
- 同一时刻只有一个线程持有该对象的锁。
- 锁是**对象**，不是代码块。
- 可重入：同一线程可重复获取同一把锁。
- 锁的范围要尽量小，但必须覆盖完整的「读-改-写」。

## 15.7 volatile

保证**可见性**（一个线程改了，其他线程立刻能看到），但**不保证原子性**。

```java
class Worker {
    private volatile boolean running = true;

    public void stop() { running = false; }

    public void work() {
        while (running) { /* ... */ }   // 没有 volatile 可能永远读到缓存里的 true
    }
}
```

| 关键字 | 原子性 | 可见性 | 有序性 |
|---|---|---|---|
| `volatile` | ❌ | ✅ | ✅（禁止重排） |
| `synchronized` | ✅ | ✅ | ✅ |

> [!warning] `volatile` 不能替代锁
> `volatile int count; count++` 仍然不安全，因为自增不是原子操作。

## 15.8 原子类 AtomicXxx

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();       // 原子 +1 并返回新值
count.getAndIncrement();       // 返回旧值再 +1
count.addAndGet(5);
count.compareAndSet(expected, update);  // CAS

AtomicLong、AtomicBoolean、AtomicReference、LongAdder（高并发计数更快）
```

原理：CAS（Compare-And-Swap）+ 自旋，无锁，比 `synchronized` 轻量。

## 15.9 虚拟线程（JDK 21 正式）

**一句话：JDK 21 的虚拟线程让「一个请求一个线程」重新变得可行。**

传统平台线程（platform thread）1:1 对应操作系统线程，创建成本高（默认栈约 1MB），几千个就到头了。
虚拟线程（virtual thread）由 JVM 调度，**创建成本极低**，可以轻松创建几十万上百万个；遇到阻塞 IO 时自动让出底层线程。

```java
// 1. 直接创建
Thread vt = Thread.ofVirtual().name("worker-1").start(() -> {
    System.out.println("isVirtual = " + Thread.currentThread().isVirtual()); // true
});
vt.join();

// 2. 每个任务一个虚拟线程的 Executor（最常用写法）
try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100_000; i++) {
        exec.submit(() -> {
            Thread.sleep(10);          // 模拟阻塞 IO，虚拟线程在这里让出载体线程
            return null;
        });
    }
}   // try-with-resources 结束时会等待全部任务完成
```

用传统线程池，10 万个「睡 10ms」的任务要等很久；虚拟线程几秒就能跑完（因为阻塞时线程不占 CPU 资源）。

| 维度 | 平台线程 | 虚拟线程 |
|---|---|---|
| 底层 | 1:1 映射 OS 线程 | M:N，JVM 调度到少量载体线程 |
| 创建成本 | 高（MB 级栈） | 极低（KB 级） |
| 数量级 | 数千 | 数十万～百万 |
| 适合 | CPU 密集计算 | **IO 密集（HTTP 调用、查库、读写文件）** |
| 线程池 | 需要池化 | **不需要池化**，用完即弃 |

> [!warning] 虚拟线程不是「更快的线程」
> 它只是让**阻塞等待**变得便宜，不会让 CPU 计算变快。CPU 密集型任务用平台线程池仍然更合适。
> 另外：虚拟线程**不要池化**（`newVirtualThreadPerTaskExecutor` 不是传统线程池，别拿它限制并发数），
> 要限流用 `Semaphore`。

> [!warning] JDK 21 的「钉住（pinning）」问题
> 虚拟线程在 `synchronized` 块里发生阻塞时，会**钉住**载体线程，退化成平台线程。
> 21 中建议 IO 密集场景改用 `ReentrantLock`；JDK 24 起已修复（JEP 491），不再钉住。

> [!tip] 迁移建议
> 老代码用 `Executors.newFixedThreadPool(n)` 做 IO 密集任务 → 可换成 `newVirtualThreadPerTaskExecutor()` 看效果。
> Spring Boot 3.2+ 可以一行配置开启虚拟线程：`spring.threads.virtual.enabled=true`。
> 结构化并发（`StructuredTaskScope`）在 JDK 21 是**预览**，可以先不碰，等它正式。

## 15.10 线程池（重点）

每次 `new Thread()` 开销大且不可控，生产环境必须用线程池。

```java
import java.util.concurrent.*;

// 方式一：工具类（简单，但不推荐用于生产，队列无界可能 OOM）
ExecutorService pool = Executors.newFixedThreadPool(4);

// 方式二：手动创建（推荐，参数可控）
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    4,                                  // corePoolSize 核心线程数
    8,                                  // maximumPoolSize 最大线程数
    60L, TimeUnit.SECONDS,              // 空闲线程存活时间
    new ArrayBlockingQueue<>(100),      // 有界任务队列
    new ThreadFactory() {               // 线程工厂：自定义线程名，便于排查
        private final java.util.concurrent.atomic.AtomicInteger n = new java.util.concurrent.atomic.AtomicInteger();
        @Override public Thread newThread(Runnable r) {
            return new Thread(r, "biz-pool-" + n.incrementAndGet());
        }
    },
    new ThreadPoolExecutor.CallerRunsPolicy()  // 拒绝策略
);

executor.execute(() -> System.out.println("task"));       // 无返回值
Future<String> future = executor.submit(() -> "result");  // 有返回值
System.out.println(future.get());

executor.shutdown();                 // 不再接新任务，等已提交的跑完
// executor.shutdownNow();           // 尝试中断所有任务
```

### 线程池执行流程

1. 线程数 < core → 新建核心线程执行。
2. 线程数 ≥ core → 任务进队列。
3. 队列满且线程数 < max → 新建非核心线程。
4. 队列满且线程数 = max → 执行**拒绝策略**。

| 拒绝策略 | 行为 |
|---|---|
| `AbortPolicy`（默认） | 抛 `RejectedExecutionException` |
| `CallerRunsPolicy` | 由提交任务的线程自己执行（降速） |
| `DiscardPolicy` | 静默丢弃 |
| `DiscardOldestPolicy` | 丢队列最老的任务，再提交 |

> [!warning] 不要用 `Executors.newFixedThreadPool` 直接上生产
> 它的队列是 `LinkedBlockingQueue`（无界），任务堆积会导致 OOM。手动 `ThreadPoolExecutor` + 有界队列 + 有意义的线程名。

### 池大小怎么定

- **CPU 密集型**：`核数 + 1`。
- **IO 密集型**：`核数 × 2` 起步，或按「等待时间/计算时间」比例估算。
- 最终以压测为准。

## 15.11 常用并发工具

```java
// CountDownLatch：等 N 个任务都完成
CountDownLatch latch = new CountDownLatch(3);
for (int i = 0; i < 3; i++) {
    new Thread(() -> {
        try { /* 干活 */ } finally { latch.countDown(); }
    }).start();
}
latch.await();    // 阻塞直到计数归零

// CompletableFuture：异步编排（推荐）
CompletableFuture<String> f = CompletableFuture.supplyAsync(() -> "hello");
f.thenApply(String::toUpperCase)
 .thenAccept(System.out::println);   // HELLO

// 组合两个异步任务
CompletableFuture<Integer> a = CompletableFuture.supplyAsync(() -> 1);
CompletableFuture<Integer> b = CompletableFuture.supplyAsync(() -> 2);
System.out.println(a.thenCombine(b, Integer::sum).join());  // 3

// 异常处理
CompletableFuture.supplyAsync(() -> 1 / 0)
    .exceptionally(ex -> -1)
    .thenAccept(System.out::println);  // -1
```

## 15.12 并发集合

| 普通集合 | 并发替代 |
|---|---|
| `HashMap` | `ConcurrentHashMap` |
| `ArrayList` | `CopyOnWriteArrayList`（读多写少） |
| `HashSet` | `ConcurrentHashMap.newKeySet()` |
| 队列 | `ArrayBlockingQueue` / `LinkedBlockingQueue` |

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.put("a", 1);
map.computeIfAbsent("b", k -> 0);
map.merge("a", 1, Integer::sum);
```

## 15.13 小结

- 线程共享堆、独享栈；`start()` 才是开线程。
- 共享可变状态要加锁；`volatile` 只管可见性。
- 计数用 `AtomicInteger`，高并发用 `LongAdder`。
- 生产环境手动建 `ThreadPoolExecutor`，队列要有界，线程要有名字。
- 异步编排优先 `CompletableFuture`。
- IO 密集任务优先虚拟线程（JDK 21+），无需池化；CPU 密集仍用平台线程池。

---

# 十六、流（Stream）与函数式数据处理

> 集合负责「存储」，Stream 负责「对数据做声明式加工」。JDK 8 引入。

## 16.1 核心思想

```java
// 传统写法：怎么做（命令式）
List<String> result = new ArrayList<>();
for (String s : list) {
    if (s.startsWith("A")) {
        result.add(s.toUpperCase());
    }
}

// Stream 写法：做什么（声明式）
List<String> result = list.stream()
        .filter(s -> s.startsWith("A"))
        .map(String::toUpperCase)
        .toList();
```

Stream 的三个特点：
1. **不存储数据**，只是数据源的视图。
2. **不改变原数据**，每次操作产生新流。
3. **惰性求值**：中间操作不执行，遇到终止操作才真正执行。

## 16.2 创建流

```java
List<String> list = List.of("a", "b");
list.stream();                            // 集合
Arrays.stream(new int[]{1, 2, 3});        // 数组
Stream.of("a", "b");                      // 直接给值
Stream.empty();                           // 空流
Stream.generate(Math::random).limit(5);   // 无限流 + 限制
Stream.iterate(1, n -> n * 2).limit(5);   // 1,2,4,8,16
IntStream.range(1, 5);                    // 1,2,3,4（不含 5）
IntStream.rangeClosed(1, 5);              // 1,2,3,4,5
Files.lines(Path.of("a.txt"));            // 文件行
```

## 16.3 中间操作（返回 Stream，惰性）

| 操作 | 作用 | 示例 |
|---|---|---|
| `filter` | 过滤 | `.filter(x -> x > 0)` |
| `map` | 一对一转换 | `.map(String::length)` |
| `flatMap` | 一对多展开 | `.flatMap(list -> list.stream())` |
| `distinct` | 去重 | `.distinct()` |
| `sorted` | 排序 | `.sorted(Comparator.reverseOrder())` |
| `limit` | 取前 n 个 | `.limit(10)` |
| `skip` | 跳过前 n 个 | `.skip(2)` |
| `peek` | 调试观察 | `.peek(System.out::println)` |
| `takeWhile` | 满足条件就取（JDK 9+） | `.takeWhile(x -> x < 5)` |
| `dropWhile` | 满足条件就丢（JDK 9+） | `.dropWhile(x -> x < 5)` |

## 16.4 终止操作（触发执行）

| 操作 | 作用 | 返回 |
|---|---|---|
| `forEach` | 遍历 | void |
| `collect` | 收集 | 集合/字符串等 |
| `toList` | 收集为不可变 List（JDK 16+） | List |
| `count` | 计数 | long |
| `reduce` | 归约 | Optional / T |
| `min` / `max` | 最值 | Optional |
| `anyMatch` / `allMatch` / `noneMatch` | 匹配判断 | boolean |
| `findFirst` / `findAny` | 查找 | Optional |
| `sum` / `average`（数值流） | 求和/平均 | int/double/OptionalDouble |

## 16.5 常用范式

```java
import java.util.*;
import java.util.stream.*;

List<Integer> nums = List.of(1, 2, 3, 4, 5, 6);

// 过滤 + 转换 + 收集
List<Integer> evens = nums.stream()
        .filter(n -> n % 2 == 0)
        .map(n -> n * n)          // 4, 16, 36
        .toList();

// 求和
int sum = nums.stream().mapToInt(Integer::intValue).sum();

// 平均值
double avg = nums.stream().mapToInt(Integer::intValue).average().orElse(0);

// 分组（最常用！）
Map<Boolean, List<Integer>> byEven = nums.stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));

// 按字段分组
Map<String, List<User>> byCity = users.stream()
        .collect(Collectors.groupingBy(User::getCity));

// 分组 + 计数
Map<String, Long> countByCity = users.stream()
        .collect(Collectors.groupingBy(User::getCity, Collectors.counting()));

// 转 Map（注意 key 冲突）
Map<Integer, User> byId = users.stream()
        .collect(Collectors.toMap(User::getId, u -> u, (a, b) -> a));

// 拼接字符串
String joined = nums.stream().map(String::valueOf)
        .collect(Collectors.joining(",", "[", "]"));  // [1,2,3,4,5,6]

// 排序 + 取前 3
List<Integer> top3 = nums.stream()
        .sorted(Comparator.reverseOrder())
        .limit(3)
        .toList();
```

## 16.6 flatMap：把嵌套结构拍平

```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));
List<Integer> flat = nested.stream()
        .flatMap(List::stream)
        .toList();                        // [1, 2, 3, 4]

// 经典：句子 → 单词去重
List<String> sentences = List.of("hello world", "hello java");
List<String> words = sentences.stream()
        .flatMap(s -> Arrays.stream(s.split(" ")))
        .distinct()
        .toList();                        // [hello, world, java]
```

## 16.7 Optional 配合

```java
Optional<User> user = users.stream().filter(u -> u.getId() == 1).findFirst();

String name = user.map(User::getName).orElse("未知");
user.ifPresent(u -> System.out.println(u.getName()));
user.orElseThrow(() -> new IllegalStateException("用户不存在"))
    .getName();
```

## 16.8 数值流

```java
IntStream ints = IntStream.rangeClosed(1, 100);
System.out.println(ints.sum());                    // 5050

// 装箱/拆箱
List<Integer> boxed = IntStream.range(1, 4).boxed().toList();
int[] arr = IntStream.range(1, 4).toArray();

// 统计
IntSummaryStatistics stat = IntStream.of(1, 2, 3, 4).summaryStatistics();
System.out.println(stat.getMax() + "," + stat.getAverage());
```

## 16.9 并行流

```java
long count = list.parallelStream()
        .filter(s -> s.length() > 3)
        .count();
```

> [!warning] 并行流不是万能的
> - 数据量小反而更慢（线程调度开销）。
> - 底层用 `ForkJoinPool.commonPool()`，不能用于阻塞 IO。
> - 有共享可变状态时结果可能错误。
> - 需要顺序保证时慎用（`forEach` 无序，用 `forEachOrdered`）。

## 16.10 Stream 使用禁忌

1. **一个流只能消费一次**，重复用会抛 `IllegalStateException`。
2. **不要在流里修改外部集合**（副作用）。
3. **`peek` 只用于调试**，不要依赖它做业务逻辑。
4. 简单循环能用普通 for 更清晰时，别硬套 Stream。
5. `Collectors.toMap` 记得处理 key 冲突和 null 值。

## 16.11 小结

- Stream = 声明式数据流水线：创建 → 中间操作 → 终止操作。
- `filter/map/flatMap/sorted/distinct` 最常用。
- 分组统计用 `Collectors.groupingBy`。
- 流只能消费一次，并行流要谨慎。

---

# 十七、输入输出与文件操作

## 17.1 字节流 vs 字符流

| | 字节流 | 字符流 |
|---|---|---|
| 基类 | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| 单位 | 字节（8 bit） | 字符（16 bit） |
| 用途 | 图片、音频、二进制、网络 | 文本文件 |
| 编码 | 无 | 需要指定字符集 |

> [!tip] 记法
> 处理**文本**用 `Reader/Writer`；处理**二进制**用 `InputStream/OutputStream`。
> 不确定时，看文件能不能用文本编辑器正常打开。

## 17.2 文件读写（NIO.2，推荐）

JDK 7 起用 `java.nio.file`，比老的 `File` 好用得多。

```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

Path path = Path.of("data/hello.txt");

// 写：字符串
Files.writeString(path, "你好，Java\n第二行", StandardCharsets.UTF_8);

// 读：字符串
String content = Files.readString(path, StandardCharsets.UTF_8);

// 读：按行
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);

// 追加
Files.writeString(path, "\n追加内容", StandardCharsets.UTF_8,
        StandardOpenOption.APPEND);

// 流式读大文件（推荐，内存友好）
try (Stream<String> stream = Files.lines(path, StandardCharsets.UTF_8)) {
    stream.filter(l -> !l.isBlank()).forEach(System.out::println);
}

// 文件是否存在 / 创建 / 删除 / 复制 / 移动
boolean exists = Files.exists(path);
Files.createDirectories(Path.of("data/logs"));       // 自动创建多级目录
Files.copy(path, Path.of("data/copy.txt"), StandardCopyOption.REPLACE_EXISTING);
Files.move(path, Path.of("data/moved.txt"), StandardCopyOption.REPLACE_EXISTING);
Files.deleteIfExists(path);

// 文件信息
System.out.println(Files.size(path));
System.out.println(Files.getLastModifiedTime(path));
```

## 17.3 传统 Stream 包装（了解）

```java
// 缓冲字符流：按行读文本（老写法，仍常见）
try (BufferedReader br = Files.newBufferedReader(Path.of("a.txt"), StandardCharsets.UTF_8)) {
    String line;
    while ((line = br.readLine()) != null) {
        System.out.println(line);
    }
}

try (BufferedWriter bw = Files.newBufferedWriter(Path.of("b.txt"), StandardCharsets.UTF_8)) {
    bw.write("hello");
    bw.newLine();
}
```

为什么用 `BufferedReader`：带缓冲，减少磁盘 IO 次数。不要直接用 `FileReader` 逐字符读。

## 17.4 序列化

把对象转成字节，用于持久化或网络传输。类必须实现 `Serializable`。

```java
import java.io.*;

class User implements Serializable {
    private static final long serialVersionUID = 1L;   // 建议显式声明
    private String name;
    private transient String password;                 // transient：不参与序列化
    // 构造器、getter 略
}

// 写
try (ObjectOutputStream oos = new ObjectOutputStream(
        new FileOutputStream("user.ser"))) {
    oos.writeObject(new User("张三", "123456"));
}

// 读
try (ObjectInputStream ois = new ObjectInputStream(
        new FileInputStream("user.ser"))) {
    User u = (User) ois.readObject();
}
```

> [!warning] 生产环境慎用 Java 原生序列化
> 性能差、体积大、有安全漏洞。现代方案用 **JSON**（Jackson/Gson）或 **Protobuf**。
> `transient` 字段不序列化；`serialVersionUID` 不一致会导致 `InvalidClassException`。

## 17.5 小结

- 文本用字符流，二进制用字节流。
- 新代码优先 `Files.readString` / `writeString` / `lines`。
- 大文件用流式读取，别一次性读进内存。
- 序列化优先 JSON，不优先原生。

---

# 十八、日期与时间 API

> JDK 8 引入 `java.time`，全面替代坑很多的 `Date` / `Calendar`。新代码一律用 `java.time`。

## 18.1 核心类

| 类 | 含义 | 示例 |
|---|---|---|
| `LocalDate` | 日期（年月日） | `2024-01-15` |
| `LocalTime` | 时间（时分秒） | `10:30:00` |
| `LocalDateTime` | 日期 + 时间（无时区） | `2024-01-15T10:30` |
| `ZonedDateTime` | 带时区的日期时间 | `2024-01-15T10:30+08:00[Asia/Shanghai]` |
| `Instant` | 时间戳（UTC） | `1705285800` 秒 |
| `Duration` | 时间段（秒/纳秒） | 2 小时 |
| `Period` | 日期间隔（年月日） | 3 个月 |
| `DateTimeFormatter` | 格式化/解析 | `yyyy-MM-dd` |

## 18.2 创建与取值

```java
import java.time.*;

LocalDate today = LocalDate.now();
LocalDate date = LocalDate.of(2024, 1, 15);
LocalDate parsed = LocalDate.parse("2024-01-15");

System.out.println(today.getYear());
System.out.println(today.getMonth());          // JANUARY
System.out.println(today.getMonthValue());     // 1
System.out.println(today.getDayOfMonth());
System.out.println(today.getDayOfWeek());      // MONDAY

LocalTime time = LocalTime.of(10, 30, 0);
LocalDateTime dt = LocalDateTime.of(2024, 1, 15, 10, 30);

// 带时区
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("Asia/Shanghai"));
Instant instant = Instant.now();
```

## 18.3 计算（不可变，返回新对象）

```java
LocalDate d = LocalDate.of(2024, 1, 31);

System.out.println(d.plusDays(1));      // 2024-02-01
System.out.println(d.plusMonths(1));    // 2024-02-29（自动处理月末）
System.out.println(d.minusYears(1));    // 2023-01-31
System.out.println(d.withDayOfMonth(1));// 2024-01-01

// 判断
System.out.println(d.isBefore(LocalDate.now()));
System.out.println(d.isLeapYear());     // 2024 是闰年 → true
System.out.println(d.lengthOfMonth());  // 31

// 间隔
long days = ChronoUnit.DAYS.between(
        LocalDate.of(2024, 1, 1), LocalDate.of(2024, 12, 31));  // 365
System.out.println(days);

Duration dur = Duration.between(
        LocalTime.of(9, 0), LocalTime.of(17, 30));
System.out.println(dur.toHours());      // 8

Period p = Period.between(
        LocalDate.of(2020, 1, 1), LocalDate.of(2024, 3, 15));
System.out.println(p.getYears() + "年" + p.getMonths() + "月" + p.getDays() + "日");
```

> [!tip] 为什么 `java.time` 更安全
> 所有类都是**不可变**的，`plusDays` 返回新对象，不会像 `Calendar` 那样偷偷改掉原对象；
> 并且线程安全，月份从 1 开始（不再有 `Calendar.JANUARY = 0` 的坑）。

## 18.4 格式化与解析

```java
LocalDateTime now = LocalDateTime.of(2024, 1, 15, 10, 30, 45);

DateTimeFormatter f1 = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
System.out.println(now.format(f1));            // 2024-01-15 10:30:45

DateTimeFormatter f2 = DateTimeFormatter.ofPattern("yyyy年M月d日");
System.out.println(now.format(f2));            // 2024年1月15日

LocalDateTime parsed = LocalDateTime.parse("2024-01-15 10:30:45", f1);

// 预定义格式
DateTimeFormatter.ISO_LOCAL_DATE;      // 2024-01-15
DateTimeFormatter.ISO_DATE_TIME;
```

| 符号 | 含义 | 示例 |
|---|---|---|
| `yyyy` | 年 | 2024 |
| `MM` | 月（补零） | 01 |
| `dd` | 日（补零） | 15 |
| `HH` | 时（24 小时制） | 10 |
| `mm` | 分 | 30 |
| `ss` | 秒 | 45 |
| `SSS` | 毫秒 | 123 |
| `E` | 星期 | 周一 |

> [!warning] `mm` 是分，`MM` 是月
> `yyyy-MM-dd HH:mm:ss` 里大小写写错是最常见的格式化 bug。

## 18.5 与旧 API 互转

```java
// Date ↔ Instant
java.util.Date oldDate = java.util.Date.from(Instant.now());
Instant i = oldDate.toInstant();

// Calendar ↔ ZonedDateTime
Calendar cal = Calendar.getInstance();
ZonedDateTime zdt = cal.toZonedDateTime();

// LocalDateTime ↔ Date（经 ZoneId）
Date d = Date.from(now.atZone(ZoneId.systemDefault()).toInstant());
```

## 18.6 时区

```java
ZoneId shanghai = ZoneId.of("Asia/Shanghai");
ZoneId utc = ZoneId.of("UTC");

LocalDateTime local = LocalDateTime.of(2024, 1, 15, 10, 0);
ZonedDateTime inShanghai = local.atZone(shanghai);
ZonedDateTime inUtc = inShanghai.withZoneSameInstant(utc);
System.out.println(inUtc);   // 2024-01-15T02:00Z
```

> [!tip] 服务端存时间
> 数据库存 **UTC 时间戳**，展示时再转成用户时区，避免夏令时/时区混乱。

## 18.7 小结

- 新代码统一用 `java.time`，不要用 `Date` / `Calendar`。
- 日期时间对象不可变，`plusXxx` 返回新对象。
- 用 `DateTimeFormatter` 格式化，注意 `MM` 与 `mm`。
- 跨时区存储用 UTC 或 `Instant`。

---

# 十九、常用标准库速查

## 19.1 Math

```java
Math.abs(-5);          // 5
Math.max(3, 7);        // 7
Math.min(3, 7);        // 3
Math.pow(2, 10);       // 1024.0
Math.sqrt(16);         // 4.0
Math.round(3.6);       // 4（long）
Math.ceil(3.1);        // 4.0
Math.floor(3.9);       // 3.0
Math.random();         // [0,1) 的 double
Math.PI;               // 3.141592653589793

// 随机整数 [0, 100)
int r = (int) (Math.random() * 100);
```

## 19.2 Objects

```java
Objects.equals(a, b);              // null 安全的 equals
Objects.hashCode(o);               // null 安全的 hashCode
Objects.requireNonNull(obj, "obj 不能为 null");
Objects.toString(o, "默认值");
Objects.isNull(o);                 // 判断 null（用于 lambda）
```

## 19.3 Optional

```java
Optional<String> opt = Optional.of("abc");
Optional<String> empty = Optional.empty();
Optional<String> nullable = Optional.ofNullable(getStr());   // 可能为 null

opt.isPresent();
opt.ifPresent(s -> System.out.println(s));
opt.orElse("默认值");
opt.orElseGet(() -> computeDefault());
opt.orElseThrow(() -> new IllegalArgumentException());
opt.map(String::length).orElse(0);
```

> [!warning] Optional 使用原则
> 适合**方法返回值**表示「可能没有值」；不要用作字段类型、方法参数，也不要 `opt.get()` 裸用（先 `isPresent` 或 `orElse`）。

## 19.4 String / StringBuilder 常用

```java
String.join("-", "a", "b");       // "a-b"
"abc".repeat(3);                  // "abcabcabc"
String.valueOf(123);              // "123"
String.format("%.2f", 3.14159);   // "3.14"

StringBuilder sb = new StringBuilder();
sb.append("a").append(1).append(true);
sb.insert(0, "start-");
sb.reverse();
sb.length();
sb.toString();
```

## 19.5 System

```java
System.out.println();                  // 标准输出
System.err.println();                  // 标准错误
System.currentTimeMillis();            // 毫秒时间戳
System.nanoTime();                     // 纳秒（测耗时）
System.getProperty("user.dir");        // 工作目录
System.getenv("HOME");                 // 环境变量
System.exit(0);                        // 退出 JVM（0 正常）
```

## 19.6 UUID 与随机数

```java
String id = java.util.UUID.randomUUID().toString();

// 可复现的随机（指定种子）
java.util.Random r1 = new java.util.Random(42);
int n = r1.nextInt(100);               // [0, 100)

// JDK 17+ 推荐用 RandomGenerator
java.util.random.RandomGenerator rnd = java.util.random.RandomGenerator.getDefault();
rnd.nextInt(1, 7);                     // [1, 7) 骰子
```

## 19.7 小结

- `Math` 做数学计算，`Objects` 做 null 安全工具。
- `Optional` 只做返回值，别滥用。
- 需要可复现随机数时给 `Random` 传固定种子。

---

# 二十、反射、注解与模块（了解）

> 这部分日常写业务代码不常用，但读框架源码（Spring、JUnit、Jackson）必须懂。面试常问。

## 20.1 反射是什么

**运行时**动态获取类的信息（字段、方法、构造器）并操作对象。正常写代码是「编译期确定」，反射是「运行期才确定」。

```java
Class<?> clazz = Class.forName("java.lang.String");     // 全限定名加载
Class<?> c2 = String.class;                              // 类字面量
Class<?> c3 = "hello".getClass();                        // 对象实例

System.out.println(clazz.getName());          // java.lang.String
System.out.println(clazz.getSuperclass());    // class java.lang.Object

// 方法
java.lang.reflect.Method m = clazz.getMethod("length");
System.out.println(m.invoke("hello"));         // 5

// 字段
class User { private String name = "张三"; }
java.lang.reflect.Field f = User.class.getDeclaredField("name");
f.setAccessible(true);                         // 突破 private（JDK 17+ 受模块限制）
System.out.println(f.get(new User()));         // 张三

// 构造器
java.lang.reflect.Constructor<?> ctor = User.class.getDeclaredConstructor();
User u = (User) ctor.newInstance();
```

## 20.2 注解（Annotation）

```java
// 定义注解
@java.lang.annotation.Retention(java.lang.annotation.RetentionPolicy.RUNTIME)
@java.lang.annotation.Target(java.lang.annotation.ElementType.METHOD)
public @interface Log {
    String value() default "";
}

// 使用
public class Service {
    @Log("下单")
    public void createOrder() { }
}

// 反射读取注解
for (java.lang.reflect.Method m : Service.class.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Log.class)) {
        Log log = m.getAnnotation(Log.class);
        System.out.println(m.getName() + " → " + log.value());
    }
}
```

元注解速查：

| 元注解 | 作用 |
|---|---|
| `@Retention` | 保留到哪个阶段：`SOURCE` / `CLASS` / `RUNTIME` |
| `@Target` | 能用在哪些地方：方法、字段、类、参数… |
| `@Documented` | 是否进 javadoc |
| `@Inherited` | 子类是否继承 |
| `@Repeatable` | 是否可重复使用 |

> [!tip] 你天天在用的注解
> `@Override`、`@Deprecated`、`@SuppressWarnings`、`@FunctionalInterface`、`@Test`、`@Autowired`……
> 它们本身不做任何事，是**框架通过反射读取后**才产生行为。

## 20.3 模块系统（JPMS，JDK 9+）

`module-info.java` 声明模块的依赖与导出：

```java
module com.example.app {
    requires java.sql;
    exports com.example.api;
}
```

日常开发（Maven/Gradle 项目）很少手写模块，了解一下即可。它主要解决大型应用的可维护性与类冲突。

## 20.4 小结

- 反射让代码「运行时才知道类型」，是框架的基石，但性能低于直接调用。
- 注解 + 反射 = 声明式编程的基础。
- 模块系统了解概念即可。

---

# 二十一、卷 II 其余主题概要

> 卷 II 覆盖大量「专项技能」。下面给出每块的核心概念与最小可用示例，学到时再展开。

## 21.1 JDBC 数据库编程

核心流程五步：**加载驱动 → 获取连接 → 创建 Statement → 执行 SQL → 关闭资源**。

```java
import java.sql.*;

String url = "jdbc:mysql://localhost:3306/demo?useSSL=false&serverTimezone=UTC";
try (Connection conn = DriverManager.getConnection(url, "root", "password");
     PreparedStatement ps = conn.prepareStatement(
             "SELECT id, name FROM users WHERE age > ?")) {

    ps.setInt(1, 18);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            long id = rs.getLong("id");
            String name = rs.getString("name");
            System.out.println(id + " " + name);
        }
    }
}
```

要点：

| 概念 | 说明 |
|---|---|
| `DriverManager` | 老式连接管理 |
| `DataSource` / 连接池 | 生产必用（HikariCP、Druid），避免频繁建连 |
| `PreparedStatement` | **必须用**，防 SQL 注入，可预编译 |
| `ResultSet` | 结果集，`next()` 逐行移动 |
| 事务 | `conn.setAutoCommit(false)` → 业务 → `commit()` / `rollback()` |

> [!warning] 拼接 SQL 是大忌
> `"SELECT * FROM users WHERE name='" + name + "'"` 会被 `' OR '1'='1` 注入。
> 永远用 `PreparedStatement` 占位符 `?`。

## 21.2 网络编程

```java
// TCP 客户端最简示例
try (java.net.Socket socket = new java.net.Socket("example.com", 80);
     var out = new java.io.PrintWriter(socket.getOutputStream(), true);
     var in = new java.io.BufferedReader(
             new java.io.InputStreamReader(socket.getInputStream()))) {
    out.println("GET / HTTP/1.1");
    out.println("Host: example.com");
    out.println();
    String line;
    while ((line = in.readLine()) != null) System.out.println(line);
}
```

- `ServerSocket` 写服务端，`Socket` 写客户端。
- HTTP 请求日常用 `java.net.http.HttpClient`（JDK 11+），不要手写 Socket。
- 了解 TCP（可靠、有序）与 UDP（快、不保证送达）的区别。

## 21.3 国际化与本地化（i18n）

- 用 `ResourceBundle` 加载不同语言的 `.properties` 文件。
- 用 `Locale` 表示地区，`NumberFormat` / `DateTimeFormatter` 做本地化格式。
- 关键：**代码里不要硬编码中文文案**，统一放资源文件。

## 21.4 脚本、编译与 JVM 工具

| 工具 | 用途 |
|---|---|
| `jshell`（JDK 9+） | 交互式 REPL，快速验证代码片段 |
| `jcmd` | 查看 JVM 状态、生成堆转储 |
| `jconsole` / `jvisualvm` | 图形化监控（了解） |
| JFR（JDK 11+） | 飞行记录仪，低开销性能剖析 |
| `javap` | 反编译字节码 |
| `jdeps` | 分析依赖 |

## 21.5 其他卷 II 主题地图

| 主题 | 一句话说明 | 什么时候学 |
|---|---|---|
| 流库 | 已并入第十六章 | 必须 |
| 输入输出 | 已并入第十七章 | 必须 |
| XML 处理 | DOM/SAX/StAX，现在多被 JSON 取代 | 遇到老系统再学 |
| 日期时间 | 已并入第十八章 | 必须 |
| 正则 | 已并入第五章 | 必须 |
| 本地化 | ResourceBundle + Locale | 做多语言时 |
| 编译与脚本 | javax.tools、JShell | 做工具/平台时 |
| 注解与反射 | 框架基石 | 读源码前 |
| 并发高级 | 锁、同步器、Fork/Join | 有并发需求时 |
| 安全 | 加密、签名、JAAS | 做安全相关时 |
| 图形界面 | Swing/JavaFX | **本笔记跳过** |

---

# 二十二、Java 新手常见坑清单

> 建议收藏，写完代码回头扫一眼。

## 22.1 语法与基础

| # | 坑 | 正解 |
|---|---|---|
| 1 | `=` 和 `==` 写混 | 比较用 `==`，赋值用 `=` |
| 2 | 整数除法 `1/2 == 0` | 用 `1/2.0` |
| 3 | `int` 溢出静默发生 | 大数用 `long`，或 `Math.addExact` |
| 4 | `float f = 3.14;` 编译错 | 加 `F`：`3.14F` |
| 5 | `long n = 10000000000;` 编译错 | 加 `L` |
| 6 | 局部变量未初始化 | 声明时初始化 |
| 7 | `switch` 忘写 `break` 贯穿 | 用箭头 `switch` |
| 8 | 数组 `length()` | 是属性 `length`，不是方法 |
| 9 | 字符串 `length()` | 是方法，有括号 |

## 22.2 字符串

| # | 坑 | 正解 |
|---|---|---|
| 10 | 用 `==` 比较字符串 | 用 `equals` |
| 11 | 循环里 `+=` 拼字符串 | 用 `StringBuilder` |
| 12 | `"abc".equals(null)` 顺序写反 | 常量在前，或 `Objects.equals` |
| 13 | 正则 `\d` 直接写 | 字符串里写 `"\\d"` |
| 14 | `split` 丢掉末尾空串 | 用 `split(regex, -1)` |
| 15 | `trim()` 去不掉全角空格 | 用 `strip()` |

## 22.3 集合

| # | 坑 | 正解 |
|---|---|---|
| 16 | `List.of(...)` 后 `add` | 用 `new ArrayList<>(List.of(...))` |
| 17 | `Arrays.asList` 后 `add` | 同上，返回定长视图 |
| 18 | `List<Integer>.remove(1)` 删下标 | `remove(Integer.valueOf(1))` |
| 19 | 遍历时 `remove` 抛 CME | `iterator.remove()` / `removeIf` |
| 20 | 自定义对象作 HashMap key 没重写 hashCode | 同时重写 `equals` + `hashCode` |
| 21 | `HashMap` 存 `null` key 后 `get` 混乱 | 明确 key 不为 null |
| 22 | `ConcurrentHashMap` 不允许 null key/value | 用 `HashMap` 或先判空 |

## 22.4 面向对象

| # | 坑 | 正解 |
|---|---|---|
| 23 | 重写 `equals` 没重写 `hashCode` | 必须成对重写 |
| 24 | 构造器写了 `void` | 构造器不能有返回值类型 |
| 25 | 父类构造器 `super()` 写在第二行 | 必须第一行 |
| 26 | `private` 字段子类访问不到 | 用 `protected` 或 getter |
| 27 | 静态方法里用 `this` | 改成实例方法，或传参 |
| 28 | `final` 引用以为内容不可变 | 内容仍可改，只是引用不能换 |

## 22.5 泛型

| # | 坑 | 正解 |
|---|---|---|
| 29 | `List<Object>` 当 `List<String>` 用 | 泛型不协变，用通配符 |
| 30 | `new T()` / `new T[]` | 传 `Supplier` / `IntFunction` |
| 31 | `instanceof List<String>` | 只能 `instanceof List<?>` |
| 32 | 基本类型作泛型参数 | 用包装类 |

## 22.6 异常

| # | 坑 | 正解 |
|---|---|---|
| 33 | `catch (Exception e) {}` 吞异常 | 记录日志或包装重抛 |
| 34 | `finally` 里 `return` | 会覆盖返回值/吞异常 |
| 35 | 只 `printStackTrace` | 用日志框架 |
| 36 | 异常信息没上下文 | 带上 id、路径等 |

## 22.7 并发

| # | 坑 | 正解 |
|---|---|---|
| 37 | `run()` 当 `start()` 用 | 必须 `start()` |
| 38 | `volatile` 当原子操作用 | 用 `AtomicXxx` 或锁 |
| 39 | `SimpleDateFormat` 多线程共享 | 用 `DateTimeFormatter`（不可变、线程安全） |
| 40 | `Executors.newFixedThreadPool` 无界队列 | 手动 `ThreadPoolExecutor` + 有界队列 |
| 41 | 线程池不 `shutdown()` | 用完关闭，否则 JVM 不退出 |
| 42 | 在锁里做网络/IO | 锁范围尽量小 |

## 22.8 日期时间

| # | 坑 | 正解 |
|---|---|---|
| 43 | `new Date()` 直接打印 | 用 `java.time` + `DateTimeFormatter` |
| 44 | `yyyy-MM-dd HH:mm:ss` 写成 `hh` | `HH` 是 24 小时制 |
| 45 | `Calendar.MONTH` 从 0 开始 | 用 `LocalDate.getMonthValue()` |
| 46 | 用 `==` 比较 `LocalDate` | 用 `equals` / `isEqual` |

## 22.9 「看起来对但错」速查

```java
// ❌ 浮点相等
if (0.1 + 0.2 == 0.3) { }
// ✅
if (Math.abs(0.1 + 0.2 - 0.3) < 1e-9) { }

// ❌ 包装类 ==
if (a == b) { }          // Integer
// ✅
if (a.equals(b)) { }

// ❌ 数组 toString
System.out.println(arr);          // [I@1b6d3586
// ✅
System.out.println(Arrays.toString(arr));

// ❌ 遍历删除
for (String s : list) if (s.isEmpty()) list.remove(s);
// ✅
list.removeIf(String::isEmpty);

// ❌ 字符串判空
if (s == "") { }
// ✅
if (s == null || s.isEmpty()) { }   // 或 s.isBlank()

// ❌ 用 == 判枚举以外的常量
if (status == "PAID") { }
// ✅
if ("PAID".equals(status)) { }
```

---

# 二十三、学习路线与资源

## 23.1 分阶段路线

| 阶段 | 目标 | 重点章节 |
|---|---|---|
| 第 1 周 | 能写能跑 | 一 ~ 七：命令行、类型、字符串、流程、数组 |
| 第 2~3 周 | 会面向对象 | 八 ~ 十一：类、继承、接口、Lambda |
| 第 4 周 | 能处理异常与数据 | 十二 ~ 十四：异常、泛型、集合 |
| 第 5 周 | 能写实用程序 | 十六 ~ 十九：Stream、IO、时间、工具类 |
| 第 6 周+ | 进阶 | 十五（并发）、二十（反射注解） |
| 之后 | 工程化 | Maven/Gradle、JUnit、Spring Boot、MySQL |

## 23.2 练手项目（由易到难）

1. **命令行待办清单**：增删改查 + 文件持久化（练集合、IO、异常）。
2. **学生成绩管理**：排序、统计、分组（练 Stream、Comparator）。
3. **简易 HTTP 客户端**：调用公开 API 解析 JSON（练网络、Jackson）。
4. **多线程下载器**：线程池 + 分块下载（练并发）。
5. **图书管理 REST API**：Spring Boot + JPA + MySQL（练工程化）。

## 23.3 版本特性时间线

| 版本 | 重要特性 |
|---|---|
| Java 8 | Lambda、Stream、`java.time`、接口默认方法、Optional |
| Java 9 | 模块系统、`List.of`、JShell、私有接口方法 |
| Java 10 | `var` 局部变量类型推断 |
| Java 11（LTS） | `HttpClient`、`String.strip/isBlank/repeat`、单文件运行 |
| Java 14 | `switch` 表达式、`record`（预览）、有用的 NPE 信息 |
| Java 15 | 文本块正式 |
| Java 16 | `record` 正式、`instanceof` 模式匹配正式 |
| Java 17（LTS） | 密封类正式、`random` 新 API |
| Java 21（LTS） | **虚拟线程**、`switch` 模式匹配正式、记录模式、顺序集合 |
| Java 22 | 未命名变量与模式、FFM API（外部函数，正式） |
| Java 23 | Markdown 注释、ZGC 分代模式默认 |
| Java 24 | 移除 Security Manager、后量子加密、JEP 491 修复虚拟线程钉住 |
| Java 25（LTS） | 紧凑源文件 + 实例 main、模块导入（正式）、紧凑对象头（预览） |
| Java 27 | G1 全环境默认、紧凑对象头默认、结构化并发第七预览 |

> [!tip] 学哪个版本
> **本笔记基于 Java 21（LTS）**，它同时具备虚拟线程、模式匹配、record 等现代特性，生产环境被广泛支持。
> 新项目也可以直接上 **Java 25（最新 LTS）**，语法基本兼容。
> Java 27 属于功能版（非 LTS），等它沉淀到下一个 LTS 再上生产。

## 23.4 推荐资源

- 《Java 核心技术 卷 I / 卷 II》—— 本笔记的底本，工具书，常翻。
- 《Effective Java（第 3 版）》—— 进阶必读，90 条最佳实践。
- 官方文档：`https://docs.oracle.com/en/java/javase/21/docs/api/`
- 《Java 并发编程实战》—— 并发深入。
- 实践：LeetCode（练语法与算法）、写小项目（练工程）。

## 23.5 学习建议

1. **一定要动手敲**，看懂 ≠ 会写。
2. **先跑通再优化**，别一开始追求完美架构。
3. **善用 IDE**：IntelliJ IDEA 的自动补全、重构、调试器能省一半时间。
4. **学会看异常栈**：从下往上找「Caused by」，定位到自己代码的第一行。
5. **读源码从 JDK 开始**：`String`、`ArrayList`、`HashMap` 的实现都值得读。
6. **建立自己的笔记**（就是这份），定期回看和补充。

> [!success] 最后
> Java 的知识点很多，但核心就三块：**面向对象、集合、并发**。
> 把这三块吃透，再学框架会非常快。祝你学得开心！
