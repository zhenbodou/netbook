# 第 24 章 超时、心跳与背压

> **本章解决什么问题**：上一章我们让服务器学会了体面地开门关门。但线上还有一类更阴险的麻烦——**赖着不走的连接**：有的客户端连上来就没了下文，`read` 在那儿干等一小时（慢连接、死连接），白白占着内存和文件描述符；有的对端进程崩了但 TCP 连接没断，你根本不知道它已经「脑死亡」；还有的客户端发数据快得离谱，你处理不过来，消息在内存里越堆越高直到把进程撑爆（OOM）。
>
> **读完你能干什么**：你会用 `tokio::time::timeout` 给任何 `.await` 加一道「限时」，慢连接超时就踢；你会用 `interval` + `select!` 实现**心跳（heartbeat）**，定期探活、空闲太久就断开死连接；你会真正理解**背压（backpressure）**——为什么 bounded `mpsc` 满了会自动帮你「刹车」，而 unbounded 通道是个内存炸弹。最后你会写出带超时的 echo 和带心跳的连接处理器，都是可以直接跑的。

---

## 24.1 超时：给每一次 await 加一道保险丝

先看一个再普通不过的读操作：

```rust
let n = socket.read(&mut buf).await?;
```

问题在于：**如果对端连上来后一个字节都不发，这行代码会挂起多久？** 答案是——**永远**。TCP 不会因为「没数据」而报错，它就是安静地等。于是这个连接任务永远卡在这里，它占的内存、文件描述符、还有 23.7 里那张宝贵的信号量许可证，全都被无限期占用。一万个这样的「僵尸连接」就能把你服务器的名额吃光，正常用户反而进不来。这类攻击有个名字，叫 **Slowloris（慢速攻击）**。

解药是 **`tokio::time::timeout`**。它把「一个 future」和「一段时限」绑在一起，返回一个新 future：

- 原 future 在时限内完成 → 返回 `Ok(原来的结果)`。
- 超过时限还没完成 → 返回 `Err(Elapsed)`，**并把原 future 丢弃掉（也就取消了那次读操作）**。

```rust
use std::time::Duration;
use tokio::io::AsyncReadExt;
use tokio::net::TcpStream;
use tokio::time::timeout;

async fn read_with_timeout(socket: &mut TcpStream, buf: &mut [u8]) -> anyhow::Result<usize> {
    // 最多等 30 秒
    match timeout(Duration::from_secs(30), socket.read(buf)).await {
        Ok(Ok(n)) => Ok(n),                              // 30 秒内读到了 n 字节
        Ok(Err(e)) => Err(e.into()),                     // 读本身出错（如连接重置）
        Err(_elapsed) => anyhow::bail!("读取超时，踢掉这个慢连接"),
    }
}
```

注意那个「双层」结果 `Ok(Ok(n))`：**外层是 `timeout` 的「有没有超时」，内层是 `read` 本身的「有没有出错」**。初学者常常漏掉一层，记住这个嵌套结构。

> ⚠️ **坑**：`timeout` 超时后会**丢弃**被包裹的 future。对 `socket.read()` 来说，丢弃它是安全的——TCP 数据还在内核缓冲区里，下次再读就是（这叫「取消安全，cancellation-safe」）。但如果你 `timeout` 包的是一个「读了一半就把数据吞进自己内部状态」的操作（比如某些 `Framed::next`，见 24.6），中途被丢弃可能会**丢掉已经读进来的半个消息**。给「组合操作」加超时时，务必确认它取消安全，或者把超时加在更外层的循环上。

连接建立本身也该加超时。`TcpStream::connect` 在对方不可达时可能傻等很久：

```rust
use std::time::Duration;
use tokio::net::TcpStream;
use tokio::time::timeout;

async fn connect_with_timeout(addr: &str) -> anyhow::Result<TcpStream> {
    let stream = timeout(Duration::from_secs(5), TcpStream::connect(addr))
        .await
        .map_err(|_| anyhow::anyhow!("连接 {addr} 超时"))??; // 注意两个 ?
    Ok(stream)
}
```

> 💡 **提示**：结尾那 `??` 不是笔误。第一个 `?` 处理 `timeout` 的 `Result`（`map_err` 已把 `Elapsed` 转成了 `anyhow::Error`），第二个 `?` 处理 `connect` 自己的 `io::Result`。两层错误，两个 `?`，一层层剥出来。

---

## 24.2 完整示例：带读超时的 Echo 服务器

把超时嵌进上一章的 echo 循环，就得到一个「谁 30 秒不吭声就踢谁」的服务器：

```rust
use std::time::Duration;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};
use tokio::time::timeout;

const IDLE_TIMEOUT: Duration = Duration::from_secs(30);

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("监听 127.0.0.1:8080（空闲 {IDLE_TIMEOUT:?} 即断开）");

    loop {
        let (socket, addr) = listener.accept().await?;
        tokio::spawn(async move {
            if let Err(e) = echo(socket).await {
                println!("连接 {addr} 结束：{e}");
            }
        });
    }
}

async fn echo(mut socket: TcpStream) -> anyhow::Result<()> {
    let mut buf = [0u8; 1024];
    loop {
        // 每一次读都加 30 秒时限
        let n = match timeout(IDLE_TIMEOUT, socket.read(&mut buf)).await {
            Ok(Ok(0)) => return Ok(()),                 // 对端正常关闭
            Ok(Ok(n)) => n,                             // 读到了数据
            Ok(Err(e)) => return Err(e.into()),         // 读出错
            Err(_) => anyhow::bail!("空闲超时"),         // 30 秒没动静
        };
        socket.write_all(&buf[..n]).await?;
    }
}
```

> 🔬 **动手试试**：跑起来后用 `nc 127.0.0.1 8080` 连上，打字能正常 echo。然后连上以后**什么都别打，干等 30 秒**——你会看到服务器端打印「连接 ... 结束：空闲超时」并断开。这就是慢连接被踢的效果。把 `IDLE_TIMEOUT` 改成 5 秒能更快看到现象。

---

## 24.3 心跳：怎么发现「已经死了但连接还在」的对端

超时能踢掉「不发数据」的连接，但有个更棘手的场景：**双方都没数据要发，但连接得保持着**（比如一个长连接的推送服务，客户端就是挂在那儿等通知）。这时你不能因为「30 秒没数据」就把人踢了——人家是正常空闲。

可问题来了：如果对端的**网线被拔了**、或者**进程崩了**，TCP 连接可能在很长时间内（甚至几十分钟）都不会报错，你这边的 `read` 会一直乖乖地等。你以为连接好好的，其实对面早没了。这叫「**半开连接（half-open connection）**」。

解决办法是**心跳（heartbeat）**，也叫 keepalive：**双方约定，隔一段时间就互相发一个「我还活着」的小消息（ping），对方回一个（pong）。如果连续几个周期都收不到对方任何消息，就判定它死了，主动断开。**

实现心跳的核心工具是 **`tokio::time::interval`**——一个「定时器闹钟」，每隔固定时间 `tick()` 一次。把它和 `read` 一起塞进 `select!`：

```rust
use std::time::Duration;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;
use tokio::time::{interval, Instant};

const PING_INTERVAL: Duration = Duration::from_secs(10); // 每 10 秒发一次 ping
const DEAD_AFTER: Duration = Duration::from_secs(30);    // 30 秒没收到任何东西 = 死了

async fn heartbeat_loop(mut socket: TcpStream) -> anyhow::Result<()> {
    let mut buf = [0u8; 1024];
    let mut ticker = interval(PING_INTERVAL);
    let mut last_seen = Instant::now(); // 上次收到对端任何数据的时刻

    loop {
        tokio::select! {
            // 分支一：对端发来了数据（可能是业务数据，也可能是 pong）
            result = socket.read(&mut buf) => {
                match result {
                    Ok(0) => return Ok(()),                 // 对端关闭
                    Ok(_n) => {
                        last_seen = Instant::now();         // 记账：对方还活着
                        // 这里正常处理业务数据 / 识别 pong……
                    }
                    Err(e) => return Err(e.into()),
                }
            }
            // 分支二：闹钟响了，该检查+发 ping 了
            _ = ticker.tick() => {
                if last_seen.elapsed() > DEAD_AFTER {
                    anyhow::bail!("超过 {DEAD_AFTER:?} 没收到对端消息，判定连接已死");
                }
                // 还活着，发个 ping 探一下
                socket.write_all(b"PING\n").await?;
            }
        }
    }
}
```

读一下这个结构，它同时在做两件事：

1. **只要对端发来任何数据（业务数据或 pong），就刷新 `last_seen`**——这是「续命」。
2. **每 10 秒闹钟响一次**：先检查「上次听到对方是不是已经超过 30 秒了」，是就判死；否则发个 `PING` 主动探活。

> 💡 **提示**：为什么「超时阈值」（30 秒）要设成「心跳间隔」（10 秒）的好几倍？因为网络会抖动，偶尔一两个 ping 丢了很正常。留出「连丢两三个才判死」的余量，能避免把只是网络卡了一下的好连接误杀。经验值：**超时阈值 ≈ 心跳间隔 × 3**。

> ⚠️ **坑**：`interval` 的第一次 `tick()` 会**立即**返回（不等一个周期），这是它的设计。如果你不想一上来就发 ping，可以先手动 `ticker.tick().await` 消费掉第一次，或者用 `interval_at` 指定首次触发时间。另外，如果某一拍因为你在忙别的而错过了，`interval` 默认会「追账」快速补上——想改成「错过就算了」用 `ticker.set_missed_tick_behavior(MissedTickBehavior::Delay)`。

---

## 24.4 背压：当你处理不过来的时候

现在来讲本章最重要、也最容易被初学者忽略的概念——**背压（backpressure）**。

先讲个画面。想象一条流水线：上游工人（生产者）飞快地把零件放上传送带，下游工人（消费者）慢吞吞地组装。如果传送带**无限长**，会发生什么？零件会在传送带上越堆越多，堆到仓库爆满、压垮整条线。正确的做法是：**传送带的长度是有限的。它满了，上游工人就必须停下来等——这个「往回顶」的力，就是背压。**

在 Tokio 里，这条「传送带」通常就是 `mpsc` 通道。它有两种：

- **`mpsc::channel(capacity)`**：**有界（bounded）**。容量满了以后，`send().await` 会**挂起**，直到消费者取走一个、腾出位置。
- **`mpsc::unbounded_channel()`**：**无界（unbounded）**。`send()` 永远立即成功，永不挂起。

关键洞察：**有界通道的「send 挂起」，就是背压的实现机制**。生产者被 `send().await` 挡住的那一刻，它就自动慢下来了，快到能匹配消费者的速度。你什么额外代码都不用写，限流是「免费」自带的。

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // 有界通道，容量 32：最多缓冲 32 条消息
    let (tx, mut rx) = mpsc::channel::<u64>(32);

    // 生产者：拼命发
    tokio::spawn(async move {
        for i in 0.. {
            // 通道满了，这行会自动挂起，直到消费者腾出空位——这就是背压！
            if tx.send(i).await.is_err() {
                break; // 消费者没了（rx 被 drop），停止生产
            }
        }
    });

    // 消费者：故意处理得很慢
    while let Some(item) = rx.recv().await {
        println!("处理 {item}");
        tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    }
}
```

跑这段代码你会看到：生产者明明写的是 `for i in 0..`（想尽快发到天荒地老），但实际输出是**每 100 毫秒才前进一个**。为什么？因为通道只有 32 格，一旦填满，`tx.send(i).await` 就被卡住，生产者被迫降速到和消费者一致。**这就是背压在默默工作。**

> ⚠️ **坑**：**千万别拿 `unbounded_channel` 当「性能优化」。** 很多人觉得「无界 = 永不阻塞 = 更快」，恰恰相反——它把「限速」这道安全阀拆了。一旦生产速度持续快过消费速度（网络里太常见了：一个高速客户端 + 一个慢磁盘写入），消息就在内存里无限堆积，内存曲线一路飙升，最后 **OOM，整个进程被系统杀掉**。这种 bug 在压测或线上高峰才暴露，极难排查。**默认永远用有界 `channel(capacity)`，把「我能囤多少」明明白白写出来。** 只有当你 100% 确定生产速率天然有上界（比如消息来自一个你自己控制的、慢速的定时器）时，才考虑无界。

> 💡 **提示**：`send().await` 被背压挂起时，如果你**不想无限等**，可以给它套上 24.1 的 `timeout`：`timeout(dur, tx.send(item)).await`。超时说明下游已经严重堵塞，你可以选择丢弃这条消息（对可丢的遥测数据合适）或断开这个太快的生产者。这是「背压 + 超时」的经典组合。

---

## 24.5 背压是会「传染」的——这正是它的威力

背压最漂亮的地方在于它**会沿着链条一路往回传**。设想一个典型的服务器数据流：

```text
TCP socket ──read──► 解析任务 ──mpsc(bounded)──► 处理任务 ──write──► 数据库
   (源头)                          (传送带)                        (慢瓶颈)
```

当数据库变慢（瓶颈），处理任务就取不动 `rx.recv()`，于是那个有界 `mpsc` 很快填满，于是解析任务的 `tx.send().await` 被挂起，于是它不再从 socket `read`，于是**内核的 TCP 接收缓冲区**填满，于是 TCP 靠**滑动窗口（sliding window）**通知对端「我这边满了，你别发了」，于是**对端的发送也慢下来了**。

看到没？一个数据库的慢，靠一层层背压，最终一路顶到了几千公里外的客户端，让它自己降速——**全程没有一行「限流代码」，没有一个字节被丢，没有一点内存爆炸**。这就是「用有界通道」这个简单选择带来的、系统级的自我保护。反过来，只要你在链条中间插一个 unbounded 通道，这条背压链就在那里**断掉**了，那一段会无限膨胀。

---

## 24.6 Framed 的 Sink 缓冲与 flush

如果你用第四部分的 `Framed` + 自定义 Codec 收发消息（把 `Framed` 拆成 `Sink`/`Stream` 两半），有个和背压密切相关的细节：**写出去的消息不一定马上到网络上**。

`SinkExt` 提供两组方法，区别很关键：

- **`feed(item).await`**：把消息**塞进 `Framed` 内部的写缓冲区**，但不保证立刻发到 socket。适合连续塞很多条时用，攒着一起发更高效。
- **`send(item).await`**：等价于 `feed` 之后再 `flush`——**塞进去并确保刷到 socket**。发单条、或发完想立刻让对方收到时用它。
- **`flush().await`**：把缓冲区里攒着的东西**全部刷到 socket**。

```rust
use futures::SinkExt;
use tokio::net::TcpStream;
use tokio_util::codec::{Framed, LinesCodec};

async fn send_batch(socket: TcpStream, lines: Vec<String>) -> anyhow::Result<()> {
    let mut framed = Framed::new(socket, LinesCodec::new());

    // 批量场景：先用 feed 把 N 条都塞进缓冲区（不逐条刷，减少系统调用）
    for line in lines {
        framed.feed(line).await?;
    }
    // 最后统一 flush 一次，一起发出去
    framed.flush().await?;
    Ok(())
}
```

> 📦 **依赖**：
> ```toml
> tokio = { version = "1", features = ["full"] }
> tokio-util = { version = "0.7", features = ["codec"] }
> futures = "0.3"
> anyhow = "1"
> ```

这和背压什么关系？`Framed` 的 `Sink` 在**内部写缓冲区满、且 socket 又暂时写不进去**（对端 TCP 窗口满了）时，`feed`/`send` 的 `.await` **也会挂起**——这同样是背压，只不过发生在「你 → 对端」这个方向。所以你用 `Framed` 往外发消息，天然也是被背压保护的，前提是你**老老实实 `.await`**，别把 `send` 的 future 攒起来不管。

> ⚠️ **坑**：只 `feed` 不 `flush`（也不 `send`），消息会**一直待在缓冲区里发不出去**，对端干等。批量 `feed` 之后**一定要记得 `flush`**。另外接上 24.1 的取消安全性：给 `framed.next()`（读一个完整消息）加 `timeout` 时要小心——如果一个消息分了好几个 TCP 包才收全，`next()` 中途被超时丢弃，`Framed` 内部已读进的半个消息**会保留在解码缓冲里**（`Framed` 的 `next` 在这一点上其实是取消安全的，下次 `next` 会接着解），但如果你换成手写的、把状态存在栈上的读取逻辑就未必了。原则不变：**给组合操作加超时，先确认它取消安全。**

---

## 24.7 三板斧速查

| 工具 | 解决什么 | 关键 API | 一句话记忆 |
|---|---|---|---|
| 超时 timeout | 慢连接/死等占资源 | `tokio::time::timeout(dur, fut)` | 给任意 await 加保险丝，`Ok(Ok(_))` 双层解包 |
| 心跳 heartbeat | 半开连接、探活 | `interval` + `select!` + `last_seen` | 定期 ping，超阈值没回音就判死 |
| 背压 backpressure | 生产快过消费、内存爆 | 有界 `mpsc::channel(cap)` | `send().await` 满了自动挂起 = 免费限流 |

---

## 小结

- **超时**：用 `tokio::time::timeout(dur, fut)` 给任何 `.await` 加时限，慢连接/死等就踢，防住 Slowloris 式的资源占用。记住结果是**双层嵌套**（`Ok(Ok(n))` = 没超时 + 没出错），以及超时会**丢弃 future**，用在组合操作上要确认「取消安全」。
- **心跳**：用 `interval` + `select!`，一边读数据一边定时探活，靠 `last_seen` 记录「上次听到对方」的时刻，超过阈值没回音就判定连接已死、主动断开。阈值设成心跳间隔的约 3 倍，容忍网络抖动。注意 `interval` 首拍会立即触发。
- **背压**：这是本章的灵魂。**有界 `mpsc::channel(cap)` 满了以后 `send().await` 会挂起，从而自动让生产者降速——这就是背压，是免费的限流。** 背压会沿数据链一路往回传，最终让客户端自己刹车，全程不丢数据、不爆内存。
- **`unbounded_channel` 是内存炸弹**（⚠️）：它拆掉了背压这道安全阀，生产持续快过消费就会无限堆积直到 OOM。**默认永远用有界通道。**
- **`Framed` 的 Sink**：`feed` 只塞进缓冲、`send` = `feed` + `flush`、`flush` 统一刷出。批量 `feed` 后**务必 `flush`**，否则消息卡在缓冲里发不出去。写方向同样受背压保护。

服务器现在既能优雅关门，又能踢掉赖着的连接、扛得住发得太快的客户端。但我们一路走来欠了一屁股债——前面章节里到处是「先 `unwrap`，以后再说」。网络世界里错误是**家常便饭**（连接随时断、数据随时非法）。下一章[第 25 章](ch25-error-handling.md)，我们就来还这笔债，把服务器的错误处理做**健壮**：让单个连接的出错，绝不拖垮整个服务器。
