> [!info] 基于 **Spring Boot 4.2.x + Java 21 + Spring Framework 7**
> 面向「学完 Java 基础、准备做后端」的初学者；示例以 REST API 为主，**不涉及前端页面模板（Thymeleaf 等）**。
> 配套笔记：[[Java 学习笔记]]（语法、集合、并发、Stream）、[[MyBatis 学习笔记]]（持久层）。
> 版本说明：Spring Boot 4.2 是 2026 年 11 月的最新功能版，需要 Java 17+；本笔记用 Java 21（LTS）。

**目录**

- [[#一、Spring Boot 是什么]]
- [[#二、环境与版本]]
- [[#三、第一个项目：Hello World]]
- [[#四、项目结构详解]]
- [[#五、IoC、DI 与 Bean]]
- [[#六、自动配置原理]]
- [[#七、配置文件与 Profile]]
- [[#八、Web 开发：写 REST 接口]]
- [[#九、参数接收与校验]]
- [[#十、统一响应与全局异常]]
- [[#十一、日志]]
- [[#十二、数据访问：JdbcTemplate / JPA / MyBatis]]
- [[#十三、事务 @Transactional]]
- [[#十四、测试]]
- [[#十五、打包、部署与监控]]
- [[#十六、常用能力：缓存、定时、异步、事件、调用外部服务]]
- [[#十七、Spring Security 入门]]
- [[#十八、启动流程与 Bean 生命周期（原理）]]
- [[#十九、AOP、拦截器与过滤器]]
- [[#二十、常见坑清单]]
- [[#二十一、Boot 3.x 与 4.x 的差异]]
- [[#二十二、学习路线]]
- [[#附录：常用注解速查]]

---

# 一、Spring Boot 是什么

## 1.1 从 Spring 的痛点说起

Spring 框架很强，但传统 Spring 项目要写大量 XML / Java 配置：数据源、事务管理器、MVC 组件、JSON 转换器……一个 Web 项目光配置就好几百行。

Spring Boot 的定位：**Spring 的脚手架**，让你「开箱即用」。

| 能力 | 说明 |
|---|---|
| 自动配置 | 根据 classpath 上的依赖，自动帮你配好 Bean |
| 起步依赖（starter） | 一个依赖带进一整套相关库，版本由 Boot 统一管理 |
| 内嵌服务器 | 自带 Tomcat，打成 jar 直接 `java -jar` 运行 |
| 外部化配置 | `application.yml`、环境变量、命令行参数统一管理 |
| 生产监控 | Actuator 提供健康检查、指标、线程栈等 |
| 约定优于配置 | 按约定命名/放位置，就不用写配置 |

> [!tip] 一句话
> **Spring Boot 不是替代 Spring，而是让 Spring 变得「不用配置就能跑」。**
> 底层还是 Spring 的 IoC 容器、MVC、事务那一套。

## 1.2 它适合做什么

- REST API / 微服务后端（最常见）
- 定时任务、批处理、消息消费者
- 与数据库、Redis、消息队列、第三方 HTTP 服务集成

不适合：超低延迟场景、纯前端、需要极致启动速度的 CLI 小工具（那种用 Java 单文件 + GraalVM 更合适）。

---

# 二、环境与版本

## 2.1 版本对照

| 组合 | Java | Spring Framework | Jakarta EE | 说明 |
|---|---|---|---|---|
| **Spring Boot 4.2.x** | 17 ~ 27 | 7.1 | 11 | 本笔记基准，最新功能版 |
| Spring Boot 4.0.x | 17 ~ 27 | 7.0 | 11 | 4.x 首个版本 |
| Spring Boot 3.5.x | 17+ | 6.2 | 10 | 上一代 LTS 线，存量项目多 |
| Spring Boot 2.7.x | 8+ | 5.3 | javax.* | 已停止维护，**新项目不要用** |

> [!warning] 包名陷阱：javax → jakarta
> Boot 3 起，Servlet、Validation、JPA 等 API 从 `javax.*` 迁到 `jakarta.*`。
> 网上大量老教程写 `javax.servlet.http.HttpServletRequest`、`javax.validation.Valid`，在 Boot 4 里**编译不过**，要改成 `jakarta.*`。

## 2.2 你需要装什么

| 工具 | 版本 | 用途 |
|---|---|---|
| JDK | 21（LTS） | 运行与编译；你已有 |
| Maven | 3.9+ 或直接用 `mvnw` | 构建依赖 |
| IDE | IntelliJ IDEA / VS Code | 开发 |
| 数据库 | MySQL 8 / PostgreSQL（可选） | 持久层；入门可用 H2 |

> [!tip] 不想装 Maven
> Initializr 生成的项目自带 **Maven Wrapper**（`mvnw` / `mvnw.cmd`），第一次运行会自动下载 Maven，直接 `./mvnw` 即可。

## 2.3 创建项目：Spring Initializr

浏览器打开 [start.spring.io](https://start.spring.io)，选：

| 项 | 选择 |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | 4.2.x（最新稳定版） |
| Group | `com.example` |
| Artifact | `demo` |
| Packaging | Jar |
| Java | 21 |
| Dependencies | **Spring Web**、**Validation**（需要数据库再加 JDBC/JPA/MyBatis） |

点 **GENERATE** 下载 zip，解压用 IDEA 打开。

> [!warning] Boot 4 的 starter 改名了
> Initializr 的「Spring Web」在 Boot 4 生成的是 **`spring-boot-starter-webmvc`**；
> 老名字 `spring-boot-starter-web` 仍可用，但已标记为 deprecated（官方建议迁移）。
> 测试依赖也被拆开，Web 项目会生成 `spring-boot-starter-webmvc-test`，而不是老的 `spring-boot-starter-test`。

## 2.4 国内网络加速（可选）

Maven 中央仓库慢时，在 `~/.m2/settings.xml` 配阿里云镜像：

```xml
<settings>
  <mirrors>
    <mirror>
      <id>aliyun</id>
      <mirrorOf>central</mirrorOf>
      <name>Aliyun Maven</name>
      <url>https://maven.aliyun.com/repository/public</url>
    </mirror>
  </mirrors>
</settings>
```

---

# 三、第一个项目：Hello World

## 3.1 pom.xml（Initializr 生成）

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
    <relativePath/>
</parent>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <!-- Web MVC + 内嵌 Tomcat + Jackson -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <!-- 参数校验（jakarta.validation） -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <!-- 测试：Boot 4 按模块拆分 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

> [!tip] 版本不要手写
> 依赖的版本由 `spring-boot-starter-parent` 统一管理（BOM），**不要给 starter 写版本号**，否则容易冲突。

## 3.2 启动类

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

约定：**启动类放在根包**（`com.example.demo`），这样默认扫描它所在包及子包。

## 3.3 第一个接口

```java
package com.example.demo.web;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/hello")
public class HelloController {

    @GetMapping
    public String hello(@RequestParam(defaultValue = "世界") String name) {
        return "你好，" + name + "！";
    }
}
```

启动后访问：

```bash
curl "http://localhost:8080/api/hello?name=Java"
# 你好，Java！
```

启动日志关键行：

```
Tomcat started on port 8080 (http)
Started DemoApplication in 1.234 seconds
```

## 3.4 运行与打包

```bash
# 开发时热启动（改代码自动重启需额外加 devtools）
./mvnw spring-boot:run

# 打包成可执行 jar
./mvnw clean package

# 运行
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

> [!warning] 端口被占用
> `Port 8080 was already in use`：改 `server.port=8081`，或杀掉占用进程 `lsof -i :8080`。

## 3.5 改端口与上下文路径

```yaml
server:
  port: 8081
  servlet:
    context-path: /app    # 所有接口前加 /app 前缀
```

---

# 四、项目结构详解

## 4.1 标准目录

```
demo/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   ├── DemoApplication.java     # 启动类
    │   │   ├── web/                     # Controller
    │   │   ├── service/                 # 业务逻辑
    │   │   ├── repository/              # 数据访问
    │   │   ├── domain/                  # 实体
    │   │   ├── dto/                     # 请求/响应对象
    │   │   ├── config/                  # 配置类
    │   │   └── exception/               # 自定义异常、全局处理
    │   └── resources/
    │       ├── application.yml          # 主配置
    │       ├── application-dev.yml      # 开发环境
    │       ├── application-prod.yml     # 生产环境
    │       └── static/                  # 静态资源（可选）
    └── test/java/...                    # 测试
```

## 4.2 分层职责

| 层 | 注解 | 职责 | 不该做的事 |
|---|---|---|---|
| Controller | `@RestController` | 接收请求、参数校验、调用 Service、返回响应 | 写业务逻辑、直接查数据库 |
| Service | `@Service` | 业务规则、事务边界、编排多个 Repository | 依赖 HttpServletRequest |
| Repository / Mapper | `@Repository` / `@Mapper` | 数据访问 | 写业务判断 |
| Domain / Entity | — | 数据库映射 | 直接返回给前端（建议用 DTO） |
| DTO | record / 普通类 | 接口入参、出参 | 带持久化注解 |

> [!tip] 按功能分包 vs 按层分包
> 小项目按层（controller/service/repository）清晰；
> 大项目按功能（`order/`、`user/`，每个功能内再分层）更好维护，避免一个包几百个类。

## 4.3 为什么启动类要在根包

`@SpringBootApplication` 内含 `@ComponentScan`，默认扫描**启动类所在包及其子包**。
如果把启动类放到 `com.example.demo.web`，那 `service`、`repository` 包就不会被扫描，启动时报「找不到 Bean」。

---

# 五、IoC、DI 与 Bean

## 5.1 三个概念

- **IoC（控制反转）**：对象的创建、依赖关系交给 Spring 容器，而不是自己 `new`。
- **DI（依赖注入）**：容器把对象需要的依赖「注入」进去。
- **Bean**：由 Spring 容器创建和管理的对象。

```java
// 没有 IoC：自己 new，还要自己管依赖
UserService service = new UserService(new UserRepository(new DataSource(...)));

// 有 IoC：只声明需要什么，容器负责装配
@Service
public class UserService {
    private final UserRepository repository;
    public UserService(UserRepository repository) { this.repository = repository; }
}
```

## 5.2 注册 Bean 的常用方式

```java
@Component          // 通用组件
@Service            // 业务层（语义化，本质同 @Component）
@Repository         // 数据层（还能把数据库异常转成 Spring 的 DataAccessException）
@Controller         // 传统 MVC 控制器（返回页面）
@RestController     // = @Controller + @ResponseBody（返回 JSON）
@Configuration      // 配置类
```

```java
@Configuration
public class AppConfig {

    // @Bean：方法返回值注册为 Bean，方法名默认就是 Bean 名
    @Bean
    public Clock clock() {
        return Clock.systemDefaultZone();
    }
}
```

> [!tip] 什么时候用 @Bean
> 第三方类（不能加 `@Component`）需要交给容器管理时，用 `@Configuration + @Bean`。
> 自己写的类直接用 `@Component` / `@Service`。

## 5.3 依赖注入的三种方式

```java
// ✅ 构造器注入（推荐）：依赖不可变、便于测试、循环依赖能及早暴露
@Service
public class OrderService {
    private final OrderRepository repository;
    private final PaymentClient paymentClient;

    public OrderService(OrderRepository repository, PaymentClient paymentClient) {
        this.repository = repository;
        this.paymentClient = paymentClient;
    }
}

// ⚠️ 字段注入：能跑，但不推荐（难以单测、隐藏依赖）
@Service
public class BadService {
    @Autowired private OrderRepository repository;
}

// ⚠️ setter 注入：可选依赖时用
```

> [!tip] 单构造器可省略 @Autowired
> Spring 4.3+ 只要类里**只有一个构造器**，就会自动用它注入，不用写 `@Autowired`。

## 5.4 Bean 的作用域

| 作用域 | 说明 | 使用场景 |
|---|---|---|
| `singleton`（默认） | 容器内只有一个实例 | 无状态 Service、Repository |
| `prototype` | 每次获取都新建 | 有状态、短生命周期对象 |
| `request` | 每个 HTTP 请求一个 | Web 请求上下文 |
| `session` | 每个会话一个 | 登录会话 |

```java
@Component
@Scope("prototype")
public class TaskContext { }
```

> [!warning] 单例 Bean 不要存可变状态
> 默认单例 + 成员变量 = 所有请求共享，极易引发并发 Bug。
> 需要请求级数据就用方法参数、`ThreadLocal`（记得清理）或 request 作用域。

## 5.5 多个同类型 Bean：@Primary 与 @Qualifier

```java
@Configuration
public class PayConfig {
    @Bean @Primary
    public PayClient alipay() { return new AlipayClient(); }

    @Bean
    public PayClient wechat() { return new WechatClient(); }
}

@Service
public class OrderService {
    private final PayClient payClient;

    public OrderService(@Qualifier("wechat") PayClient payClient) {
        this.payClient = payClient;
    }
}
```

- 不加限定：注入 `@Primary` 的那个。
- 用 `@Qualifier("beanName")` 精确指定。
- 都没有且存在多个候选 → 启动报 `NoUniqueBeanDefinitionException`。

## 5.6 循环依赖

```java
// ❌ A 依赖 B，B 又依赖 A：构造器注入会直接启动失败
@Service class A { A(B b) {} }
@Service class B { B(A a) {} }
```

Spring 能通过「三级缓存」解决 **setter/字段注入** 的循环依赖，但这是**设计问题**，不是特性：

- Boot 2.6+ 默认禁止循环依赖（`spring.main.allow-circular-references=false`）。
- 正确做法：抽公共服务、用事件解耦、调整职责。

---

# 六、自动配置原理

## 6.1 @SpringBootApplication 拆开看

```java
@SpringBootApplication
// 等价于下面三个注解：
// @SpringBootConfiguration      标识配置类
// @EnableAutoConfiguration      开启自动配置
// @ComponentScan                扫描当前包及子包
```

## 6.2 自动配置到底做了什么

以数据源为例，`DataSourceAutoConfiguration` 大致逻辑：

1. 检查 classpath 上有没有 `DataSource` 相关类（`@ConditionalOnClass`）。
2. 检查容器里是否已经有 `DataSource` Bean（`@ConditionalOnMissingBean`）。
3. 读取 `spring.datasource.*` 配置。
4. 满足条件才创建默认的数据源 Bean。

所以：
- 你加了 H2 依赖 → 自动配一个内存数据库。
- 你自己定义了 `DataSource` Bean → 自动配置**退让**，用你的。

常用条件注解：

| 注解 | 生效条件 |
|---|---|
| `@ConditionalOnClass` | classpath 存在指定类 |
| `@ConditionalOnMissingBean` | 容器里没有指定 Bean |
| `@ConditionalOnProperty` | 配置项为指定值 |
| `@ConditionalOnWebApplication` | 是 Web 应用 |
| `@ConditionalOnBean` | 容器里有指定 Bean |

## 6.3 怎么查看生效了哪些自动配置

```bash
# 启动时加 --debug，控制台输出 CONDITIONS EVALUATION REPORT
java -jar app.jar --debug
```

或加 Actuator 后访问 `/actuator/conditions`。

## 6.4 排除某个自动配置

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
public class DemoApplication { }
```

或用配置（类名从 IDE 自动补全里取，不要手打）：

```yaml
spring:
  autoconfigure:
    exclude: 自动配置类的全限定名
```

> [!warning] 类名可能变
> Boot 4 把自动配置类按模块拆分到了不同包，网上老教程里的类名可能已经失效。
> 不确定时用 IDE 补全查全限定名，或优先用注解方式排除。

## 6.5 starter 的本质

`spring-boot-starter-webmvc` 本身几乎没代码，它只是**一组依赖的描述**：

```
spring-boot-starter-webmvc
├── spring-boot-starter-tomcat
├── spring-boot-starter-jackson
├── spring-boot-http-converter
└── spring-boot-webmvc
```

「加一个 starter = 引入一整套经过版本测试的依赖」。这也是 Boot 最省心的地方。

---

# 七、配置文件与 Profile

## 7.1 application.yml vs properties

Boot 同时支持 `application.properties` 和 `application.yml`，二选一即可。YAML 层级更清晰，推荐。

```yaml
server:
  port: 8080

spring:
  application:
    name: demo

app:
  name: 我的应用
  max-retry: 3
  admin-emails:
    - a@example.com
    - b@example.com
```

> [!warning] YAML 缩进必须用空格
> 不能用 Tab；同级缩进要一致。冒号后要有空格（`port: 8080`）。

## 7.2 读取配置的三种方式

### 方式一：@Value（简单场景）

```java
@Service
public class AppInfo {
    @Value("${app.name}")
    private String name;

    @Value("${app.max-retry:3}")   // 冒号后是默认值
    private int maxRetry;
}
```

### 方式二：@ConfigurationProperties（推荐，类型安全）

```java
@ConfigurationProperties(prefix = "app")
public record AppProperties(String name, int maxRetry, List<String> adminEmails) { }
```

注册方式（二选一）：

```java
@SpringBootApplication
@EnableConfigurationProperties(AppProperties.class)
public class DemoApplication { }

// 或扫描整个包
@ConfigurationPropertiesScan
```

> [!tip] record + 构造器绑定
> 用 record 时，Boot 会自动走构造器绑定；属性名用 kebab-case（`max-retry`）对应 `maxRetry`。
> 校验可加 `@Validated` + `@NotBlank` 等注解。

### 方式三：Environment（动态 key）

```java
@Service
public class EnvReader {
    private final Environment env;
    public EnvReader(Environment env) { this.env = env; }

    public String get(String key) {
        return env.getProperty(key);
    }
}
```

## 7.3 Profile：多环境配置

`application.yml` 里激活：

```yaml
spring:
  profiles:
    active: dev
```

或拆文件：

```
application.yml          # 公共配置
application-dev.yml      # 开发：本地数据库、debug 日志
application-prod.yml     # 生产：正式库、只开 info 日志
```

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo_dev
logging:
  level:
    com.example: debug

# application-prod.yml
spring:
  datasource:
    url: jdbc:mysql://db.internal:3306/demo
logging:
  level:
    root: warn
```

启动时指定：

```bash
java -jar app.jar --spring.profiles.active=prod
# 或环境变量
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

## 7.4 配置优先级（从高到低，记常用的）

1. 命令行参数 `--server.port=9000`
2. 环境变量 `SERVER_PORT=9000`
3. `application-{profile}.yml`（jar 外部 > jar 内部）
4. `application.yml`
5. 默认值

> [!tip] 生产环境的最佳实践
> **不要把数据库密码写进 jar**。用环境变量或配置中心（Nacos、Apollo、Spring Cloud Config）注入：
> `SPRING_DATASOURCE_PASSWORD=xxx`。

## 7.5 绑定复杂对象

```yaml
app:
  mail:
    host: smtp.example.com
    port: 465
    ssl: true
```

```java
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(String host, int port, boolean ssl) { }
```

---

# 八、Web 开发：写 REST 接口

## 8.1 REST 与 HTTP 方法

| 方法 | 语义 | 示例 |
|---|---|---|
| GET | 查询 | `GET /api/users`、`GET /api/users/1` |
| POST | 新建 | `POST /api/users` |
| PUT | 全量更新 | `PUT /api/users/1` |
| PATCH | 部分更新 | `PATCH /api/users/1` |
| DELETE | 删除 | `DELETE /api/users/1` |

接口路径用**名词复数**，不要用动词：`/api/users` 而不是 `/api/getUsers`。

## 8.2 常用注解

| 注解 | 作用 |
|---|---|
| `@RestController` | 控制器 + 返回值直接写 JSON |
| `@RequestMapping("/api/users")` | 类级别路径前缀 |
| `@GetMapping` / `@PostMapping` / ... | 方法级别映射 |
| `@PathVariable` | 路径变量 `/users/{id}` |
| `@RequestParam` | 查询参数 `?page=1` |
| `@RequestBody` | 请求体 JSON → 对象 |
| `@RequestHeader` | 请求头 |
| `@ResponseStatus` | 指定响应状态码 |
| `@CrossOrigin` | 跨域（开发期用，生产建议网关统一处理） |

## 8.3 一个完整的 Controller 示例

```java
package com.example.demo.web;

import com.example.demo.dto.*;
import com.example.demo.service.UserService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // GET /api/users?page=1&size=10
    @GetMapping
    public List<UserResponse> list(@RequestParam(defaultValue = "1") int page,
                                   @RequestParam(defaultValue = "10") int size) {
        return userService.list(page, size);
    }

    // GET /api/users/1
    @GetMapping("/{id}")
    public UserResponse get(@PathVariable long id) {
        return userService.get(id);
    }

    // POST /api/users
    @PostMapping
    public ResponseEntity<UserResponse> create(@Valid @RequestBody CreateUserRequest request) {
        UserResponse created = userService.create(request);
        return ResponseEntity
                .created(URI.create("/api/users/" + created.id()))
                .body(created);
    }

    // PUT /api/users/1
    @PutMapping("/{id}")
    public UserResponse update(@PathVariable long id,
                               @Valid @RequestBody UpdateUserRequest request) {
        return userService.update(id, request);
    }

    // DELETE /api/users/1
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable long id) {
        userService.delete(id);
    }
}
```

DTO 用 record：

```java
public record CreateUserRequest(
        @NotBlank(message = "姓名不能为空") String name,
        @Min(value = 0, message = "年龄不能为负") int age,
        @Email(message = "邮箱格式不正确") String email) { }

public record UserResponse(long id, String name, int age, String email) { }
```

## 8.4 返回值怎么写

```java
// 1. 直接返回对象 → 200 + JSON
@GetMapping("/{id}")
public UserResponse get(@PathVariable long id) { ... }

// 2. ResponseEntity：需要控制状态码/响应头
return ResponseEntity.ok(dto);
return ResponseEntity.status(201).body(dto);
return ResponseEntity.notFound().build();

// 3. void + @ResponseStatus
@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)
public void delete(@PathVariable long id) { }
```

## 8.5 日期与 JSON 格式

```java
public record OrderResponse(long id, LocalDateTime createdAt) { }
```

默认输出 ISO-8601：`2024-01-15T10:30:00`。想统一格式：

```yaml
spring:
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: Asia/Shanghai
```

> [!warning] 注意时区
> 服务端尽量存 UTC（或时间戳），展示时再转时区；
> 全局 `time-zone` 只影响序列化，业务计算仍要显式指定 `ZoneId`。

## 8.6 CORS 跨域

前后端分离开发时，浏览器会拦截跨域请求。开发期两种做法：

```java
// 方式一：局部
@CrossOrigin(origins = "http://localhost:5173")
@RestController
public class UserController { }

// 方式二：全局
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*");
    }
}
```

> [!warning] 生产环境不要 `allowedOrigins("*")` 又带 Cookie
> 浏览器会拒绝；应写明确的前端域名，或由 Nginx/网关统一处理跨域。

## 8.7 文件上传与下载（了解）

```java
@PostMapping("/upload")
public String upload(@RequestParam("file") MultipartFile file) throws IOException {
    file.transferTo(Path.of("/data/uploads", file.getOriginalFilename()));
    return file.getOriginalFilename();
}
```

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 20MB
```

---

# 九、参数接收与校验

## 9.1 各种参数来源

```java
@GetMapping("/search")
public List<UserResponse> search(
        @RequestParam String keyword,                    // ?keyword=xx
        @RequestParam(defaultValue = "1") int page,
        @RequestHeader("X-Trace-Id") String traceId,     // 请求头
        @CookieValue(value = "token", required = false) String token) { ... }

@PostMapping("/{id}/items")
public void add(@PathVariable long id,
                @RequestBody ItemRequest body,           // JSON 请求体
                @RequestPart("file") MultipartFile file) { ... }
```

## 9.2 校验注解（jakarta.validation）

```java
public record RegisterRequest(
        @NotBlank @Size(min = 2, max = 20) String username,
        @NotBlank @Size(min = 8, max = 32) String password,
        @Email String email,
        @Min(1) @Max(120) int age,
        @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式不正确") String phone,
        @NotNull @Future LocalDate birthday) { }
```

| 注解 | 适用类型 | 说明 |
|---|---|---|
| `@NotNull` | 任意 | 不能为 null（空字符串可以通过） |
| `@NotBlank` | 字符串 | 不能为 null 且 trim 后非空 |
| `@NotEmpty` | 字符串/集合 | 不能为 null 且长度 > 0 |
| `@Size(min,max)` | 字符串/集合/数组 | 长度范围 |
| `@Min` / `@Max` | 数值 | 范围 |
| `@Positive` / `@PositiveOrZero` | 数值 | 正数 |
| `@Email` | 字符串 | 邮箱 |
| `@Pattern` | 字符串 | 正则 |
| `@Past` / `@Future` | 时间 | 过去/未来 |
| `@Valid` | 对象/集合 | 级联校验 |

## 9.3 让校验生效

```java
@PostMapping
public UserResponse create(@Valid @RequestBody CreateUserRequest request) { ... }
```

- Controller 方法参数加 `@Valid`（或 `@Validated`），校验失败抛 `MethodArgumentNotValidException`。
- 嵌套对象：字段上再加 `@Valid`。
- 方法级校验（如 `@RequestParam` 上的 `@Min`）：类上加 `@Validated`。

## 9.4 自定义校验注解

```java
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = PhoneValidator.class)
public @interface Phone {
    String message() default "手机号格式不正确";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PhoneValidator implements ConstraintValidator<Phone, String> {
    private static final Pattern P = Pattern.compile("^1[3-9]\\d{9}$");
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value == null || P.matcher(value).matches();
    }
}
```

---

# 十、统一响应与全局异常

## 10.1 统一响应体（可选，但国内很常见）

```java
public record ApiResponse<T>(int code, String message, T data) {
    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(0, "ok", data);
    }
    public static <T> ApiResponse<T> fail(int code, String message) {
        return new ApiResponse<>(code, message, null);
    }
}
```

Controller 返回 `ApiResponse<UserResponse>`。

> [!warning] 两种风格二选一
> - **HTTP 语义优先**：成功 200/201，失败 4xx/5xx，body 直接是数据或 `ProblemDetail`（推荐 REST 风格）。
> - **统一 200 + code**：所有响应都 200，业务码放 body（国内团队常见，前端处理简单）。
> 两种都行，**别混用**。本笔记默认 HTTP 语义优先，统一响应只作为可选方案。

## 10.2 全局异常处理

```java
package com.example.demo.exception;

import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import java.util.LinkedHashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 参数校验失败 → 400
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, "参数校验失败");
        pd.setTitle("Validation Failed");

        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(e ->
                errors.putIfAbsent(e.getField(), e.getDefaultMessage()));
        pd.setProperty("errors", errors);
        return pd;
    }

    // 资源不存在 → 404
    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail handleNotFound(NotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    // 业务异常 → 400/409 等
    @ExceptionHandler(BizException.class)
    public ProblemDetail handleBiz(BizException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST, ex.getMessage());
        pd.setProperty("code", ex.getCode());
        return pd;
    }

    // 兜底 → 500，不要把堆栈返回给前端
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleOther(Exception ex) {
        log.error("未处理异常", ex);
        return ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR, "服务器开小差了，请稍后再试");
    }
}
```

`ProblemDetail` 是 Spring 6+ 的 RFC 7807 标准错误响应，返回 JSON：

```json
{
  "type": "about:blank",
  "title": "Validation Failed",
  "status": 400,
  "detail": "参数校验失败",
  "errors": { "email": "邮箱格式不正确" }
}
```

## 10.3 自定义业务异常

```java
public class BizException extends RuntimeException {
    private final String code;

    public BizException(String code, String message) {
        super(message);
        this.code = code;
    }
    public String getCode() { return code; }
}

public class NotFoundException extends RuntimeException {
    public NotFoundException(String message) { super(message); }
}
```

## 10.4 404 与 405 也要统一

默认情况下，找不到路径由 Spring 的 `NoHandlerFoundException` / `NoResourceFoundException` 处理；如需自定义：

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true     # 让框架异常也输出 ProblemDetail
```

---

# 十一、日志

## 11.1 默认方案：SLF4J + Logback

Boot 默认集成，直接用：

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class UserService {
    private static final Logger log = LoggerFactory.getLogger(UserService.class);

    public void create(String name) {
        log.info("创建用户: {}", name);          // 用 {} 占位，不要字符串拼接
        log.debug("调试信息");
        log.warn("警告");
        log.error("失败", ex);                   // 异常对象放最后一个参数
    }
}
```

> [!tip] Lombok 简化
> 加 Lombok 依赖后，类上写 `@Slf4j` 就能直接用 `log`，不用手写 `LoggerFactory`。

## 11.2 配置日志级别与输出

```yaml
logging:
  level:
    root: info
    com.example.demo: debug
    org.springframework.web: info
  file:
    name: logs/app.log          # 同时输出到文件
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
```

## 11.3 日志规范

- **用占位符** `log.info("id={}", id)`，不要 `"id=" + id`。
- **异常用 `log.error("msg", ex)`**，不要只打印 `ex.getMessage()`。
- **不要记录密码、token、身份证、银行卡**。
- 生产环境别开 `debug`（量太大、可能泄露信息）。
- 分布式系统要带 traceId（后面可接 Micrometer Tracing / SkyWalking）。

---

# 十二、数据访问：JdbcTemplate / JPA / MyBatis

> 三种方式按「控制力 vs 开发效率」取舍。新手建议先学 JdbcTemplate 理解 SQL，再上 MyBatis 或 JPA。

## 12.1 加依赖与数据源

```xml
<!-- JDBC + HikariCP 连接池 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<!-- MySQL 驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: ${DB_PASSWORD:123456}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 3000
```

## 12.2 方式一：JdbcTemplate（最接近 SQL）

```java
@Repository
public class UserJdbcRepository {

    private final JdbcTemplate jdbc;

    public UserJdbcRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    public List<User> findAll() {
        return jdbc.query("select id, name, age from users",
                (rs, rowNum) -> new User(rs.getLong("id"), rs.getString("name"), rs.getInt("age")));
    }

    public User findById(long id) {
        return jdbc.queryForObject(
                "select id, name, age from users where id = ?",
                (rs, rowNum) -> new User(rs.getLong("id"), rs.getString("name"), rs.getInt("age")),
                id);
    }

    public int insert(String name, int age) {
        return jdbc.update("insert into users(name, age) values (?, ?)", name, age);
    }
}
```

> [!warning] 必须用 `?` 占位符
> 拼接 SQL 字符串会导致 SQL 注入。`JdbcTemplate` 的参数绑定会自动转义。

## 12.3 方式二：Spring Data JPA（少写 SQL）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

```java
@Entity
@Table(name = "users")
public class User {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private int age;
    // getter/setter 或 Lombok
}

public interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByAgeGreaterThan(int age);          // 方法名即查询
    Optional<User> findByName(String name);
}
```

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate     # 生产用 validate/none，绝不用 update
    show-sql: true
    open-in-view: false      # 避免懒加载在视图层触发查询
```

JPA 优点：CRUD 几乎不用写；缺点：复杂查询和性能调优要懂 JPQL/Criteria。国内业务系统更常用 **MyBatis**，见 [[MyBatis 学习笔记]]。

## 12.4 方式三：MyBatis（国内主流）

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>4.1.0</version>   <!-- Boot 4.x 用 4.x；Boot 3.x 用 3.0.x -->
</dependency>
```

```yaml
mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.example.demo.domain
  configuration:
    map-underscore-to-camel-case: true
```

```java
@Mapper
public interface UserMapper {
    List<User> findAll();
    User findById(long id);
}
```

XML 与更多细节全部放在 [[MyBatis 学习笔记]]。

## 12.5 怎么选

| 场景 | 推荐 |
|---|---|
| 学习 SQL、简单报表、批量 | JdbcTemplate |
| 领域模型复杂、以对象为中心 | JPA / Hibernate |
| 复杂 SQL、需要精细控制、国内团队 | **MyBatis** |
| 单表 CRUD 想少写代码 | MyBatis-Plus |

---

# 十三、事务 @Transactional

## 13.1 基本用法

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final StockService stockService;

    public OrderService(OrderRepository orderRepository, StockService stockService) {
        this.orderRepository = orderRepository;
        this.stockService = stockService;
    }

    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);
        stockService.decrease(order.getProductId(), order.getQuantity());
        // 任何一步抛 RuntimeException，整个事务回滚
    }
}
```

## 13.2 关键规则

| 规则 | 说明 |
|---|---|
| 只对 **public 方法** 生效 | 底层是 AOP 代理，private/final 方法不拦截 |
| **同类内部调用不生效** | `this.method()` 不走代理，事务注解失效 |
| 默认只回滚 **RuntimeException / Error** | 受检异常要 `rollbackFor = Exception.class` |
| 只对 **Spring 管理的 Bean** 生效 | 自己 `new` 的对象没有代理 |
| 事务要加在 **Service 层** | 一个事务覆盖多个 Repository 操作 |

```java
// ❌ 自调用：事务不生效
public void createOrder() {
    this.doCreate();          // 同类调用，绕过了代理
}

@Transactional
public void doCreate() { ... }
```

解决：把方法拆到另一个 Service，或注入自身代理（不推荐），或使用 `TransactionTemplate`。

## 13.3 常用属性

```java
@Transactional(
    readOnly = true,                       // 只读查询，优化提示
    rollbackFor = Exception.class,         // 受检异常也回滚
    propagation = Propagation.REQUIRED,    // 默认：有事务就加入，没有就新建
    isolation = Isolation.READ_COMMITTED,  // 隔离级别
    timeout = 5                            // 超时（秒）
)
```

| 传播行为 | 说明 |
|---|---|
| `REQUIRED`（默认） | 有则加入，无则新建 |
| `REQUIRES_NEW` | 总是新建，挂起当前事务 |
| `NESTED` | 嵌套事务（保存点） |
| `SUPPORTS` | 有则加入，无则以非事务运行 |
| `NOT_SUPPORTED` | 以非事务运行，挂起当前事务 |

> [!warning] 事务里不要做慢操作
> 远程调用、发消息、发邮件尽量放到事务提交后（`@TransactionalEventListener(phase = AFTER_COMMIT)`），否则会长时间占着数据库连接和锁。

---

# 十四、测试

## 14.1 测试依赖（Boot 4 拆分了）

Initializr 生成的 Web 项目：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc-test</artifactId>
    <scope>test</scope>
</dependency>
```

需要 JUnit、Mockito、AssertJ 时，`spring-boot-starter-test` 仍然可用（聚合包）。

## 14.2 冒烟测试：上下文能启动

```java
@SpringBootTest
class DemoApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

## 14.3 Controller 测试：MockMvc

```java
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;

import static org.mockito.BDDMockito.given;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(UserController.class)              // 只加载 Web 层
@AutoConfigureMockMvc(addFilters = false)      // 关闭安全过滤器，专注测 MVC
class UserControllerTest {

    @Autowired MockMvc mockMvc;

    @MockitoBean                              // Boot 3.4+ / Boot 4：替代 @MockBean
    UserService userService;

    @Test
    void get_user() throws Exception {
        given(userService.get(1L)).willReturn(new UserResponse(1L, "张三", 18, "a@b.com"));

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("张三"));
    }

    @Test
    void create_invalid_body() throws Exception {
        mockMvc.perform(post("/api/users")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"name\":\"\",\"age\":-1}"))
                .andExpect(status().isBadRequest());
    }
}
```

> [!tip] @WebMvcTest 只加载一层
> 它不会加载 Service/Repository 的真实 Bean，所以要用 `@MockitoBean` 提供替身，测试快且隔离。

> [!warning] 项目里有 Spring Security 时
> `@WebMvcTest` 默认会启用安全过滤器，请求可能直接 401。
> 只想测 Controller 逻辑时加 `@AutoConfigureMockMvc(addFilters = false)`；
> 想连安全一起测，就用 `@WithMockUser` 并引入 `spring-security-test`。

> [!warning] Boot 4 的测试注解搬家了
> Boot 3：`@WebMvcTest` 在 `org.springframework.boot.test.autoconfigure.web.servlet`。
> Boot 4：移到 `org.springframework.boot.webmvc.test.autoconfigure`，`@AutoConfigureMockMvc` 同包。
> 照抄老教程时如果 import 报红，换成新包即可。

## 14.4 Service 单元测试：纯 Mockito

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock OrderRepository orderRepository;
    @Mock StockService stockService;
    @InjectMocks OrderService orderService;

    @Test
    void place_order() {
        Order order = new Order(1L, 2);
        orderService.placeOrder(order);

        verify(orderRepository).save(order);
        verify(stockService).decrease(1L, 2);
    }
}
```

## 14.5 数据库测试

- `@DataJpaTest`：只加载 JPA + 内存数据库。
- `@MybatisTest`：MyBatis 提供，自动回滚。
- **Testcontainers**：用真实 MySQL/Redis 容器，CI 里最可靠：

```java
@Testcontainers
@SpringBootTest
class UserRepositoryIT {
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.4");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
    }
}
```

> [!warning] 测试别连生产库
> 单测用内存库或容器；集成测试显式指定测试 profile。

---

# 十五、打包、部署与监控

## 15.1 打可执行 jar

```bash
./mvnw clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

`spring-boot-maven-plugin` 会把依赖打进 jar（BOOT-INF），并指定 `Main-Class`。

```bash
# 解压看结构（了解）
jar tf target/demo-0.0.1-SNAPSHOT.jar | head
```

## 15.2 生产启动参数

```bash
java -Xms512m -Xmx512m \
     -XX:+UseG1GC \
     -Duser.timezone=Asia/Shanghai \
     -jar app.jar --spring.profiles.active=prod
```

| 参数 | 说明 |
|---|---|
| `-Xms` / `-Xmx` | 堆初始/最大值，生产建议设成一样，避免动态扩缩 |
| `-XX:+UseG1GC` | G1 是 Boot 4 / JDK 默认，可省略 |
| `-Duser.timezone` | 指定时区，避免容器 UTC 导致时间差 8 小时 |
| `--spring.profiles.active` | 激活环境 |

## 15.3 优雅停机

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

收到 SIGTERM 后，先停止接收新请求，等处理中的请求完成（最多 30s），再关闭。

> [!tip] 配合 Kubernetes
> `terminationGracePeriodSeconds` 要大于 `timeout-per-shutdown-phase`，否则还没处理完就被强杀。

## 15.4 Docker 部署

```dockerfile
# 多阶段构建
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN ./mvnw -q -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENV TZ=Asia/Shanghai
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
docker build -t demo:1.0 .
docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE=prod demo:1.0
```

> [!tip] 更省事：Buildpacks
> `./mvnw spring-boot:build-image` 不用写 Dockerfile 也能构建镜像（需要 Docker）。

## 15.5 Actuator 监控

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,env,loggers
  endpoint:
    health:
      show-details: when_authorized
```

| 端点 | 用途 |
|---|---|
| `/actuator/health` | 健康检查（K8s 探针） |
| `/actuator/metrics` | JVM、HTTP、连接池指标 |
| `/actuator/env` | 环境变量与配置（敏感！要鉴权） |
| `/actuator/loggers` | 运行时改日志级别 |
| `/actuator/threaddump` | 线程栈，排查卡死 |

> [!warning] 生产安全
> Actuator 端点可能泄露配置和堆信息。**只暴露必要端点**，并用 Spring Security 保护，或只开在内网端口。

## 15.6 健康检查与 K8s 探针

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
```

- 存活探针：`/actuator/health/liveness`
- 就绪探针：`/actuator/health/readiness`

---

# 十六、常用能力：缓存、定时、异步、事件、调用外部服务

## 16.1 缓存

先加缓存 starter（Boot 4 的缓存自动配置在这个模块里，少了它会报「找不到 CacheManager」）：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```java
// 建议单独放一个配置类，而不是写在启动类上（原因见下面的 warning）
@Configuration
@EnableCaching
public class CacheConfig { }
```

```java
@Service
public class ProductService {

    @Cacheable(cacheNames = "product", key = "#id")     // 先查缓存，没有才执行方法
    public Product get(long id) { ... }

    @CachePut(cacheNames = "product", key = "#p.id")    // 更新缓存
    public Product update(Product p) { ... }

    @CacheEvict(cacheNames = "product", key = "#id")    // 删除缓存
    public void delete(long id) { ... }
}
```

默认用 `ConcurrentMapCacheManager`（进程内）。生产多实例要换 Redis：

```yaml
spring:
  cache:
    type: redis
```

> [!warning] 缓存三大问题
> 穿透（查不存在的数据）、击穿（热点 key 过期）、雪崩（大量 key 同时过期）。
> 入门阶段先记住：**空值也缓存、热点加随机过期、Redis 做集群**。

> [!warning] 只加 @EnableCaching 不够
> Boot 4 把缓存自动配置拆到了 `spring-boot-starter-cache`；不加依赖会启动失败：
> `No qualifying bean of type 'org.springframework.cache.CacheManager'`。
>
> 另外，`@EnableCaching` 写在**启动类**上时，`@WebMvcTest` 切片测试也会被启用缓存，
> 但切片不加载缓存自动配置 → 测试启动失败。把它放到独立的 `CacheConfig` 配置类即可，
> 切片测试不会扫描到它。

## 16.2 定时任务

```java
@SpringBootApplication
@EnableScheduling
public class DemoApplication { }
```

```java
@Component
public class ReportJob {

    private static final Logger log = LoggerFactory.getLogger(ReportJob.class);

    // 每 5 分钟
    @Scheduled(fixedRate = 5 * 60 * 1000)
    public void every5Minutes() { ... }

    // 每天凌晨 2 点（秒 分 时 日 月 周）
    @Scheduled(cron = "0 0 2 * * *", zone = "Asia/Shanghai")
    public void dailyReport() { ... }
}
```

> [!warning] 多实例重复执行
> `@Scheduled` 在每个实例上都会跑。集群环境要用分布式锁（Redis/数据库）或调度中心（XXL-JOB、Quartz 集群）。

## 16.3 异步

```java
@SpringBootApplication
@EnableAsync
public class DemoApplication { }
```

```java
@Service
public class MailService {

    @Async
    public CompletableFuture<Void> sendAsync(String to) {
        // 耗时操作
        return CompletableFuture.completedFuture(null);
    }
}
```

> [!warning] @Async 的三个坑
> 1. 同类内部调用不生效（和事务一样，走代理）。
> 2. 方法必须是 public。
> 3. 默认线程池可能无限增长，生产要自定义 `Executor`。

```java
@Configuration
public class AsyncConfig {
    @Bean
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.initialize();
        return executor;
    }
}
```

## 16.4 事件（解耦）

```java
// 事件
public record OrderCreatedEvent(long orderId) { }

// 发布
@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;
    public OrderService(ApplicationEventPublisher publisher) { this.publisher = publisher; }

    public void create(Order order) {
        // ... 保存订单
        publisher.publishEvent(new OrderCreatedEvent(order.getId()));
    }
}

// 监听
@Component
public class OrderListener {
    @EventListener
    public void onCreated(OrderCreatedEvent event) {
        // 发短信、加积分……
    }

    // 事务提交后才执行（推荐，避免事务回滚了消息已发）
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void afterCommit(OrderCreatedEvent event) { }
}
```

## 16.5 调用外部 HTTP 服务：RestClient

Boot 3.2+ 提供 `RestClient`（同步、链式），替代 `RestTemplate`：

```java
@Configuration
public class HttpClientConfig {
    @Bean
    public RestClient restClient() {
        return RestClient.builder()
                .baseUrl("https://api.example.com")
                .defaultHeader("X-Api-Key", "xxx")
                .build();
    }
}

@Service
public class WeatherService {
    private final RestClient client;
    public WeatherService(RestClient client) { this.client = client; }

    public Weather weather(String city) {
        return client.get()
                .uri("/weather?city={city}", city)
                .retrieve()
                .body(Weather.class);
    }
}
```

> [!tip] 还有两种客户端
> - `WebClient`：响应式、非阻塞。
> - HTTP Interface（`@HttpExchange`）：声明式接口，Boot 4 支持自动装配，适合服务间调用。

---

# 十七、Spring Security 入门

> 只讲「最小可用」：加依赖、默认登录、放行接口、自定义用户。深入请单独学 Spring Security 7。

## 17.1 加依赖后的默认行为

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

启动后：
- 所有请求都要登录。
- 控制台打印随机密码：`Using generated security password: xxxx`。
- 浏览器访问会跳转登录页；用户名 `user`。

## 17.2 基础配置（Security 6/7 的 Lambda DSL）

```java
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())                 // 纯 API 可关；有 Cookie 会话则要开
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults());        // 入门先用 Basic，生产用 JWT/OAuth2
        return http.build();
    }

    @Bean
    public UserDetailsService users(PasswordEncoder encoder) {
        UserDetails user = User.withUsername("admin")
                .password(encoder.encode("123456"))
                .roles("ADMIN")
                .build();
        return new InMemoryUserDetailsManager(user);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

> [!warning] 密码必须加密存储
> 用 `BCryptPasswordEncoder`，**不要**明文或 MD5。登录接口自己写的话，用 `AuthenticationManager` 校验。

> [!tip] 前后端分离的常见方案
> 关闭 Session（`SessionCreationPolicy.STATELESS`），用 JWT 过滤器校验 `Authorization: Bearer xxx`。
> 这是进阶内容，先把「放行 / 角色 / 加密」跑通。

---

# 十八、启动流程与 Bean 生命周期（原理）

## 18.1 SpringApplication.run 做了什么

```
1. 准备 Environment       读取 application.yml、环境变量、命令行参数
2. 创建 ApplicationContext 根据是否 Web 选择 Servlet/Reactive 容器
3. 准备上下文             加载启动类、执行 Initializer
4. refresh()              核心：解析配置类 → 注册 BeanDefinition → 实例化单例 Bean
5. 启动内嵌服务器         Tomcat/Jetty 开始监听端口
6. 执行 Runner            CommandLineRunner / ApplicationRunner
7. 发布 ready 事件        启动完成
```

## 18.2 Bean 生命周期

```
实例化（构造器）
  → 属性注入（依赖）
  → Aware 接口回调（BeanNameAware、ApplicationContextAware...）
  → BeanPostProcessor#postProcessBeforeInitialization
  → @PostConstruct
  → InitializingBean#afterPropertiesSet
  → 自定义 init-method
  → BeanPostProcessor#postProcessAfterInitialization（AOP 代理在这里生成）
  → 使用
  → @PreDestroy
  → DisposableBean#destroy
  → 自定义 destroy-method
```

> [!tip] 记住三个扩展点
> `@PostConstruct`（Bean 就绪后初始化）、`@PreDestroy`（容器关闭前清理）、`BeanPostProcessor`（改 Bean，AOP 的入口）。

## 18.3 CommandLineRunner：启动后执行

```java
@Component
public class StartupRunner implements CommandLineRunner {
    @Override
    public void run(String... args) {
        System.out.println("应用启动完成，参数：" + java.util.Arrays.toString(args));
    }
}
```

适合：预热缓存、打印配置、一次性数据初始化。**不要在这里做耗时阻塞操作**，会拖慢启动。

---

# 十九、AOP、拦截器与过滤器

## 19.1 三者对比

| | Filter | Interceptor | AOP |
|---|---|---|---|
| 所属 | Servlet 规范 | Spring MVC | Spring AOP |
| 作用对象 | 所有请求（含静态资源） | Controller 方法 | 任意 Bean 方法 |
| 能否拿到方法参数 | 否 | 是（`HandlerMethod`） | 是（`JoinPoint`） |
| 典型用途 | 编码、CORS、鉴权、日志 MDC | 登录校验、权限、耗时统计 | 事务、缓存、自定义注解 |

## 19.2 拦截器示例：统计耗时

```java
@Component
public class TimingInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                             Object handler) {
        request.setAttribute("start", System.currentTimeMillis());
        return true;   // false 则中断请求
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        long cost = System.currentTimeMillis() - (long) request.getAttribute("start");
        System.out.println(request.getMethod() + " " + request.getRequestURI() + " 耗时 " + cost + "ms");
    }
}
```

注册：

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    private final TimingInterceptor timingInterceptor;
    public WebConfig(TimingInterceptor timingInterceptor) { this.timingInterceptor = timingInterceptor; }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(timingInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/public/**");
    }
}
```

## 19.3 AOP 示例：自定义注解记录操作日志

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
```

> [!warning] Boot 3 里叫 `spring-boot-starter-aop`
> Boot 4 改名 `spring-boot-starter-aspectj`；写老项目时注意。

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface OperationLog {
    String value();
}

@Aspect
@Component
public class OperationLogAspect {

    private static final Logger log = LoggerFactory.getLogger(OperationLogAspect.class);

    @Around("@annotation(operationLog)")
    public Object around(ProceedingJoinPoint pjp, OperationLog operationLog) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            Object result = pjp.proceed();
            log.info("[{}] 成功，耗时 {}ms", operationLog.value(), System.currentTimeMillis() - start);
            return result;
        } catch (Throwable e) {
            log.error("[{}] 失败", operationLog.value(), e);
            throw e;
        }
    }
}
```

> [!warning] AOP 只对 Spring Bean 生效
> 同类自调用、private 方法、final 方法都不会被代理拦截。

---

# 二十、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 启动类不在根包 | 启动报找不到 Bean | 放到根包，或手动 `@ComponentScan` |
| 2 | 用了 `javax.*` | 编译失败 | Boot 3+ 全部改 `jakarta.*` |
| 3 | `@Transactional` 自调用 | 事务不回滚 | 拆到另一个 Service，或事务模板 |
| 4 | `@Transactional` 加在 private 方法 | 不生效 | 改为 public |
| 5 | 吞掉异常导致事务不回滚 | 数据不一致 | 别 catch 后不抛 |
| 6 | 单例 Bean 存请求数据 | 数据串号 | 用方法参数 / ThreadLocal（记得清） |
| 7 | 循环依赖 | 启动失败 | 重构职责，别开 `allow-circular-references` |
| 8 | 生产开 `ddl-auto: update` | 表结构被改坏 | 用 Flyway/Liquibase 管迁移 |
| 9 | 直接返回 Entity | 泄露字段、懒加载异常 | 转 DTO |
| 10 | `open-in-view=true` | 视图层触发 SQL | 设 `false`，查询时把数据取全 |
| 11 | JPA N+1 | 一条列表查询几百条 SQL | `@EntityGraph` / `join fetch` / 批量 |
| 12 | MyBatis 用 `${}` | SQL 注入 | 一律 `#{}`（除非排序字段白名单） |
| 13 | 日志拼接字符串 | 性能差、格式乱 | `log.info("id={}", id)` |
| 14 | 配置写死密码 | 泄露 | 环境变量/配置中心 |
| 15 | 时区不对 | 时间差 8 小时 | 容器 `TZ` + JVM `-Duser.timezone` |
| 16 | 端口被占用 | 启动失败 | 改端口或杀进程 |
| 17 | Actuator 全开 | 信息泄露 | 只暴露 health/info，加鉴权 |
| 18 | `@Async` 同类调用 | 不同步/不异步 | 拆类或注入自身代理 |
| 19 | `spring-boot-starter-web` 写死版本 | 依赖冲突 | 不写版本，用 BOM |
| 20 | 测试连生产库 | 数据被污染 | 测试 profile / 容器库 |

## 20.1 排查启动失败的顺序

1. 看**最下面的 `Caused by`**（真正的根因）。
2. 看是不是**端口占用**、**Bean 找不到**、**配置项缺失**、**数据库连不上**。
3. 加 `--debug` 看自动配置报告。
4. 用 `@SpringBootTest` 最小复现。

---

# 二十一、Boot 3.x 与 4.x 的差异

| 维度 | Boot 3.5.x | Boot 4.2.x |
|---|---|---|
| Spring Framework | 6.2 | 7.1 |
| Java | 17+ | 17+（推荐 21/25） |
| Jakarta EE | 10 | 11 |
| Web starter | `spring-boot-starter-web` | **`spring-boot-starter-webmvc`**（web 已废弃） |
| 测试 starter | `spring-boot-starter-test` 一把梭 | 按模块拆分（`*-test`），也可继续用 `starter-test` |
| Mock | `@MockBean`（3.4 起废弃） | **`@MockitoBean`** |
| 模块化 | 自动配置集中 | 按模块拆分，starter 更细 |
| 兼容老配置 | — | `spring-boot-starter-classic` 提供经典自动配置 |
| 空安全 | 无统一注解 | JSpecify 注解 |
| API 版本化 | 不支持 | 支持（`version` 属性） |
| HTTP 服务客户端 | 需手写 | 声明式客户端自动装配 |

> [!tip] 学习资料怎么选
> 网上 80% 的教程还是 Boot 2.x/3.x。遇到 `javax`、`spring-boot-starter-web`、`@MockBean` 时，按上表替换成 Boot 4 的写法即可，**核心概念完全一样**。

## 21.1 从 Boot 3 升级到 4 的检查清单

1. JDK 至少 17，建议 21。
2. 全局替换 `javax.*` → `jakarta.*`（如果还没换）。
3. `spring-boot-starter-web` → `spring-boot-starter-webmvc`（或保留，但会有警告）。
4. `@MockBean` → `@MockitoBean`。
5. 检查 Jackson 版本相关的自定义序列化器。
6. 检查第三方 starter 是否支持 Boot 4（如 MyBatis 用 4.x、PageHelper 用 4.x）。
7. 跑一遍集成测试 + 冒烟测试。

---

# 二十二、学习路线

## 22.1 四周入门计划

| 周 | 目标 | 内容 |
|---|---|---|
| 第 1 周 | 能跑起来 | 第三章 Hello World、第四章结构、第五章 IoC、第七章配置 |
| 第 2 周 | 能写接口 | 第八章 REST、第九章校验、第十章异常、第十一章日志 |
| 第 3 周 | 能连数据库 | 第十二章、第十三章事务、[[MyBatis 学习笔记]] |
| 第 4 周 | 能上线 | 第十四章测试、第十五章打包部署、第十六章缓存/定时 |

## 22.2 练手项目

1. **待办事项 API**：CRUD + H2 + 校验 + 全局异常（1～2 天）。
2. **用户管理**：MySQL + MyBatis + 分页 + 统一响应（3～5 天）。
3. **短链接服务**：Redis 缓存 + 唯一 ID + 统计（1 周）。
4. **订单系统**：事务、库存扣减、幂等、定时对账（2 周）。

## 22.3 推荐资源

- 官方文档：<https://docs.spring.io/spring-boot/>
- Spring Guides：<https://spring.io/guides>
- 《Spring 实战（第 6 版）》—— 系统全面
- 《Spring Boot 编程思想》—— 原理深入（小马哥）

## 22.4 学习建议

1. **先跑通，再懂原理**：自动配置一开始当黑盒用，遇到问题再 `--debug` 拆。
2. **每个注解都动手验证**：删掉 `@Service` 看报什么错，比背概念有效。
3. **读日志**：启动日志、异常栈是最好的老师。
4. **按官方文档学**，少看三年前的博客（尤其 `javax` 时代的）。
5. **养成写测试的习惯**：至少覆盖 Service 的核心分支。

---

# 附录：常用注解速查

| 注解 | 位置 | 作用 |
|---|---|---|
| `@SpringBootApplication` | 启动类 | 组合注解，开启自动配置与扫描 |
| `@RestController` | 类 | REST 控制器，返回 JSON |
| `@RequestMapping` | 类/方法 | 路径映射 |
| `@GetMapping` 等 | 方法 | HTTP 方法映射 |
| `@PathVariable` | 参数 | 路径变量 |
| `@RequestParam` | 参数 | 查询参数 |
| `@RequestBody` | 参数 | JSON 请求体 |
| `@RequestHeader` | 参数 | 请求头 |
| `@Valid` / `@Validated` | 参数/类 | 触发校验 |
| `@Service` / `@Repository` / `@Component` | 类 | 注册 Bean |
| `@Configuration` + `@Bean` | 类/方法 | 手动注册 Bean |
| `@Autowired` | 构造器/字段 | 注入（单构造器可省） |
| `@Qualifier` | 参数/字段 | 指定 Bean 名 |
| `@Primary` | Bean | 默认候选 |
| `@Value` | 字段 | 注入单个配置 |
| `@ConfigurationProperties` | 类 | 批量绑定配置 |
| `@Transactional` | 方法/类 | 事务 |
| `@Cacheable` / `@CacheEvict` | 方法 | 缓存 |
| `@Scheduled` | 方法 | 定时任务 |
| `@Async` | 方法 | 异步执行 |
| `@EventListener` | 方法 | 监听事件 |
| `@RestControllerAdvice` | 类 | 全局异常/响应处理 |
| `@ExceptionHandler` | 方法 | 处理指定异常 |
| `@ControllerAdvice` | 类 | 全局增强 |
| `@CrossOrigin` | 类/方法 | 跨域 |
| `@SpringBootTest` | 测试类 | 加载完整上下文 |
| `@WebMvcTest` | 测试类 | 只加载 Web 层 |
| `@MockitoBean` | 测试字段 | 替换容器中的 Bean |
| `@EnableCaching` / `@EnableScheduling` / `@EnableAsync` | 配置类 | 开启对应能力 |

## 23.6 全家桶延伸阅读

| 笔记 | 内容 |
|---|---|
| [[Spring Framework 学习笔记]] | IoC、AOP、事务、MVC 内部原理 |
| [[Spring Security 学习笔记]] | 认证授权、JWT、OAuth2 |
| [[Spring Data JPA 学习笔记]] | ORM、关联映射、N+1 |
| [[Spring Cloud 学习笔记]] | 注册中心、网关、Feign、熔断 |
| [[Redis 学习笔记]] | 缓存、分布式锁、限流 |
| [[Web 开发基础 学习笔记]] | HTTP、Nginx、Docker、Maven |
| [[消息队列 学习笔记]] | RabbitMQ、Kafka、可靠性 |
| [[MyBatis 学习笔记]] | SQL 映射、动态 SQL、MyBatis-Plus |
<<<<<<< HEAD
=======
| [[Maven 与 Gradle 学习笔记]] | 构建工具、依赖管理、多模块、发布 |
>>>>>>> 3fc2613dcc46f7298c0770354f7dfe4f62498a6d

> [!success] 最后
> Spring Boot 的核心就三件事：**Bean 的管理、自动配置、Web + 数据访问**。
> 把这三块打通，再学 Spring Cloud、消息队列、Redis 会非常顺。
> 遇到问题先看官方文档，再看异常栈的 `Caused by`。祝你早日上线第一个服务！
