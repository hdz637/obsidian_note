> [!info] 基于 **Spring Cloud 2026.0.0 + Spring Boot 4.2 + Java 21**
> Spring Cloud 2026.0.0 对应 Spring Boot 4.2.0（官方 release train 就是这么配的）。
> 前置：[[SpringBoot 学习笔记]]、[[Spring Framework 学习笔记]]、[[Spring Security 学习笔记]]。
> **警告：不要为了学微服务而微服务。** 单体写不好，拆成微服务只会让问题更难查。

**目录**

- [[#一、微服务与何时该用]]
- [[#二、组件地图]]
- [[#三、版本与依赖管理]]
- [[#四、注册中心]]
- [[#五、配置中心]]
- [[#六、API 网关]]
- [[#七、服务调用与负载均衡]]
- [[#八、熔断、重试与限流]]
- [[#九、链路追踪]]
- [[#十、分布式事务]]
- [[#十一、部署与治理]]
- [[#十二、常见坑清单]]
- [[#十三、学习路线]]

---

# 一、微服务与何时该用

## 1.1 单体 vs 微服务

| | 单体（Monolith） | 微服务 |
|---|---|---|
| 部署 | 一个包 | 多个独立服务 |
| 开发 | 简单直接 | 需要治理 |
| 扩展 | 整体扩容 | 按服务扩容 |
| 事务 | 本地事务 | 分布式事务 |
| 排查 | 一个日志 | 链路追踪 |
| 团队 | 小团队 | 多团队、独立发布 |
| 适合 | 创业初期、业务未定型 | 业务复杂、团队大、独立伸缩 |

## 1.2 先模块化单体

推荐路径：

```
单体（按模块分包）
  → 模块化单体（Spring Modulith，模块间事件解耦）
    → 按需拆出 1～2 个服务（如认证、文件、搜索）
      → 再考虑全面微服务
```

> [!warning] 微服务的代价
> 网络不可靠、分布式事务、链路追踪、配置管理、服务治理、运维复杂度——每一项都是真金白银。
> 没有「独立部署、独立扩容、团队边界」的真实需求，就别拆。

## 1.3 微服务要解决的 8 个问题

| 问题 | 组件 |
|---|---|
| 服务在哪 | 注册中心 |
| 配置怎么管 | 配置中心 |
| 外部怎么访问 | API 网关 |
| 服务间怎么调 | HTTP 客户端 + 负载均衡 |
| 挂了怎么办 | 熔断、重试、降级 |
| 慢了怎么查 | 链路追踪、指标 |
| 数据一致性 | 分布式事务 / 最终一致 |
| 权限怎么统一 | 网关鉴权 + OAuth2 |

---

# 二、组件地图

## 2.1 Spring Cloud 官方组件

| 能力 | 组件 |
|---|---|
| 服务发现 | Eureka、Consul、Zookeeper |
| 配置中心 | Spring Cloud Config、Consul、Zookeeper |
| 网关 | Spring Cloud Gateway（WebFlux / MVC） |
| 负载均衡 | Spring Cloud LoadBalancer |
| 声明式调用 | OpenFeign、HTTP Service Clients |
| 熔断限流 | Resilience4j、Sentinel |
| 链路追踪 | Micrometer Tracing + Zipkin/OTel |
| 消息 | Spring Cloud Stream、Spring Cloud Bus |
| 安全 | Spring Security + OAuth2 |
| 分布式事务 | Seata（阿里）、Saga |

## 2.2 两套常见组合

**官方组合**：

```
Eureka + Spring Cloud Config + Gateway + OpenFeign + Resilience4j + Micrometer Tracing
```

**国内组合（阿里系）**：

```
Nacos（注册 + 配置）+ Gateway + OpenFeign + Sentinel + Seata
```

> [!tip] 怎么选
> 新项目、云原生：优先官方组件 + Kubernetes。
> 国内团队、已有阿里中间件：Nacos + Sentinel + Seata 更顺手。
> 不要两套混着用（比如 Eureka + Nacos 同时注册），会重复和混乱。

---

# 三、版本与依赖管理

## 3.1 版本对齐

| Spring Cloud | Spring Boot |
|---|---|
| 2026.0.x | 4.2.x |
| 2025.1.x | 4.0.x |
| 2025.0.x | 3.5.x |
| 2024.0.x | 3.4.x |

> [!warning] 版本错配 = 各种诡异错误
> `NoSuchMethodError`、自动配置不生效、启动失败，先查版本对应表。
> 以 <https://spring.io/projects/spring-cloud> 的 release train 为准。

## 3.2 BOM

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
</parent>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2026.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

之后加 Spring Cloud starter **不要写版本**。

## 3.3 多模块结构

```
cloud-demo/
├── pom.xml                  # 父 POM：统一版本
├── common/                  # 公共 DTO、异常、工具
├── gateway/                 # 网关
├── user-service/            # 用户服务
├── order-service/           # 订单服务
└── docker-compose.yml       # 本地依赖（MySQL/Redis/Nacos）
```

> [!tip] 父 POM 只放版本和公共依赖
> 不要把业务代码放父模块；`common` 也不要变成「什么都往里塞」的垃圾桶。

---

# 四、注册中心

## 4.1 解决什么问题

服务实例的 IP 和端口是动态的（扩容、重启、容器漂移），调用方不能写死地址。

注册中心负责：

1. 服务启动时**注册**自己。
2. 定期**心跳**保活。
3. 调用方**拉取**服务列表。
4. 实例下线/宕机后**剔除**。

## 4.2 Eureka（官方，了解）

### 服务端

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication { }
```

```yaml
server:
  port: 8761
eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

### 客户端

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: user-service
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

> [!warning] Eureka 已进入维护模式
> 新项目更推荐 Nacos、Consul 或 Kubernetes Service。Eureka 适合学习和老项目。

## 4.3 Nacos（国内常用）

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: user-service
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
```

> [!warning] Spring Cloud Alibaba 版本
> 截至 2026-11，Spring Cloud Alibaba 最新为 `2025.1.0.0`，主要对齐 Spring Cloud 2025.1 / Boot 4.0。
> 用 Boot 4.2 + Cloud 2026.0 时，先查 Spring Cloud Alibaba 官方 release notes 的兼容矩阵，
> 或者先用 Eureka/Consul 把流程跑通，别在版本上卡三天。

## 4.4 注册中心选型

| | Eureka | Nacos | Consul | K8s Service |
|---|---|---|---|---|
| 注册发现 | ✅ | ✅ | ✅ | ✅ |
| 配置中心 | ❌ | ✅ | ✅（KV） | ConfigMap |
| 健康检查 | 心跳 | 心跳/主动 | 多种 | 探针 |
| 控制台 | 简单 | 好用 | 好用 | 无 |
| 国内生态 | 老 | **强** | 中 | 云原生 |
| 维护状态 | 维护模式 | 活跃 | 活跃 | 官方 |

> [!tip] 上 K8s 后还需要注册中心吗
> K8s 自带 Service/DNS 发现，很多团队不再单独部署注册中心；但跨集群、混合云场景仍可能需要。

---

# 五、配置中心

## 5.1 为什么需要

- 配置变了不想重新打包。
- 多环境（dev/test/prod）配置隔离。
- 敏感配置（数据库密码、密钥）集中管理。
- 动态刷新（改完立即生效）。

## 5.2 Nacos Config

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
```

Boot 2.4+ 用 `spring.config.import`：

```yaml
spring:
  application:
    name: order-service
  config:
    import:
      - optional:nacos:order-service.yml
      - optional:nacos:common.yml
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
```

动态刷新：

```java
@RestController
@RefreshScope          // 配置变更后重新创建 Bean
public class ConfigController {

    @Value("${app.feature.enabled:false}")
    private boolean featureEnabled;

    @GetMapping("/feature")
    public boolean feature() { return featureEnabled; }
}
```

> [!warning] @RefreshScope 的坑
> 它通过重建 Bean 实现刷新；有状态 Bean、连接池、定时任务要小心，重建可能丢状态。
> 更推荐 `@ConfigurationProperties` + 监听刷新事件。

## 5.3 Spring Cloud Config（Git 后端）

服务端：

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication { }
```

```yaml
server:
  port: 8888
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/example/config-repo
          default-label: main
```

客户端：

```yaml
spring:
  config:
    import: optional:configserver:http://localhost:8888
```

配置仓库按「应用名-环境.yml」组织：

```
config-repo/
├── order-service.yml
├── order-service-prod.yml
└── common.yml
```

## 5.4 配置刷新

- 单机：`@RefreshScope` + `/actuator/refresh`。
- 集群：Spring Cloud Bus（RabbitMQ/Kafka）广播刷新。
- Nacos：客户端监听 + `@RefreshScope`。

> [!warning] 不要把配置中心当数据库
> 配置是低频变更的启动参数，不是业务数据。频繁读写配置中心会拖垮它。

---

# 六、API 网关

## 6.1 网关的职责

- 统一入口（外部只访问网关）。
- 路由转发（按路径/域名/Header）。
- 鉴权（JWT 校验、黑白名单）。
- 限流、熔断、重试。
- 日志、指标、链路追踪。
- 跨域、协议转换。

## 6.2 选型

| 网关 | 技术栈 | 说明 |
|---|---|---|
| Spring Cloud Gateway（WebFlux） | 响应式 | 主流，性能好 |
| Spring Cloud Gateway（MVC） | 阻塞式 | 团队不熟 WebFlux 时用 |
| Nginx / OpenResty | C | 入口层，静态资源、TLS |
| Kong / APISIX | Lua/Nginx | 独立网关产品 |

## 6.3 依赖（注意改名）

```xml
<!-- Spring Cloud Gateway 5.x：WebFlux 版 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
```

> [!warning] 老教程的写法
> 很多教程写 `spring-cloud-starter-gateway`，在 Gateway 5.x 里已拆分为
> `spring-cloud-starter-gateway-server-webflux` / `spring-cloud-starter-gateway-server-webmvc`。
> 用老坐标会 404 或拉不到依赖。

## 6.4 路由配置

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: user-service
              uri: lb://user-service          # lb:// 表示走注册中心 + 负载均衡
              predicates:
                - Path=/api/users/**
              filters:
                - StripPrefix=1               # 去掉 /api 前缀
            - id: order-service
              uri: lb://order-service
              predicates:
                - Path=/api/orders/**
                - Method=GET,POST
              filters:
                - StripPrefix=1
          default-filters:
            - AddResponseHeader=X-Gateway, spring-cloud
```

> [!warning] 配置前缀变了
> Gateway 5.x 的 WebFlux 路由前缀是 `spring.cloud.gateway.server.webflux.routes`，
> 不是老的 `spring.cloud.gateway.routes`。照抄老配置会导致路由不生效。

## 6.5 断言（Predicate）

| 断言 | 示例 | 说明 |
|---|---|---|
| `Path` | `Path=/api/users/**` | 路径匹配 |
| `Method` | `Method=GET,POST` | HTTP 方法 |
| `Header` | `Header=X-Token, \d+` | 请求头 |
| `Query` | `Query=page` | 查询参数 |
| `After` / `Before` | `After=2026-01-01T00:00:00+08:00` | 时间 |
| `Weight` | `Weight=group1, 80` | 灰度权重 |
| `Host` | `Host=**.example.com` | 域名 |

## 6.6 过滤器（Filter）

| 过滤器 | 作用 |
|---|---|
| `StripPrefix` | 去掉路径前缀 |
| `RewritePath` | 重写路径 |
| `AddRequestHeader` | 加请求头 |
| `AddResponseHeader` | 加响应头 |
| `CircuitBreaker` | 熔断 |
| `Retry` | 重试 |
| `RequestRateLimiter` | 限流（Redis） |
| `SetStatus` | 改状态码 |

## 6.7 自定义全局过滤器（鉴权）

```java
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    private final JwtDecoder jwtDecoder;

    public AuthGlobalFilter(JwtDecoder jwtDecoder) {
        this.jwtDecoder = jwtDecoder;
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getURI().getPath();
        if (path.startsWith("/api/auth")) {
            return chain.filter(exchange);
        }

        String auth = exchange.getRequest().getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        if (auth == null || !auth.startsWith("Bearer ")) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        try {
            Jwt jwt = jwtDecoder.decode(auth.substring(7));
            exchange.getRequest().mutate()
                    .header("X-User-Id", jwt.getSubject())
                    .build();
        } catch (JwtException e) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        return chain.filter(exchange);
    }

    @Override
    public int getOrder() { return -100; }
}
```

> [!warning] 网关鉴权后，下游还要不要校验
> 要。内网也可能被绕过；下游至少校验网关注入的身份头，或继续验 JWT。
> 最稳妥：零信任，每个服务都验。

## 6.8 网关限流

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: order-service
              uri: lb://order-service
              predicates:
                - Path=/api/orders/**
              filters:
                - name: RequestRateLimiter
                  args:
                    redis-rate-limiter.replenishRate: 10
                    redis-rate-limiter.burstCapacity: 20
                    key-resolver: "#{@userKeyResolver}"
```

```java
@Bean
public KeyResolver userKeyResolver() {
    return exchange -> Mono.just(
            exchange.getRequest().getHeaders().getFirst("X-User-Id"));
}
```

需要 Redis 依赖。

## 6.9 网关 CORS

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          globalcors:
            cors-configurations:
              '[/**]':
                allowedOrigins: "https://app.example.com"
                allowedMethods: "*"
                allowedHeaders: "*"
                allowCredentials: true
```

---

# 七、服务调用与负载均衡

## 7.1 RestClient + LoadBalancer

```java
@Configuration
public class ClientConfig {

    @Bean
    @LoadBalanced
    public RestClient.Builder restClientBuilder() {
        return RestClient.builder();
    }
}

@Service
public class UserClient {
    private final RestClient client;

    public UserClient(@LoadBalanced RestClient.Builder builder) {
        this.client = builder.baseUrl("http://user-service").build();
    }

    public UserDto get(long id) {
        return client.get().uri("/api/users/{id}", id)
                .retrieve()
                .body(UserDto.class);
    }
}
```

`http://user-service` 会被 LoadBalancer 解析成实际实例地址。

## 7.2 OpenFeign

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableFeignClients
public class OrderServiceApplication { }
```

```java
@FeignClient(name = "user-service", fallback = UserClientFallback.class)
public interface UserClient {

    @GetMapping("/api/users/{id}")
    UserDto get(@PathVariable("id") long id);
}

@Component
class UserClientFallback implements UserClient {
    @Override
    public UserDto get(long id) {
        return new UserDto(id, "未知用户");
    }
}
```

```yaml
spring:
  cloud:
    openfeign:
      circuitbreaker:
        enabled: true          # fallback 需要开启
      client:
        config:
          default:
            connectTimeout: 2000
            readTimeout: 5000
            loggerLevel: basic
```

> [!warning] Feign 的坑
> - `@PathVariable` 必须写 value（老版本不写会报错）。
> - 默认没有超时，必须配。
> - fallback 不生效：没开 circuitbreaker、fallback 类没注册成 Bean。
> - 不要在 Feign 接口上放业务逻辑。

## 7.3 Feign vs RestClient

| | OpenFeign | RestClient |
|---|---|---|
| 风格 | 声明式接口 | 链式调用 |
| 学习成本 | 低 | 低 |
| 灵活性 | 中 | 高 |
| 熔断集成 | 好 | 手动 |
| 推荐 | 服务间调用多 | 少量调用、需要精细控制 |

> [!tip] Spring 6.1+ 还有 HTTP Interface
> `@HttpExchange` 声明式接口 + `HttpServiceProxyFactory`，不依赖 Feign，Boot 4 支持自动装配。
> 新项目可以优先考虑，减少一个第三方依赖。

## 7.4 负载均衡策略

```yaml
spring:
  cloud:
    loadbalancer:
      configurations: round-robin     # 默认轮询
```

内置：轮询、随机。自定义实现 `ReactorServiceInstanceLoadBalancer`。

---

# 八、熔断、重试与限流

## 8.1 为什么需要

服务间调用会失败：网络抖动、下游超时、下游挂掉。没有保护，故障会沿调用链放大（雪崩）。

| 模式 | 作用 |
|---|---|
| 超时 | 防止无限等待 |
| 重试 | 临时故障自动恢复 |
| 熔断 | 下游持续失败时快速失败 |
| 降级 | 返回兜底数据 |
| 舱壁 | 隔离不同依赖的线程/连接 |
| 限流 | 保护自身不被压垮 |

## 8.2 Resilience4j

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

```java
@Service
public class OrderService {

    @CircuitBreaker(name = "userService", fallbackMethod = "userFallback")
    @Retry(name = "userService")
    @Bulkhead(name = "userService")
    public UserDto getUser(long id) {
        return userClient.get(id);
    }

    private UserDto userFallback(long id, Throwable t) {
        return new UserDto(id, "未知用户");
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      userService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      userService:
        maxAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.io.IOException
  timelimiter:
    instances:
      userService:
        timeoutDuration: 3s
```

> [!warning] 重试要幂等
> 非幂等操作（下单、支付）不要盲目重试，否则重复扣款。
> 重试只对「读」和「可安全重放」的写操作开启。

## 8.3 Sentinel（阿里系）

- 控制台可视化配置规则。
- 支持流控、熔断、热点参数、系统自适应。
- 与 Nacos 配合做规则持久化。

> [!tip] 选型
> 官方生态用 Resilience4j；国内阿里系用 Sentinel。别两个都上。

## 8.4 降级策略

| 场景 | 降级 |
|---|---|
| 用户信息查不到 | 返回「未知用户」 |
| 推荐服务挂了 | 返回热门列表 |
| 库存服务超时 | 提示「稍后再试」，不要超卖 |
| 非核心日志 | 丢弃，不阻塞主流程 |

---

# 九、链路追踪

## 9.1 为什么需要

一次请求经过网关 → 订单 → 用户 → 库存 → 支付，出问题要快速定位是哪一段慢/错。

## 9.2 Micrometer Tracing

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0        # 开发全采样，生产 0.1 左右
  zipkin:
    tracing:
      endpoint: http://localhost:9411/api/v2/spans
logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

日志会带 traceId：

```
INFO [order-service,4bf92f3577b34da6,00f067aa0ba902b7] ...
```

在 Zipkin UI 里按 traceId 能看到完整调用链。

> [!warning] 采样率
> 100% 采样会带来存储和性能开销；生产用 1%～10%，出错时再临时提高。

## 9.3 OpenTelemetry

越来越多团队用 OTel 统一指标、日志、追踪：

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

---

# 十、分布式事务

## 10.1 为什么难

本地事务靠数据库 ACID；跨服务后，订单库和库存库是两个连接、两个事务，`@Transactional` 管不了。

## 10.2 方案对比

| 方案 | 一致性 | 复杂度 | 场景 |
|---|---|---|---|
| 2PC/XA | 强 | 高、性能差 | 老系统、银行 |
| TCC | 最终 | 高（要写 Try/Confirm/Cancel） | 支付、交易 |
| Saga | 最终 | 中（要写补偿） | 长流程 |
| 本地消息表 | 最终 | 低 | 大多数业务 |
| 事务消息（RocketMQ） | 最终 | 中 | 异步解耦 |
| Seata AT | 最终（近似强） | 低（注解） | 国内常用 |

## 10.3 Seata AT（了解）

```java
@GlobalTransactional
public void placeOrder(Order order) {
    orderService.create(order);       // 订单库
    stockService.decrease(order);     // 库存库
    accountService.debit(order);      // 账户库
}
```

原理：代理数据源，记录 undo log，失败时自动回滚。

> [!warning] Seata 不是银弹
> 依赖 TC 集群、全局锁、性能损耗；高并发场景慎用。
> 大多数业务用「本地消息表 + 幂等 + 补偿」更稳。

## 10.4 最终一致性（推荐）

```
1. 本地事务：写订单 + 写 outbox 消息（同一库，同事务）
2. 定时任务/CDC 投递消息到 MQ
3. 下游消费，幂等处理
4. 失败重试 + 死信队列 + 人工补偿
```

优点：不依赖分布式事务框架，性能好，可恢复。
缺点：有延迟，需要幂等和补偿设计。

---

# 十一、部署与治理

## 11.1 配置与环境

- 每个服务独立配置，敏感信息走配置中心/密钥管理。
- 环境隔离：dev/test/staging/prod。
- 镜像打标签（git commit + 版本），不要用 `latest`。

## 11.2 健康检查

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

K8s：

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
```

## 11.3 优雅停机

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

## 11.4 可观测性三件套

| 信号 | 工具 |
|---|---|
| 日志 | ELK / Loki |
| 指标 | Prometheus + Grafana |
| 追踪 | Zipkin / Jaeger / OTel |

## 11.5 服务网格（了解）

Istio/Linkerd 把流量治理下沉到 Sidecar，语言无关；但复杂度高，小团队别碰。

---

# 十二、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 版本不匹配 | 启动失败/NoSuchMethod | 查 release train 对应表 |
| 2 | 注册中心地址错 | 服务列表为空 | 检查 `defaultZone`/`server-addr` |
| 3 | 服务名不一致 | 调用 404 | `spring.application.name` 与 `lb://` 一致 |
| 4 | Gateway 路由不生效 | 404 | 前缀、断言、`StripPrefix` |
| 5 | Gateway 用了老坐标 | 依赖拉不到 | `...gateway-server-webflux` |
| 6 | Feign 没配超时 | 线程卡死 | connect/read timeout |
| 7 | fallback 不触发 | 异常直接抛出 | 开 circuitbreaker、fallback 是 Bean |
| 8 | 重试非幂等接口 | 重复下单 | 只重试幂等操作 |
| 9 | 熔断阈值太敏感 | 正常波动就熔断 | 调整窗口/阈值 |
| 10 | 配置不刷新 | 改了没生效 | `@RefreshScope`/监听事件 |
| 11 | 分布式事务滥用 | 性能差、死锁 | 优先最终一致 |
| 12 | 链路断掉 | 追踪不完整 | 传播 trace header、MQ 埋点 |
| 13 | 服务间循环调用 | 死锁/雪崩 | 重构依赖方向 |
| 14 | 网关聚合太多逻辑 | 难维护 | 网关只做横切，不做业务 |
| 15 | 本地能跑线上不行 | 配置/网络差异 | 容器化 + 配置中心 |
| 16 | 一个服务一个库 | 跨库查询 | 冗余/聚合服务/CQRS |
| 17 | 没有幂等 | 消息重复消费 | 唯一键/去重表 |
| 18 | 日志没有 traceId | 排查困难 | Micrometer Tracing |

## 12.1 排查顺序

1. 服务是否注册成功（注册中心控制台）。
2. 网关是否能路由（`/actuator/gateway/routes`）。
3. 服务间能否直连（curl 实例 IP）。
4. 看超时/熔断配置。
5. 看 traceId 链路，定位慢在哪一段。
6. 看下游日志和数据库慢查询。

---

# 十三、学习路线

## 13.1 阶段

| 阶段 | 内容 |
|---|---|
| 1 | 单体 + Spring Boot + 数据库 + Redis |
| 2 | 模块化单体（按模块分包、事件解耦） |
| 3 | 注册中心 + 配置中心 + 网关 |
| 4 | 服务调用 + 负载均衡 + 熔断 |
| 5 | 链路追踪 + 指标 + 日志 |
| 6 | 分布式事务/最终一致 |
| 7 | K8s 部署 + 服务网格（可选） |

## 13.2 练手项目

1. **电商最小闭环**：用户、商品、订单、库存四个服务 + 网关。
2. **统一认证**：网关鉴权 + JWT + 用户服务。
3. **配置热更新**：Nacos Config + `@RefreshScope`。
4. **链路追踪**：Zipkin + 一次下单链路。

## 13.3 资源

- Spring Cloud 官方：<https://spring.io/projects/spring-cloud>
- Spring Cloud Gateway：<https://docs.spring.io/spring-cloud-gateway/reference/>
- Spring Cloud Alibaba：<https://github.com/alibaba/spring-cloud-alibaba>
- Nacos：<https://nacos.io/>
- Resilience4j：<https://resilience4j.readme.io/>

> [!success] 最后
> 微服务的核心不是「拆」，而是**治理**：发现、配置、网关、调用、熔断、追踪、一致性。
> 先把单体写好，再一个一个补治理能力，才是正常团队的演进路径。
