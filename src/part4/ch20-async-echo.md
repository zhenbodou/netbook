# 第 20 章 写一个异步 Echo 服务器

前面几章我们把「异步」的原理讲透了：Future 是一个可以被反复轮询、还没算完就先让出去的「未完成的活儿」，`async/await` 是写这种活儿的语法糖，而 Tokio 则是那个负责调度和驱动这些活儿的运行时（runtime）。原理归原理，**本章解决的问题是：把这套东西真正用起来，写一个能扛住大量并发连接的网络服务器。**

我们回到最熟悉的起点——Echo（回声）服务器：客户端发什么，服务器原样发回什么。第 7 章我们用同步阻塞的 `std::net` 写过它，第 8 章又用「一个连接一个线程」（thread-per-connection）的方式让它能同时服务多个客户端。这一章，我们用 Tokio 把它重写一遍，你会亲眼看到：几乎一样的代码结构，但底层的并发成本降了好几个数量级。

## 先回忆一下：第 8 章的线程版长什么样

第 8 章里，我们的服务器主循环大概是这样的（同步版本）：

```rust
use std::io::{Read, Write};
use std::net::TcpListener;
use std::thread;

fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    println!("同步 echo 服务器已启动：127.0.0.1:8080");

    for stream in listener.incoming() {
        let mut stream = stream?;
        // 每来一个连接，就开一个操作系统线程去伺候它
        thread::spawn(move || {
            let mut buf = [0u8; 1024];
            loop {
                let n = stream.read(&mut buf).unwrap();
                if n == 0 {
                    break; // 对端关闭了连接
                }
                stream.write_all(&buf[..n]).unwrap();
            }
        });
    }
    Ok(())
}
```

它能工作，但有个隐患：**每个连接都占一个操作系统线程**。一个线程默认要几 MB 的栈内存，操作系统能高效调度的线程数量通常在几千这个量级。想同时扛住一万、十万个连接？线程模型就撑不住了——这正是第 17 章讲的 C10K 问题。

异步的答案是：不用线程，用**任务（task）**。

## 异步版：task-per-connection

先把依赖准备好。

> 📦 **依赖**
> ```toml
> [dependencies]
> tokio = { version = "1", features = ["full"] }
> ```
> `full` 会把 Tokio 的全部功能都打开（网络、时间、同步原语、多线程运行时……）。学习阶段图省事就用它，真上线时可以按需裁剪 features 减小体积。

服务器代码：

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("异步 echo 服务器已启动：127.0.0.1:8080");

    loop {
        // 等一个新连接进来。没连接时，这里会让出去，不占 CPU
        let (mut socket, addr) = listener.accept().await?;
        println!("新连接：{addr}");

        // 每来一个连接，spawn 一个「任务」去伺候它
        tokio::spawn(async move {
            let mut buf = [0u8; 1024];
            loop {
                // 读一段数据
                let n = match socket.read(&mut buf).await {
                    Ok(0) => break,            // 读到 0 字节 = 对端关闭
                    Ok(n) => n,
                    Err(e) => {
                        eprintln!("读取出错：{e}");
                        break;
                    }
                };
                // 原样写回去
                if let Err(e) = socket.write_all(&buf[..n]).await {
                    eprintln!("写入出错：{e}");
                    break;
                }
            }
            println!("连接结束");
        });
    }
}
```

把它和上面的同步版并排看一下，你会有种「似曾相识」的感觉。结构几乎一模一样，区别只在几个关键点：

| 同步（第 8 章） | 异步（本章） |
| --- | --- |
| `TcpListener::bind(..)` | `TcpListener::bind(..).await` |
| `listener.incoming()` 循环 | `loop { listener.accept().await }` |
| `thread::spawn(闭包)` | `tokio::spawn(async 块)` |
| `stream.read(..)` | `socket.read(..).await` |
| `stream.write_all(..)` | `socket.write_all(..).await` |
| 用的是 `std::net` / `std::io` | 用的是 `tokio::net` / `tokio::io` |

**核心思想的转变**：以前是「一个连接一个线程」（thread-per-connection），现在是「一个连接一个任务」（task-per-connection）。

那任务比线程好在哪？一个 Tokio 任务本质上就是一个 `Future`，它的「体积」只是保存自己那点状态所需的内存——常常只有几百字节到几 KB，而不是线程那样一上来就几 MB 的栈。而且任务的调度发生在用户态，切换成本远低于操作系统的线程切换。一台普通机器上，同时跑几十万个任务是稀松平常的事。这就是异步能解决 C10K 的根本原因。

> 💡 **提示**
> `tokio::spawn` 返回一个 `JoinHandle`，你可以 `.await` 它拿到任务的返回值（就像第 19 章的 `join`）。这里我们「发射后不管」（fire-and-forget），不需要返回值，所以直接忽略了这个句柄。

### 那几个 `use` 别漏了

新手最常见的第一个卡点，就是编译器报错「方法 `read` / `write_all` 不存在」。原因是：`read`、`write_all` 这些方法不是直接长在 `TcpStream` 上的，而是由**扩展 trait**提供的。你必须把对应的 trait `use` 进来，方法才「可见」：

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
```

- `AsyncReadExt` 提供了 `read`、`read_exact`、`read_to_end` 等读方法；
- `AsyncWriteExt` 提供了 `write`、`write_all`、`flush`、`shutdown` 等写方法。

它们和第三部分你用过的同步版 `std::io::Read` / `std::io::Write` 是对应关系：把名字前面加个 `Async`、方法调用后面加个 `.await`，心智模型几乎照搬。

> ⚠️ **坑**
> 别把 `std::io` 的 trait 和 `tokio::io` 的搞混。如果你 `use std::io::Write;` 又对 Tokio 的 `TcpStream` 调 `write_all`，是编译不过的。异步的世界里，认准 `tokio::io::` 前缀。

## 最重要的一条铁律：别在 async 里做「阻塞」的事

这是从同步转异步时最容易踩、后果又最严重的坑，值得单独拉出来用最重的笔墨强调。

**在 async 代码里，绝对不要调用会阻塞线程的 API。**

回忆一下第 19 章讲的运行时模型：Tokio 默认用少数几个工作线程（通常等于 CPU 核数）来驱动成千上万个任务。任务之间靠「主动让出」来协作——每碰到一个 `.await`，如果还没就绪，任务就把线程让给别的任务用。这套机制的前提是：**每个任务都很快地让出，谁都不许长时间霸占线程。**

一旦你在任务里调用了阻塞 API，比如：

```rust
// ⚠️ 千万别这么写！
tokio::spawn(async {
    std::thread::sleep(std::time::Duration::from_secs(5)); // 阻塞！
    // 或者：一个同步的、慢的文件/数据库读取
    // 或者：一段纯 CPU 的重计算，几秒钟不 await
});
```

那么在这 5 秒里，这个任务**牢牢占着一个工作线程不撒手**，而且因为它没有 `.await`，调度器根本没机会把线程收回去分给别人。如果你只有 4 个工作线程，来 4 个这样的任务，整个运行时就彻底卡死了——所有其他连接全部无响应。这不是「变慢一点」，而是「集体假死」。

记住这几条对照：

| 阻塞的（❌ 别在 async 里用） | 异步的（✅ 用这个） |
| --- | --- |
| `std::thread::sleep(..)` | `tokio::time::sleep(..).await` |
| `std::net::TcpStream` 的读写 | `tokio::net::TcpStream` 的读写 |
| `std::fs::read(..)` | `tokio::fs::read(..).await` |
| 标准库的 `Mutex` 长时间持锁 | `tokio::sync::Mutex`（下一章会细讲）|

那如果我**必须**做一件阻塞的事呢？比如调用一个只有同步接口的老库，或者跑一段耗时的 CPU 密集计算（图像处理、加密、压缩……）？

答案是 `tokio::task::spawn_blocking`。它会把这段活儿丢到 Tokio 专门为「阻塞任务」准备的一个独立线程池里去跑，不占用那几个宝贵的工作线程：

```rust
let result = tokio::task::spawn_blocking(|| {
    // 这里可以放心地做阻塞/重计算的事
    expensive_sync_work()
}).await.unwrap();
```

> ⚠️ **坑**
> `spawn_blocking` 是「逃生通道」，不是「万能糖」。它背后的线程池数量有限（默认上限 512），如果你把大量普通 IO 都塞进去，一样会耗尽。它只适合真·阻塞、真·CPU 密集的场景。绝大多数网络 IO，请老老实实用 Tokio 自带的异步版本。

`spawn_blocking` 的细节我们放到后面章节遇到具体场景再展开，这里你先记住这条铁律：**async 函数体里的每一步，要么很快返回，要么是个 `.await`。**

## 配一个异步客户端

光有服务器，测试起来不方便。我们写一个配套的异步客户端：它连上服务器，把从标准输入读到的每一行发过去，再把服务器回显的内容打印出来。

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt, BufReader, AsyncBufReadExt};
use tokio::net::TcpStream;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // 连接服务器
    let mut stream = TcpStream::connect("127.0.0.1:8080").await?;
    println!("已连接到服务器，输入内容后回车发送（Ctrl-C 退出）：");

    // 用 BufReader 包住标准输入，方便按行读
    let stdin = BufReader::new(tokio::io::stdin());
    let mut lines = stdin.lines();

    let mut buf = [0u8; 1024];

    // 一行一行地读用户输入
    while let Some(line) = lines.next_line().await? {
        // 发过去（补一个换行，方便观察）
        stream.write_all(line.as_bytes()).await?;
        stream.write_all(b"\n").await?;

        // 读服务器的回显
        let n = stream.read(&mut buf).await?;
        if n == 0 {
            println!("服务器关闭了连接");
            break;
        }
        print!("服务器回显：{}", String::from_utf8_lossy(&buf[..n]));
    }

    Ok(())
}
```

这里顺便见了两个新面孔：

- `tokio::io::stdin()`：标准输入的异步版本。
- `AsyncBufReadExt` 提供的 `.lines()` / `.next_line().await`：按行异步读取，省得自己找换行符。

> 💡 **提示**
> 这个简单客户端是「发一行、等一行回显」的严格轮流模式，够我们测试用。真正的双工客户端（一边不停收、一边不停发，互不等待）需要把收和发拆成两个任务，或者用下一章的 `Framed` + `select!`，我们后面会讲到。

## 跑起来，用多个 nc 同时压一压

先启动服务器：

```bash
cargo run --bin server
```

然后开好几个终端窗口，每个都用 `nc`（netcat）连上去：

```bash
nc 127.0.0.1 8080
```

在任意一个窗口里敲字回车，都会立刻收到一模一样的回显；而且**多个窗口互不影响**——你可以让 A 窗口发一大段、B 窗口同时发另一段，两边都顺畅。服务器那边的日志会打印出每个连接的到来和结束。

> 🔬 **动手试试**
> 1. 把服务器 `accept` 后打印的 `addr` 观察一下：多个 `nc` 连上来，端口号各不相同，这就是操作系统用「四元组」区分不同连接的体现（第 3 章讲过）。
> 2. 做个对比实验：在处理连接的任务里，故意加一行 `std::thread::sleep(std::time::Duration::from_secs(10));`（阻塞版！），然后用两个 `nc` 同时连。你会发现第二个连接在第一个「睡醒」之前完全没反应——亲手复现一次「阻塞卡死运行时」的惨案，印象会非常深刻。做完记得把它换成 `tokio::time::sleep(..).await`，再试一次，两个连接就互不干扰了。
> 3. 写个脚本用几百个并发连接压一压这个异步服务器，再拿第 8 章的线程版对比一下内存占用，感受「任务」和「线程」的成本差距。

## 小结

这一章我们把 Echo 服务器从同步线程版翻新成了异步任务版，关键收获：

- **结构几乎照搬**：`bind/accept/read/write` 一一对应，只是换成 `tokio::net` / `tokio::io`，并在每个 IO 操作后加 `.await`。
- **task-per-connection 取代 thread-per-connection**：每个连接 `tokio::spawn` 一个任务，成本比线程低几个数量级，这正是异步扛住海量并发的底气。
- **读写方法来自扩展 trait**：记得 `use tokio::io::{AsyncReadExt, AsyncWriteExt};`，别和 `std::io` 的搞混。
- **一条铁律**：绝不在 async 里调用阻塞 API，否则会拖垮整个运行时；真要做阻塞/重计算，交给 `spawn_blocking`。

不过你可能已经注意到了：我们这个 echo 服务器其实「偷懒」了——它只是把收到的字节原样吐回去，根本没管「一条消息到底从哪到哪」。一旦要处理真正的协议（比如第 13 章那种长度前缀协议），手动 `read` 出来的字节可能半条、可能一条半，又得回到第 11、12 章那套「粘包拆包」的苦差事。有没有办法把「字节流」自动变成「一条条消息」，让异步 IO 直接吐给我们结构化的数据？

有的。下一章，我们请出 `tokio-util` 的 **codec** 与 **`Framed`**，把第三部分辛苦攒下的协议知识，优雅地接到异步 IO 上——[第 21 章 codec 与 Framed：把协议接到异步 IO](ch21-codec-framed.md)。
