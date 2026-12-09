> [!info] 基于 **Spring Security 7.x + Spring Boot 4.2 + Java 21**
> 目标：能独立完成「用户名密码登录 + JWT + 角色权限 + 接口保护」。
> 前置：[[SpringBoot 学习笔记]]、[[Spring Framework 学习笔记]]。
> 注意：Spring Security 6 起全面使用 Lambda DSL，网上 `and()` 的老写法在 7 里**编译不过**。

**目录**

- [[#一、认证与授权]]
- [[#二、过滤器链与核心对象]]
- [[#三、最小可用配置]]
- [[#四、密码存储]]
- [[#五、会话登录 vs 无状态 JWT]]
- [[#六、JWT 实战]]
- [[#七、授权规则与方法级安全]]
- [[#八、CSRF、CORS 与安全响应头]]
- [[#九、OAuth2 与第三方登录]]
- [[#十、测试安全]]
- [[#十一、常见坑清单]]
- [[#十二、安全上线检查表]]

---

# 一、认证与授权

## 1.1 两个概念

| 概念 | 英文 | 回答的问题 |
|---|---|---|
| 认证 | Authentication | **你是谁？**（登录） |
| 授权 | Authorization | **你能做什么？**（权限） |

顺序永远是：先认证，再授权。

## 1.2 核心对象

| 对象 | 说明 |
|---|---|
| `Principal` | 当前用户（通常就是 `UserDetails` 或 `Jwt`） |
| `Authentication` | 认证信息：principal、credentials、authorities、是否已认证 |
| `SecurityContext` | 当前请求的安全上下文，持有 `Authentication` |
| `SecurityContextHolder` | 存放 `SecurityContext` 的 ThreadLocal |
| `GrantedAuthority` | 权限，字符串表示，如 `ROLE_ADMIN`、`user:read` |
| `UserDetails` | Spring Security 的用户模型（用户名、密码、权限、锁定状态） |
| `UserDetailsService` | 根据用户名加载 `UserDetails` |
| `AuthenticationManager` | 认证入口，协调多个 `AuthenticationProvider` |
| `PasswordEncoder` | 密码加密与校验 |

```java
// 在任意位置获取当前登录用户
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
boolean admin = auth.getAuthorities().stream()
        .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
```

> [!warning] 异步线程拿不到用户
> `SecurityContextHolder` 默认是 ThreadLocal，`@Async`、线程池、CompletableFuture 里拿不到。
> 需要手动传递，或配置 `DelegatingSecurityContextExecutor`。

## 1.3 认证流程（用户名密码）

```
UsernamePasswordAuthenticationFilter
  → AuthenticationManager
      → DaoAuthenticationProvider
          → UserDetailsService.loadUserByUsername()
          → PasswordEncoder.matches(原始密码, 数据库密文)
      → 认证成功：Authentication（含权限）
  → SecurityContextHolder 保存
  → SecurityContextPersistenceFilter 写入 Session（或返回 JWT）
```

---

# 二、过滤器链与核心对象

## 2.1 安全是一串过滤器

Spring Security 本质上是一组 Servlet Filter，按顺序执行：

```
SecurityContextHolderFilter
LogoutFilter
UsernamePasswordAuthenticationFilter        （表单登录）
BasicAuthenticationFilter                   （HTTP Basic）
BearerTokenAuthenticationFilter             （JWT）
ExceptionTranslationFilter                  （401/403 处理）
AuthorizationFilter                         （权限判断）
```

请求进来先经过这些过滤器，再到你的 Controller。

## 2.2 SecurityFilterChain

每个 `SecurityFilterChain` 匹配一组请求，按顺序匹配，**第一个匹配的生效**。

```java
@Bean
public SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}

@Bean
public SecurityFilterChain adminChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/admin/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().hasRole("ADMIN"));
    return http.build();
}
```

> [!tip] 多链场景
> 前后端分离 API、管理后台、开放接口可以拆成多条链，各自用不同的认证方式。
> 用 `@Order` 控制链的顺序。

## 2.3 默认行为

引入 `spring-boot-starter-security` 后，不做任何配置：

- 所有请求都需要认证。
- 表单登录页 `/login`。
- 控制台打印随机密码，用户名 `user`。
- CSRF 开启，POST 请求需要 token。
- 静态资源也被保护。

这对生产不够用，所以第一步永远是写 `SecurityFilterChain`。

---

# 三、最小可用配置

## 3.1 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<!-- 测试用 -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

## 3.2 基础配置（Security 7 Lambda DSL）

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())          // 纯 API 可关；有 Session 表单要开
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults());  // 入门先用 Basic
        return http.build();
    }

    @Bean
    public UserDetailsService users(PasswordEncoder encoder) {
        UserDetails admin = User.withUsername("admin")
                .password(encoder.encode("123456"))
                .roles("ADMIN")
                .build();
        UserDetails user = User.withUsername("user")
                .password(encoder.encode("123456"))
                .roles("USER")
                .build();
        return new InMemoryUserDetailsManager(admin, user);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

测试：

```bash
curl -u admin:123456 http://localhost:8080/api/admin/ping
```

## 3.3 自定义 UserDetailsService

真实项目从数据库加载：

```java
@Service
public class DbUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public DbUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) {
        UserEntity user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("用户不存在"));

        return User.withUsername(user.getUsername())
                .password(user.getPasswordHash())
                .roles(user.getRoles().toArray(String[]::new))
                .accountLocked(user.isLocked())
                .disabled(!user.isEnabled())
                .build();
    }
}
```

> [!warning] 不要泄露「用户不存在」
> 登录失败统一提示「用户名或密码错误」，避免攻击者枚举账号。

## 3.4 自定义登录页（了解）

```java
http.formLogin(form -> form
        .loginPage("/login")
        .loginProcessingUrl("/doLogin")
        .defaultSuccessUrl("/home")
        .failureUrl("/login?error"));
```

前后端分离项目一般不用表单登录，而是自己写 `/api/auth/login` 返回 JWT。

---

# 四、密码存储

## 4.1 绝对不要明文/MD5

| 算法 | 是否可用 | 说明 |
|---|---|---|
| 明文 | ❌ | 泄露即灾难 |
| MD5 / SHA-1 | ❌ | 已被破解，彩虹表 |
| SHA-256 + salt | ⚠️ | 可被 GPU 暴力破解 |
| **BCrypt** | ✅ | 自带盐、可调成本，默认推荐 |
| **Argon2** | ✅ | 更现代，内存硬 |
| PBKDF2 | ✅ | FIPS 合规场景 |

## 4.2 BCrypt

```java
PasswordEncoder encoder = new BCryptPasswordEncoder();
String hash = encoder.encode("123456");       // $2a$10$...
boolean ok = encoder.matches("123456", hash); // true
```

- 每次加密结果不同（随机盐）。
- 成本因子默认 10，越高越慢越安全；生产可调到 12（登录耗时约 100ms）。

## 4.3 DelegatingPasswordEncoder

```java
PasswordEncoder encoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();
```

密文带算法前缀：`{bcrypt}$2a$...`，方便以后升级算法（旧密码仍能校验）。

> [!tip] 迁移算法
> 用户登录成功时，用新算法重新加密并更新数据库，逐步迁移，不需要强制所有人改密码。

---

# 五、会话登录 vs 无状态 JWT

## 5.1 两种模式

| | Session（有状态） | JWT（无状态） |
|---|---|---|
| 凭证存哪 | 服务端 Session | 客户端保存 Token |
| 服务端存储 | 需要（内存/Redis） | 不需要（但吊销麻烦） |
| 水平扩展 | 需 Session 共享 | 天然支持 |
| 注销 | 删 Session 即可 | 需要黑名单/短过期 |
| CSRF | 需要防护 | 通常关闭 CSRF |
| 适合 | 传统 Web、管理后台 | 前后端分离、API、微服务 |

## 5.2 会话配置

```java
http.sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
        .maximumSessions(1)                       // 同一账号只能一个会话
        .maxSessionsPreventsLogin(false)          // 后登录踢掉前一个
        .sessionFixation().migrateSession());
```

集群用 Spring Session + Redis：

```xml
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-data-redis</artifactId>
</dependency>
```

```yaml
spring:
  session:
    store-type: redis
```

## 5.3 JWT 无状态配置

```java
http
    .csrf(csrf -> csrf.disable())
    .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/auth/**").permitAll()
        .anyRequest().authenticated())
    .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
```

> [!warning] 无状态 ≠ 更安全
> JWT 一旦泄露，在过期前都有效；注销/改密码无法立即失效（除非维护黑名单）。
> 所以 access token 要短（5～15 分钟），配合 refresh token 轮换。

---

# 六、JWT 实战

## 6.1 JWT 结构

```
header.payload.signature
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbiIsInJvbGVzIjpbIkFETUlOIl0sImV4cCI6MTcwMDAwMDAwMH0.xxxxx
```

| 部分 | 内容 | 是否加密 |
|---|---|---|
| Header | 算法、类型 | 否（Base64） |
| Payload | 声明（sub、exp、roles…） | 否（Base64，**不要放密码**） |
| Signature | 签名 | — |

> [!warning] JWT 不是加密
> Payload 谁都能解码。手机号、身份证、密码绝对不能放进去。

## 6.2 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

这个 starter 包含 `spring-security-oauth2-jose`（Nimbus JWT）。

## 6.3 签发 Token

```java
import org.springframework.security.oauth2.jwt.*;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.time.temporal.ChronoUnit;
import java.util.List;

@Service
public class TokenService {

    private final JwtEncoder encoder;

    public TokenService(JwtEncoder encoder) {
        this.encoder = encoder;
    }

    public String issue(String username, List<String> roles) {
        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer("demo")
                .issuedAt(now)
                .expiresAt(now.plus(15, ChronoUnit.MINUTES))
                .subject(username)
                .claim("roles", roles)
                .build();

        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

## 6.4 校验 Token

```java
@Configuration
public class JwtConfig {

    @Bean
    public JwtDecoder jwtDecoder(@Value("${app.jwt.secret}") String secret) {
        SecretKey key = new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
        return NimbusJwtDecoder.withSecretKey(key)
                .macAlgorithm(MacAlgorithm.HS256)
                .build();
    }

    @Bean
    public JwtEncoder jwtEncoder(@Value("${app.jwt.secret}") String secret) {
        SecretKey key = new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
        return NimbusJwtEncoder.withSecretKey(key).build();
    }

    // 把 JWT 里的 roles 转成 ROLE_ 权限
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter authorities = new JwtGrantedAuthoritiesConverter();
        authorities.setAuthoritiesClaimName("roles");
        authorities.setAuthorityPrefix("ROLE_");

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authorities);
        return converter;
    }
}
```

```yaml
app:
  jwt:
    secret: ${JWT_SECRET:请换成至少32字节的随机字符串}
```

> [!warning] 密钥要求
> HS256 密钥至少 256 位（32 字节）。不要写死在代码里，用环境变量/配置中心。
> 多服务共享密钥时，注意密钥轮换方案；更推荐 RS256（公钥验签、私钥签发）。

## 6.5 登录接口

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final TokenService tokenService;
    private final UserRepository userRepository;

    public AuthController(AuthenticationManager authenticationManager,
                          TokenService tokenService,
                          UserRepository userRepository) {
        this.authenticationManager = authenticationManager;
        this.tokenService = tokenService;
        this.userRepository = userRepository;
    }

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest request) {
        Authentication auth = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.username(), request.password()));

        List<String> roles = userRepository.findByUsername(request.username())
                .orElseThrow()
                .getRoles();

        return new TokenResponse(tokenService.issue(auth.getName(), roles), "Bearer", 900);
    }

    @GetMapping("/me")
    public Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
        return Map.of(
                "username", jwt.getSubject(),
                "roles", jwt.getClaimAsStringList("roles"));
    }
}
```

`AuthenticationManager` 的 Bean：

```java
@Bean
public AuthenticationManager authenticationManager(UserDetailsService userDetailsService,
                                                   PasswordEncoder passwordEncoder) {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(userDetailsService);
    provider.setPasswordEncoder(passwordEncoder);
    return new ProviderManager(provider);
}
```

> [!tip] 失败处理
> `BadCredentialsException` 不要直接抛给前端（会暴露细节），在全局异常处理里统一转成 401 + 「用户名或密码错误」。

## 6.6 请求携带 Token

```bash
curl -H "Authorization: Bearer eyJhbGciOi..." http://localhost:8080/api/auth/me
```

服务端 `BearerTokenAuthenticationFilter` 自动解析，认证成功后 Controller 可用 `@AuthenticationPrincipal Jwt`。

## 6.7 Refresh Token

Access Token 短（15 分钟），Refresh Token 长（7 天），刷新时轮换：

```
POST /api/auth/refresh  { "refreshToken": "..." }
  → 校验 refresh token
  → 签发新 access + 新 refresh
  → 旧 refresh 失效（存 Redis，记录 jti）
```

> [!warning] Refresh Token 存储
> 不要放 localStorage（XSS 可窃取）。放 `HttpOnly + Secure + SameSite` Cookie 更安全。
> 需要服务端保存 jti 以支持撤销。

## 6.8 RS256（非对称签名）

多服务场景更推荐：

```java
// 用私钥签发
RSAPrivateKey privateKey = ...;
JWK jwk = new RSAKey.Builder(publicKey).privateKey(privateKey).keyID("k1").build();
JwtEncoder encoder = new NimbusJwtEncoder(new ImmutableJWKSet<>(new JWKSet(jwk)));

// 其他服务只用公钥验签
JwtDecoder decoder = NimbusJwtDecoder.withPublicKey(publicKey).build();
```

优点：只有认证服务持有私钥，其他服务拿公钥即可验签。

---

# 七、授权规则与方法级安全

## 7.1 请求级授权

```java
http.authorizeHttpRequests(auth -> auth
    // 顺序很重要：先匹配先生效
    .requestMatchers("/api/auth/**", "/api/public/**").permitAll()
    .requestMatchers(HttpMethod.GET, "/api/articles/**").permitAll()
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .requestMatchers("/api/orders/**").hasAnyRole("USER", "ADMIN")
    .requestMatchers(HttpMethod.DELETE, "/api/**").hasAuthority("post:delete")
    .anyRequest().authenticated());
```

| 方法 | 含义 |
|---|---|
| `permitAll()` | 所有人（含未登录） |
| `authenticated()` | 登录即可 |
| `hasRole("ADMIN")` | 需要 `ROLE_ADMIN` 权限（自动加前缀） |
| `hasAnyRole("A","B")` | 任一角色 |
| `hasAuthority("user:read")` | 精确权限字符串 |
| `hasAnyAuthority(...)` | 任一权限 |
| `access(...)` | 自定义 SpEL |

> [!warning] hasRole 与 hasAuthority 的区别
> `hasRole("ADMIN")` 实际检查 `ROLE_ADMIN`；
> `hasAuthority("ROLE_ADMIN")` 才是精确匹配。
> 混用会出现「明明有角色却 403」。

## 7.2 方法级安全

```java
@Configuration
@EnableMethodSecurity          // 默认 prePostEnabled = true
public class MethodSecurityConfig { }
```

```java
@Service
public class OrderService {

    @PreAuthorize("hasRole('ADMIN')")
    public void delete(long id) { ... }

    @PreAuthorize("#userId == authentication.name or hasRole('ADMIN')")
    public Order getOrder(long orderId, String userId) { ... }

    @PostAuthorize("returnObject.owner == authentication.name")
    public Order find(long id) { ... }

    @PreFilter("filterObject.owner == authentication.name")
    public void batchUpdate(List<Order> orders) { ... }
}
```

| 注解 | 时机 |
|---|---|
| `@PreAuthorize` | 方法执行前 |
| `@PostAuthorize` | 方法执行后（能拿到返回值） |
| `@PreFilter` | 入参集合过滤 |
| `@PostFilter` | 返回值集合过滤 |

> [!warning] 方法级安全也靠代理
> 同类自调用、private 方法不生效；Controller 里直接调用 Service 的注解方法才有效。

## 7.3 权限模型怎么设计

| 模型 | 说明 | 适用 |
|---|---|---|
| RBAC | 用户 → 角色 → 权限 | 大多数后台系统 |
| ABAC | 基于属性（部门、等级、时间） | 复杂数据权限 |
| ReBAC | 基于关系（文档 owner、团队成员） | 协作类应用 |

```java
// RBAC 简化实现
public record LoginUser(long id, String username, Set<String> roles, Set<String> permissions) { }
```

> [!tip] 权限码命名
> 用「资源:动作」：`order:read`、`order:write`、`user:delete`。
> 角色是权限的集合，判断时优先判权限而不是角色，扩展性更好。

---

# 八、CSRF、CORS 与安全响应头

## 8.1 CSRF

CSRF（跨站请求伪造）：攻击者诱导已登录用户向你的站点发请求（携带 Cookie），利用会话干坏事。

- **Session + Cookie 模式必须防**（默认开启）。
- **纯 JWT + Authorization Header 模式可以关**（浏览器不会自动带 Header）。

```java
// 关闭（仅无状态 API）
http.csrf(csrf -> csrf.disable());

// 前后端分离但用 Cookie：用 CookieCsrfTokenRepository
http.csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .ignoringRequestMatchers("/api/auth/login"));
```

## 8.2 CORS

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);
    config.setMaxAge(3600L);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

```java
http.cors(Customizer.withDefaults());
```

> [!warning] 预检请求 401
> 浏览器先发 `OPTIONS` 预检，如果被安全链拦截返回 401，浏览器就不会发真实请求。
> 确保 `OPTIONS` 放行（`cors()` 通常会自动处理，但自定义 Filter 时容易踩）。

## 8.3 安全响应头

Spring Security 默认加：

| 响应头 | 作用 |
|---|---|
| `X-Content-Type-Options: nosniff` | 禁止 MIME 嗅探 |
| `X-Frame-Options: DENY` | 防点击劫持 |
| `Cache-Control: no-cache` | 敏感响应不缓存 |
| `Strict-Transport-Security` | 强制 HTTPS（仅 HTTPS 下） |
| `Content-Security-Policy` | 防 XSS（需按需配置） |

```java
http.headers(headers -> headers
        .frameOptions(frame -> frame.deny())
        .contentSecurityPolicy(csp -> csp.policyDirectives("default-src 'self'")));
```

## 8.4 其他 Web 安全

| 攻击 | 防护 |
|---|---|
| SQL 注入 | PreparedStatement / MyBatis `#{}` |
| XSS | 输出转义、CSP、避免 `innerHTML` |
| CSRF | Token / SameSite Cookie |
| SSRF | 校验外部 URL、禁止内网地址 |
| 越权 | 每次操作校验资源归属 |
| 暴力破解 | 登录限流、验证码、锁定 |
| 敏感信息泄露 | 日志脱敏、错误信息不返回堆栈 |
| 反序列化 | 不反序列化不可信数据 |

---

# 九、OAuth2 与第三方登录

## 9.1 角色

| 角色 | 说明 |
|---|---|
| Resource Owner | 用户 |
| Client | 你的应用 |
| Authorization Server | 授权服务器（GitHub、Google、Keycloak） |
| Resource Server | 提供数据的服务（你的 API） |

## 9.2 OAuth2 登录（第三方登录）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user
```

```java
http.oauth2Login(Customizer.withDefaults());
```

流程：跳转 GitHub → 用户授权 → 回调 `login/oauth2/code/github` → 换取 access token → 获取用户信息 → 建立本地会话。

## 9.3 资源服务器（校验第三方 JWT）

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
```

```java
http.oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
```

Spring 会自动拉取 JWKS 公钥验签，校验 `iss`、`exp`。

## 9.4 OIDC

OAuth2 只解决「授权」，OIDC 在其上加了「认证」层，返回 `id_token`（JWT），包含用户身份。

> [!tip] 什么时候用
> 企业内部用 Keycloak/Okta/Auth0；面向 C 端接微信/Google 登录；自建用户体系用 Session 或自签 JWT 即可。

---

# 十、测试安全

## 10.1 @WithMockUser

```java
@WebMvcTest(AdminController.class)
class AdminControllerTest {

    @Autowired MockMvc mockMvc;

    @Test
    @WithMockUser(username = "admin", roles = "ADMIN")
    void admin_can_access() throws Exception {
        mockMvc.perform(get("/api/admin/ping"))
                .andExpect(status().isOk());
    }

    @Test
    void anonymous_gets_401() throws Exception {
        mockMvc.perform(get("/api/admin/ping"))
                .andExpect(status().isUnauthorized());
    }
}
```

## 10.2 JWT 测试

```java
@Test
void with_jwt() throws Exception {
    mockMvc.perform(get("/api/auth/me")
            .with(jwt().jwt(j -> j.subject("admin").claim("roles", List.of("ADMIN")))))
            .andExpect(status().isOk());
}
```

需要 `spring-security-test`。

## 10.3 测试原则

- 认证失败 → 401；已登录但无权限 → 403。
- 每个受保护接口至少测：匿名、普通用户、管理员。
- 不要为了测试方便把安全全关掉（`permitAll`），否则线上出事。

---

# 十一、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | `hasRole("ADMIN")` 与 `hasAuthority("ADMIN")` 混用 | 403 | 统一用 ROLE_ 前缀或统一权限码 |
| 2 | 规则顺序写反 | `anyRequest` 在前，后面规则失效 | 具体规则放前面 |
| 3 | CSRF 没关 | POST 403 | 无状态 API 关闭，Session 模式保留 |
| 4 | CORS 预检 401 | 浏览器报跨域 | 放行 OPTIONS / 配 `cors()` |
| 5 | JWT 密钥太短 | 启动/验签报错 | 至少 32 字节 |
| 6 | JWT 放 localStorage | XSS 可窃取 | HttpOnly Cookie 或内存 + 刷新 |
| 7 | Token 过期没处理 | 用户突然被踢 | 前端拦截 401 自动刷新 |
| 8 | 注销没实现 | Token 仍有效 | 黑名单/短过期/refresh 撤销 |
| 9 | 方法级安全自调用 | 权限不生效 | 走代理 |
| 10 | 只在前端隐藏按钮 | 越权 | 后端必须校验 |
| 11 | 密码明文/MD5 | 泄露 | BCrypt/Argon2 |
| 12 | 登录错误提示太详细 | 账号枚举 | 统一提示 |
| 13 | Actuator 全开 | 信息泄露 | 只开 health，加鉴权 |
| 14 | 异常堆栈返回前端 | 泄露内部结构 | 统一 500 文案 |
| 15 | 忘记 `@EnableMethodSecurity` | `@PreAuthorize` 不生效 | 加注解 |
| 16 | 多 SecurityFilterChain 顺序乱 | 请求走错链 | `@Order` + `securityMatcher` |
| 17 | Session 固定攻击 | 登录后 Session 未变 | `sessionFixation().migrateSession()` |
| 18 | 密码校验用 `equals` | 时序攻击 | 用 `PasswordEncoder.matches` |

---

# 十二、安全上线检查表

- [ ] 全站 HTTPS，HSTS 开启
- [ ] 密码用 BCrypt/Argon2，成本因子足够
- [ ] 登录失败限流/锁定，错误信息统一
- [ ] 所有接口默认 `authenticated()`，白名单最小化
- [ ] 每个写操作校验资源归属（防越权）
- [ ] JWT 密钥走环境变量，定期轮换
- [ ] Access Token 短过期 + Refresh 轮换
- [ ] CSRF 策略与认证方式匹配
- [ ] CORS 白名单，不用 `*` + credentials
- [ ] 安全响应头开启
- [ ] 日志脱敏（密码、token、手机号）
- [ ] 依赖漏洞扫描（OWASP Dependency-Check）
- [ ] Actuator 端点最小暴露 + 鉴权
- [ ] 错误页面不返回堆栈
- [ ] 定期渗透测试/代码审计

> [!success] 最后
> Spring Security 的学习曲线陡，但核心就三件事：**认证（谁）、授权（能干啥）、过滤器链（在哪生效）**。
> 先把 Session 模式跑通，再换 JWT；先把 RBAC 做好，再谈 OAuth2。
