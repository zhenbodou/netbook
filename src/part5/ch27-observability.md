# 第 27 章 可观测性：日志、tracing 与 metrics

> 这一章解决一个「上线之后才会真正痛」的问题：**服务跑在远端机器上，你看不见它内部发生了什么，出了问题怎么排查？** 本地开发时到处 `println!` 就够用了，但线上有成千上万个并发连接、日志混成一锅粥，你需要更专业的工具。读完本章，你会用 `tracing` 打出带上下文的结构化日志、用 `#[instrument]` 自动追踪函数调用，并用 `metrics` 暴露关键指标供监控系统采集。

## 看不见内部，就等于抓瞎

想象你的 echo 服务器上线了，某天用户反馈「有时候连上去就卡住，过一会儿才有反应」。你登上服务器，然后呢？

- 服务现在有多少个活跃连接？不知道。
- 哪个连接卡住了？卡在读、写、还是业务处理？不知道。
- 是偶尔卡还是一直卡？错误率多高？不知道。

你只能干瞪着一个正在运行、却对你「沉默不语」的进程。这种感觉，就叫**抓瞎**。

**可观测性（Observability）** 这个词，说的就是「从外部观察，能推断出系统内部状态」的能力。业界通常把它拆成**三大支柱**：

| 支柱 | 回答的问题 | 打个比方 |
|------|-----------|---------|
| **日志（Logs）** | 「**具体发生了什么？**」一条条离散的事件记录 | 病人的**病历本**，一条条写着几点做了什么 |
| **指标（Metrics）** | 「**整体状况如何？**」可聚合的数字，随时间变化 | 病人的**体温/心率曲线**，一眼看趋势 |
| **链路追踪（Tracing）** | 「**一次请求都经过了哪些环节、各花了多久？**」 | 快递的**物流轨迹**，从下单到签收每一站的时间 |

三者互补：指标告诉你「系统发烧了」，日志和追踪帮你定位「烧在哪、为什么烧」。这一章，我们用 Rust 生态里最主流的两个 crate 把它们落地：`tracing`（同时覆盖日志和链路追踪）和 `metrics`（覆盖指标）。

> 📦 **依赖**：
> ```toml
> [dependencies]
> tokio = { version = "1", features = ["full"] }
> tracing = "0.1"
> tracing-subscriber = { version = "0.3", features = ["env-filter"] }
> metrics = "0.23"
> metrics-exporter-prometheus = "0.15"
> ```

## 从 println! 升级到 tracing

`println!` 有几个致命弱点：它总是往标准输出打、没有级别之分（想临时关掉调试信息只能一行行删）、没有时间戳、并发时多个任务的输出还会交错在一起分不清谁是谁。

`tracing` 把这些都解决了。它把「记录」这件事拆成两部分：

- **产生数据**：你在代码里用 `info!`、`warn!` 等宏「说事」。
- **消费数据**：一个叫 **subscriber（订阅者）** 的东西决定这些数据怎么处理——打到控制台？写文件？带不带颜色？过滤掉哪些级别？

这样，业务代码只管「说」，具体怎么记由 subscriber 统一配置，职责清晰。

### 第一步：初始化 subscriber

程序启动时装一个 subscriber，通常一行搞定：

```rust
fn main() {
    // 最简单的初始化：把日志打到控制台
    tracing_subscriber::fmt::init();

    tracing::info!("服务启动成功");
}
```

### 第二步：用日志宏「说事」

`tracing` 提供五个级别的宏，严重程度从低到高：

```rust
use tracing::{trace, debug, info, warn, error};

trace!("最啰嗦的细节，通常只在深度调试时开");
debug!("调试信息，比如某个变量的值");
info!("正常的关键流程节点，比如「新连接接入」");
warn!("有点不对劲，但还能继续，比如「重试第 3 次」");
error!("出错了，比如「数据库连不上」");
```

> 💡 **提示**：级别的意义在于**分层过滤**。开发时你想看到 `debug!`，线上却只想留 `info!` 及以上，免得日志爆炸。有了级别，切换只需改一个环境变量，不用动代码。

### 结构化日志：别再拼字符串了

这是 `tracing` 相比 `println!` 最大的价值。对比两种写法：

```rust
let conn_id = 42u64;
let peer = "127.0.0.1:5000";
let bytes = 1024;

// ❌ 传统方式：把信息拼成一整条字符串
info!("连接 {conn_id} 来自 {peer} 收到了 {bytes} 字节");

// ✅ 结构化方式：字段是独立的键值对（注意 = 号）
info!(conn_id, peer, bytes, "收到数据");
```

结构化写法打出来长这样（各字段清清楚楚）：

```text
2026-08-05T10:30:00Z  INFO  收到数据 conn_id=42 peer=127.0.0.1:5000 bytes=1024
```

好处在哪？**机器能读懂**。当日志被送进 Elasticsearch、Loki 这类系统后，你可以直接查询「所有 `conn_id=42` 的日志」或「所有 `bytes > 1000` 的记录」——因为字段是独立的，不用去正则匹配一长串字符串。这在几百万条日志里定位问题时，是天壤之别。

> ⚠️ **坑**：`info!("foo {}", x)` 和 `info!(x, "foo")` 是两码事。前者把 `x` 拼进消息文本，后者把 `x` 记成一个**独立字段**。想要结构化的好处，就要用后者（字段写在消息字符串**前面**，用 `字段名 = 值` 或直接 `变量名` 简写）。

## 用 span 给每个连接打上上下文

日志级别和结构化字段解决了「单条日志」的问题，但还有个麻烦：**并发**。上千个连接同时在跑，日志交错打出来，你怎么知道哪几条属于同一个连接？

这就是 **span（跨度）** 的用武之地。span 表示「一段有始有终的工作过程」，比如「处理连接 42 的整个生命周期」。**只要程序执行进入了某个 span，期间打的所有日志都会自动带上这个 span 的字段。**

```rust
use tracing::info;

async fn handle_connection(conn_id: u64, peer: String) {
    // 创建一个 span，附上 conn_id 和 peer 两个字段
    let span = tracing::info_span!("connection", conn_id, peer);
    // enter() 返回一个守卫，只要它还活着，就处于这个 span 内
    let _guard = span.enter();

    info!("连接建立");         // 会自动带上 conn_id 和 peer
    // ... 处理逻辑 ...
    info!("准备回显数据");     // 同样自动带上 conn_id 和 peer
    info!("连接关闭");
}
```

打出来是这样，每一条都自动标注了归属，再也不会张冠李戴：

```text
INFO connection{conn_id=42 peer=127.0.0.1:5000}: 连接建立
INFO connection{conn_id=42 peer=127.0.0.1:5000}: 准备回显数据
INFO connection{conn_id=42 peer=127.0.0.1:5000}: 连接关闭
```

> ⚠️ **坑**：在**异步**代码里，不能简单用 `let _guard = span.enter();`。因为一旦 `.await` 让出执行权、任务被挪到别的地方，这个「进入状态」不会跟着任务走，上下文就乱了。异步场景要用 `.instrument(span)` 把 span **绑到 Future 上**：
> ```rust
> use tracing::Instrument;
>
> async fn task() {
>     tracing::info!("干活中");
> }
>
> async fn run() {
>     let span = tracing::info_span!("connection", conn_id = 42u64);
>     // 把整个 future「裹」进 span，await 期间上下文也不会丢
>     task().instrument(span).await;
> }
> ```

### 更省事：#[instrument] 宏

手动建 span 有点啰嗦。`tracing` 提供了一个属性宏 `#[instrument]`，贴在函数上，**自动为整个函数创建一个 span，并把函数参数作为字段记进去**：

```rust
use tracing::{info, instrument};

// 自动创建名为 "handle_connection" 的 span，
// 并把 conn_id、peer 作为字段（异步函数也能正确处理 await）
#[instrument(skip(socket))]
async fn handle_connection(conn_id: u64, peer: String, socket: tokio::net::TcpStream) {
    info!("开始处理连接");
    // 函数里的每一条日志，都自动带上 conn_id 和 peer
}
```

`skip(socket)` 表示「别把 `socket` 参数记进字段」——因为 `TcpStream` 又大又没法友好地打印，跳过它。这是很常见的用法：只记有意义的、能打印的参数。

## 用 RUST_LOG / EnvFilter 控制该看什么

前面说级别的好处是「切换只改环境变量」。这靠的是 **EnvFilter**，它读取一个叫 `RUST_LOG` 的环境变量来决定「显示哪些级别、哪些模块」的日志。

先在初始化时启用它：

```rust
use tracing_subscriber::EnvFilter;

fn main() {
    tracing_subscriber::fmt()
        // 从 RUST_LOG 读取过滤规则；没设置就默认 info 级别
        .with_env_filter(EnvFilter::from_default_env())
        .init();

    tracing::info!("这条会显示");
    tracing::debug!("这条默认不显示（除非把级别调到 debug）");
}
```

然后在命令行控制：

```bash
# 只看 info 及以上
RUST_LOG=info cargo run

# 全局 warn，但我的 crate（假设叫 myserver）开到 debug
RUST_LOG=warn,myserver=debug cargo run

# 精确到某个模块：只把连接处理那块调到 trace
RUST_LOG=info,myserver::conn=trace cargo run
```

> 💡 **提示**：这个能力在线上排障时极其宝贵。平时用 `info` 保持日志清爽；一旦某个模块出问题，临时把它调到 `debug` 甚至 `trace`，就能在不重新编译、不改代码的情况下，让服务「多说点话」。

## 指标（metrics）：看整体趋势

日志擅长记录「一件件具体的事」，但如果你想知道「**此刻有多少活跃连接**」「**每秒处理多少请求**」「**错误率是多少**」，一条条翻日志就太笨了。这类**可聚合的数字**，正是 metrics 的地盘。

`metrics` crate 提供三种基本的指标类型：

- **Counter（计数器）**：只增不减的累加值。比如「累计处理的请求总数」「累计错误数」。
- **Gauge（仪表盘）**：可上可下的瞬时值。比如「当前活跃连接数」「当前内存占用」。
- **Histogram（直方图）**：记录一批数值的分布，用来算分位数。比如「请求延迟的 p50、p99」。

用起来就像打日志一样简单，一个宏搞定：

```rust
use metrics::{counter, gauge, histogram};

// 请求总数 +1（可以带标签 label，便于分维度统计）
counter!("requests_total", "endpoint" => "echo").increment(1);

// 活跃连接数：来一个连接 +1
gauge!("active_connections").increment(1.0);
// 走一个连接 -1
gauge!("active_connections").decrement(1.0);

// 记录一次请求耗时（单位秒），histogram 会自动帮你算分布
histogram!("request_duration_seconds").record(0.023);
```

### 用 Prometheus exporter 暴露 /metrics

光记录还不够，得让**监控系统**能拿到这些数字。业界最流行的方案是 **Prometheus**：它会定期来「拉」（scrape）你的服务，访问一个约定的 HTTP 路径（通常是 `/metrics`），你把当前所有指标以文本格式吐出来即可。

`metrics-exporter-prometheus` 帮你把这个 `/metrics` 端点直接建好：

```rust
use metrics_exporter_prometheus::PrometheusBuilder;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 在 9000 端口起一个 HTTP 服务，自动提供 /metrics
    PrometheusBuilder::new()
        .with_http_listener(([0, 0, 0, 0], 9000))
        .install()?;

    tracing::info!("metrics 已在 http://0.0.0.0:9000/metrics 暴露");

    // ... 你的服务器主逻辑 ...
    Ok(())
}
```

之后用浏览器或 `curl http://localhost:9000/metrics`，就能看到类似输出：

```text
# TYPE active_connections gauge
active_connections 12
# TYPE requests_total counter
requests_total{endpoint="echo"} 34891
```

Prometheus 把这些数字按时间存下来，再配上 Grafana，你就能画出漂亮的实时曲线：连接数、请求速率、p99 延迟一目了然。

> 💡 **提示**：这里我们只做介绍性演示，讲清「记录指标 → 暴露 /metrics → 被 Prometheus 采集 → 画图」这条链路。Prometheus 和 Grafana 的搭建、告警规则等属于运维范畴，本书不展开。

## 综合示例：给 echo 服务器加上 tracing 和 metrics

把上面所有东西拼起来，看它在一个真实的 echo 服务器里如何协作：

```rust
use std::sync::atomic::{AtomicU64, Ordering};

use metrics::{counter, gauge, histogram};
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;
use tracing::{info, instrument, warn};
use tracing_subscriber::EnvFilter;

// 简单的自增连接 ID 生成器
static NEXT_CONN_ID: AtomicU64 = AtomicU64::new(1);

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. 日志：初始化 tracing，级别由 RUST_LOG 控制
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::from_default_env())
        .init();

    // 2. 指标：起一个 Prometheus exporter，/metrics 在 9000 端口
    metrics_exporter_prometheus::PrometheusBuilder::new()
        .with_http_listener(([127, 0, 0, 1], 9000))
        .install()?;

    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    info!("echo 服务器监听 127.0.0.1:8080，metrics 在 :9000/metrics");

    loop {
        let (socket, peer) = listener.accept().await?;
        let conn_id = NEXT_CONN_ID.fetch_add(1, Ordering::Relaxed);

        tokio::spawn(async move {
            handle_connection(conn_id, peer.to_string(), socket).await;
        });
    }
}

// #[instrument] 自动建 span，把 conn_id、peer 记为字段，
// 这个函数内部的每条日志都会自动带上这两个上下文
#[instrument(skip(socket), fields(conn_id, peer))]
async fn handle_connection(conn_id: u64, peer: String, mut socket: tokio::net::TcpStream) {
    info!("新连接接入");
    // 活跃连接数 +1
    gauge!("active_connections").increment(1.0);

    let mut buf = vec![0u8; 1024];
    loop {
        let start = std::time::Instant::now();
        match socket.read(&mut buf).await {
            Ok(0) => {
                info!("对端关闭连接");
                break;
            }
            Ok(n) => {
                if let Err(e) = socket.write_all(&buf[..n]).await {
                    warn!(error = %e, "写回失败");
                    counter!("errors_total").increment(1);
                    break;
                }
                // 请求数 +1、记录本次往返耗时
                counter!("requests_total", "endpoint" => "echo").increment(1);
                histogram!("request_duration_seconds").record(start.elapsed().as_secs_f64());
            }
            Err(e) => {
                warn!(error = %e, "读取失败");
                counter!("errors_total").increment(1);
                break;
            }
        }
    }

    // 连接结束，活跃连接数 -1
    gauge!("active_connections").decrement(1.0);
    info!("连接处理结束");
}
```

> 🔬 **动手试试**：跑起这个服务器（`RUST_LOG=info cargo run`），用 `nc 127.0.0.1 8080` 开好几个终端连上去、各发几条消息。一边观察日志里每条都带着不同的 `conn_id`；一边在另一个终端反复 `curl http://127.0.0.1:9000/metrics`，看 `active_connections` 随着你开关连接上下浮动、`requests_total` 稳步上涨。你会直观感受到「日志看细节、指标看全局」的分工。

> ⚠️ **坑**：日志本身也是有成本的。在**每秒百万级**的热点路径上疯狂打 `info!`，可能反而拖慢服务、把磁盘写爆。原则是：**热点路径少打日志、多用指标**（计数器/直方图开销极小），日志留给「关键节点」和「异常」。级别过滤也能兜底——`trace!/debug!` 在未开启时几乎零开销。

## 小结

- 可观测性有**三大支柱**：日志（发生了什么）、指标（整体趋势如何）、链路追踪（一次请求经过哪些环节）。看不见内部就等于抓瞎。
- `tracing` 用 `info!/warn!/error!` 等宏产生数据，由 **subscriber** 决定怎么消费；**结构化日志**（字段用 `名=值`）让机器能查询，远胜拼字符串。
- **span** 给一段工作过程附上上下文，期间的日志自动带上 `conn_id` 等字段；异步里要用 `.instrument()` 或 `#[instrument]`，别直接 `enter()`。
- **EnvFilter + RUST_LOG** 让你不改代码、不重编译就能动态调整「看哪些模块的哪个级别」，是线上排障利器。
- `metrics` 提供 **Counter / Gauge / Histogram** 三种指标，配合 `metrics-exporter-prometheus` 暴露 `/metrics`，被 Prometheus 采集后即可画出实时曲线。
- 热点路径**少日志、多指标**，注意日志本身的开销。

现在你的服务既加密了、又能被观测了。但「能观测」常常引出下一个问题：一看指标，发现延迟偏高、吞吐上不去，怎么办？下一章 [第 28 章](ch28-performance-tuning.md)，我们就进入性能调优与压测——记住一句话先：**不要凭感觉优化，先测量**。
