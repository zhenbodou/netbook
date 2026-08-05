# 第 25 章 健壮的错误处理

> **本章解决什么问题**：还记得前面章节里那句「先 `unwrap()`，以后再说」吗？现在就是「以后」。我们一路为了聚焦主线，把 `.unwrap()`、`.await?` 之外的错误处理都赊了账。可网络程序有个残酷的真相：**错误不是意外，而是常态**。连接会毫无征兆地断、客户端会发来乱七八糟的非法数据、对端进程会突然崩掉、超时会不断发生。一个 `unwrap` 在本地测试跑得好好的，上线第一天就能被一个格式错误的报文 panic 掉。
>
> **读完你能干什么**：你会掌握网络服务错误处理的**头号铁律**——单个连接出错绝不能拖垮整个服务器；你会用 `Result` + `?` 在 async 里优雅地传播错误；用 `thiserror` 为协议层定义清晰的错误枚举，用 `anyhow` 在应用层聚合错误并附上上下文；你会分清「可恢复错误 vs 致命错误」；你还会认识 `read` 返回 `Ok(0)`、`ErrorKind::ConnectionReset` 这些天天见面的 IO 错误，知道哪些该忽略、哪些该记录。最后你会得到一个「连接处理函数返回 `Result`、外层 `spawn` 统一记录错误」的黄金模式。

---

## 25.1 头号铁律：一个连接的死，不是整个服务器的死

先把最重要的一句话刻在脑子里：

> **单个连接出错，只应该关掉这一条连接；绝不能让整个服务器崩溃或退出。**

这听起来是废话，但违反它太容易了。回想第 23 章那个「玩具」写法：

```rust
tokio::spawn(async move {
    let n = socket.read(&mut buf).await.unwrap(); // ❌ 灾难
    // ...
});
```

这个 `unwrap` 是颗定时炸弹。当这个客户端的连接被重置（对方拔网线、进程崩溃），`read` 返回 `Err`，`unwrap` 直接 **panic**。

那 panic 了会怎样？好消息是：**`tokio::spawn` 出来的任务 panic，默认只会杀死那一个任务**，运行时会捕获它，服务器的其他连接和主循环还能继续跑。所以单看「服务器没整个崩」，好像 `unwrap` 也没那么致命?

坏消息是，这种「侥幸」极其危险：

1. **panic 是最粗暴的收尾**。它会跳过所有正常的清理逻辑，第 23 章苦心经营的「优雅收尾」「发告别消息」全都不会执行。
2. **panic 可能发生在持有锁的时候**。如果这个任务 panic 时正握着一个 `Mutex`，锁会「中毒（poisoned）」，其他任务再去拿这把锁全得跟着遭殃——一个连接的 panic 就这么**传染**给了别人。
3. **它把「正常事件」当成了「程序 bug」**。连接断开是再正常不过的事，用 panic（本意是「程序遇到了不该发生的 bug」）来处理正常事件，是概念上的错位，日志里全是吓人的 panic backtrace，真正的 bug 反而被淹没。

所以铁律的正确姿势是：**用 `Result` 把错误一路传播出来，在连接任务的最外层集中「记录 + 关闭这条连接」，而不是就地 panic。** 下面就来搭这套东西。

---

## 25.2 `?` 运算符：async 里的错误传播

`?` 你已经用了很多次，这里把它在 async 中的语义讲透。一个返回 `Result` 的 async 函数里，`expr?` 的含义是：

- 如果 `expr` 是 `Ok(v)`，就取出 `v`，继续往下走；
- 如果是 `Err(e)`，就**立即从当前 async 函数返回 `Err(e.into())`**。

注意那个 **`.into()`**——`?` 会自动把错误类型转换成函数签名声明的返回错误类型，前提是存在 `From` 实现。这正是 `thiserror` 和 `anyhow` 能无缝配合 `?` 的关键，后面会看到。

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;

// 返回 Result，用 ? 让错误自然向上冒泡
async fn handle(mut socket: TcpStream) -> anyhow::Result<()> {
    let mut buf = [0u8; 1024];
    loop {
        let n = socket.read(&mut buf).await?;   // 读出错？直接返回 Err
        if n == 0 {
            return Ok(());                       // 对端正常关闭，正常收尾
        }
        socket.write_all(&buf[..n]).await?;      // 写出错？直接返回 Err
    }
}
```

这个函数干净得像没有错误处理，但其实每个 `?` 都在默默地「出错就退出、把错误带走」。**错误处理的第一步，就是让你的连接处理函数返回 `Result`，内部用 `?` 传播，而不是就地 `unwrap`。**

---

## 25.3 读操作的常客：`Ok(0)` 与那些 IO 错误

网络 IO 有几个「天天见」的返回值，你必须一眼认出它们、并知道各自该怎么办。

### `Ok(0)`：对端正常关闭，这不是错误

```rust
let n = socket.read(&mut buf).await?;
if n == 0 {
    // 对端已经关闭了连接（发了 FIN）。这是正常的「再见」，不是错误！
    return Ok(());
}
```

**`read` 返回 `Ok(0)` 意味着「对端已经优雅地关闭了写方向，不会再有数据了」**——这是 TCP 正常的四次挥手。初学者最容易犯的错是：把 `Ok(0)` 当成「读到了 0 字节，再读一次试试」，结果写出一个 `read` 拿到 0 就空转的**死循环**，CPU 直接飙到 100%。

> ⚠️ **坑**：**`Ok(0)` = 对端已关闭 = 该 return 了**，绝不能忽略它继续 `loop`。这是异步网络编程最经典的翻车点，没有之一。记牢：读到 0，就散场。

### 常见的 `io::ErrorKind`

当 `read`/`write` 真的返回 `Err(io::Error)` 时，可以通过 `.kind()` 判断具体是哪种。几个高频选手：

| `ErrorKind` | 什么意思 | 一般怎么处理 |
|---|---|---|
| `ConnectionReset` | 对端粗暴地重置了连接（RST，比如进程崩了、强杀） | 当作连接结束，记一条 debug 日志即可，**不必当严重错误** |
| `BrokenPipe` | 你在写，但对端已经关了读端 | 同上，连接没了，收尾即可 |
| `ConnectionAborted` | 连接被中止 | 收尾 |
| `TimedOut` | 底层超时 | 视情况重试或断开 |
| `WouldBlock` | 非阻塞下暂时没数据（Tokio 里一般被运行时吞掉，你很少直接见到） | 通常不用管 |
| `UnexpectedEof` | 读到一半连接断了、数据不完整 | 多半是异常断开，记录后收尾 |

```rust
use std::io::ErrorKind;
use tokio::io::AsyncReadExt;
use tokio::net::TcpStream;

async fn read_once(socket: &mut TcpStream, buf: &mut [u8]) -> anyhow::Result<usize> {
    match socket.read(buf).await {
        Ok(0) => Ok(0), // 对端关闭，交给上层判断
        Ok(n) => Ok(n),
        Err(e) => match e.kind() {
            // 这几种都是「对端没了」的正常谢幕，降级成普通日志、当作连接结束
            ErrorKind::ConnectionReset
            | ErrorKind::BrokenPipe
            | ErrorKind::ConnectionAborted => {
                tracing::debug!("对端断开：{}", e.kind());
                Ok(0) // 复用「0 = 结束」的约定，让上层统一收尾
            }
            // 其他错误如实上报
            _ => Err(e.into()),
        },
    }
}
```

> 💡 **提示**：`ConnectionReset`、`BrokenPipe` 这类「对方没了」的错误，在公网服务里**每分钟都在发生**（用户关页面、切网络、手机进电梯）。把它们当成 ERROR 级别刷屏是新手常见毛病——它们是**预期内的正常现象**，用 `debug`/`info` 记录甚至干脆吞掉即可，别拿它们污染错误日志。

---

## 25.4 可恢复错误 vs 致命错误

不是所有错误都一样重。健壮的服务要学会**分级**：

- **可恢复错误（recoverable）**：影响范围仅限一条连接。比如「这个客户端发来的报文格式非法」「这条连接超时了」「对端重置了连接」。处理方式：**记录日志 → 关掉这一条连接 → 服务器继续为其他人服务**。绝大多数网络错误都属于这一类。
- **致命错误（fatal）**：影响整个服务器进程，无法靠「关一条连接」解决。比如「`bind` 端口失败（端口被占用）」「配置文件加载失败」「数据库连接池初始化失败」。处理方式：**在启动阶段就报错退出**，早死早超生，别带病上线。

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 致命错误：端口都绑不上，整个服务没法干活，直接 ? 让 main 退出
    let listener = tokio::net::TcpListener::bind("127.0.0.1:8080").await?;

    loop {
        // accept 本身出错要小心区分（见下方提示）
        let (socket, addr) = listener.accept().await?;

        tokio::spawn(async move {
            // 可恢复错误：单个连接处理出错，只记录、只关这条连接
            if let Err(e) = handle(socket).await {
                tracing::warn!("连接 {addr} 出错：{e:#}");
            }
            // 任务自然结束 = 这条连接关闭，不影响别人
        });
    }
}
# async fn handle(_s: tokio::net::TcpStream) -> anyhow::Result<()> { Ok(()) }
```

看这个结构：**致命错误用 `?` 冒泡到 `main`、让进程退出；可恢复错误用 `if let Err(e) = ...` 就地捕获、记录、丢弃**。两条错误路径泾渭分明。

> ⚠️ **坑**：`listener.accept()` 出错时要不要让 `main` 退出，其实要再斟酌。像 `EMFILE`（文件描述符耗尽）这种错误，`accept` 会失败，但这是**暂时**的——过一会儿有连接释放了就好了。生产级代码通常**不会**让 accept 的错误直接 `?` 掉整个服务器，而是记录日志、`sleep` 一小会儿再继续 `accept`，避免因为一次瞬时错误就整个服务下线，也避免出错后疯狂空转刷屏。入门先理解 `?` 的写法，进阶时记得给 accept 循环加这层「容错」。

---

## 25.5 用 thiserror 定义协议层错误

现在讲「怎么定义自己的错误类型」。在**库/协议这一层**，你希望错误是**结构化**的——调用方能 `match` 出「到底是哪种错」并区别对待。这时用 **`thiserror`**。

`thiserror` 是一个「派生宏」，帮你把一个普通 enum 变成合格的 `std::error::Error`，自动生成 `Display`（错误信息文本）和错误来源链，还能自动生成 `From` 实现（配合 `?` 用）。

> 📦 **依赖**：
> ```toml
> thiserror = "1"
> ```

假设我们有个简单的行文本协议，每条消息形如 `CMD arg`，来定义它的协议错误：

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ProtocolError {
    // #[error("...")] 定义这个变体的 Display 文本，{0} 引用字段
    #[error("空消息")]
    Empty,

    #[error("未知命令：{0}")]
    UnknownCommand(String),

    #[error("命令 {cmd} 缺少参数")]
    MissingArg { cmd: String },

    #[error("消息过长：{0} 字节（上限 1024）")]
    TooLong(usize),

    // #[from] 自动生成 From<std::io::Error>，于是底层 IO 错误能用 ? 直接转进来
    #[error("底层 IO 错误")]
    Io(#[from] std::io::Error),
}
```

有了它，协议解析代码就能既精确又好读：

```rust
# use thiserror::Error;
# #[derive(Debug, Error)]
# pub enum ProtocolError {
#     #[error("空消息")] Empty,
#     #[error("未知命令：{0}")] UnknownCommand(String),
#     #[error("命令 {cmd} 缺少参数")] MissingArg { cmd: String },
#     #[error("消息过长：{0} 字节（上限 1024）")] TooLong(usize),
#     #[error("底层 IO 错误")] Io(#[from] std::io::Error),
# }
pub enum Command {
    Ping,
    Echo(String),
}

pub fn parse(line: &str) -> Result<Command, ProtocolError> {
    if line.len() > 1024 {
        return Err(ProtocolError::TooLong(line.len()));
    }
    let mut parts = line.trim().splitn(2, ' ');
    let cmd = parts.next().filter(|s| !s.is_empty()).ok_or(ProtocolError::Empty)?;
    match cmd {
        "PING" => Ok(Command::Ping),
        "ECHO" => {
            let arg = parts
                .next()
                .ok_or(ProtocolError::MissingArg { cmd: "ECHO".into() })?;
            Ok(Command::Echo(arg.to_string()))
        }
        other => Err(ProtocolError::UnknownCommand(other.to_string())),
    }
}
```

调用方现在可以**按错误种类区别对待**：

```rust
# use thiserror::Error;
# #[derive(Debug, Error)]
# pub enum ProtocolError {
#     #[error("空消息")] Empty,
#     #[error("未知命令：{0}")] UnknownCommand(String),
#     #[error("命令 {cmd} 缺少参数")] MissingArg { cmd: String },
#     #[error("消息过长：{0} 字节（上限 1024）")] TooLong(usize),
#     #[error("底层 IO 错误")] Io(#[from] std::io::Error),
# }
# enum Command { Ping, Echo(String) }
# fn parse(_l: &str) -> Result<Command, ProtocolError> { Ok(Command::Ping) }
fn dispatch(line: &str) {
    match parse(line) {
        Ok(_cmd) => { /* 正常处理 */ }
        // 非法命令：这是「客户端的错」，回个错误提示，连接还能继续用
        Err(ProtocolError::UnknownCommand(c)) => {
            tracing::info!("客户端发来未知命令 {c}，回一条错误提示");
        }
        // 消息过长：可能是攻击或 bug，警告并断开
        Err(ProtocolError::TooLong(n)) => {
            tracing::warn!("消息 {n} 字节超限，断开连接");
        }
        Err(e) => tracing::warn!("协议错误：{e}"),
    }
}
```

> 💡 **提示**：`thiserror` 的精髓是「**让错误可被 `match`**」。什么时候值得为它建 enum？当**调用方需要根据不同错误做不同的事**时（比如「非法命令」回提示但不断连、「消息过长」直接断连）。如果所有错误你都只是「记个日志然后断开」，那不必大费周章，用下一节的 `anyhow` 更省事。

---

## 25.6 用 anyhow 在应用层聚合错误与上下文

到了**应用层**（比如连接处理主流程、`main` 函数），情况反过来了：你往往**不关心**错误具体是哪一种，只想「出错就打日志、关连接」，但你**非常关心「错误发生时我在干什么」这个上下文**。这时用 **`anyhow`**。

`anyhow::Error` 是一个「万能错误类型」，任何实现了 `std::error::Error` 的错误都能用 `?` 自动塞进去（包括你上面用 `thiserror` 定义的 `ProtocolError`、还有 `std::io::Error`）。它最好用的是 **`.context()`**：给错误**附加一层「当时在做什么」的说明**，还能把这些说明串成一条清晰的「错误链」。

> 📦 **依赖**：
> ```toml
> anyhow = "1"
> ```

```rust
use anyhow::{Context, Result};
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;

async fn handle_client(mut socket: TcpStream, addr: std::net::SocketAddr) -> Result<()> {
    let mut buf = vec![0u8; 1024];

    let n = socket
        .read(&mut buf)
        .await
        .with_context(|| format!("从 {addr} 读取首个请求失败"))?; // 附加上下文

    if n == 0 {
        return Ok(()); // 对端直接关闭，正常
    }

    let text = std::str::from_utf8(&buf[..n])
        .context("请求不是合法的 UTF-8")?; // io 之外的错误也能加 context

    socket
        .write_all(text.as_bytes())
        .await
        .with_context(|| format!("向 {addr} 回写响应失败"))?;

    Ok(())
}
```

`.context("...")` vs `.with_context(|| ...)` 的区别：后者用闭包，只在**真的出错时**才去构造那个字符串（比如需要 `format!` 拼 `addr`），省掉正常路径下的无谓开销。**要拼接变量就用 `with_context`，纯静态字符串用 `context`。**

它的威力在打印时体现。当上面的读取失败，用 `{:#}` 或 `{:?}` 打印 `anyhow::Error`，你会看到一条**完整的因果链**：

```text
从 127.0.0.1:54321 读取首个请求失败

Caused by:
    Connection reset by peer (os error 104)
```

上面是「我当时在做什么」（你写的 context），下面 `Caused by` 是「底层到底出了什么」（原始 io 错误）。**排查线上问题时，这条链子价值千金**——它直接告诉你「谁、在干什么、因为什么、挂了」。

> 💡 **提示**：分工记忆法——**库/协议层用 `thiserror`**（要让调用方能 `match` 出错误种类），**应用/二进制层用 `anyhow`**（不关心种类，只要上下文和「一路 `?` 上去」的顺手）。两者天生一对：`thiserror` 定义的 `ProtocolError` 因为实现了 `Error` trait，能被 `?` 无缝转进 `anyhow::Result`，你在应用层还能再给它 `.context()` 加说明。

---

## 25.7 黄金模式：连接函数返回 Result，外层 spawn 统一记录

把本章所有东西拧成一个可运行的完整示例。这就是**生产级服务器错误处理的标准骨架**，请把它当模板：

```rust
use anyhow::{Context, Result};
use std::net::SocketAddr;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() -> Result<()> {
    // 初始化日志（生产里通常用 tracing-subscriber，这里从简）
    tracing_subscriber::fmt::init();

    // —— 致命错误：绑不上端口就没法干活，直接 ? 让进程退出 ——
    let listener = TcpListener::bind("127.0.0.1:8080")
        .await
        .context("绑定 127.0.0.1:8080 失败")?;
    tracing::info!("监听 127.0.0.1:8080");

    loop {
        let (socket, addr) = match listener.accept().await {
            Ok(pair) => pair,
            Err(e) => {
                // accept 的瞬时错误不该拖垮服务器：记录、稍等、继续
                tracing::warn!("accept 失败：{e}，稍后重试");
                tokio::time::sleep(std::time::Duration::from_millis(100)).await;
                continue;
            }
        };

        // 每个连接一个任务。注意 handle_connection 返回 Result，
        // 我们在这里【统一】捕获它的错误——这就是「铁律」的落地点。
        tokio::spawn(async move {
            match handle_connection(socket, addr).await {
                Ok(()) => tracing::debug!("连接 {addr} 正常结束"),
                // 可恢复错误：只影响这一条连接，记录后任务自然结束 = 关闭连接
                Err(e) => tracing::warn!("连接 {addr} 异常结束：{e:#}"),
            }
        });
    }
}

/// 单个连接的处理逻辑：内部一律用 ? 传播错误，绝不 unwrap。
async fn handle_connection(mut socket: TcpStream, addr: SocketAddr) -> Result<()> {
    let mut buf = vec![0u8; 1024];
    loop {
        let n = socket
            .read(&mut buf)
            .await
            .with_context(|| format!("读取 {addr} 数据失败"))?;

        // 铁律中的铁律：Ok(0) = 对端关闭 = 散场，绝不空转
        if n == 0 {
            return Ok(());
        }

        socket
            .write_all(&buf[..n])
            .await
            .with_context(|| format!("向 {addr} 回写失败"))?;
    }
}
```

> 📦 **依赖**：
> ```toml
> tokio = { version = "1", features = ["full"] }
> anyhow = "1"
> thiserror = "1"
> tracing = "0.1"
> tracing-subscriber = "0.3"
> ```

这个骨架的每一处设计都对应本章的一个原则：

1. **`handle_connection` 返回 `Result`**，内部只管用 `?` 传播，代码干净、无 `unwrap`。
2. **错误在 `spawn` 的最外层一处捕获、记录**——这是「单连接出错不拖垮服务器」铁律的**唯一落地点**，一目了然。
3. **`Ok(0)` 立刻 `return`**，杜绝空转死循环。
4. **`accept` 的瞬时错误被容错**（记录 + `sleep` + `continue`），而不是 `?` 掉整个服务器。
5. **`bind` 这种致命错误用 `?` 冒泡到 `main`**，早死早超生。
6. **`.with_context()` 给每个 IO 操作附上「我在为谁做什么」**，日志里能直接看到因果链。

> 🔬 **动手试试**：把这个骨架跑起来（`cargo run`），用 `nc 127.0.0.1 8080` 连上、打字，确认 echo 正常。然后做几个「制造错误」的实验：(1) 连上后直接 `Ctrl-C` 掉 `nc`，观察服务器打印的是平静的 `debug` 结束还是 `warn`——体会 `ConnectionReset` 长什么样；(2) 故意再开一个进程去 `bind` 同一个 8080 端口，看 `main` 是怎么带着「绑定失败」的 context 干净退出的。对比一下：把 `handle_connection` 里的 `?` 换成 `.unwrap()`，重复实验 (1)，你会在日志里看到吓人的 panic backtrace——这就是「用 panic 处理正常事件」的糟糕体验。

---

## 小结

- **头号铁律**：**单个连接出错，只关这一条连接，绝不拖垮整个服务器。** 落地方式是「连接处理函数返回 `Result` + 外层 `spawn` 统一捕获记录」，而不是就地 `unwrap`/`panic`（panic 会跳过优雅收尾、可能毒化锁、还把正常事件当 bug 报）。
- **`?` 在 async 里** = 「出错就带着错误返回，并自动 `.into()` 转换类型」，是错误传播的主力。让你的连接函数返回 `Result`，内部一路 `?`。
- **`Ok(0)` = 对端正常关闭 = 该 `return` 了**（⚠️ 最经典的翻车点，忽略它会写出 CPU 100% 的空转死循环）。`ConnectionReset`/`BrokenPipe` 等是公网上每分钟都发生的**正常谢幕**，用 `debug` 记录甚至吞掉，别当 ERROR 刷屏。
- **区分可恢复 vs 致命**：可恢复错误（非法数据、超时、连接重置）只影响一条连接，就地记录 + 关连接；致命错误（`bind` 失败、配置错误）在启动阶段 `?` 冒泡到 `main` 退出。注意 `accept` 的瞬时错误宜「记录 + sleep + continue」容错，别直接 `?` 掉服务器。
- **`thiserror`（库/协议层）**：定义结构化错误 enum，`#[error("...")]` 给 Display、`#[from]` 自动生成 `From` 配合 `?`——目的是**让调用方能 `match` 出错误种类、区别对待**。
- **`anyhow`（应用层）**：万能错误类型 + `.context()`/`.with_context()` 附加上下文，打印时给出「我在做什么 → 因为什么挂了」的**因果链**，排查线上问题的利器。两者天生一对：`thiserror` 的错误能被 `?` 无缝转入 `anyhow::Result`。

到这里，第五部分「高性能生产级服务」就凑齐了三块拼图：**优雅关闭**（第 23 章）让服务器体面地起停、**超时/心跳/背压**（第 24 章）让它扛得住各种赖皮和过载的连接、**健壮的错误处理**（本章）让它在错误常态下依然稳如老狗。你手里的，已经不再是「能跑的玩具」，而是一套**敢于上线**的服务骨架了。
