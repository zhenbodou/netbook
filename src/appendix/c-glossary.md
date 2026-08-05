# 附录 C 术语表

全书关键术语的中英文对照与通俗解释，按**汉语拼音**排序，方便回查。带 → 的表示可参见相关词条。

> 💡 **提示**：术语后括注的是标准英文写法，读英文文档、搜 crate 时用英文更容易命中。

## B

**背压（Backpressure）**
当下游处理不过来时，反向「顶住」上游、让它慢下来或暂停生产的机制。避免数据在内存里无限堆积把服务撑爆。有界通道（bounded channel）、`Sink` 的 `poll_ready` 都是背压的体现。→ 通道、Sink

## C

**C10K（C10K problem）**
「单机同时处理一万个并发连接」这一经典难题的代号。促成了 `epoll`/`kqueue` 等事件驱动模型取代「一连接一线程」。→ epoll/kqueue

**长度前缀（Length Prefix）**
分帧的一种做法：在每条消息前面先写上「本条消息有多少字节」，接收方先读长度、再按长度读取完整负载。是解决粘包最常用的手段。→ 分帧、粘包/拆包

**Codec（Codec，编解码器）**
Coder/Decoder 的合称，负责在「字节流」和「结构化消息」之间来回转换。Tokio 中通过实现 `Encoder`/`Decoder` trait（配合 `Framed`）把分帧逻辑封装成一个 Codec。→ 分帧、Stream/Sink

**CA（Certificate Authority，证书颁发机构）**
受信任的第三方，负责给服务器证书签名。客户端内置了一批受信任 CA，凭此判断「对面的证书是不是可信的」。→ TLS、证书

**长连接 / 短连接（Persistent / Short-lived Connection）**
短连接：一次请求响应后就关闭；长连接：一条连接上持续收发多条消息（需要分帧和心跳配合）。→ 分帧、心跳

## D

**大端 / 小端（Big-endian / Little-endian）** → 字节序

**端口（Port）**
16 位数字（0–65535），标识同一台主机上的不同网络服务。IP 定位「哪台机器」，端口定位「机器上的哪个程序」。1024 以下为知名端口，通常需要特权才能绑定。→ Socket

## F

**反序列化（Deserialization）** → 序列化/反序列化

**反向代理（Reverse Proxy）**
架在服务器前面、代替真实服务器接收客户端请求再转发到后端的中间层。用于负载均衡、TLS 终结、缓存、隐藏后端拓扑。Nginx 是典型代表。→ 负载均衡

**分帧（Framing）**
在连续的 TCP 字节流里划出「一条消息从哪开始、到哪结束」的过程。常见方案：长度前缀、分隔符、固定长度。→ 长度前缀、粘包/拆包、Codec

**负载均衡（Load Balancing）**
把请求分摊到多台后端服务器上的策略（轮询、最少连接、一致性哈希等），提升整体吞吐与可用性。→ 反向代理、吞吐量/延迟

**Future（Future）**
表示「一个尚未完成、将来会产出结果的异步计算」。Future 本身是惰性的，必须被运行时轮询（poll）推动才会前进。→ async/await、运行时

## H

**后端（Backend）**
反向代理/负载均衡背后真正处理业务的服务器。→ 反向代理

## J

**降级 / 优雅关闭（Graceful Shutdown，优雅关闭）**
收到停止信号后，不粗暴断开，而是「停止接收新连接、处理完在途请求、释放资源」后再退出。常配合 `CancellationToken`、`broadcast` 通道实现。→ 通道、Tokio

## K

**kqueue** → epoll/kqueue

## L

**零拷贝（Zero-copy）**
在收发数据时尽量避免把数据在内存里反复复制，直接传递缓冲区的引用/所有权。`bytes` 的 `Bytes` 通过引用计数共享底层内存实现零拷贝切分，`sendfile` 是操作系统级的零拷贝。→ Codec

## M

**MessagePack（MessagePack）**
一种紧凑的二进制序列化格式，可看作「二进制版 JSON」，跨语言、体积小。Rust 用 `rmp-serde`。→ 序列化/反序列化

## N

**Nagle 算法（Nagle's Algorithm）**
TCP 的一项优化：把多个小包攒一攒再一起发，减少小包数量。但会增加延迟。对延迟敏感的交互式服务常关闭它（设置 `TCP_NODELAY`）。→ 吞吐量/延迟

## P

**粘包 / 拆包（Sticky Packet / Packet Fragmentation）**
因为 TCP 是**字节流**、不保留消息边界，接收方一次 `read` 可能读到「多条消息粘在一起」（粘包）或「一条消息只到一半」（拆包）。必须靠分帧解决。→ 分帧、长度前缀

**Port** → 端口

## Q

**QUIC（QUIC）**
基于 UDP 的新一代传输协议，内建加密、多路复用、抗丢包、连接迁移，是 HTTP/3 的底座。Rust 用 `quinn`。→ UDP、TLS

**切片 / 缓冲区（Buffer）**
存放待收发字节的一段内存。`bytes` 的 `BytesMut`/`Bytes` 是网络编程里最常用的缓冲区类型。→ 零拷贝

## R

**任务（Task）**
运行时中被独立调度的异步执行单元，可类比「轻量级线程」（绿色线程）。Tokio 用 `tokio::spawn` 创建任务，成千上万个任务可跑在少数几个 OS 线程上。→ Tokio、运行时

**Runtime** → 运行时/执行器

## S

**Socket（Socket，套接字）**
操作系统提供的网络通信端点抽象，是应用程序收发网络数据的「接口」。一个 TCP 连接由「源 IP+源端口」和「目的 IP+目的端口」四元组唯一确定。→ 端口、TCP、UDP

**Stream / Sink（Stream / Sink）**
`Stream` 是「异步版迭代器」，能不断异步产出一串值；`Sink` 是「异步版消费端」，能不断异步接收值。收数据用 `Stream`，发数据用 `Sink`，`Framed` 同时实现二者。→ Future、Codec、背压

**序列化 / 反序列化（Serialization / Deserialization）**
序列化：把内存里的数据结构转成可传输/存储的字节序列；反序列化：反过来还原。Rust 生态用 `serde` 框架 + 具体格式（`serde_json`、`bincode` 等）。→ MessagePack

**三次握手（Three-way Handshake）**
TCP 建立连接的过程：客户端 SYN → 服务器 SYN-ACK → 客户端 ACK，三步确认双方收发能力后连接建立。→ TCP

## T

**TCP（Transmission Control Protocol，传输控制协议）**
面向连接、可靠、有序的字节流协议。保证数据不丢、不乱序，但**不保留消息边界**（所以需要分帧）。→ 分帧、三次握手、UDP

**TLS（Transport Layer Security，传输层安全协议）**
在 TCP 之上提供加密、完整性和身份认证的协议（HTTPS 里的 S）。Rust 用 `rustls`。→ 证书、CA

**TLV（Type-Length-Value，类型-长度-值）**
一种通用的消息编码结构：先一个字段说「类型」，再一个说「长度」，最后是对应长度的「值」。便于扩展和解析。→ 长度前缀、分帧

**Tokio（Tokio）**
Rust 生态最主流的异步运行时，提供任务调度、异步网络 I/O、定时器、同步原语等。本书第四部分核心。→ 运行时、任务

**通道（Channel，通道）**
在异步任务之间安全传递消息的管道。Tokio 提供三类：

| 类型 | 特点 | 典型用途 |
|---|---|---|
| `mpsc` | 多生产者、单消费者 | 多个任务汇报给一个处理者 |
| `oneshot` | 一次性、单值 | 请求-响应式返回一个结果 |
| `broadcast` | 多生产者、多消费者，广播 | 通知所有订阅者（如关闭信号） |

→ 背压、优雅关闭

**吞吐量 / 延迟（Throughput / Latency）**
吞吐量：单位时间能处理多少请求/字节（越大越好）；延迟：单个请求从发出到收到响应的耗时（越小越好）。二者常需权衡，如 Nagle 算法提升吞吐却增加延迟。→ Nagle 算法

**traceroute / ping** 见 [附录 B](./b-debug-tools.md)。

## U

**UDP（User Datagram Protocol，用户数据报协议）**
无连接、不保证可靠和顺序的数据报协议。开销小、延迟低，天然保留消息边界（一个数据报就是一条消息）。适合实时音视频、游戏、DNS。→ TCP、Socket

## X

**心跳（Heartbeat）**
长连接上周期性发送的小消息，用于确认对端存活、维持连接、及时发现掉线。常与超时机制配合。→ 长连接、优雅关闭

**序列化** 见 S 段「序列化/反序列化」。

## Y

**异步（async/await，异步/等待）**
`async` 把一个函数/代码块变成返回 `Future` 的异步计算；`await` 在等待某个 Future 完成时**让出**当前线程去干别的，而不是阻塞。是 Rust 写高并发网络程序的基础语法。→ Future、运行时

**epoll / kqueue（epoll / kqueue）**
操作系统提供的高效 I/O 事件通知机制：Linux 是 `epoll`，macOS/BSD 是 `kqueue`，Windows 对应 IOCP。让单线程能同时高效监视成千上万个 socket，是 Tokio 等运行时的底层基石。→ C10K、运行时

**运行时 / 执行器（Runtime / Executor，运行时/执行器）**
驱动 Future 前进的引擎。执行器负责不断轮询（poll）就绪的任务，运行时在此之上还整合了 I/O 事件循环（`epoll`/`kqueue`）、定时器等。Rust 标准库**不自带**运行时，需引入 Tokio 等。→ Future、Tokio、任务

**优雅关闭** 见 J 段「优雅关闭」。

## Z

**证书（Certificate，数字证书）**
包含服务器公钥和身份信息、由 CA 签名的文件（常见 PEM 格式）。TLS 握手时服务器出示证书，客户端据此验证身份并协商加密。Rust 用 `rustls-pemfile` 读取。→ TLS、CA

**执行器** 见 Y 段「运行时/执行器」。

**字节序（Endianness，字节序）**
多字节数值在内存/网络中的字节排列顺序：

| 术语 | 说明 |
|---|---|
| 大端（Big-endian） | 高位字节在前。**网络字节序**就是大端 |
| 小端（Little-endian） | 低位字节在前。x86/ARM 主机内存多为小端 |

跨机器传数值时约定统一字节序（通常大端），收发两端才不会读错。→ 分帧、序列化/反序列化

**IP（Internet Protocol，网际协议）**
负责在网络中给主机编址（IP 地址）并路由数据包的协议。分 IPv4（如 `127.0.0.1`）和 IPv6（如 `::1`）。TCP/UDP 都跑在 IP 之上。→ TCP、UDP、端口

**零拷贝** 见 L 段「零拷贝」。
