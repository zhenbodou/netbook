# 第 12 章 分帧（Framing）：长度前缀与分隔符

**本章解决什么问题？**

[第 11 章](ch11-buffering-and-framing-problem.md)我们看清了：TCP 是字节流，消息边界会丢失，于是粘包、拆包接踵而至。我们也提到了两条出路——**分隔符（delimiter）**和**长度前缀（length-prefixed）**。

这一章我们把这两条路都走一遍，动手写出**真正能正确切分消息**的代码。重点是用 `read_exact` 实现一对 `write_frame` / `read_frame` 函数，然后写个 demo 连发多条消息，证明接收端能把它们一条不差地切回来。最后对比两种方案的优劣，帮你在实战里做选择。

学完这章，你就掌握了所有二进制协议最底层的那块基石。

## 方案一：分隔符（Delimiter）

分隔符的思路最朴素：**约定一个特殊字节，用它当「消息与消息之间的隔板」。**

最常见的分隔符是换行符 `\n`（字节值 `0x0A`）。约定「每条消息以 `\n` 结尾」，接收端就一路读字节，读到 `\n` 就说明一条消息到头了，把 `\n` 之前的部分交给上层，然后接着找下一个 `\n`。

很多经典的文本协议都是这么干的：HTTP 的请求头、SMTP、Redis 的 RESP……它们都用「回车换行」`\r\n` 当分隔符，因为这些协议的内容本身是人类可读的文本，天然不含换行。

标准库对这种「按行读」提供了现成的支持，就是 [`BufReader`](https://doc.rust-lang.org/std/io/struct.BufReader.html) 加 `read_line` / `read_until`。

### 用 `BufReader::read_line` 按行读

```rust
use std::io::{BufRead, BufReader, Write};
use std::net::TcpStream;

fn main() -> std::io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:8080")?;

    // 发送三条以 \n 结尾的消息
    stream.write_all(b"first\n")?;
    stream.write_all(b"second\n")?;
    stream.write_all(b"third\n")?;

    // BufReader 内部有缓冲区，能帮我们跨越多次 read 找分隔符
    let reader = BufReader::new(stream.try_clone()?);
    for line in reader.lines() {
        // lines() 会自动去掉结尾的 \n
        let line = line?;
        println!("收到一条消息：{line:?}");
        if line == "third" {
            break;
        }
    }

    Ok(())
}
```

`BufReader` 的关键作用是：它内部维护了一块缓冲区，帮你把「多次 `read` 才凑齐一行」和「一次 `read` 读到好几行」这两种情况都处理好了。你调用 `read_line`，它就负责一路读到 `\n` 为止——**粘包和拆包都被它悄悄消化了**。

`lines()` 是 `read_line` 的迭代器封装，会自动帮你去掉行尾的换行符。如果你想保留分隔符、或用别的字节当分隔符，可以直接用 `read_until`：

```rust
use std::io::{BufRead, BufReader};

// 用 read_until 按任意字节分隔，这里演示用 \n（0x0A）
let mut reader = BufReader::new(stream);
let mut buf = Vec::new();
// 一直读到遇见 0x0A，读到的内容（含 0x0A）放进 buf
let n = reader.read_until(b'\n', &mut buf)?;
if n == 0 {
    // 读到 0 说明连接关闭了
}
```

### 分隔符方案的致命局限

分隔符简单又直观，但它有个绕不开的问题：

> **如果消息内容本身就包含分隔符，怎么办？**

假设你用 `\n` 分隔，可用户想发送的消息里**正好有个换行**，比如一段多行文本。接收端读到消息中间那个 `\n`，就会误以为「消息结束了」，把一条消息错切成两条。

解决办法是**转义（escaping）**：约定一套规则，把内容里出现的分隔符替换成别的东西。比如：

- 把内容里真正的 `\n` 换成 `\\n`（两个字符）；
- 把内容里原本的 `\`（反斜杠）换成 `\\`。

发送前编码，接收后解码。这就引入了额外的复杂度：编解码要成对、要处理各种边界情况，还会让消息体积略微膨胀。

> ⚠️ **坑**：分隔符方案**只适合内容里不会（或很少）出现分隔符的场景**，典型就是文本协议。一旦要传输**任意二进制数据**（图片、序列化后的结构体……），二进制里什么字节都可能出现，`\n` 随时可能撞上，转义会变得又麻烦又容易出错。这时候，就该换长度前缀了。

## 方案二：长度前缀（Length-prefixed）

长度前缀的思路是：**每条消息前面，先放一个固定长度的字段，说明「接下来这条消息有多少字节」。**

比如约定：**先发 4 个字节表示长度（一个 `u32`），再发消息本身。**

接收端的动作变得干净利落、毫无歧义：

1. 先精确读 **4 个字节**，解析出长度 `N`；
2. 再精确读 **`N` 个字节**，这就是完整的一条消息。

因为长度字段本身是定长的（永远 4 字节），消息体又由长度字段精确指定，所以**根本不存在「内容撞上分隔符」的问题**——内容里是什么字节都无所谓，我们从不去内容里找边界，边界信息全在那个长度字段里。这就是它能安全承载任意二进制数据的原因。

### 关键工具：`read_exact` 和 `write_all`

要实现「精确读 N 字节」，标准库给了我们一把利器：[`Read::read_exact`](https://doc.rust-lang.org/std/io/trait.Read.html#method.read_exact)。

回忆第 11 章：普通的 `read` 只读「此刻缓冲区里有多少」，是不可预测的。而 `read_exact(buf)` 不一样——它会**反复读，直到把 `buf` 填满为止**，一个字节都不多、一个字节都不少。如果中途连接断了、字节不够填满，它会返回一个 `UnexpectedEof` 错误。

这正是长度前缀分帧最需要的语义：「我知道要读 N 个字节，请给我读满」。它内部已经帮我们把拆包（要多读几次）的问题处理好了。

发送端对应的是 `write_all`，它保证把整个切片全部写出去（内部也会反复写直到写完）。

> 💡 **提示**：`read_exact` 和 `write_all` 是天生一对。前者「读满 N 字节」，后者「写完全部字节」，两者都屏蔽了底层「一次读/写不一定处理完」的琐碎，是实现可靠分帧的基础。别再用裸的 `read` 手工凑字节数了。

### 实现 `write_frame` 和 `read_frame`

我们把「发一帧」和「收一帧」封装成两个函数。字节序统一用**大端（big-endian）**（下一章会专门讲为什么），用 `u32::to_be_bytes` / `u32::from_be_bytes` 转换。

```rust
use std::io::{self, Read, Write};

/// 允许的单帧最大长度，防止对方（或攻击者）声称一个天文数字的长度，
/// 把我们逼着去分配一块巨大的内存。
const MAX_FRAME_LEN: u32 = 16 * 1024 * 1024; // 16 MiB

/// 发送一帧：先写 4 字节大端长度，再写消息体。
pub fn write_frame<W: Write>(writer: &mut W, payload: &[u8]) -> io::Result<()> {
    let len = payload.len();
    if len > MAX_FRAME_LEN as usize {
        return Err(io::Error::new(
            io::ErrorKind::InvalidInput,
            "帧太大了",
        ));
    }

    // 长度字段：u32 转成 4 字节大端数组
    let len_bytes = (len as u32).to_be_bytes();
    writer.write_all(&len_bytes)?; // 先写长度
    writer.write_all(payload)?;    // 再写内容
    writer.flush()?;               // 确保数据真的被送出去
    Ok(())
}

/// 读取一帧：先读 4 字节长度，再精确读那么多字节。
pub fn read_frame<R: Read>(reader: &mut R) -> io::Result<Vec<u8>> {
    // 1. 先读满 4 个字节的长度字段
    let mut len_bytes = [0u8; 4];
    reader.read_exact(&mut len_bytes)?;
    let len = u32::from_be_bytes(len_bytes);

    // 2. 校验长度，拒绝超大帧
    if len > MAX_FRAME_LEN {
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            format!("帧长度 {len} 超过上限"),
        ));
    }

    // 3. 分配刚好 len 大小的缓冲区，精确读满
    let mut payload = vec![0u8; len as usize];
    reader.read_exact(&mut payload)?;
    Ok(payload)
}
```

代码不长，但每一步都关键：

- 发送端**先长度、后内容**，顺序不能乱；
- 接收端**先读满长度字段**，才知道内容有多长；
- `read_exact` 保证「读满」，自动消化了拆包；
- `MAX_FRAME_LEN` 那道检查非常重要——不然对方声称长度是 40 亿，我们一句 `vec![0u8; 4_000_000_000]` 就把自己的内存撑爆了。这是一道基本的**防御性编程（defensive programming）**。

### 写个 demo 证明边界正确

现在用这对函数收发多条消息，看看边界是不是稳稳的。

服务器端：连发三条长度各不相同的消息。

```rust
// src/bin/server.rs
use std::net::TcpListener;
// 假设上面的 write_frame / read_frame 放在了 crate 的 frame 模块里
use netbook::frame::write_frame;

fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    let (mut stream, _addr) = listener.accept()?;

    write_frame(&mut stream, b"hi")?;
    write_frame(&mut stream, b"a slightly longer message")?;
    // 内容里故意塞一个换行符，证明长度前缀完全不在乎它
    write_frame(&mut stream, b"contains\na newline")?;

    Ok(())
}
```

客户端：循环 `read_frame`，直到连接关闭。

```rust
// src/bin/client.rs
use std::io::ErrorKind;
use std::net::TcpStream;
use netbook::frame::read_frame;

fn main() -> std::io::Result<()> {
    let mut stream = TcpStream::connect("127.0.0.1:8080")?;

    loop {
        match read_frame(&mut stream) {
            Ok(payload) => {
                // 用 lossy 只是为了打印；payload 本身是原始字节
                println!("收到一帧（{} 字节）：{:?}",
                    payload.len(),
                    String::from_utf8_lossy(&payload));
            }
            // 对方关闭连接后，读长度字段时会得到 UnexpectedEof，视为正常结束
            Err(e) if e.kind() == ErrorKind::UnexpectedEof => {
                println!("对方已关闭连接，接收结束");
                break;
            }
            Err(e) => return Err(e),
        }
    }
    Ok(())
}
```

> 🔬 **动手试试**：先跑 `server`，再跑 `client`。无论 TCP 底层怎么粘、怎么拆，你都会稳定看到**恰好三帧**，而且那条含换行符的消息也被完整地当成**一条**收到：
>
> ```text
> 收到一帧（2 字节）："hi"
> 收到一帧（25 字节）："a slightly longer message"
> 收到一帧（18 字节）："contains\na newline"
> 对方已关闭连接，接收结束
> ```
>
> 对比第 11 章那个粘成一团的输出，感受一下分帧的威力。试着把消息内容、条数改一改，边界始终是对的。

## 两种方案的优劣对比

| 维度 | 分隔符（Delimiter） | 长度前缀（Length-prefixed） |
| --- | --- | --- |
| 实现难度 | 简单，标准库直接支持（`read_line`/`read_until`） | 简单，靠 `read_exact` 精确读 |
| 二进制数据 | 差，需要转义，易出错 | 好，天然支持任意字节 |
| 需要预知长度 | 不需要，边发边读 | 发送前必须知道消息总长度 |
| 内存/流式友好 | 适合流式，无需缓存整条 | 收方一般要先备好 N 字节缓冲 |
| 抗超大包攻击 | 需另设行长上限 | 用 `MAX_FRAME_LEN` 一道检查即可 |
| 典型场景 | 文本协议（HTTP 头、Redis、日志行、命令行交互） | 二进制协议、RPC、传输结构化/序列化数据 |

一句话总结选型直觉：

- **传人类可读的文本、且内容不含分隔符** → 用**分隔符**，简单顺手。
- **传二进制、传结构化数据、追求确定和高效** → 用**长度前缀**，稳如老狗。

现实中的成熟协议往往两者都用：比如 HTTP，请求头用 `\r\n` 分隔（文本、分隔符方案），而请求体则用 `Content-Length` 头声明字节数（本质就是长度前缀）。理解了这两招，你再去看任何协议的报文格式，都会有种「原来如此」的通透感。

## 小结

这一章我们把两种分帧方案都落地了：

- **分隔符**：约定一个特殊字节（如 `\n`）当隔板，用 `BufReader::read_line` / `read_until` 按行读。简单，但内容含分隔符时需要**转义**，不适合任意二进制数据。
- **长度前缀**：消息前放一个定长长度字段（如 4 字节大端 `u32`），接收端**先读长度、再用 `read_exact` 精确读 N 字节**。天然支持二进制，边界毫无歧义。
- 我们用 `write_frame` / `read_frame` 完整实现了长度前缀，并用 demo 证明了：无论 TCP 怎么粘怎么拆，消息边界都稳稳的。别忘了 `MAX_FRAME_LEN` 这道**防超大包**的检查。
- `read_exact` + `write_all` 是可靠分帧的黄金搭档。

不过，现在我们的「一帧」还只是一坨光秃秃的字节。真实协议里，我们往往需要知道更多：这是哪种类型的消息？是哪个版本的协议？开头这几个字节是不是我们认识的「自己人」？

下一章，我们就把长度前缀升级成一个**真正的二进制协议**——加上魔数、版本、消息类型等字段，设计属于你自己的报文格式。请看[第 13 章](ch13-design-binary-protocol.md)。
