> [!info] 基于 **MyBatis 3.6 + MyBatis-Spring-Boot-Starter 4.1 + Spring Boot 4.2 + Java 21**
> 面向刚学完 Java、准备做后端的初学者。示例以 MySQL 为主，快速上手部分用 H2 让你不装数据库也能跑。
> 配套笔记：[[Java 学习笔记]]、[[SpringBoot 学习笔记]]。
> 国内项目常用 **MyBatis-Plus**，第十四章有快速入门；先用原生 MyBatis 把 SQL 和映射学明白，再用 MP 提效。

**目录**

- [[#一、MyBatis 是什么]]
- [[#二、快速上手（H2 版，可直接跑）]]
- [[#三、核心对象与生命周期]]
- [[#四、配置详解]]
- [[#五、Mapper XML 基础]]
- [[#六、resultMap 与关联映射]]
- [[#七、动态 SQL]]
- [[#八、注解开发]]
- [[#九、缓存]]
- [[#十、分页]]
- [[#十一、批量操作与性能]]
- [[#十二、类型处理与枚举]]
- [[#十三、与 Spring Boot 集成细节]]
- [[#十四、MyBatis-Plus 快速入门]]
- [[#十五、常见坑清单]]
- [[#十六、最佳实践]]
- [[#十七、学习路线与资源]]
- [[#附录 A：配置项速查]]
- [[#附录 B：注解速查]]

---

# 一、MyBatis 是什么

## 1.1 一句话定义

MyBatis 是一个**半自动的持久层框架**：SQL 由你写，参数映射、结果集映射、缓存、动态 SQL 由框架做。

它不像 Hibernate/JPA 那样「全自动生成 SQL」，而是把**控制权还给开发者**：复杂 SQL 想怎么优化就怎么优化，同时免去 JDBC 里大量样板代码（拿连接、设参数、遍历 ResultSet、关资源）。

## 1.2 和 JDBC、JPA 对比

| 维度 | 原生 JDBC | MyBatis | JPA / Hibernate |
|---|---|---|---|
| SQL 控制 | 完全自己写 | **自己写** | 框架生成，可插手 |
| 样板代码 | 多（连接、参数、结果集、关闭） | 少 | 极少 |
| 学习成本 | 低但繁琐 | 中 | 高（缓存、懒加载、脏检查） |
| 复杂查询 | 灵活但难维护 | **灵活、可控** | 麻烦，常要 native query |
| 数据库移植 | 差 | 一般（SQL 方言） | 好 |
| 适合 | 学习原理 | **业务系统、复杂 SQL** | 领域模型、快速 CRUD |

## 1.3 核心组件

```
SqlSessionFactoryBuilder   读取配置，构建工厂（用完即弃）
        ↓
SqlSessionFactory          单例，线程安全，负责创建 SqlSession
        ↓
SqlSession                 一次数据库会话，非线程安全，用完关闭
        ↓
Executor                   执行器，负责 SQL 执行与缓存
        ↓
MappedStatement            一条 SQL 的封装（id、SQL、参数映射、结果映射）
```

在 Spring Boot 中，你几乎**看不到 SqlSession**：Mapper 接口由 Spring 生成代理，底层自动获取/关闭会话。

## 1.4 Mapper 接口为什么不用写实现类

```java
@Mapper
public interface UserMapper {
    User findById(long id);
}
```

启动时，`MapperScannerConfigurer` 扫描接口，为每个接口注册一个 `MapperFactoryBean`；
调用 `userMapper.findById(1)` 时，JDK 动态代理拦截，根据「接口全限定名 + 方法名」找到对应的 `MappedStatement`，再交给 SqlSession 执行。

所以有两条硬规则：

1. **XML 的 `namespace` 必须等于接口全限定名**。
2. **XML 标签的 `id` 必须等于方法名**。

---

# 二、快速上手（H2 版，可直接跑）

## 2.1 依赖

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.0</version>
</parent>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <!-- MyBatis 官方 Spring Boot Starter：Boot 4.x 用 4.x，Boot 3.x 用 3.0.x -->
    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>4.1.0</version>
    </dependency>

    <!-- 演示用内存数据库；生产换成 mysql-connector-j -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

> [!warning] starter 版本必须和 Boot 大版本匹配
> | Spring Boot | mybatis-spring-boot-starter |
> |---|---|
> | 4.x | 4.x |
> | 3.2 ~ 3.5 | 3.0.x |
> | 2.7 | 2.3.x |
> 混用会报 `NoSuchMethodError` / 自动配置不生效。

## 2.2 配置

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:demo;MODE=MySQL;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password:

mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.example.demo.domain
  configuration:
    map-underscore-to-camel-case: true     # user_name → userName
    default-statement-timeout: 10
```

> [!tip] `classpath*:` 与 `classpath:`
> 只有一个 jar 用 `classpath:`；多模块/多 jar 都要扫描时用 `classpath*:mapper/**/*.xml`。

## 2.3 建表与数据

`src/main/resources/schema.sql`：

```sql
DROP TABLE IF EXISTS users;

CREATE TABLE users (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_name  VARCHAR(50) NOT NULL,
    age        INT,
    email      VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

`src/main/resources/data.sql`：

```sql
INSERT INTO users(user_name, age, email) VALUES ('张三', 18, 'zhangsan@example.com');
INSERT INTO users(user_name, age, email) VALUES ('李四', 28, 'lisi@example.com');
INSERT INTO users(user_name, age, email) VALUES ('王五', 38, NULL);
```

> [!warning] 默认只初始化一次
> `schema.sql` / `data.sql` 默认在**嵌入式数据库**上执行；MySQL 需要 `spring.sql.init.mode=always`，且生产环境别这么干。

## 2.4 实体

```java
package com.example.demo.domain;

import java.time.LocalDateTime;

public class User {
    private Long id;
    private String userName;
    private Integer age;
    private String email;
    private LocalDateTime createdAt;

    // 无参构造器（MyBatis 反射创建对象需要）
    public User() { }

    public User(Long id, String userName, Integer age, String email) {
        this.id = id;
        this.userName = userName;
        this.age = age;
        this.email = email;
    }

    // getter / setter 省略，实际项目用 Lombok @Data 或 record（见 5.6）
}
```

## 2.5 Mapper 接口

```java
package com.example.demo.mapper;

import com.example.demo.domain.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Param;

import java.util.List;

@Mapper
public interface UserMapper {

    List<User> findAll();

    User findById(@Param("id") long id);

    List<User> findByCondition(@Param("name") String name, @Param("minAge") int minAge);

    int insert(User user);

    int update(User user);

    int deleteById(long id);
}
```

> [!tip] `@Mapper` 与 `@MapperScan` 二选一
> 每个接口都加 `@Mapper` 简单直接；接口多时在启动类加 `@MapperScan("com.example.demo.mapper")` 统一扫描。
> **别两个都用**，否则可能出现重复注册的警告。

## 2.6 Mapper XML

`src/main/resources/mapper/UserMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.example.demo.mapper.UserMapper">

    <select id="findAll" resultType="User">
        select id, user_name, age, email, created_at
        from users
        order by id
    </select>

    <select id="findById" resultType="User">
        select id, user_name, age, email, created_at
        from users
        where id = #{id}
    </select>

    <select id="findByCondition" resultType="User">
        select id, user_name, age, email, created_at
        from users
        where user_name like concat('%', #{name}, '%')
          and age &gt;= #{minAge}
        order by id
    </select>

    <!-- useGeneratedKeys：插入后把自增主键回填到 user.id -->
    <insert id="insert" parameterType="User" useGeneratedKeys="true" keyProperty="id">
        insert into users(user_name, age, email)
        values (#{userName}, #{age}, #{email})
    </insert>

    <update id="update" parameterType="User">
        update users
        set user_name = #{userName},
            age       = #{age},
            email     = #{email}
        where id = #{id}
    </update>

    <delete id="deleteById">
        delete from users where id = #{id}
    </delete>

</mapper>
```

> [!warning] XML 里的 `<` 和 `&`
> `&lt;` 表示 `<`，`&gt;` 表示 `>`，`&amp;` 表示 `&`。
> 也可以用 `<![CDATA[ age >= #{minAge} ]]>` 包起来。

## 2.7 测试

```java
package com.example.demo;

import com.example.demo.domain.User;
import com.example.demo.mapper.UserMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Transactional          // 每个测试结束后回滚，不污染数据
class UserMapperTest {

    @Autowired
    UserMapper userMapper;

    @Test
    void findAll() {
        List<User> users = userMapper.findAll();
        assertThat(users).hasSize(3);
        assertThat(users.get(0).getUserName()).isEqualTo("张三");
    }

    @Test
    void insert_and_backfill_id() {
        User user = new User(null, "赵六", 20, "zhaoliu@example.com");
        userMapper.insert(user);

        assertThat(user.getId()).isNotNull();       // 主键已回填
        assertThat(userMapper.findById(user.getId()).getUserName()).isEqualTo("赵六");
    }
}
```

启动类只需 `@SpringBootApplication`：

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## 2.8 换成 MySQL

```xml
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
```

> [!tip] 打印 SQL
> ```yaml
> logging:
>   level:
>     com.example.demo.mapper: debug
> ```
> MyBatis 会把 SQL、参数、结果条数打到日志里，调 SQL 必开。

---

# 三、核心对象与生命周期

## 3.1 SqlSessionFactory

- 由 `SqlSessionFactoryBuilder` 读取配置构建。
- **单例、线程安全**，整个应用一个。
- Boot 自动配置好了，直接注入即可（一般用不到，除非多数据源）。

## 3.2 SqlSession

- 代表一次数据库会话，**非线程安全**。
- 负责执行 SQL、获取 Mapper、管理事务、一级缓存。
- 用 try-with-resources 或交给 Spring 管理，**必须关闭**。

## 3.3 Spring 集成后谁在管会话

```
Mapper 接口代理
   → SqlSessionTemplate（线程安全）
       → 每次操作获取/复用 SqlSession
           → 绑定到 Spring 事务（有事务则复用同一个连接）
```

这解释了两个现象：

1. **不在事务里**：每次 Mapper 调用可能用不同 SqlSession，一级缓存基本不生效。
2. **在 `@Transactional` 里**：多次调用复用同一个 SqlSession，一级缓存生效，事务也能统一回滚。

## 3.4 一次查询的流程

1. 代理拦截方法，拼出 `namespace + id`。
2. 从 `Configuration` 找到 `MappedStatement`。
3. `Executor` 查一级缓存 → 查二级缓存 → 查数据库。
4. `StatementHandler` 创建 `PreparedStatement`，设置参数。
5. `ResultSetHandler` 把结果映射成对象。
6. 返回。

---

# 四、配置详解

## 4.1 Spring Boot 中的 `mybatis.*`

```yaml
mybatis:
  config-location: classpath:mybatis-config.xml   # 可选：老式主配置
  mapper-locations: classpath*:mapper/**/*.xml
  type-aliases-package: com.example.demo.domain
  type-handlers-package: com.example.demo.typehandler
  executor-type: simple            # simple / reuse / batch
  configuration:
    map-underscore-to-camel-case: true
    cache-enabled: true
    lazy-loading-enabled: false
    default-statement-timeout: 10
    jdbc-type-for-null: 'NULL'
```

> [!warning] `config-location` 和 `configuration` 不能同时用
> 同时配会报错。用 `config-location` 时，所有 settings 写到 XML 里。

## 4.2 常用 settings

| 配置 | 默认 | 说明 |
|---|---|---|
| `mapUnderscoreToCamelCase` | false | 下划线转驼峰，**建议开** |
| `cacheEnabled` | true | 二级缓存总开关 |
| `lazyLoadingEnabled` | false | 延迟加载关联对象 |
| `aggressiveLazyLoading` | false | 是否一次性加载所有懒加载属性 |
| `defaultStatementTimeout` | 无 | SQL 超时秒数 |
| `defaultFetchSize` | 无 | 每次抓取条数（大数据量有用） |
| `jdbcTypeForNull` | OTHER | Oracle 插 null 报错时设为 `NULL` |
| `localCacheScope` | SESSION | 一级缓存范围；设 `STATEMENT` 可禁用 |
| `logImpl` | 自动 | 日志实现，一般不用改 |
| `mapUnderscoreToCamelCase` | false | （重复，强调） |

## 4.3 老式 `mybatis-config.xml`（了解）

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <settings>
        <setting name="mapUnderscoreToCamelCase" value="true"/>
    </settings>
    <typeAliases>
        <package name="com.example.demo.domain"/>
    </typeAliases>
    <plugins>
        <plugin interceptor="com.github.pagehelper.PageInterceptor"/>
    </plugins>
</configuration>
```

Boot 项目里一般不需要，`mybatis.*` 就够。

## 4.4 环境（environments）为什么 Boot 里没有

`environments` 负责配置数据源和事务管理器。Spring Boot 已经把 `DataSource` 和 `DataSourceTransactionManager` 交给 Spring 管理，MyBatis 直接复用，**不要在 MyBatis 配置里再写一套**。

---

# 五、Mapper XML 基础

## 5.1 顶层结构

```xml
<mapper namespace="com.example.demo.mapper.UserMapper">
    <resultMap id="userMap" type="User"> ... </resultMap>
    <sql id="baseColumns">id, user_name, age</sql>
    <select id="findById" resultMap="userMap"> ... </select>
</mapper>
```

`namespace` 必须是 Mapper 接口全限定名，否则启动报 `Invalid bound statement (not found)`。

## 5.2 select 常用属性

| 属性 | 说明 |
|---|---|
| `id` | 方法名，必须唯一 |
| `parameterType` | 入参类型（可省略，MyBatis 能推断） |
| `resultType` | 返回类型（字段名与属性名对应） |
| `resultMap` | 自定义映射（复杂场景） |
| `flushCache` | 查询前是否清缓存，默认 false |
| `useCache` | 结果是否进二级缓存，默认 true |
| `timeout` | 超时秒数 |
| `fetchSize` | 每次抓取行数 |

`resultType` 和 `resultMap` **二选一**。

## 5.3 insert / update / delete

```xml
<insert id="insert" useGeneratedKeys="true" keyProperty="id">
    insert into users(user_name, age, email) values (#{userName}, #{age}, #{email})
</insert>

<update id="update">
    update users set user_name = #{userName} where id = #{id}
</update>

<delete id="deleteById">
    delete from users where id = #{id}
</delete>
```

- `useGeneratedKeys="true"` + `keyProperty="id"`：MySQL 自增主键回填。
- 批量插入时 `keyProperty` 可写 `id`，MyBatis 3.5+ 支持多行回填（部分数据库）。

Oracle 没有自增，用序列 + `selectKey`：

```xml
<insert id="insert">
    <selectKey keyProperty="id" resultType="long" order="BEFORE">
        select seq_user.nextval from dual
    </selectKey>
    insert into users(id, user_name) values (#{id}, #{userName})
</insert>
```

## 5.4 参数传递

### 单个简单参数

```java
User findById(long id);
```

```xml
<select id="findById" resultType="User">
    select * from users where id = #{id}
</select>
```

> [!tip] 单个参数时 `#{}` 里写什么都行
> `#{id}`、`#{value}`、`#{abc}` 都能取到，因为只有一个参数。但**建议和方法参数名一致**，可读。

### 多个参数：必须用 @Param

```java
List<User> findByCondition(@Param("name") String name, @Param("minAge") int minAge);
```

```xml
<select id="findByCondition" resultType="User">
    select * from users
    where user_name like concat('%', #{name}, '%')
      and age &gt;= #{minAge}
</select>
```

> [!warning] 不加 @Param 会怎样
> MyBatis 会用 `arg0`、`arg1`、`param1`、`param2` 作为名字。
> 而且如果编译时没加 `-parameters`，连真实参数名都拿不到——**多参数一定要写 @Param**。

### 对象参数

```java
int insert(User user);
```

```xml
<insert id="insert">
    insert into users(user_name, age) values (#{userName}, #{age})
</insert>
```

`#{}` 里写的是**对象的属性名**，不是数据库列名。

### Map 参数

```java
List<User> search(Map<String, Object> params);
```

```xml
<select id="search" resultType="User">
    select * from users
    where user_name like concat('%', #{name}, '%')
      and age &gt;= #{minAge}
</select>
```

## 5.5 `#{}` 与 `${}`（重点）

| | `#{}` | `${}` |
|---|---|---|
| 原理 | 预编译占位符 `?` | 字符串直接拼接 |
| SQL 注入 | **安全** | **危险** |
| 类型处理 | 自动加引号、转类型 | 原样拼进去 |
| 用途 | 参数值 | 表名、列名、排序字段（需白名单） |

```xml
<!-- ✅ 安全 -->
select * from users where user_name = #{name}

<!-- ❌ 危险：name 传 ' or '1'='1 就查全表 -->
select * from users where user_name = '${name}'
```

> [!warning] 排序字段怎么办
> 前端传 `sort=age` 时不能用 `#{}`（会变成 `order by 'age'` 字符串），只能用 `${}`。
> 必须在 Java 层**白名单校验**：
> ```java
> private static final Set<String> ALLOWED = Set.of("id", "age", "created_at");
> if (!ALLOWED.contains(sort)) sort = "id";
> ```
> 千万不要直接把前端参数拼进 `${}`。

## 5.6 resultType 与自动映射

```xml
<select id="findAll" resultType="User">
    select id, user_name, age from users
</select>
```

- 开启 `map-underscore-to-camel-case` 后，`user_name` 自动映射到 `userName`。
- 字段名和属性名完全一致时无需配置。
- 不一致、嵌套对象、集合，用 `resultMap`。

> [!tip] 用 record 接收查询结果
> MyBatis 3.5.10+ 支持构造器映射 record：
> ```java
> public record UserView(long id, String userName, int age) { }
> ```
> 但字段顺序/类型必须匹配，复杂场景还是用普通类 + resultMap 稳。

## 5.7 返回类型

| 需求 | 写法 |
|---|---|
| 单条 | `User findById(long id);` |
| 多条 | `List<User> findAll();` |
| 单值 | `int count();` / `String findName(long id);` |
| Map | `Map<String,Object> findMap(long id);` |
| 多行 Map | `@MapKey("id") Map<Long,User> findMap();` |

```java
@MapKey("id")
Map<Long, User> findAllAsMap();
```

---

# 六、resultMap 与关联映射

## 6.1 为什么需要 resultMap

```xml
<resultMap id="userMap" type="User">
    <id property="id" column="id"/>
    <result property="userName" column="user_name"/>
    <result property="age" column="age"/>
    <result property="email" column="email"/>
</resultMap>

<select id="findAll" resultMap="userMap">
    select id, user_name, age, email from users
</select>
```

- `id` 标签标记主键（影响嵌套映射与缓存）。
- `result` 做普通字段映射。
- `column` 是数据库列名/别名，`property` 是 Java 属性名。

## 6.2 一对一：association

场景：一个订单属于一个用户。

```java
public class Order {
    private Long id;
    private String orderNo;
    private User user;      // 一对一
}
```

### 方式一：嵌套结果（一次 SQL，推荐）

```xml
<resultMap id="orderWithUser" type="Order">
    <id property="id" column="order_id"/>
    <result property="orderNo" column="order_no"/>
    <association property="user" javaType="User">
        <id property="id" column="user_id"/>
        <result property="userName" column="user_name"/>
    </association>
</resultMap>

<select id="findOrderWithUser" resultMap="orderWithUser">
    select o.id as order_id, o.order_no,
           u.id as user_id, u.user_name
    from orders o
    join users u on u.id = o.user_id
    where o.id = #{id}
</select>
```

### 方式二：嵌套查询（两次 SQL，可能 N+1）

```xml
<resultMap id="orderWithUser2" type="Order">
    <id property="id" column="id"/>
    <result property="orderNo" column="order_no"/>
    <association property="user" column="user_id"
                 select="com.example.demo.mapper.UserMapper.findById"/>
</resultMap>
```

> [!warning] N+1 问题
> 查 100 个订单 → 再发 100 条用户查询。数据量大时是灾难。
> 优先用**嵌套结果（join）**；必须用嵌套查询时开延迟加载，或手动批量查。

## 6.3 一对多：collection

场景：一个用户有多个订单。

```java
public class User {
    private Long id;
    private String userName;
    private List<Order> orders;   // 一对多
}
```

```xml
<resultMap id="userWithOrders" type="User">
    <id property="id" column="user_id"/>
    <result property="userName" column="user_name"/>
    <collection property="orders" ofType="Order">
        <id property="id" column="order_id"/>
        <result property="orderNo" column="order_no"/>
    </collection>
</resultMap>

<select id="findUserWithOrders" resultMap="userWithOrders">
    select u.id as user_id, u.user_name,
           o.id as order_id, o.order_no
    from users u
    left join orders o on o.user_id = u.id
    where u.id = #{id}
</select>
```

> [!tip] 一对多去重
> join 后主表字段会重复，MyBatis 依据 `<id>` 合并成一条；**resultMap 里一定要写 `<id>`**，否则会出现重复对象。

## 6.4 多对多

用中间表拆成两个一对多：

```
user ──< user_role >── role
```

```xml
<resultMap id="userWithRoles" type="User">
    <id property="id" column="user_id"/>
    <result property="userName" column="user_name"/>
    <collection property="roles" ofType="Role">
        <id property="id" column="role_id"/>
        <result property="name" column="role_name"/>
    </collection>
</resultMap>

<select id="findUserWithRoles" resultMap="userWithRoles">
    select u.id as user_id, u.user_name,
           r.id as role_id, r.name as role_name
    from users u
    join user_role ur on ur.user_id = u.id
    join roles r on r.id = ur.role_id
    where u.id = #{id}
</select>
```

## 6.5 延迟加载

```yaml
mybatis:
  configuration:
    lazy-loading-enabled: true
    aggressive-lazy-loading: false
```

- 访问 `user.getOrders()` 时才发 SQL。
- 需要 `mybatis` 的代理（CGLIB/Javassist），Spring Boot starter 已带。
- 延迟加载在**事务外**访问会报错（SqlSession 已关闭），要保证在事务内取完数据，或直接 join 一次查全。

## 6.6 resultMap 继承与复用

```xml
<resultMap id="baseMap" type="User">
    <id property="id" column="id"/>
    <result property="userName" column="user_name"/>
</resultMap>

<resultMap id="detailMap" type="User" extends="baseMap">
    <result property="email" column="email"/>
</resultMap>
```

## 6.7 鉴别器 discriminator（了解）

按某列的值选择不同映射，类似「多态」：

```xml
<resultMap id="vehicleMap" type="Vehicle">
    <id property="id" column="id"/>
    <discriminator javaType="string" column="type">
        <case value="car" resultType="Car"/>
        <case value="bike" resultType="Bike"/>
    </discriminator>
</resultMap>
```

业务里很少用，知道有这回事即可。

---

# 七、动态 SQL

动态 SQL 是 MyBatis 的杀手锏：根据参数拼接不同的 SQL，避免在 Java 里疯狂 `if + StringBuilder`。

## 7.1 if

```xml
<select id="search" resultType="User">
    select * from users
    where 1 = 1
    <if test="name != null and name != ''">
        and user_name like concat('%', #{name}, '%')
    </if>
    <if test="minAge != null">
        and age &gt;= #{minAge}
    </if>
</select>
```

> [!warning] `test` 里的空值判断
> 字符串判空写 `name != null and name != ''`；
> 数字只用 `minAge != null`（`minAge != 0` 会把 0 当成没传）。
> `test` 里是 OGNL 表达式，`and`/`or` 用小写。

## 7.2 where

`<where>` 会自动去掉开头多余的 `AND` / `OR`：

```xml
<select id="search" resultType="User">
    select * from users
    <where>
        <if test="name != null and name != ''">
            and user_name like concat('%', #{name}, '%')
        </if>
        <if test="minAge != null">
            and age &gt;= #{minAge}
        </if>
    </where>
</select>
```

没有任何条件时，`where` 不会输出，避免 `where` 后面空着报错。

## 7.3 set

更新时自动去掉末尾多余的逗号：

```xml
<update id="updateSelective">
    update users
    <set>
        <if test="userName != null">user_name = #{userName},</if>
        <if test="age != null">age = #{age},</if>
        <if test="email != null">email = #{email},</if>
    </set>
    where id = #{id}
</update>
```

## 7.4 choose / when / otherwise

类似 `switch`，只命中一个分支：

```xml
<select id="findByType" resultType="User">
    select * from users
    <where>
        <choose>
            <when test="type == 'name'">
                user_name = #{keyword}
            </when>
            <when test="type == 'email'">
                email = #{keyword}
            </when>
            <otherwise>
                id = #{keyword}
            </otherwise>
        </choose>
    </where>
</select>
```

## 7.5 foreach

### in 查询

```xml
<select id="findByIds" resultType="User">
    select * from users
    where id in
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>
```

```java
List<User> findByIds(@Param("ids") List<Long> ids);
```

### 批量插入

```xml
<insert id="batchInsert">
    insert into users(user_name, age, email) values
    <foreach collection="users" item="u" separator=",">
        (#{u.userName}, #{u.age}, #{u.email})
    </foreach>
</insert>
```

> [!warning] 批量插入别一次几万条
> 单条 SQL 太长会超过 `max_allowed_packet`，也容易锁表。
> 建议每批 500～1000 条，循环分批执行。

### 批量更新（case when）

```xml
<update id="batchUpdate">
    update users
    set user_name = case id
        <foreach collection="users" item="u">
            when #{u.id} then #{u.userName}
        </foreach>
    end
    where id in
    <foreach collection="users" item="u" open="(" separator="," close=")">
        #{u.id}
    </foreach>
</update>
```

## 7.6 trim

`where` / `set` 的底层就是 trim：

```xml
<trim prefix="where" prefixOverrides="and |or ">
    <if test="name != null"> and user_name = #{name} </if>
</trim>

<trim prefix="set" suffixOverrides=",">
    <if test="age != null"> age = #{age}, </if>
</trim>
```

## 7.7 sql / include（SQL 片段复用）

```xml
<sql id="baseColumns">
    id, user_name, age, email, created_at
</sql>

<select id="findAll" resultType="User">
    select <include refid="baseColumns"/> from users
</select>
```

带参数：

```xml
<sql id="columns">
    ${alias}.id, ${alias}.user_name
</sql>

<select id="findAll" resultType="User">
    select <include refid="columns"><property name="alias" value="u"/></include>
    from users u
</select>
```

## 7.8 bind（变量）

```xml
<select id="search" resultType="User">
    <bind name="pattern" value="'%' + name + '%'"/>
    select * from users where user_name like #{pattern}
</select>
```

## 7.9 动态 SQL 最佳实践

1. 参数判空用 `!= null`，字符串再加 `!= ''`。
2. 用 `<where>` / `<set>`，别手写 `1=1`（能写，但不优雅）。
3. `foreach` 的 `collection` 名要和 `@Param` 一致（`list`、`array` 有默认名，但别依赖）。
4. 动态 SQL 也要防注入：值一律 `#{}`。
5. 复杂 SQL 先在数据库客户端跑通，再搬进 XML。

---

# 八、注解开发

简单 SQL 用注解，复杂 SQL 用 XML，是常见组合。

## 8.1 基本 CRUD

```java
@Mapper
public interface UserMapper {

    @Select("select id, user_name, age, email from users where id = #{id}")
    User findById(@Param("id") long id);

    @Select("select * from users order by id")
    List<User> findAll();

    @Insert("insert into users(user_name, age, email) " +
            "values (#{userName}, #{age}, #{email})")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    int insert(User user);

    @Update("update users set user_name = #{userName} where id = #{id}")
    int update(User user);

    @Delete("delete from users where id = #{id}")
    int deleteById(@Param("id") long id);
}
```

## 8.2 结果映射：@Results

```java
@Select("select id, user_name, age from users where id = #{id}")
@Results(id = "userMap", value = {
        @Result(property = "id", column = "id", id = true),
        @Result(property = "userName", column = "user_name"),
        @Result(property = "age", column = "age")
})
User findById(@Param("id") long id);

// 复用上面的映射
@Select("select id, user_name, age from users")
@ResultMap("userMap")
List<User> findAll();
```

## 8.3 一对一 / 一对多

```java
// 一对一
@Select("select * from orders where id = #{id}")
@Results({
        @Result(property = "id", column = "id", id = true),
        @Result(property = "user", column = "user_id",
                one = @One(select = "com.example.demo.mapper.UserMapper.findById",
                           fetchType = FetchType.LAZY))
})
Order findWithUser(@Param("id") long id);

// 一对多
@Select("select * from users where id = #{id}")
@Results({
        @Result(property = "id", column = "id", id = true),
        @Result(property = "orders", column = "id",
                many = @Many(select = "com.example.demo.mapper.OrderMapper.findByUserId"))
})
User findWithOrders(@Param("id") long id);
```

> [!warning] 注解嵌套查询同样有 N+1
> 和 XML 的 `association select` 一样，列表场景慎用。

## 8.4 动态 SQL 注解：@SelectProvider

注解写不下动态 SQL 时，用 Provider 类拼 SQL（不推荐新手，可读性差）：

```java
@SelectProvider(type = UserSqlProvider.class, method = "search")
List<User> search(@Param("name") String name, @Param("minAge") Integer minAge);

public class UserSqlProvider {
    public String search(Map<String, Object> params) {
        StringBuilder sql = new StringBuilder("select * from users where 1=1");
        if (params.get("name") != null) sql.append(" and user_name like #{name}");
        if (params.get("minAge") != null) sql.append(" and age >= #{minAge}");
        return sql.toString();
    }
}
```

## 8.5 注解 vs XML

| 维度 | 注解 | XML |
|---|---|---|
| 简单 SQL | ✅ 简洁 | 一般 |
| 复杂/动态 SQL | ❌ 难读 | ✅ 清晰 |
| 修改是否要重启 | 是（编译期） | 否（可热加载，开发期） |
| 与 DBA 协作 | 差 | 好（SQL 集中） |
| 推荐 | 简单查询、小项目 | **业务项目主力** |

> [!tip] 混合使用
> 同一个 Mapper 接口可以一部分方法用注解、一部分用 XML（只要 XML 的 namespace 对应接口）。
> 团队规范建议：**能 XML 就 XML**，统一好维护。

---

# 九、缓存

## 9.1 一级缓存（SqlSession 级，默认开启）

- 作用域：同一个 `SqlSession`。
- 同一个会话里，相同的 SQL + 参数，第二次直接从内存拿。
- 执行 `insert/update/delete` 会**清空**该会话的一级缓存。

```java
try (SqlSession session = factory.openSession()) {
    UserMapper mapper = session.getMapper(UserMapper.class);
    User u1 = mapper.findById(1);   // 查库
    User u2 = mapper.findById(1);   // 走一级缓存，不发 SQL
}
```

> [!warning] Spring 下的一级缓存
> 不开事务时，每次 Mapper 调用可能用不同的 SqlSession，一级缓存**基本不生效**；
> 在 `@Transactional` 方法内，多次调用复用同一个 SqlSession，一级缓存才生效。
> 这也意味着：**同一事务里读到的可能是旧数据**（别的线程已更新但未提交/已提交），需要强一致时用 `localCacheScope=STATEMENT` 关掉会话级缓存。

## 9.2 二级缓存（namespace 级，默认关闭）

开启步骤：

1. Mapper XML 加 `<cache/>`。
2. 实体实现 `Serializable`。
3. 全局 `cache-enabled: true`（默认就是 true）。

```xml
<mapper namespace="com.example.demo.mapper.UserMapper">
    <cache eviction="LRU" flushInterval="60000" size="512" readOnly="true"/>
    ...
</mapper>
```

| 属性 | 说明 |
|---|---|
| `eviction` | 淘汰策略：LRU（默认）、FIFO、SOFT、WEAK |
| `flushInterval` | 自动清空间隔（毫秒） |
| `size` | 最多缓存对象数 |
| `readOnly` | true 返回共享实例（快但可能被改）；false 返回副本（安全） |

> [!warning] 二级缓存的坑
> - 缓存按 **namespace** 隔离，多表关联时更新一张表不会清另一张表的缓存 → **脏数据**。
> - 默认是**单机内存**，多实例部署各自缓存，数据不一致。
> - 生产环境一般**不开 MyBatis 二级缓存**，需要缓存就用 Redis（Spring Cache）。

## 9.3 控制单条语句的缓存

```xml
<select id="findAll" useCache="false" flushCache="true">
```

- `useCache="false"`：结果不进二级缓存。
- `flushCache="true"`：执行前清空一/二级缓存（写操作默认 true）。

## 9.4 缓存选型建议

| 场景 | 方案 |
|---|---|
| 单机、只读字典数据 | 二级缓存可以开 |
| 多实例、强一致 | **不要开**，用 Redis |
| 热点数据 | Redis + 本地缓存（Caffeine）二级缓存 |
| 事务内重复查询 | 一级缓存自动生效 |

---

# 十、分页

## 10.1 两种分页

| | 逻辑分页 | 物理分页 |
|---|---|---|
| 做法 | 查出全部，再 `List.subList` | SQL 加 `limit` |
| 内存 | 差（全量加载） | 好 |
| 性能 | 数据量大时崩 | 好 |
| 推荐 | 数据极少 | **生产必须** |

## 10.2 手写物理分页（最简单可靠）

```java
List<User> findPage(@Param("offset") int offset, @Param("size") int size);
```

```xml
<select id="findPage" resultType="User">
    select * from users
    order by id
    limit #{offset}, #{size}
</select>
```

```java
int page = 1, size = 20;
int offset = (page - 1) * size;
List<User> list = mapper.findPage(offset, size);
```

优点：无额外依赖、行为可控。缺点：要自己写 count、算总数。

## 10.3 PageHelper

```xml
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>4.1.1</version>   <!-- Boot 4.x；Boot 3.x 用 2.x -->
</dependency>
```

```java
import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;

public PageInfo<User> page(int pageNum, int pageSize) {
    PageHelper.startPage(pageNum, pageSize);   // 只对紧接着的第一条查询生效
    List<User> list = userMapper.findAll();
    return new PageInfo<>(list);
}
```

`PageInfo` 常用字段：`pageNum`、`pageSize`、`total`、`pages`、`list`、`hasNextPage`。

> [!warning] PageHelper 的四个坑
> 1. `startPage` 后必须**立刻**执行查询，中间插别的查询会导致分页错乱。
> 2. 它用 `ThreadLocal` 存分页参数，线程池复用线程时可能污染；异常分支建议 `PageHelper.clearPage()`。
> 3. 和 MyBatis-Plus 的分页插件**不要同时用**，会重复分页。
> 4. 只对 `select` 生效，且不要对已经带 `limit` 的 SQL 再用。

## 10.4 MyBatis-Plus 分页

见第十四章，需要注册 `PaginationInnerInterceptor`。

## 10.5 深翻页优化

`limit 1000000, 20` 会扫描并丢弃前 100 万行，越翻越慢。优化：

```sql
-- 延迟关联：先查主键，再回表
select u.* from users u
join (select id from users order by id limit 1000000, 20) t on t.id = u.id;

-- 或游标：记住上一页最后一条的 id
select * from users where id > #{lastId} order by id limit 20;
```

> [!tip] 产品层面
> 限制最大页数（如最多 100 页），或改成「下一页」游标模式，比优化 SQL 更有效。

---

# 十一、批量操作与性能

## 11.1 foreach 批量插入

```xml
<insert id="batchInsert">
    insert into users(user_name, age, email) values
    <foreach collection="users" item="u" separator=",">
        (#{u.userName}, #{u.age}, #{u.email})
    </foreach>
</insert>
```

```java
int batchInsert(@Param("users") List<User> users);
```

- 一条 SQL 插入 N 行，比循环单条快很多。
- 但 SQL 长度有限制，**每批 500～1000 条**分批提交。
- MySQL 连接串加 `rewriteBatchedStatements=true`（配合 JDBC batch 更有效）。

## 11.2 ExecutorType.BATCH

```yaml
mybatis:
  executor-type: batch
```

或手动：

```java
try (SqlSession session = sqlSessionFactory.openSession(ExecutorType.BATCH)) {
    UserMapper mapper = session.getMapper(UserMapper.class);
    for (User u : users) {
        mapper.insert(u);
    }
    session.flushStatements();   // 真正发给数据库
    session.commit();
}
```

> [!warning] BATCH 模式下
> `insert` 的返回值可能不准（要等 flush 后才知道），主键回填也可能拿不到。
> 需要主键时用 `foreach` 多值插入更稳。

## 11.3 循环里查数据库（N+1）

```java
// ❌ 1 + N 次查询
for (Order o : orders) {
    o.setUser(userMapper.findById(o.getUserId()));
}

// ✅ 一次查完
List<Long> userIds = orders.stream().map(Order::getUserId).distinct().toList();
Map<Long, User> userMap = userMapper.findByIds(userIds).stream()
        .collect(Collectors.toMap(User::getId, u -> u));
orders.forEach(o -> o.setUser(userMap.get(o.getUserId())));
```

## 11.4 其他性能点

| 问题 | 优化 |
|---|---|
| `select *` | 只查需要的列 |
| 大表无索引 | 给 where/order by/join 列建索引 |
| 一次查太多 | 分页、流式查询（`ResultHandler`） |
| 频繁 count | 缓存总数或估算 |
| 大批量更新 | 分批 + `case when` / 临时表 |
| 长事务 | 缩小事务范围，远程调用移出事务 |

## 11.5 流式查询（大数据导出）

```java
@Select("select * from users")
@Options(fetchSize = 1000)
@ResultType(User.class)
void streamAll(ResultHandler<User> handler);
```

> [!warning] 流式查询要在事务/会话内消费完
> 否则连接关闭后 ResultSet 不可用。

---

# 十二、类型处理与枚举

## 12.1 JSR-310 时间类型

MyBatis 3.5+ 内置 `LocalDate`、`LocalDateTime`、`Instant` 等 TypeHandler，直接映射即可：

```java
private LocalDateTime createdAt;
```

```xml
<result property="createdAt" column="created_at"/>
```

数据库用 `DATETIME` / `TIMESTAMP`，注意时区统一（建议存 UTC 或统一 `Asia/Shanghai`）。

## 12.2 枚举

默认 `EnumTypeHandler`：存枚举的 **name()**。

```java
public enum Status { CREATED, PAID, CANCELLED }
```

```xml
<result property="status" column="status"/>
```

存进数据库是字符串 `CREATED`。如果历史表用的是数字，需要 `EnumOrdinalTypeHandler`（存 ordinal，**不推荐**，顺序一变就错）。

自定义映射（推荐，存 code）：

```java
public enum Status {
    CREATED(1, "已创建"), PAID(2, "已支付"), CANCELLED(9, "已取消");

    private final int code;
    private final String label;
    Status(int code, String label) { this.code = code; this.label = label; }
    public int getCode() { return code; }

    public static Status of(int code) {
        for (Status s : values()) if (s.code == code) return s;
        throw new IllegalArgumentException("未知状态: " + code);
    }
}
```

```java
@MappedTypes(Status.class)
public class StatusTypeHandler extends BaseTypeHandler<Status> {
    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, Status s, JdbcType jdbcType)
            throws SQLException {
        ps.setInt(i, s.getCode());
    }
    @Override
    public Status getNullableResult(ResultSet rs, String columnName) throws SQLException {
        return Status.of(rs.getInt(columnName));
    }
    @Override
    public Status getNullableResult(ResultSet rs, int columnIndex) throws SQLException {
        return Status.of(rs.getInt(columnIndex));
    }
    @Override
    public Status getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        return Status.of(cs.getInt(columnIndex));
    }
}
```

配置扫描包：

```yaml
mybatis:
  type-handlers-package: com.example.demo.typehandler
```

## 12.3 自定义 TypeHandler 的典型场景

- 枚举 ↔ code
- `List<String>` ↔ JSON 字符串
- 加密字段 ↔ 密文
- `Money` ↔ 分为单位的 long

> [!tip] JSON 字段
> MyBatis-Plus 自带 `JacksonTypeHandler`：
> ```java
> @TableName(autoResultMap = true)
> public class User {
>     @TableField(typeHandler = JacksonTypeHandler.class)
>     private List<String> tags;
> }
> ```
> 原生 MyBatis 需要自己写 TypeHandler 或借助第三方库。

## 12.4 插入 null 的坑（Oracle）

Oracle 对 `null` 需要明确 JDBC 类型，否则报 `Invalid column type`：

```yaml
mybatis:
  configuration:
    jdbc-type-for-null: 'NULL'
```

或单个参数指定：

```xml
#{email, jdbcType=VARCHAR}
```

---

# 十三、与 Spring Boot 集成细节

## 13.1 starter 自动配置了什么

加入 `mybatis-spring-boot-starter` 后，自动配置：

| Bean | 作用 |
|---|---|
| `SqlSessionFactory` | 读取 `mybatis.*` 配置，绑定 `DataSource` |
| `SqlSessionTemplate` | 线程安全，Mapper 底层用它 |
| `MapperScannerConfigurer` / `@MapperScan` | 扫描 Mapper 接口并注册代理 |
| `DataSourceTransactionManager` | 由 Spring Boot 的 JDBC 自动配置提供 |

## 13.2 @Mapper 与 @MapperScan

```java
// 方式一：每个接口加注解
@Mapper
public interface UserMapper { }

// 方式二：启动类统一扫描（推荐接口多时）
@SpringBootApplication
@MapperScan("com.example.demo.mapper")
public class DemoApplication { }
```

> [!warning] 别混用
> 同时用 `@Mapper` 和 `@MapperScan` 可能重复注册，启动日志有警告。选一种。

## 13.3 事务

```java
@Service
public class UserService {

    private final UserMapper userMapper;
    private final OrderMapper orderMapper;

    public UserService(UserMapper userMapper, OrderMapper orderMapper) {
        this.userMapper = userMapper;
        this.orderMapper = orderMapper;
    }

    @Transactional(rollbackFor = Exception.class)
    public void register(User user) {
        userMapper.insert(user);
        orderMapper.insertWelcomeOrder(user.getId());
    }
}
```

- MyBatis 会加入 Spring 的事务（同一个连接、同一提交/回滚）。
- 默认只回滚 `RuntimeException`，受检异常要 `rollbackFor`。
- 同类自调用事务失效（详见 [[SpringBoot 学习笔记#十三、事务 @Transactional]]）。

## 13.4 多数据源（了解）

单数据源 Boot 自动配好。多数据源需要手动建两套 `DataSource` + `SqlSessionFactory` + `SqlSessionTemplate`，并用 `@MapperScan(basePackages=..., sqlSessionTemplateRef=...)` 区分。

```java
@Configuration
@MapperScan(basePackages = "com.example.demo.order.mapper",
            sqlSessionTemplateRef = "orderSqlSessionTemplate")
public class OrderDataSourceConfig {

    @Bean
    @ConfigurationProperties("spring.datasource.order")
    public DataSource orderDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    public SqlSessionFactory orderSqlSessionFactory(
            @Qualifier("orderDataSource") DataSource ds) throws Exception {
        SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
        bean.setDataSource(ds);
        bean.setMapperLocations(new PathMatchingResourcePatternResolver()
                .getResources("classpath:mapper/order/*.xml"));
        return bean.getObject();
    }

    @Bean
    public SqlSessionTemplate orderSqlSessionTemplate(
            @Qualifier("orderSqlSessionFactory") SqlSessionFactory factory) {
        return new SqlSessionTemplate(factory);
    }
}
```

> [!warning] 多数据源下事务
> 默认 `DataSourceTransactionManager` 只管一个数据源；跨库事务需要分布式事务（Seata 等），不要想当然。

## 13.5 打印 SQL 与调试

```yaml
logging:
  level:
    com.example.demo.mapper: debug
```

输出：

```
==>  Preparing: select * from users where id = ?
==> Parameters: 1(Long)
<==      Total: 1
```

> [!tip] 参数是 `?` 时
> 看下一行 `Parameters` 就知道实际值。
> 生产环境别开 debug，SQL 里可能有敏感参数。

## 13.6 只测持久层：@MybatisTest

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter-test</artifactId>
    <version>4.1.0</version>
    <scope>test</scope>
</dependency>
```

```java
import org.mybatis.spring.boot.test.autoconfigure.MybatisTest;

@MybatisTest                 // 只加载 MyBatis + 数据源，默认回滚
class UserMapperTest {

    @Autowired
    UserMapper userMapper;

    @Test
    void findById() {
        assertThat(userMapper.findById(1L).getUserName()).isEqualTo("张三");
    }
}
```

- 比 `@SpringBootTest` 快得多，不会加载 Controller/Service。
- 默认使用嵌入式数据库；连 MySQL 需要 `@AutoConfigureTestDatabase(replace = NONE)` 或 Testcontainers。

## 13.7 与 JPA 共存

一个项目里同时用 JPA 和 MyBatis 可以，但要注意：

- 两套事务管理器？默认都用 `DataSourceTransactionManager`，一般没问题。
- 实体注解不要混用（`@Entity` vs `@TableName`）。
- 二级缓存不要互相踩。
- 团队规范最好只选一种。

---

# 十四、MyBatis-Plus 快速入门

> MyBatis-Plus（MP）是 MyBatis 的增强工具：**只做增强、不做改变**，单表 CRUD 不用写 SQL。

## 14.1 依赖

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.18</version>
</dependency>
```

> [!warning] 选对 starter
> | Spring Boot | starter |
> |---|---|
> | 4.x | `mybatis-plus-spring-boot4-starter` |
> | 3.x | `mybatis-plus-spring-boot3-starter` |
> | 2.x | `mybatis-plus-boot-starter` |

## 14.2 配置

```yaml
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.demo.domain
  configuration:
    map-underscore-to-camel-case: true
  global-config:
    db-config:
      id-type: auto
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0
```

## 14.3 实体与 Mapper

```java
@TableName("users")
public class User {
    @TableId(type = IdType.AUTO)
    private Long id;

    private String userName;
    private Integer age;
    private String email;

    @TableLogic                 // 逻辑删除
    private Integer deleted;

    @Version                    // 乐观锁
    private Integer version;

    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdAt;

    // getter/setter 或 @Data
}

@Mapper
public interface UserMapper extends BaseMapper<User> {
    // 单表 CRUD 全部继承，不用写
    // 复杂 SQL 仍然写在 XML 里
}
```

## 14.4 BaseMapper 常用方法

| 方法 | 说明 |
|---|---|
| `insert(entity)` | 插入 |
| `deleteById(id)` | 按主键删（逻辑删除时是 update） |
| `updateById(entity)` | 按主键更新（**null 字段不更新**） |
| `selectById(id)` | 按主键查 |
| `selectList(wrapper)` | 条件查询 |
| `selectPage(page, wrapper)` | 分页 |
| `selectCount(wrapper)` | 计数 |

## 14.5 条件构造器

```java
import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;

// 查询：name like、age >=、按 id 倒序
LambdaQueryWrapper<User> qw = new LambdaQueryWrapper<User>()
        .like(StringUtils.hasText(name), User::getUserName, name)
        .ge(minAge != null, User::getAge, minAge)
        .orderByDesc(User::getId);

List<User> users = userMapper.selectList(qw);

// 分页
Page<User> page = new Page<>(1, 10);
Page<User> result = userMapper.selectPage(page, qw);
System.out.println(result.getTotal() + " / " + result.getRecords().size());
```

> [!tip] 条件参数版重载
> `like(condition, column, value)` 第一个参数为 false 时整个条件不拼接，省掉一堆 `if`。

## 14.6 IService / ServiceImpl

```java
public interface UserService extends IService<User> { }

@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService { }

// 使用
userService.save(user);
userService.getById(1L);
userService.lambdaQuery().ge(User::getAge, 18).list();
userService.lambdaUpdate().eq(User::getId, 1L).set(User::getAge, 20).update();
```

## 14.7 分页插件（必须注册）

```java
@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        return interceptor;
    }
}
```

> [!warning] 不注册分页插件
> `selectPage` 会退化成**查全表再内存分页**，数据量大直接 OOM。

## 14.8 自动填充

```java
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void insertFill(MetaObject metaObject) {
        strictInsertFill(metaObject, "createdAt", LocalDateTime.class, LocalDateTime.now());
        strictInsertFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
    }
    @Override
    public void updateFill(MetaObject metaObject) {
        strictUpdateFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
    }
}
```

## 14.9 MP 的坑

| 坑 | 说明 |
|---|---|
| `updateById` 忽略 null | 想把字段改成 null 要用 `UpdateWrapper.set("col", null)` |
| 逻辑删除后查不到 | 正常现象；需要查已删除要写自定义 SQL |
| 和 PageHelper 混用 | 重复分页，二选一 |
| Wrapper 拼接列名 | 用 `LambdaQueryWrapper` 防手写列名出错 |
| `@TableField(exist=false)` | 非数据库字段必须标，否则 MP 会当列 |
| 多表 join | MP 不擅长，写 XML |
| 批量插入 | 用 `saveBatch`（分批）或 XML foreach |

---

# 十五、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | namespace 写错 | `Invalid bound statement (not found)` | 等于接口全限定名 |
| 2 | XML 的 id 与方法名不一致 | 同上 | 保持一致 |
| 3 | XML 没被打包进 jar | 本地能跑，部署报错 | 放 `resources/mapper`，或配 `mapper-locations` |
| 4 | 多参数没加 `@Param` | `BindingException: Parameter 'name' not found` | 每个参数加 `@Param`，或编译加 `-parameters` |
| 5 | 用了 `${}` 接收用户输入 | SQL 注入 | 值一律 `#{}` |
| 6 | 排序字段用 `${}` 没白名单 | 注入 | 白名单校验 |
| 7 | resultMap 字段名写错 | 属性为 null | 对照列别名逐字段检查 |
| 8 | 驼峰没开 | `userName` 为 null | `map-underscore-to-camel-case: true` |
| 9 | 一对多没写 `<id>` | 结果重复 | resultMap 里加 `<id>` |
| 10 | 嵌套查询 N+1 | 慢 | join / 批量查 |
| 11 | 一级缓存读到旧数据 | 同一事务数据不一致 | `localCacheScope=STATEMENT` |
| 12 | 二级缓存跨实例不一致 | 脏数据 | 生产别开，用 Redis |
| 13 | PageHelper 分页错乱 | 页数不对 | `startPage` 后立刻查询 |
| 14 | 批量插入 SQL 过长 | `PacketTooBig` | 每批 500～1000 |
| 15 | 事务自调用 | 不回滚 | 拆类 / 注入代理 |
| 16 | `@Transactional` 加 private | 不生效 | 改 public |
| 17 | 多数据源扫描串库 | 查错库 | `@MapperScan` 指定 basePackages |
| 18 | 枚举存 ordinal | 顺序一变数据错 | 存 name 或自定义 code |
| 19 | Oracle 插入 null 报错 | `Invalid column type` | `jdbcTypeForNull=NULL` |
| 20 | MySQL 关键字当列名 | 语法错误 | 反引号或改名 |
| 21 | `like` 没处理 `%` | 注入通配符/全表扫 | 转义 `%` `_`，或前端限制 |
| 22 | 返回 `Map` 字段丢失 | 同名列覆盖 | 起别名，或用 DTO |
| 23 | 批量 `foreach` 传空集合 | SQL 语法错 | 先判空返回 |
| 24 | 大字段 `TEXT` 全查 | 慢、占内存 | 按需查列 |
| 25 | 时区不一致 | 时间差 8 小时 | 连接串 + JVM 时区统一 |

## 15.1 `Invalid bound statement` 排查顺序

1. XML 是否在 `mapper-locations` 能扫到的路径。
2. `namespace` 是否等于接口全限定名（大小写、包名）。
3. 方法名与 `<select id>` 是否一致。
4. 接口是否被扫描（`@Mapper` / `@MapperScan`）。
5. 编译后 `target/classes` 里有没有 XML 文件。

---

# 十六、最佳实践

1. **SQL 放 XML**，简单查询可用注解；团队统一风格。
2. **Entity 不直接返回前端**，用 DTO / VO，避免泄露字段和懒加载问题。
3. **参数一律 `@Param`**，可读性和稳定性都更好。
4. **禁止 `select *`**，只查需要的列。
5. **值用 `#{}`**，表名/排序列用 `${}` 时必须白名单。
6. **分页用物理分页**，深翻页用游标或延迟关联。
7. **批量操作分批**，避免大 SQL 和大事务。
8. **不开二级缓存**（多实例），缓存交给 Redis。
9. **慢 SQL 监控**：开 `logging.level...=debug` 或接 Druid 慢 SQL 日志。
10. **SQL 审查**：上线前用 `explain` 看执行计划，确认走索引。
11. **敏感字段脱敏**：日志、接口返回都别带手机号/身份证全量。
12. **写测试**：Mapper 层用 H2/Testcontainers 验证 SQL 正确性。

---

# 十七、学习路线与资源

## 17.1 两周计划

| 天 | 内容 |
|---|---|
| 1～2 | 快速上手（第二、三章）：跑通 H2 示例 |
| 3～4 | XML 基础（第五章）：CRUD、参数、resultMap |
| 5～6 | 动态 SQL（第七章）：条件查询、批量 |
| 7 | 关联映射（第六章）：一对一、一对多 |
| 8～9 | 缓存、分页、批量（第九～十一章） |
| 10 | 注解开发（第八章）+ Spring 集成（第十三章） |
| 11～12 | MyBatis-Plus（第十四章） |
| 13～14 | 做一个用户管理小项目（分页 + 条件查询 + 批量） |

## 17.2 练手项目

1. **用户管理**：条件分页查询、增删改、逻辑删除。
2. **订单查询**：多表 join、一对一/一对多映射、导出。
3. **批量导入**：Excel 解析 + 分批插入 + 事务。
4. **秒杀库存**：悲观锁/乐观锁、`update ... where stock > 0`。

## 17.3 资源

- 官方文档：<https://mybatis.org/mybatis-3/zh_CN/index.html>
- MyBatis-Spring-Boot：<https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/>
- MyBatis-Plus：<https://baomidou.com/>
- PageHelper：<https://pagehelper.github.io/>
- 《MyBatis 从入门到精通》—— 刘增辉

## 17.4 建议

1. **先写 SQL，再写映射**：在数据库客户端跑通，再搬进 XML。
2. **每写一个 Mapper 就写测试**：SQL 错在测试阶段发现，比线上便宜。
3. **看懂执行计划**：`explain` 是 SQL 优化的第一课。
4. **别过度封装**：MyBatis 的价值就是 SQL 可控，不要为了「通用」把 SQL 藏进层层抽象。
5. **MP 是提效工具，不是替代品**：复杂查询仍然要会写 XML。

---

# 附录 A：配置项速查

| 配置 | 说明 |
|---|---|
| `mybatis.mapper-locations` | XML 位置，多路径用逗号分隔 |
| `mybatis.type-aliases-package` | 实体包，XML 里可简写类名 |
| `mybatis.type-handlers-package` | TypeHandler 包 |
| `mybatis.config-location` | 老式主配置文件 |
| `mybatis.configuration.map-underscore-to-camel-case` | 下划线转驼峰 |
| `mybatis.configuration.cache-enabled` | 二级缓存总开关 |
| `mybatis.configuration.lazy-loading-enabled` | 延迟加载 |
| `mybatis.configuration.default-statement-timeout` | SQL 超时（秒） |
| `mybatis.configuration.jdbc-type-for-null` | null 的 JDBC 类型 |
| `mybatis.configuration.local-cache-scope` | `SESSION` / `STATEMENT` |
| `mybatis.executor-type` | `simple` / `reuse` / `batch` |
| `mybatis-plus.global-config.db-config.logic-delete-field` | 逻辑删除字段 |
| `mybatis-plus.global-config.db-config.id-type` | 主键策略 |

# 附录 B：注解速查

| 注解 | 作用 |
|---|---|
| `@Mapper` | 标记 Mapper 接口，交给 Spring 代理 |
| `@MapperScan` | 批量扫描 Mapper 接口 |
| `@Param` | 给 SQL 参数命名 |
| `@Select` / `@Insert` / `@Update` / `@Delete` | 注解写 SQL |
| `@Options` | 主键回填、超时、缓存等选项 |
| `@Results` / `@Result` / `@ResultMap` | 结果映射 |
| `@One` / `@Many` | 一对一 / 一对多嵌套查询 |
| `@SelectProvider` | 动态 SQL 提供者 |
| `@MappedTypes` | TypeHandler 支持的 Java 类型 |
| `@TableName` | MP：表名 |
| `@TableId` | MP：主键策略 |
| `@TableField` | MP：字段映射、自动填充 |
| `@TableLogic` | MP：逻辑删除 |
| `@Version` | MP：乐观锁 |
| `@EnumValue` | MP：枚举存储值 |

> [!tip] 相关笔记
> ORM 对照：[[Spring Data JPA 学习笔记]]；Web 基础：[[Web 开发基础 学习笔记]]；缓存：[[Redis 学习笔记]]。

> [!success] 最后
> MyBatis 的核心只有三件事：**SQL 写对、参数传对、结果映射对**。
> 把这三件事练熟，再学缓存、分页、MP 都是锦上添花。
> 遇到 `Invalid bound statement`，按 15.1 的顺序查，99% 能解决。
