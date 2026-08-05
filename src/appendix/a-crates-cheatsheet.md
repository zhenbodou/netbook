# 附录 A 常用网络 crate 速查

本附录把全书用到的、以及 Rust 网络生态中常见的 crate 汇总成表，方便随时回查。每个 crate 给出「一句话用途、对应正文章节、`Cargo.toml` 依赖行、常用 feature」。

> 💡 **提示**：版本号随时间更新，本表只写主版本号（如 `1`、`0.8`）。用 `cargo add <crate>` 让 Cargo 自动填入最新兼容版本，比手写更省心；用 `cargo add <crate> --features <feature>` 直接带上 feature。

> ⚠️ **坑**：`0.x` 版本的次版本号（如 `0.7` → `0.8`）通常是**破坏性升级**。升级前先看 CHANGELOG，别指望改一位数字就能编过。

## A.1 异步运行时与基础设施

| 名称 | 一句话用途 | 正文章节 |
|---|---|---|
| `tokio` | 事实标准的异步运行时，提供 async I/O、定时器、任务调度、同步原语 | [第 19 章](../part4/ch19-tokio-intro.md) |
| `tokio-util` | Tokio 官方工具箱，最常用的是 `codec`（分帧编解码）和 `CancellationToken` | [第 22 章](../part4/ch21-codec-framed.md) |
| `bytes` | 高效的字节缓冲区 `Bytes`/`BytesMut`，支持零拷贝切分、引用计数共享 | [第 21 章](../part3/ch14-bytes-crate.md) |
| `futures` | `Future`/`Stream`/`Sink` 的扩展 trait 和组合子（如 `select!`、`join!`、`StreamExt`） | [第 20 章](../part4/ch18-future-async-await.md) |

```toml
tokio = { version = "1", features = ["full"] }
tokio-util = { version = "0.7", features = ["codec"] }
bytes = "1"
futures = "0.3"
```

| 名称 | 常用 feature |
|---|---|
| `tokio` | `full`（开发期图省事）；生产按需选：`rt-multi-thread`、`net`、`io-util`、`macros`、`sync`、`time`、`signal` |
| `tokio-util` | `codec`、`rt`、`time` |
| `bytes` | 一般无需额外 feature；`serde` 让 `Bytes` 可序列化 |
| `futures` | 默认即可；精简可只用 `futures-util` |

> 💡 **提示**：生产环境别无脑用 `tokio` 的 `full`。按需开启 feature 能显著缩短编译时间、减小二进制体积。

## A.2 解析与序列化

| 名称 | 一句话用途 | 正文章节 |
|---|---|---|
| `nom` | 解析器组合子库，用来手写二进制/文本协议的解析器 | [第 12 章](../part3/ch15-nom-parsing.md) |
| `serde` | 序列化/反序列化的通用框架，几乎所有数据格式库的底座 | [第 13 章](../part3/ch16-serialization.md) |
| `bincode` | 紧凑的二进制序列化格式，Rust 之间通信首选 | [第 13 章](../part3/ch16-serialization.md) |
| `serde_json` | JSON 编解码，调试友好、跨语言通用 | [第 13 章](../part3/ch16-serialization.md) |
| `rmp-serde` | MessagePack 编解码，比 JSON 紧凑、跨语言，兼顾可读性与体积 | 进阶 |
| `prost` | Protocol Buffers 的纯 Rust 实现，`tonic` 的默认编解码器 | 进阶 |

```toml
nom = "7"
serde = { version = "1", features = ["derive"] }
bincode = "1"
serde_json = "1"
rmp-serde = "1"
prost = "0.13"
```

| 名称 | 常用 feature |
|---|---|
| `serde` | `derive`（几乎必开，才能用 `#[derive(Serialize, Deserialize)]`） |
| `serde_json` | 一般无需；`preserve_order` 保持 key 顺序 |
| `bincode` | 无需额外 feature |

> ⚠️ **坑**：`bincode` 是 Rust 专用格式，**不保证跨语言、跨版本兼容**。要与其他语言互通选 `serde_json`、`rmp-serde` 或 `prost`。

## A.3 错误处理

| 名称 | 一句话用途 | 正文章节 |
|---|---|---|
| `anyhow` | 应用层「万能错误」`anyhow::Error`，快速传播、附加上下文，适合 main/二进制 | [第 14 章](../part5/ch25-error-handling.md) |
| `thiserror` | 为库定义结构化错误枚举，自动实现 `std::error::Error` | [第 14 章](../part5/ch25-error-handling.md) |

```toml
anyhow = "1"
thiserror = "1"
```

> 💡 **提示**：经验法则——**写库用 `thiserror`**（给调用者明确的错误类型），**写应用用 `anyhow`**（图省事、能加上下文）。二者可共存。

## A.4 可观测性（日志、追踪、指标）

| 名称 | 一句话用途 | 正文章节 |
|---|---|---|
| `tracing` | 结构化、带 span 的日志/追踪门面，异步场景下比 `log` 更合适 | [第 25 章](../part5/ch27-observability.md) |
| `tracing-subscriber` | `tracing` 的订阅者实现，负责把事件格式化输出到终端/文件 | [第 25 章](../part5/ch27-observability.md) |
| `metrics` | 轻量的指标门面（计数器/仪表/直方图），可对接 Prometheus 等后端 | [第 25 章](../part5/ch27-observability.md) |

```toml
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
metrics = "0.23"
```

| 名称 | 常用 feature |
|---|---|
| `tracing-subscriber` | `env-filter`（用 `RUST_LOG` 环境变量控制级别）、`json`、`fmt` |

> 💡 **提示**：设好 `env-filter` 后，运行时用 `RUST_LOG=debug cargo run` 即可动态调日志级别，无需改代码。

## A.5 TLS 与安全

| 名称 | 一句话用途 | 正文章节 |
|---|---|---|
| `rustls` | 纯 Rust 的 TLS 实现，无需 OpenSSL，内存安全 | [第 23 章](../part5/ch26-tls.md) |
| `tokio-rustls` | 把 `rustls` 接到 Tokio 异步 I/O 上，得到异步 TLS 流 | [第 23 章](../part5/ch26-tls.md) |
| `rustls-pemfile` | 从 PEM 文件读取证书和私钥的小工具 | [第 23 章](../part5/ch26-tls.md) |

```toml
rustls = "0.23"
tokio-rustls = "0.26"
rustls-pemfile = "2"
```

| 名称 | 常用 feature |
|---|---|
| `rustls` | `ring` 或 `aws-lc-rs`（加密后端二选一）；`std` |
| `tokio-rustls` | 跟随 `rustls` 选择加密后端 |

> ⚠️ **坑**：`rustls` 0.23 起需要**显式选择加密后端**（`ring` 或 `aws-lc-rs`），并在程序启动时调用 `CryptoProvider::install_default()`，否则运行时会 panic 提示未安装 provider。

## A.6 进阶与生态常用（书中未深入）

下面这些不是全书重点，但在真实项目里高频出现，遇到时知道选谁即可。

| 名称 | 何时用 | 依赖行 |
|---|---|---|
| `axum` | 需要写 HTTP/Web 服务、REST API 时的现代框架，基于 Tokio + `hyper`，路由/提取器体验好 | `axum = "0.7"` |
| `hyper` | 需要底层掌控 HTTP/1、HTTP/2 时（自己造框架、代理、特殊场景） | `hyper = { version = "1", features = ["full"] }` |
| `reqwest` | 当 HTTP **客户端**、发请求调别人 API 时，开箱即用支持 TLS、连接池、JSON | `reqwest = { version = "0.12", features = ["json"] }` |
| `tonic` | 做 gRPC 服务/客户端，配合 `prost` 从 `.proto` 生成代码 | `tonic = "0.12"` |
| `quinn` | 需要 QUIC/HTTP3、低延迟且抗丢包的传输时 | `quinn = "0.11"` |
| `mio` | 极少数要**自己写事件循环**、不依赖 Tokio 的底层场景（Tokio 内部就用它） | `mio = { version = "1", features = ["net", "os-poll"] }` |
| `socket2` | 需要设置 `SO_REUSEADDR`、`TCP_NODELAY`、缓冲区大小等**底层 socket 选项**时 | `socket2 = "0.5"` |

> 💡 **提示**：选型口诀——**服务端 Web 用 `axum`，客户端请求用 `reqwest`，gRPC 用 `tonic`，要 QUIC 用 `quinn`，调底层 socket 用 `socket2`**。绝大多数业务不需要直接碰 `mio` 和 `hyper`。

## A.7 一键添加常用组合

新建一个典型的异步 TCP 服务项目，可以这样快速拉起依赖：

```bash
cargo add tokio --features full
cargo add tokio-util --features codec
cargo add bytes futures
cargo add serde --features derive
cargo add serde_json anyhow thiserror
cargo add tracing
cargo add tracing-subscriber --features env-filter
```
