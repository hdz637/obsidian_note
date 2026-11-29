# Backend 容器 CPU 飙升问题分析与处理

> 日期：2026-09-17  
> 范围：`backend_service` 部署到 Docker 后 CPU 异常升高  
> 现象：CPU 从约 24% → 101% → 201% → 396% 逐步爬升，最终接近打满多核

---

## 1. 问题现象

- `backend` 部署进容器后，宿主机/容器 CPU 利用率异常偏高。
- 初期观察可到约 **380%**（约 4 核打满）。
- 修复第一轮后降到约 **101%**，仍偏高。
- 继续观察发现：**不是恒定高位，而是随时间阶梯式上升**（24 → 101 → 201 → 396），典型“任务/连接/协程叠加”特征。

---

## 2. 排查思路

按“空闲也高 / 随时间爬升”优先查后台循环，而不是业务接口：

1. 有无 **busy loop / 无 sleep 的 for**
2. 有无 **超时遗弃协程**（`go` 生成 + `context` 超时但不取消）
3. 有无 **定时任务叠加**（ticker 里再 `go`，上一轮未结束又起新一轮）
4. 有无 **连接泄漏**（etcd 重建 client 不 Close）
5. 有无 **随数据膨胀变贵的全量扫描**（如 Redis `HGETALL`）

重点文件：

- `backend_service/internal/svc/captcha.go`
- `backend_service/internal/svc/captcha_slide.go`
- `backend_service/internal/svc/task.go`
- `backend_service/internal/svc/task_alarm.go`
- `backend_service/internal/svc/task_event.go`
- `backend_service/internal/svc/service_context.go`（`rebuildCmClients`）
- `backend_service/internal/logic/strategy_demand_calc.go`
- `backend_service/etc/backend-docker.yaml`（`VerifyImage: colors.jpg`）

---

## 3. 根因分析（按贡献排序）

### 3.1 验证码预生成：超时 + 遗弃协程（首轮主因，约 380%）

**背景变化**

| 项 | 之前 | 容器配置 |
|---|---|---|
| `VerifyImage` | 小图 `verify_image.png`（约 300×220） | `colors.jpg`（**3840×2160**，约 1.8MB） |
| 字体 | `simhei.ttf`（约 9.7MB） | 同左 |
| 补码循环 | 点选 | 点选 + **滑动** 两套 |

**错误模式**

```text
每 3 秒补码一次
  → context.WithTimeout(2s)
  → go doProduce()          // 超时后协程不会停
  → select 超时返回
  → sleep 后继续再开一个 go
```

冷启动要解码 4K JPEG + 解析大字体，经常超过 2s：

1. 超时返回，但后台生成仍在跑  
2. 下一轮再开新的生成协程  
3. 多个协程堵在 `sync.Once`，加载完一起 `Generate()`  
4. 点选 + 滑动双循环，叠满多核 → **~380% CPU**

即使后来改成串行，若仍“**桶满后先 Generate 再堵在 channel 上**”，也会长期占住约 1 核（表现为约 101%）。

---

### 3.2 CM RPC 客户端泄漏（解释 24→101→201→396 阶梯爬升）

`initCmRpcClients` 通过 etcd `Subscriber` 监听 converge 实例，`AddListener` 回调里调用 `rebuildCmClients`：

- 每次通知都 `zrpc.MustNewClient` / `NewClient`
- **从不 `Conn().Close()` 旧连接**
- 旧 gRPC 连接内部读写 / keepalive 协程残留

etcd 上服务注册、租约刷新等导致监听反复触发时，连接和协程数量随时间增加，CPU 呈 **一核一核往上加** 的阶梯形态。这与观测到的 24→101→201→396 高度吻合。

---

### 3.3 需量计算 fan-out（放大器）

- 每 30s 触发；旧实现 ticker 内再 `go demandCalcTask()`，可重叠。
- 内部对「电表 × 固定/滑差」再并发，单轮最多补算大量窗口并打 Taos。
- 单独不一定持续 380%，但会与验证码/连接泄漏叠加，拉高平均 CPU。

---

### 3.4 LAE 告警 Hash 全量拉取随数据膨胀

- 南向写入 Redis `LAE:running:alarm`。
- **未恢复告警**（`Restored=false`）故意留在 Hash 供监控读，不会被 consumer 删掉。
- Consumer 旧逻辑每次 `HGETALL` 全量 + JSON 反序列化。
- 活跃告警越多，单轮越贵；若再配合较短轮询间隔，CPU 会随运行时间缓慢。

---

### 3.5 其他次要问题

- 访问日志：每个写操作 `go LogCreate`，DB 慢时 goroutine 可堆积。
- 滑动窗口限流：`entries` map 只增不清理。
- Docker 日志级别 `debug` + OpenObserve：日志量偏大（一般不造成阶梯爬升，但增加噪音和 IO）。

---

## 4. 处理办法（已落地代码）

### 4.1 验证码

- 去掉「超时 + 遗弃 `go`」模式，改为**同步生成**。
- 点选 / 滑动共用 `captchaGenMu`，同一时刻只生成一张。
- 启动补码前 **预加载** 背景 / 字体 / 滑块素材。
- 桶容量 50 → **8**；补码间隔 3s → **5s**。
- **桶满先休眠，禁止“先 Generate 再堵 channel”**。
- 大图按长边缩到 **960** 再转 RGBA，降低内存与 GC。

涉及：`captcha.go`、`captcha_slide.go`、`service_context.go`（`initSth` 预加载）。

### 4.2 CM RPC 重建

- 实例列表排序后比较，**未变化则跳过重建**。
- 直连 `Target`，清空该 client 上的 Etcd/Endpoints，避免层层服务发现。
- 保存 `cmZrpcClients`，重建后 **`Conn().Close()` 旧连接**。
- 有实例但全部拨号失败时 **保留旧客户端**，避免瞬时失败清空可用连接。

涉及：`service_context.go` → `rebuildCmClients`。

### 4.3 需量计算

- ticker 内改为**同步**执行（配合 `TryLock` 防重入）。
- 电表计算改为**串行**。
- 单轮窗口上限 120 → **16**；周期 30s → **60s**。

涉及：`task.go`、`strategy_demand_calc.go`。

### 4.4 LAE 消费

- 告警 / 事件由 `HGETALL` 改为 **`HSCAN` 限量扫描**。
- 有数据时也 sleep（约 1s），避免 tight loop。
- 事件落库改为串行，限制单轮检查条数。

涉及：`task.go`、`task_alarm.go`、`task_event.go`。

### 4.5 其它收敛

- 访问日志异步写：信号量限制并发 **8**，过载丢弃。
- 滑动窗口限流：后台定期清理过期 key。
- 场站对账周期 30s → **60s**。
- `backend-docker.yaml` 日志级别 `debug` → **`info`**。

---

## 5. 部署注意

1. **必须重新编译并替换 backend 镜像/二进制**，只改 yaml 不够。  
2. `docker-compose.yml` 中 backend 挂载了宿主机目录：

   ```yaml
   - /home/gloyel/work/eal-volumes/backend/etc:/app/backend_service/etc
   ```

   因此容器内实际配置以**宿主机挂载目录**为准。若要改 `VerifyImage` / `Logging.Level`，需同步改挂载卷里的 yaml，而不仅是仓库里的 `backend-docker.yaml`。  
3. `VerifyImage` 仍可用 `colors.jpg`（代码已缩小缓存图）；若要进一步省资源，可改回小图 `verify_image.png`。

---

## 6. 验证建议

部署后观察：

```bash
docker stats eal-backend
```

预期：

- 启动瞬间可有短暂尖峰（加载字体/图片）。
- 空闲一段时间后 CPU 应稳定在较低水平（通常远低于 100%），**不应再随时间阶梯爬升**。

若仍爬升，抓 goroutine 确认是否泄漏：

```bash
# 若已暴露 pprof；否则可用 go tool pprof / 临时加 net/http/pprof
wget -qO- 'http://127.0.0.1:6060/debug/pprof/goroutine?debug=1' | head -80
```

关注：

- goroutine 总数是否持续增长  
- 日志是否反复出现 `created cm rpc client` / `cm rpc clients rebuilt`（频繁重建仍需查 etcd 注册是否抖动）  
- 是否大量 `captcha produce failed` / `slide captcha produce failed`

快速 A/B：

- 临时关掉 `Task.DemandCalc.Enable`  
- 临时把 `VerifyImage` 改回小 PNG  
- 观察 CPU 是否明显下降，用于确认残余贡献点

---

## 7. 经验小结

| 信号 | 更可能的原因 |
|---|---|
| 启动后很快打满多核 | CPU 密集生成 + 超时遗弃协程 / 大图冷加载 |
| 稳定占约 1 核 | 后台仍在持续生成或单线程重活 |
| **随时间 1 核、2 核、4 核阶梯上升** | **连接/协程泄漏或定时任务重叠叠加** |
| 随运行越来越慢/越来越贵 | 全量扫描随 Redis/DB 数据膨胀 |

处理原则：

1. 不要对不可取消的重活使用“超时就丢弃但协程继续跑”。  
2. 服务发现重建 client 必须关闭旧连接。  
3. 定时任务默认串行 + 防重入；补算要限流。  
4. 对会无限堆积的 Redis 结构（如未恢复告警）避免每次 `HGETALL`。

---

## 8. 相关改动文件清单

- `backend_service/internal/svc/captcha.go`
- `backend_service/internal/svc/captcha_slide.go`
- `backend_service/internal/svc/service_context.go`
- `backend_service/internal/svc/task.go`
- `backend_service/internal/svc/task_alarm.go`
- `backend_service/internal/svc/task_event.go`
- `backend_service/internal/logic/strategy_demand_calc.go`
- `backend_service/internal/logic/auth.go`
- `backend_service/internal/config/config.go`
- `backend_service/internal/server/http_interceptor.go`
- `backend_service/internal/server/http_ratelimit.go`
- `backend_service/util/env.go`
- `backend_service/etc/backend-docker.yaml`
- `backend_service/etc/backend-dev.yaml`

---

## 9. 补充：Windows 正常 / 容器逐渐打满（2026-09-17）

### 现象差异

| 环境 | CPU |
|---|---|
| 本地 Windows | 约 10%，稳定 |
| Docker 容器 | 随时间爬升直至打满 |

### 关键原因

1. **容器很可能仍在跑旧 Linux 二进制**  
   `Dockerfile` 是 `COPY backend`（预编译产物），不是现场 `go build`。  
   Windows 本地跑的是新代码；容器若未重新 `make build-backend-linux` + 重建镜像，修复不会生效。

2. **容器走 etcd 服务发现，Windows 虽也配了 etcd，但 compose 内 converge 租约抖动更频繁**  
   go-zero `Subscriber.OnAdd` 对重复 PUT 仍会 `notifyChange`。旧逻辑每次重建 gRPC client 且不 Close → 协程叠加爬升。

3. **仅 Linux 执行 `GetSystemRunInfo` → `cpu.Percent(200ms)`**  
   Windows 直接空返回；容器内系统页轮询会叠采样协程（次要）。

### 追加处理

- docker 配置 `ConvergeManagerRpc.Endpoints: [converge:8081]` **直连**，不再监听 etcd 重建客户端  
- etcd 模式增加 **800ms 防抖 + 串行重建**  
- CPU 占用改为 **单协程 1s 采样缓存**  
- 启动日志打印 `captcha=` / `cm_direct=`，便于确认新包已部署

### 正确部署命令（必须）

```bash
# 在仓库根目录
make build-backend-linux
docker compose build backend --no-cache
docker compose up -d backend

# 确认新包：日志应出现类似
# backend runtime goos=linux captcha=slide cm_direct=true ...
# cm rpc direct client ready endpoints=[converge:8081]
```

若挂载了宿主机 `eal-volumes/backend/etc`，请同步把其中的 `ConvergeManagerRpc` 改成 Endpoints 直连，并带上 `Captcha.Type`。
