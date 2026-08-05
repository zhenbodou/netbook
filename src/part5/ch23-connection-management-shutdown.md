# 第 23 章 连接管理与优雅关闭

> **本章解决什么问题**：前面几部分，你已经能用 Tokio 写出一个「来一个连接就 `tokio::spawn` 一个任务去处理」的异步服务器。它能跑，但它是个「玩具」——你按下 `Ctrl-C`，进程「啪」地一下就没了，正在传输一半的数据、正在写入的日志、还没回给客户端的响应，全部凭空蒸发。
>
> 生产级服务不能这样。它必须懂得**体面地退场**：收到停止信号后，先关上大门不再迎新客，再温柔地告诉每一桌「我们要打烊了，您把手头的事收个尾」，等所有人都走了，才熄灯锁门。
>
> **读完你能干什么**：你会用 `tokio::signal::ctrl_c` 捕获关闭信号；用 `tokio::select!` 让 accept 循环同时盯着「新连接」和「关闭信号」；用 `CancellationToken`（或 `broadcast`）把关闭意图广播给每一个连接任务；用 `JoinSet` 等所有任务真正结束后再退出；还会用 `Semaphore` 给服务器加一道「最大连接数」的护栏。最后你会得到一个可以直接 `cargo run`、体面上线的服务器骨架。

---

## 23.1 先看看「不体面」的服务器长什么样

我们从一个最朴素的异步 Echo 服务器说起。它就是第四部分那套写法的浓缩：

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("监听 127.0.0.1:8080");

    loop {
        let (mut socket, addr) = listener.accept().await?;
        // 每来一个连接，就丢给一个独立任务去处理
        tokio::spawn(async move {
            let mut buf = [0u8; 1024];
            loop {
                let n = match socket.read(&mut buf).await {
                    Ok(0) => return,          // 对端关闭
                    Ok(n) => n,
                    Err(_) => return,
                };
                if socket.write_all(&buf[..n]).await.is_err() {
                    return;
                }
            }
        });
        let _ = addr;
    }
}
```

这段代码有两个「上不了生产」的硬伤：

1. **它永远不会停**。`loop { accept }` 是个死循环，唯一能打断它的就是 `Ctrl-C` 把整个进程杀掉。而进程被杀死的一瞬间，所有 `tokio::spawn` 出去的任务会被**直接丢弃**，正在 `write_all` 到一半的连接就这么断了。
2. **它对连接「不管不问」**。有多少连接活着？谁还在传数据？主循环一无所知——它 `spawn` 完就撒手了。你想「等所有连接处理完再退出」都无从下手，因为你根本没有它们的句柄。

本章要做的，就是把这两个硬伤一个个补上。

---

## 23.2 优雅关闭的三步剧本

先把「优雅关闭（graceful shutdown）」这件事拆成人话。它就三步：

1. **不再迎新客**：跳出 accept 循环，停止接受新连接。
2. **通知在场的客人收尾**：向所有正在运行的连接任务广播一个「该走了」的信号，让它们各自把手头的活干完、把该发的响应发完、把连接干净地关掉。
3. **等人都走光**：主任务不能立刻退出，得等到所有连接任务都真正结束，才 `return`。

对应到 Tokio 的工具箱，这三步分别需要三样东西：

| 步骤 | 需要的能力 | 本章用的工具 |
|---|---|---|
| ① 不再迎新客 | 在 accept 的同时能被信号打断 | `tokio::select!` + `tokio::signal::ctrl_c` |
| ② 通知收尾 | 一处触发、多处收到的广播 | `CancellationToken`（或 `broadcast`） |
| ③ 等人走光 | 收集并 `join` 所有任务 | `JoinSet` |

下面我们一样一样搭。

---

## 23.3 第一步：让 accept 循环能被打断

`tokio::signal::ctrl_c()` 返回一个 future，它会一直挂起，直到进程收到 `Ctrl-C`（SIGINT）才完成。关键在于：我们不能傻等它，因为我们同时还要 `accept` 新连接。**「同时等两件事，谁先来就处理谁」——这正是 `tokio::select!` 的拿手好戏**（忘了的话回看[第 22 章](../part4/ch22-async-concurrency-patterns.md)）。

```rust
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("监听 127.0.0.1:8080，按 Ctrl-C 优雅关闭");

    loop {
        tokio::select! {
            // 分支一：来了新连接
            result = listener.accept() => {
                let (socket, addr) = result?;
                println!("新连接：{addr}");
                // 稍后这里会 spawn 处理任务
                drop(socket);
            }
            // 分支二：收到了 Ctrl-C
            _ = tokio::signal::ctrl_c() => {
                println!("\n收到 Ctrl-C，停止接受新连接");
                break; // 跳出循环 = 不再迎新客
            }
        }
    }

    println!("准备退出……");
    Ok(())
}
```

跑起来，它会正常接连接；你按 `Ctrl-C`，它不会「啪」地暴毙，而是打印「停止接受新连接」，然后从 `loop` 里 `break` 出来。**这就是「第一步：不再迎新客」**。

> ⚠️ **坑**：`select!` 的每个分支 future 在**没被选中**时会被丢弃，下一轮循环重新创建。`listener.accept()` 这种「随创随用」的 future 丢了没关系。但如果某个分支是「读了一半的数据」，丢弃它可能会丢数据——这个「取消安全性（cancellation safety）」的问题我们在第 24 章讲 `Framed` 时会再碰到。这里 `accept` 是取消安全的，放心。

---

## 23.4 第二步：用 CancellationToken 广播「该走了」

现在大门关了，可里面还坐着一堆客人（连接任务）。我们得有个办法「一声令下，所有人都听见」。

`tokio-util` 提供的 **`CancellationToken`（取消令牌）** 就是为此而生。它的模型极其简单：

- 一个「母令牌」，可以 `clone` 出无数份「子令牌」，它们共享同一个「是否已取消」的状态。
- 任何一份调用 `.cancel()`，所有份的状态同时变成「已取消」。
- 每个任务里 `token.cancelled().await` 会挂起，直到令牌被取消才唤醒。

> 📦 **依赖**：
> ```toml
> tokio = { version = "1", features = ["full"] }
> tokio-util = { version = "0.7", features = ["rt"] }
> anyhow = "1"
> ```

把它塞进连接任务，逻辑就变成「一边干活，一边用 `select!` 竖着耳朵听令牌」：

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;
use tokio_util::sync::CancellationToken;

async fn handle_conn(mut socket: TcpStream, token: CancellationToken) {
    let mut buf = [0u8; 1024];
    loop {
        tokio::select! {
            // 正常干活：读数据并回写
            result = socket.read(&mut buf) => {
                match result {
                    Ok(0) => break,                       // 对端关闭
                    Ok(n) => {
                        if socket.write_all(&buf[..n]).await.is_err() {
                            break;
                        }
                    }
                    Err(_) => break,
                }
            }
            // 收到关闭广播：收尾走人
            _ = token.cancelled() => {
                println!("连接收到关闭通知，正在收尾");
                let _ = socket.write_all(b"server shutting down\n").await;
                let _ = socket.shutdown().await; // 干净地关闭写半边
                break;
            }
        }
    }
}
```

看清楚这个结构：**任务不是被外力「杀死」的，而是自己「收到通知后主动 `break`」的**。这就是「优雅」与「粗暴」的本质区别——收尾工作（发告别消息、`shutdown` 刷缓冲、写日志）都有机会执行。

> 💡 **提示**：为什么用 `CancellationToken` 而不是 `broadcast`？两者都能做「一处触发、多处收到」。区别是：`broadcast` 是「消息通道」，能携带数据、能发多次；`CancellationToken` 是「一次性开关」，语义就是「取消/关闭」，还能派生**子令牌**形成树状结构（关掉父的，子的全关）。表达「关闭」这个意图，`CancellationToken` 更贴切、更省心。本章 23.8 会给出 `broadcast` 的等价写法供你对比。

---

## 23.5 第三步：用 JoinSet 等所有任务结束

大门关了、通知发了，最后一步：**主任务必须等到所有连接任务都跑完，才能退出**。否则 `main` 一 `return`，运行时一停，那些「正在收尾」的任务又会被丢弃，前功尽弃。

`tokio::task::JoinSet` 是「一组任务的集合」。你把 `spawn` 的句柄都塞进去，最后用 `join_next()` 一个个等它们结束。它比手动攒一堆 `JoinHandle` 到 `Vec` 里再逐个 `.await` 方便得多。

```rust
use tokio::task::JoinSet;

// 示意：把任务加入 JoinSet
let mut tasks = JoinSet::new();
tasks.spawn(async move {
    // 连接处理逻辑
});

// 关闭阶段：等它们全部结束
while tasks.join_next().await.is_some() {
    // 每有一个任务结束，这里就返回一次；返回 None 表示全空了
}
```

---

## 23.6 拼成完整的优雅关闭服务器

三步都齐了，现在把它们拼成一个能直接跑的完整程序：

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};
use tokio::task::JoinSet;
use tokio_util::sync::CancellationToken;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("监听 127.0.0.1:8080，按 Ctrl-C 优雅关闭");

    // 母令牌：广播关闭意图
    let shutdown = CancellationToken::new();
    // 所有连接任务的集合：用来最后等它们结束
    let mut tasks: JoinSet<()> = JoinSet::new();

    loop {
        tokio::select! {
            result = listener.accept() => {
                let (socket, addr) = result?;
                println!("新连接：{addr}（当前活跃 {}）", tasks.len() + 1);
                // 给这个任务一份子令牌
                let child_token = shutdown.child_token();
                tasks.spawn(async move {
                    handle_conn(socket, child_token).await;
                    println!("连接 {addr} 已结束");
                });
            }
            _ = tokio::signal::ctrl_c() => {
                println!("\n收到 Ctrl-C，停止接受新连接");
                break;
            }
        }
    }

    // ① 广播关闭：所有子令牌同时变成「已取消」
    shutdown.cancel();
    println!("已通知 {} 个连接收尾，等待它们结束……", tasks.len());

    // ② 等所有连接任务真正跑完
    while tasks.join_next().await.is_some() {}

    println!("所有连接已关闭，服务器退出。");
    Ok(())
}

async fn handle_conn(mut socket: TcpStream, token: CancellationToken) {
    let mut buf = [0u8; 1024];
    loop {
        tokio::select! {
            result = socket.read(&mut buf) => {
                match result {
                    Ok(0) => break,
                    Ok(n) => {
                        if socket.write_all(&buf[..n]).await.is_err() {
                            break;
                        }
                    }
                    Err(_) => break,
                }
            }
            _ = token.cancelled() => {
                let _ = socket.write_all(b"server shutting down\n").await;
                let _ = socket.shutdown().await;
                break;
            }
        }
    }
}
```

> 🔬 **动手试试**：把上面代码放进 `cargo new gshutdown` 的 `main.rs`，加好依赖后 `cargo run`。开两个终端各跑 `nc 127.0.0.1 8080`，随便打几行字确认 echo 正常。然后回到服务器终端按 `Ctrl-C`——观察两个 `nc` 都会收到 `server shutting down` 然后被断开，服务器打印「所有连接已关闭」后才退出。对比一下：如果把 `handle_conn` 里 `token.cancelled()` 那个分支删掉，再 `Ctrl-C`，你会发现服务器「卡住」退不出来，因为没人告诉连接任务该结束了。这个对比能让你彻底记住「广播」这一步的必要性。

---

## 23.7 加一道护栏：用 Semaphore 限制最大连接数

服务器不能无限接连接。每个连接都吃内存、吃文件描述符（file descriptor），成千上万个连接涌进来能把机器拖垮，甚至被人拿来做拒绝服务攻击。所以我们要给「同时在线的连接数」设一个上限。

**`tokio::sync::Semaphore`（信号量）** 是干这个的标准工具。你可以把它想象成停车场入口的一叠停车券：一共 `N` 张，进一辆车拿走一张（`acquire`），出一辆车还回一张（券被 `drop` 时自动归还）。券发完了，后面的车就得在入口等着，直到有车出来还券。

```rust
use std::sync::Arc;
use tokio::net::TcpListener;
use tokio::sync::Semaphore;

const MAX_CONNS: usize = 1000;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    // 一共 1000 张「许可证」
    let limit = Arc::new(Semaphore::new(MAX_CONNS));

    loop {
        // 先拿许可证：没券了就在这挂起等待（自然地把新连接挡在门外）
        let permit = limit.clone().acquire_owned().await?;
        let (socket, addr) = listener.accept().await?;

        tokio::spawn(async move {
            // handle_conn(socket).await;
            let _ = (socket, addr);
            // permit 在任务结束、被 drop 时自动归还许可证
            drop(permit);
        });
    }
}
```

几个关键点：

- 用 **`acquire_owned()`** 而不是 `acquire()`：前者返回一个 `OwnedSemaphorePermit`，它是 `'static` 的，可以 `move` 进 `spawn` 的任务里；后者返回的许可证借用了信号量，没法跨任务移动。这也是为什么信号量要用 `Arc` 包起来。
- **许可证靠 `Drop` 自动归还**。你不用手动「还券」，`permit` 变量随任务结束被丢弃时，名额就自动释放了。哪怕任务是 panic 结束的也照样归还，非常稳。
- **`Semaphore::new(0)` 到 `MAX` 之间挂起等待，就是天然的限流**。券发完后，`acquire_owned().await` 会一直挂起，主循环卡在这一行、不去 `accept`，新连接就被操作系统的 backlog 队列排着——服务器不会被压垮。

> ⚠️ **坑**：注意上面的顺序是「先 `acquire` 拿券，再 `accept` 收连接」。反过来「先 `accept` 再 `acquire`」也能限制处理并发，但连接已经被内核接受了、握手已经完成，只是没人处理它——在超载时会积压大量「已连接但被晾着」的 socket。生产中要根据需求选：想严格控制「已接受连接数」就先 `acquire`；想快速 `accept` 再排队处理则反之。入门先记住「先拿券」这个更稳的姿势。

> 💡 **提示**：`Semaphore` 的限流和 23.4 的优雅关闭是**正交**的两件事，可以叠加。把 `acquire_owned` 拿到的 `permit` 一起 `move` 进带 `CancellationToken` 的连接任务即可——限流管「进多少」，令牌管「怎么退」，互不干扰。

---

## 23.8 附：用 broadcast 实现同样的广播

如果你的项目里已经在用 `broadcast`（比如聊天室的消息分发），不想再引入 `CancellationToken`，也可以用它来广播关闭。思路一样，只是 API 不同：

```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 容量给 1 就够，我们只发一次关闭信号
    let (shutdown_tx, _) = broadcast::channel::<()>(1);

    // 每个连接任务持有一个 receiver
    let mut shutdown_rx = shutdown_tx.subscribe();
    tokio::spawn(async move {
        tokio::select! {
            // ...正常干活的分支...
            _ = shutdown_rx.recv() => {
                // 收到关闭广播，收尾
            }
        }
    });

    tokio::signal::ctrl_c().await?;
    // 发送端一 send（或直接被 drop），所有 receiver 的 recv() 都会返回
    let _ = shutdown_tx.send(());
    Ok(())
}
```

一个细节：`broadcast::Receiver` 的 `recv()` 在**发送端全部被 drop** 时会返回 `Err(RecvError::Closed)`。所以有时你连 `send` 都不用，直接把 `shutdown_tx` drop 掉，各任务的 `recv()` 报 `Closed` 也能当作「该关闭了」的信号。不过显式 `send(())` 语义更清楚，推荐前者。

> 💡 **提示**：`CancellationToken` vs `broadcast` 怎么选？只想表达「关闭」，用 `CancellationToken`——语义精准、能派生子令牌、不用管容量和 lag。既要广播业务消息又要顺带关闭，用手头已有的 `broadcast` 也行。别为了「关闭」这一件事专门引入一套 `broadcast` 又是容量又是订阅的，那是杀鸡用牛刀。

---

## 23.9 一张流程图，把本章串起来

```text
        ┌──────────────── main 任务 ────────────────┐
        │  loop {                                    │
        │    select! {                               │
        │      accept()  ──► spawn(handle_conn) ──┐  │
        │      ctrl_c()  ──► break  ← ①不再迎新客 │  │
        │    }                                    │  │
        │  }                                      │  │
        │  shutdown.cancel()  ← ②广播「该走了」    │  │
        │  while join_next().await {} ← ③等人走光  │  │
        └─────────────────────────────────────────┼──┘
                                                   │
                         ┌─────────────────────────┘
                         ▼           ▼           ▼
                    handle_conn  handle_conn  handle_conn
                    select! {                              各任务：
                      read()      ← 正常干活                 收到令牌 →
                      cancelled() ← 收尾、shutdown、break     主动收尾退出
                    }
```

---

## 小结

- 「玩具服务器」的两大硬伤：**停不下来**（`Ctrl-C` 直接暴毙丢数据）和**不管连接**（`spawn` 完就撒手）。生产级服务必须能**优雅关闭**。
- 优雅关闭三步剧本：**① 不再迎新客**（`select!` 让 accept 循环能被 `tokio::signal::ctrl_c` 打断并 `break`）→ **② 通知收尾**（用 `CancellationToken` 或 `broadcast` 向所有连接任务广播）→ **③ 等人走光**（用 `JoinSet` 收集任务，关闭时 `join_next` 等它们全部结束）。
- 关键心法：任务**不是被杀死的，是收到通知后自己主动收尾退出的**。收尾里可以发告别消息、`shutdown()` 刷缓冲、写日志——这就是「优雅」的含义。
- 用 `Semaphore` 给「最大并发连接数」加护栏：`acquire_owned()` 拿许可证（`move` 进任务），许可证靠 `Drop` 自动归还，券发完后 `acquire().await` 自然挂起限流。记住「先拿券、再 accept」这个更稳的姿势。
- `CancellationToken` 与 `broadcast` 都能广播关闭；表达「关闭」意图首选前者（语义精准、可派生子令牌），已有 `broadcast` 基础设施则可复用后者。

服务器现在能体面地开门、关门了。但还有一类更隐蔽的麻烦：连上来的客户端**赖着不走却又不干活**（慢连接、死连接），或者**发得太快让你处理不过来**。下一章[第 24 章](ch24-timeout-heartbeat-backpressure.md)，我们就用**超时、心跳和背压**这三板斧，收拾这些「占着茅坑」的连接。
