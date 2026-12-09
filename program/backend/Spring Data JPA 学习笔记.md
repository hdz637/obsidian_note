> [!info] 基于 **Spring Data JPA 4.x + Hibernate 7 + Spring Boot 4.2 + Java 21**
> JPA 是规范，Hibernate 是实现，Spring Data JPA 是「不用写 DAO 实现」的封装。
> 前置：[[Java 学习笔记]]、[[SpringBoot 学习笔记]]、[[Spring Framework 学习笔记]]。
> 如果团队用 MyBatis，可对照 [[MyBatis 学习笔记]] 看两者取舍。

**目录**

- [[#一、JPA、Hibernate、Spring Data JPA]]
- [[#二、快速上手]]
- [[#三、实体映射]]
- [[#四、Repository 与查询]]
- [[#五、关联关系]]
- [[#六、持久化上下文]]
- [[#七、N+1 与性能优化]]
- [[#八、事务与锁]]
- [[#九、审计、分页与投影]]
- [[#十、表结构管理]]
- [[#十一、测试]]
- [[#十二、常见坑清单]]
- [[#十三、最佳实践]]

---

# 一、JPA、Hibernate、Spring Data JPA

## 1.1 三者关系

| 名词 | 是什么 |
|---|---|
| **JPA** | Jakarta Persistence API，**规范**（一堆接口和注解） |
| **Hibernate** | JPA 的**实现**（最流行），负责生成 SQL、管理缓存 |
| **Spring Data JPA** | 在 JPA 之上再封装：写个接口就有 CRUD，不用写实现类 |

```
你的代码 → Spring Data JPA（Repository 接口）
            → JPA（EntityManager 规范）
              → Hibernate（生成 SQL）
                → JDBC → 数据库
```

## 1.2 和 MyBatis 的取舍

| 维度 | JPA / Hibernate | MyBatis |
|---|---|---|
| SQL 控制 | 框架生成，可插手 | 自己写 |
| 单表 CRUD | 极快（几乎不用写） | 要写 SQL/XML |
| 复杂查询 | 麻烦（JPQL/Criteria） | 灵活 |
| 学习曲线 | 陡（持久化上下文、懒加载） | 平缓 |
| 适合 | 领域模型、对象关系复杂 | 复杂 SQL、报表、国内业务系统 |

> [!tip] 不要站队
> 一个项目可以同时用：核心域用 JPA，复杂查询用 MyBatis/JdbcTemplate。
> 但团队要统一规范，别两套混着写同一个表。

---

# 二、快速上手

## 2.1 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

`spring-boot-starter-data-jpa` 已包含 Hibernate、Spring Data JPA、JDBC、连接池。

## 2.2 配置

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: ${DB_PASSWORD:123456}
  jpa:
    hibernate:
      ddl-auto: validate          # 生产用 validate/none
    open-in-view: false           # 关闭 OSIV，避免视图层触发 SQL
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        jdbc:
          time_zone: Asia/Shanghai
```

## 2.3 实体

```java
package com.example.demo.domain;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    private Integer age;

    @Enumerated(EnumType.STRING)
    @Column(length = 20)
    private UserStatus status;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    protected User() { }   // JPA 需要无参构造器

    public User(String username, String passwordHash) {
        this.username = username;
        this.passwordHash = passwordHash;
        this.status = UserStatus.ACTIVE;
        this.createdAt = LocalDateTime.now();
    }

    // getter / setter 省略
}
```

```java
public enum UserStatus { ACTIVE, LOCKED, DISABLED }
```

## 2.4 Repository

```java
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByUsername(String username);

    boolean existsByUsername(String username);

    List<User> findByAgeGreaterThanOrderByAgeDesc(int age);
}
```

## 2.5 Service

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Transactional
    public User register(String username, String rawPassword, PasswordEncoder encoder) {
        if (userRepository.existsByUsername(username)) {
            throw new BizException("USER_EXISTS", "用户名已存在");
        }
        return userRepository.save(new User(username, encoder.encode(rawPassword)));
    }

    @Transactional(readOnly = true)
    public User get(long id) {
        return userRepository.findById(id)
                .orElseThrow(() -> new NotFoundException("用户不存在: " + id));
    }
}
```

## 2.6 启动类

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

Spring Data 会自动扫描启动类包下的 Repository 接口，不需要 `@MapperScan`。

---

# 三、实体映射

## 3.1 基本注解

| 注解 | 作用 |
|---|---|
| `@Entity` | 声明为实体 |
| `@Table(name=...)` | 指定表名、索引、唯一约束 |
| `@Id` | 主键 |
| `@GeneratedValue` | 主键生成策略 |
| `@Column` | 列名、长度、非空、唯一 |
| `@Transient` | 不映射到数据库 |
| `@Enumerated` | 枚举存储方式 |
| `@Lob` | 大字段（TEXT/BLOB） |
| `@Embedded` / `@Embeddable` | 嵌入值对象 |
| `@Version` | 乐观锁版本号 |

## 3.2 主键策略

| 策略 | 说明 | 数据库 |
|---|---|---|
| `IDENTITY` | 数据库自增 | MySQL、PostgreSQL |
| `SEQUENCE` | 序列 | Oracle、PostgreSQL |
| `TABLE` | 单独表维护 | 不推荐 |
| `UUID` | 应用生成 UUID | 分布式 |

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;

// UUID
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

> [!warning] IDENTITY 不适合批量插入
> Hibernate 无法合并 INSERT，`saveAll` 会一条条发；大批量导入用 JDBC 批处理或 `SEQUENCE`。

## 3.3 列映射

```java
@Column(name = "user_name", nullable = false, length = 50, unique = true)
private String userName;

@Column(precision = 12, scale = 2)
private BigDecimal amount;

@Column(columnDefinition = "TEXT")
private String content;

@Column(name = "is_deleted")
private boolean deleted;
```

- `insertable = false, updatable = false`：只读列（如数据库默认值、计算列）。
- `@CreationTimestamp` / `@UpdateTimestamp`（Hibernate 专有）可自动填时间。

## 3.4 枚举

```java
@Enumerated(EnumType.STRING)   // 存字符串，推荐
private UserStatus status;

@Enumerated(EnumType.ORDINAL)  // 存序号，不推荐（顺序一变数据错）
private UserStatus status;
```

> [!warning] 不要用 ORDINAL
> 以后在枚举中间加一个值，历史数据的含义就全变了。统一用 STRING 或自定义 Converter。

## 3.5 日期时间

```java
private LocalDate birthday;        // DATE
private LocalDateTime createdAt;   // DATETIME/TIMESTAMP
private Instant createdAtUtc;      // 带时区语义
```

- 新项目用 `java.time`，不要用 `java.util.Date`。
- 数据库、JVM、连接串的时区要统一（建议 `Asia/Shanghai` 或全 UTC）。

## 3.6 值对象

```java
@Embeddable
public record Address(String province, String city, String detail) { }

@Entity
public class Order {
    @Embedded
    private Address address;
}
```

`record` 做 `@Embeddable` 需要 Hibernate 6.2+；不确定时用普通类 + getter/setter。

## 3.7 逻辑删除

JPA 没有内置逻辑删除，常见做法：

```java
@Column(nullable = false)
private boolean deleted = false;

@Where(clause = "deleted = false")   // Hibernate 专有，查询自动过滤
```

或者用 Spring Data 的 `@SQLDelete` / `@SQLRestriction`（Hibernate 6.3+）：

```java
@SQLDelete(sql = "update users set deleted = true where id = ?")
@SQLRestriction("deleted = false")
```

> [!warning] 逻辑删除的坑
> 唯一索引会把「已删除」的数据也算进去，导致无法重新注册同名用户。
> 方案：唯一索引加 `deleted` 列，或用时间戳/ID 拼接。

---

# 四、Repository 与查询

## 4.1 JpaRepository 自带方法

| 方法 | 说明 |
|---|---|
| `save(entity)` | 新增或更新（按 id 判断） |
| `saveAll(list)` | 批量保存 |
| `findById(id)` | 按主键查，返回 Optional |
| `getReferenceById(id)` | 返回代理，懒加载（不查库） |
| `findAll()` | 查全部 |
| `findAll(Sort)` | 排序 |
| `findAll(Pageable)` | 分页 |
| `count()` | 总数 |
| `existsById(id)` | 是否存在 |
| `deleteById(id)` | 按主键删 |
| `delete(entity)` | 删除实体 |
| `flush()` | 立即刷库 |

## 4.2 方法名派生查询

```java
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByUsername(String username);

    List<User> findByAgeGreaterThan(int age);

    List<User> findByUsernameContainingAndAgeLessThan(String keyword, int age);

    long countByStatus(UserStatus status);

    boolean existsByEmail(String email);

    void deleteByStatus(UserStatus status);
}
```

关键字：

| 关键字 | 示例 | 含义 |
|---|---|---|
| `And` / `Or` | `findByNameAndAge` | 与/或 |
| `Is` / `Equals` | `findByName` | 等于 |
| `Containing` | `findByNameContaining` | like %x% |
| `StartingWith` / `EndingWith` | | 前缀/后缀 |
| `GreaterThan` / `LessThan` | | 大于/小于 |
| `Between` | | 区间 |
| `In` | `findByIdIn(List<Long>)` | in |
| `IsNull` / `IsNotNull` | | 空判断 |
| `OrderBy` | `findByAgeOrderByIdDesc` | 排序 |
| `Top` / `First` | `findTop10By...` | 限制条数 |

> [!warning] 方法名不要过长
> 超过 3 个条件就该用 `@Query` 或 Specification，方法名可读性会崩。

## 4.3 @Query（JPQL）

```java
@Query("select u from User u where u.age >= :minAge and u.status = :status")
List<User> findActiveUsers(@Param("minAge") int minAge, @Param("status") UserStatus status);

@Query("select u from User u where u.username like %:keyword%")
List<User> search(@Param("keyword") String keyword);

@Modifying
@Query("update User u set u.status = :status where u.id in :ids")
int updateStatus(@Param("ids") List<Long> ids, @Param("status") UserStatus status);
```

- JPQL 操作的是**实体和属性**，不是表名和列名。
- 更新/删除必须加 `@Modifying`，并放在事务里。
- `@Modifying(clearAutomatically = true)` 执行后清持久化上下文，避免读到旧对象。

## 4.4 原生 SQL

```java
@Query(value = "select * from users where age > ?1", nativeQuery = true)
List<User> findOlderThan(int age);
```

> [!warning] 原生 SQL 不可移植
> 表名/列名/方言绑死数据库；分页、排序要自己处理。

## 4.5 分页与排序

```java
Pageable pageable = PageRequest.of(0, 20, Sort.by("id").descending());
Page<User> page = userRepository.findAll(pageable);

page.getContent();       // 当前页数据
page.getTotalElements(); // 总数
page.getTotalPages();    // 总页数
page.hasNext();          // 是否有下一页
```

- `Page` 会额外执行 count 查询。
- 不需要总数时用 `Slice`，只查 `size + 1` 条判断有没有下一页。
- 深翻页仍然慢，考虑游标（`id > lastId`）。

## 4.6 投影（只查部分字段）

```java
// 接口投影
public interface UserNameOnly {
    String getUsername();
}

List<UserNameOnly> findByStatus(UserStatus status);

// 构造器投影（推荐，DTO 明确）
@Query("select new com.example.dto.UserDto(u.id, u.username) from User u where u.status = :status")
List<UserDto> findDtoByStatus(@Param("status") UserStatus status);

public record UserDto(Long id, String username) { }
```

> [!tip] 列表接口不要返回实体
> 实体字段多、关联多，序列化时容易触发懒加载和 N+1；用 DTO 投影最稳。

## 4.7 Specification（动态条件）

```java
public interface UserRepository extends JpaRepository<User, Long>,
        JpaSpecificationExecutor<User> { }
```

```java
Specification<User> spec = Specification.where(null);

if (keyword != null) {
    spec = spec.and((root, query, cb) ->
            cb.like(root.get("username"), "%" + keyword + "%"));
}
if (minAge != null) {
    spec = spec.and((root, query, cb) ->
            cb.greaterThanOrEqualTo(root.get("age"), minAge));
}

Page<User> page = userRepository.findAll(spec, pageable);
```

适合条件多、动态组合的查询；复杂 SQL 仍建议 MyBatis。

---

# 五、关联关系

## 5.1 多对一（最常见）

```java
@Entity
public class Order {

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
}
```

- `@JoinColumn` 指定外键列。
- 默认 `ManyToOne` 是 EAGER，**建议改成 LAZY**。

## 5.2 一对多

```java
@Entity
public class User {

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();

    public void addOrder(Order order) {
        orders.add(order);
        order.setUser(this);
    }

    public void removeOrder(Order order) {
        orders.remove(order);
        order.setUser(null);
    }
}
```

- `mappedBy` 指向「多」方的字段，表示由对方维护外键。
- `cascade = ALL`：保存/删除用户时级联订单。
- `orphanRemoval = true`：从集合移除的订单会被删除。

> [!warning] 双向关系要维护两边
> 只 `user.getOrders().add(order)` 而不 `order.setUser(user)`，外键可能是 null。
> 封装 `addOrder` / `removeOrder` 方法，别让调用方手动维护。

## 5.3 一对一

```java
@Entity
public class User {
    @OneToOne(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private UserProfile profile;
}

@Entity
public class UserProfile {
    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", unique = true)
    private User user;
}
```

## 5.4 多对多

```java
@Entity
public class User {
    @ManyToMany
    @JoinTable(
        name = "user_role",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id"))
    private Set<Role> roles = new HashSet<>();
}
```

> [!warning] 多对多尽量少用
> 中间表如果有额外字段（创建时间、操作人），就应该建一个显式实体（`UserRole`），用两个多对一替代。

## 5.5 级联与孤儿删除

| 级联类型 | 含义 |
|---|---|
| `PERSIST` | 保存父时保存子 |
| `MERGE` | 合并父时合并子 |
| `REMOVE` | 删除父时删除子 |
| `REFRESH` | 刷新父时刷新子 |
| `DETACH` | 分离父时分离子 |
| `ALL` | 以上全部 |

> [!warning] 级联 REMOVE 很危险
> 删一个用户可能级联删掉所有订单。只对「强归属」关系用（订单 → 订单项），不要对「引用」关系用（订单 → 用户）。

## 5.6 抓取策略

| 策略 | 说明 |
|---|---|
| `LAZY` | 用到才查（推荐） |
| `EAGER` | 查询主实体时一起查（容易 N+1/笛卡尔积） |

`@ManyToOne` / `@OneToOne` 默认 EAGER，`@OneToMany` / `@ManyToMany` 默认 LAZY。
**手动把能改的都改成 LAZY**，需要时用 `join fetch` / `@EntityGraph` 精确加载。

---

# 六、持久化上下文

## 6.1 EntityManager 与持久化上下文

- `EntityManager` 是 JPA 的操作入口。
- **持久化上下文（Persistence Context）** 是一级缓存，存放当前事务中加载的实体。
- 同一事务中，同一个 id 查两次，只发一条 SQL，返回同一个对象。

```java
@Transactional
public void demo(Long id) {
    User u1 = userRepository.findById(id).orElseThrow();
    User u2 = userRepository.findById(id).orElseThrow();
    System.out.println(u1 == u2);   // true，同一个对象
}
```

## 6.2 实体状态

| 状态 | 说明 |
|---|---|
| New / Transient | 刚 new，没被管理 |
| Managed / Persistent | 在持久化上下文中，改动会自动同步 |
| Detached | 上下文关闭后，不再被管理 |
| Removed | 标记删除，flush 时执行 |

## 6.3 脏检查（Dirty Checking）

```java
@Transactional
public void rename(Long id, String newName) {
    User user = userRepository.findById(id).orElseThrow();
    user.setUsername(newName);     // 不需要 save！
}   // 事务提交时自动 update
```

这是 JPA 和 MyBatis 最大的区别：**托管实体的修改会自动落库**。

> [!warning] 不要在事务外改实体
> 事务结束、实体变 detached 后，再 set 不会同步，必须 `save`/`merge`。

## 6.4 save、flush、merge

| 方法 | 行为 |
|---|---|
| `save` | id 为空 → persist；否则 → merge |
| `saveAndFlush` | 保存并立即发 SQL（仍在事务内） |
| `flush` | 把上下文改动同步到数据库（不提交） |
| `getReferenceById` | 拿代理，用到才查（适合只设外键） |

> [!warning] save 不是「立即执行 SQL」
> 默认在事务提交时才 flush。想在事务中途拿自增 id，用 `saveAndFlush`（但注意性能）。

## 6.5 懒加载与 LazyInitializationException

```java
@Transactional(readOnly = true)
public UserDto get(Long id) {
    User user = userRepository.findById(id).orElseThrow();
    // 在事务内访问懒加载字段
    int orderCount = user.getOrders().size();
    return new UserDto(user.getId(), user.getUsername(), orderCount);
}
```

如果事务结束再访问 `user.getOrders()`：

```
org.hibernate.LazyInitializationException: could not initialize proxy - no Session
```

解决：

1. 在事务内取完需要的数据（推荐）。
2. `join fetch` / `@EntityGraph` 一次查出来。
3. 设置 `open-in-view=true`（不推荐，掩盖问题）。

## 6.6 一级缓存与批量操作

```java
@Transactional
public void batch() {
    for (int i = 0; i < 10000; i++) {
        userRepository.save(new User("u" + i, "pwd"));
        if (i % 500 == 0) {
            userRepository.flush();
            entityManager.clear();   // 清一级缓存，避免 OOM
        }
    }
}
```

大批量写要定期 `flush + clear`，否则持久化上下文会越来越大。

---

# 七、N+1 与性能优化

## 7.1 什么是 N+1

```java
List<Order> orders = orderRepository.findAll();   // 1 条 SQL
for (Order o : orders) {
    System.out.println(o.getUser().getUsername()); // 每个订单再查一次用户 → N 条
}
```

1 + N 次查询，数据量大时直接把数据库打挂。

## 7.2 解决方式

### join fetch

```java
@Query("select o from Order o join fetch o.user where o.status = :status")
List<Order> findWithUser(@Param("status") OrderStatus status);
```

### @EntityGraph

```java
@EntityGraph(attributePaths = {"user"})
List<Order> findByStatus(OrderStatus status);
```

### 批量抓取

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

一次查 100 个关联，把 N 降到 N/100。

### DTO 投影

```java
@Query("""
        select new com.example.dto.OrderDto(o.id, o.orderNo, u.username)
        from Order o join o.user u
        where o.status = :status
        """)
List<OrderDto> findDto(@Param("status") OrderStatus status);
```

> [!tip] 列表接口首选 DTO 投影
> 只查需要字段，天然避免懒加载和 N+1。

## 7.3 join fetch 与分页的坑

```java
// ⚠️ 一对多 join fetch + 分页：Hibernate 可能在内存里分页
@Query("select u from User u join fetch u.orders")
Page<User> findAllWithOrders(Pageable pageable);
```

Hibernate 6 会警告 `firstResult/maxResults specified with collection fetch; applying in memory`。

解决：

1. 先分页查主表 id，再按 id 查关联（两次查询）。
2. 用 `@EntityGraph` + `Page`（一对多仍可能有问题）。
3. 用 DTO 投影 + 单独查关联。

## 7.4 只读查询优化

```java
@Transactional(readOnly = true)
public List<UserDto> list() { ... }
```

- Hibernate 不执行脏检查、不保存快照。
- 配合 DTO 投影，减少内存和 SQL。

## 7.5 批量插入

- `IDENTITY` 主键会禁用 JDBC 批量。
- 需要批量时用 `SEQUENCE`，或 `JdbcTemplate.batchUpdate`。
- `saveAll` 不等于批量，仍可能一条条 insert。

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
```

## 7.6 查询计划与慢 SQL

- 开 `show-sql` + `format_sql` 只是看 SQL，不看性能。
- 用 `explain` 看索引。
- 接 Micrometer + Prometheus 监控慢查询。
- 用 `p6spy` 打印真实执行 SQL（含参数）。

---

# 八、事务与锁

## 8.1 @Transactional

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);
        stockRepository.decrease(order.getProductId(), order.getQuantity());
    }
}
```

规则与 Spring 事务一致（见 [[Spring Framework 学习笔记#五、事务管理]]）：

- public 方法、走代理、RuntimeException 才回滚。
- 同类自调用失效。
- 只读查询加 `readOnly = true`。

## 8.2 乐观锁

```java
@Entity
public class Product {
    @Version
    private Integer version;
}
```

```java
@Transactional
public void decrease(Long id, int qty) {
    Product p = productRepository.findById(id).orElseThrow();
    if (p.getStock() < qty) throw new BizException("库存不足");
    p.setStock(p.getStock() - qty);
    // 提交时 update ... where id=? and version=?
    // 版本不一致抛 OptimisticLockException
}
```

适合读多写少、冲突少的场景。

## 8.3 悲观锁

```java
public interface ProductRepository extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select p from Product p where p.id = :id")
    Optional<Product> findByIdForUpdate(@Param("id") Long id);
}
```

对应 `select ... for update`，适合秒杀、库存扣减等强竞争场景。

> [!warning] 锁的粒度与顺序
> 悲观锁会阻塞其他事务，事务要短；多行加锁要固定顺序，避免死锁。

## 8.4 事务传播

与 Spring 一致，常用：

- `REQUIRED`：默认，加入当前事务。
- `REQUIRES_NEW`：独立事务（记日志）。
- `NESTED`：保存点。

---

# 九、审计、分页与投影

## 9.1 审计字段

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {

    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext())
                .map(SecurityContext::getAuthentication)
                .map(Authentication::getName);
    }
}
```

```java
@EntityListeners(AuditingEntityListener.class)
@Entity
public class Order {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

## 9.2 分页封装

```java
public record PageResult<T>(List<T> records, long total, int page, int size) {
    public static <T> PageResult<T> of(Page<T> page) {
        return new PageResult<>(page.getContent(), page.getTotalElements(),
                page.getNumber() + 1, page.getSize());
    }
}
```

> [!tip] 页码从 1 开始
> Spring Data 的 `PageRequest.of` 从 0 开始；前端一般从 1 开始，转换时注意 `-1`。

## 9.3 投影的三种写法

```java
// 1. 接口投影
interface NameOnly { String getUsername(); }

// 2. 构造器投影（JPQL new）
@Query("select new com.example.dto.UserDto(u.id, u.username) from User u")
List<UserDto> findDtos();

// 3. 动态投影（泛型）
<T> List<T> findByStatus(UserStatus status, Class<T> type);
```

---

# 十、表结构管理

## 10.1 ddl-auto 的取值

| 值 | 行为 | 环境 |
|---|---|---|
| `none` | 什么都不做 | 生产（推荐） |
| `validate` | 启动校验表结构 | 生产（推荐） |
| `update` | 自动加列/表（不删） | 仅开发 |
| `create` | 每次删表重建 | 测试 |
| `create-drop` | 启动建、关闭删 | 单元测试 |

> [!warning] 生产禁用 update
> 它不会删列、不会改类型，久而久之表和实体不一致；更危险的是误加索引/列锁表。
> 用 **Flyway / Liquibase** 管理迁移脚本。

## 10.2 Flyway

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-mysql</artifactId>
</dependency>
```

```
src/main/resources/db/migration/
├── V1__create_users.sql
├── V2__add_email.sql
└── V3__create_orders.sql
```

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
```

规则：脚本一旦执行过**不要修改**，只能新增版本。

## 10.3 索引与约束

```java
@Table(name = "orders", indexes = {
        @Index(name = "idx_order_user", columnList = "user_id"),
        @Index(name = "idx_order_status_created", columnList = "status, created_at")
}, uniqueConstraints = {
        @UniqueConstraint(name = "uk_order_no", columnNames = "order_no")
})
```

> [!tip] 联合索引顺序
> `(status, created_at)` 能支持「按状态查 + 按时间排序」；顺序反了可能用不上。

---

# 十一、测试

## 11.1 @DataJpaTest

```java
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;

@DataJpaTest
class UserRepositoryTest {

    @Autowired UserRepository userRepository;

    @Test
    void find_by_username() {
        userRepository.save(new User("alice", "hash"));
        assertThat(userRepository.findByUsername("alice")).isPresent();
    }
}
```

- 只加载 JPA + 数据源，默认回滚。
- 默认用嵌入式数据库；连真实 MySQL 加 `@AutoConfigureTestDatabase(replace = Replace.NONE)`。
- Boot 4 的包名是 `org.springframework.boot.data.jpa.test.autoconfigure`。

## 11.2 Testcontainers

```java
@Testcontainers
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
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

## 11.3 测试数据准备

- 每个测试自己造数据，不依赖顺序。
- 用 `@Sql` 执行初始化脚本。
- 复杂场景用 `@SpringBootTest` + `@Transactional`。

---

# 十二、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | 实体没有无参构造器 | 启动/查询报错 | 加 `protected` 无参构造 |
| 2 | `@ManyToOne` 默认 EAGER | 查列表带出一堆关联 | 改 LAZY |
| 3 | 事务外访问懒加载 | `LazyInitializationException` | 事务内取完 / join fetch |
| 4 | N+1 | 列表慢、SQL 暴多 | EntityGraph / join fetch / 批量 |
| 5 | `join fetch` + 分页 | 内存分页警告 | 先查 id 再查关联 |
| 6 | 双向关系只维护一边 | 外键 null | 封装 add/remove |
| 7 | `toString` 打印关联 | 栈溢出/触发懒加载 | 排除关联字段 |
| 8 | `equals/hashCode` 用 id | 新建实体 id 为 null 出错 | 用业务唯一键或固定实现 |
| 9 | 级联 REMOVE 滥用 | 误删大量数据 | 只对强归属关系用 |
| 10 | `ddl-auto=update` 上生产 | 表结构失控 | Flyway/Liquibase |
| 11 | `open-in-view=true` | 视图层触发 SQL、连接占用 | 设 false |
| 12 | 直接返回 Entity | 泄露字段/懒加载 | DTO 投影 |
| 13 | `save` 后立刻查不到 | 未 flush/事务隔离 | `saveAndFlush` 或同事务查询 |
| 14 | 批量插入很慢 | IDENTITY 禁用批处理 | SEQUENCE / JDBC batch |
| 15 | 枚举 ORDINAL | 顺序变化数据错 | STRING |
| 16 | 时间差 8 小时 | 时区不一致 | 统一时区/jdbc.time_zone |
| 17 | 逻辑删除 + 唯一索引 | 无法重复注册 | 唯一索引带 deleted |
| 18 | `@Transactional` 自调用 | 事务不生效 | 拆类/代理 |
| 19 | 大事务 | 锁等待、连接耗尽 | 缩小事务范围 |
| 20 | 用 `findAll()` 再内存过滤 | OOM | 数据库分页/条件查询 |

## 12.1 LazyInitializationException 排查

1. 异常发生在事务外（Controller 序列化时最常见）。
2. 确认方法上有 `@Transactional`，且是代理调用。
3. 用 `join fetch` / `@EntityGraph` 一次取全。
4. 不要用 `open-in-view=true` 掩盖。

---

# 十三、最佳实践

1. **实体只做持久化**，业务逻辑放 Service/Domain 方法。
2. **Controller 返回 DTO**，不返回 Entity。
3. **关联默认 LAZY**，按需 join fetch。
4. **列表查询用投影**，只查需要的列。
5. **分页查询别 join fetch 集合**。
6. **写操作加 `@Transactional`**，查询加 `readOnly = true`。
7. **生产用 `validate` + Flyway**，不用 `update`。
8. **给外键、查询条件、排序字段建索引**。
9. **批量操作分批 + flush/clear**。
10. **乐观锁优先**，强竞争再用悲观锁。
11. **不要在实体里写 `toString` 打印关联**。
12. **测试用 Testcontainers**，别用生产库。

> [!success] 最后
> JPA 的难点不是注解，而是**持久化上下文 + 懒加载 + N+1**。
> 把这三件事搞明白，JPA 就会从「黑盒」变成「顺手的工具」。
