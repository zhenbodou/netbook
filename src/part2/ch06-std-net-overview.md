# 第 6 章 Rust 标准库 std::net 概览

> **本章解决什么问题**：前面五章我们讲了网络的「原理」——IP、端口、Socket、TCP、UDP、字节序。现在你一定手痒了：这些东西在 Rust 里到底长什么样？该调用哪些函数？
>
> **读完你能干什么**：你会认识 Rust 标准库 `std::net` 里最核心的几个「主角」类型，知道它们各自负责什么、彼此怎么配合；你会看懂「服务器」和「客户端」两条调用流程；为第 7 章「亲手写第一个能跑的网络程序」打好地基。

本章偏「地图」性质：先带你把整个 `std::net` 小镇逛一圈，认认门牌，下一章我们再挑一栋房子住进去动手。

---

## 6.1 为什么是「标准库」就够了

很多人一提到 Rust 网络编程，第一反应就是 `tokio`、`async`。但请记住一件事：**操作系统提供网络能力，Rust 标准库只是给这些能力包了一层安全、好用的外壳**。

在同步（synchronous）、阻塞（blocking）模式下，标准库 `std::net` 已经足够写出一个完整、能用的服务器。它不需要任何第三方 crate（crate 就是 Rust 的「库/包」），`use std::net::...` 直接就能用。

> 💡 **提示**：本部分（第 6~10 章）我们**只用标准库**，不碰 `async`、不引入任何第三方依赖。目的是让你把「网络程序的骨架」看得清清楚楚。等你把同步模型吃透了，第四部分再学异步，会有种「原来如此」的通透感。

`std::net` 里的类型不多，我们把它们分成三类来记：

1. **地址类**：怎么表示「一个 IP」「一个 IP + 端口」。
2. **TCP 类**：面向连接的、可靠的字节流。
3. **UDP 类**：无连接的、按包收发的数据报。

---

## 6.2 地址类型：先学会「怎么写地址」

在打电话之前，你得先会写电话号码。网络也一样，先认识地址类型。

### IpAddr / Ipv4Addr / Ipv6Addr

- **`Ipv4Addr`**：一个 IPv4 地址，比如 `127.0.0.1`。
- **`Ipv6Addr`**：一个 IPv6 地址，比如 `::1`。
- **`IpAddr`**：一个「枚举（enum）」，它要么是 V4、要么是 V6，用来在不区分版本时统一表示「一个 IP」。

```rust
use std::net::{IpAddr, Ipv4Addr};

fn main() {
    // 方式一：用四个数字直接构造 IPv4
    let localhost_v4 = Ipv4Addr::new(127, 0, 0, 1);
    println!("{}", localhost_v4); // 打印 127.0.0.1

    // 方式二：标准库提供的常量
    let loopback = Ipv4Addr::LOCALHOST; // 就是 127.0.0.1

    // 用 IpAddr 枚举包起来，表示「这是一个 IP，恰好是 V4 版本」
    let ip: IpAddr = IpAddr::V4(loopback);
    println!("这是环回地址吗？{}", ip.is_loopback()); // true
}
```

> 💡 **提示**：`127.0.0.1` 叫「环回地址（loopback address）」，也叫 `localhost`，意思是「本机自己」。你发给它的数据不会真的跑到网卡上出门，而是在本机内部转一圈就回来了——非常适合我们本地测试。

### SocketAddr：IP + 端口 = 完整的门牌号

光有 IP 还不够，就像你只知道一栋楼的地址、不知道住几零几。**端口（port）** 才能定位到具体的「那个正在监听的程序」。IP 和端口合起来，就是 **`SocketAddr`**。

```rust
use std::net::SocketAddr;

fn main() {
    // 最常用：直接从字符串解析（parse）
    let addr: SocketAddr = "127.0.0.1:8080".parse().unwrap();

    println!("IP 是   {}", addr.ip());   // 127.0.0.1
    println!("端口是  {}", addr.port()); // 8080
}
```

`"127.0.0.1:8080".parse()` 是初学阶段你会反复用到的写法。`parse()` 返回的是 `Result`，我们暂时用 `unwrap()` 把里面的值取出来。

> ⚠️ **坑**：`unwrap()` 的意思是「我打包票这里不会出错，出错了就让程序直接崩溃」。地址字符串写错（比如少了端口）就会 panic。入门阶段这样写没问题，方便我们聚焦主线，但**生产环境绝对不要滥用 `unwrap()`**，第 25 章会专门讲优雅的错误处理。

### ToSocketAddrs：为什么 bind 能直接吃字符串

你后面会看到这种写法：

```rust
TcpListener::bind("127.0.0.1:8080")
```

咦，`bind` 不是要个地址吗，怎么直接塞了个字符串进去？这是因为标准库有个叫 `ToSocketAddrs` 的 trait（trait 类似其他语言的「接口」），字符串、`SocketAddr`、`(IpAddr, u16)` 元组等都实现了它。凡是「能变成 socket 地址」的东西，`bind`/`connect` 都收。所以你既可以传字符串，也可以传 `SocketAddr`，都行。

> 💡 **提示**：当你传的是像 `"example.com:80"` 这样的域名时，`ToSocketAddrs` 还会顺手帮你做 DNS 解析。本地测试我们只用 `127.0.0.1`，不涉及 DNS。

---

## 6.3 TCP 类型：一对搭档 TcpListener 与 TcpStream

TCP 是「面向连接、可靠、有序的字节流」（忘了的话回看[第 4 章](../part1/ch04-tcp-vs-udp.md)）。在 `std::net` 里，它由两个类型搭档完成：

### TcpListener：服务器的「前台接待」

**`TcpListener`（TCP 监听器）** 是服务器专用的。它做两件事：

1. `bind`：占住一个地址和端口，告诉操作系统「这个端口以后归我管」。
2. `accept`：坐在前台等着，每来一个客户端连接，就「接待」它，交给你一个可以对话的通道。

你可以把 `TcpListener` 想象成餐厅门口的迎宾员：他不负责给你上菜，只负责在门口迎客，来一位就领进来、安排一个服务员。

### TcpStream：真正用来「说话」的通道

**`TcpStream`（TCP 流）** 才是双向对话的通道。一旦连接建立，无论是服务器端（由 `accept` 返回）还是客户端（由 `connect` 得到），拿到的都是一个 `TcpStream`。你往里 `write`（写）就是发数据，从里 `read`（读）就是收数据。

关键理解：**`TcpStream` 就像一根双向水管**，两头各有一个程序，任一头写进去的字节，另一头都能按顺序读出来。

```rust
use std::net::{TcpListener, TcpStream};

// 服务器端：监听器负责接客，返回一根根 TcpStream
fn server_side() {
    let listener = TcpListener::bind("127.0.0.1:8080").unwrap();
    let (stream, peer_addr) = listener.accept().unwrap();
    // stream: 和这个客户端对话的通道
    // peer_addr: 对方的地址（谁连上来了）
    let _ = (stream, peer_addr);
}

// 客户端端：直接 connect，一步到位拿到 TcpStream
fn client_side() {
    let stream: TcpStream = TcpStream::connect("127.0.0.1:8080").unwrap();
    let _ = stream;
}
```

注意上面 `accept()` 返回的是一个二元组 `(TcpStream, SocketAddr)`：前者是对话通道，后者是「对方是谁」。这在做日志、限流时很有用。

---

## 6.4 Read / Write：流与「读写」的关系

这是本章最重要的一个观念，请慢读。

`TcpStream` 之所以能收发数据，是因为它实现了标准库 `std::io` 里的两个 trait：

- **`Read`**：提供 `read(&mut self, buf: &mut [u8]) -> io::Result<usize>`，把数据从流里读进你给的缓冲区（buffer，一块 `u8` 字节数组），返回「实际读了多少字节」。
- **`Write`**：提供 `write(&mut self, buf: &[u8]) -> io::Result<usize>` 和好用的 `write_all(...)`，把你缓冲区里的字节写进流。

> 💡 **提示**：这里藏着 Rust 一个非常漂亮的设计——**统一的 IO 抽象**。文件（`File`）、标准输入输出（`Stdin`/`Stdout`）、TCP 流（`TcpStream`）都实现了 `Read`/`Write`。也就是说，「从网络读数据」和「从文件读数据」用的是**同一套方法**。你学会了操作一个，其他都会了。

划重点，网络编程里你要牢牢记住两件反直觉的事（第 11 章会展开，这里先埋种子）：

1. **`read` 读到的字节数，不一定等于对方一次 `write` 的字节数**。TCP 是「字节流」，没有「消息边界」。对方分两次发的内容，你可能一次就读完；对方一次发的，你可能要读两次。
2. **要用 `write_all` 而不是 `write`**。`write` 可能只写进去一部分（返回的 `usize` 就是实际写入量），`write_all` 会帮你循环直到全部写完，省心。

```rust
use std::io::{Read, Write};
use std::net::TcpStream;

fn talk(mut stream: TcpStream) -> std::io::Result<()> {
    // 用 use 引入 Read/Write 后，才能在 stream 上调用 .read()/.write_all()
    stream.write_all(b"hello\n")?;      // b"..." 是字节串字面量，类型是 &[u8]

    let mut buf = [0u8; 512];           // 准备一个 512 字节的缓冲区
    let n = stream.read(&mut buf)?;     // n 是本次真正读到的字节数
    println!("收到 {} 字节：{:?}", n, &buf[..n]);
    Ok(())
}
```

> ⚠️ **坑**：`use std::io::{Read, Write};` 这行**必须写**，否则编译器会报错说「`TcpStream` 没有 `read`/`write_all` 方法」。这不是没有，而是这些方法来自 trait，trait 不在作用域里就用不了。初学者被这个坑过无数次，记住它。

---

## 6.5 UDP 类型：孤胆英雄 UdpSocket

TCP 需要两个类型搭档，UDP 只需要一个：**`UdpSocket`（UDP 套接字）**。

因为 UDP 是「无连接」的——没有「建立连接」这一步，也就没有「监听器 + 流」的分工。一个 `UdpSocket` 既能发也能收，用两个方法：

- **`send_to(buf, addr)`**：把一包数据发到指定地址。
- **`recv_from(buf)`**：收一包数据，同时告诉你「这包是谁发来的」。

```rust
use std::net::UdpSocket;

fn udp_demo() -> std::io::Result<()> {
    let socket = UdpSocket::bind("127.0.0.1:9000")?; // UDP 也要 bind 占端口
    let mut buf = [0u8; 1024];
    let (n, src) = socket.recv_from(&mut buf)?;      // 收一包，src 是发送方地址
    socket.send_to(&buf[..n], src)?;                 // 原样发回给它
    Ok(())
}
```

TCP 和 UDP 的差异我们放到第 9 章细讲，这里你只需要有个印象：**UDP 是「寄明信片」，一张一张独立寄，可能丢、可能乱序；TCP 是「打电话」，先接通、再有序可靠地聊**。

---

## 6.6 两条调用流程（文字图）

好了，认完了所有主角，我们把它们串成两条「剧情线」。这张图请你多看几遍，第 7、8、9 章的代码都是它的实例。

### TCP 服务器 vs 客户端

```text
        服务器 (Server)                       客户端 (Client)
   ──────────────────────────           ─────────────────────────
   TcpListener::bind(addr)
       占住端口，准备接客
            │
   listener.accept()  ←── 阻塞等待 ───────  TcpStream::connect(addr)
       （卡在这里，直到有人连上来）              发起连接（三次握手）
            │                                        │
   得到 (TcpStream, 对方地址)                    得到 TcpStream
            │                                        │
            └──────────── 双向对话（同一条连接） ─────┘
                     stream.read(...)  /  stream.write_all(...)
                     stream.write_all / stream.read
                                  │
                          对话结束，连接关闭
                   （drop stream 或对方断开即关闭）
```

要点解读：

- **`bind` 只有服务器做**：客户端不需要提前占端口，操作系统会临时给它分配一个。
- **`accept` 会「阻塞」**：意思是程序运行到这一行会「卡住」，一直等到有客户端连上来才继续。这个「卡住」就是所谓的**阻塞（blocking）**，是理解后面章节（尤其第 10 章）的钥匙。
- **`connect` 也可能阻塞**：客户端发起连接、等待握手完成期间，也会卡一下。
- 连接建立后，**双方地位对等**：都拿着一个 `TcpStream`，都可以读、可以写，谁先说话由你的协议决定。

### UDP：没有握手，直接收发

```text
        A 端                              B 端
   ──────────────────           ─────────────────────
   UdpSocket::bind(addrA)        UdpSocket::bind(addrB)
        │                              │
   send_to(data, addrB) ───包───▶ recv_from() 收到 data 和 addrA
   recv_from() 收到回包  ◀──包─── send_to(reply, addrA)
```

注意：UDP 没有 `accept`、没有「连接建立」，任何一端 `bind` 之后就能直接 `send_to`/`recv_from`。谁是「服务器」谁是「客户端」，只是我们约定俗成的叫法而已。

---

## 6.7 一张速查表

| 类型 | 属于谁 | 干什么 | 关键方法 |
|---|---|---|---|
| `Ipv4Addr` | 地址 | 表示一个 IPv4 | `new`、`LOCALHOST` |
| `IpAddr` | 地址 | V4/V6 统一表示 | `is_loopback` |
| `SocketAddr` | 地址 | IP + 端口 | `ip()`、`port()`、`parse` |
| `TcpListener` | TCP·服务器 | 监听、接客 | `bind`、`accept`、`incoming` |
| `TcpStream` | TCP·双方 | 双向字节流 | `connect`、`read`、`write_all` |
| `UdpSocket` | UDP·双方 | 收发数据报 | `bind`、`send_to`、`recv_from` |

> 🔬 **动手试试**：新建一个项目 `cargo new netdemo`，把本章 6.2 里 `SocketAddr` 的例子拷进 `main.rs`，`cargo run` 跑一下，把打印的 IP 和端口看清楚。再试着把 `"127.0.0.1:8080"` 改成一个错误字符串（比如去掉 `:8080`），观察 `unwrap()` 时程序是怎么 panic 的、报错信息长什么样。这能帮你对「地址解析」和「unwrap 的危险」建立第一手感觉。

---

## 小结

- `std::net` 用**纯标准库**就能写出完整的同步网络程序，本部分不需要任何第三方 crate、不用 async。
- 地址三兄弟：`Ipv4Addr`（一个 IP）→ `IpAddr`（V4/V6 统一）→ `SocketAddr`（IP + 端口，完整门牌）。字符串 `"127.0.0.1:8080"` 能直接 `parse` 或喂给 `bind`/`connect`，靠的是 `ToSocketAddrs`。
- TCP 用**两个搭档**：`TcpListener` 负责 `bind` + `accept`（接客），`TcpStream` 是双向对话通道。
- UDP 用**一个** `UdpSocket`，靠 `send_to`/`recv_from` 无连接地收发。
- `TcpStream` 能读能写，是因为它实现了 `std::io` 的 `Read`/`Write` trait——**用之前记得 `use std::io::{Read, Write};`**。TCP 是「字节流」，`read` 到的字节数不保证等于对方一次 `write` 的量，写数据优先用 `write_all`。
- 两条主流程要刻进脑子：服务器 `bind → accept → read/write`；客户端 `connect → read/write`。

下一章，我们就用这张地图动手盖第一栋房子——一个能真正跑起来、用 `nc` 就能连上说话的 **TCP Echo（回声）服务器**。
