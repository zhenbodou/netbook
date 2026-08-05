# 第 19 章 Tokio 入门

上一章我们认识了 `Future` 和 `async`/`await`，也反复说：`Future` 是惰性的，得有个**运行时**去推动它；Rust 语言本身不带运行时，需要第三方。这个第三方，业界的答案几乎是唯一的——**Tokio**。

**本章解决的问题**：把 Tokio 这个异步运行时用起来。我们会讲清楚 `#[tokio::main]` 到底替你做了什么、怎么用 `tokio::spawn` 启动成千上万个轻量**任务（task）**、`tokio::time::sleep` 和你熟悉的 `std::thread::sleep` 有什么本质区别、以及怎么用 `tokio::join!` 并发地等多个 Future。学完这一章，你就攒齐了写异步网络程序的所有零件，[第 20 章](ch20-async-echo.md) 我们就动手写第一个异步 Echo 服务器。

## 19.1 Tokio 是什么

**Tokio 是 Rust 生态里事实上的标准异步运行时。**

回顾一下第 18 章的分工：Rust 语言提供 `Future` trait 和 `async`/`await` 语法，但**不提供**「推动 Future 前进」的运行时。Tokio 补上的正是这块缺失的拼图。它主要给你三样东西：

1. **执行器 / 调度器（scheduler）**：不停地 `poll` 你的各个 Future，在它们之间调度，谁 `Pending` 就先放一边、谁就绪了再回来推进。
2. **反应器（reactor）**：对接操作系统的 epoll / kqueue / IOCP（还记得 [第 17 章](ch17-why-async-c10k.md) 提过的吗），负责监听「哪个网络连接/定时器就绪了」，就绪了就去唤醒对应的任务。
3. **一套异步版的工具库**：异步的 TCP/UDP、定时器、通道、锁……都是「不阻塞线程」的版本，专门给异步世界用。

你可以把 Tokio 理解成异步世界的「操作系统」：它管调度、管 I/O 事件、管资源，你只管写 `async` 逻辑，剩下的它兜着。

> 💡 **提示**：Rust 也有别的运行时（比如 `async-std`、`smol`），但 Tokio 生态最大、库最全、用得最广。本书选 Tokio，你现在学的这套概念（spawn、任务、调度器）在其他运行时里也大同小异，不用担心学窄了。

## 19.2 `#[tokio::main]` 到底做了什么

第 18 章我们把 `#[tokio::main]` 当成「启动异步世界的开关」用。现在把盖子掀开。

问题的根源在于：`main` 函数是普通的同步函数，可我们想在里面 `.await`——而 `.await` 只能在 async 上下文里用，还得有运行时推动。`#[tokio::main]` 就是来搭这座桥的。它是一个**属性宏（attribute macro）**，会把你的 async main 改写成一段等价的同步代码。这段：

```rust
#[tokio::main]
async fn main() {
    println!("hello from async");
}
```

宏展开后，**大致等价于**下面这段你完全能看懂的普通代码：

```rust
fn main() {
    // 1. 手动创建一个 Tokio 运行时
    tokio::runtime::Runtime::new()
        .unwrap()
        // 2. 用 block_on 把「异步世界」跑起来，直到里面那个 Future 完成
        .block_on(async {
            println!("hello from async");
        });
}
```

看懂这两步，`#[tokio::main]` 就不神秘了：

1. **`Runtime::new()`**：建立一个 Tokio 运行时实例（含调度器、反应器、线程池）。
2. **`block_on(future)`**：这是同步世界和异步世界的**入口**。它接收一个 `Future`，然后**阻塞当前线程**，驱动这个 Future（以及它 spawn 出来的所有任务）一直跑，直到它完成，返回它的结果。

这里有个很多人绕不过的点：`block_on` 本身是**阻塞**的——它会把 `main` 所在的这个线程卡住，直到整个异步任务树跑完。这不矛盾吗？不矛盾：`block_on` 是「从外部的同步世界踏入异步世界」的那**一道门**，门里面才是非阻塞的异步天地。你需要一个阻塞点把主线程「钉」在这儿，否则 `main` 一返回程序就退出了，异步任务还没跑就被掐断。

> 💡 **提示**：`block_on` 是外层同步代码启动异步的方式；`.await` 是异步代码内部等待另一个 Future 的方式。两者别混：`main` 里用 `#[tokio::main]`（背后是 `block_on`）进入异步，进去之后一律用 `.await`。

## 19.3 tokio::spawn：启动一个异步任务

进入异步世界后，怎么让多件事**并发**地跑起来？答案是 **`tokio::spawn`**。

`tokio::spawn` 接收一个 `Future`，把它作为一个**任务（task）**交给运行时。运行时会独立地调度这个任务，它和你当前的代码**并发**推进。这和你熟悉的 `std::thread::spawn`（开一个 OS 线程）在写法上很像，但分量完全不同：

```rust
#[tokio::main]
async fn main() {
    // 交给运行时一个任务，它会和 main 后续代码并发跑
    let handle = tokio::spawn(async {
        println!("任务里：干活中");
        42
    });

    println!("main 里：我继续干别的");

    // spawn 返回一个 JoinHandle，.await 它可以等任务结束、拿到返回值
    let result = handle.await.unwrap();
    println!("任务返回了：{}", result);
}
```

几个要点：

- `tokio::spawn(future)` 立刻返回一个 **`JoinHandle`**，任务在后台被调度，不阻塞当前代码。
- `JoinHandle` 本身也是个 `Future`，`.await` 它就能等这个任务结束、拿到它的返回值（注意返回的是 `Result`，因为任务可能 panic，所以上面用了 `.unwrap()`）。

## 19.4 任务（task）：比 OS 线程轻得多的「绿色线程」

`tokio::spawn` 出来的任务，常被称作**绿色线程（green thread）**——它像线程一样能「并发地跑一段逻辑」，但**不是**操作系统线程，而是由 Tokio 在用户态自己调度的。这正是它能解决 C10K 的关键。

对比一下（呼应 [第 17 章](ch17-why-async-c10k.md) 算过的账）：

| | OS 线程（`std::thread`） | Tokio 任务（`tokio::spawn`） |
|---|---|---|
| 由谁调度 | 操作系统内核 | Tokio 运行时（用户态） |
| 内存开销 | 每个 MB 级的栈 | 每个几十到几百字节 |
| 切换成本 | 内核态上下文切换，较贵 | 用户态切换，很便宜 |
| 能开多少 | 几千个就吃紧 | 几十万、上百万都轻松 |

正因为一个任务只占几十到几百字节（它本质就是第 18 章说的那个「状态机」大小），你才能放心地「一个连接开一个任务」——`spawn` 十万个任务毫无压力。这就把第 17 章「一连接一线程」撑不住的困境，换成了「一连接一任务」，轻松解决。

> 💡 **提示**：心智模型上，你完全可以把「任务」当成「超级便宜的线程」来用——`spawn` 一个任务去处理一个连接，读起来和「开线程处理连接」一样直观。区别只是它便宜到你可以尽情开。

## 19.5 tokio::time::sleep：不阻塞线程的等待

现在讲一个特别能体现「异步 vs 同步」区别的例子：**睡觉**。

你早就会用 `std::thread::sleep` 让程序停一会儿。在异步世界里对应的是 `tokio::time::sleep`。它俩看着都是「等一段时间」，本质却天差地别：

- **`std::thread::sleep(d)`**：**阻塞整个线程**。这段时间里，线程被彻底卡死，什么也干不了——包括运行时想用这个线程去推进的**其他任务**，全被连累着一起卡住。
- **`tokio::time::sleep(d).await`**：**只暂停当前这个任务**，并把线程**让出来**。运行时趁这段时间拿这个线程去跑别的任务；等时间到了，反应器唤醒你，你的任务再从 `.await` 处继续。线程一刻都没被浪费。

> ⚠️ **坑**：**永远不要在 async 代码里调用 `std::thread::sleep`（以及其他会阻塞线程的同步操作）！** 它会把运行时的一整个工作线程卡死，让本该在这个线程上并发跑的其他任务全部挨饿、卡住，异步的好处荡然无存。在异步世界里等时间，一律用 `tokio::time::sleep(...).await`。这是初学者最常见、最隐蔽的坑之一。

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    println!("开始");
    sleep(Duration::from_secs(1)).await; // 暂停这个任务 1 秒，但不卡线程
    println!("1 秒后");
}
```

## 19.6 并发的关键：join! 一起等，而不是排队等

有了 `sleep`，我们来演示异步最爽的地方——**并发**。先看一段**错误示范**（虽然能编译，但没有并发）：

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let start = std::time::Instant::now();

    // 一个接一个 await：排队等，总共要 1 + 1 = 2 秒
    sleep(Duration::from_secs(1)).await;
    sleep(Duration::from_secs(1)).await;

    println!("耗时：{:?}", start.elapsed()); // ≈ 2 秒
}
```

这里两个 `sleep` 是**顺序** `.await` 的：先把第一个等完，才开始第二个，总共 2 秒。**这不是并发，是排队。** 之所以这样，是因为 `.await` 的语义就是「在这儿等它完成再往下走」——你连着写两个，自然一个等完再等下一个。

要让它们**同时**进行，用 **`tokio::join!`**：

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let start = std::time::Instant::now();

    // join! 同时推进两个 Future，一起等它们【都】完成
    tokio::join!(
        sleep(Duration::from_secs(1)),
        sleep(Duration::from_secs(1)),
    );

    println!("耗时：{:?}", start.elapsed()); // ≈ 1 秒！
}
```

这次只要 **1 秒**。`tokio::join!` 把括号里的多个 `Future` **同时**交给运行时推进，然后等它们**全部**完成才继续。两个「睡 1 秒」重叠在一起跑，所以总共约 1 秒。

> 💡 **提示**：为什么两个 `sleep` 能重叠？因为它们一 `.await`（在 `join!` 内部）就各自让出线程去「等定时器」，运行时可以同时挂着这两个定时器。等待是重叠的，所以总时间取决于最长的那个，而不是加起来。这正是 [第 17 章](ch17-why-async-c10k.md) 说的「等待期间不占资源，可以同时等很多」的直接体现。

> 🔬 **动手试试**：把 `join!` 版本里两个 `sleep` 的秒数改成不一样，比如 1 秒和 3 秒，猜一下总耗时是多少再运行验证。（答案：约 3 秒——`join!` 要等最慢的那个完成。）再把它改回两个顺序 `.await`，对比总耗时，亲手感受「并发」和「排队」的差别。

`join!` 和 `spawn` 都能实现并发，区别是：`join!` 在**当前任务内**并发地等几个 Future 一起完成（它们仍在同一个任务里）；`spawn` 则是把工作**甩出去**成为独立任务，交给运行时自由调度（还能被分配到别的线程上跑）。下面这个例子用 `spawn` 开一批任务，再逐个 `.await` 它们的 handle 收尾：

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    let mut handles = Vec::new();

    // 一口气 spawn 5 个任务，它们并发地跑
    for id in 0..5 {
        let handle = tokio::spawn(async move {
            sleep(Duration::from_millis(100)).await;
            println!("任务 {} 完成", id);
            id
        });
        handles.push(handle);
    }

    // 等所有任务结束
    for handle in handles {
        let id = handle.await.unwrap();
        println!("收到任务 {} 的返回值", id);
    }
}
```

5 个任务几乎同时开跑、同时睡 100 毫秒，所以总耗时约 100 毫秒而不是 500 毫秒。这就是「一个连接开一个任务」那种网络服务器的雏形。

## 19.7 两种调度器：多线程 vs 当前线程

最后补一个「知道就好」的知识点：Tokio 的运行时有两种**调度器（scheduler）**风格，决定了你的任务在**几个线程**上跑。

- **多线程调度器（multi-thread scheduler）**：`#[tokio::main]` 的**默认**选择。运行时起一个线程池（通常和 CPU 核心数相当），你 `spawn` 的任务会被分配到这些线程上，还能在线程间「偷活」（work-stealing）来均衡负载。适合服务器，能吃满多核。
- **当前线程调度器（current-thread scheduler）**：所有任务都在**同一个线程**上并发跑。没有跨线程调度，也就没有相关的同步开销。适合轻量场景、或对线程模型有特殊要求时。用 `#[tokio::main(flavor = "current_thread")]` 启用。

这里正好印证了 [第 18 章](ch18-future-async-await.md) 那句「`async` ≠ 多线程」：**当前线程调度器就是在一个线程上跑成百上千个并发任务**——并发靠的是任务在 `.await` 点相互让出线程，而不是靠多线程。多线程只是运行时可选的一种「加速」手段，不是异步并发的前提。

这也顺带解释了「任务切换发生在哪」：**任务只在 `.await` 点让出线程**。一个任务如果从头到尾不 `.await`（比如埋头做一大段纯 CPU 计算），它就会一直占着线程不放，把同线程上的其他任务饿死。

> ⚠️ **坑**：别在异步任务里做长时间的**同步 CPU 密集**计算（比如大循环、复杂加解密），它没有 `.await` 点，会长时间霸占线程、拖垮其他任务。这类活儿应该交给 `tokio::task::spawn_blocking` 放到专门的阻塞线程池里跑。这个话题后面章节还会展开，这里先记住这个红线。

> 💡 **提示**：入门阶段用默认的多线程调度器就好，无需操心选哪个。知道「有这么两种、切换发生在 `.await` 点」即可，等有明确需求时再回来选。

## 小结

这一章我们把 Tokio 的核心用法过了一遍，写异步网络程序的零件已经齐了：

- **Tokio** 是 Rust 事实标准的异步运行时，提供调度器、对接 epoll/kqueue/IOCP 的反应器、以及一整套异步工具库——是它「推动」你的 Future。
- **`#[tokio::main]`** 是个宏，展开后大致是 `Runtime::new().block_on(async { ... })`：先建运行时，再用 **`block_on`** 从同步世界踏入异步世界。`block_on` 是入口（阻塞主线程），进去之后一律用 `.await`。
- **`tokio::spawn`** 启动一个**任务（task）**，返回 `JoinHandle`（`.await` 它可拿返回值）。任务是**绿色线程**：由运行时在用户态调度，只占几十到几百字节，可轻松开几十万个——这就解决了 C10K。
- **`tokio::time::sleep(d).await`** 只暂停当前任务、让出线程；而 `std::thread::sleep` 会卡死整个线程。**异步代码里绝不能用会阻塞线程的同步操作。**
- **`tokio::join!`** 同时推进多个 Future 并等它们全部完成，实现真正的并发（连续 `.await` 只是排队）。`spawn` 则把工作甩成独立任务。
- 两种调度器：默认**多线程**、可选**当前线程**；任务切换只发生在 **`.await` 点**，别在任务里做无 `.await` 的长时间 CPU 计算。

理论和零件都备齐了。下一章我们把这些拼起来，用 Tokio 的异步 `TcpListener` 写出**第一个异步网络程序**——一个能同时招呼海量连接的 Echo 服务器，正式把前三章的「为什么」和「怎么用」落到真刀真枪的网络代码上。

➡️ 继续阅读 [第 20 章 用 Tokio 写异步 Echo 服务器](ch20-async-echo.md)。
