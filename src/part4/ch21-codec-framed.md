# 第 21 章 codec 与 Framed：把协议接到异步 IO

上一章我们写的异步 echo 服务器，其实回避了一个大问题。它只是把收到的字节原样吐回去，从不关心「一条消息到底从哪里开始、到哪里结束」。可现实中的协议没这么好命——第 11、12 章我们花了大力气讲「粘包 / 拆包」：TCP 是字节流，一次 `read` 拿到的可能是半条消息、一条整消息，也可能是「一条半」。你得自己维护一个缓冲区，反复判断「攒够一条了没」，攒够了切一条出来，剩下的留着。

如果每写一个异步服务器都要手动搓一遍这套缓冲逻辑，那也太累了。**本章解决的问题是：有没有办法把这套「字节流 ↔ 消息流」的转换封装起，让异步 IO 直接给我们吐出一条条完整的消息？**

答案就是 `tokio-util` 提供的 **codec（编解码器）** 机制，核心是两个 trait——`Decoder` / `Encoder`，以及一个把它们和 IO 粘在一起的适配器 `Framed`。这一章是把第三部分的协议知识和第四部分的异步真正打通的关键，我们讲透。

> 📦 **依赖**
> ```toml
> [dependencies]
> tokio = { version = "1", features = ["full"] }
> tokio-util = { version = "0.7", features = ["codec"] }
> bytes = "1"
> futures = "0.3"
> ```
> `codec` 是 `tokio-util` 里一个单独的 feature，得显式打开。`futures` 用来拿到 `StreamExt` / `SinkExt` 这两个扩展 trait（`.next()` / `.send()` 从它们来）。

## 大局观：codec 到底在中间干了什么

先建立一张心智地图。没有 codec 时，你面对的是**字节层**：

```
TcpStream  ──read──►  一堆散装字节（你自己攒、自己切）
           ◄─write──  一堆散装字节（你自己拼）
```

引入 codec + `Framed` 之后，你面对的是**消息层**：

```
                ┌─────────── Framed ───────────┐
你的代码  ──send(消息)──►│ Encoder：消息 → 字节 │──► TcpStream
你的代码  ◄─next().await─│ Decoder：字节 → 消息 │◄── TcpStream
                └──────────────────────────────┘
```

`Framed` 把一个底层的字节流（比如 `TcpStream`）和一个 codec 组合起来，对外摇身一变，成了一个**既是 `Stream`（可以不断 `.next().await` 收消息）又是 `Sink`（可以 `.send().await` 发消息）**的东西。

- **`Stream`（流）**：可以把它理解成「异步版的迭代器」——普通迭代器 `.next()` 立刻给你下一个元素，`Stream` 的 `.next().await` 则是「等到下一个元素就绪了再给你」。
- **`Sink`（接收槽）**：`Stream` 的对偶，一个「能往里灌东西」的异步终点，`.send(item).await` 把一个元素发出去。

这两个 trait 的扩展方法（`.next()`、`.send()`）分别来自 `futures` 的 `StreamExt` 和 `SinkExt`，用之前记得 `use futures::{StreamExt, SinkExt};`。

粘包拆包的脏活，全被 `Framed` 藏进了那个中间层。你只管收发「消息」这个逻辑单位。

## 热身：用现成的 `LinesCodec` 按行收发

`tokio-util` 自带几个开箱即用的 codec，最直观的是 `LinesCodec`——它把「一行文本（以 `\n` 分隔）」当作一条消息。我们先用它把上一章的 echo 服务器重写一遍，感受一下 `Framed` 的手感：

```rust
use futures::{SinkExt, StreamExt};
use tokio::net::TcpListener;
use tokio_util::codec::{Framed, LinesCodec};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("按行 echo 服务器已启动：127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await?;
        tokio::spawn(async move {
            // 关键一行：把 socket 和 codec 组合成 Framed
            let mut framed = Framed::new(socket, LinesCodec::new());

            // framed 现在是个 Stream，一次 next 吐出一整行（已经帮你去掉了 \n）
            while let Some(result) = framed.next().await {
                match result {
                    Ok(line) => {
                        println!("收到 [{addr}]：{line}");
                        // framed 同时是个 Sink，send 一行出去（会自动补上 \n）
                        if framed.send(format!("echo: {line}")).await.is_err() {
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("出错：{e}");
                        break;
                    }
                }
            }
            println!("连接 {addr} 结束");
        });
    }
}
```

对比上一章手动 `read` 到定长缓冲区、再自己找边界的写法，这里的循环干净得多：`while let Some(Ok(line)) = framed.next().await`，拿到的直接就是一整行字符串，`\n` 都帮你处理好了。发送也一样，`send` 一个 `String`，`LinesCodec` 会自动追加换行符。

启动后用 `nc 127.0.0.1 8080` 连上去，每敲一行回车，就收到 `echo: 你敲的内容`。多个 `nc` 同时连，互不干扰——task-per-connection 的好处还在。

> 💡 **提示**
> `framed.next().await` 返回的是 `Option<Result<Item, Error>>`。外层 `Option` 是 `Stream` 的通用约定：`None` 表示流结束了（对端关闭连接）；`Some(...)` 里再包一层 `Result`，因为解码可能失败（比如收到不符合协议的字节）。这个「双层包装」在所有 codec 里都一样，记牢它。

`LinesCodec` 很好用，但它只懂「按换行分隔的文本」。我们第三部分辛辛苦苦设计的是**二进制协议**——长度前缀那种。要让 `Framed` 懂我们的协议，就得自己实现一个 codec。这才是本章的重头戏。

## 主菜：自己实现一个长度前缀 Codec

回忆第 13 章我们设计的长度前缀协议，最简形态是这样的一条帧（frame）：

```
+------------------+--------------------------+
| 4 字节长度 (u32) |   len 字节的消息载荷      |
|   大端序          |                          |
+------------------+--------------------------+
```

前 4 个字节是一个大端序的 `u32`，表示后面载荷有多少字节；紧接着就是那么多字节的载荷。这里为了聚焦，我们把载荷就当作一段 UTF-8 文本（`String`）；换成第 16 章的 `bincode` 结构体也是一样的套路，只是编解码那一步换个函数。

要实现的两个 trait：

- **`Decoder`**：负责「字节 → 消息」。核心方法 `decode`，从一个 `BytesMut` 缓冲区里尝试解出一条消息。**数据不够就返回 `Ok(None)`**（这是最关键的约定，下面细说）。
- **`Encoder<Item>`**：负责「消息 → 字节」。核心方法 `encode`，把一条消息编码，追加进一个 `BytesMut` 缓冲区。

### 先看代码

```rust
use bytes::{Buf, BufMut, BytesMut};
use std::io;
use tokio_util::codec::{Decoder, Encoder};

/// 我们的编解码器。它本身没有状态，就是个空结构体。
pub struct MyCodec;

// ---------- 解码：字节 → 消息 ----------
impl Decoder for MyCodec {
    type Item = String; // 一条消息就是一个 String
    type Error = io::Error;

    fn decode(&mut self, src: &mut BytesMut) -> Result<Option<String>, io::Error> {
        // 1) 连 4 字节的长度头都还没凑齐，等更多数据
        if src.len() < 4 {
            return Ok(None);
        }

        // 2) 先「偷看」长度，但暂时不消费这 4 个字节
        //    （因为可能载荷还没到，这次得原样把数据留在缓冲区里）
        let mut len_bytes = [0u8; 4];
        len_bytes.copy_from_slice(&src[..4]);
        let len = u32::from_be_bytes(len_bytes) as usize;

        // （可选）防御：拒绝异常大的长度，防止有人恶意声称一条 4GB 的消息
        if len > 8 * 1024 * 1024 {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                format!("消息声称长度 {len} 太大，拒绝"),
            ));
        }

        // 3) 完整一帧 = 4 字节头 + len 字节体。还没收齐就继续等
        if src.len() < 4 + len {
            // 提前把缓冲区容量备好，减少后续扩容（纯优化，可省）
            src.reserve(4 + len - src.len());
            return Ok(None);
        }

        // 4) 数据够了！现在才真正消费。先扔掉 4 字节长度头
        src.advance(4);
        // 再从缓冲区切下 len 字节载荷（split_to 会把这段从 src 移除）
        let payload = src.split_to(len);

        // 5) 把载荷转成 String 返回
        match String::from_utf8(payload.to_vec()) {
            Ok(s) => Ok(Some(s)),
            Err(_) => Err(io::Error::new(io::ErrorKind::InvalidData, "载荷不是合法 UTF-8")),
        }
    }
}

// ---------- 编码：消息 → 字节 ----------
impl Encoder<String> for MyCodec {
    type Error = io::Error;

    fn encode(&mut self, item: String, dst: &mut BytesMut) -> Result<(), io::Error> {
        let bytes = item.as_bytes();
        if bytes.len() > u32::MAX as usize {
            return Err(io::Error::new(io::ErrorKind::InvalidInput, "消息太长"));
        }
        // 先备好空间：4 字节头 + 载荷
        dst.reserve(4 + bytes.len());
        // 写入 4 字节大端长度
        dst.put_u32(bytes.len() as u32);
        // 写入载荷
        dst.put_slice(bytes);
        Ok(())
    }
}
```

如果第 14 章的 `bytes` 你还有印象，这里的 `BytesMut`、`advance`、`split_to`、`put_u32`、`put_slice` 就都是老朋友了。`Buf` trait 提供「读」的一侧（`advance`、`split_to`），`BufMut` trait 提供「写」的一侧（`put_u32`、`put_slice`）。

### `decode` 的三个关键点，逐个讲透

**关键点一：`Ok(None)` 是「数据不够，请再喂我一点」的信号。**

`Framed` 内部会这样驱动你的 `decode`：它从 socket `read` 一批字节，追加进那个 `BytesMut`，然后调用你的 `decode`。

- 你返回 `Ok(Some(msg))`：太好了，`Framed` 把这条消息通过 `.next().await` 交给上层，然后**紧接着再调一次** `decode`，看缓冲区里是不是还攒着下一条（一次 read 可能带来好几条消息，得都掏出来）。
- 你返回 `Ok(None)`：意思是「目前的字节还凑不成一条完整消息」。`Framed` 就去 socket 再 `read` 一批新数据追加进缓冲区，然后重新调你的 `decode`。
- 你返回 `Err(e)`：解码遇到不可恢复的错误（比如非法 UTF-8、长度超限），`Framed` 会把错误往上抛。

所以 `Ok(None)` 是整套机制的心脏。**粘包拆包的处理，本质上就浓缩成了这一句：数据不够，返回 `Ok(None)`。** 你不用管缓冲区从哪来、read 什么时候发生、数据怎么攒——`Framed` 全替你办了，你只需诚实地回答「够不够一条」。

**关键点二：不够时，绝对不能消费缓冲区里的字节。**

看代码里的顺序：先用 `&src[..4]` **偷看**长度，判断「4 + len」够不够。只有确认够了，第 4 步才用 `advance` / `split_to` **真正消费**字节。为什么这么小心？因为如果你在数据还不够的时候就把那 4 字节头 `advance` 掉了，然后返回 `Ok(None)`，那么下次 `Framed` 再喂新数据、再调 `decode`，你的长度头已经没了——缓冲区被你破坏了，协议直接错乱。

**记住这条规则：只有当你确定能拼出一条完整消息、准备返回 `Ok(Some(..))` 时，才动手消费缓冲区。否则原封不动地 `Ok(None)`。**

**关键点三：`decode` 会被反复调用，它必须是「可重入」的。**

`decode` 不是「一锤子买卖」。同一个缓冲区、同样的状态，它可能被连着调用很多次。因此你不能在 `decode` 里假设「这次一定能读到点什么」，也不能把中间状态藏在别处——所有判断都要基于传入的 `src` 当前内容。我们这个协议无状态，所以 `MyCodec` 是个空结构体；如果你的协议是有状态的（比如「先读头、再根据头里的类型字段决定怎么读体」），可以把「当前读到哪个阶段」存进 `MyCodec` 的字段里，`decode` 里用状态机推进。

> ⚠️ **坑**
> 一个隐蔽的 bug：数据不够时忘了 `return Ok(None)`，或者在 `Ok(None)` 之前不小心消费了字节。前者会让 `Framed` 拿着半条消息去解析导致 panic 或错误；后者会悄悄啃掉缓冲区里的数据造成协议错位，而且往往在「消息刚好被拆成两次 read」时才偶发触发，极难复现。写 `Decoder` 时，把「什么时候消费」这件事想清楚再动手。

### `encode` 就简单多了

编码是「一次性」的：给你一条消息 `item` 和一个待写入的缓冲区 `dst`，你把消息按协议格式追加进去就完事，不存在「写一半」的说法。我们先 `put_u32` 写 4 字节大端长度，再 `put_slice` 写载荷。`Framed` 会负责把 `dst` 里攒的字节真正 `write` 到 socket 上。

注意 `Encoder` 是**泛型 trait**：`Encoder<String>` 表示「我能编码 `String` 这种消息」。同一个 codec 甚至可以为多种消息类型分别实现 `Encoder`。

## 用起来：基于 `MyCodec` 的服务器和客户端

有了 codec，用法和前面 `LinesCodec` 那段几乎一字不差——把 `LinesCodec::new()` 换成 `MyCodec` 就行。这正是 `Framed` 抽象的威力：**换协议只需换 codec，收发逻辑纹丝不动。**

服务器：

```rust
use futures::{SinkExt, StreamExt};
use tokio::net::TcpListener;
use tokio_util::codec::Framed;
// 假设上面的 MyCodec 定义在同一个 crate 里，这里 use 进来
// use crate::MyCodec;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("长度前缀 echo 服务器已启动：127.0.0.1:8080");

    loop {
        let (socket, addr) = listener.accept().await?;
        tokio::spawn(async move {
            let mut framed = Framed::new(socket, MyCodec);

            while let Some(result) = framed.next().await {
                match result {
                    Ok(msg) => {
                        println!("收到 [{addr}]：{msg}");
                        if framed.send(format!("echo: {msg}")).await.is_err() {
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("解码出错：{e}");
                        break;
                    }
                }
            }
        });
    }
}
```

客户端：

```rust
use futures::{SinkExt, StreamExt};
use tokio::net::TcpStream;
use tokio_util::codec::Framed;
// use crate::MyCodec;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let stream = TcpStream::connect("127.0.0.1:8080").await?;
    let mut framed = Framed::new(stream, MyCodec);

    // 发三条消息
    for msg in ["你好", "长度前缀协议", "再见"] {
        framed.send(msg.to_string()).await?;
        // 等服务器的回显
        if let Some(Ok(reply)) = framed.next().await {
            println!("服务器回复：{reply}");
        }
    }

    Ok(())
}
```

先跑服务器，再跑客户端，你会看到客户端依次打印出三条 `echo: ...` 回复。整个过程里，你**再没写过一行手动的粘包拆包代码**——哪怕服务器把三条消息一次性收到、或者一条消息被拆成好几次 `read`，`MyCodec` 里那句朴素的「数据不够就 `Ok(None)`」都替你摆平了。

> 🔬 **动手试试**
> 1. 在 `decode` 每次进入时打一行 `eprintln!("decode 被调用，缓冲区现有 {} 字节", src.len());`，观察它到底被调了几次、每次缓冲区里有多少字节。你会直观看到「一次 read 出多条」和「一条消息跨多次 read」这两种情况都被正确处理了。
> 2. 把载荷类型从 `String` 换成第 16 章的一个 `bincode` 序列化的结构体：`decode` 里改成 `bincode` 反序列化，`encode` 里改成 `bincode` 序列化。你会发现协议框架（长度前缀那部分）完全不用动——分帧和序列化是两件正交的事。
> 3. 故意用底层 `TcpStream` 手动发一个「长度头声称 100 字节、但只发了 10 字节就停住」的半截消息，观察服务器是不是安静地等着（`Ok(None)`）而不是崩溃或乱码。

## 补充：拆分读写、以及 FramedRead / FramedWrite

有时候你想让「收」和「发」在两个独立任务里并行跑（比如聊天客户端：一个任务不停收别人的消息、一个任务不停发自己的输入）。`Framed` 支持 `.split()`，把自己拆成一个只读的一半和一个只写的一半：

```rust
use futures::stream::StreamExt; // split 来自 StreamExt

let framed = Framed::new(socket, MyCodec);
let (mut sink, mut stream) = framed.split();

// 收：可以搬进一个任务
tokio::spawn(async move {
    while let Some(Ok(msg)) = stream.next().await {
        println!("收到：{msg}");
    }
});

// 发：在另一处
sink.send("hello".to_string()).await?;
```

如果你手头的底层 IO 本来就是分开的读半边和写半边（比如已经 `TcpStream::into_split()` 过），也可以直接用 `FramedRead::new(读半边, MyCodec)` 和 `FramedWrite::new(写半边, MyCodec)`，它们分别只要 `Decoder` 和 `Encoder`。`Framed` 则是把两者合一、要求 codec 同时实现两个 trait 的「全双工」版本。

> 💡 **提示**
> `Framed` 内部维护着读、写两个缓冲区，并且实现了「一次系统调用尽量多搬点数据」这类优化。自己手搓一般很难做得比它更好，也更容易出 bug。除非有特殊需求，异步下处理帧协议，优先考虑 codec + `Framed`。

## 小结

这一章我们把第三部分的协议知识和第四部分的异步 IO 焊在了一起：

- **codec 机制**把「字节流 ↔ 消息流」的转换封装成两个 trait：`Decoder`（字节→消息）和 `Encoder`（消息→字节）。
- **`Framed::new(stream, codec)`** 把底层字节流包装成一个既是 `Stream` 又是 `Sink` 的东西，用 `StreamExt::next().await` 收消息、`SinkExt::send().await` 发消息。
- 现成的 `LinesCodec` 处理按行文本；自己实现 `Decoder` / `Encoder` 就能对接任意二进制协议，比如第 13 章的长度前缀协议。
- **`Decoder` 的灵魂是 `Ok(None)`**：数据不够就返回它，且此时绝不消费缓冲区。粘包拆包的全部苦活，就化成了这一条约定。
- 换协议只需换 codec，收发逻辑不变；需要收发并行时可以 `.split()`，或直接用 `FramedRead` / `FramedWrite`。

现在我们能优雅地在一个连接上收发结构化消息了。但真实的服务器远不止「一个连接自娱自乐」——多个连接之间要通信（一个人发的消息要广播给所有人）、要共享状态（在线用户表、房间列表）、要能优雅地超时和关闭。这些「任务之间怎么协作」的问题，就是下一章的主题：[第 22 章 异步并发模式：任务、通道与共享状态](ch22-async-concurrency-patterns.md)。
