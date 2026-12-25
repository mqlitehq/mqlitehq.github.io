# Turso / libSQL：并发与嵌入式副本（MQLITE-4）

本指南记录 `main` 上面向 v0.4.4 发布目标的行为（包括四级写入准入、`503 unavailable` / `ErrUnavailable` 分类、1-RTT 快速路径、写组合并、有界远程 Peek-Lock 批量领取，以及托管 Go `Receiver` 中逐成员的过期租约隔离）。打标签后的 v0.4.4 准确快照见 [v0.4.4 Turso 指南](https://github.com/mqlitehq/mqlite/blob/v0.4.4/docs/turso.md)，已安装的 v0.4.3 broker 请见 [v0.4.3 Turso 指南](https://github.com/mqlitehq/mqlite/blob/v0.4.3/docs/turso.md)，v0.4.2 请见 [v0.4.2 Turso 指南](https://github.com/mqlitehq/mqlite/blob/v0.4.2/docs/turso.md)；各版本的行为变化见 [CHANGELOG.md](../CHANGELOG.md)。

MQLite 在本地 SQLite 文件和远程
[Turso](https://turso.tech)/libSQL 数据库上运行同一套引擎——设置 `MQLITE_DB=libsql://<db>.turso.io`
（以及 `MQLITE_DB_AUTH_TOKEN`）即可。远程路径**不依赖 CGO**：它通过 `libsql-client-go` 使用
基于 HTTP 的 Hrana 协议，因此单个静态二进制仍然没有原生依赖。
本文记录并发处理方式，以及为何**不采用**嵌入式副本。

## 后端语义一致性契约

存储选择属于部署细节，不是另一种 API 模式。在已提交状态、broker 时间和请求相同的前提下，
本地 SQLite 和远程 Turso/libSQL **必须**产生相同的成功结果、校验结果、消息／资源
状态转换和逻辑哨兵错误。因此，运维人员更换 broker 的数据库 DSN 后，HTTP 状态／错误码映射
以及 Go SDK 的 `errors.Is` 行为都不会改变。具体而言，调度、投递计数、结算（settlement）、
排序、去重、主题扇出、删除和 TTL 使用同一套引擎契约。

这里的一致性指确定性的队列行为，并不表示本地文件和网络服务具有相同的故障或性能边界。
已记录的差异属于运维或故障边界：

- 远程往返造成的延迟、吞吐量和暂时可用性差异；
- 远程传输／存储故障，包括写入可能已经提交、但确认回执丢失时的 `ErrOutcomeUnknown`；
- 存储故障期间的重试和取消机制——尤其是远程事务发件箱的回调可能执行多次，其效果必须
  限定在事务内；
- 部署和维护控制：本地文件锁、SQLite 同步模式、文件大小统计和压缩整理在远程端没有
  完全相同的操作；Turso 仍然要求只有一个逻辑上的 MQLite 所有者，但无法使用本地操作系统锁；
  以及
- 明确属于运维观测的信息，例如后端标识和连接池数据。

这些差异**不得**悄然改变成功操作的队列语义，也不得将文档规定的逻辑错误变成后端特有的错误。
每个 PR 都运行不依赖外部环境的测试，约束共享引擎与错误映射；需要凭据的 nightly 测试则通过
真实 Turso 数据库，对比具有代表性的生命周期、并发、结算、访问密钥和 TTL 契约。

## 并发模型

两种模式下 MQLite 都只有**一个逻辑所有者**：每个数据库恰好有一个活跃的 MQLite broker 或
嵌入式 `Engine`。替换所有者时，必须先停止旧进程、确认其已经退出，再启动新进程。
不要让滚动替换中的新旧进程同时访问同一个数据库。不同存储模式的区别在于连接池：

| | 本地文件 / `:memory:` | `libsql://`（HTTP Hrana） | `ws://` / `wss://` |
|---|---|---|---|
| 写入所有权 | 1 个连接 = 本地写入器（文件锁，MQLITE-6） | 一个 broker 拥有 4 连接池；Turso 串行提交 | 相同的远程所有权要求 |
| 写入连接池 | MaxOpen=1, MaxIdle=1 | MaxOpen=4, MaxIdle=0 | MaxOpen=4, MaxIdle=2 |
| 观测 | 文件：1 个只读连接；`:memory:`：写入连接 | 由提供方支持的连接池 | 由提供方支持的连接池 |
| 生命周期 | ConnMaxLifetime=0 | 每次 `database/sql` 连接租借使用一个逻辑 Hrana 连接 | IdleTime=3s, Lifetime=55s |
| 物理连接复用 | SQLite 连接保持打开 | `http.DefaultTransport` 仍然复用 TCP/TLS 连接 | 对 WebSocket 连接本身进行池化 |

在单个 MQLite 进程内使用小型远程连接池是安全的，因为 Turso 主节点会将各连接的写入串行化；
这不意味着同时运行两个 broker 或嵌入式 `Engine` 实例也是安全的。在 v0.4.4+（v0.4.3 中不含此机制）中，单个远程 `Engine` 内的变更操作会经由一个四级有界单写入者 FIFO 准入队列（`renew > urgent > normal > background`，默认等待者上限 `1024`）串行准入，避免并发调用方跨越 HTTP 往返彼此在 `SQLITE_BUSY` 上碰撞；同时普通只读快照（`Peek`、`Stats`、`Observe`、`ListSubscriptionsWithOptions`，以及只读空队列／维护探针）留在连接池的其余连接上执行，不占用写入队列。在 v0.4.4+ 的 `libsql://`（HTTP Hrana）路径上：

- **空闲维护与空 `Receive` 轮询**（包括携带 `AttemptID` 的托管 `Receiver` 轮询）会先执行带索引的只读存储探针，无到期或可领取消息时不申请写入许可。
- **单操作 1-RTT 写入快速路径**会为直连队列和主题的 `SendOne` / `Schedule` 执行带围栏条件的单语句 `INSERT ... SELECT ... RETURNING`（覆盖单个及最多 `32` 个活跃订阅的多订阅扇出，支持不依赖时间的过滤器、每订阅 TTL 上限及排序模式），为 0 匹配的过滤主题发布提供 1-RTT 只读清单围栏（零写入许可），为冷启动突发提供按地址 singleflight 的只读连接池路由预热，为单目标 `dedup_window_ms > 0` 发送和 `Complete` 提供 1-RTT 事务性 Hrana 批次，并为单消息 `PeekLock` 领取提供 1-RTT 带围栏的 `UPDATE ... RETURNING`；任何缓存元数据或订阅清单漂移都会返回零行并干净回退到 `inTx`。
- **有界远程 Peek-Lock 批量 `Receive`**（无论是否携带 `receive_attempt_id`，涵盖先发后收与驻留通知唤醒），清晰区分客户端 RPC、存储只读探针、存储写入批次与唤醒分支：
  - 对于 `max_messages == 1`（或 `strict_fifo`）且由本地通知唤醒的客户端 `Receive` 请求，直接尝试 1-RTT 存储写入而不额外做只读探针；若其他消费者抢先领走该消息，则通过只读连接池探针确认并重新驻留，不开启写事务。
  - 对于 `max_messages >= 2` 的客户端 `Receive` 请求（无论先发后收还是由通知唤醒），先执行一次只读存储探针统计可领取的活跃消息并检查有效 `receive_attempt_id`，随后在单次存储写往返中通过一个事务性 Hrana 写入批次领取最多 `min(max_messages, active_count, 16)` 条消息（且受最坏响应大小预算约束）——唤醒后总计不超过两次存储往返。
  - 当请求 `max_messages > 16`（`max_messages` 最大允许 256）时，每次远程 Peek-Lock 往返最多返回 16 条消息，而不是回退到 `O(max * RTT)` 的交互式事务去阻塞远程写入者并导致早领租约在返回前过期；调用方循环拉取剩余消息即可。已有的 Peek-Lock `receive_attempt_id` 重试在只读探针后同样只需一次远程写往返（共享同一 `(queue, receive_attempt_id)` 的并发重试会合并到单一 leader 写入之后，并在只读连接池上并行验证／重放有效批次）：只要所有已保存租约在返回时刻仍有效归属，该往返即原样重放原始 token 与截止时间（若 `Renew` 已将租约延后超过原截止时间，则重放当前续期后的截止时间），而不领取新消息；一旦任意已保存租约过期（包括跨越存储往返本身）、已结算或失去所有权，则原子清除陈旧尝试记录（保持其他仍有效租约不受影响），并在同一 `receive_attempt_id` 下领取一批新的有界消息（最多 16 条）。远程 `ReceiveDeferred`（`Pick`）同样在单次事务性 Hrana 流水线往返中锁定最多 16 个不重复正整数序号，而不是逐条串行事务。在返回任何 Peek-Lock 响应（引擎或 HTTP `200`）前，broker 都会校验每条返回消息的 `locked_until_ms` 严格大于当前 broker 时钟／`X-Mqlite-Server-Time-Ms`：若已提交批次仅部分过期，则保留并返回仍有效的成员，并对刚签发但未返回的过期 token 执行尽力原子 CAS 回退（`WHERE state='locked' AND lock_token=?`）；若新提交的全部租约在返回前均已过期，则执行同样的 CAS 回退并在远程存储返回 `ErrOutcomeUnknown`（`503 outcome_unknown`）、在本地存储返回 `500 internal`——绝不返回仅严格保留给可证实未提交写入的 `ErrUnavailable`（`503 unavailable`）。仅当调低的响应大小预算连两条最坏情况消息都装不下、调用 `ReceiveAndDelete` 或命中旧版／回退重放时，才走交互式事务路径（且清除了陈旧 Peek-Lock 尝试的回退也会重新进入有界 1-RTT 领取路径，而非执行 `O(max * RTT)` 交互循环）。
- **待处理写组合并**会将排队的兼容 `RenewBatch` 调用与带围栏的 `SendOne` / `Schedule` 调用（包括直连队列、单／多订阅主题扇出和开启去重的发送）合并为单次 `/v2/pipeline` POST 中的独立 `execute` 或事务性 `batch` 操作加内联 `close`，写入者空闲时零等待，并保持逐调用方的错误、去重冲突与取消隔离。在有界流水线窗口内，远程发送延迟与写往返次数随并发呈亚线性变化，而非 `O(N * RTT)` 线性增长。
- **背压与已确认的提交前争用**（v0.4.4+）映射为 `ErrUnavailable`（HTTP `503 unavailable`，附带 `Retry-After: 1`），明确区别于写入可能已提交时的 `ErrOutcomeUnknown`（HTTP `503 outcome_unknown`）。
- **持续高 RTT 下的自动续锁压力与最终尝试过期：** 当实测 RTT 接近或超过剩余锁时长的一半时，托管 `Receiver` 的自动续锁会立即调度下一次续锁（`delay == 0`）以保住租约所有权。这会将每条单独消息的速率自节流至最多 `1/RTT`，并在 RTT 恢复后立刻回到约 1/3 租期的节奏，但该节流是**逐消息**生效的：短租约下 `N` 条并发在途消息仍可能向单一远程写入者产生高达 `N/RTT` 的续锁请求（虽可借由 `RenewBatch` 合并部分缓解，但客户端没有全局续锁速率上限）。如果某次投递的租约在传输途中或在派发处理函数／初始确认完成前已过期，托管 `Receiver` 会丢弃该过期成员，避免用过期锁执行处理函数；因此在 `MaxDeliveryCount=1` 的队列上（或处于消息最后一次投递尝试时），该过期尝试可能未经执行处理函数就进入 DLQ。在远程 Turso/libSQL 部署中，应让 `LockDuration` 显著高于预期峰值 RTT（例如采用 `10–30 s`，而非 `1 s` 下限）。

对于 `libsql://`，一次连接租借
覆盖一个普通操作或一个完整事务。归还租借连接时，会先丢弃其逻辑 Hrana 连接，防止它进入空闲槽位
或直接交给等待中的调用方；这**不会**关闭共享 HTTP 传输层及其 TCP/TLS 保活连接。
无论使用本地还是远程后端，每个 broker 进程都会将成本较高的全队列观测查询结果共享约 10 秒；
不同 broker 不共享该缓存。逐队列 `Stats` 和每次观测的轻量存储探针仍然使用上表列出的后端。

## 连接恢复能力（远程路径加固）

HTTP Hrana 响应可能成功返回，同时 baton 为 null，这表示服务端已经关闭该逻辑流。
固定版本的 `libsql-client-go` 会记录关闭状态，但没有实现 `driver.Validator`。
如果没有 MQLite 适配层，`database/sql` 因而可能将已知关闭的连接放入空闲槽位，或直接交给等待中的
调用方；下一次操作在发送 HTTP 请求之前，就会在本地因包装后的 `driver.ErrBadConn`
（`"stream is closed: driver: bad connection"`）失败。显式取得的 `*sql.Conn` 也不能在调用方不知情的情况下
更换其绑定的驱动连接。

MQLite 对 `libsql://` 阻止了这种失效连接交接：兼容适配层会在 `database/sql` 连接租借结束时，
将每个逻辑连接标为无效。事务从开始到提交或回滚始终持有同一次不间断的连接租借。
这是连接有效性规则，不是扩大重试范围、缓存或 singleflight；物理 HTTP/TLS 连接复用仍由 Go 的
共享传输层负责。正常故障处理仍遵循以下有界规则：

- **仅对瞬时错误进行有界重试**——`maxConnAttempts = 6`。
- **读取在任何传输中断后重试。** `retryable = remote && (isConnErr || isBusyErr)`
  控制 `query`/`queryRowScan`：读取具有幂等性，因此在新的池连接上重放读取总是安全的。
  `isConnErr` 覆盖整个传输故障族——`driver.ErrBadConn`、关闭的 Hrana 流，以及同类的
  `EOF` / `broken pipe` / `i/o timeout`（位于 Fly 等代理后面时，连接中断表现为 `EOF`，而不是 `RST`）。
- **只有能够证明语句从未生效时才重试写入。** 派发前的 `driver.ErrBadConn`，或确定的
  类型化 `SQLITE_BUSY` 拒绝，允许进行有界重试。错误必须标识单一提供方故障，且没有含糊的
  HTTP 状态或调用方取消。仅在错误正文中出现 Busy，无法证明请求被拒绝。
  详见[远程 HTTP 故障与写入重放边界](#remote-http-failure-and-write-replay-boundaries)。
  重试次数受 `maxConnAttempts` 限制；耗尽后向调用方返回错误。DSN 中的
  `busy_timeout(5000)` pragma 仅适用于本地 modernc SQLite 连接，不适用于 Turso/libSQL。
- **写入确认回执丢失表示 _结果未知（outcome-unknown）_，不进行重试**（MQLITE-59）。写入／提交时
  发生的其他传输中断——主节点可能已经持久化提交，只是回执丢失——会以 `ErrOutcomeUnknown`
  （HTTP `503 outcome_unknown`）返回，而不是盲目重放造成重复插入。
  调用方应先依据 `message_id`／去重进行对账，再决定是否重试；透明恢复需要持久化的逐操作幂等机制，
  该能力已延后。**`errors.Is(err, mqlite.ErrOutcomeUnknown)` 在嵌入式模式和客户端模式中均有效。**
- **绝不重试逻辑存储错误。** 约束冲突或 `no such table` 在引擎内直接作为最终错误返回。
  HTTP 客户端边界上的生命周期删除更为保守：所有 HTTP 5xx 都视为 `ErrOutcomeUnknown`，因为网关
  可能在 broker 已提交、但确认回执丢失后生成该响应。本地存储始终不重试（单个连接就是唯一写入器）。

> **传输层注意事项。** 结果未知保证适用于文档规定的远程传输 `libsql://`（基于 HTTP 的 Hrana）。
> `ws://`/`wss://` 传输可能将响应读取失败包装为 `ErrBadConn`，从而使丢失提交回执后的操作被*重放*——
> 远程写入需要至少一次语义时，优先使用 `libsql://`。

null-baton、空闲池、直接交接等待者、身份验证和事务连接租借契约，由
`TestHranaClosedStreamIsDiscardedBeforeFreshReuse` 与
`TestHranaTransactionKeepsOneLease` 进行隔离测试。
分类规则由 `engine/storage_test.go` 中的
`TestIsConnErr` / `TestRetryableWrite` / `TestRetryableAndAttempts` 锁定；
broker→SDK 的错误传递由 `TestFailOutcomeUnknown`（server）和 `TestRemoteOutcomeUnknownPropagates`（根包）验证，
因此没有外部凭据时，重试契约也不会悄然漂移。

`Receive` 的普通事务和带 AttemptID 的事务，都会先执行带隔离条件的
`UPDATE messages ... RETURNING`，然后才读取队列或接收尝试元数据。
这避免了其他池连接提交写入后，再将延迟读取快照升级为写事务。
第一次更新还会验证队列生命周期、订阅绝对到期时间以及与领取相关的缓存配置。
如果没有返回行，同一个写事务会读取当前元数据，以区分空队列、删除／到期、过时配置和 AttemptID 重放。
批次后续部分使用较小的、带索引的领取语句。

这种先写后读的结构解决的是单个 broker 或嵌入式 `Engine` 内的领取事务。
远程重试仍然有界，其他操作仍可能返回 `SQLITE_BUSY`；该改动不意味着
多个 broker 可以安全地同时访问同一个数据库。

## 远程事务取消

HTTP Hrana 事务的 COMMIT 使用原事务上下文，包括取消和截止时间（MQLITE-163）。
需要限制提交等待时间时，应提供截止时间；Background 上下文本身不会增加请求超时。
COMMIT 执行开始前检测到取消时，不发送 COMMIT，尝试回滚，并返回原调用方错误。
一旦执行开始，中断且未收到确认的提交仍为 `ErrOutcomeUnknown`，即使提供方可能尚未执行。
引擎不能把取消视为无效果证明并重放事务。已经确认的提交保持成功，
即使取消与确认回执同时到达。

ROLLBACK 使用独立的五秒请求上下文，因此调用方取消后仍会尝试清理。
清理同步执行，操作总耗时可能包含这段时间；`Engine.Close` 会等待已接纳的操作结束。
如果清理也失败或超时，回调错误或已确认的 COMMIT 前调用方取消仍是主要错误；
主要错误和清理超时均无法确认提供方已回滚。独立的 stream-close 请求继续使用下文的
尽力清理预算。本地 SQLite 的取消保护和 WebSocket 驱动保持原有行为。

关停时，`Engine.Close` 先拒绝新的数据库操作并唤醒等待中的接收方。
它给已接纳的操作最多五秒时间取得确认，再取消后台维护，避免仅因开始关停就中断健康的
在途 COMMIT。宽限期结束后，被中断且未确认的提交仍为 `ErrOutcomeUnknown`；
关停无法确认回滚，也无法授权安全重放。五秒宽限期与 ROLLBACK 清理预算独立；
Close 仍会等待已接纳的前台操作和后台维护任务，因此总关停时间还受这些工作影响。
这会排空引擎已接纳的 SQL 操作；应用消息处理函数及消费者需要单独停止并等待结束。

终结请求契约由 `engine/storage_test.go` 中的以下测试覆盖。
`TestHranaCommitHonorsTransactionContext`、
`TestHranaCancellationBeforeDriverCommitRemainsNotStarted`、
`TestHranaRollbackHasIndependentCleanupDeadline` 和
`TestHranaLostCommitReplyRemainsOutcomeUnknown`。

## 有界 HTTP 流清理

MQLite 在内部保留固定驱动版本的 HTTP v2 兼容代码，用于实现范围有限的流清理修正
（MQLITE-164）。源码版本、许可证和本地修改记录在 `internal/libsqlcompat/NOTICE` 与
`UPSTREAM.json` 中。原有纯 Go 解析器、HTTP 客户端和 TCP/TLS 复用继续保留；
正常 SQL 和传输复用继续保留。下文单独说明的确认校验会拒绝损坏的回执，
无需增加请求，也不会重放结果不明确的写入。

流清理异步执行并尽力完成。每个已打开的数据库句柄最多同时执行 16 个清理请求，
每个请求在启动清理 goroutine 前就创建五秒截止时间。清理不排队；并发槽位耗尽时跳过
该次清理请求，前台 SQL 无需持有连接等待槽位。已完成的清理 worker 对观察到的饱和，
每个句柄最多报告一次固定警告；日志也是尽力操作，且不会在前台返回路径上执行。
正常操作无需等待额外的清理往返。

截止时间限制客户端请求的耗时。未确认的流可能继续占用提供方资源，直到提供方按其自身
到期策略回收；这里不假定固定的提供方超时。客户端截止时间和 `Engine.Close` 都无法确认
远程资源已释放或事务已回滚。已经确认的提交保持成功，丢失确认的提交继续按结果未知处理。
`Close` 保持异步清理契约；WebSocket 与本地 SQLite 路径维持原有行为。

## 嵌入式副本——已评估，未采用

Turso 嵌入式副本保留一份**从远程主节点同步的本地 libSQL 文件**：读取访问本地副本，写入提交至
主节点，再同步回来。它们非常适合以读取为主、跨地域分布的*读取*工作负载。
但它们不适合 MQLite，原因有两点，且彼此独立：

1. **异步同步破坏队列一致性。** 队列读取（`claim`、`peek`）针对刚刚写入的*同一批*行，
   需要写后读一致性：领取必须原子地观察到自身的状态变化。即使副本只落后主节点一个同步周期，
   也可能重新发出已经领取的消息，或看不到刚入队的消息——这正是 Peek-Lock 模型要防止的正确性问题。
   broker 是唯一逻辑所有者，因此为自身写入使用读取副本并无收益。
2. **它们需要 CGO。** 嵌入式副本位于原生 `go-libsql` 绑定中，不在 MQLite 使用的纯 Go
   `libsql-client-go` Hrana 客户端中。采用它们会重新引入 CGO 和交叉编译的困难，
   背离本项目不依赖 CGO、单个静态二进制的核心目标。

**高可用／跨地域部署建议：** 将 broker 部署在 Turso 主节点附近（低延迟 Hrana），
或每个地域运行相互独立的 broker + 数据库组合。只有在有受维护的纯 Go 驱动同时满足
同步写后读语义、Go 1.21 下限和所有受支持发布目标时，才重新评估这个决定。

## 验证状态

```
hermetic (always, in CI)     engine/storage_test.go    conn-error retry classifier,
                                                       sub-linear concurrency scaling,
                                                       local-vs-HTTP-Hrana semantic parity
live  (creds-gated, nightly) engine/turso_test.go      full lifecycle & multi-sub fan-out vs real Turso
```

仅可在专用、可丢弃的测试数据库上运行真实远程测试。
即使 `-run` 仅选择一个测试，`TestMain` 也会在选中的测试开始前删除所有 MQLite 管理的表，
因此重置必须得到显式确认：

```sh
MQLITE_TEST_DB=libsql://<db>.turso.io MQLITE_TEST_DB_AUTH_TOKEN=<jwt> \
  MQLITE_TEST_DB_RESET_CONFIRM=1 \
  go test ./engine -run TestTurso -v
```

未设置 `MQLITE_TEST_DB` 时，真实远程测试会跳过；隔离环境中的分类规则测试始终运行。

## 远程 HTTP 故障与写入重放边界

瞬态 HTTP 响应或正文中的 `SQLITE_BUSY` 文字，无法证明此前的写入失败。
数据库提交后，提供方或中间代理仍可能丢失成功确认。已经发出的独立写入或 COMMIT
遇到这类含糊响应时，返回 `ErrOutcomeUnknown`，并由调用方在重试前核对效果。

读取和尚未尝试 COMMIT 的事务，对可识别的瞬态错误继续使用有界重试。
经过证明的执行前 `driver.ErrBadConn` 和类型化 SQLite Busy 拒绝，与任意提供方正文分别判断。
`RenewBatch` 的 `UPDATE RETURNING` 使用同一已发写入规则，包括结果扫描和中断的确认。
SQL 发出前，在等待连接池容量时发生的取消，保留原调用方上下文错误。
请求预算、远程连接池及本地单写入者行为保持原有契约。这些边界没有增加 Rust 技术预览后端支持。

引擎管理事务回调中的 BEGIN、COMMIT 和 ROLLBACK。通过 `EngineTx.SQL()` 执行事务控制 SQL
或接管这些边界，会绕过引擎的回滚和重试保证。

非 200 HTTP 响应状态在内部保留，即使提供方错误正文的回退解析丢弃了数字状态。
写入发出后收到瞬态状态，仍无法证明请求被拒绝；操作返回 `ErrOutcomeUnknown`，保留核账边界。

## 畸形远程 SQL 确认

HTTP Hrana 兼容层在接受成功结果前，会检查 pipeline 结果数量及类型、语句结果字段、
行宽与值表示，以及批次步骤的实际执行条件。合法的条件跳过、明确的 SQL 错误、
SQL NULL 和匹配的关闭回执继续保留原有含义。

缺失或畸形的成功数据无法确认写入。已经发出的独立写入或 COMMIT 遇到这类响应时，
返回 `ErrOutcomeUnknown`，调用方应核对实际效果后再重试。普通读取保留单独的协议错误，
并对中断的网络读取使用有界重试。这些检查不会增加请求，也不改变固定驱动版本和清理预算；
后端支持范围以实际验证结果为准。
