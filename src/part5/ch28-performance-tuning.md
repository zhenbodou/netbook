# 第 28 章 性能调优与压测

> 这一章解决一个让无数人栽跟头的问题：**怎么让服务更快、能扛更多连接，而且知道自己到底快在哪、慢在哪？** 上一章我们让服务变得「可观测」，这一章顺着这条路往下走：先学会**测量**性能，再针对性地**调优**，最后**再测量**验证效果。全程贯穿一句铁律——**不要凭感觉优化**。

## 先讲一件最重要的事：不要凭感觉优化

初学者一听「性能优化」，第一反应往往是「我把这个 `clone()` 去掉」「我改成 `unsafe` 应该更快」……然后花一整天改代码，结果性能纹丝不动，甚至更慢了。

问题出在哪？**在你没测量之前，你对「瓶颈在哪」的猜测，大概率是错的。** 计算机系统太复杂，直觉经常骗人。真正的瓶颈可能在一个你根本没注意的地方——某次多余的内存分配、某个偷偷阻塞了整个线程的调用、甚至一个默认开着的内核算法。

所以，性能工作的正确姿势是一个**循环**：

```text
   ┌─────────────────────────────────────────┐
   │                                          │
   ▼                                          │
测量（找出真正的瓶颈）                          │
   │                                          │
   ▼                                          │
优化（只动那个瓶颈）                            │
   │                                          │
   ▼                                          │
再测量（验证真的变快了，没引入退化）─────────────┘
```

**先测量，找到瓶颈，只优化瓶颈，再测量验证。** 没有测量的优化，叫「瞎猜」。

## 三个关键指标：吞吐、延迟、连接数

要测量，先得知道量什么。网络服务的性能，主要看三个指标：

- **吞吐量（Throughput）**：单位时间能处理多少工作，比如「每秒请求数（QPS/RPS）」或「每秒多少 MB」。回答「这服务一共能干多少活」。
- **延迟（Latency）**：一个请求从发出到收到响应花了多久。回答「用户等了多久」。
- **连接数（Connections）**：能同时维持多少活跃连接。对长连接服务（聊天、推送）尤其关键。

延迟这里有个**极其重要**的坑：**永远不要只看平均值**。

假设 100 个请求里，99 个都是 1 毫秒，有 1 个卡了 1000 毫秒。平均下来 `(99×1 + 1000)/100 ≈ 11ms`，看着还行。但实际上有 1% 的用户等了整整一秒！平均值把这个糟糕的体验「抹平」了。

所以我们用**分位数（percentile）**来看延迟：

- **p50（中位数）**：一半的请求比它快。反映「典型」体验。
- **p99**：99% 的请求比它快，只有最慢的 1% 超过它。反映「最差」体验。
- **p999**：99.9% 分位，抓那些极端的长尾。

> 💡 **提示**：大厂特别在意 p99、p999，因为在高并发下，「1% 的慢请求」乘以巨大的请求量就是海量糟糕体验；而且一个页面常要调很多个后端服务，只要有一个慢，整个页面就慢。**优化 p99 往往比优化平均值更有价值。**

## 写一个简单的并发压测客户端

要测吞吐和延迟，得先给服务器「上压力」。现成工具有很多（HTTP 有 `wrk`、`oha`、`bombardier`，通用 TCP 也能用 `tcpkali`），但自己写一个压测客户端不仅能精确贴合你的自定义协议，还能帮你彻底搞懂「压测在干什么」。

下面这个客户端会开 N 个并发任务，每个任务在固定时长内不停地「发一条、收一条」，最后统计总吞吐和延迟分位数：

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::time::{Duration, Instant};

use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;
use tokio::sync::Mutex;

const CONCURRENCY: usize = 100;             // 并发连接数
const DURATION: Duration = Duration::from_secs(10); // 压测时长
const ADDR: &str = "127.0.0.1:8080";

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let total_requests = Arc::new(AtomicU64::new(0));
    // 收集每次请求的延迟（微秒），最后统一算分位数
    let latencies: Arc<Mutex<Vec<u64>>> = Arc::new(Mutex::new(Vec::new()));

    let start = Instant::now();
    let mut handles = Vec::new();

    for _ in 0..CONCURRENCY {
        let total_requests = total_requests.clone();
        let latencies = latencies.clone();

        handles.push(tokio::spawn(async move {
            // 每个任务独占一条连接，循环发收直到时间到
            let mut stream = match TcpStream::connect(ADDR).await {
                Ok(s) => s,
                Err(e) => {
                    eprintln!("连接失败: {e}");
                    return;
                }
            };
            let mut local_lat = Vec::new();
            let mut buf = [0u8; 64];

            while start.elapsed() < DURATION {
                let t0 = Instant::now();
                if stream.write_all(b"ping").await.is_err() {
                    break;
                }
                if stream.read(&mut buf).await.map(|n| n == 0).unwrap_or(true) {
                    break; // 出错或对端关闭
                }
                local_lat.push(t0.elapsed().as_micros() as u64);
                total_requests.fetch_add(1, Ordering::Relaxed);
            }
            // 收工时一次性合并，减少锁竞争
            latencies.lock().await.extend(local_lat);
        }));
    }

    for h in handles {
        let _ = h.await;
    }

    let elapsed = start.elapsed().as_secs_f64();
    let total = total_requests.load(Ordering::Relaxed);
    let mut lat = latencies.lock().await;
    lat.sort_unstable();

    // 从排好序的延迟数组里取分位数
    let pct = |p: f64| -> u64 {
        if lat.is_empty() { return 0; }
        let idx = ((lat.len() as f64 - 1.0) * p) as usize;
        lat[idx]
    };

    println!("总请求数: {total}");
    println!("吞吐量  : {:.0} req/s", total as f64 / elapsed);
    println!("延迟 p50: {} us", pct(0.50));
    println!("延迟 p99: {} us", pct(0.99));
    println!("延迟 max: {} us", lat.last().copied().unwrap_or(0));
    Ok(())
}
```

> ⚠️ **坑**：**压测客户端本身也可能成为瓶颈**！如果客户端和服务器跑在同一台机器、抢同一批 CPU，你测出来的可能是「客户端的极限」而非服务器的。压测时留意机器的 CPU 是否被客户端吃满；条件允许的话，把压测客户端放到另一台机器上跑。

## 调优点一：关掉 Nagle 算法（set_nodelay）

这是网络编程里**最经典、最容易中招**的一个延迟坑，一定要理解。

TCP 里有个默认开启的优化叫 **Nagle 算法**。它的初衷是好的：为了避免网络上塞满「只带 1 个字节、却顶着几十字节头部」的小包，Nagle 会**攒一攒小数据，凑够一批或等到上一批被确认（ACK）了再发**。

对「发大文件」这种场景，Nagle 很好。但对「一问一答、要求低延迟」的交互式服务（游戏、RPC、聊天），它是灾难：你的小请求可能被 TCP 硬生生**多压几十毫秒**才发出去，白白增加延迟。

雪上加霜的是，Nagle 还常和另一个内核优化「延迟 ACK（delayed ACK）」互相顶牛，产生周期性的、莫名其妙的卡顿。

解决办法就一行——**关掉 Nagle 算法**：

```rust
use tokio::net::TcpStream;

let stream = TcpStream::connect("127.0.0.1:8080").await?;
// 关掉 Nagle：数据立刻发出，不再攒批
stream.set_nodelay(true)?;
```

服务端对每个 `accept` 到的连接同样可以设：

```rust
let (stream, _peer) = listener.accept().await?;
stream.set_nodelay(true)?;
```

> ⚠️ **坑**：如果你的交互式服务莫名有几十毫秒的延迟、且延迟总是「一跳一跳」很规律，第一个该怀疑的就是**忘了 `set_nodelay(true)`**。这几乎是低延迟服务的标配。反过来，如果你的服务是「传大块数据、不在乎那几十毫秒」，那保留 Nagle 反而更省网络包，别盲目跟风关。

## 调优点二：合理的 buffer 大小与减少内存分配

**buffer 太小**，一次读写搬不了多少数据，系统调用（syscall）次数暴增，吞吐上不去；**buffer 太大**，浪费内存，连接一多内存就顶不住。经验上，几 KB 到几十 KB 是常见起点（比如 8KB），但最终还是要**测**——不同负载最优值不同。

更隐蔽的杀手是**频繁的内存分配**。看这段「每次循环都新建一个 buffer」的代码：

```rust
loop {
    let mut buf = vec![0u8; 8192]; // ❌ 每次循环都向系统申请一次内存！
    let n = stream.read(&mut buf).await?;
    // ...
}
```

在高频循环里，这种反复的 `vec!` 分配会累积成可观的开销，还会给内存分配器和 GC-like 的清理带来压力。正确做法是**在循环外分配一次、循环内复用**：

```rust
let mut buf = vec![0u8; 8192]; // ✅ 只分配一次
loop {
    let n = stream.read(&mut buf).await?;
    if n == 0 { break; }
    // 用 &buf[..n]
}
```

在 [第 14 章](../part3/ch14-bytes-crate.md) 我们学过 `bytes` crate。它在性能上有两把利器：

- **`BytesMut` 可复用**：`split` 出去处理后，底层容量能被回收再用，避免反复分配。
- **`Bytes` 零拷贝（zero-copy）**：多处共享同一份底层数据时，`clone` 只是加个引用计数、不真的复制字节。想把一份收到的数据「广播」给多个连接（比如聊天室），用 `Bytes` 就能避免给每个接收者都拷一份。

```rust
use bytes::Bytes;

// 一条消息要发给房间里所有人
let msg: Bytes = Bytes::from("hello everyone");
for peer in &peers {
    // clone 只增加引用计数，不复制底层字节 —— 零拷贝
    peer.send(msg.clone());
}
```

## 调优点三：别在异步任务里做阻塞/CPU 密集操作

这是 Tokio 里**最致命**的性能陷阱，必须刻进肌肉记忆。

Tokio 的 worker 线程数量很少（默认等于 CPU 核数），它们靠「任务一 `.await` 就让出线程去跑别的任务」来实现高并发。如果你在异步任务里干了一件**长时间不 `.await` 的活**——比如一个几百毫秒的复杂计算、一次同步的文件读写、一个 `std::thread::sleep`——那么这个 worker 线程就被你**霸占**了，期间它调度的**成百上千个其他任务全部卡死**。

```rust
// ❌ 灾难：在异步任务里同步睡 5 秒，这个 worker 线程上的其他任务全部饿死
async fn bad() {
    std::thread::sleep(std::time::Duration::from_secs(5));
}

// ❌ 灾难：在异步任务里跑一个耗时的 CPU 密集计算
async fn also_bad(data: &[u8]) -> u64 {
    heavy_hash(data) // 假设要算 200ms，期间不 await，线程被独占
}
```

两类问题，两种解法：

**1. 该等待的用异步版本。** 睡眠用 `tokio::time::sleep(...).await`，文件/网络用 Tokio 提供的异步 IO——它们会在等待时乖乖让出线程。

**2. 真正的 CPU 密集/无法异步的阻塞调用，丢给 `spawn_blocking`。** 它会把活儿放到一个专门的「阻塞线程池」里跑，不占用宝贵的 worker 线程：

```rust
// ✅ 把 CPU 密集计算挪到专用的阻塞线程池
async fn good(data: Vec<u8>) -> u64 {
    tokio::task::spawn_blocking(move || heavy_hash(&data))
        .await
        .unwrap()
}
# fn heavy_hash(_: &[u8]) -> u64 { 0 }
```

> ⚠️ **坑**：这个问题的可怕之处在于**它在低负载下根本测不出来**。开发时你一个人点两下，一切正常；一上线遇到并发，某个阻塞调用瞬间把 worker 拖垮，延迟集体飙升、看着像「随机卡顿」，极难排查。上一章的 **tracing 和 tokio-console**（下面就讲）是抓它的利器。

## 调优点四：Tokio worker 线程数与连接复用

**worker 线程数**：`#[tokio::main]` 默认起「CPU 核数」个 worker 线程，这对大多数场景已经很合理。一般**不用手动调**——盲目调大只会增加上下文切换开销。真要调（比如想给其他进程留点核），可以：

```rust
#[tokio::main(flavor = "multi_thread", worker_threads = 4)]
async fn main() {
    // ...
}
```

**连接复用**：建立一条 TCP 连接（尤其带 TLS 握手）成本不低。如果客户端每发一个请求就新建、用完就关一条连接，握手开销会淹没真正的业务。所以高性能场景普遍采用**长连接 + 连接池**：连接建好后反复使用，省掉重复握手。这也是为什么现代协议（HTTP/1.1 的 keep-alive、HTTP/2 的多路复用）都在想方设法复用连接。

## 调优点五：SO_REUSEADDR 与 SO_REUSEPORT

两个名字很像、作用不同的 socket 选项，简单了解：

- **`SO_REUSEADDR`**：允许「地址处于 `TIME_WAIT` 状态时」立即重新绑定。**最实用的场景**：你的服务器刚关掉想马上重启，却报 `Address already in use`——这就是上一次的连接还在 `TIME_WAIT`。开了 `SO_REUSEADDR` 就能立刻重启。很多网络库（包括 Tokio 的 `TcpListener` 在多数平台）默认就帮你开了。
- **`SO_REUSEPORT`**：允许**多个进程/socket 绑定到同一个 IP:端口**，由内核把新连接分摊给它们。用于「多进程/多实例监听同一端口做负载均衡」。属于进阶用法。

要精细控制这些选项，用 `socket2` crate 手动建 socket，再交给 Tokio：

```rust
// Cargo.toml: socket2 = "0.5"
use socket2::{Domain, Protocol, Socket, Type};
use std::net::SocketAddr;

fn build_listener(addr: SocketAddr) -> std::io::Result<tokio::net::TcpListener> {
    let socket = Socket::new(Domain::IPV4, Type::STREAM, Some(Protocol::TCP))?;
    socket.set_reuse_address(true)?;       // SO_REUSEADDR
    // socket.set_reuse_port(true)?;       // SO_REUSEPORT（部分平台）
    socket.set_nonblocking(true)?;         // Tokio 需要非阻塞 socket
    socket.bind(&addr.into())?;
    socket.listen(1024)?;                  // backlog：等待 accept 的队列长度
    tokio::net::TcpListener::from_std(socket.into())
}
```

> 💡 **提示**：`listen(1024)` 里的 **backlog** 是「已完成握手、等着你 `accept` 的连接队列」长度。如果你的 accept 循环处理得慢、瞬时涌入大量连接，队列满了新连接就会被拒。高并发短连接服务可以适当调大它。

## 找瓶颈的工具：tokio-console 与 flamegraph

回到那句铁律——**要测量**。除了压测数字和上一章的 metrics，这里再介绍两个「显微镜」级工具。

**`tokio-console`**：专门观察 Tokio 运行时的「任务管家」。它能实时显示每个异步任务的状态、被 poll 了多少次、有没有任务「长时间不让出线程」（正是抓上面「阻塞 worker」问题的神器），以及资源（锁、通道）的等待情况。

```toml
# 需要开启 tokio 的 tracing 特性并加 console-subscriber
# tokio = { version = "1", features = ["full", "tracing"] }
# console-subscriber = "0.4"
```
```rust
fn main() {
    console_subscriber::init(); // 在程序开头装上，然后用 tokio-console 连上观察
    // ...
}
```

**`cargo flamegraph`**（底层是 Linux 的 `perf` 或类似采样器）：生成一张**火焰图（flame graph）**，用图形直观展示「CPU 时间都花在了哪些函数上」。图里越宽的「火苗」，代表这个函数（及其调用链）占用的 CPU 越多——那就是你该重点优化的**热点（hotspot）**。

```bash
# 安装：cargo install flamegraph
# 直接跑你的 release 程序并采样，跑完生成 flamegraph.svg
cargo flamegraph --bin myserver
```

> 💡 **提示**：性能测量一定要用 **release 模式**（`cargo run --release` / `cargo build --release`）！debug 模式没开优化，慢好几倍，测出来的数字毫无参考价值。这是最常见的低级失误之一。

> 🔬 **动手试试**：拿上一章的 echo 服务器（已带 metrics），先用本章的压测客户端打一轮，记下吞吐和 p99。然后**故意制造一个瓶颈**：在服务端处理里加一句 `std::thread::sleep(Duration::from_millis(5))`（模拟阻塞 worker），再压一轮，你会看到吞吐暴跌、p99 飙升。最后把它换成 `tokio::time::sleep(...).await`，第三轮压测——吞吐大幅回升。亲手走一遍「测量→发现问题→优化→再测量」，这一课比任何理论都深刻。

## 小结

- 性能工作的铁律：**不要凭感觉优化**。遵循「**测量 → 优化 → 再测量**」的循环，只动被测量证实的瓶颈。
- 三个关键指标：**吞吐量**、**延迟**、**连接数**。延迟要看 **p50/p99/p999 分位数**，绝不能只看平均值。
- 常见调优点：
  - `set_nodelay(true)` 关掉 **Nagle 算法**，是低延迟交互服务的标配（大数据传输场景可保留）。
  - 合理的 **buffer 大小**，循环外分配、循环内复用，减少内存分配；用 `BytesMut` 复用、`Bytes` 零拷贝。
  - **绝不在异步任务里做阻塞/CPU 密集操作**——用异步版本或 `spawn_blocking`，否则会拖垮整个 worker 线程。
  - **worker 线程数**通常保持默认；用**长连接 + 连接池**复用连接省掉重复握手。
  - 了解 `SO_REUSEADDR`（快速重启）与 `SO_REUSEPORT`（多进程共享端口）。
- 工具：`tokio-console` 看任务调度、揪出阻塞；`cargo flamegraph` 找 CPU 热点。**务必用 release 模式测量。**

到这里，让服务「快而稳」的核心手艺你都握在手里了：加密、可观测、可调优。是时候把前面所有章节的知识拧成一股绳了——下一章 [第 29 章](ch29-capstone-chat-server.md)，我们从零实现一个麻雀虽小五脏俱全的**迷你聊天服务器**，作为整个第五部分的综合实战。
