## 一、问题背景

- **程序**：Go 语言编写，线上 4 核 CPU 被打满。
    
- **排查工具**：Go 自带的 `pprof`，配合 `top -H`、`GODEBUG=gctrace=1` 等。
    
- **核心方法**：抓取 CPU profile，生成火焰图，定位热点函数。
    

---

## 二、三次火焰图的发现与解读

### 第一次火焰图（28s，100% CPU）
![Pasted image 20260918132330](https://raw.githubusercontent.com/hdz637/obsidian-images/main/images/Pasted%20image%2020260918132330.png)

**热点**：`captchaBucketRefillLoop` → `producePreparedCaptcha` → `Generate` → `genChars` → `genRandChar`

**根因**：

1. **验证码生成算法低效**：逐字符随机 + 逐个去重（`helper.InArrayWithStr`、`memeqbody`、`memequal` 占比高）。
    
2. **随机源频繁从 `sync.Pool` 取/放**：`random.getPooledRnd`、`putPooledRnd`、`sync.(*Pool).Get/Put` 开销显著。
    
3. **预生成量可能过大**，补桶循环持续空转。
    

**优化方案**：

- 改用 **Fisher-Yates 洗牌算法**，天然不重复，消除去重开销。
    
- 每个 goroutine 持有本地 `*rand.Rand`，避免池化和锁竞争；或用 `math/rand/v2`。
    
- 补桶循环加**限流/退避**，桶满时 sleep，不空转。
    
- 如必须去重，用**位图/布尔数组**代替字符串遍历。
    

### 第二次火焰图（2.16s，100% CPU）
![Pasted image 20260918132350](https://raw.githubusercontent.com/hdz637/obsidian-images/main/images/Pasted%20image%2020260918132350.png)

**热点**：`http.(*conn).serve` → `zrpc` 拦截器链 → `gorm` → `pgx.conn.Connect` → `DialTCP` → `socket` → **`cgocall`**

**根因**：

1. **数据库连接频繁重建**，连接池参数不合理（`MaxOpenConns` 太小、`ConnMaxLifetime` 太短等）。
    
2. **DNS 解析走 CGO**（`cgocall` 高占比），每次建连都有系统调用开销。
    
3. **对外 HTTP 调用未复用连接**，反复 `dial`。
    

**优化方案**：

- 打印 `sqlDB.Stats()`，确认连接池是否频繁重建。
    
- 数据库 DSN **改用 IP**，避免 DNS 解析。
    
- 编译加 **`CGO_ENABLED=0`**，强制纯 Go 解析器。
    
- 调大 `MaxOpenConns` / `MaxIdleConns`，合理设置 `ConnMaxLifetime`。
    
- 对外 HTTP 共享全局 `http.Client` + 连接池。
    

### 第三次火焰图（120s，仅 610ms 样本）

![Pasted image 20260918132403](https://raw.githubusercontent.com/hdz637/obsidian-images/main/images/Pasted%20image%2020260918132403.png)

**现象**：热点全部是 `runtime.park_m`、`runtime.schedule`、`runtime.findRunnable`、`runtime.stealWork`、`runtime.netpoll` 等调度器空转。

**解读**：

- 120 秒只采到 610ms CPU 样本，**CPU 占用约 0.5%**，说明优化在采样时段内已生效。
    
- 但这只是**空闲态**的图，不能代表高负载或特定触发路径下的真实状态。
    

---

## 三、后续新发现的问题

### 1. 线上 CPU 仍然打满

- 第三次火焰图是“空闲态”，**采样时段恰好没在烧 CPU**，具有误导性。
    
- 需要**在 CPU 飙高时自动抓取**，推荐：
    
    - go-zero 的 **Pyroscope 持续性能分析**，设置 `CpuThreshold` 自动触发。
        
    - 手动在打满瞬间抓 `profile`、`goroutine`、`block`、`mutex`。
        
- 重点怀疑**高频定时器自旋**：微秒级 `time.Ticker` / `time.After` 会让调度器在 `findRunnable` 里反复检查 `timers`，形成空转。需全局搜索 `time.NewTicker`、`time.Tick`、`time.After`，检查间隔是否过短。
    
- 排查 **goroutine 泄漏**、**锁竞争**（block/mutex profile）、**go-zero etcd watch 重试死循环**等。
    

### 2. 配置未生效 / 容器未更新

- `docker compose up -d` 可能**只启动已有容器，不重建**。
    
- 挂载**单个文件**时，编辑器保存会改变 **inode**，容器仍指向旧文件。
    
- **解决**：
    
    - `docker compose up -d --force-recreate`
        
    - 或改挂载**目录**而非单个文件。
        
    - 或 `DOCKER_BUILDKIT=0` 禁用 BuildKit。
        

### 3. 离线构建卡在 `unpacking`

- 根因：BuildKit 试图联网校验/拉取基础镜像，离线环境无限等待。
    
- **解决**：
    
    - `export DOCKER_BUILDKIT=0`
        
    - `docker build --pull never`
        
    - 确保基础镜像已 `docker load`
        
    - `docker builder prune -a` 清理缓存
        

---

## 四、排查方法论总结（可复用）

|步骤|动作|目的|
|---|---|---|
|1|`top -H -p <pid>`|确认是 Go 进程，看线程分布|
|2|`GODEBUG=gctrace=1`|排除 GC 爆炸|
|3|抓 30s CPU profile|看 `top` 和火焰图|
|4|分类热点|业务函数 / 锁 / GC / syscall|
|5|抓 block/mutex/goroutine profile|排查锁竞争、阻塞、泄漏|
|6|高负载下再抓一次|避免被空闲态误导|
|7|改完对比验证|确认优化生效|

**常见热点与对策**：

- 业务函数 → 优化算法、循环、复杂度
    
- 锁相关 → 减小锁粒度、分片锁、原子操作
    
- GC/malloc → 减少分配、`sync.Pool`、预分配
    
- syscall/net → 加缓冲、批处理、复用连接
    
- 调度器空转 → 检查高频定时器、goroutine 泄漏
    

---

## 五、当前状态与待办

**已完成**：

- 定位并优化了验证码生成算法。
    
- 定位并优化了数据库连接池 / DNS / CGO 问题。
    
- 掌握了容器配置更新、离线构建的处理方式。
    

**待办**：

1. **在 CPU 打满瞬间抓取火焰图**，确认是否还有新热点（尤其是高频定时器、goroutine 泄漏）。
    
2. **确认优化后的代码/镜像真正上线**（`docker ps` 看创建时间、镜像 ID）。
    
3. **检查 go-zero 版本**，排查 etcd watch 等已知 CPU 热点。
    
4. **压测验证**：优化后 QPS / P99 是否稳定，CPU 是否真正下降。