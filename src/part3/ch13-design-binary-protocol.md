# 第 13 章 设计属于你自己的二进制协议

**本章解决什么问题？**

[第 12 章](ch12-framing.md)我们用「长度前缀」解决了消息边界问题，能可靠地收发一帧一帧的字节了。但那「一帧」还是一坨没有身份的裸字节——接收端只知道「有 N 个字节」，却不知道：

- 这是不是我认识的协议？会不会是别的程序连错了端口发来的乱码？
- 这是哪个版本？万一以后协议升级了怎么办？
- 这是一条什么消息？登录请求？心跳？聊天内容？

这一章，我们就把光秃秃的长度前缀，**升级成一个真正的二进制协议（binary protocol）**：设计一个带魔数、版本、类型、长度的报文格式，手写它的编码和解码，并讨论字节序、对齐、版本演进、长度限制这些真实世界里绕不开的工程问题。

学完这章，你就能设计并实现一个属于自己的、麻雀虽小五脏俱全的应用层协议了。

## 什么是「协议」？先约定一张报文格式表

**协议（protocol）**，说白了就是**通信双方事先约定好的一套规矩**：字节应该怎么排列、每一段是什么含义。只要收发双方都遵守同一张「格式表」，就能互相理解。

我们来设计一个消息头（header）加负载（payload）的格式。约定每条消息由一个**固定 8 字节的头部**和一段**变长的负载**组成：

```text
 0        1        2        3        4        5        6        7        8
 +--------+--------+--------+--------+--------+--------+--------+--------+
 |     magic       | version|  type  |             length                |
 +--------+--------+--------+--------+--------+--------+--------+--------+
 |                        payload (length 字节) ...                       |
 +-----------------------------------------------------------------------+
```

各字段含义：

| 字段 | 大小 | 类型 | 作用 |
| --- | --- | --- | --- |
| `magic` | 2 字节 | `u16` | **魔数**，一个固定的标志值。用来快速识别「这是不是我的协议」，也能挡掉连错端口的乱七八糟数据 |
| `version` | 1 字节 | `u8` | **版本号**，协议演进时用来区分新旧格式 |
| `type` | 1 字节 | `u8` | **消息类型**，区分这是登录、心跳还是聊天等 |
| `length` | 4 字节 | `u32` | **负载长度**，说明后面 `payload` 有多少字节（这就是第 12 章的长度前缀，被吸收进了头部） |
| `payload` | `length` 字节 | 字节序列 | **负载**，真正的消息内容 |

> 💡 **提示**：**魔数（magic number）**是协议设计里一个非常实用的小技巧。它一般是一个不太可能碰巧出现的固定值（比如 `0x5254` 是字母 `RT` 的 ASCII）。接收端一读到头两个字节不是魔数，立刻就能判定「这不是我的协议」，直接拒绝，不用继续白费力气解析。很多文件格式也用魔数，比如 PNG 文件开头永远是 `\x89PNG`。

## 用 `enum` 表达消息类型

`type` 字段在网络上是一个 `u8`，但在 Rust 代码里，我们绝不想到处写 `0`、`1`、`2` 这种**魔法数字（magic number，此处指含义不明的字面量）**。用 `enum` 给它们起个名字，代码可读性和安全性都会大幅提升。

```rust
/// 消息类型。用 #[repr(u8)] 明确它在内存/网络上就是一个 u8。
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[repr(u8)]
pub enum MessageType {
    Login = 0,
    Logout = 1,
    Heartbeat = 2,
    Chat = 3,
}

impl MessageType {
    /// 编码：枚举 -> u8
    fn to_u8(self) -> u8 {
        self as u8
    }

    /// 解码：u8 -> 枚举。收到未知类型时返回 None，方便上层拒绝。
    fn from_u8(v: u8) -> Option<Self> {
        match v {
            0 => Some(MessageType::Login),
            1 => Some(MessageType::Logout),
            2 => Some(MessageType::Heartbeat),
            3 => Some(MessageType::Chat),
            _ => None,
        }
    }
}
```

注意 `from_u8` 返回的是 `Option`：网络上的字节来自「外部世界」，什么牛鬼蛇神都可能出现，收到一个我们不认识的类型值时，要能优雅地拒绝，而不是让程序崩溃。**永远不要信任来自网络的数据**——这是协议解析的第一原则。

## 定义消息结构体

把头部字段和负载合成一个结构体：

```rust
/// 协议魔数：ASCII 的 "RT"（Rust TCP），随便挑的固定值。
const MAGIC: u16 = 0x5254;
/// 当前协议版本。
const VERSION: u8 = 1;
/// 负载最大长度，防止恶意超大包。
const MAX_PAYLOAD_LEN: u32 = 16 * 1024 * 1024; // 16 MiB

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Message {
    pub msg_type: MessageType,
    pub payload: Vec<u8>,
}
```

`magic`、`version`、`length` 这几个字段我们没放进结构体——`magic` 和 `version` 是编码时自动填、解码时自动校验的常量，`length` 可以从 `payload.len()` 算出来。让业务代码只关心真正有意义的 `msg_type` 和 `payload`，是个好习惯。

## 字节序：统一用大端

在动手编码前，必须先定一条铁律：**多字节的数字，字节序（byte order / endianness）到底怎么排？**

一个 `u32`（比如 `length`）占 4 个字节，这 4 个字节在内存里有两种排法：

- **大端（big-endian）**：高位字节在前。数字 `0x01020304` 存成 `01 02 03 04`。
- **小端（little-endian）**：低位字节在前。同一个数字存成 `04 03 02 01`。

不同 CPU 架构默认的字节序不一样（x86 是小端，很多网络设备是大端）。如果发送方按小端写、接收方按大端读，`length` 就会被解析成一个完全不同的天文数字，协议直接崩盘。

所以**协议必须明确规定一种字节序，双方无条件遵守**。网络世界的惯例是用大端，大端也因此被称为**网络字节序（network byte order）**。我们就跟随惯例，**统一用大端**。

Rust 的整数类型自带了转换方法，用起来非常省心：

- 编码：`to_be_bytes()` —— be 就是 big-endian，把数字转成大端字节数组。
- 解码：`from_be_bytes()` —— 从大端字节数组还原出数字。

> ⚠️ **坑**：字节序不统一是跨平台/跨语言通信最隐蔽的 bug 之一。本机自己跟自己通信时字节序当然一致，测试永远通过；一旦对接不同架构的机器或用别的语言写的客户端，就可能出现「数字对不上」的诡异问题。**任何时候读写多字节数字，都显式用 `to_be_bytes` / `from_be_bytes`，绝不依赖平台默认。**

## 手写编码：`Message` -> `Vec<u8>`

编码就是**按格式表的顺序，把各字段依次拼进一个字节数组**。

```rust
impl Message {
    /// 把消息编码成一段字节，可直接写入 TcpStream。
    pub fn encode(&self) -> Vec<u8> {
        let payload_len = self.payload.len() as u32;

        // 预分配：8 字节头部 + 负载
        let mut buf = Vec::with_capacity(8 + self.payload.len());

        buf.extend_from_slice(&MAGIC.to_be_bytes());          // [0..2] magic
        buf.push(VERSION);                                    // [2]    version
        buf.push(self.msg_type.to_u8());                      // [3]    type
        buf.extend_from_slice(&payload_len.to_be_bytes());    // [4..8] length
        buf.extend_from_slice(&self.payload);                 // [8..]  payload

        buf
    }
}
```

逐行对照格式表，字段一个不落、顺序一模一样。`to_be_bytes()` 保证所有多字节数字都按大端排列。`u16` 转出来是 2 字节，`u32` 转出来是 4 字节，`u8` 直接 `push`。

## 手写解码：`&[u8]` -> `Message`

解码是编码的逆过程，但要**多做很多校验**——因为字节来自网络，不可信。

```rust
use std::io;

impl Message {
    /// 从一段完整的字节里解析出消息。
    /// 注意：这里假设 buf 已经是「一整帧」——长度已由分帧层保证。
    pub fn decode(buf: &[u8]) -> io::Result<Message> {
        // 1. 长度起码要够一个头部
        if buf.len() < 8 {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                "数据不足 8 字节，头部不完整",
            ));
        }

        // 2. 校验魔数：不是自己人，直接拒绝
        //    try_into() 把长度不定的切片转成定长数组 [u8; 2]
        let magic = u16::from_be_bytes(buf[0..2].try_into().unwrap());
        if magic != MAGIC {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                "魔数不匹配，不是本协议的数据",
            ));
        }

        // 3. 校验版本
        let version = buf[2];
        if version != VERSION {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                format!("不支持的版本号：{version}"),
            ));
        }

        // 4. 解析消息类型，未知类型拒绝
        let msg_type = MessageType::from_u8(buf[3]).ok_or_else(|| {
            io::Error::new(io::ErrorKind::InvalidData, "未知消息类型")
        })?;

        // 5. 解析负载长度
        let length = u32::from_be_bytes(buf[4..8].try_into().unwrap());
        if length > MAX_PAYLOAD_LEN {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                "负载长度超过上限",
            ));
        }

        // 6. 校验实际字节数和声明的 length 是否吻合
        if buf.len() != 8 + length as usize {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                "实际长度与 length 字段不符",
            ));
        }

        // 7. 切出负载
        let payload = buf[8..].to_vec();

        Ok(Message { msg_type, payload })
    }
}
```

数一数，解码里做了整整 **6 道校验**：长度够不够、魔数对不对、版本认不认识、类型合不合法、长度超没超限、声明长度和实际字节吻不吻合。这些校验一个都不多余——它们是协议面对恶意或错误输入时的**免疫系统**。`decode` 里那一堆 `?` 和错误返回，正是「不信任网络数据」原则的具体体现。

> 💡 **提示**：`buf[0..2].try_into().unwrap()` 这个写法很常见：`from_be_bytes` 要的是定长数组 `[u8; N]`，而切片是变长的，`try_into()` 负责把切片转成定长数组。因为前面已经用 `buf.len() < 8` 保证了长度足够，这里的 `unwrap()` 不会 panic。

## 把协议接到分帧层：完整收发

`decode` 假设「拿到的已经是一整帧」。而「怎么从字节流里切出一整帧」，正是第 12 章解决的事。好在我们的头部里已经内置了 `length` 字段，本身就是长度前缀——所以**分帧和协议是浑然一体的**。

收一条完整消息的流程是：**先读满 8 字节头部，从中拿到 `length`，再读满 `length` 字节负载，最后把整块交给 `decode`。**

```rust
use std::io::{self, Read, Write};
use std::net::TcpStream;

/// 发送一条消息。
pub fn send(stream: &mut TcpStream, msg: &Message) -> io::Result<()> {
    let bytes = msg.encode();
    stream.write_all(&bytes)?;
    stream.flush()
}

/// 接收一条消息：先读头部拿到长度，再读负载。
pub fn recv(stream: &mut TcpStream) -> io::Result<Message> {
    // 1. 读满 8 字节头部
    let mut header = [0u8; 8];
    stream.read_exact(&mut header)?;

    // 先偷看一眼 length，好知道负载有多长
    let length = u32::from_be_bytes(header[4..8].try_into().unwrap());
    if length > MAX_PAYLOAD_LEN {
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            "负载长度超过上限",
        ));
    }

    // 2. 读满负载
    let mut payload = vec![0u8; length as usize];
    stream.read_exact(&mut payload)?;

    // 3. 把头部和负载拼回完整一帧，交给 decode 做全部校验
    let mut full = Vec::with_capacity(8 + payload.len());
    full.extend_from_slice(&header);
    full.extend_from_slice(&payload);
    Message::decode(&full)
}
```

注意，即便 `recv` 里已经先看了一眼 `length`（这是必须的，否则不知道读多少负载），我们最后仍然把完整字节交给 `decode` 做全套校验——**校验逻辑集中在一处，不重复、不遗漏**。

> 🔬 **动手试试**：写一个 demo，客户端连上后依次 `send` 三条不同类型的消息（比如一条 `Login`、一条 `Heartbeat`、一条内容含换行的 `Chat`），服务器端循环 `recv` 并打印 `msg_type` 和 `payload`。验证：三条消息类型、内容都对得上，边界正确。再故意把客户端的 `MAGIC` 改成别的值，观察服务器端 `recv` 报出「魔数不匹配」——你的协议免疫系统生效了。

## 真实世界的设计考量

一个玩具协议和一个能用于生产的协议，差距往往就在下面这些细节里。

### 字段对齐（alignment）

我们的头部字段顺序是 `magic(2) + version(1) + type(1) + length(4)`。为什么这么排？一个考虑是**对齐**：把 4 字节的 `length` 放在偏移量 4 的位置（4 的倍数），2 字节的 `magic` 放在偏移 0，某些平台上按自然边界对齐读写会更快、更稳。虽然我们是逐字节手工拼装、对齐影响不大，但**从小养成让字段落在整齐边界上的习惯**，将来用到内存映射、零拷贝时会省很多麻烦。

### 最大长度限制，防止恶意超大包

`MAX_PAYLOAD_LEN` 这道检查，前面反复出现，因为它太重要了。`length` 是 `u32`，理论上能声称有 40 亿字节。如果没有上限，攻击者只要发一个头部、把 `length` 填成 `0xFFFFFFFF`，你的 `vec![0u8; length as usize]` 就会试图分配 4 GB 内存，瞬间把服务器拖垮。这类攻击叫**拒绝服务（DoS，Denial of Service）**。**任何长度前缀协议，都必须给长度设一个合理上限。**

### 向后兼容与版本演进

协议一旦上线，就很难要求所有客户端同时升级。`version` 字段就是为这一天准备的：

- 当你需要新增字段、修改格式时，把 `VERSION` 加到 `2`；
- 服务器同时认识 v1 和 v2，根据 `version` 字段分别用不同逻辑解析，老客户端照常用 v1，新客户端用 v2。

设计新版本时的黄金法则是：**只增不改、只加不删**。尽量以「在末尾追加新字段」的方式扩展，别去改动老字段的含义和位置，这样老代码即便读到新报文，也能正确解析它认识的那部分。魔数 + 版本号这对组合，是协议能够平滑演进的护身符。

### TLV：更灵活的扩展方式

当消息内部还想装多个可选的小字段时，业界常用一种叫 **TLV（Type-Length-Value，类型-长度-值）** 的编码方式。它的思路是：**每个字段都自带「我是什么类型、我有多长、我的值是什么」这三样信息。**

```text
+--------+--------+------------------+
|  Type  | Length |   Value (Length) |
+--------+--------+------------------+
```

你有没有觉得眼熟？我们整个消息头里的 `type + length + payload`，其实就是一个 TLV！TLV 的妙处在于**扩展性极强**：接收端遇到不认识的 `Type`，可以靠 `Length` 直接跳过这个字段（「我不认识你，但我知道你有多长，那我略过就好」），完全不影响解析后面的内容。TLS、许多路由协议、二进制序列化格式，内部都大量使用 TLV。理解了长度前缀，你就已经理解了 TLV 的一半。

> 💡 **提示**：一个记忆锚点——**长度前缀是 TLV 的核心，TLV 是可扩展协议的核心**。「先告诉你有多长，再给你内容」这个简单思想，从单条消息的分帧，一路贯穿到复杂协议的字段编码，无处不在。

## 小结

这一章我们从零设计并实现了一个真正的二进制协议：

- **协议就是双方约定好的报文格式表。** 我们设计了 `[magic:2][version:1][type:1][length:4][payload]` 这个 8 字节头部加变长负载的格式。
- 各字段各司其职：**魔数**识别协议、挡乱码；**版本**支撑演进；**类型**（用 `enum MessageType` 表达）区分消息；**长度**充当长度前缀完成分帧。
- **编码**用 `to_be_bytes` 按顺序拼字节，**解码**用 `from_be_bytes` + 切片还原，并做足**魔数、版本、类型、长度**等多道校验——**永远不信任来自网络的数据**。
- 字节序**统一用大端（网络字节序）**，读写多字节数字一律显式 `to_be_bytes` / `from_be_bytes`。
- 工程考量：字段**对齐**、**最大长度限制**防 DoS、靠**版本号 + 只增不改**实现向后兼容、用 **TLV** 灵活扩展。

到这里，你已经能亲手设计和实现二进制协议了。但你可能也感受到了：手写 `encode` / `decode`、数偏移量、切切片、一道道校验……**又繁琐又容易出错**，偏移量算错一个字节，整个协议就乱套。

有没有更优雅的办法？当然有。接下来的三章会逐步给你「减负」：

- [第 14 章](ch14-bytes-crate.md)用 `bytes` crate，让读写字节缓冲区变得清爽（比如 `get_u32`、`put_u16` 直接搞定字节序，告别手动数偏移）；
- 第 15 章用 `nom` 这个解析器组合子（parser combinator）库，把解码写得声明式又健壮；
- 第 16 章用 `serde` 让结构体和字节之间的转换近乎「自动」。

先掌握了本章手写的原理，再用工具，你才知道工具替你做了什么、省了什么。我们下一章见。
