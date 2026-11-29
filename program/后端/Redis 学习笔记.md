> [!info] 基于 **Redis 7/8 + Spring Data Redis 4.x + Spring Boot 4.2 + Java 21**
> Redis 是后端开发的「瑞士军刀」：缓存、分布式锁、限流、会话、排行榜、消息。
> 前置：[[SpringBoot 学习笔记]]、[[Spring Framework 学习笔记]]。
> 重点：**缓存一致性、分布式锁、缓存三大问题**，面试和实战都绕不开。

**目录**

- [[#一、Redis 是什么]]
- [[#二、安装与连接]]
- [[#三、五大数据类型与常用命令]]
- [[#四、Key 设计、过期与淘汰]]
- [[#五、持久化]]
- [[#六、高可用：主从、Sentinel、Cluster]]
- [[#七、Spring Data Redis]]
- [[#八、缓存实战]]
- [[#九、分布式锁]]
- [[#十、限流]]
- [[#十一、会话共享与消息]]
- [[#十二、常见坑清单]]
- [[#十三、最佳实践]]

---

# 一、Redis 是什么

## 1.1 定位

Redis（Remote Dictionary Server）是一个**内存键值数据库**，也常被当作缓存、消息中间件、分布式协调工具。

特点：

- 纯内存操作，读写极快（10 万+ QPS 单机）。
- 单线程处理命令（6.0 起 IO 多线程），无锁竞争。
- 丰富的数据结构（String、Hash、List、Set、ZSet、Bitmap、HyperLogLog、Geo、Stream）。
- 支持持久化（RDB/AOF）、主从、哨兵、集群。
- 支持 Lua 脚本、事务、发布订阅。

## 1.2 常见使用场景

| 场景 | 数据结构 |
|---|---|
| 缓存 | String / Hash |
| 分布式锁 | String（SET NX）+ Lua |
| 计数器、限流 | String（INCR） |
| 排行榜 | ZSet |
| 点赞、标签 | Set |
| 消息队列 | List / Stream / PubSub |
| 签到、布隆过滤器 | Bitmap / BitSet |
| UV 统计 | HyperLogLog |
| 附近的人 | Geo |
| 会话共享 | String / Hash |

## 1.3 Redis 为什么快

1. 纯内存。
2. 单线程避免锁和上下文切换。
3. IO 多路复用（epoll）。
4. 高效数据结构（跳表、压缩列表、渐进式 rehash）。

> [!warning] 单线程 ≠ 不会阻塞
> 一个慢命令（`KEYS *`、大 key 删除、复杂 Lua）会阻塞所有请求。
> 生产禁用 `KEYS`，大 key 要拆分。

---

# 二、安装与连接

## 2.1 Docker（推荐）

```bash
docker run -d --name redis \
  -p 6379:6379 \
  -v redis-data:/data \
  redis:8-alpine \
  redis-server --appendonly yes --requirepass "your-password"
```

```bash
docker exec -it redis redis-cli -a your-password
```

## 2.2 本地安装（macOS）

```bash
brew install redis
brew services start redis
redis-cli ping        # PONG
```

## 2.3 基本命令

```bash
redis-cli -h 127.0.0.1 -p 6379 -a password
> ping
PONG
> info server
> dbsize
> select 1          # 切换库（0-15）
> flushdb           # 清空当前库（危险！）
```

> [!warning] 生产禁用危险命令
> `FLUSHALL`、`FLUSHDB`、`KEYS *`、`CONFIG SET` 要在配置里 rename 或禁用。

---

# 三、五大数据类型与常用命令

## 3.1 String

最基础的类型，可存文本、数字、二进制（最大 512MB）。

```bash
SET user:1:name "张三"
GET user:1:name
SETNX lock:order:1 "1"          # 不存在才设置（分布式锁基础）
SET lock:order:1 "1" NX PX 30000  # 原子：不存在 + 30 秒过期
INCR article:1:views            # 原子自增
INCRBY stock:100 -1
DECR stock:100
MSET k1 v1 k2 v2
MGET k1 k2
APPEND log "line"
STRLEN user:1:name
```

典型用途：缓存对象 JSON、计数器、分布式锁、Session。

## 3.2 Hash

适合存对象的多个字段，可单独更新某个字段。

```bash
HSET user:1 name "张三" age 18 email "a@b.com"
HGET user:1 name
HMGET user:1 name age
HGETALL user:1
HDEL user:1 email
HINCRBY user:1 age 1
HEXISTS user:1 name
HKEYS user:1
HLEN user:1
```

> [!tip] Hash vs String 存 JSON
> 需要**部分更新**（只改 age）用 Hash；整存整取用 String + JSON 更简单。
> Hash 字段很多时也会变成大 key，注意拆分。

## 3.3 List

双向链表，适合队列、栈、最新列表。

```bash
LPUSH queue:order "o1" "o2"     # 左侧插入
RPUSH queue:order "o3"          # 右侧插入
LPOP queue:order                # 左侧弹出
RPOP queue:order
LRANGE queue:order 0 -1         # 全部
LLEN queue:order
BLPOP queue:order 5             # 阻塞弹出（最多 5 秒）
LTRIM queue:order 0 99          # 只保留前 100 个
```

典型用途：简单队列、最新 N 条、消息列表。

> [!warning] List 做队列不可靠
> 消费者崩溃会丢消息；需要 ACK/重试就用 Stream 或专业 MQ。

## 3.4 Set

无序不重复集合，支持交并差。

```bash
SADD article:1:likes 1001 1002
SREM article:1:likes 1002
SMEMBERS article:1:likes
SISMEMBER article:1:likes 1001
SCARD article:1:likes
SINTER set:a set:b            # 交集
SUNION set:a set:b            # 并集
SDIFF set:a set:b             # 差集
SRANDMEMBER set:a 3           # 随机取 3 个
```

典型用途：点赞、标签、共同好友、抽奖。

## 3.5 ZSet（Sorted Set）

每个元素带 score，按 score 排序，底层跳表。

```bash
ZADD leaderboard 100 "张三" 90 "李四" 80 "王五"
ZRANGE leaderboard 0 -1 WITHSCORES     # 升序
ZREVRANGE leaderboard 0 2 WITHSCORES   # 降序前 3
ZSCORE leaderboard "张三"
ZINCRBY leaderboard 5 "张三"
ZRANK leaderboard "张三"               # 排名（升序，从 0 开始）
ZREVRANK leaderboard "张三"
ZRANGEBYSCORE leaderboard 80 100
ZREM leaderboard "王五"
ZCARD leaderboard
```

典型用途：排行榜、延迟队列（score 存时间戳）、热搜。

## 3.6 其他类型

| 类型 | 用途 | 命令 |
|---|---|---|
| Bitmap | 签到、活跃用户 | `SETBIT`、`GETBIT`、`BITCOUNT` |
| HyperLogLog | 基数统计（UV） | `PFADD`、`PFCOUNT` |
| Geo | 地理位置 | `GEOADD`、`GEOSEARCH` |
| Stream | 消息队列（支持消费组） | `XADD`、`XREADGROUP`、`XACK` |

```bash
# 签到：第 100 天签到
SETBIT sign:user:1 99 1
BITCOUNT sign:user:1

# UV
PFADD uv:2026-11-29 user1 user2 user3
PFCOUNT uv:2026-11-29

# 附近
GEOADD shops 116.40 39.90 "shop1"
GEOSEARCH shops FROMMEMBER shop1 BYRADIUS 5 km ASC
```

---

# 四、Key 设计、过期与淘汰

## 4.1 Key 命名规范

```
业务:对象:ID:字段
user:1001:profile
order:20261129:10086
cache:product:2001
lock:order:10086
```

- 用冒号分层，见名知意。
- 不要太长（占内存），也不要太短（冲突）。
- 避免特殊字符和空格。

## 4.2 过期时间

```bash
EXPIRE user:1:profile 3600      # 1 小时后过期
TTL user:1:profile              # 剩余秒数（-1 永不过期，-2 不存在）
PERSIST user:1:profile          # 移除过期时间
SET session:abc "..." EX 1800   # 设置值同时过期
```

> [!warning] 过期不是精确删除
> Redis 用「惰性删除 + 定期删除」，过期 key 可能短暂仍占内存。
> 大量 key 同时过期会造成缓存雪崩，过期时间加随机值。

## 4.3 内存淘汰策略

```bash
maxmemory 2gb
maxmemory-policy allkeys-lru
```

| 策略 | 说明 |
|---|---|
| `noeviction` | 不淘汰，写入报错（默认） |
| `allkeys-lru` | 所有 key 按 LRU 淘汰（缓存常用） |
| `allkeys-lfu` | 按访问频率淘汰 |
| `volatile-lru` | 只淘汰有过期时间的 |
| `volatile-ttl` | 优先淘汰快过期的 |
| `allkeys-random` | 随机淘汰 |
| `volatile-random` | 随机淘汰有过期时间的 |

> [!tip] 缓存场景
> 用 `allkeys-lru` 或 `allkeys-lfu`；不要把 Redis 当数据库用 `noeviction`。

---

# 五、持久化

## 5.1 RDB（快照）

- 定时把内存数据 dump 到磁盘（`dump.rdb`）。
- 优点：文件小、恢复快、适合备份。
- 缺点：可能丢最后一次快照后的数据。

```conf
save 900 1
save 300 10
save 60 10000
```

## 5.2 AOF（追加日志）

- 每条写命令追加到日志，重启重放。
- 优点：数据更安全（可配 `appendfsync everysec`）。
- 缺点：文件大、恢复慢。

```conf
appendonly yes
appendfsync everysec
auto-aof-rewrite-percentage 100
```

## 5.3 混合持久化

Redis 4.0+ 支持 RDB + AOF 混合：AOF 重写时前半部分用 RDB 格式，后半部分增量命令。

```conf
aof-use-rdb-preamble yes
```

> [!tip] 怎么选
> 缓存可以只开 RDB（丢了能重建）；有状态数据（Session、队列）开 AOF + RDB。
> 但**不要用 Redis 存唯一数据**，它终究是内存数据库。

---

# 六、高可用：主从、Sentinel、Cluster

## 6.1 主从复制

```
Master（写） → Slave（读）
```

- Slave 通过 `replicaof` 同步。
- 读写分离提升读吞吐。
- 主挂了对需要手动切换。

```conf
replicaof 127.0.0.1 6379
```

## 6.2 Sentinel（哨兵）

- 监控主从，主挂了自动选新主。
- 客户端通过 Sentinel 获取当前主地址。
- 解决高可用，不解决容量。

```conf
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
```

## 6.3 Cluster（集群）

- 数据分片（16384 个槽）。
- 每个主节点负责一部分槽，从节点做副本。
- 解决容量和吞吐，但多 key 操作受限（同一槽）。

```bash
redis-cli --cluster create 127.0.0.1:7000 ... --cluster-replicas 1
```

> [!warning] Cluster 的限制
> `MGET`、`SUNION`、Lua 脚本涉及多个 key 时，必须保证 key 在同一槽（用 hash tag `{user:1}:name`）。
> 事务也不能跨槽。

## 6.4 选型

| 方案 | 高可用 | 分片 | 复杂度 |
|---|---|---|---|
| 单机 | ❌ | ❌ | 低 |
| 主从 | 手动 | ❌ | 低 |
| Sentinel | ✅ | ❌ | 中 |
| Cluster | ✅ | ✅ | 高 |
| 云 Redis | ✅ | ✅ | 低（托管） |

---

# 七、Spring Data Redis

## 7.1 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

默认客户端是 **Lettuce**（基于 Netty，线程安全、支持异步）。

## 7.2 配置

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password: ${REDIS_PASSWORD:}
      database: 0
      timeout: 3s
      lettuce:
        pool:
          max-active: 8
          max-idle: 8
          min-idle: 0
          max-wait: 1s
```

## 7.3 RedisTemplate

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);

        StringRedisSerializer keySerializer = new StringRedisSerializer();
        template.setKeySerializer(keySerializer);
        template.setHashKeySerializer(keySerializer);

        // 值用 JSON，跨语言/可读性好
        template.setValueSerializer(RedisSerializer.json());
        template.setHashValueSerializer(RedisSerializer.json());

        template.afterPropertiesSet();
        return template;
    }
}
```

```java
@Service
public class UserCache {

    private final RedisTemplate<String, Object> redis;

    public UserCache(RedisTemplate<String, Object> redis) {
        this.redis = redis;
    }

    public void save(UserDto user) {
        redis.opsForValue().set("user:" + user.id(), user, Duration.ofMinutes(30));
    }

    public UserDto get(long id) {
        Object value = redis.opsForValue().get("user:" + id);
        return value instanceof UserDto dto ? dto : null;
    }

    public void delete(long id) {
        redis.delete("user:" + id);
    }
}
```

> [!tip] 存 JSON 字符串更省心
> 如果不想处理泛型/类型信息，直接 `StringRedisTemplate` 存 JSON 字符串，读出来自己反序列化。
> 跨语言、跨版本都稳定。

## 7.4 常用 API

```java
redis.opsForValue().set("k", "v");
redis.opsForValue().get("k");
redis.opsForValue().increment("counter");
redis.opsForHash().put("user:1", "name", "张三");
redis.opsForHash().get("user:1", "name");
redis.opsForList().leftPush("queue", "task");
redis.opsForList().rightPop("queue");
redis.opsForSet().add("tags", "java", "spring");
redis.opsForZSet().add("rank", "张三", 100);
redis.opsForZSet().reverseRange("rank", 0, 9);
redis.expire("k", Duration.ofMinutes(10));
```

## 7.5 Pipeline 与事务

**Pipeline**：批量发送命令，减少 RTT（不保证原子性）。

```java
redis.executePipelined((RedisCallback<Object>) connection -> {
    for (int i = 0; i < 1000; i++) {
        connection.stringCommands().set(("k:" + i).getBytes(), "v".getBytes());
    }
    return null;
});
```

**事务**：`MULTI/EXEC`，命令按顺序执行，但不支持回滚（运行时错误不会撤销已执行命令）。

```java
redis.execute(new SessionCallback<>() {
    @Override
    public Object execute(RedisOperations operations) {
        operations.multi();
        operations.opsForValue().increment("a");
        operations.opsForValue().increment("b");
        return operations.exec();
    }
});
```

> [!warning] Redis 事务很弱
> 它只保证「不被其他命令插入」，不保证原子回滚。复杂逻辑用 Lua 脚本。

## 7.6 Lua 脚本

```java
DefaultRedisScript<Long> script = new DefaultRedisScript<>(
    "if redis.call('get', KEYS[1]) == ARGV[1] then " +
    "  return redis.call('del', KEYS[1]) " +
    "else return 0 end", Long.class);

Long result = redis.execute(script, List.of("lock:order:1"), "token-123");
```

Lua 在 Redis 中原子执行，适合「判断 + 操作」的组合。

---

# 八、缓存实战

## 8.1 Cache-Aside 模式

```
读：先查缓存 → 命中返回 → 未命中查库 → 写缓存 → 返回
写：先更新数据库 → 删除缓存（不是更新缓存）
```

为什么删除而不是更新缓存：

- 更新缓存可能写入旧值（并发）。
- 缓存可能被其他逻辑重建，删除更简单。
- 懒加载：下次读再重建。

## 8.2 Spring Cache + Redis

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(RedisSerializer.json()));

        return RedisCacheManager.builder(factory)
                .cacheDefaults(config)
                .withCacheConfiguration("user",
                        RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(30)))
                .build();
    }
}
```

```java
@Service
public class UserService {

    @Cacheable(cacheNames = "user", key = "#id", unless = "#result == null")
    public UserDto get(long id) { return loadFromDb(id); }

    @CachePut(cacheNames = "user", key = "#user.id()")
    public UserDto update(UserDto user) { return save(user); }

    @CacheEvict(cacheNames = "user", key = "#id")
    public void delete(long id) { ... }
}
```

> [!warning] @Cacheable 自调用失效
> 同类方法调用不走代理，缓存不生效（和事务一样）。

## 8.3 缓存三大问题

| 问题 | 现象 | 解决 |
|---|---|---|
| 穿透 | 查不存在的数据，每次都打库 | 缓存空值（短 TTL）、布隆过滤器、参数校验 |
| 击穿 | 热点 key 过期瞬间大量请求打库 | 互斥锁重建、逻辑过期、永不过期+后台更新 |
| 雪崩 | 大量 key 同时过期/Redis 挂了 | 过期时间加随机、多级缓存、限流降级、高可用 |

### 缓存空值

```java
UserDto user = loadFromDb(id);
if (user == null) {
    redis.opsForValue().set(key, NULL_MARKER, Duration.ofMinutes(1));
}
```

### 互斥锁重建

```java
public UserDto get(long id) {
    UserDto cached = getFromCache(id);
    if (cached != null) return cached;

    String lockKey = "lock:user:" + id;
    if (tryLock(lockKey, 3, TimeUnit.SECONDS)) {
        try {
            cached = getFromCache(id);        // 双重检查
            if (cached != null) return cached;
            UserDto db = loadFromDb(id);
            putCache(id, db);
            return db;
        } finally {
            unlock(lockKey);
        }
    }
    // 没抢到锁：短暂等待/返回降级数据
    return null;
}
```

## 8.4 缓存一致性

| 方案 | 说明 | 一致性 |
|---|---|---|
| 先更库再删缓存 | 最常用 | 最终一致 |
| 延迟双删 | 更新后延时再删一次 | 降低脏读窗口 |
| 订阅 binlog（Canal） | 异步删缓存 | 最终一致 |
| 强一致 | 加锁/串行化 | 性能差 |

> [!warning] 先删缓存再更库
> 并发下会把旧值写回缓存，导致长期脏数据。推荐「先更库，再删缓存」。

## 8.5 多级缓存

```
本地缓存（Caffeine） → Redis → 数据库
```

- 本地缓存抗热点，Redis 做共享。
- 注意本地缓存的一致性（广播失效/短 TTL）。

---

# 九、分布式锁

## 9.1 手写 Redis 锁

```java
public boolean tryLock(String key, String token, Duration ttl) {
    return Boolean.TRUE.equals(
            redis.opsForValue().setIfAbsent(key, token, ttl));
}

public void unlock(String key, String token) {
    DefaultRedisScript<Long> script = new DefaultRedisScript<>(
        "if redis.call('get', KEYS[1]) == ARGV[1] then " +
        "  return redis.call('del', KEYS[1]) " +
        "else return 0 end", Long.class);
    redis.execute(script, List.of(key), token);
}
```

要点：

1. `SET NX PX` 必须**原子**（不要 `SETNX` 后再 `EXPIRE`）。
2. value 用唯一 token（UUID），解锁时校验，防止误删别人的锁。
3. 解锁用 Lua，保证「判断 + 删除」原子。
4. 过期时间要大于业务执行时间，否则锁提前释放。

> [!warning] 锁过期了业务还没跑完
> 需要「看门狗」自动续期（Redisson 的 `RLock`），或把任务拆小、设置合理 TTL。

## 9.2 Redisson

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
    <version>4.8.0</version>
</dependency>
```

```java
@Service
public class OrderLockService {

    private final RedissonClient redisson;

    public OrderLockService(RedissonClient redisson) {
        this.redisson = redisson;
    }

    public void handle(long orderId) {
        RLock lock = redisson.getLock("lock:order:" + orderId);
        boolean locked = false;
        try {
            locked = lock.tryLock(3, 10, TimeUnit.SECONDS);
            if (!locked) throw new BizException("LOCK_FAILED", "操作太频繁");
            // 业务
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            if (locked && lock.isHeldByCurrentThread()) lock.unlock();
        }
    }
}
```

Redisson 的优势：

- 看门狗自动续期（默认 30 秒，每 10 秒续一次）。
- 可重入。
- 支持公平锁、读写锁、信号量、闭锁。

## 9.3 Redlock 的争议

Redis 官方提出 Redlock（多节点多数派加锁），但分布式系统专家（Martin Kleppmann）指出它在时钟漂移、GC 暂停下不安全。

> [!warning] 不要迷信 Redlock
> 对一致性要求极高的场景（金融扣款），用数据库行锁/乐观锁 + 唯一约束更可靠。
> Redis 锁适合「防重复操作」，不适合「强一致互斥」。

## 9.4 锁的选型

| 场景 | 方案 |
|---|---|
| 防重复提交 | Redis SET NX + 短 TTL |
| 定时任务单实例执行 | Redis 锁 / 调度中心 |
| 库存扣减 | 数据库行锁/乐观锁 + Redis 预扣 |
| 强一致 | 数据库锁 / ZooKeeper / etcd |

---

# 十、限流

## 10.1 固定窗口

```lua
local current = redis.call('INCR', KEYS[1])
if current == 1 then
  redis.call('PEXPIRE', KEYS[1], ARGV[1])
end
if current > tonumber(ARGV[2]) then
  return 0
end
return 1
```

```java
Long allowed = redis.execute(script, List.of("rate:user:" + userId),
        String.valueOf(60_000), "100");
```

问题：窗口边界可能放行 2 倍流量。

## 10.2 滑动窗口

用 ZSet 存请求时间戳：

```lua
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, now - window)
local count = redis.call('ZCARD', KEYS[1])
if count >= limit then return 0 end
redis.call('ZADD', KEYS[1], now, now .. ':' .. math.random())
redis.call('PEXPIRE', KEYS[1], window)
return 1
```

## 10.3 令牌桶

- 匀速生成令牌，请求拿令牌。
- 允许突发（桶容量）。
- 实现：Redis + Lua，或 Guava `RateLimiter`（单机）。

## 10.4 网关限流

见 [[Spring Cloud 学习笔记#6.8 网关限流]]，用 `RequestRateLimiter` + Redis。

## 10.5 限流维度

| 维度 | 示例 |
|---|---|
| 用户 | `rate:user:{id}` |
| IP | `rate:ip:{ip}` |
| 接口 | `rate:api:/order/create` |
| 全局 | `rate:global` |

> [!tip] 限流要配合降级
> 限流后返回 429 + 友好提示，别让用户看到堆栈。

---

# 十一、会话共享与消息

## 11.1 Spring Session + Redis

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
    timeout: 30m
```

多实例部署时，Session 自动存 Redis，任意实例都能读到。

## 11.2 发布订阅（Pub/Sub）

```bash
SUBSCRIBE order-events
PUBLISH order-events "order-created:1001"
```

```java
@Configuration
public class RedisPubSubConfig {

    @Bean
    public RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                                   MessageListener listener) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(listener, new ChannelTopic("order-events"));
        return container;
    }
}
```

缺点：不持久化，订阅者离线就丢消息。

## 11.3 Stream（可靠消息）

```bash
XADD orders * orderId 1001 status CREATED
XGROUP CREATE orders order-group $ MKSTREAM
XREADGROUP GROUP order-group consumer-1 COUNT 10 BLOCK 5000 STREAMS orders >
XACK orders order-group <message-id>
```

- 支持消费组、ACK、重试（XPENDING/XCLAIM）。
- 比 List 可靠，比专业 MQ 轻量。

> [!tip] 什么时候用 MQ
> 需要高可靠、顺序、事务消息、延迟消息时，用 RabbitMQ/Kafka/RocketMQ，别硬用 Redis。

---

# 十二、常见坑清单

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | `KEYS *` | Redis 卡死 | 用 `SCAN` 渐进遍历 |
| 2 | 大 key | 删除/读取阻塞 | 拆分、`UNLINK` 异步删 |
| 3 | 热 key | 单节点打满 | 本地缓存、key 打散、集群 |
| 4 | 缓存与库不一致 | 读到旧数据 | 先更库再删缓存、延迟双删 |
| 5 | 缓存穿透 | 一直打库 | 空值缓存、布隆过滤器 |
| 6 | 缓存雪崩 | 大量 key 同时过期 | 随机 TTL、多级缓存 |
| 7 | 锁误删 | 删了别人的锁 | token + Lua |
| 8 | 锁提前过期 | 并发进入 | 看门狗/合理 TTL |
| 9 | `SETNX` + `EXPIRE` 非原子 | 死锁 | `SET NX PX` |
| 10 | Redis 事务当回滚 | 部分执行 | 用 Lua |
| 11 | 序列化不一致 | 乱码/反序列化失败 | 统一序列化器 |
| 12 | 用 Redis 存唯一数据 | 丢数据 | 数据库为准，Redis 做缓存 |
| 13 | 连接池太小 | 等待超时 | 调大 pool + 排查慢命令 |
| 14 | Cluster 多 key | CROSSSLOT 错误 | hash tag 同槽 |
| 15 | 过期时间集中 | 雪崩 | 加随机值 |
| 16 | 持久化没开 | 重启全丢 | RDB/AOF 按需 |
| 17 | 内存满了写失败 | OOM/报错 | 配 maxmemory + 淘汰策略 |
| 18 | 明文密码 | 泄露 | 环境变量/密钥管理 |

## 12.1 大 key 排查

```bash
redis-cli --bigkeys
redis-cli --hotkeys          # 需要 LFU 策略
MEMORY USAGE user:1:profile
```

大 key 处理：

- String > 10KB、Hash/List/Set/ZSet > 5000 元素要警惕。
- 拆分：`user:1:profile` 拆成多个 key，或分页。
- 删除用 `UNLINK`（后台线程释放）。

---

# 十三、最佳实践

1. **Key 有命名规范**，带业务前缀和 TTL。
2. **所有缓存设置过期时间**，加随机抖动。
3. **缓存只存热点数据**，别把 Redis 当数据库。
4. **先更库再删缓存**，接受最终一致。
5. **分布式锁用 Redisson**，别手写复杂逻辑。
6. **限流用 Lua 保证原子**。
7. **禁用危险命令**，生产最小权限。
8. **监控内存、命中率、慢查询、连接数**。
9. **Cluster 注意多 key 同槽**。
10. **持久化按数据重要性选择**。
11. **序列化统一**（JSON 优先，跨语言）。
12. **压测再上线**，别拍脑袋估容量。

> [!success] 最后
> Redis 用起来简单，用好很难：**缓存一致性、大 key、热 key、锁的边界**是四个深坑。
> 先把缓存和锁写对，再谈集群和性能调优。
