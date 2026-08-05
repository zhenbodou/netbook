# 第 14 章 用 bytes 高效操作缓冲区

> **本章解决什么问题**：第 13 章我们手写了一个二进制协议，用的是 `Vec<u8>` 加上一堆手动的下标计算和 `to_be_bytes()`。能跑，但写起来提心吊胆——多切一位、少加一位、大小端搞反，全是 bug。这一章我们请出专业选手 `bytes` crate，让「拼字节」和「拆字节」这件事变得清爽又安全。
>
> **读完你能干什么**：你会用 `BytesMut` 像「写日记」一样往缓冲区里追加数据，用 `Bytes` 做**廉价克隆、零拷贝共享**的只读字节；你会用 `Buf`/`BufMut` 这两个 trait 的 `put_u16`/`get_u32` 等方法自动搞定大端序，再也不用手写 `to_be_bytes`。最后我们用 `bytes` 把第 13 章的编解码重写一遍，对比之下高下立判。

上一章的协议格式我们再抄一遍，后面几章都围着它转：

```text
[magic:2][version:1][type:1][length:4][payload:length]
```

---

## 14.1 手动 `Vec<u8>` + 索引，到底哪里痛？

先回忆一下第 13 章「手动挡」的解码是什么感觉。假设我们收到一段字节，要把协议头拆出来：

```rust
fn decode_manual(buf: &[u8]) -> (u16, u8, u8, u32) {
    let magic = u16::from_be_bytes([buf[0], buf[1]]);
    let version = buf[2];
    let msg_type = buf[3];
    let length = u32::from_be_bytes([buf[4], buf[5], buf[6], buf[7]]);
    (magic, version, msg_type, length)
}
```

看着还行？但它藏着一堆隐患：

- **下标是「手算」的**：`magic` 占 2 字节，所以 `version` 从 `buf[2]` 开始，`length` 从 `buf[4]` 开始……只要哪个字段改了宽度，后面所有下标全得重算，改一个忘一个就出错。
- **越界就 panic**：如果 `buf` 只收到了 5 个字节（网络数据是分片到达的，这太常见了），`buf[7]` 直接把程序打崩。
- **大小端要自己盯**：`from_be_bytes` 里数组元素的顺序、用 `be` 还是 `le`，全靠脑子记。
- **编码更啰嗦**：拼一个包要 `extend_from_slice`、`push`、再把 `u32` 拆成 4 个字节手动塞进去。

问题的本质是：`Vec<u8>` 只知道「一堆字节」，它不懂「我读到哪了」「我该往哪写」。这些「游标」信息全在你脑子里，一走神就翻车。

`bytes` crate 的核心思想就是：**把「游标」这件事交给类型自己管**。

> 📦 **依赖**：本章只需要一个：
>
> ```toml
> [dependencies]
> bytes = "1"
> ```

---

## 14.2 三个主角：`Bytes`、`BytesMut`、`Buf`/`BufMut`

`bytes` 库你只要先记住三样东西：

| 名字 | 是什么 | 一句话记忆 |
| --- | --- | --- |
| `BytesMut` | 可变的字节缓冲区 | 用来**攒数据、往里写**（编码时用） |
| `Bytes` | 只读的字节切片 | 用来**传递、共享、廉价克隆**（编码完发出去用） |
| `Buf` / `BufMut` | 两个 trait（能力） | 给缓冲区加上 `get_u16`/`put_u32` 这些**带游标**的读写方法 |

- `BufMut` 提供**写**的能力：`put_u8`、`put_u16`、`put_u32`、`put_slice`……每写一个，内部「写游标」自动往后挪。
- `Buf` 提供**读**的能力：`get_u8`、`get_u16`、`get_u32`……每读一个，内部「读游标」自动往后挪；还有 `advance`（跳过 n 字节）、`remaining`（还剩多少没读）。

而且这些 `put_u16`/`get_u32` **默认就是大端序（big-endian，网络字节序）**——正好是网络协议要的顺序，你什么都不用操心。

> 💡 **提示**：想用小端序也有对应方法，比如 `put_u16_le`/`get_u16_le`。但网络协议约定俗成用大端，所以带 `_le` 后缀的基本用不上。「不带后缀 = 大端 = 网络序」，记住这条就够了。

---

## 14.3 `BytesMut`：像写日记一样拼一个包

先看编码。把第 13 章那个「手动塞字节」的过程，换成 `BytesMut`：

```rust
use bytes::{BufMut, BytesMut};

const MAGIC: u16 = 0xCAFE;
const VERSION: u8 = 1;

fn encode(msg_type: u8, payload: &[u8]) -> BytesMut {
    // with_capacity：预估大小，一次分配好，避免反复扩容
    let mut buf = BytesMut::with_capacity(8 + payload.len());

    buf.put_u16(MAGIC);                 // [magic:2]  自动大端
    buf.put_u8(VERSION);                // [version:1]
    buf.put_u8(msg_type);               // [type:1]
    buf.put_u32(payload.len() as u32);  // [length:4] 自动大端
    buf.put_slice(payload);             // [payload]

    buf
}
```

对比第 13 章的手动版本，好处一目了然：

- **没有一个下标**。你只管按顺序 `put`，游标自己走。字段增删、调换顺序，改这几行就行，不用重算任何偏移。
- **大端自动**。`put_u16(MAGIC)` 内部就是大端写入，`to_be_bytes` 消失了。
- **读起来就是协议本身**。代码从上到下念一遍，正好就是 `[magic][version][type][length][payload]`，自带文档效果。

> 💡 **提示**：`with_capacity` 只是「预约」容量，不够了 `BytesMut` 会自动扩容，所以估小了也不会出错，只是可能多几次内存分配。估得准一点，性能更好。

---

## 14.4 `Buf`：像撕日历一样拆一个包

再看解码。`&[u8]` 本身就实现了 `Buf`，所以我们可以直接在切片上用 `get_*` 方法。注意 `get_*` 会**消耗**输入，所以要传一个可变引用：

```rust
use bytes::Buf;

#[derive(Debug)]
struct Frame {
    msg_type: u8,
    payload: Vec<u8>,
}

fn decode(mut buf: &[u8]) -> Frame {
    let magic = buf.get_u16();          // 读 2 字节，游标 +2
    assert_eq!(magic, MAGIC, "magic 不对，不是我们的协议");
    let _version = buf.get_u8();        // 游标 +1
    let msg_type = buf.get_u8();        // 游标 +1
    let length = buf.get_u32() as usize;// 游标 +4

    let payload = buf.copy_to_bytes(length).to_vec(); // 读 length 字节
    Frame { msg_type, payload }
}
```

这里的关键是：**我们从头到尾没写一个下标**。`get_u16` 读完，游标自动停在 version 的位置；`get_u8` 再读，又自动往后。`copy_to_bytes(length)` 则一口气取出 payload 那一段。

> ⚠️ **坑**：`get_*` 系列方法在**数据不够时会直接 panic**！比如你 `get_u32()` 但缓冲区里只剩 2 个字节，程序当场崩溃。所以在真实网络代码里，读之前一定要用 `remaining()` 检查：

```rust
use bytes::Buf;

fn try_decode(mut buf: &[u8]) -> Option<Frame> {
    // 先确认头 8 字节到齐了
    if buf.remaining() < 8 {
        return None; // 数据还没收够，等下次再来
    }

    let magic = buf.get_u16();
    if magic != MAGIC {
        return None; // 或者返回错误
    }
    let _version = buf.get_u8();
    let msg_type = buf.get_u8();
    let length = buf.get_u32() as usize;

    // 再确认 payload 也到齐了
    if buf.remaining() < length {
        return None; // 头读了但身子没来全，还得等
    }

    let payload = buf.copy_to_bytes(length).to_vec();
    Some(Frame { msg_type, payload })
}
```

这个「先看够不够，再决定读不读」的模式，正是处理 TCP **粘包/半包**（第 11、12 章）的标准姿势。下一章我们会看到 `nom` 用更优雅的方式表达同一件事。

> 🔬 **动手试试**：把上面的 `encode` 和 `try_decode` 放进一个 `cargo new` 出来的项目，在 `main` 里 `let bytes = encode(7, b"hello");` 然后 `try_decode(&bytes)`，打印结果。再试着**只传前 5 个字节** `try_decode(&bytes[..5])`，确认它返回 `None` 而不是崩溃——这就是 `remaining()` 检查在保护你。

---

## 14.5 `Bytes`：网络编程里的「零拷贝共享」

到这里 `BytesMut`/`Buf` 已经让编解码清爽了不少。但 `bytes` 还有一张王牌，专门为网络编程而生：`Bytes`。

`Bytes` 是一段**只读**的字节。它最大的特点是：**克隆（`clone`）极其廉价，而且是零拷贝的**。

普通的 `Vec<u8>`，你 `clone()` 一下，会把底层所有字节**完整复制一份**——1 MB 的数据克隆一次就多占 1 MB 内存、多花一次复制的时间。而 `Bytes` 的克隆只是**把底层内存的引用计数 +1**，两个 `Bytes` 指向同一块内存，谁都不复制字节。

```rust
use bytes::Bytes;

let data = Bytes::from(vec![0u8; 1024 * 1024]); // 1 MB
let a = data.clone(); // 不复制 1 MB！只是引用计数 +1
let b = data.clone(); // 还是不复制
// data、a、b 三个「句柄」共享同一块底层内存，只读，谁也改不了
```

它的原理和 `Arc`（原子引用计数）很像：底层内存有个计数器，`clone` 时 +1，`drop` 时 -1，归零才真正释放。因为大家都是只读，共享完全安全，不会有人偷偷改了影响别人。

**这在网络编程里价值巨大。** 想象一个广播场景：服务器要把同一条消息发给 1000 个客户端。

- 用 `Vec<u8>`：每个客户端的发送任务都要一份数据，克隆 1000 次 = 复制 1000 份，内存和 CPU 都爆炸。
- 用 `Bytes`：`clone` 1000 次，底层内存**始终只有一份**，1000 个句柄共享它，各自发送。省内存又省时间。

```rust
use bytes::Bytes;

fn broadcast(msg: Bytes, clients: &[Client]) {
    for client in clients {
        let msg = msg.clone();     // 廉价！零拷贝，只是引用计数 +1
        client.send(msg);          // 把这份句柄交给该客户端的发送任务
    }
}
# struct Client;
# impl Client { fn send(&self, _m: Bytes) {} }
```

> 💡 **提示**：`BytesMut` 和 `Bytes` 可以互相转换。攒数据时用 `BytesMut`，攒完调用 `.freeze()` 把它「冻结」成只读的 `Bytes`，之后就能到处廉价克隆、分发了。`freeze()` 本身也是零拷贝的——它只是把可变缓冲的所有权转交，不复制字节。

```rust
use bytes::{BufMut, BytesMut};

let mut buf = BytesMut::with_capacity(64);
buf.put_u16(0xCAFE);
buf.put_slice(b"hello");
let frozen = buf.freeze(); // BytesMut -> Bytes，此后可廉价 clone 分发
```

> ⚠️ **坑**：别把「零拷贝」理解成「永远不复制」。`Bytes` 的零拷贝指的是**克隆和切分**（`slice`）不复制；但当你要把网络收来的 `&[u8]` 变成一个能长期持有的 `Bytes` 时（比如 `Bytes::copy_from_slice`），该复制的那一次还是会复制。零拷贝省的是「之后无数次的分发」，不是「第一次的读入」。

---

## 14.6 一个把两头串起来的完整例子

把编码、冻结、解码连成一条线，感受一下整体流程：

```rust
use bytes::{Buf, BufMut, Bytes, BytesMut};

const MAGIC: u16 = 0xCAFE;
const VERSION: u8 = 1;

fn encode(msg_type: u8, payload: &[u8]) -> Bytes {
    let mut buf = BytesMut::with_capacity(8 + payload.len());
    buf.put_u16(MAGIC);
    buf.put_u8(VERSION);
    buf.put_u8(msg_type);
    buf.put_u32(payload.len() as u32);
    buf.put_slice(payload);
    buf.freeze() // 冻结成只读 Bytes，方便后续零拷贝分发
}

#[derive(Debug)]
struct Frame {
    msg_type: u8,
    payload: Bytes,
}

fn try_decode(buf: &mut Bytes) -> Option<Frame> {
    if buf.remaining() < 8 {
        return None;
    }
    // 先只「窥探」头部，用一个临时切片避免读坏游标
    let mut peek = &buf[..8];
    let magic = peek.get_u16();
    if magic != MAGIC {
        return None;
    }
    let _version = peek.get_u8();
    let msg_type = peek.get_u8();
    let length = peek.get_u32() as usize;

    if buf.remaining() < 8 + length {
        return None; // 整个包还没到齐
    }

    buf.advance(8);                       // 确认够了，跳过头部
    let payload = buf.copy_to_bytes(length); // 取出 payload（切分，零拷贝）
    Some(Frame { msg_type, payload })
}

fn main() {
    let mut stream = BytesMut::new();
    stream.put_slice(&encode(7, b"hello"));
    stream.put_slice(&encode(9, b"world"));
    let mut stream = stream.freeze(); // 模拟一次收到两个包粘在一起

    while let Some(frame) = try_decode(&mut stream) {
        println!(
            "type={} payload={}",
            frame.msg_type,
            String::from_utf8_lossy(&frame.payload)
        );
    }
}
```

运行会打印：

```text
type=7 payload=hello
type=9 payload=world
```

注意几个细节：

- 我们故意把两个包**粘在一起**塞进一个缓冲区，`while let` 循环一个一个把它们拆出来——这正是第 12 章「长度前缀」+ 本章「够不够检查」的组合拳。
- 拆 payload 用的是 `copy_to_bytes`，它从共享内存里**切**出一段 `Bytes`，同样是零拷贝。
- 检查头部时我们先用 `&buf[..8]` 做了个临时切片来 `get`，这样即使中途发现「不够」，也没有动到主缓冲 `buf` 的游标——数据能安然留在原地等下次。

> 💡 **提示**：现在这段「先探头、够了才 advance」的逻辑还是手写的。到了[第 21 章](../part4/ch21-codec-framed.md)，你会看到 Tokio 的 `Framed` + `Decoder` 把这套模板固化成了标准接口——你只要填「怎么解一个包」，「够不够、粘不粘」的循环框架人家都替你写好了。

---

## 小结

- 手动 `Vec<u8>` + 下标的痛点：偏移要手算、越界会 panic、大小端靠脑记、编码啰嗦。根子是「游标」信息在你脑子里而不在类型里。
- `bytes` 三主角：**`BytesMut`** 攒数据（编码），**`Bytes`** 只读共享（分发），**`Buf`/`BufMut`** 提供带游标的 `get_*`/`put_*` 方法。
- `put_u16`/`get_u32` 等**默认大端（网络字节序）**，`to_be_bytes` 从此退休；带 `_le` 后缀才是小端，网络里基本用不到。
- **`get_*` 数据不够会 panic**，真实代码里读之前必须用 `remaining()` 检查够不够——这也是处理粘包/半包的标准姿势。
- **`Bytes` 的克隆是零拷贝的**：底层内存共享 + 引用计数，广播 1000 份也只占一份内存，网络编程里价值极大。`BytesMut::freeze()` 把可变缓冲冻结成可廉价分发的 `Bytes`。

下一章，我们解决另一半问题：**解析**。`bytes` 让「读字节」不再手算下标，但「先判断够不够、再决定怎么读、还要处理各种校验」的逻辑写起来仍然是一坨 `if`。第 15 章请出 `nom`，用「解析器组合子」把复杂解析拆成小积木再拼起来，声明式、少 bug，还能优雅地表达「数据不够」。
