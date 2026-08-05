# 第 22 章 异步并发模式：任务、通道与共享状态

到上一章为止，我们已经能用 Tokio 优雅地处理单个连接了：`spawn` 一个任务、用 `Framed` 收发消息。但真实的服务器是一群任务在协作——一个用户发的消息要转给另一个用户，成百上千个连接要共享同一份「在线名单」，某个连接要能被优雅地超时或关闭。

**本章解决的问题是：在异步世界里，任务之间怎么通信、怎么共享数据、怎么同时等待多件事。** 这一章介绍的都是搭建真实服务（比如第 29 章的聊天室）时天天要用的「零件」，我们逐个过，每个都配一个能跑的小例子。

> 📦 **依赖**
> ```toml
> [dependencies]
> tokio = { version = "1", features = ["full"] }
> ```
> 本章用到的 `mpsc`、`oneshot`、`broadcast`、`Mutex`、`select!` 全在 `tokio::sync` 和 `tokio` 里，`full` 已经全带上了。

先给一张总览，遇到问题时按这张表选零件：

| 你想干的事 | 用哪个零件 |
| --- | --- |
| 多个任务往一个任务发消息（工作队列、汇聚） | `mpsc`（多生产者单消费者通道）|
| 发一个请求，等一个结果回来（一次性） | `oneshot` |
| 一份消息广播给所有订阅者（聊天室群发） | `broadcast` |
| 多个任务读写同一份数据 | `Arc<Mutex<T>>` |
| 同时等好几件事，谁先好用谁（超时、关闭） | `select!` |

## mpsc：任务间的「消息队列」

`mpsc` 是 **multi-producer, single-consumer**（多生产者、单消费者）的缩写：可以有很多个「发送端」（`Sender`）往通道里塞消息，但只有一个「接收端」（`Receiver`）在另一头取。这是任务间通信最常用的方式——把「谁来处理」和「谁产生活儿」解耦开。

`Sender` 可以随意 `clone` 分发给多个任务，`Receiver` 则只有一个。看个例子：三个生产者任务往通道里发数字，一个消费者任务收下来累加。

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    // 创建一个容量为 32 的有界通道
    let (tx, mut rx) = mpsc::channel::<i32>(32);

    // spawn 三个生产者，每个都拿一份克隆的发送端
    for id in 0..3 {
        let tx = tx.clone();
        tokio::spawn(async move {
            for i in 0..5 {
                // send 是异步的：通道满时会在这里等（背压！下面细说）
                tx.send(id * 100 + i).await.unwrap();
            }
        });
    }

    // 关键：把最初那个 tx 丢掉，否则下面的 recv 永远等不到通道关闭
    drop(tx);

    // 消费者：一直收，直到所有发送端都被 drop（通道关闭），recv 返回 None
    let mut sum = 0;
    while let Some(value) = rx.recv().await {
        sum += value;
    }
    println!("全部收完，合计 = {sum}");
}
```

两个要点：

- **`recv().await` 返回 `Option`**：`Some(v)` 是一条消息，`None` 表示「所有发送端都没了，通道关闭」。这正是 `while let Some(..)` 循环能自然退出的原因。
- **别忘了 `drop(tx)`**：只要还有任何一个 `Sender` 存活，`recv` 就认为「可能还有人要发」，会一直等下去。我们把克隆分给了子任务，但主函数手里还攥着最初那个 `tx`——如果不 `drop` 它，即使子任务全跑完了，`recv` 也不会返回 `None`，消费循环就卡死了。这是新手常踩的坑。

> ⚠️ **坑**
> 「消费者收不到 `None`、程序挂起不退出」，十有八九是某处还留着一个没释放的 `Sender`（常常就是主任务或某个闭包里那份）。排查时先数一数：所有 `Sender`（含 clone）是不是都在该结束时被 `drop` 了。

### bounded vs unbounded 与「背压」

上面用的 `mpsc::channel(32)` 是**有界（bounded）**通道，容量 32。还有一个 `mpsc::unbounded_channel()` 是**无界（unbounded）**的：

```rust
let (tx, mut rx) = mpsc::unbounded_channel::<i32>();
tx.send(10).unwrap();          // 注意：无界通道的 send 不是异步的，不用 .await
```

两者的关键区别在通道**满了**的时候：

- **有界通道**：满了之后，生产者的 `send(..).await` 会**在那里等**，直到消费者取走一些、腾出空位。这个「生产者被迫慢下来等消费者」的机制，就叫**背压（backpressure）**。它是好事——它让快的生产者不会把慢的消费者活活淹死、把内存撑爆。
- **无界通道**：永远不会「满」，`send` 从不等待。听起来很爽，但危险：如果生产者持续比消费者快，通道里积压的消息会越来越多，内存无限增长，最终 OOM（内存耗尽）。

> 💡 **提示**
> **默认用有界通道**，给容量选一个合理的值（几十到几千，看场景）。让背压帮你自动限流。只有在你非常确定生产速率受控、或者绝不能阻塞生产者的少数场景，才考虑无界通道。背压是异步系统健康的重要一环，第五部分做实战项目时我们还会再遇到它。

## oneshot：一次性的「请求-响应」信使

`mpsc` 是「持续的管道」，而 `oneshot` 是「一次性的信使」：它只能传**一个**值，发一次就用完了。最典型的用途是「我给某个任务派个活儿，然后等它把结果送回来」。

```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx, rx) = oneshot::channel::<i32>();

    // 派一个任务去算点东西
    tokio::spawn(async move {
        let result = 20 + 22; // 假装是个耗时计算
        // 把结果通过 oneshot 送回去。注意 send 不是异步的，也只能调一次
        let _ = tx.send(result);
    });

    // 在这里等结果。rx 本身就是个 Future，直接 .await
    match rx.await {
        Ok(value) => println!("拿到结果：{value}"),
        Err(_) => println!("对端没发就把 sender 丢了"),
    }
}
```

特点：

- `tx.send(v)` 是同步的（不用 `.await`），且**只能调用一次**——`send` 会消耗掉 `tx`。
- `rx` 本身就是个 `Future`，`rx.await` 直接等那个值。如果发送端没发送就被 `drop` 了，`rx.await` 会返回 `Err`。

`oneshot` 常常和 `mpsc` 搭配：请求方通过 `mpsc` 把「命令 + 一个 oneshot 的 sender」发给处理方，处理方干完活用那个 oneshot 把结果送回。本章最后的 actor 模式就是这个套路的完整演示。

## broadcast：一份消息，人手一份

`mpsc` 里一条消息只会被**一个**接收者拿走。但聊天室的需求正相反：一个人发言，**所有**在线的人都要收到。这时候用 `broadcast`——每个订阅者都会收到发布的每一条消息的**副本**。

```rust
use tokio::sync::broadcast;

#[tokio::main]
async fn main() {
    // 容量 16：指每个接收者最多缓存 16 条还没读的消息
    let (tx, mut rx1) = broadcast::channel::<String>(16);
    // 再订阅一个接收端
    let mut rx2 = tx.subscribe();

    // 两个订阅者各自开个任务收消息
    let h1 = tokio::spawn(async move {
        while let Ok(msg) = rx1.recv().await {
            println!("[订阅者 1] 收到：{msg}");
        }
    });
    let h2 = tokio::spawn(async move {
        while let Ok(msg) = rx2.recv().await {
            println!("[订阅者 2] 收到：{msg}");
        }
    });

    // 发布两条消息，两个订阅者都会各收到一份
    tx.send("大家好".to_string()).unwrap();
    tx.send("散会".to_string()).unwrap();

    // 丢掉发送端，两个接收循环会收到 Closed 而退出
    drop(tx);
    let _ = tokio::join!(h1, h2);
}
```

要点：

- `tx.subscribe()` 可以随时多要一个接收端；每个接收端都从「订阅那一刻之后」的消息开始收。
- `recv().await` 返回的是 `Result`，因为除了正常收到消息，还有两种特殊情况：发送端全没了（`RecvError::Closed`），或者——

> ⚠️ **坑**
> `broadcast` 的容量是**每个接收者各自的缓冲上限**。如果某个接收者读得太慢，缓冲区里积压超过容量，最老的消息会被**直接丢弃**，这个慢接收者下次 `recv` 会得到 `RecvError::Lagged(n)`（告诉你「你落后了、丢了 n 条」）。这是 `broadcast` 的刻意设计——它宁可丢消息也不让一个慢订阅者拖垮整个广播。写聊天室时要处理这个 `Lagged` 分支（通常是记个日志、跳过继续收），别 `unwrap` 到崩溃。

`broadcast` 正是第 29 章聊天室群发的核心零件，到时候我们会把它和 mpsc、`Framed` 组装成一个完整的多人聊天服务器。

## 共享状态：`Arc<Mutex<T>>`，以及两种 Mutex 的抉择

通道是「传递所有权」的通信方式（消息发出去就归对方了）。但有时你就是需要多个任务**共享**同一份可变数据——比如一张「用户名 → 连接」的在线表。经典做法和第 8、9 章多线程时一样：`Arc<Mutex<T>>`。`Arc`（原子引用计数）让多个任务共享所有权，`Mutex`（互斥锁）保证同一时刻只有一个任务能改。

```rust
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex; // 注意：这里用的是 tokio 的 Mutex

#[tokio::main]
async fn main() {
    // 一张共享的计数表
    let shared: Arc<Mutex<HashMap<String, i32>>> = Arc::new(Mutex::new(HashMap::new()));

    let mut handles = vec![];
    for _ in 0..10 {
        let shared = Arc::clone(&shared); // 每个任务拿一份 Arc 克隆
        handles.push(tokio::spawn(async move {
            // 上锁（异步版要 .await），改完自动解锁
            let mut map = shared.lock().await;
            *map.entry("hits".to_string()).or_insert(0) += 1;
        }));
    }

    for h in handles {
        h.await.unwrap();
    }

    let map = shared.lock().await;
    println!("hits = {}", map["hits"]); // 10
}
```

现在到了本章最需要小心的一个坑：**该用 `std::sync::Mutex` 还是 `tokio::sync::Mutex`？**

它们不是「异步项目就一律用 tokio 版」这么简单。真正的分界线是——**你在持有锁的期间，需不需要跨越一个 `.await`？**

- **`std::sync::Mutex`（标准库版）**：加锁不需要 `.await`（`lock().unwrap()`）。它的锁守卫（`MutexGuard`）**不是 `Send`**，因此**不能跨越 `.await` 持有**——如果你在多线程运行时里锁着 std 的 Mutex 然后 `.await`，编译器会直接报错（大意是 guard 不能安全地在 `.await` 点跨线程）。这其实是编译器在保护你。
- **`tokio::sync::Mutex`（Tokio 版）**：加锁要 `.await`（`lock().await`），它的守卫**可以**安全地跨越 `.await` 持有。代价是它比 std 版更重、更慢。

那到底怎么选？记住这条经验法则：

> **能用 `std::sync::Mutex` 就用它。只有当你确实需要在持锁期间跨越 `.await`（比如锁着某个连接、`.await` 一个网络发送）时，才换成 `tokio::sync::Mutex`。**

绝大多数共享状态的操作——往 HashMap 插一条、给计数器加一、读个字段——都是纯内存操作，一瞬间就完成，根本不需要 `.await`。这种情况用 `std::sync::Mutex` 又快又好：

```rust
use std::sync::{Arc, Mutex}; // 标准库版

let counter = Arc::new(Mutex::new(0i32));
{
    let mut n = counter.lock().unwrap(); // 不需要 .await
    *n += 1;
} // 锁在这里立刻释放，中间没有任何 .await
```

> ⚠️ **坑**
> **持有锁跨越 `.await` 是异步编程最经典的性能陷阱**。想象一下：某任务锁住了共享数据，然后 `.await` 一个可能要等很久的网络 IO。在它 `.await` 让出、等 IO 的整段时间里，锁一直攥在手里，**所有其他想访问这份数据的任务全被堵住**。轻则吞吐暴跌，重则死锁。所以：
> - 用 `std::sync::Mutex` 时，编译器会拦住你「跨 await 持锁」——顺着它的意思改，别硬来。
> - 用 `tokio::sync::Mutex` 时，编译器不拦你，但你要**自觉**尽量缩短持锁时间：能在锁外做的事（尤其是 `.await`）就挪到锁外。常用手法是「进临界区、快速取到需要的数据、立刻解锁、再去做 `.await` 的慢活」。

如果你发现自己老是在跟锁较劲——担心持锁时间、担心死锁——那往往是个信号：也许该换个思路，用下面的 **actor 模式**，让「一个任务独占数据」，从根上绕开共享锁。

## `select!`：同时等多件事，谁先好用谁

到目前为止，一个任务一次只 `.await` 一件事。但现实里常常要「同时盯着好几件事，哪件先发生就先处理哪件」：一边收网络消息、一边盯着关闭信号、一边设个超时。这就是 `tokio::select!` 的舞台。

`select!` 同时跑多个分支（每个分支是一个 `.await`），**谁先就绪就执行谁的处理代码，其余的直接取消**。

一个「收消息，但最多等 5 秒，超时就放弃」的例子：

```rust
use tokio::sync::mpsc;
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel::<&str>(8);

    tokio::spawn(async move {
        sleep(Duration::from_secs(1)).await;
        let _ = tx.send("来消息啦").await;
    });

    // select! 的两个分支赛跑，谁先就绪走谁
    tokio::select! {
        // 分支一：收到消息
        maybe_msg = rx.recv() => {
            match maybe_msg {
                Some(msg) => println!("收到：{msg}"),
                None => println!("通道关闭了"),
            }
        }
        // 分支二：5 秒超时
        _ = sleep(Duration::from_secs(5)) => {
            println!("等太久了，超时放弃");
        }
    }
}
```

上面消息 1 秒就来了，所以走分支一；如果把发送端那个 `sleep` 改成 10 秒，就会先触发 5 秒的超时分支。这就是**超时**的标准实现思路（也可以直接用 `tokio::time::timeout` 包一层，本质一样）。

`select!` 还是实现**优雅关闭（graceful shutdown）**的关键。典型的连接处理循环会同时盯着「有新消息要处理」和「收到了关闭信号」：

```rust
loop {
    tokio::select! {
        maybe_msg = framed.next() => {
            match maybe_msg {
                Some(Ok(msg)) => { /* 处理消息 */ }
                _ => break, // 连接关了或出错
            }
        }
        _ = shutdown_rx.recv() => {
            println!("收到关闭信号，收尾退出");
            break;
        }
    }
}
```

> ⚠️ **坑**
> `select!` 有个进阶概念叫「取消安全性（cancellation safety）」：某个分支就绪时，其余分支的 Future 会被**中途取消**。如果一个被取消的分支做了「取一半就丢」会出问题的操作（比如从流里读了半条消息就被取消，那半条就丢了），就会出 bug。`rx.recv()`、`framed.next()` 这类是取消安全的（没就绪时不会消费任何东西），可以放心放进 `select!`。写复杂分支前，先确认它取消安全。这个话题我们在做超时和优雅关闭的实战时再深入。

## actor 模式：用「一个任务管一份数据」取代锁

前面说到，跟锁较劲很累。有一种更「异步友好」的思路：**把一份数据交给唯一一个任务独占**，其他任务想读写它，就通过 `mpsc` 给这个任务发「命令」，它排队处理。这样数据从头到尾只有一个任务碰得到，**根本不需要锁**。这就是 **actor 模式**。

把前面的零件拼起来：`mpsc` 发命令、`oneshot` 收结果。我们做一个「计数器 actor」：

```rust
use tokio::sync::{mpsc, oneshot};

// 外界能对计数器发的命令
enum Command {
    Increment,
    Get { resp: oneshot::Sender<i64> }, // 请求当前值，附带一个「回信信封」
}

// actor 本体：独占 count，通过 receiver 收命令
struct CounterActor {
    receiver: mpsc::Receiver<Command>,
    count: i64,
}

impl CounterActor {
    async fn run(mut self) {
        // 一条条处理命令，直到所有发送端都没了
        while let Some(cmd) = self.receiver.recv().await {
            match cmd {
                Command::Increment => self.count += 1,
                Command::Get { resp } => {
                    // 用 oneshot 把当前值送回给请求者
                    let _ = resp.send(self.count);
                }
            }
        }
    }
}

// 给外界用的「句柄」：可随意 clone，内部只是持有一个 Sender
#[derive(Clone)]
struct CounterHandle {
    sender: mpsc::Sender<Command>,
}

impl CounterHandle {
    fn new() -> Self {
        let (sender, receiver) = mpsc::channel(32);
        // 启动 actor 任务，让它独自看管 count
        tokio::spawn(CounterActor { receiver, count: 0 }.run());
        Self { sender }
    }

    async fn increment(&self) {
        let _ = self.sender.send(Command::Increment).await;
    }

    async fn get(&self) -> i64 {
        let (resp_tx, resp_rx) = oneshot::channel();
        // 把命令连同「回信信封」一起发过去
        let _ = self.sender.send(Command::Get { resp: resp_tx }).await;
        // 等 actor 把结果送回来
        resp_rx.await.unwrap()
    }
}

#[tokio::main]
async fn main() {
    let handle = CounterHandle::new();

    // 多个任务并发地对同一个计数器 +1，全程没有任何锁
    let mut tasks = vec![];
    for _ in 0..100 {
        let h = handle.clone();
        tasks.push(tokio::spawn(async move { h.increment().await }));
    }
    for t in tasks {
        t.await.unwrap();
    }

    println!("最终计数 = {}", handle.get().await); // 100
}
```

细品这个结构：

- **`CounterActor`** 独占 `count`，是唯一能碰它的地方。它就在一个 `while let` 循环里排队处理命令——没有并发访问，自然不需要锁。
- **`CounterHandle`** 是给外界的门面，能自由 `clone` 分发给任意多个任务。它内部只是一个 `Sender`，方法把「意图」翻译成 `Command` 发过去。
- **`oneshot`** 解决「我要拿返回值」：`get` 发命令时随手塞一个 oneshot 的 sender 进去，actor 处理完用它回信。这就是「请求-响应」的经典组合。

actor 模式的好处：数据访问天然串行、无锁、无死锁风险，且「命令」这个边界让代码意图非常清晰。第五部分做复杂状态管理（比如聊天室的房间管理、游戏服务器的世界状态）时，actor 模式常常比一把大锁优雅得多。

> 💡 **提示**
> 什么时候用锁、什么时候用 actor？粗略地说：**共享数据简单、访问极短、竞争不激烈**，`Arc<std::sync::Mutex<T>>` 最省事；**状态复杂、要维护不变量、或想彻底避开锁的心智负担**，就上 actor。两者没有绝对优劣，看场景权衡。

## 小结

这一章我们集齐了异步并发的核心零件：

- **`mpsc`**：多生产者单消费者通道，任务间传消息的主力。优先用**有界**通道，靠**背压**自动限流；小心「`Sender` 没 drop 干净导致 `recv` 不返回 `None`」。
- **`oneshot`**：一次性的请求-响应信使，`rx` 本身就是 Future。
- **`broadcast`**：一份消息广播给所有订阅者，聊天室群发的核心；注意慢订阅者会收到 `Lagged` 并丢消息。
- **`Arc<Mutex<T>>` 共享状态**：能用 `std::sync::Mutex` 就用它（快、且编译器帮你拦住跨 await 持锁）；只有必须在持锁期间 `.await` 时才用 `tokio::sync::Mutex`，并自觉缩短持锁时间。
- **`select!`**：同时等多件事、谁先就绪用谁，超时与优雅关闭的基石；留意分支的取消安全性。
- **actor 模式**：mpsc + oneshot + 一个独占数据的任务，用「串行处理命令」优雅地取代共享锁。

至此，第四部分「异步网络编程（Tokio）」就告一段落了。你已经掌握了从异步原理、Tokio 运行时，到异步 IO、协议编解码，再到任务通信与共享状态的整条链路——足够动手搭建真正并发、健壮的网络服务了。接下来的第五部分，我们会把这些零件组装成一个个完整的实战项目（比如那个反复预告的多人聊天室），把知识真正变成能跑、能用的东西。
