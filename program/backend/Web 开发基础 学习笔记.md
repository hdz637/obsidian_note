> [!info] 写给 Java 后端初学者：从浏览器输入 URL 到服务上线，中间到底发生了什么。
> 覆盖：HTTP/HTTPS、REST 设计、JSON、认证、安全、Nginx、Docker、Maven、部署。
> 配套：[[SpringBoot 学习笔记]]、[[Spring Framework 学习笔记]]、[[Spring Security 学习笔记]]、[[Redis 学习笔记]]。

**目录**

- [[#一、一次请求的完整链路]]
- [[#二、HTTP 基础]]
- [[#三、HTTPS 与 TLS]]
- [[#四、REST API 设计]]
- [[#五、JSON 与 Jackson]]
- [[#六、认证与授权方案]]
- [[#七、Web 安全]]
- [[#八、Nginx 入门与实战]]
- [[#九、Docker 部署]]
- [[#十、Maven 构建]]
- [[#十一、接口调试与文档]]
- [[#十二、上线检查清单]]
- [[#十三、常见坑]]
- [[#十四、学习路线]]

---

# 一、一次请求的完整链路

## 1.1 从输入 URL 开始

```
1. 浏览器解析 URL：协议、域名、端口、路径、参数
2. DNS 解析：域名 → IP
3. 建立 TCP 连接（三次握手）
4. TLS 握手（HTTPS）
5. 发送 HTTP 请求
6. 经过 CDN / Nginx / 网关
7. 到达 Spring Boot 应用（Filter → DispatcherServlet → Controller）
8. 查数据库 / Redis
9. 返回 HTTP 响应
10. 浏览器渲染
```

## 1.2 每一层你要关心什么

| 层 | 你要掌握 |
|---|---|
| DNS | 域名解析、CNAME、TTL |
| TCP | 三次握手、四次挥手、端口、连接复用 |
| TLS | 证书、握手、HTTPS 配置 |
| HTTP | 方法、状态码、Header、Cookie |
| Nginx | 反向代理、静态资源、负载均衡 |
| 应用 | 路由、参数、鉴权、业务、异常 |
| 数据 | 索引、事务、缓存 |
| 部署 | Docker、进程管理、日志、监控 |

> [!tip] 排障顺序
> 浏览器报错 → 看 Network（状态码/响应头）→ 看 Nginx 日志 → 看应用日志 → 看数据库慢查询。
> 不要一上来就怀疑代码。

---

# 二、HTTP 基础

## 2.1 请求与响应

```
GET /api/users/1?fields=name HTTP/1.1
Host: api.example.com
Authorization: Bearer xxx
Accept: application/json
User-Agent: curl/8.0

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id":1,"name":"张三"}
```

## 2.2 方法

| 方法 | 语义 | 幂等 | 安全 |
|---|---|---|---|
| GET | 查询 | ✅ | ✅ |
| POST | 新建/提交 | ❌ | ❌ |
| PUT | 全量更新 | ✅ | ❌ |
| PATCH | 部分更新 | ⚠️（看实现） | ❌ |
| DELETE | 删除 | ✅ | ❌ |
| HEAD | 只取响应头 | ✅ | ✅ |
| OPTIONS | 预检/能力查询 | ✅ | ✅ |

**幂等**：执行一次和执行多次结果相同。网络超时重试时，幂等很重要。

## 2.3 状态码

| 码 | 含义 | 常见场景 |
|---|---|---|
| 200 | OK | 查询/更新成功 |
| 201 | Created | 新建成功（配合 Location） |
| 204 | No Content | 删除成功、无返回体 |
| 301/302 | 重定向 | 域名迁移、登录跳转 |
| 304 | Not Modified | 缓存未过期 |
| 400 | Bad Request | 参数错误 |
| 401 | Unauthorized | 未登录/Token 无效 |
| 403 | Forbidden | 已登录但无权限 |
| 404 | Not Found | 资源不存在 |
| 405 | Method Not Allowed | 方法不支持 |
| 409 | Conflict | 唯一键冲突、版本冲突 |
| 413 | Payload Too Large | 上传太大 |
| 415 | Unsupported Media Type | Content-Type 不对 |
| 422 | Unprocessable Entity | 校验失败（可选） |
| 429 | Too Many Requests | 限流 |
| 500 | Internal Server Error | 未处理异常 |
| 502 | Bad Gateway | 网关连不上上游 |
| 503 | Service Unavailable | 服务不可用/熔断 |
| 504 | Gateway Timeout | 上游超时 |

> [!warning] 401 vs 403
> 401 = 你没登录/凭证无效（需要认证）。
> 403 = 你登录了，但不允许访问（权限不足）。

## 2.4 常用请求头

| Header | 作用 |
|---|---|
| `Host` | 目标域名 |
| `Content-Type` | 请求体格式（`application/json`） |
| `Accept` | 期望响应格式 |
| `Authorization` | 认证凭证（`Bearer <token>`） |
| `Cookie` | 会话 Cookie |
| `User-Agent` | 客户端信息 |
| `Referer` | 来源页面 |
| `X-Forwarded-For` | 代理链真实 IP |
| `X-Request-Id` | 请求追踪 ID |
| `Idempotency-Key` | 幂等键 |

## 2.5 常用响应头

| Header | 作用 |
|---|---|
| `Content-Type` | 响应体格式 |
| `Content-Length` | 长度 |
| `Cache-Control` | 缓存策略（`no-store`、`max-age=3600`） |
| `Set-Cookie` | 设置 Cookie |
| `Location` | 重定向/新建资源地址 |
| `ETag` / `Last-Modified` | 协商缓存 |
| `Access-Control-Allow-Origin` | CORS |
| `Strict-Transport-Security` | 强制 HTTPS |

## 2.6 Cookie 与 Session

```
第一次登录：
服务器 → Set-Cookie: JSESSIONID=abc; HttpOnly; Secure; SameSite=Lax
浏览器后续请求 → Cookie: JSESSIONID=abc
服务器根据 Session ID 找到用户会话
```

Cookie 安全属性：

| 属性 | 作用 |
|---|---|
| `HttpOnly` | JS 读不到，防 XSS 窃取 |
| `Secure` | 只在 HTTPS 发送 |
| `SameSite=Lax/Strict` | 防 CSRF |
| `Max-Age` / `Expires` | 过期时间 |
| `Path` / `Domain` | 作用范围 |

## 2.7 HTTP/1.1、HTTP/2、HTTP/3

| 版本 | 特点 |
|---|---|
| HTTP/1.1 | 文本协议、keep-alive、队头阻塞 |
| HTTP/2 | 二进制、多路复用、头部压缩、服务器推送（已弱化） |
| HTTP/3 | 基于 QUIC/UDP、0-RTT、抗丢包 |

> [!tip] 后端要不要关心
> 一般不用改代码；Nginx/网关/CDN 会处理。但要知道「多路复用」意味着同一连接并发请求，别再假设请求一定串行。

---

# 三、HTTPS 与 TLS

## 3.1 为什么需要

- 加密：防窃听（密码、Token）。
- 完整性：防篡改。
- 身份认证：防中间人。

## 3.2 握手（简化）

```
1. 客户端：支持的协议版本、加密套件、随机数
2. 服务端：证书、选择的套件、随机数
3. 客户端：验证证书链 → 生成预主密钥（用公钥加密）
4. 双方：生成会话密钥
5. 后续：对称加密通信
```

## 3.3 证书

- 由 CA 签发，包含域名、公钥、有效期、签名。
- 浏览器/系统内置根 CA，逐级验证证书链。
- 免费证书：Let's Encrypt（90 天，自动续期）。

```bash
# 查看证书
openssl s_client -connect example.com:443 -servername example.com
```

## 3.4 常见配置

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_session_cache shared:SSL:10m;

    add_header Strict-Transport-Security "max-age=31536000" always;
}
```

> [!warning] 证书过期
> 线上事故高频原因。用自动续期 + 到期监控，别等用户反馈。

---

# 四、REST API 设计

## 4.1 资源命名

```
✅ GET    /api/users
✅ GET    /api/users/1
✅ POST   /api/users
✅ PUT    /api/users/1
✅ DELETE /api/users/1
✅ GET    /api/users/1/orders

❌ GET /api/getUsers
❌ POST /api/createUser
❌ GET /api/user/delete?id=1
```

- 用**名词复数**表示资源。
- 动作用 HTTP 方法表达。
- 层级表达从属关系。
- 不要用动词（特殊动作可用 `POST /orders/1/cancel`）。

## 4.2 查询参数

```
GET /api/users?page=1&size=20&sort=createdAt,desc&status=ACTIVE&keyword=张
```

| 参数 | 说明 |
|---|---|
| `page` / `size` | 分页（或 `offset`/`limit`） |
| `sort` | 排序字段 |
| `fields` | 只返回指定字段（减少流量） |
| `q` / `keyword` | 搜索 |
| 业务过滤 | `status`、`type` 等 |

## 4.3 分页响应

```json
{
  "records": [ ... ],
  "page": 1,
  "size": 20,
  "total": 153,
  "pages": 8
}
```

深翻页用游标：

```
GET /api/users?cursor=1000&size=20
→ { "records": [...], "nextCursor": 1020 }
```

## 4.4 错误响应

推荐 `ProblemDetail`（RFC 7807）：

```json
{
  "type": "about:blank",
  "title": "Validation Failed",
  "status": 400,
  "detail": "参数校验失败",
  "instance": "/api/users",
  "errors": {
    "email": "邮箱格式不正确"
  }
}
```

> [!tip] 错误结构统一
> 前端只需要解析一种格式；不要有的接口返回 `{"msg":...}`，有的返回 `{"error":...}`。

## 4.5 版本化

| 方式 | 示例 | 优点 | 缺点 |
|---|---|---|---|
| URL | `/api/v1/users` | 直观 | URL 变长 |
| Header | `Accept: application/vnd.api.v2+json` | URL 干净 | 调试麻烦 |
| 参数 | `?version=2` | 简单 | 不优雅 |

小项目 URL 版本足够；大厂网关可统一 Header 版本。

## 4.6 幂等设计

- `GET`/`PUT`/`DELETE` 天然幂等。
- `POST` 用 `Idempotency-Key` + 唯一约束/去重表。
- 支付、下单必须防重复。

```java
@PostMapping("/orders")
public Order create(@RequestHeader("Idempotency-Key") String key,
                    @RequestBody CreateOrderRequest req) {
    // 1. 查 key 是否处理过
    // 2. 处理并记录 key（同事务）
    // 3. 重复请求直接返回上次结果
}
```

## 4.7 OpenAPI / Swagger

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.1</version>   <!-- 3.x 对应 Spring Boot 4.2 -->
</dependency>
```

访问 `/swagger-ui.html`，自动生成接口文档。

> [!warning] 生产环境
> Swagger UI 可能暴露内部接口，生产建议关闭或加鉴权。

---

# 五、JSON 与 Jackson

## 5.1 基本使用

```java
public record UserDto(long id, String name, LocalDateTime createdAt) { }
```

Spring Boot 自动用 Jackson 序列化/反序列化。

## 5.2 常用注解

```java
public record UserDto(
        long id,
        @JsonProperty("user_name") String name,     // 改字段名
        @JsonIgnore String password,                 // 不序列化
        @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Shanghai")
        LocalDateTime createdAt) { }
```

## 5.3 全局配置

```yaml
spring:
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: Asia/Shanghai
    default-property-inclusion: non_null    # 不输出 null 字段
    serialization:
      write-dates-as-timestamps: false
```

## 5.4 常见问题

| 问题 | 解决 |
|---|---|
| 时间差 8 小时 | 统一时区；`@JsonFormat` 指定 timezone |
| Long 精度丢失（前端 JS） | 转 String 返回，或前端用 BigInt |
| 循环引用 | `@JsonIgnore` / DTO |
| 未知字段报错 | `FAIL_ON_UNKNOWN_PROPERTIES=false` |
| 枚举输出 | `@JsonValue` 指定值 |
| null 字段太多 | `non_null` 或 DTO 控制 |

> [!warning] Long 精度
> JS 的 Number 最大安全整数是 2^53-1；雪花 ID 超过会丢精度。
> 后端把 Long 序列化成 String（自定义 Jackson 序列化器，把数字输出成字符串）。

---

# 六、认证与授权方案

## 6.1 Session + Cookie

- 服务端存会话，客户端只存 Session ID。
- 优点：可随时踢人、实现简单。
- 缺点：集群要共享 Session（Redis）。

适合：传统 Web、管理后台、同域应用。

## 6.2 JWT

- 服务端无状态，Token 自带用户信息和签名。
- 优点：跨服务、跨域方便。
- 缺点：无法立即吊销、Token 体积大。

适合：前后端分离、API、微服务。

## 6.3 OAuth2 / OIDC

| 场景 | 流程 |
|---|---|
| 第三方登录（微信/GitHub） | Authorization Code + PKCE |
| 服务间调用 | Client Credentials |
| 单点登录（SSO） | OIDC + 统一认证中心 |

## 6.4 Token 存哪里

| 位置 | XSS | CSRF | 说明 |
|---|---|---|---|
| localStorage | ❌ 可被 JS 读 | ✅ 不受影响 | 简单但不安全 |
| 内存（变量） | ✅ 刷新丢失 | ✅ | 配合 refresh cookie |
| HttpOnly Cookie | ✅ JS 读不到 | ❌ 需要 CSRF 防护 | 推荐 |

> [!tip] 推荐方案
> Access Token 放内存（短过期），Refresh Token 放 `HttpOnly + Secure + SameSite` Cookie。
> 前端 401 时自动刷新，刷新失败跳登录。

## 6.5 单点登录（SSO）

```
用户 → 应用 A → 认证中心（未登录）→ 登录 → 回跳 A（带 code）
用户 → 应用 B → 认证中心（已登录）→ 直接回跳 B
```

常用：Keycloak、CAS、OAuth2 + OIDC。

---

# 七、Web 安全

## 7.1 OWASP Top 10（精简）

| 风险 | 防护 |
|---|---|
| 注入（SQL/命令） | 参数化查询、白名单 |
| 认证失效 | 强密码、MFA、限流 |
| 敏感数据泄露 | HTTPS、加密存储、脱敏 |
| XXE | 禁用外部实体 |
| 访问控制失效 | 每个接口校验权限/归属 |
| 安全配置错误 | 最小暴露、默认拒绝 |
| XSS | 输出转义、CSP |
| 反序列化 | 不反序列化不可信数据 |
| 组件漏洞 | 依赖扫描、及时升级 |
| 日志监控不足 | 审计日志、告警 |

## 7.2 XSS

攻击者把脚本注入页面，窃取 Cookie/Token。

防护：

- 输出转义（前端框架默认）。
- `Content-Security-Policy`。
- Cookie `HttpOnly`。
- 富文本用白名单过滤（如 OWASP Java HTML Sanitizer）。

## 7.3 CSRF

攻击者诱导已登录用户发请求。

防护：

- CSRF Token。
- `SameSite=Lax/Strict`。
- 校验 `Origin`/`Referer`。
- 纯 Token API 可关闭（浏览器不会自动带 Authorization）。

## 7.4 SQL 注入

```java
// ❌ 拼接
String sql = "select * from users where name = '" + name + "'";

// ✅ 参数化
jdbc.query("select * from users where name = ?", mapper, name);
```

MyBatis 用 `#{}`，不要用 `${}` 接用户输入。

## 7.5 SSRF

服务端请求了用户提供的 URL，可能访问内网。

防护：URL 白名单、禁止内网 IP、禁止重定向到内网。

## 7.6 越权

- 水平越权：用户 A 访问用户 B 的数据。
- 垂直越权：普通用户访问管理员接口。

防护：**每个操作都校验资源归属和权限**，不要只靠前端隐藏按钮。

## 7.7 限流与防刷

- 登录、短信、下单接口必须限流。
- 图形验证码/行为验证。
- IP/用户/设备维度。

---

# 八、Nginx 入门与实战

## 8.1 能做什么

- 静态资源服务器。
- 反向代理（隐藏后端、统一入口）。
- 负载均衡。
- HTTPS 终止。
- gzip、缓存、限流、黑白名单。
- WebSocket 代理。

## 8.2 安装

```bash
brew install nginx          # macOS
sudo apt install nginx      # Ubuntu
nginx -v
nginx -t                    # 测试配置
nginx -s reload             # 重载
```

配置目录：`/etc/nginx/nginx.conf`，站点配置 `conf.d/*.conf` 或 `sites-available/`。

## 8.3 反向代理

```nginx
server {
    listen 80;
    server_name api.example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 3s;
        proxy_read_timeout 30s;
    }
}
```

> [!warning] 不传 X-Forwarded-*
> 后端拿到的 IP 全是 127.0.0.1，限流/审计会失效。
> Spring Boot 配 `server.forward-headers-strategy=framework`。

## 8.4 静态资源与 gzip

```nginx
server {
    listen 80;
    server_name static.example.com;
    root /var/www;

    location /assets/ {
        expires 7d;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;
    gzip_min_length 1024;
}
```

## 8.5 负载均衡

```nginx
upstream backend {
    least_conn;
    server 10.0.0.1:8080 weight=3;
    server 10.0.0.2:8080;
    keepalive 32;
}

server {
    location / {
        proxy_pass http://backend;
    }
}
```

策略：轮询（默认）、`least_conn`、`ip_hash`、`hash $request_uri`。

## 8.6 HTTPS

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
    }
}
```

## 8.7 WebSocket

```nginx
location /ws/ {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;
}
```

## 8.8 常见错误

| 错误 | 原因 |
|---|---|
| 502 Bad Gateway | 后端没启动/端口错 |
| 504 Gateway Timeout | 后端处理超时 |
| 413 | `client_max_body_size` 太小 |
| 404 | `proxy_pass` 路径/rewrite 错 |
| CORS 重复头 | Nginx 和 Spring 都加了 CORS |

> [!warning] CORS 只在一处配置
> 要么 Nginx，要么 Spring，不要两边都加 `Access-Control-Allow-Origin`，否则浏览器报「multiple values」。

---

# 九、Docker 部署

## 9.1 核心概念

| 概念 | 说明 |
|---|---|
| Image | 只读模板 |
| Container | 运行中的实例 |
| Dockerfile | 构建镜像的脚本 |
| Volume | 持久化数据 |
| Network | 容器网络 |
| Compose | 多容器编排 |

## 9.2 Spring Boot Dockerfile

```dockerfile
# 构建阶段
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN chmod +x mvnw && ./mvnw -q -DskipTests package

# 运行阶段
FROM eclipse-temurin:21-jre
WORKDIR /app
ENV TZ=Asia/Shanghai
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-Xms256m", "-Xmx512m", "-jar", "app.jar"]
```

```bash
docker build -t demo:1.0 .
docker run -d -p 8080:8080 --name demo \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_PASSWORD=xxx \
  demo:1.0
```

## 9.3 docker-compose

```yaml
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: demo
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      retries: 10

  redis:
    image: redis:8-alpine
    command: ["redis-server", "--requirepass", "redis123"]
    ports:
      - "6379:6379"

  app:
    build: .
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_started
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/demo
      SPRING_DATASOURCE_PASSWORD: root
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PASSWORD: redis123
    ports:
      - "8080:8080"

volumes:
  mysql-data:
```

> [!warning] 容器里的 localhost
> 容器内的 `localhost` 是容器自己，不是宿主机。连 MySQL 要用服务名 `mysql`。

## 9.4 常用命令

```bash
docker ps -a
docker logs -f app
docker exec -it app sh
docker compose up -d
docker compose down
docker system prune -a        # 清理（危险，确认后再执行）
```

## 9.5 镜像优化

- 多阶段构建，运行镜像只带 JRE。
- 合并 RUN，减少层。
- `.dockerignore` 排除 `target`、`.git`。
- 固定基础镜像版本，不用 `latest`。
- 非 root 用户运行。

---

# 十、Maven 构建

## 10.1 生命周期

```
validate → compile → test → package → verify → install → deploy
```

```bash
./mvnw clean package          # 清理 + 打包
./mvnw test                   # 只跑测试
./mvnw spring-boot:run        # 启动
./mvnw dependency:tree        # 依赖树
./mvnw -DskipTests package    # 跳过测试（慎用）
```

## 10.2 依赖范围

| scope | 说明 |
|---|---|
| `compile`（默认） | 编译、测试、运行都需要 |
| `provided` | 编译需要，运行由容器提供 |
| `runtime` | 运行需要，编译不需要（JDBC 驱动） |
| `test` | 仅测试 |

## 10.3 依赖冲突

```bash
./mvnw dependency:tree -Dincludes=org.slf4j
```

排除传递依赖：

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>foo</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

> [!tip] 用 BOM 管版本
> Spring Boot 的 `spring-boot-dependencies` 已经管好常用库版本，不要再手写。

## 10.4 多模块

```
parent/pom.xml
├── common/
├── service/
└── web/
```

```xml
<modules>
    <module>common</module>
    <module>service</module>
    <module>web</module>
</modules>
```

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>common</artifactId>
    <version>${project.version}</version>
</dependency>
```

> [!warning] 循环依赖
> 模块 A 依赖 B，B 又依赖 A，Maven 直接报错。抽公共模块或调整依赖方向。

## 10.5 Maven Wrapper

```bash
./mvnw -v
```

把 Maven 版本固定在项目里，CI 和本地一致，不依赖机器安装的 Maven。

---

# 十一、接口调试与文档

## 11.1 curl

```bash
# GET
curl -i "http://localhost:8080/api/users/1"

# POST JSON
curl -X POST "http://localhost:8080/api/users" \
  -H "Content-Type: application/json" \
  -d '{"name":"张三","age":18}'

# 带 Token
curl -H "Authorization: Bearer xxx" "http://localhost:8080/api/auth/me"

# 上传
curl -F "file=@a.png" "http://localhost:8080/api/upload"
```

## 11.2 Postman / Apifox

- 环境变量（dev/test/prod）。
- 集合 + 脚本（登录后自动存 Token）。
- 团队共享、Mock、自动化测试。

## 11.3 日志与排障

```bash
tail -f logs/app.log
grep "traceId" logs/app.log
jstack <pid>          # 线程栈
jmap -heap <pid>      # 堆
```

## 11.4 浏览器 DevTools

- Network：状态码、请求头、响应、耗时。
- Console：JS 错误。
- Application：Cookie、localStorage。
- Performance：前端性能（后端了解即可）。

---

# 十二、上线检查清单

## 12.1 应用

- [ ] 生产 profile 配置正确
- [ ] 数据库密码/密钥走环境变量
- [ ] `ddl-auto=validate`，Flyway 管表结构
- [ ] 日志级别 info，敏感信息脱敏
- [ ] 优雅停机开启
- [ ] 健康检查端点可用
- [ ] JVM 内存参数合理
- [ ] 时区统一

## 12.2 网络与安全

- [ ] HTTPS 证书有效、自动续期
- [ ] 只暴露必要端口
- [ ] 防火墙/安全组最小开放
- [ ] 接口鉴权、限流
- [ ] CORS 白名单
- [ ] 安全响应头
- [ ] 依赖漏洞扫描

## 12.3 数据

- [ ] 数据库备份 + 恢复演练
- [ ] 慢查询监控
- [ ] Redis 持久化/高可用
- [ ] 连接池大小合理

## 12.4 可观测

- [ ] 日志集中（ELK/Loki）
- [ ] 指标（Prometheus + Grafana）
- [ ] 链路追踪（traceId）
- [ ] 告警（错误率、延迟、CPU、磁盘）

> [!tip] 灰度发布
> 新版本先放 5% 流量，观察错误率和延迟，再逐步放大。别一次性全量。

---

# 十三、常见坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 生产用 `localhost` 连数据库 | 容器/服务器连不上 | 用服务名/内网地址 |
| 2 | 时区不对 | 时间差 8 小时 | 统一 TZ + JVM 参数 |
| 3 | Nginx 没传 X-Forwarded-For | 拿不到真实 IP | 配 header + `forward-headers-strategy` |
| 4 | CORS 两边都配 | 重复头 | 只在一处配 |
| 5 | 413 上传失败 | 文件太大 | `client_max_body_size` + Spring 限制 |
| 6 | 502 | 后端没起来 | 查端口/日志 |
| 7 | 504 | 后端超时 | 查慢 SQL/锁 |
| 8 | Token 放 localStorage | XSS 泄露 | HttpOnly Cookie |
| 9 | Cookie 没 SameSite | CSRF | `SameSite=Lax` |
| 10 | Long 精度丢失 | 前端 ID 变了 | 序列化成 String |
| 11 | 大事务 | 锁等待/超时 | 缩小事务 |
| 12 | 日志打印密码 | 泄露 | 脱敏 |
| 13 | Swagger 生产可访问 | 接口暴露 | 关闭/鉴权 |
| 14 | 镜像用 latest | 版本不可控 | 固定 tag |
| 15 | 容器 root 运行 | 安全风险 | 非 root 用户 |
| 16 | 没配健康检查 | K8s 反复重启 | Actuator 探针 |
| 17 | 静态资源没缓存 | 重复下载 | `Cache-Control` + 指纹 |
| 18 | 没做幂等 | 重复下单 | Idempotency-Key |
| 19 | 直接信任前端参数 | 越权/篡改 | 后端校验 |
| 20 | 无监控告警 | 出事才知道 | 指标 + 日志 + 告警 |

---

# 十四、学习路线

## 14.1 顺序

1. **HTTP/HTTPS**：方法、状态码、Header、Cookie。
2. **REST 设计**：资源、分页、错误、幂等。
3. **认证**：Session、JWT、OAuth2。
4. **安全**：XSS、CSRF、SQL 注入、越权。
5. **Nginx**：反向代理、HTTPS、负载均衡。
6. **Docker**：镜像、容器、Compose。
7. **Maven**：生命周期、依赖、多模块。
8. **部署与监控**：日志、指标、告警。

## 14.2 练手

1. 用 curl 调通自己写的 CRUD 接口。
2. 用 Nginx 反代 Spring Boot，配 HTTPS（自签证书）。
3. 用 Docker Compose 起 MySQL + Redis + 应用。
4. 给接口加 JWT 鉴权 + 限流。
5. 用 Prometheus + Grafana 看 QPS/延迟。

## 14.3 资源

- MDN HTTP：<https://developer.mozilla.org/zh-CN/docs/Web/HTTP>
- Nginx 文档：<https://nginx.org/en/docs/>
- Docker 文档：<https://docs.docker.com/>
- Maven 文档：<https://maven.apache.org/guides/>
- OWASP：<https://owasp.org/www-project-top-ten/>

> [!success] 最后
> Web 开发不是只会写 Controller：**协议、鉴权、安全、代理、部署**缺一不可。
> 把这一篇当成工具箱，遇到问题知道「该查哪一层」，就已经超过大多数初学者了。
