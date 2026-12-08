> [!info] 基于 **Spring Framework 7.1 + Spring Boot 4.2 + Java 21**
> 这是「Spring 全家桶」的总览与核心篇：讲清楚 Boot 背后到底发生了什么。
> 前置：[[Java 学习笔记]]、[[SpringBoot 学习笔记]]（会写 REST 接口即可）。
> 读法：先把第二、三、四、五章（IoC/AOP/事务）吃透，再看 MVC 内部原理。

**目录**

- [[#一、Spring 生态地图]]
- [[#二、IoC 容器]]
- [[#三、依赖注入详解]]
- [[#四、AOP 面向切面编程]]
- [[#五、事务管理]]
- [[#六、事件、资源与国际化]]
- [[#七、SpEL 与数据校验]]
- [[#八、Spring MVC 内部原理]]
- [[#九、测试]]
- [[#十、常见坑与最佳实践]]
- [[#十一、学习路线]]

---

# 一、Spring 生态地图

## 1.1 Spring 到底有多少个项目

「Spring 全家桶」不是某一个框架，而是一组项目。初学最容易迷路，先看地图：

| 项目 | 解决什么问题 | 你需要学到什么程度 |
|---|---|---|
| **Spring Framework** | IoC 容器、AOP、MVC、事务、事件 | **必须精通核心** |
| **Spring Boot** | 自动配置、起步依赖、内嵌服务器 | 必须会 |
| **Spring MVC** | Web 层（REST 接口） | 必须会 |
| **Spring Data** | 数据访问（JPA、Redis、MongoDB…） | 至少会 JPA 或 MyBatis |
| **Spring Security** | 认证、授权、OAuth2 | 必须会基础 + JWT |
| **Spring Cloud** | 微服务（注册、配置、网关、调用） | 有微服务需求再学 |
| **Spring Batch** | 批处理（大批量数据的定时任务） | 用到再学 |
| **Spring Integration** | 企业集成（消息路由、文件轮询） | 用到再学 |
| **Spring AMQP / Kafka** | 消息队列集成 | 用到再学 |
| **Spring Session** | 分布式会话 | 集群部署时学 |
| **Spring GraphQL** | GraphQL 服务端 | 用到再学 |
| **Spring Modulith** | 模块化单体、事件驱动 | 进阶架构 |
| **Spring AI** | 接入大模型 | 新方向，按需 |
| **Spring WebFlux** | 响应式非阻塞 Web | 高并发 IO 场景再学 |
| **Spring Shell** | 命令行应用 | 很少用 |

## 1.2 它们之间的依赖关系

```
Spring Framework（地基：IoC、AOP、MVC、事务）
        ↑
Spring Boot（脚手架：自动配置 + 内嵌容器）
        ↑
Spring Data / Security / Cloud / Batch …（各领域能力）
```

- **Spring Boot 不是替代 Spring Framework**，它只是把 Spring 的配置自动化了。
- 学 Boot 遇到「为什么这个 Bean 会自动出现」，答案都在 Framework 的自动配置条件里。

## 1.3 学习顺序建议

1. **IoC / DI**：对象怎么交给容器管。
2. **AOP**：事务、日志、权限为什么一个注解就生效。
3. **事务**：数据一致性的底线。
4. **MVC**：一个 HTTP 请求怎么变成你的方法调用。
5. **Security**：认证授权。
6. **Data**：JPA 或 MyBatis。
7. **Cloud**：最后再碰微服务。

> [!warning] 不要一上来学 Spring Cloud
> 单体都写不明白时上微服务，只会把问题放大：分布式事务、链路追踪、服务治理，每一个都比 CRUD 难。
> 先把单体写稳，再拆。

---

# 二、IoC 容器

## 2.1 什么是 IoC

**IoC（Inversion of Control，控制反转）**：对象的创建、依赖装配、生命周期管理，从「程序员 new」反转给「容器」。

```java
// 传统方式：自己创建、自己装配
UserRepository repo = new UserRepository(new DataSource(...));
UserService service = new UserService(repo);

// IoC：只声明依赖，容器负责创建与注入
@Service
public class UserService {
    private final UserRepository repo;
    public UserService(UserRepository repo) { this.repo = repo; }
}
```

**DI（Dependency Injection）** 是 IoC 的实现方式：容器把依赖「注入」进来。

## 2.2 BeanFactory 与 ApplicationContext

| | BeanFactory | ApplicationContext |
|---|---|---|
| 定位 | 最底层容器 | 面向应用的容器（推荐） |
| 功能 | Bean 的创建与获取 | 继承 BeanFactory，增加事件、国际化、资源加载、AOP 等 |
| 懒加载 | 默认懒加载（getBean 才创建） | 默认启动时预实例化单例 |
| 实现 | `DefaultListableBeanFactory` | `AnnotationConfigApplicationContext`、`ClassPathXmlApplicationContext` |

日常开发只用 `ApplicationContext`（Boot 里由 `SpringApplication` 创建）。

## 2.3 BeanDefinition：Bean 的「图纸」

容器不是直接 new 对象，而是先读取配置，生成 `BeanDefinition`（Bean 定义），再根据它实例化。

一个 BeanDefinition 包含：

- Bean 的类名
- 作用域（singleton / prototype）
- 是否懒加载
- 构造器参数、属性值
- 初始化方法、销毁方法
- 依赖的 Bean

注册 BeanDefinition 的三种方式：

```java
// 1. 注解 + 组件扫描
@Component
public class MyService { }

// 2. @Bean 方法
@Configuration
public class AppConfig {
    @Bean
    public MyService myService() { return new MyService(); }
}

// 3. 编程式注册（框架/动态场景）
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
ctx.registerBean("myService", MyService.class);
ctx.refresh();
```

## 2.4 组件扫描

```java
@Configuration
@ComponentScan(basePackages = "com.example")
public class AppConfig { }
```

- `@SpringBootApplication` 自带 `@ComponentScan`，扫描启动类所在包及子包。
- 被扫描的注解：`@Component`、`@Service`、`@Repository`、`@Controller`、`@RestController`、`@Configuration`。
- 可以用 `includeFilters` / `excludeFilters` 精细控制（少用）。

> [!warning] 扫描不到 = 找不到 Bean
> 启动类位置不对、包名写错、类在 jar 外部没被扫到，都会导致 `NoSuchBeanDefinitionException`。

## 2.5 Bean 的名称

```java
@Service
public class UserService { }          // Bean 名：userService（类名首字母小写）

@Service("userSvc")
public class UserService { }          // 显式指定：userSvc

@Bean
public UserService createUserService() { ... }   // 方法名：createUserService
```

按类型注入不依赖名字；按名字注入（`@Qualifier`）才需要关心。

## 2.6 作用域

| 作用域 | 说明 | 典型用途 |
|---|---|---|
| `singleton`（默认） | 容器内一个实例 | 无状态 Service |
| `prototype` | 每次获取新建 | 有状态对象 |
| `request` | 每个 HTTP 请求一个 | 请求上下文 |
| `session` | 每个会话一个 | 登录用户 |
| `application` | ServletContext 级 | 全局配置 |
| `websocket` | WebSocket 会话级 | WebSocket |

```java
@Component
@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { }
```

> [!warning] 单例里注入原型
> 单例 Bean 只在创建时注入一次原型 Bean，之后拿到的都是同一个。
> 需要每次新对象时注入 `ObjectProvider<T>` 或 `ApplicationContext`，用时再 `getBean`。

## 2.7 Bean 的生命周期（重点）

```
1. 读取 BeanDefinition
2. 实例化（构造器）
3. 属性填充（依赖注入）
4. Aware 回调：BeanNameAware、BeanFactoryAware、ApplicationContextAware
5. BeanPostProcessor#postProcessBeforeInitialization
6. @PostConstruct
7. InitializingBean#afterPropertiesSet
8. 自定义 init-method
9. BeanPostProcessor#postProcessAfterInitialization（AOP 代理在这里生成）
10. 使用
11. @PreDestroy
12. DisposableBean#destroy
13. 自定义 destroy-method
```

```java
@Component
public class LifecycleDemo implements InitializingBean, DisposableBean {

    public LifecycleDemo() { System.out.println("1. 构造"); }

    @PostConstruct
    public void postConstruct() { System.out.println("2. @PostConstruct"); }

    @Override
    public void afterPropertiesSet() { System.out.println("3. afterPropertiesSet"); }

    @PreDestroy
    public void preDestroy() { System.out.println("4. @PreDestroy"); }

    @Override
    public void destroy() { System.out.println("5. destroy"); }
}
```

> [!tip] 实际开发只用两个
> `@PostConstruct` 做初始化（加载缓存、校验配置），`@PreDestroy` 做清理（关线程池、注销）。
> `InitializingBean` / `DisposableBean` 是框架内部用的，业务代码少写。

## 2.8 BeanPostProcessor：Bean 的「加工厂」

```java
@Component
public class LogBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("Bean 初始化完成: " + beanName);
        return bean;   // 可以返回代理对象
    }
}
```

- 对所有 Bean 生效，**返回的对象会替换原对象**。
- Spring 的 AOP、`@Async`、`@Transactional` 代理都靠它生成。
- 注意：BeanPostProcessor 本身会被**提前实例化**，不要在里面对其他 Bean 做复杂依赖。

## 2.9 @Configuration 的 full 模式与 lite 模式

```java
@Configuration                     // full：CGLIB 增强，保证 @Bean 方法返回单例
public class FullConfig {
    @Bean
    public A a() { return new A(); }

    @Bean
    public B b() { return new B(a()); }   // 调用 a() 不会新建，拿的是容器里的单例
}

@Configuration(proxyBeanMethods = false)   // lite：不增强，方法调用就是普通 Java 调用
public class LiteConfig {
    @Bean
    public A a() { return new A(); }
}
```

- 需要 `@Bean` 方法互相调用且保证单例 → full 模式（默认）。
- 只是注册 Bean、没有方法间调用 → `proxyBeanMethods = false` 启动更快。

## 2.10 条件装配

```java
@Configuration
public class DataSourceConfig {

    @Bean
    @ConditionalOnProperty(name = "app.datasource.enabled", havingValue = "true")
    public DataSource dataSource() { ... }

    @Bean
    @ConditionalOnMissingBean
    public CacheManager cacheManager() { ... }
}
```

常用条件注解：

| 注解 | 条件 |
|---|---|
| `@ConditionalOnClass` | classpath 有指定类 |
| `@ConditionalOnMissingBean` | 容器中没有指定 Bean |
| `@ConditionalOnProperty` | 配置项匹配 |
| `@ConditionalOnBean` | 容器中有指定 Bean |
| `@ConditionalOnWebApplication` | Web 应用 |
| `@Profile` | 指定 profile 激活 |

这就是 Spring Boot 自动配置「按需生效」的核心机制。

## 2.11 循环依赖

```java
@Service
class A { A(B b) {} }
@Service
class B { B(A a) {} }
```

- **构造器循环依赖**：无法解决，启动直接失败。
- **setter/字段循环依赖**：Spring 用三级缓存可以解决（仅单例）。
- Spring Boot 2.6+ 默认禁止循环依赖（`spring.main.allow-circular-references=false`）。

> [!warning] 能解 ≠ 该解
> 循环依赖说明职责划分有问题。正确做法是抽公共服务、用事件解耦、合并类。

---

# 三、依赖注入详解

## 3.1 三种注入方式

```java
// ✅ 构造器注入（首选）
@Service
public class OrderService {
    private final OrderRepository repository;
    private final PaymentClient paymentClient;

    public OrderService(OrderRepository repository, PaymentClient paymentClient) {
        this.repository = repository;
        this.paymentClient = paymentClient;
    }
}

// ⚠️ setter 注入（可选依赖）
@Service
public class ReportService {
    private Exporter exporter;
    @Autowired
    public void setExporter(Exporter exporter) { this.exporter = exporter; }
}

// ❌ 字段注入（不推荐）
@Service
public class BadService {
    @Autowired private OrderRepository repository;
}
```

为什么推荐构造器：

1. 依赖不可变（`final`）。
2. 对象创建即完整，不会出现「半初始化」。
3. 单测直接 `new`，不需要反射注入。
4. 依赖过多一眼可见，倒逼你重构。

## 3.2 @Autowired 的规则

- 默认**按类型**注入。
- 同类型多个 → 按字段名/参数名匹配 Bean 名。
- 还匹配不上 → `@Primary`，再不行就报错。
- 单构造器可省略 `@Autowired`（Spring 4.3+）。

```java
@Service
public class PayService {
    private final PayClient client;

    // 有多个 PayClient 时，用 @Qualifier 指定
    public PayService(@Qualifier("alipayClient") PayClient client) {
        this.client = client;
    }
}
```

## 3.3 可选依赖与延迟注入

```java
@Service
public class NotifyService {

    // 没有该 Bean 时注入 null，不报错
    @Autowired(required = false)
    private SmsClient smsClient;

    // 推荐：Optional 明确表达「可能没有」
    @Autowired
    private Optional<MailClient> mailClient;

    // 延迟到第一次使用时才获取
    @Autowired
    private ObjectProvider<PushClient> pushClientProvider;

    public void notifyUser(String msg) {
        mailClient.ifPresent(c -> c.send(msg));
        PushClient push = pushClientProvider.getIfAvailable();
        if (push != null) push.send(msg);
    }
}
```

## 3.4 泛型注入

```java
public interface Handler<T> { void handle(T t); }

@Component
class OrderHandler implements Handler<Order> { ... }

@Component
class UserHandler implements Handler<User> { ... }

@Service
class Dispatcher {
    // Spring 能按泛型精确注入 OrderHandler
    public Dispatcher(Handler<Order> orderHandler) { ... }
}
```

## 3.5 @Value 与 @ConfigurationProperties

```java
// 单个值
@Value("${app.name}")
private String name;

@Value("${app.timeout:30}")     // 默认 30
private int timeout;

// 批量绑定（推荐）
@ConfigurationProperties(prefix = "app")
public record AppProperties(String name, int timeout, List<String> admins) { }
```

`@Value` 支持 SpEL：`@Value("#{systemProperties['user.dir']}")`。

> [!tip] 复杂配置一律用 @ConfigurationProperties
> 类型安全、可校验、IDE 有提示、支持嵌套对象和列表。

## 3.6 FactoryBean

当创建 Bean 的逻辑很复杂（比如需要构建代理、连接池），用 `FactoryBean`：

```java
@Component
public class ClientFactoryBean implements FactoryBean<ApiClient> {
    @Override
    public ApiClient getObject() {
        return ApiClient.builder().baseUrl("https://api.example.com").build();
    }

    @Override
    public Class<?> getObjectType() { return ApiClient.class; }
}
```

获取的是 `getObject()` 的返回值，不是 FactoryBean 本身（要拿本身用 `&clientFactoryBean`）。

## 3.7 注入集合

```java
@Service
public class PluginRegistry {
    private final Map<String, Plugin> plugins;

    // Spring 会把所有 Plugin 实现按 Bean 名注入 Map
    public PluginRegistry(Map<String, Plugin> plugins) {
        this.plugins = plugins;
    }
}
```

这是「策略模式 + Spring」的常用写法：新增实现类自动注册，不用改工厂。

---

# 四、AOP 面向切面编程

## 4.1 解决什么问题

日志、权限、事务、缓存、耗时统计这些「横切关注点」，如果在每个业务方法里都写一遍，代码会爆炸。

AOP 把这些逻辑抽成**切面**，在方法执行前后自动织入。

```java
@Service
public class OrderService {

    @Transactional          // 事务：AOP 代理
    @Cacheable("order")     // 缓存：AOP 代理
    @OperationLog("下单")    // 自定义日志：AOP 代理
    public Order create(Order order) { ... }
}
```

## 4.2 核心概念

| 概念 | 说明 |
|---|---|
| Aspect（切面） | 横切逻辑的模块，如日志切面 |
| Join Point（连接点） | 可以被拦截的点（Spring 只支持方法） |
| Pointcut（切点） | 匹配哪些方法 |
| Advice（通知） | 在什么时候做什么（前置/后置/环绕…） |
| Weaving（织入） | 把切面应用到目标对象的过程 |
| Target（目标对象） | 被代理的原始对象 |
| Proxy（代理） | 织入后生成的对象 |

## 4.3 五种通知

```java
@Aspect
@Component
public class LogAspect {

    // 切点：com.example.service 包及子包下所有方法
    @Pointcut("execution(* com.example.service..*.*(..))")
    public void serviceMethods() { }

    @Before("serviceMethods()")
    public void before(JoinPoint jp) {
        System.out.println("调用前: " + jp.getSignature());
    }

    @AfterReturning(pointcut = "serviceMethods()", returning = "result")
    public void afterReturning(JoinPoint jp, Object result) {
        System.out.println("返回: " + result);
    }

    @AfterThrowing(pointcut = "serviceMethods()", throwing = "ex")
    public void afterThrowing(JoinPoint jp, Exception ex) {
        System.out.println("异常: " + ex.getMessage());
    }

    @After("serviceMethods()")
    public void after(JoinPoint jp) {
        System.out.println("最终执行");
    }

    @Around("serviceMethods()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            System.out.println("耗时: " + (System.currentTimeMillis() - start) + "ms");
        }
    }
}
```

> [!warning] @Around 必须调用 proceed()
> 不调用就等于把原方法「吞了」；调用多次会执行多次。异常要记得抛出，否则事务不会回滚。

## 4.4 切点表达式

| 表达式 | 含义 |
|---|---|
| `execution(* com.example.service.*.*(..))` | service 包下所有类的所有方法 |
| `execution(* com.example..*.*(..))` | service 及子包 |
| `execution(public * *(..))` | 所有 public 方法 |
| `execution(* save*(..))` | 以 save 开头的方法 |
| `@annotation(com.example.Log)` | 带指定注解的方法 |
| `@within(org.springframework.transaction.annotation.Transactional)` | 类上有注解 |
| `within(com.example.service..*)` | 包内所有类 |
| `bean(orderService)` | 指定 Bean |
| `args(java.lang.String)` | 参数类型匹配 |

组合：`&&`、`||`、`!`。

## 4.5 代理机制

| | JDK 动态代理 | CGLIB |
|---|---|---|
| 前提 | 目标类实现接口 | 目标类没有接口 |
| 生成 | 实现同一接口的代理类 | 生成子类 |
| 限制 | 只能代理接口方法 | 不能代理 final 类/方法 |
| Spring Boot 默认 | 有接口用 JDK | 无接口用 CGLIB |

Spring Boot 2.x 起默认 `spring.aop.proxy-target-class=true`（统一用 CGLIB），避免「注入接口才生效」的坑。

## 4.6 自调用失效（高频坑）

```java
@Service
public class OrderService {

    public void create() {
        this.doCreate();      // ❌ 同类调用，不走代理，事务/缓存/日志全部失效
    }

    @Transactional
    public void doCreate() { ... }
}
```

原因：代理对象调用才经过切面，`this` 是原始对象。

解决：

1. 把方法拆到另一个 Bean（推荐）。
2. 注入自身代理：`@Lazy @Autowired OrderService self; self.doCreate();`（不优雅）。
3. 用 `AopContext.currentProxy()`（需 `@EnableAspectJAutoProxy(exposeProxy = true)`）。
4. 用 `TransactionTemplate` 显式控制事务。

## 4.7 切面顺序

```java
@Aspect
@Component
@Order(1)     // 数字越小，优先级越高
public class SecurityAspect { }
```

多个切面时，顺序影响结果（比如事务切面要在日志切面内层）。一般不用手动调，除非有明确依赖。

## 4.8 AOP 的典型用途

- 声明式事务（`@Transactional`）
- 缓存（`@Cacheable`）
- 异步（`@Async`）
- 权限校验（`@PreAuthorize`）
- 操作日志、审计
- 接口耗时/指标（Micrometer）
- 重试（`@Retryable`）
- 分布式锁

> [!tip] 自定义注解 + AOP 是绝配
> 定义一个 `@RateLimit`、`@Idempotent`、`@OperationLog`，切面统一处理，业务代码只加一行注解。

---

# 五、事务管理

## 5.1 事务的 ACID

| 特性 | 含义 |
|---|---|
| Atomicity 原子性 | 要么全成功，要么全失败 |
| Consistency 一致性 | 数据满足约束 |
| Isolation 隔离性 | 并发事务互不干扰 |
| Durability 持久性 | 提交后永久保存 |

## 5.2 Spring 事务抽象

```
PlatformTransactionManager
├── DataSourceTransactionManager     JDBC/MyBatis
├── JpaTransactionManager            JPA
├── RedisTransactionManager          Redis（有限）
└── JtaTransactionManager            分布式（JTA）
```

Boot 会根据依赖自动配置对应的事务管理器。

## 5.3 声明式事务

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);
        stockService.decrease(order.getProductId(), order.getQuantity());
        // 抛 RuntimeException → 回滚
    }
}
```

生效条件（缺一不可）：

1. 方法是 **public**。
2. 通过 **代理对象** 调用（不能自调用）。
3. 异常是 **RuntimeException / Error**（受检异常默认不回滚）。
4. 类被 Spring 管理（不是自己 new 的）。

## 5.4 回滚规则

```java
@Transactional(rollbackFor = Exception.class)   // 受检异常也回滚
public void importData() throws IOException { ... }
```

| 异常 | 默认行为 |
|---|---|
| `RuntimeException` | 回滚 |
| `Error` | 回滚 |
| 受检 `Exception` | **不回滚**（需 `rollbackFor`） |

> [!warning] 吞异常 = 不回滚
> ```java
> try { ... } catch (Exception e) { log.error("失败", e); }  // 事务认为没出错，照常提交
> ```
> 要么继续抛，要么 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`。

## 5.5 传播行为（重点）

| 传播行为 | 说明 | 场景 |
|---|---|---|
| `REQUIRED`（默认） | 有事务加入，没有新建 | 绝大多数 |
| `REQUIRES_NEW` | 总是新建，挂起当前事务 | 记录日志、发通知（不受主事务回滚影响） |
| `NESTED` | 嵌套事务（保存点） | 部分失败可回滚子事务 |
| `SUPPORTS` | 有则加入，无则非事务 | 查询 |
| `NOT_SUPPORTED` | 非事务执行，挂起当前 | 慢查询/远程调用 |
| `MANDATORY` | 必须在事务中，否则报错 | 强制约束 |
| `NEVER` | 不能在事务中，否则报错 | 强制约束 |

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void writeAuditLog(AuditLog log) {
    auditRepository.save(log);   // 主事务回滚，这条日志仍然保留
}
```

> [!warning] REQUIRES_NEW 会占两个连接
> 高并发下容易把连接池打满；能不用就不用。

## 5.6 隔离级别

| 级别 | 脏读 | 不可重复读 | 幻读 |
|---|---|---|---|
| `READ_UNCOMMITTED` | 可能 | 可能 | 可能 |
| `READ_COMMITTED`（Oracle 默认） | 否 | 可能 | 可能 |
| `REPEATABLE_READ`（MySQL 默认） | 否 | 否 | 可能（InnoDB 间隙锁基本避免） |
| `SERIALIZABLE` | 否 | 否 | 否 |

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
```

> [!tip] 默认够用
> 不要盲目提高隔离级别，性能代价大。真有并发问题，优先用乐观锁/悲观锁/唯一索引解决。

## 5.7 只读事务

```java
@Transactional(readOnly = true)
public List<Order> list() { ... }
```

- 告诉数据库/ORM 这是只读操作，可优化（JPA 不脏检查、Hibernate 不刷缓存）。
- 查询方法建议加，但别加在写方法上。

## 5.8 编程式事务

```java
@Service
public class OrderService {

    private final TransactionTemplate tx;

    public OrderService(PlatformTransactionManager txManager) {
        this.tx = new TransactionTemplate(txManager);
    }

    public void placeOrder(Order order) {
        tx.execute(status -> {
            orderRepository.save(order);
            if (order.getAmount() < 0) {
                status.setRollbackOnly();
            }
            return null;
        });
    }
}
```

适合：事务范围需要动态控制、自调用场景。

## 5.9 事务与异步/远程调用

- **不要在事务里做远程调用**：连接和锁被长时间占用。
- **不要用 `@Async` 方法参与外层事务**：异步线程没有事务上下文。
- 事件用 `@TransactionalEventListener(phase = AFTER_COMMIT)` 在提交后处理。

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onOrderCreated(OrderCreatedEvent event) {
    // 事务已提交，发短信/加积分
}
```

## 5.10 多数据源事务

- 默认 `DataSourceTransactionManager` 只管一个数据源。
- 跨库一致性需要分布式事务（Seata、Saga、TCC）或业务补偿。
- 不要以为加了 `@Transactional` 就能跨库。

---

# 六、事件、资源与国际化

## 6.1 应用事件

Spring 的事件机制是进程内发布/订阅，用于解耦。

```java
// 1. 定义事件（推荐 record）
public record OrderCreatedEvent(long orderId, long userId) { }

// 2. 发布
@Service
public class OrderService {
    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void create(Order order) {
        // ... 保存订单
        publisher.publishEvent(new OrderCreatedEvent(order.getId(), order.getUserId()));
    }
}

// 3. 监听
@Component
public class OrderListener {

    @EventListener
    public void onCreated(OrderCreatedEvent event) {
        System.out.println("订单创建: " + event.orderId());
    }

    @Async
    @EventListener
    public void asyncHandle(OrderCreatedEvent event) { ... }
}
```

> [!warning] 默认是同步的
> `publishEvent` 会同步执行所有监听器，监听器抛异常会影响发布方。
> 需要异步就加 `@Async`（并开启 `@EnableAsync`），但要接受「可能丢事件」。

## 6.2 事务事件

| 阶段 | 说明 |
|---|---|
| `BEFORE_COMMIT` | 提交前 |
| `AFTER_COMMIT`（常用） | 提交后，适合发消息、发通知 |
| `AFTER_ROLLBACK` | 回滚后 |
| `AFTER_COMPLETION` | 完成后（无论成败） |

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void afterCommit(OrderCreatedEvent event) { ... }
```

## 6.3 资源访问

```java
// classpath
Resource r1 = new ClassPathResource("config/app.yml");

// 文件系统
Resource r2 = new FileSystemResource("/data/app.yml");

// URL
Resource r3 = new UrlResource("https://example.com/a.txt");

// 注入
@Value("classpath:config/app.yml")
private Resource config;
```

```java
// 读取
try (InputStream in = r1.getInputStream()) {
    String content = new String(in.readAllBytes(), StandardCharsets.UTF_8);
}
```

## 6.4 国际化（i18n）

```yaml
# messages.properties
user.notfound=用户不存在
# messages_zh_CN.properties
user.notfound=用户不存在
# messages_en_US.properties
user.notfound=User not found
```

```java
@Configuration
public class I18nConfig {
    @Bean
    public MessageSource messageSource() {
        ResourceBundleMessageSource source = new ResourceBundleMessageSource();
        source.setBasename("messages");
        source.setDefaultEncoding("UTF-8");
        return source;
    }
}
```

```java
String msg = messageSource.getMessage("user.notfound", null, LocaleContextHolder.getLocale());
```

> [!tip] 前后端分离项目
> 国际化通常由前端做；后端只在返回错误码/消息时用。别把大段文案写死在 Java 里。

---

# 七、SpEL 与数据校验

## 7.1 SpEL 是什么

Spring Expression Language，在运行时解析表达式，常用于 `@Value`、`@Cacheable`、`@PreAuthorize`、`@Conditional`。

```java
@Value("#{2 + 3}")                 int sum;        // 5
@Value("#{'abc'.toUpperCase()}")   String upper;   // ABC
@Value("#{systemProperties['user.dir']}") String dir;
@Value("#{userService.findName(1)}") String name;  // 调用 Bean 方法
```

```java
ExpressionParser parser = new SpelExpressionParser();
Expression exp = parser.parseExpression("1 + 2 * 3");
System.out.println(exp.getValue());   // 7
```

> [!warning] `${}` 与 `#{}` 别混
> `${...}` 是**配置占位符**（读 application.yml）。
> `#{...}` 是 **SpEL 表达式**（运行时计算）。
> 可以嵌套：`@Value("#{'${app.name}' + '-suffix'}")`。

## 7.2 Bean Validation

```java
public record RegisterRequest(
        @NotBlank @Size(min = 2, max = 20) String username,
        @NotBlank @Size(min = 8, max = 32) String password,
        @Email String email,
        @Min(1) @Max(120) int age) { }
```

```java
@PostMapping("/register")
public void register(@Valid @RequestBody RegisterRequest req) { ... }
```

常用注解见 [[SpringBoot 学习笔记#九、参数接收与校验]]。

## 7.3 分组校验

同一个 DTO 在不同场景校验规则不同：

```java
public interface Create {}
public interface Update {}

public record UserRequest(
        @Null(groups = Create.class) Long id,
        @NotNull(groups = Update.class) Long id,
        @NotBlank(groups = {Create.class, Update.class}) String name) { }
```

```java
@PostMapping
public void create(@Validated(Create.class) @RequestBody UserRequest req) { }

@PutMapping
public void update(@Validated(Update.class) @RequestBody UserRequest req) { }
```

## 7.4 自定义校验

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

## 7.5 方法级校验

```java
@Service
@Validated
public class UserService {

    public User get(@Min(1) long id) { ... }   // 参数不合法抛 ConstraintViolationException
}
```

需要 `spring-boot-starter-validation`。

---

# 八、Spring MVC 内部原理

## 8.1 一个请求的完整旅程

```
浏览器
  ↓
Filter 链（编码、CORS、安全…）
  ↓
DispatcherServlet
  ↓
HandlerMapping      找到哪个 Controller 方法
  ↓
HandlerAdapter      调用方法（参数解析、返回值处理）
  ↓
HandlerInterceptor  前置/后置拦截
  ↓
Controller 方法
  ↓
HttpMessageConverter  对象 ↔ JSON
  ↓
Filter 链返回
  ↓
浏览器
```

## 8.2 DispatcherServlet 的九大组件

| 组件 | 作用 |
|---|---|
| `MultipartResolver` | 文件上传解析 |
| `LocaleResolver` | 国际化区域 |
| `ThemeResolver` | 主题（几乎不用） |
| `HandlerMapping` | 请求 → Handler |
| `HandlerAdapter` | 执行 Handler |
| `HandlerExceptionResolver` | 异常处理 |
| `RequestToViewNameTranslator` | 无视图名时推断 |
| `ViewResolver` | 视图解析（REST 不用） |
| `FlashMapManager` | 重定向传参 |

REST 项目里最常打交道的是 `HandlerMapping`、`HandlerAdapter`、`HttpMessageConverter`。

## 8.3 参数解析器

`HandlerMethodArgumentResolver` 负责把 HTTP 请求变成方法参数：

| 参数注解 | 解析器 |
|---|---|
| `@PathVariable` | `PathVariableMethodArgumentResolver` |
| `@RequestParam` | `RequestParamMethodArgumentResolver` |
| `@RequestBody` | `RequestResponseBodyMethodProcessor` |
| `@RequestHeader` | `RequestHeaderMethodArgumentResolver` |
| `@ModelAttribute` | `ModelAttributeMethodProcessor` |
| `@RequestPart` | `RequestPartMethodArgumentResolver` |
| 无注解对象 | `ServletModelAttributeMethodProcessor` |

## 8.4 返回值处理器

| 返回值 | 处理 |
|---|---|
| `@ResponseBody` / `@RestController` | `RequestResponseBodyMethodProcessor` → JSON |
| `ResponseEntity` | 设置状态码/头 → JSON |
| `String`（无 `@ResponseBody`） | 当作视图名 |
| `void` | 由方法自己写响应 |
| `Callable` / `DeferredResult` | 异步处理 |
| `SseEmitter` | 服务器推送 |

## 8.5 HttpMessageConverter

负责 Java 对象与请求/响应体之间的转换：

```java
@PostMapping("/users")
public User create(@RequestBody User user) { ... }
```

- `@RequestBody`：JSON → 对象（`MappingJackson2HttpMessageConverter`）。
- `@ResponseBody`：对象 → JSON。

常见转换器：

| 转换器 | 支持 |
|---|---|
| `MappingJackson2HttpMessageConverter` | JSON |
| `StringHttpMessageConverter` | 文本 |
| `FormHttpMessageConverter` | 表单 |
| `ByteArrayHttpMessageConverter` | 字节 |
| `ResourceHttpMessageConverter` | 文件下载 |

> [!tip] 自定义 JSON 序列化
> 用 `@JsonFormat`、`@JsonProperty`、`@JsonIgnore`，或全局配置 `spring.jackson.*`。
> 需要完全自定义时实现 `Jackson2ObjectMapperBuilderCustomizer`。

## 8.6 过滤器 vs 拦截器 vs AOP

| | Filter | Interceptor | AOP |
|---|---|---|---|
| 规范 | Servlet | Spring MVC | Spring AOP |
| 范围 | 所有请求（含静态资源） | Controller 方法 | 任意 Bean 方法 |
| 能拿方法参数 | 否 | 是 | 是 |
| 能改响应体 | 是 | 否（只能改响应头/状态） | 是 |
| 典型 | 编码、CORS、安全、MDC | 登录校验、耗时统计 | 事务、缓存、日志 |

```java
public class AuthFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse resp,
                                    FilterChain chain) throws ServletException, IOException {
        String token = req.getHeader("Authorization");
        if (token == null) {
            resp.setStatus(401);
            return;
        }
        chain.doFilter(req, resp);
    }
}
```

## 8.7 全局异常处理

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail notFound(NotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail validation(MethodArgumentNotValidException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "参数校验失败");
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(e -> errors.putIfAbsent(e.getField(), e.getDefaultMessage()));
        pd.setProperty("errors", errors);
        return pd;
    }
}
```

`@ControllerAdvice` 还能做：

- `@ModelAttribute`：给所有 Controller 添加公共模型数据。
- `@InitBinder`：注册参数转换器（如日期格式）。
- `ResponseBodyAdvice`：统一包装响应体。

## 8.8 异步 MVC

```java
@GetMapping("/slow")
public Callable<String> slow() {
    return () -> {
        Thread.sleep(2000);
        return "done";
    };
}
```

- 请求线程立即释放，业务线程执行完后写响应。
- 适合耗时 IO，但注意线程池配置。
- `DeferredResult` 适合「等外部事件」的场景。
- `SseEmitter` 做服务器推送（如进度、消息）。

## 8.9 CORS

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("https://app.example.com")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

> [!warning] allowedOrigins("*") + allowCredentials(true) 非法
> 浏览器会拒绝。带 Cookie 时必须写明确域名。

## 8.10 内容协商与 API 版本

```java
// 根据 Accept 返回 JSON 或 XML（需要 XML 转换器）
@GetMapping(value = "/users/{id}", produces = MediaType.APPLICATION_JSON_VALUE)
```

Spring Framework 7 支持 API 版本化：

```java
@GetMapping(value = "/users/{id}", version = "1.0")
```

> [!tip] 版本化别过度设计
> URL 版本（`/api/v1/users`）最直观，够用。Header 版本适合大厂网关统一管理。

## 8.11 文件上传/下载

```java
@PostMapping("/upload")
public String upload(@RequestParam("file") MultipartFile file) throws IOException {
    Path target = Path.of("/data/uploads", file.getOriginalFilename());
    file.transferTo(target);
    return "ok";
}

@GetMapping("/download/{name}")
public ResponseEntity<Resource> download(@PathVariable String name) {
    Resource file = new FileSystemResource("/data/uploads/" + name);
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + name + "\"")
            .body(file);
}
```

限制大小：

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 10MB
      max-request-size: 20MB
```

---

# 九、测试

## 9.1 测试金字塔

```
        E2E（少量，最慢）
      /                \
   集成测试（适中）
  /                    \
单元测试（大量，最快）
```

- **单元测试**：不启动 Spring，纯 JUnit + Mockito，测 Service 逻辑。
- **切片测试**：只启动一层（Web/JPA），用 `@WebMvcTest`、`@DataJpaTest`。
- **集成测试**：`@SpringBootTest` 启动完整上下文。
- **E2E**：真实环境跑关键链路（少而精）。

## 9.2 单元测试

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

## 9.3 切片测试

```java
@WebMvcTest(UserController.class)
@AutoConfigureMockMvc(addFilters = false)
class UserControllerTest {

    @Autowired MockMvc mockMvc;

    @MockitoBean
    UserService userService;

    @Test
    void get_user() throws Exception {
        given(userService.get(1L)).willReturn(new UserResponse(1L, "张三", 18, "a@b.com"));

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("张三"));
    }
}
```

> [!warning] Boot 4 的测试注解包名
> `@WebMvcTest` / `@AutoConfigureMockMvc` 在 `org.springframework.boot.webmvc.test.autoconfigure`。
> `@DataJpaTest` 在 `org.springframework.boot.data.jpa.test.autoconfigure`。
> 详见 [[SpringBoot 学习笔记#十四、测试]]。

## 9.4 完整上下文测试

```java
@SpringBootTest
@Transactional          // 每个测试回滚
class UserServiceIntegrationTest {

    @Autowired UserService userService;

    @Test
    void create_and_find() {
        User user = userService.create("张三");
        assertThat(userService.get(user.getId()).getName()).isEqualTo("张三");
    }
}
```

> [!warning] @SpringBootTest 很慢
> 每个不同的配置组合都会新建一个上下文并缓存。测试类上不要加会改变上下文的注解（如 `@MockBean` 过多），否则缓存失效、越跑越慢。

## 9.5 Testcontainers

用真实 MySQL/Redis 容器，CI 里最可靠：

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

## 9.6 测试原则

1. **一个测试只验证一件事**。
2. **测试名写清楚场景**：`create_user_with_duplicate_email_should_fail`。
3. **不要依赖执行顺序**。
4. **不要连生产库**。
5. **测试数据自己造**，不要依赖数据库里的历史数据。
6. **慢测试单独标记**，CI 分阶段跑。

---

# 十、常见坑与最佳实践

## 10.1 容器与 Bean

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 启动类不在根包 | 找不到 Bean | 放根包，或 `@ComponentScan` |
| 2 | 同类自调用 | 事务/缓存/AOP 失效 | 拆类、注入代理、TransactionTemplate |
| 3 | 循环依赖 | 启动失败 | 重构职责，别开允许循环 |
| 4 | 单例存请求数据 | 数据串号 | 用参数/ThreadLocal（清理） |
| 5 | `@Bean` 方法互相调用 | 多实例 | full 模式或改为参数注入 |
| 6 | 原型 Bean 注入单例 | 永远是同一个 | `ObjectProvider` |
| 7 | 字段注入 | 难测试、隐藏依赖 | 构造器注入 |
| 8 | `@Value` 拼错 key | 启动失败 | `@ConfigurationProperties` + 校验 |

## 10.2 事务

| # | 坑 | 正解 |
|---|---|---|
| 1 | private 方法加 `@Transactional` | 改 public |
| 2 | 自调用 | 拆类/代理 |
| 3 | 受检异常不回滚 | `rollbackFor = Exception.class` |
| 4 | 吞异常 | 继续抛或 `setRollbackOnly` |
| 5 | 事务里做远程调用 | 移到事务外/提交后 |
| 6 | `REQUIRES_NEW` 滥用 | 连接池打满 |
| 7 | 只读事务里写 | 数据库可能拒绝/不生效 |
| 8 | 以为能跨库 | 分布式事务/补偿 |

## 10.3 AOP

| # | 坑 | 正解 |
|---|---|---|
| 1 | 自调用 | 走代理 |
| 2 | final 类/方法 | 无法 CGLIB 代理 |
| 3 | `@Around` 不 `proceed()` | 原方法不执行 |
| 4 | `@Around` 吞异常 | 事务不回滚 |
| 5 | 切点太宽 | 误伤框架方法，收窄包名/注解 |
| 6 | 多个切面顺序乱 | `@Order` 明确优先级 |

## 10.4 MVC

| # | 坑 | 正解 |
|---|---|---|
| 1 | `@RestController` 返回 String 以为跳页面 | 它返回的是响应体 |
| 2 | 参数没加 `@RequestBody` | JSON 绑定失败 |
| 3 | 日期格式不匹配 | `@DateTimeFormat` / 全局配置 |
| 4 | 全局异常把 404 吞了 | 单独处理 `NoResourceFoundException` |
| 5 | CORS 配了还报错 | 检查 `allowCredentials` + 具体域名 |
| 6 | Filter 里读 body 后 Controller 读不到 | 包装 `ContentCachingRequestWrapper` |
| 7 | 拦截器里改响应体 | 拦截器做不到，用 `ResponseBodyAdvice`/Filter |

## 10.5 最佳实践

1. **Controller 薄、Service 厚**：业务逻辑不要写在 Controller。
2. **DTO 与 Entity 分离**：不要直接把数据库实体返回前端。
3. **异常统一处理**：业务异常 + 全局 Handler。
4. **事务边界在 Service**：一个事务覆盖一组相关写操作。
5. **日志带上下文**：traceId、用户 id、订单号。
6. **配置外置**：密码、密钥走环境变量/配置中心。
7. **接口幂等**：支付、下单等写操作要考虑重复提交。
8. **别过度设计**：没有第二个实现就不要接口 + 实现类硬拆。

---

# 十一、学习路线

## 11.1 下一步学什么

| 方向 | 笔记 | 什么时候学 |
|---|---|---|
| 认证授权 | [[Spring Security 学习笔记]] | 需要登录、权限、JWT 时 |
| ORM | [[Spring Data JPA 学习笔记]] | 想少写 SQL、用领域模型时 |
| 缓存/分布式 | [[Redis 学习笔记]] | 需要缓存、锁、限流时 |
| 微服务 | [[Spring Cloud 学习笔记]] | 单体拆分、服务治理时 |
| Web 基础 | [[Web 开发基础 学习笔记]] | HTTP、鉴权、Nginx、Docker |
| 持久层 | [[MyBatis 学习笔记]] | 复杂 SQL、国内业务系统 |
| 工程化 | [[SpringBoot 学习笔记]] | 打包、部署、监控 |

## 11.2 推荐顺序

1. **Spring Framework（本篇）**：IoC、AOP、事务、MVC。
2. **Spring Security**：认证授权是 Web 后端的必修课。
3. **Spring Data JPA 或 MyBatis**：选一个深入。
4. **Redis**：缓存、分布式锁、限流。
5. **Web 开发基础**：HTTP、Nginx、Docker、部署。
6. **Spring Cloud**：有微服务需求再学。

## 11.3 练手项目

1. **博客后端**：用户、文章、评论、分页、权限（Spring Security + JPA/MyBatis）。
2. **秒杀系统**：Redis 缓存、库存扣减、分布式锁、限流。
3. **文件服务**：上传下载、对象存储、防盗链。
4. **简易网关**：Spring Cloud Gateway 路由 + 限流 + 鉴权。

> [!success] 最后
> Spring 的「魔法」只有三处：**Bean 的生命周期、AOP 代理、MVC 的请求链路**。
> 把这三处搞明白，再看任何 Spring 生态的框架，都是同一套套路。
