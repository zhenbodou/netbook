# 第 16 章 序列化：手写、serde 与 bincode

> **本章解决什么问题**：前三章我们一直在「字节」这个层面死磕——手写、`bytes`、`nom`，都是在教你怎么把结构体和字节流互相倒腾。但如果协议是**你自己定的、两端又都是 Rust**，一个字段一个字段手动 `put`/`get` 就太累了。这一章我们跳出来看全景：把「结构体 ↔ 字节」这件事统称为**序列化**，并对比三条主流路线，帮你在真实项目里选对工具。
>
> **读完你能干什么**：你会说清楚序列化/反序列化是什么；会用 `serde` + `bincode` 给结构体加一行注解就自动完成编解码；会写一个 `enum Message`，序列化后配上第 12 章的长度前缀发出去；还会拿到一张选型对照表，知道什么场景该手写、该 bincode、该 JSON、还是该上 protobuf。

---

## 16.1 什么是序列化？

**序列化（serialize）**：把内存里的数据结构（结构体、枚举、数组……）转换成一串**能存、能传**的字节。

**反序列化（deserialize）**：反过来，把字节还原成内存里的数据结构。

```text
内存里的 struct  ──序列化──▶  一串字节 [0x07, 0x00, ...]  ──▶ 存文件 / 发网络
一串字节         ──反序列化─▶  内存里的 struct
```

为什么需要它？因为**内存里的对象没法直接「发出去」**。你的 `struct` 在内存里可能带着指针、对齐填充、堆上的数据，这些东西换台机器、换个进程就没意义了。网络和磁盘只认「一串连续的字节」。序列化就是那道「打包」的工序，反序列化是「拆包」。

其实前三章你一直在**手写序列化**——`put_u16`/`get_u32` 就是在手动打包拆包。本章要讲的，是能不能让这道工序**自动化**。

我们先把三条路线摆出来：

| 路线 | 一句话 | 典型场景 |
| --- | --- | --- |
| (a) 手写 | 自己一个字段一个字段拼字节 | 对接**别人定死**的固定协议 |
| (b) serde + bincode | 给 struct 加注解，一行自动编解码 | 协议**你自己定**、两端都是 Rust |
| (c) JSON / protobuf | 通用格式 | 要**跨语言**、要人类可读 |

下面逐个说。

---

## 16.2 路线 (a)：手写——最灵活，但最累

这就是第 13 到 15 章干的事。它的特点是：

- **优点：极致的控制力**。协议里每一个字节、每一个 bit 都由你说了算。对接那些「格式早就定死、你无权更改」的外部协议（比如某个硬件设备的通信协议、某个已存在的行业标准、别的团队十年前定的内部协议），你必须能精确地按人家的字节布局来，手写（配合 `bytes`/`nom`）是唯一选择。
- **缺点：累、易错、难维护**。每加一个字段，编码、解码两头都要手动改，还要盯着大小端、对齐、长度。字段一多就是体力活，也是 bug 温床。

一句话：**当字节布局不由你做主时，手写（或 nom）是你唯一的路**。但如果布局本来就该你定，就没必要自讨苦吃了——看路线 (b)。

---

## 16.3 路线 (b)：serde + bincode——两端 Rust 的黄金搭档

### serde 和 bincode 分别是什么

这里有两个角色，别搞混：

- **`serde`**：Rust 的**序列化框架**。它定义了一套通用接口（`Serialize`/`Deserialize` 两个 trait），并能通过 `#[derive(...)]` 自动为你的结构体生成实现。但 serde 本身**不决定字节长什么样**——它只负责「把结构体拆成一个个字段告诉下游」。
- **`bincode`**：一个具体的**格式后端**。它接收 serde 拆出来的字段，用一种紧凑的二进制布局真正写成字节。

打个比方：`serde` 是「翻译流程」，`bincode` 是「翻译成哪种语言」。同一个结构体，配 `bincode` 就翻译成紧凑二进制，配 `serde_json` 就翻译成 JSON 文本——结构体本身一个字不用改。这种「一次 derive，任意格式」正是 serde 生态的威力。

> 📦 **依赖**：
>
> ```toml
> [dependencies]
> serde = { version = "1", features = ["derive"] }
> bincode = "1.3"
> ```
>
> 注意 `serde` 一定要开 `derive` 特性，`#[derive(Serialize, Deserialize)]` 才可用。

### 一行搞定编解码

看它有多省事。给结构体加两个 derive，就能编解码：

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct Point {
    x: i32,
    y: i32,
    label: String,
}

fn main() {
    let p = Point { x: 3, y: -7, label: "起点".to_string() };

    // 序列化：struct -> Vec<u8>
    let bytes: Vec<u8> = bincode::serialize(&p).unwrap();
    println!("序列化成 {} 字节", bytes.len());

    // 反序列化：&[u8] -> struct
    let back: Point = bincode::deserialize(&bytes).unwrap();

    assert_eq!(p, back); // 完美还原
    println!("{:?}", back);
}
```

就这么两行：`bincode::serialize(&p)` 打包，`bincode::deserialize(&bytes)` 拆包。你完全不用管字段偏移、大小端、字符串长度前缀——bincode 全替你处理了。加字段？在 struct 里加一行、重新 derive 就行，编解码代码一个字不用动。

对比前三章手写的那一堆 `put`/`get`，这就是「自动化」的意义。

> ⚠️ **坑**：bincode 是**紧凑但「不自描述」**的格式——字节流里**不带字段名、不带类型标签**，纯靠「两端约定好同样的结构定义」才能解开。这意味着：
>
> 1. **两端的 struct 定义必须严格一致**。一端把 `x: i32` 改成 `x: i64`，另一端不改，解出来就是垃圾（还可能不报错，更坑）。
> 2. **bincode 不擅长「协议演进」**。想加个可选字段、想让新版本兼容旧版本，bincode 支持得不好（这方面 protobuf 强得多）。
>
> 所以 bincode 的甜区非常明确：**协议由你自己定、通信两端都是 Rust、而且能同步升级**（比如同一个项目的客户端和服务端一起发版）。

### 序列化一个 `enum Message`，配长度前缀发出去

真实协议里，消息往往不止一种类型。Rust 的 `enum` 天生适合表达「若干种消息之一」，而 serde 对 enum 的支持也很自然。我们定义一个聊天协议的消息类型：

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug, PartialEq)]
enum Message {
    // 单元变体：没有数据
    Ping,
    // 具名字段变体
    Login { username: String, password: String },
    // 元组变体：带一段数据
    Chat(String),
    // 带多个字段
    Move { x: i32, y: i32 },
}
```

bincode 序列化 enum 时，会先写一个**变体编号**（`Ping` 是 0、`Login` 是 1……），再写该变体自己的字段。反序列化时先读编号，就知道该按哪个变体去解——这正是第 13 章协议里 `type` 字段干的活，只不过现在 bincode 自动帮你安排了。

现在把它和[第 12 章](../part3/ch12-framing.md)的**长度前缀分帧**结合起来。回忆一下：TCP 是字节流，没有消息边界，所以我们在每条消息前面加一个 4 字节的长度，收的时候先读长度、再读那么多字节，才能切出一条完整消息。把「bincode 编码」塞进这个框架：

```rust
use serde::{Deserialize, Serialize};
use std::io::{self, Read, Write};

#[derive(Serialize, Deserialize, Debug, PartialEq)]
enum Message {
    Ping,
    Login { username: String, password: String },
    Chat(String),
    Move { x: i32, y: i32 },
}

/// 发送：bincode 编码 -> 前面加 4 字节大端长度 -> 写出去
fn send_message<W: Write>(w: &mut W, msg: &Message) -> io::Result<()> {
    let body = bincode::serialize(msg)
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
    let len = body.len() as u32;

    w.write_all(&len.to_be_bytes())?; // [length:4] 大端长度前缀
    w.write_all(&body)?;              // [payload] bincode 编出来的字节
    w.flush()
}

/// 接收：先读 4 字节长度 -> 再读那么多字节 -> bincode 解码
fn recv_message<R: Read>(r: &mut R) -> io::Result<Message> {
    let mut len_buf = [0u8; 4];
    r.read_exact(&mut len_buf)?;              // 先把长度读满 4 字节
    let len = u32::from_be_bytes(len_buf) as usize;

    let mut body = vec![0u8; len];
    r.read_exact(&mut body)?;                 // 再精确读 len 字节，凑齐一条消息

    bincode::deserialize(&body)
        .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))
}

fn main() -> io::Result<()> {
    // 用一个内存缓冲模拟「网络管道」：往里写，再从里读
    let mut pipe: Vec<u8> = Vec::new();

    let msg = Message::Login {
        username: "alice".to_string(),
        password: "hunter2".to_string(),
    };
    send_message(&mut pipe, &msg)?;
    send_message(&mut pipe, &Message::Chat("大家好！".to_string()))?;

    // 从头读回来。用切片模拟 Read
    let mut cursor: &[u8] = &pipe;
    let m1 = recv_message(&mut cursor)?;
    let m2 = recv_message(&mut cursor)?;

    println!("{:?}", m1);
    println!("{:?}", m2);
    assert_eq!(m1, msg);
    Ok(())
}
```

注意这里的分工：

- **bincode 负责「一条消息 ↔ 一段字节」**，也就是 payload 内部长什么样。
- **长度前缀负责「在字节流里切出一条条消息的边界」**，也就是第 11、12 章讲的分帧。

两者是正交的、可以自由搭配的两层。你甚至可以把 payload 从 bincode 换成 JSON，分帧那层一个字都不用改。这种「分帧」和「编解码」的分离，到[第 21 章](../part4/ch21-codec-framed.md)会被 Tokio 的 `Framed` + `Codec` 做成标准化的两层接口。

> ⚠️ **坑**：用 `read` 而不是 `read_exact` 来读长度和消息体，是新手常犯的错。`read` 可能只读回一部分（TCP 半包！），你以为读满了其实没有。收「定长」数据一定用 `read_exact`——它会一直读到填满缓冲或连接关闭为止。这个坑第 11 章详细讲过。

> 🔬 **动手试试**：把 `Message` 里加一个新变体，比如 `Logout`。你会发现 `send`/`recv` 函数**一个字都不用改**，加个变体、重新编译就能收发了——这就是自动序列化省下的功夫。再故意把发送端和接收端的 `Message` 定义改得不一致（比如接收端少一个变体），观察 bincode 反序列化如何出错，体会一下「两端定义必须一致」这条铁律。

---

## 16.4 路线 (c)：JSON 与 protobuf——跨语言、可读

bincode 很香，但它有个天花板：**只在 Rust 世界里好用，且不适合协议演进**。一旦你的对端是别的语言（前端 JavaScript、后端 Go、移动端 Kotlin……），bincode 就抓瞎了。这时看另外两个选项。

### JSON（`serde_json`）

JSON 你肯定见过：`{"x": 3, "y": -7}` 这种人类一眼能看懂的文本。好处是 serde 同样支持，改一行就能从 bincode 切到 JSON：

```rust
# use serde::{Deserialize, Serialize};
# #[derive(Serialize, Deserialize)]
# struct Point { x: i32, y: i32 }
# fn main() {
# let p = Point { x: 3, y: -7 };
// 序列化成 JSON 文本（需要依赖 serde_json = "1"）
let text = serde_json::to_string(&p).unwrap();
// text == r#"{"x":3,"y":-7}"#
let back: Point = serde_json::from_str(&text).unwrap();
# let _ = (text, back);
# }
```

- **优点**：**人类可读**（调试、抓包、写日志都方便），**跨语言**（几乎每种语言都有 JSON 库），协议演进相对友好（多个字段少个字段容易兼容）。
- **缺点**：**更大更慢**。数字、字段名全用文本表示，`{"username":"alice"}` 比 bincode 的紧凑二进制占的字节多得多；解析文本也比解析二进制慢。

JSON 是「配置、Web API、需要人看的场景」的默认选择；但对追求吞吐和带宽的高性能二进制协议，它偏重。

### protobuf / prost（点到为止）

**protobuf（Protocol Buffers）** 是 Google 的跨语言二进制序列化方案。你先用一份 `.proto` 文件描述消息结构，再用工具生成各语言的代码。Rust 生态里常用的实现是 **`prost`**。

它想解决的正是 bincode 和 JSON 各自的短板：

- 比 JSON **紧凑、快**（二进制，不带字段名文本）。
- 比 bincode **跨语言、且天生支持协议演进**（字段带编号，加字段、删字段都能向前/向后兼容，这对长期演进的大型系统至关重要）。

代价是要维护 `.proto` 文件、引入代码生成这道构建工序，上手比 bincode/JSON 重。本书对它点到为止——**你只要记得：需要「跨语言 + 二进制 + 长期演进」时，protobuf/prost 是业界标准答案**。真要用时再去查 `prost` 的文档不迟。

---

## 16.5 选型建议：到底用哪个？

把四条路线放一起，按你的实际情况对号入座：

| 你的情况 | 推荐 | 为什么 |
| --- | --- | --- |
| 对接**别人定死**的协议、要精确控制每个字节 | **手写 / nom** | 字节布局不由你做主，只能照人家的来 |
| 协议**你自己定**，通信**两端都是 Rust**，能同步升级 | **bincode** | 一行 derive 搞定，紧凑高效，最省事 |
| 要**跨语言**、或需要**人类可读**（调试、Web API、配置） | **JSON** | 通用、可读，几乎所有语言都支持 |
| 要**跨语言 + 二进制高性能 + 长期协议演进** | **protobuf / prost** | 紧凑、快、字段带编号天生兼容演进 |

几条经验法则：

- **别过度设计**。自己两端 Rust 的小项目，bincode 足够，别一上来就 protobuf 把构建搞复杂。
- **调试期可以先用 JSON**，肉眼就能看懂收发了什么；性能敏感时再换 bincode/protobuf——反正 serde 换后端只改一行。
- **需要长期兼容、多语言、多团队**的正经大项目，protobuf 的「协议演进能力」值回票价。
- **对接遗留/硬件/标准协议**，别纠结，老老实实手写或 nom。

> 💡 **提示**：序列化格式和「怎么分帧」是**两件事**。无论你选 bincode、JSON 还是 protobuf，它们都只负责「一条消息 ↔ 一段字节」；「在 TCP 字节流里切出一条条消息」始终要靠分帧（长度前缀、分隔符等，第 11、12 章）。选型时把这两层分开想，思路会清楚很多。

---

## 小结

- **序列化 = 结构体 → 字节，反序列化 = 字节 → 结构体**。因为网络和磁盘只认连续字节，内存对象必须先「打包」。前三章的手写 `put`/`get` 就是手动序列化。
- 三条路线：**(a) 手写**——最灵活、控制力最强，但累且易错，适合对接固定的外部协议；**(b) serde + bincode**——加一行 derive 自动编解码，紧凑高效，适合协议自定义、两端都是 Rust；**(c) JSON / protobuf**——通用、跨语言。
- `serde` 是**框架**（定义流程 + derive），`bincode`/`serde_json` 是**后端**（决定字节长啥样）。同一个 struct，换后端只改一行。
- bincode 的甜区与铁律：**两端 struct 定义必须严格一致**（不自描述），**不擅长协议演进**，适合能同步升级的 Rust 双端。
- 把 bincode 编码塞进第 12 章的**长度前缀**框架，就得到一个能收发 `enum Message` 的完整协议：bincode 管「消息 ↔ 字节」，长度前缀管「切出消息边界」，两层正交。
- JSON 人类可读、跨语言但更大更慢；protobuf/prost 二进制、跨语言、天生支持演进，是大型多语言系统的业界标准。
- 选型看场景：对接他人协议 → 手写/nom；自己两端 Rust → bincode；跨语言/可读 → JSON；跨语言 + 高性能 + 演进 → protobuf。

**第三部分到此结束。** 我们从手写协议起步，学会了用 `bytes` 高效操作缓冲、用 `nom` 优雅解析、用 serde 生态自动序列化——「怎么把结构体和字节互相转换」这件事，你已经有了一整套工具箱。

但你可能注意到，本部分所有代码都是**同步阻塞**的：`read_exact` 会把线程卡住等数据。在真实的高并发服务器里，我们需要**异步**。好消息是，这些编解码逻辑一点都不会浪费——进入第四部分后，[第 21 章](../part4/ch21-codec-framed.md)会告诉你：把本部分学到的「分帧 + 编解码」逻辑，填进 Tokio 的 `Framed` / `Codec` 接口，就能无缝接入异步世界。你写的解析器不变，跑法却从「阻塞一个线程」变成「一个线程扛住成千上万连接」。我们下部分见。
