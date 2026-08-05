# 第 29 章 综合实战：从零实现一个迷你聊天服务器

恭喜你走到了这里。前面二十八章，我们像攒零件一样把网络编程的知识一件件收进了工具箱：TCP 三次握手、字节序、粘包拆包、长度前缀分帧、二进制协议设计、`bytes`/`nom`/`bincode`、Tokio 异步运行时、自定义 Codec 与 `Framed`、`broadcast`/`mpsc`/`select!`、优雅关闭、超时心跳、错误隔离、TLS、tracing 日志……

**本章的目标，就是把这些零件真正拼成一台能跑的机器。** 我们要从零手写一个**多人聊天室服务器**——一个能同时服务多个用户、任何人发消息都会广播给所有在线用户的 TCP 服务，外加一个命令行客户端。写完这个项目，你就完成了从「学过」到「会用」的关键一跃。

> 💡 **提示**
> 这一章会比较长，因为它是一个**完整项目**。建议你打开编辑器，跟着一步一步把代码敲进去、跑起来。光看不练，效果会大打折扣。全部代码都是可编译、可运行、前后一致的，你可以直接照抄。

## 本章目标

- 明确一个多人聊天室的**需求**，并把它翻译成一套**协议**。
- 用 `serde` + `bincode` 定义客户端与服务器之间的消息类型，配合长度前缀，写一个自定义 `Codec`（承接[第 21 章](../part4/ch21-codec-framed.md)）。
- 用 `tokio::sync::broadcast` 实现「一人发言，全员可见」的广播架构（承接[第 22 章](../part4/ch22-async-concurrency-patterns.md)）。
- 每个连接一个 task，用 `select!` 同时处理「读取本连接的输入」和「转发广播给本连接」（承接[第 22](../part4/ch22-async-concurrency-patterns.md)、[24 章](ch24-timeout-heartbeat-backpressure.md)）。
- 融入 tracing 日志（[第 27 章](ch27-observability.md)）、Ctrl-C 优雅关闭（[第 23 章](ch23-connection-management-shutdown.md)）、连接级错误隔离（[第 25 章](ch25-error-handling.md)）。
- 写一个能真正用来聊天的命令行客户端。

## 第 0 步：先想清楚「要做成什么样」

在敲任何代码之前，先把需求说人话讲清楚。我们要做的聊天室是这样工作的：

1. 用户用客户端连上服务器，第一件事是**报上昵称**加入聊天室。
2. 加入成功后，服务器回一条**欢迎消息**，并**通知所有其他人**「某某上线了」。
3. 任何人发一句话，服务器把它**广播给所有在线用户**（包括发送者自己，这样客户端不用自己回显）。
4. 支持几个简单命令：`/nick 新昵称`（改名）、`/quit`（退出）。
5. 用户断开（主动 `/quit` 或直接关窗口），服务器**通知所有人**「某某下线了」。
6. 服务器在控制台打印上线/下线等日志，方便运维观察。

这就是一个最小但五脏俱全的聊天室。想象一下 IRC 或者某个游戏的世界频道，本质就是这套逻辑。

## 第 1 步：搭好项目骨架与依赖

先建项目：

```bash
cargo new mini-chat
cd mini-chat
```

我们打算把**服务器**和**客户端**放在同一个 crate 里，做成两个可执行文件（binary）。这样消息类型、Codec 这些公共代码可以放在库里被两边共享，避免重复。项目结构如下：

```text
mini-chat/
├── Cargo.toml
└── src/
    ├── lib.rs          # 公共代码：消息类型 + Codec
    ├── bin/
    │   ├── server.rs   # 服务器
    │   └── client.rs   # 客户端
```

`Cargo.toml`：

```toml
[package]
name = "mini-chat"
version = "0.1.0"
edition = "2021"

[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-util = { version = "0.7", features = ["codec"] }
bytes = "1"
futures = "0.3"
serde = { version = "1", features = ["derive"] }
bincode = "1.3"
anyhow = "1"
thiserror = "1"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
```

> 📦 **依赖**
> 这些都是全书统一使用的版本，你在前面章节已经反复见过它们了：
> - `tokio-util` 的 `codec` feature 提供 `Encoder`/`Decoder` trait 和 `Framed`（第 21 章）；
> - `futures` 提供 `SinkExt`/`StreamExt`，让我们能对 `Framed` 用 `.send()`/`.next()`；
> - `serde` + `bincode` 负责把消息结构体变成字节、再变回来（第 16 章）；
> - `anyhow`/`thiserror` 负责错误处理（第 25 章）；
> - `tracing` 系列负责日志（第 27 章）。

Cargo 会自动把 `src/bin/` 下的每个 `.rs` 编译成一个同名可执行文件，把 `src/lib.rs` 编译成库 `mini_chat`（包名里的 `-` 会变成 `_`）。

## 第 2 步：定义协议（消息类型）

聊天室的「协议」，本质就是**双方约定好能发哪些消息、每种消息带什么字段**。我们用两个枚举把它表达出来，一个方向一个。

先想清楚谁给谁发什么：

- **客户端 → 服务器**（`ClientMessage`）：我要加入、我要说话、我要退出。
- **服务器 → 客户端**（`ServerMessage`）：欢迎你、有人上线了、有人下线了、这是别人说的话、出错了。

在 `src/lib.rs` 里写下：

```rust
use serde::{Deserialize, Serialize};

/// 客户端 → 服务器 的消息
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ClientMessage {
    /// 加入聊天室，报上昵称
    Join { name: String },
    /// 发一句聊天内容
    Chat { text: String },
    /// 改名
    Nick { name: String },
    /// 主动退出
    Quit,
}

/// 服务器 → 客户端 的消息
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ServerMessage {
    /// 加入成功后的欢迎语，告诉你当前在线人数
    Welcome { name: String, online: usize },
    /// 有人加入了
    UserJoined { name: String },
    /// 有人离开了
    UserLeft { name: String },
    /// 某人说了一句话
    Chat { from: String, text: String },
    /// 出错了（比如昵称为空、还没 Join 就发言等）
    Error { reason: String },
}
```

就这么简单。因为加了 `#[derive(Serialize, Deserialize)]`，这两个枚举就能被 `bincode` 序列化成字节流了。`Clone` 是为了方便广播时复制，`Debug` 是为了打日志。

> 💡 **提示**
> 用 `enum` 表达协议是 Rust 里非常地道的做法：编译器强制你在解析时处理**每一种**消息（`match` 不写全会报错），协议一旦扩展，漏处理的地方立刻暴露。这比用「一个整数 type 字段 + 一堆可选字段」的 C 风格协议安全得多。

## 第 3 步：写自定义 Codec（分帧 + 序列化）

现在有了消息类型，但网络上跑的是**字节流**，不是 Rust 结构体。中间需要两步转换：

```text
ClientMessage ──(bincode 序列化)──> 一段字节 ──(加长度前缀)──> 网络字节流
网络字节流 ──(按长度前缀切出一帧)──> 一段字节 ──(bincode 反序列化)──> ClientMessage
```

这正是第 11~13 章讲的**粘包拆包**问题：TCP 是字节流，没有「消息边界」，我们必须自己加边界。方案就是[第 12 章](../part3/ch12-framing.md)的**长度前缀**——每条消息前面先写 4 个字节表示「后面这条消息有多长」。

在[第 21 章](../part4/ch21-codec-framed.md)我们学过 `tokio_util::codec` 的 `Encoder`/`Decoder`。这里我们把它做成一个**泛型 Codec**，编码和解码任意能被 serde 处理的类型。继续在 `src/lib.rs` 里写：

```rust
use bytes::{Buf, BufMut, BytesMut};
use serde::de::DeserializeOwned;
use std::marker::PhantomData;
use tokio_util::codec::{Decoder, Encoder};

/// 一帧最大允许 8 MB，防止恶意/异常的超大长度前缀把内存撑爆
const MAX_FRAME_LEN: usize = 8 * 1024 * 1024;

/// Codec 出错的类型
#[derive(Debug, thiserror::Error)]
pub enum CodecError {
    #[error("IO 错误: {0}")]
    Io(#[from] std::io::Error),
    #[error("序列化/反序列化错误: {0}")]
    Bincode(#[from] bincode::Error),
    #[error("帧太大: {0} 字节，超过上限 {MAX_FRAME_LEN}")]
    FrameTooLarge(usize),
}

/// 一个「长度前缀 + bincode」的通用 Codec。
///
/// 泛型参数 `T` 是「解码出来的类型」（我们收什么），
/// 编码时我们能编码任意可序列化的类型。
pub struct BincodeCodec<T> {
    _marker: PhantomData<T>,
}

impl<T> BincodeCodec<T> {
    pub fn new() -> Self {
        Self { _marker: PhantomData }
    }
}

impl<T> Default for BincodeCodec<T> {
    fn default() -> Self {
        Self::new()
    }
}

// ---------- 编码：把消息写成「4 字节长度 + bincode 字节」 ----------
impl<T, M> Encoder<M> for BincodeCodec<T>
where
    M: Serialize,
{
    type Error = CodecError;

    fn encode(&mut self, item: M, dst: &mut BytesMut) -> Result<(), Self::Error> {
        let payload = bincode::serialize(&item)?;
        if payload.len() > MAX_FRAME_LEN {
            return Err(CodecError::FrameTooLarge(payload.len()));
        }
        // 预留空间：4 字节长度前缀 + 消息体
        dst.reserve(4 + payload.len());
        dst.put_u32(payload.len() as u32); // 大端写入长度
        dst.extend_from_slice(&payload);
        Ok(())
    }
}

// ---------- 解码：先读 4 字节长度，再读够那么多字节，反序列化 ----------
impl<T> Decoder for BincodeCodec<T>
where
    T: DeserializeOwned,
{
    type Item = T;
    type Error = CodecError;

    fn decode(&mut self, src: &mut BytesMut) -> Result<Option<Self::Item>, Self::Error> {
        // 长度前缀还没收齐，等更多数据
        if src.len() < 4 {
            return Ok(None);
        }

        // 偷看前 4 字节拿到消息体长度，但先别真正消费掉
        let mut len_bytes = [0u8; 4];
        len_bytes.copy_from_slice(&src[..4]);
        let len = u32::from_be_bytes(len_bytes) as usize;

        if len > MAX_FRAME_LEN {
            return Err(CodecError::FrameTooLarge(len));
        }

        // 消息体还没收齐，等更多数据。
        // 顺便提示 BytesMut 预留足够空间，减少多次扩容
        if src.len() < 4 + len {
            src.reserve(4 + len - src.len());
            return Ok(None);
        }

        // 数据够了，正式消费掉长度前缀和消息体
        src.advance(4);
        let payload = src.split_to(len);
        let msg = bincode::deserialize::<T>(&payload)?;
        Ok(Some(msg))
    }
}
```

这段代码有几个关键点值得停下来看：

> ⚠️ **坑：一定要限制最大帧长**
> 长度前缀协议有个经典漏洞：如果对端（或攻击者）发来一个 `0xFFFFFFFF` 的长度前缀，天真的实现就会试图分配 4GB 缓冲区，瞬间 OOM（内存耗尽）崩溃。所以我们用 `MAX_FRAME_LEN` 卡了上限，超过直接报错断开。**任何长度前缀协议都必须做这个检查**——这也会出现在第 30 章的安全清单里。

> ⚠️ **坑：数据没收齐时返回 `Ok(None)`，不要报错**
> `decode` 会被反复调用。数据不够时返回 `Ok(None)` 表示「我还需要更多字节」，`Framed` 会继续从 socket 读，攒够了再调用你。只有真正解析失败才返回 `Err`。这是 `Decoder` 的核心约定，第 21 章讲过。

> 💡 **提示**
> 这里我们手写了长度前缀。其实 `tokio-util` 自带一个 `LengthDelimitedCodec` 能帮你做分帧，再套一层就行。但既然是压轴的综合实战，我们从头写一遍，让你彻底看清每一个字节怎么来的。生产项目里两种都可以。

为了后面用起来顺手，再定义两个类型别名，分别代表服务器视角和客户端视角的 Codec：

```rust
/// 服务器用：解码收进来的 ClientMessage，编码发出去的 ServerMessage
pub type ServerCodec = BincodeCodec<ClientMessage>;
/// 客户端用：解码收进来的 ServerMessage，编码发出去的 ClientMessage
pub type ClientCodec = BincodeCodec<ServerMessage>;
```

注意 `Encoder` 我们写成了泛型 `M: Serialize`，所以同一个 `ServerCodec` 既能解码 `ClientMessage`、又能编码 `ServerMessage`，完美契合服务器的收发方向。

`src/lib.rs` 到这里就完整了。别忘了文件顶部要有 `use serde::Serialize;`（`Encoder` 的约束用到了它）——把之前的 `use serde::{Deserialize, Serialize};` 保留即可。

## 第 4 步：想清楚服务器的架构

这是整个项目最需要动脑子的地方。核心难题是：**N 个连接，每个连接一个 task，怎么让「A 说的话」传到「B、C、D 的 task」里去，再由它们各自写给自己的客户端？**

答案是[第 22 章](../part4/ch22-async-concurrency-patterns.md)的 `tokio::sync::broadcast` 通道。它就是为「一发多收」设计的：

- 服务器持有一个 `broadcast::Sender<ServerMessage>`。
- 每个连接 task 在开始时用 `sender.subscribe()` 拿到一个自己的 `broadcast::Receiver`。
- 谁想广播消息，就往 `sender` 里 `send`；**所有** receiver 都会收到一份拷贝。

于是每个连接 task 要同时干两件事：

1. **从自己的 socket 读**：解出客户端发来的 `ClientMessage`，处理后（比如把 `Chat` 变成一条广播）丢进 `broadcast::Sender`。
2. **从自己的 broadcast receiver 读**：收到任何要发给客户端的 `ServerMessage`，就写回自己的 socket。

这两件事都是「等待型」的异步操作，谁先来就先处理谁——这正是 `select!` 的舞台。

架构图：

```text
                    ┌─────────────────────────────┐
                    │   broadcast::Sender (tx)     │
                    └───┬─────────┬─────────┬──────┘
              subscribe │         │         │ subscribe
                 ┌──────▼──┐  ┌───▼─────┐ ┌─▼───────┐
     socket A ◄──┤ task A  │  │ task B  │ │ task C  ├──► socket C
                 │ select! │  │ select! │ │ select! │
     socket A ──►│  读socket│  │         │ │         │◄── socket C
                 │  收广播  │  │         │ │         │
                 └────┬────┘  └─────────┘ └─────────┘
                      │ send(Chat{...})
                      └──────────► 回到 tx，扇出给所有 task
```

我们还需要一份**共享状态**记录「当前有哪些人在线」，用来实现在线人数、下线通知等。用 `Arc<Mutex<HashSet<String>>>` 就够了（[第 22 章](../part4/ch22-async-concurrency-patterns.md)讲过共享状态）。这里 `Mutex` 用标准库的 `std::sync::Mutex` 即可，因为我们锁住的时间极短、锁内不做 `.await`。

> 💡 **提示**
> 「锁内不 await」是一条重要纪律：如果持有 `std::sync::Mutex` 的锁时 `.await`，任务可能带着锁被挂起，导致别的任务卡死甚至死锁。我们只在锁里做「插入名字/删除名字/数个数」这种瞬间完成的事，绝不 await，所以放心用标准库 Mutex（它比 `tokio::sync::Mutex` 更快）。

## 第 5 步：写服务器主程序

现在来写 `src/bin/server.rs`。我们分几块讲，最后拼成完整文件。

### 5.1 main：监听、广播通道、优雅关闭

```rust
use std::collections::HashSet;
use std::sync::{Arc, Mutex};

use anyhow::Result;
use futures::{SinkExt, StreamExt};
use tokio::net::{TcpListener, TcpStream};
use tokio::sync::broadcast;
use tokio_util::codec::Framed;
use tracing::{error, info, warn};

use mini_chat::{ClientMessage, ServerCodec, ServerMessage};

/// 全局共享：当前在线昵称集合
type Roster = Arc<Mutex<HashSet<String>>>;

#[tokio::main]
async fn main() -> Result<()> {
    // 初始化 tracing 日志（第 27 章）。默认 info 级别，可用 RUST_LOG 覆盖
    tracing_subscriber::fmt()
        .with_env_filter(
            tracing_subscriber::EnvFilter::try_from_default_env()
                .unwrap_or_else(|_| "info".into()),
        )
        .init();

    let addr = std::env::var("CHAT_ADDR").unwrap_or_else(|_| "127.0.0.1:8080".into());
    let listener = TcpListener::bind(&addr).await?;
    info!("聊天服务器已启动，监听 {addr}");

    // 广播通道：容量 256。所有连接共用这一个 sender
    let (tx, _rx) = broadcast::channel::<ServerMessage>(256);
    let roster: Roster = Arc::new(Mutex::new(HashSet::new()));

    loop {
        // 用 select! 同时等「新连接」和「Ctrl-C」，实现优雅关闭（第 23 章）
        tokio::select! {
            accepted = listener.accept() => {
                let (socket, peer) = match accepted {
                    Ok(pair) => pair,
                    Err(e) => {
                        warn!("accept 失败：{e}");
                        continue;
                    }
                };
                info!("新连接来自 {peer}");

                // 每个连接：克隆一份 sender、订阅一个 receiver、克隆共享状态
                let tx = tx.clone();
                let rx = tx.subscribe();
                let roster = roster.clone();

                // 每个连接一个独立 task，错误就地隔离，不影响别人（第 25 章）
                tokio::spawn(async move {
                    if let Err(e) = handle_connection(socket, tx, rx, roster).await {
                        warn!("连接 {peer} 处理结束：{e}");
                    }
                });
            }
            _ = tokio::signal::ctrl_c() => {
                info!("收到 Ctrl-C，服务器准备关闭……");
                break;
            }
        }
    }

    info!("服务器已停止接受新连接，再见。");
    Ok(())
}
```

几点说明：

- `broadcast::channel::<ServerMessage>(256)` 里的 256 是通道容量。若某个慢客户端来不及收，积压超过 256 条，它会收到一个 `Lagged` 错误，跳过最旧的消息——这是 broadcast 的**背压**表现（[第 24 章](ch24-timeout-heartbeat-backpressure.md)），我们下面会处理它，避免一个慢用户拖垮全场。
- 外层 `select!` 让主循环在「接受新连接」和「等 Ctrl-C」之间二选一，收到 Ctrl-C 就跳出循环，停止接客。这是最简单的优雅关闭（[第 23 章](ch23-connection-management-shutdown.md)）。
- 每个连接 `spawn` 独立 task，返回的 `Err` 只是打条日志，**绝不 panic、绝不影响其它连接**——这就是第 25 章强调的错误隔离。

### 5.2 handle_connection：单个连接的完整生命周期

这是全项目的心脏。它分三段：**握手（等 Join）→ 主循环（select! 收发）→ 清理（下线通知）**。

```rust
async fn handle_connection(
    socket: TcpStream,
    tx: broadcast::Sender<ServerMessage>,
    mut rx: broadcast::Receiver<ServerMessage>,
    roster: Roster,
) -> Result<()> {
    // 把裸 socket 套上我们的 Codec，得到一个能收发结构体的 Framed（第 21 章）
    let mut framed = Framed::new(socket, ServerCodec::new());

    // ---------- 第一段：握手，必须先收到 Join ----------
    let name = loop {
        match framed.next().await {
            Some(Ok(ClientMessage::Join { name })) => {
                let name = name.trim().to_string();
                if name.is_empty() {
                    framed
                        .send(ServerMessage::Error {
                            reason: "昵称不能为空".into(),
                        })
                        .await?;
                    continue;
                }
                // 尝试占用这个昵称
                let ok = {
                    let mut set = roster.lock().unwrap();
                    set.insert(name.clone())
                };
                if !ok {
                    framed
                        .send(ServerMessage::Error {
                            reason: format!("昵称 “{name}” 已被占用，换一个"),
                        })
                        .await?;
                    continue;
                }
                break name; // 握手成功，跳出循环
            }
            Some(Ok(_)) => {
                // 还没 Join 就发别的消息，提示它
                framed
                    .send(ServerMessage::Error {
                        reason: "请先用 Join 加入聊天室".into(),
                    })
                    .await?;
            }
            Some(Err(e)) => return Err(e.into()), // 解码出错，断开
            None => return Ok(()),                // 对端没说话就走了
        }
    };

    // 到这里，name 已经确定并占用成功
    let online = roster.lock().unwrap().len();
    info!(%name, online, "用户加入");

    // 给本人发欢迎
    framed
        .send(ServerMessage::Welcome {
            name: name.clone(),
            online,
        })
        .await?;
    // 向所有人广播「XX 上线了」
    let _ = tx.send(ServerMessage::UserJoined { name: name.clone() });

    // ---------- 第二段：主循环，select! 同时收发 ----------
    let result = chat_loop(&mut framed, &tx, &mut rx, &name).await;

    // ---------- 第三段：清理，无论怎么结束都要执行 ----------
    roster.lock().unwrap().remove(&name);
    let _ = tx.send(ServerMessage::UserLeft { name: name.clone() });
    info!(%name, "用户离开");

    result
}
```

注意这里的结构：握手成功后我们就**占用了昵称**，所以无论主循环因为什么原因结束（正常退出、网络错误、对端崩溃），最后那段清理代码都会执行，把昵称从 roster 里删掉、广播下线通知。这保证了不会有「幽灵用户」永远占着名字。

### 5.3 chat_loop：select! 的主战场

```rust
async fn chat_loop(
    framed: &mut Framed<TcpStream, ServerCodec>,
    tx: &broadcast::Sender<ServerMessage>,
    rx: &mut broadcast::Receiver<ServerMessage>,
    name: &str,
) -> Result<()> {
    loop {
        tokio::select! {
            // 分支一：从本连接的 socket 读到了客户端消息
            incoming = framed.next() => {
                match incoming {
                    Some(Ok(msg)) => {
                        match msg {
                            ClientMessage::Chat { text } => {
                                let text = text.trim().to_string();
                                if !text.is_empty() {
                                    info!(%name, %text, "收到聊天");
                                    // 广播给所有人（含自己）
                                    let _ = tx.send(ServerMessage::Chat {
                                        from: name.to_string(),
                                        text,
                                    });
                                }
                            }
                            ClientMessage::Nick { name: _new } => {
                                // 改名逻辑留作练习，这里简单提示
                                framed.send(ServerMessage::Error {
                                    reason: "改名功能留作练习，见章末".into(),
                                }).await?;
                            }
                            ClientMessage::Quit => {
                                info!(%name, "客户端请求退出");
                                return Ok(());
                            }
                            ClientMessage::Join { .. } => {
                                framed.send(ServerMessage::Error {
                                    reason: "你已经加入过了".into(),
                                }).await?;
                            }
                        }
                    }
                    Some(Err(e)) => return Err(e.into()), // 解码错误，断开
                    None => return Ok(()),                // 对端关闭连接
                }
            }

            // 分支二：从 broadcast 收到一条要发给本客户端的消息
            broadcasted = rx.recv() => {
                match broadcasted {
                    Ok(server_msg) => {
                        // 直接写回本连接
                        framed.send(server_msg).await?;
                    }
                    Err(broadcast::error::RecvError::Lagged(skipped)) => {
                        // 本客户端太慢，积压被冲掉了若干条（背压，第 24 章）
                        warn!(%name, skipped, "客户端跟不上，丢弃部分消息");
                        framed.send(ServerMessage::Error {
                            reason: format!("你的网络较慢，有 {skipped} 条消息被跳过"),
                        }).await?;
                    }
                    Err(broadcast::error::RecvError::Closed) => {
                        // 发送端全没了，正常关闭
                        return Ok(());
                    }
                }
            }
        }
    }
}
```

这段 `select!` 就是把「读输入」和「收广播」两条异步流拧在一起：

> 💡 **提示：`select!` 到底在做什么**
> `select!` 会**同时**轮询它下面的每个分支（这里是 `framed.next()` 和 `rx.recv()`），哪个先就绪就执行哪个分支的代码，然后回到 `loop` 顶部重新开始等。这样单个 task 就能既及时把客户端说的话广播出去，又及时把别人的话写给客户端，互不阻塞。这是异步并发编程里极其常用的模式，务必吃透（[第 22 章](../part4/ch22-async-concurrency-patterns.md)）。

> ⚠️ **坑：`select!` 分支里的 await 会被取消**
> 当分支一先就绪时，分支二里那个还没完成的 `rx.recv()` future 会被**丢弃（取消）**，下次循环重新创建。所以 `select!` 的每个分支应当是「取消安全（cancel-safe）」的——`framed.next()` 和 `broadcast::Receiver::recv()` 都是取消安全的（丢弃它们不会丢数据），所以这里没问题。但如果你在分支里写了「读一半的自定义状态机」，就要小心别把数据读丢了。第 24 章对此有详细讨论。

我们对 `Lagged` 的处理体现了**用背压保护整体**的思想：一个慢客户端最多让**它自己**丢几条消息、收到一句提示，而**不会阻塞** `tx.send`（broadcast 的 `send` 永不阻塞），更不会拖累其他正常用户。这正是[第 24 章](ch24-timeout-heartbeat-backpressure.md)背压的实际价值。

把 5.1、5.2、5.3 的三段代码依次放进 `src/bin/server.rs`（顶部的 `use` 只需写一次，就是 5.1 开头那些），服务器就完成了。

## 第 6 步：写命令行客户端

客户端 `src/bin/client.rs` 的结构和服务器很像，也是一个 `select!`：一边等**用户在终端敲的行**，一边等**服务器推来的消息**。

读终端输入这件事有个小坑：标准输入（stdin）的读取是阻塞的，不能直接塞进 Tokio 的 `select!`。Tokio 提供了 `tokio::io::stdin()` 的异步封装，我们用它配一个 `BufReader` 按行读。

```rust
use anyhow::Result;
use futures::{SinkExt, StreamExt};
use tokio::io::{AsyncBufReadExt, BufReader};
use tokio::net::TcpStream;
use tokio_util::codec::Framed;

use mini_chat::{ClientCodec, ClientMessage, ServerMessage};

#[tokio::main]
async fn main() -> Result<()> {
    let addr = std::env::args().nth(1).unwrap_or_else(|| "127.0.0.1:8080".into());
    let name = std::env::args().nth(2).unwrap_or_else(|| "匿名".into());

    // 连接服务器，套上客户端 Codec
    let socket = TcpStream::connect(&addr).await?;
    let mut framed = Framed::new(socket, ClientCodec::new());
    println!("已连接到 {addr}，正在以昵称 “{name}” 加入……");

    // 第一步：发 Join
    framed.send(ClientMessage::Join { name: name.clone() }).await?;

    // 准备按行读终端输入
    let stdin = tokio::io::stdin();
    let mut lines = BufReader::new(stdin).lines();

    println!("输入内容回车即可发言；/quit 退出。");

    loop {
        tokio::select! {
            // 分支一：用户在终端敲了一行
            line = lines.next_line() => {
                match line? {
                    Some(line) => {
                        let line = line.trim().to_string();
                        if line.is_empty() {
                            continue;
                        }
                        // 解析简单命令
                        if line == "/quit" {
                            framed.send(ClientMessage::Quit).await?;
                            println!("再见！");
                            break;
                        } else if let Some(new_name) = line.strip_prefix("/nick ") {
                            framed.send(ClientMessage::Nick {
                                name: new_name.trim().to_string(),
                            }).await?;
                        } else {
                            framed.send(ClientMessage::Chat { text: line }).await?;
                        }
                    }
                    None => {
                        // stdin 到头了（比如 Ctrl-D），礼貌退出
                        framed.send(ClientMessage::Quit).await?;
                        break;
                    }
                }
            }

            // 分支二：服务器推来一条消息，打印出来
            incoming = framed.next() => {
                match incoming {
                    Some(Ok(msg)) => print_server_message(msg),
                    Some(Err(e)) => {
                        eprintln!("连接出错：{e}");
                        break;
                    }
                    None => {
                        println!("服务器已断开连接。");
                        break;
                    }
                }
            }
        }
    }

    Ok(())
}

/// 把服务器消息渲染成人类可读的一行
fn print_server_message(msg: ServerMessage) {
    match msg {
        ServerMessage::Welcome { name, online } => {
            println!("★ 欢迎 {name}！当前在线 {online} 人。");
        }
        ServerMessage::UserJoined { name } => {
            println!("→ {name} 上线了");
        }
        ServerMessage::UserLeft { name } => {
            println!("← {name} 下线了");
        }
        ServerMessage::Chat { from, text } => {
            println!("[{from}] {text}");
        }
        ServerMessage::Error { reason } => {
            eprintln!("⚠ 服务器提示：{reason}");
        }
    }
}
```

> 💡 **提示**
> 客户端把「昵称占用」等错误交给服务器判断，自己只管发 `Join`、渲染回包。这体现了一个好习惯：**信任边界在服务器**。客户端可以做体验优化，但真正的校验必须在服务器端做，因为客户端是不可信的（第 30 章安全清单会再强调）。

## 第 7 步：跑起来！

编译：

```bash
cargo build
```

开一个终端启动服务器：

```bash
RUST_LOG=info cargo run --bin server
```

你会看到：

```text
2026-08-05T... INFO server: 聊天服务器已启动，监听 127.0.0.1:8080
```

再开**两三个**终端，各自启动客户端，起不同的昵称：

```bash
cargo run --bin client 127.0.0.1:8080 阿伟
```

```bash
cargo run --bin client 127.0.0.1:8080 小美
```

现在在「阿伟」的终端敲一行 `大家好`，回车。你会看到**所有**客户端（包括阿伟自己）都打印出：

```text
[阿伟] 大家好
```

在任一终端敲 `/quit`，其他人会看到 `← 阿伟 下线了`。在服务器终端，则能看到一路 tracing 日志记录着谁上线、谁说了什么、谁离开。最后在服务器终端按 `Ctrl-C`，它会打印「收到 Ctrl-C，服务器准备关闭……」后干净退出。

> 🔬 **动手试试**
> 1. 用同一个昵称连两次，观察服务器返回的「昵称已被占用」提示。
> 2. 开五六个客户端一起刷屏，感受 broadcast 扇出的效果；再故意把某个客户端的终端「卡住」（在某些系统上滚动/选中会暂停输出），观察日志里有没有出现 `Lagged` 丢消息的提示。
> 3. 把服务器 `broadcast::channel` 的容量从 256 改成 4，更容易触发 `Lagged`，体会背压。
> 4. 用第 14 章学的 `nc` 或 Wireshark 抓一下包，看看长度前缀 + bincode 字节在网络上长什么样。

## 回头看：我们用到了哪些前面章节

这个小项目其实是一次全书的「串烧」，把散落各处的知识点串成了一条线：

| 用到的能力 | 来自 |
| --- | --- |
| 长度前缀分帧、避免粘包拆包 | 第 11~13 章 |
| `bytes::BytesMut` 高效缓冲 | 第 14 章 |
| serde + bincode 序列化 | 第 16 章 |
| Tokio 运行时、`spawn` task | 第 19、20 章 |
| 自定义 Codec + `Framed` 收发结构体 | 第 21 章 |
| `broadcast` 广播、共享状态、`select!` | 第 22 章 |
| Ctrl-C 优雅关闭 | 第 23 章 |
| `Lagged` 背压处理 | 第 24 章 |
| 连接级错误隔离、不 panic | 第 25 章 |
| tracing 结构化日志 | 第 27 章 |

如果这些你都能顺着代码看明白，说明前面的功夫没白费——你已经具备独立写一个真实网络服务的能力了。

## 练习与扩展

这个聊天室是刻意做小的，留了很多空间让你练手。挑几个动手做，收获会比看十遍还大：

1. **实现改名 `/nick`**：把 `ClientMessage::Nick` 补全。要点：从 roster 里删旧名、插新名（注意重名冲突），成功后广播一条系统消息「阿伟 改名为 阿强」。你可能想给 `ServerMessage` 加一个 `NickChanged { old, new }` 变体。
2. **私聊 `/msg 昵称 内容`**：这需要服务器能「定点发送」，而 broadcast 是广播。思路：给每个连接再配一个 `mpsc::Sender<ServerMessage>`，把 `(昵称 → sender)` 存进共享的 `HashMap`，私聊时找到目标的 sender 单独发（[第 22 章](../part4/ch22-async-concurrency-patterns.md)的 mpsc）。
3. **多房间**：加入 `/join 房间名`，让消息只在同房间内广播。可以给每个房间一个独立的 `broadcast::Sender`，用 `HashMap<String, Sender>` 管理。
4. **加 TLS**：用[第 26 章](ch26-tls.md)的 `rustls`，把服务器的 `TcpStream` 换成 `TlsStream`，聊天内容就加密传输了。`Framed::new` 对任何实现了 `AsyncRead + AsyncWrite` 的流都适用，所以套上 TLS 后 Codec 部分几乎不用改。
5. **心跳与超时**：借[第 24 章](ch24-timeout-heartbeat-backpressure.md)，给连接加一个「N 秒没收到任何消息就发 Ping，再没响应就踢下线」的机制，清理掉半死不活的连接。
6. **持久化历史**：把聊天记录写进文件或 SQLite，新用户进来时回放最近 N 条。注意写盘是可能阻塞的操作，考虑用 `tokio::fs` 或专门的 task。
7. **在线列表 `/who`**：让服务器返回当前 roster 里所有昵称。

## 小结

- 我们从需求出发，一步步搭出了一个真正能用的多人聊天室：**协议（enum 消息）→ Codec（长度前缀 + bincode）→ 广播架构（broadcast + select!）→ 服务器 → 客户端**。
- 核心架构是「**每连接一个 task，task 内用 `select!` 同时处理读 socket 和收广播**」，配合一个 `broadcast` 通道做一发多收，一个 `Arc<Mutex<..>>` 做共享状态。
- 我们把优雅关闭、错误隔离、背压处理、结构化日志这些「生产级」细节都揉了进去——它们不是可有可无的点缀，而是一个服务能否上线的分水岭。
- 更重要的是：你亲手验证了前面二十八章不是孤立的知识点，而是能拼成完整系统的零件。

代码写完了，但离「上线」还差最后一步：怎么把它编译成精简的发布版、打进容器、用 systemd 托管、扛住真实流量、并通过一份安全检查？这就是[第 30 章](ch30-deployment-ops.md)——全书最后一章的内容。
