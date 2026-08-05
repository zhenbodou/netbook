# 第 15 章 用 nom 优雅地解析协议

> **本章解决什么问题**：上一章 `bytes` 帮我们免去了手算下标，但「解析」这件事本身还是一坨手写逻辑：先判断够不够、再一个字段一个字段读、还要校验 magic 对不对……字段一多，`if` 套 `if`，很容易漏判、错判。这一章我们请出 `nom`，用「解析器组合子」的思路，把复杂解析拆成一堆**小解析器**，再像搭积木一样拼成大解析器。
>
> **读完你能干什么**：你会理解 parser combinator（解析器组合子）的核心思想；会用 `nom` 的 `be_u16`/`be_u32`、`tag`、`take`、`map`、`tuple` 等积木完整解析第 13 章的协议头 + payload；会看懂 `IResult` 返回的 `(剩余输入, 解析结果)` 是什么意思；还会优雅地处理「数据没收够」（`Incomplete`）的情况。对比手写解析，你会真切感到 nom 更**声明式**、更少 bug。

老规矩，我们的协议还是它：

```text
[magic:2][version:1][type:1][length:4][payload:length]
```

---

## 15.1 什么是「解析器组合子」？

先说个大白话版的定义：

- **解析器（parser）**：一个函数，吃进一段输入，吐出「解析出的结果」+「还没吃完的剩余输入」。
- **组合子（combinator）**：一些「高阶函数」，能把几个小解析器**组合**成一个更大的解析器。

打个比方。你要读一句话「小明今年 8 岁」。你不会写一个巨型函数一口气搞定，而是：

1. 一个小解析器负责「读一个人名」→ 得到「小明」，剩下「今年 8 岁」。
2. 一个小解析器负责「读固定词『今年』」→ 剩下「 8 岁」。
3. 一个小解析器负责「读一个数字」→ 得到 `8`，剩下「岁」。

每个小解析器都极简单、极好测。然后用组合子把它们**按顺序串起来**，就得到了「读『某人今年几岁』」这个大解析器。

这就是 nom 的全部哲学：**小解析器 + 组合子 = 大解析器**。你几乎不用写循环和下标，只用「声明」这个协议由哪些片段按什么顺序组成。

> 📦 **依赖**：
>
> ```toml
> [dependencies]
> nom = "7"
> ```
>
> ⚠️ 注意 nom 各大版本 API 差异很大，本书用的是 **nom 7**。网上很多老教程是 nom 5/6 的，函数签名对不上，照抄会编译不过。

---

## 15.2 `IResult`：nom 的通用「回执」

nom 里几乎每个解析器都返回一个 `IResult`。它长这样（简化理解）：

```rust
// 伪代码，帮助理解
type IResult<Input, Output> = Result<(Input, Output), Err<...>>;
```

翻译成人话：解析**成功**时，返回 `Ok((剩余输入, 解析结果))`；解析**失败**时，返回 `Err(...)`。

请特别注意成功分支里的元组顺序：**`(剩余输入, 解析结果)`——剩余输入在前，结果在后**。这是 nom 最容易让新手绊倒的一点。

为什么要把「剩余输入」还回来？因为这正是组合子能「接力」的关键：第一个解析器吃掉开头一段，把剩下的还回来；第二个解析器接着从剩下的开头吃……一棒接一棒，直到整个输入解析完。

我们对付二进制协议，输入就是 `&[u8]`。来看第一个、最简单的解析器 `be_u16`：

```rust
use nom::number::complete::be_u16;
use nom::IResult;

fn parse_magic(input: &[u8]) -> IResult<&[u8], u16> {
    be_u16(input) // 从开头读 2 字节，大端，解释为 u16
}

fn main() {
    let data: &[u8] = &[0xCA, 0xFE, 0x01, 0x02];
    let (rest, magic) = parse_magic(data).unwrap();
    assert_eq!(magic, 0xCAFE);   // 解析结果：前 2 字节
    assert_eq!(rest, &[0x01, 0x02]); // 剩余输入：后面没吃的部分
}
```

看到没？`be_u16` 吃掉前 2 字节得到 `0xCAFE`，把剩下的 `[0x01, 0x02]` 还给你。`be_` 前缀就是 **big-endian（大端）**，正好是网络序；对应还有 `le_u16` 是小端。数字解析器都在 `nom::number::complete` 模块里。

> 💡 **提示**：模块名里的 `complete` 是相对于 `streaming` 而言的。`complete` 版本认为「输入就这么多了」，不够就直接报错；`streaming` 版本则会返回一个特殊的 `Incomplete`，表示「再喂点数据我就能解出来」。15.6 节我们细讲这个区别。先从好懂的 `complete` 入手。

---

## 15.3 认识几块最常用的积木

对付我们的协议，够用的积木就这几块：

| 积木 | 作用 | 返回什么 |
| --- | --- | --- |
| `be_u16` / `be_u32` / `be_u8` | 读固定字节数的大端整数 | `u16` / `u32` / `u8` |
| `tag(&[...])` | 断言开头就是这几个字节，否则报错 | 匹配到的那几个字节 |
| `take(n)` | 原样取走 n 个字节 | 那 n 个字节的切片 |
| `tuple((a, b, c))` | 把 a、b、c 三个解析器**按顺序**串起来 | `(a的结果, b的结果, c的结果)` |
| `map(p, f)` | 把解析器 p 的结果用函数 f **转换**一下 | f 的返回值 |

其中 `tag` 特别适合校验协议开头的 magic：

```rust
use nom::bytes::complete::tag;
use nom::IResult;

const MAGIC: &[u8] = &[0xCA, 0xFE];

fn parse_magic(input: &[u8]) -> IResult<&[u8], &[u8]> {
    tag(MAGIC)(input) // 开头必须是 CA FE，不是就返回 Err
}
```

`tag(MAGIC)` 的意思是「我要求输入开头正好是 `CA FE`」。是，就吃掉这 2 字节继续；不是，直接返回 `Err`。这比手写 `if magic != 0xCAFE { return ... }` 更声明式——「这里就该是 magic」这件事直接写在了解析流程里。

> ⚠️ **坑**：`tag(MAGIC)` 返回的是一个**解析器**（一个函数），所以要调用两次：`tag(MAGIC)(input)`。第一对括号「配置」出一个解析器，第二对括号才是「拿它去解析 input」。nom 里很多组合子都是这个「两段式」调用风格，刚上手会觉得别扭，习惯就好。

---

## 15.4 `tuple`：把协议头一次串出来

我们的协议头有 4 个字段：magic、version、type、length。用 `tuple` 把它们按顺序串起来，一把梭：

```rust
use nom::bytes::complete::tag;
use nom::number::complete::{be_u32, be_u8};
use nom::sequence::tuple;
use nom::IResult;

const MAGIC: &[u8] = &[0xCA, 0xFE];

// 解析出 (version, msg_type, length)
fn parse_header(input: &[u8]) -> IResult<&[u8], (u8, u8, u32)> {
    let (input, _magic) = tag(MAGIC)(input)?;   // 先校验 magic，吃掉 2 字节
    let (input, version) = be_u8(input)?;        // 再读 version
    let (input, msg_type) = be_u8(input)?;       // 读 type
    let (input, length) = be_u32(input)?;        // 读 length（大端）
    Ok((input, (version, msg_type, length)))
}
```

这里用了「**手动串接 + `?`**」的风格：每一步把上一步还回来的 `input` 接着用，`?` 负责在任何一步失败时提前返回错误。读起来就是「先 magic，再 version，再 type，再 length」，跟协议格式一一对应。

如果你更喜欢「纯声明式」，`tuple` 组合子能把这几步合成一个表达式：

```rust
use nom::bytes::complete::tag;
use nom::combinator::map;
use nom::number::complete::{be_u32, be_u8};
use nom::sequence::tuple;
use nom::IResult;

const MAGIC: &[u8] = &[0xCA, 0xFE];

fn parse_header(input: &[u8]) -> IResult<&[u8], (u8, u8, u32)> {
    map(
        tuple((tag(MAGIC), be_u8, be_u8, be_u32)),
        // tuple 的结果是 (magic字节, version, type, length)，我们丢掉 magic
        |(_magic, version, msg_type, length)| (version, msg_type, length),
    )(input)
}
```

`tuple((...))` 把里面 4 个解析器**依次**跑一遍，收集成一个元组；`map(解析器, 闭包)` 再把这个元组转换成我们想要的形状（这里是丢掉没用的 magic）。两种写法等价，挑你顺眼的用。手动 `?` 风格更好读、更好加中间逻辑；`tuple` + `map` 更紧凑。

---

## 15.5 解析头 + payload：完整的一帧

有了头，payload 就简单了：头里的 `length` 告诉我们 payload 多长，用 `take(length)` 取走就行。

```rust
use nom::bytes::complete::{tag, take};
use nom::number::complete::{be_u32, be_u8};
use nom::IResult;

const MAGIC: &[u8] = &[0xCA, 0xFE];

#[derive(Debug, PartialEq)]
struct Frame<'a> {
    version: u8,
    msg_type: u8,
    payload: &'a [u8], // 借用输入里的一段，零拷贝
}

fn parse_frame(input: &[u8]) -> IResult<&[u8], Frame<'_>> {
    let (input, _magic) = tag(MAGIC)(input)?;
    let (input, version) = be_u8(input)?;
    let (input, msg_type) = be_u8(input)?;
    let (input, length) = be_u32(input)?;
    let (input, payload) = take(length)(input)?; // 取走 length 个字节
    Ok((
        input,
        Frame { version, msg_type, payload },
    ))
}

fn main() {
    // 手工拼一帧：CA FE | 01 | 07 | 00 00 00 05 | "hello"
    let mut data = vec![0xCA, 0xFE, 0x01, 0x07, 0x00, 0x00, 0x00, 0x05];
    data.extend_from_slice(b"hello");

    let (rest, frame) = parse_frame(&data).unwrap();
    assert_eq!(frame.version, 1);
    assert_eq!(frame.msg_type, 7);
    assert_eq!(frame.payload, b"hello");
    assert!(rest.is_empty()); // 全吃完了，没剩下
    println!("{:?}", frame);
}
```

注意 `take(length)` 的妙处：`length` 是运行时从头里读出来的值，`take` 直接拿它当参数，取出正好那么长的一段。这段 payload 是**从输入里借用**的切片（`&[u8]`），没有复制——和上一章 `Bytes` 的零拷贝异曲同工。

整段 `parse_frame` 读下来，就是协议格式的「翻译」：magic、version、type、length、拿 length 长的 payload。**没有一个下标，没有一次越界检查是你自己写的**——`take`/`be_u32` 内部都替你判过「够不够」了，不够就返回 `Err`，绝不会 panic。这就是相比第 13 章手写解析最大的解放。

> 🔬 **动手试试**：把上面 `data` 里的 magic 改成 `0xCA, 0xFF`（故意写错），再跑 `parse_frame`。你会看到它返回 `Err` 而不是继续瞎解析——这就是 `tag` 在守门。再把 `length` 改成 `0x00 0x00 0x00 0xFF`（声称有 255 字节，但实际只有 5 字节 payload），看看会发生什么。

---

## 15.6 处理「数据不够」：`complete` vs `streaming`

网络编程绕不开一个现实：**TCP 数据是一片一片到的**。你可能先收到「半个头」，过一会儿才收到剩下的。解析器必须能区分两种失败：

- **真的错了**：magic 不对、格式非法——这种要报错、可能得断开连接。
- **只是还没到齐**：数据本身没问题，就是收得不够多——这种不该报错，应该「等等再说」。

前面我们一直用的是 `nom::...::complete` 模块。`complete` 的假设是「输入已经是全部了」，所以数据不够时它直接当成**错误**返回 `Err`。这在解析一个「已经完整收在内存里的缓冲」时没问题；但在流式网络场景下，它没法区分「不够」和「错了」。

这时候换用 `nom::...::streaming` 模块。streaming 版本在数据不够时，返回一个特殊的错误：`Err::Incomplete`，明确告诉你「**别急，再喂点数据我就能解出来**」。

```rust
use nom::bytes::streaming::{tag, take};
use nom::number::streaming::{be_u32, be_u8};
use nom::{IResult, Needed};

const MAGIC: &[u8] = &[0xCA, 0xFE];

#[derive(Debug)]
struct Frame<'a> {
    version: u8,
    msg_type: u8,
    payload: &'a [u8],
}

fn parse_frame(input: &[u8]) -> IResult<&[u8], Frame<'_>> {
    let (input, _magic) = tag(MAGIC)(input)?;
    let (input, version) = be_u8(input)?;
    let (input, msg_type) = be_u8(input)?;
    let (input, length) = be_u32(input)?;
    let (input, payload) = take(length)(input)?;
    Ok((input, Frame { version, msg_type, payload }))
}

fn main() {
    let mut full = vec![0xCA, 0xFE, 0x01, 0x07, 0x00, 0x00, 0x00, 0x05];
    full.extend_from_slice(b"hello");

    // 模拟只收到了前 6 个字节（半个头）
    let partial = &full[..6];

    match parse_frame(partial) {
        Ok((_rest, frame)) => println!("解出一帧：{:?}", frame),
        Err(nom::Err::Incomplete(needed)) => {
            // 数据不够，等更多数据再来，不是错误！
            match needed {
                Needed::Size(n) => println!("还差至少 {} 字节，继续等", n),
                Needed::Unknown => println!("还不够，继续等（差多少未知）"),
            }
        }
        Err(e) => println!("真的解析出错了：{:?}", e),
    }
}
```

用只有 6 字节的 `partial` 去解，`be_u32` 发现读 length 的时候字节不够，于是整个解析返回 `Err::Incomplete`。我们的 `main` 把它单独接住，当成「继续等」而不是「出错」。

这个 `Incomplete` 分支，就是网络协议解析的正确姿势：

- 收到 `Ok((rest, frame))`：成功解出一帧，`rest` 是这一帧之后剩下的字节（可能还含着下一帧的开头，留着下轮接着解）。
- 收到 `Err::Incomplete`：**攒着，等下次 `read` 来更多数据，再把整个缓冲重新丢进来解**。
- 收到其他 `Err`：真的格式错了，按错误处理（比如断开连接）。

> 💡 **提示**：`complete` 和 `streaming` 两套函数**名字一模一样**，只是模块路径不同（`nom::number::complete::be_u32` vs `nom::number::streaming::be_u32`）。别把两套 `use` 混着导入，否则要么行为不符合预期，要么名字冲突。解析「内存里已完整的数据」用 `complete`，解析「网络流」用 `streaming`。

---

## 15.7 对比手写解析：到底好在哪

我们把第 13 章的手写风格和 nom 风格并排看一眼：

**手写（第 13 章的味道）：**

```rust
fn parse(buf: &[u8]) -> Result<Frame, MyError> {
    if buf.len() < 8 { return Err(MyError::TooShort); }
    let magic = u16::from_be_bytes([buf[0], buf[1]]);
    if magic != 0xCAFE { return Err(MyError::BadMagic); }
    let version = buf[2];
    let msg_type = buf[3];
    let length = u32::from_be_bytes([buf[4], buf[5], buf[6], buf[7]]) as usize;
    if buf.len() < 8 + length { return Err(MyError::TooShort); }
    let payload = buf[8..8 + length].to_vec();
    Ok(Frame { version, msg_type, payload })
    // ...每个字段的下标、每处 len 检查、大端拼装，全是手动，全是出 bug 的地方
}
# struct Frame { version: u8, msg_type: u8, payload: Vec<u8> }
# enum MyError { TooShort, BadMagic }
```

**nom：**

```rust
fn parse_frame(input: &[u8]) -> IResult<&[u8], Frame<'_>> {
    let (input, _magic) = tag(MAGIC)(input)?;
    let (input, version) = be_u8(input)?;
    let (input, msg_type) = be_u8(input)?;
    let (input, length) = be_u32(input)?;
    let (input, payload) = take(length)(input)?;
    Ok((input, Frame { version, msg_type, payload }))
}
# use nom::IResult;
# use nom::bytes::complete::{tag, take};
# use nom::number::complete::{be_u8, be_u32};
# const MAGIC: &[u8] = &[0xCA, 0xFE];
# struct Frame<'a> { version: u8, msg_type: u8, payload: &'a [u8] }
```

差别很清楚：

- **少 bug**：nom 版本里，「够不够」的检查、下标计算、大小端，**全被积木内部包掉了**。你手写的每一个 `buf[i]`、每一处 `+ length`，都是一次翻车的机会；nom 里这些机会根本不存在。
- **声明式**：nom 版本从上到下读下来，就是「协议由什么组成」，几乎是协议格式文档的直译。手写版本则混杂着大量「怎么读」的机械细节。
- **好组合、好复用**：`parse_header` 可以被别的解析器当积木用；解析一个「帧的数组」只要在外面再套一个 `many0(parse_frame)`（读 0 到多个）。手写版要复用就得自己抠函数、传游标。
- **半包处理更规整**：换成 `streaming` 模块，`Incomplete` 自动帮你区分「不够」和「错了」，手写版这两种情况得你自己小心翼翼地分辨。

当然 nom 也有代价：两段式调用、生命周期标注、报错信息偏底层，都有一点学习曲线。但一旦协议字段多起来、嵌套复杂起来，nom 的收益会远远盖过这点上手成本。

> 💡 **提示**：什么时候**不必**上 nom？如果你的协议就是第 13 章那种「几个定长字段 + 一段 payload」，而且你已经用上了[第 14 章](ch14-bytes-crate.md)的 `Buf`，那手写 + `Buf` 的 `get_*` + `remaining()` 检查其实也够清爽了。nom 的威力在于**字段多、有嵌套、有变长数组、有可选字段**的复杂协议——越复杂，越值得。

---

## 小结

- **解析器组合子**的思想：把复杂解析拆成「小解析器」，再用「组合子」拼成大解析器。声明式，少循环少下标。
- **`IResult` 成功时返回 `(剩余输入, 解析结果)`**——剩余输入在前！这是接力式组合的关键，也是新手最常搞反的地方。
- 常用积木：`be_u16`/`be_u32`（大端整数）、`tag`（校验 magic）、`take(n)`（取 n 字节）、`tuple`（按顺序串接）、`map`（转换结果）。组合子是「两段式」调用：`tag(MAGIC)(input)`。
- 用它们能把第 13 章的协议头 + payload 完整解析出来，**没有一处下标和越界检查是你手写的**，全由积木内部保证，不会 panic。
- **`complete` vs `streaming`**：前者假设输入已完整、不够即报错；后者数据不够时返回 `Err::Incomplete`，正好用来区分网络流里的「半包」和「真出错」。
- 对比手写解析：nom 更声明式、更少 bug、更好复用；代价是上手曲线。协议越复杂，越该用 nom。

到这里，我们已经会「怎么把字节拆成结构」了。但你可能已经隐隐觉得：如果协议是我自己定的、两端又都是 Rust，手写 `put_u16`/`be_u32` 一个字段一个字段对，是不是有点傻？能不能给结构体加个注解就自动搞定编解码？能——这就是[下一章](ch16-serialization.md)的主角：**序列化**，以及 `serde` + `bincode` 这对黄金搭档。
