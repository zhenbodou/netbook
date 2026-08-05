# 第 30 章 部署、运维与安全清单

我们已经写出了一个功能完整、结构清晰的聊天服务器。但一个在 `cargo run` 里跑得欢的程序，和一个能在生产服务器上稳定运行几个月、扛住真实流量、崩了能自动拉起、出事能查日志的**线上服务**，中间还隔着一整章的距离。

**本章的目标，就是把服务真正「送上线」，并交给你一份能反复使用的检查清单。** 我们会依次过一遍：怎么编译出又小又快的发布版、怎么打进 Docker、怎么用 systemd 托管、怎么做配置管理、反向代理和资源限制该注意什么、日志监控怎么对接——最后，是一份**生产上线前的安全与健壮性检查清单**，你以后每次上线都可以照着走一遍。

## 本章目标

- 用 `cargo build --release` 和 `[profile.release]` 编译出优化过的发布版。
- 了解交叉编译与静态链接（musl），做出「拷到哪都能跑」的单文件二进制。
- 用多阶段 Dockerfile 打出精简运行镜像。
- 用 systemd unit 托管服务，实现开机自启与崩溃自动重启。
- 用环境变量 / 配置文件管理监听地址、日志级别等配置。
- 理解反向代理 / 负载均衡的角色，以及 fd 上限这个经典大坑。
- 把日志和 metrics 对接到监控系统（承接[第 27 章](ch27-observability.md)）。
- 得到一份可复用的**安全 & 健壮性上线清单**。

## 第 1 步：编译一个又小又快的发布版

开发时我们用 `cargo run`（等价于 `cargo build`，debug 模式）。它编译快、带调试信息，但**没开优化，跑起来可能慢好几倍**。上线一定要用发布版：
```bash
cargo build --release
```

产物在 `target/release/` 下，比如 `target/release/server`。这个模式默认开了优化，但我们还能通过 `Cargo.toml` 的 `[profile.release]` 进一步压榨性能和体积：

```toml
[profile.release]
opt-level = 3        # 优化级别：3 最激进（追求体积可用 "z" 或 "s"）
lto = true           # 链接时优化（Link-Time Optimization），跨 crate 内联，更快更小
codegen-units = 1    # 只用一个代码生成单元，编译更慢但优化更充分
strip = true         # 去掉符号表，显著减小二进制体积
panic = "abort"      # panic 直接终止进程，不做栈展开，体积更小、也更快
```

> 💡 **提示：这些选项在权衡什么**
> - `lto = true` 和 `codegen-units = 1` 都是「用编译时间换运行性能/更小体积」。发布版编译慢一点无所谓，反正不常编。
> - `strip = true` 能让二进制小一大截（可能从几十 MB 降到几 MB），代价是崩溃时的栈回溯里没有符号名。如果你依赖线上 core dump 调试，可以先不 strip、或单独保留一份带符号的副本。
> - `panic = "abort"` 让 panic 立即 abort 而非 unwind。它能减小体积、略微提速，但要注意：**你的代码里就不能依赖 `catch_unwind` 去兜住 panic 了**。对于我们「每连接一个 task」的服务，一个 task panic 时 Tokio 本来就能隔离它（其它 task 不受影响），配合[第 25 章](ch25-error-handling.md)「不 panic」的原则，`abort` 通常是安全的选择。

> ⚠️ **坑：别拿 debug 版去压测或上线**
> 一个非常常见的翻车：性能测试时忘了加 `--release`，得出「Rust 怎么这么慢」的错误结论。debug 与 release 的性能差距可以到 10 倍以上。压测、上线，永远用 `--release`（[第 28 章](ch28-performance-tuning.md)也反复强调过）。

## 第 2 步：交叉编译与静态链接（musl）

默认情况下，Rust 在 Linux 上编译出的二进制**动态链接**了系统的 glibc。这带来一个常见麻烦：**在新系统上编译的二进制，拷到老系统上可能因为 glibc 版本太低跑不起来**（报 `GLIBC_2.xx not found`）。

解决办法是**静态链接 musl libc**，把 C 库也打进二进制里，做出一个「不依赖系统库、拷到哪都能跑」的单文件。目标平台是 `x86_64-unknown-linux-musl`：

```bash
# 一次性安装目标平台
rustup target add x86_64-unknown-linux-musl

# 用该目标编译
cargo build --release --target x86_64-unknown-linux-musl
```

产物在 `target/x86_64-unknown-linux-musl/release/` 下，是一个静态链接的二进制。用 `ldd` 验证：

```bash
ldd target/x86_64-unknown-linux-musl/release/server
# 输出 "not a dynamic executable" 就说明是纯静态的
```

> 💡 **提示**
> - 「交叉编译」是指在 A 平台上编译出 B 平台能跑的程序（比如在 Mac 上编 Linux 版）。跨到不同操作系统时可能还需要额外的链接器/工具链，社区工具 [`cross`](https://github.com/cross-rs/cross)（用 Docker 封装好各平台工具链）能大大简化这件事：`cargo install cross` 后把 `cargo` 换成 `cross` 即可。
> - musl 静态二进制特别适合塞进极简 Docker 镜像（下一步就用到），因为运行镜像里可以不带任何系统库。
> - 极少数场景下 musl 的内存分配器性能不如 glibc，对性能极致敏感时可以实测对比，或换用 `jemalloc`/`mimalloc`。

## 第 3 步：用 Docker 打包（多阶段构建）

容器化是当下最主流的部署方式。它的好处是把「编译环境」和「运行环境」都固定下来，做到「一次构建，处处运行」。

关键技巧是**多阶段构建（multi-stage build）**：第一阶段用完整的 Rust 镜像编译，第二阶段只把编译好的二进制拷进一个极小的运行镜像。这样最终镜像里既没有 Rust 工具链、也没有源码，又小又安全。

在项目根目录建 `Dockerfile`：

```dockerfile
# ---------- 第一阶段：构建 ----------
FROM rust:1-slim AS builder
WORKDIR /app

# 安装 musl 目标与工具，做静态链接
RUN rustup target add x86_64-unknown-linux-musl \
    && apt-get update && apt-get install -y --no-install-recommends musl-tools \
    && rm -rf /var/lib/apt/lists/*

# 先只拷依赖清单，利用 Docker 层缓存：依赖没变就不用重新拉
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs \
    && cargo build --release --target x86_64-unknown-linux-musl || true

# 再拷真正的源码并编译
COPY . .
RUN cargo build --release --target x86_64-unknown-linux-musl --bin server

# ---------- 第二阶段：运行 ----------
FROM alpine:3.20
# alpine 用的就是 musl，和我们的静态二进制天生契合
RUN adduser -D -u 10001 appuser
WORKDIR /app
COPY --from=builder \
    /app/target/x86_64-unknown-linux-musl/release/server /app/server

USER appuser
ENV CHAT_ADDR=0.0.0.0:8080
ENV RUST_LOG=info
EXPOSE 8080
ENTRYPOINT ["/app/server"]
```

构建并运行：

```bash
docker build -t mini-chat:latest .
docker run --rm -p 8080:8080 -e RUST_LOG=info mini-chat:latest
```

> 💡 **提示**
> - 用 `alpine`（约 5 MB）甚至 `scratch`（空镜像，0 依赖）做运行镜像，配合静态二进制，最终镜像可以只有十几 MB。若用 `scratch`，记得自己拷入 CA 证书（`/etc/ssl/certs/`）等运行时依赖。
> - `EXPOSE` 和 `-p` 别忘了；服务里监听地址要写成 `0.0.0.0`（容器内所有网卡）而不是 `127.0.0.1`，否则容器外连不进来。我们在第 29 章正好把地址做成了 `CHAT_ADDR` 环境变量，这里直接复用。

> ⚠️ **坑：容器里千万别用 root 跑服务**
> 默认容器进程是 root，一旦服务被攻破，攻击者就拿到了容器内的 root 权限，风险陡增。上面 Dockerfile 用 `adduser` 建了个非特权用户并 `USER appuser` 切过去——这是容器安全的基本操作，务必做。

## 第 4 步：用 systemd 托管服务

如果你直接部署在 Linux 主机（而非容器编排平台）上，`systemd` 是最省心的进程管家：它能开机自启、崩溃自动重启、统一收日志、限制资源。

建一个 unit 文件 `/etc/systemd/system/mini-chat.service`：

```ini
[Unit]
Description=Mini Chat Server
After=network.target

[Service]
# 用专门的低权限用户运行，别用 root
User=appuser
Group=appuser

# 二进制路径和工作目录
ExecStart=/opt/mini-chat/server
WorkingDirectory=/opt/mini-chat

# 通过环境变量注入配置
Environment=CHAT_ADDR=0.0.0.0:8080
Environment=RUST_LOG=info

# 崩溃就自动重启，间隔 3 秒
Restart=on-failure
RestartSec=3

# 提高文件描述符上限（见第 6 步，连接数受它限制）
LimitNOFILE=65536

# 一些开箱即用的加固选项
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

启用并管理：

```bash
sudo systemctl daemon-reload         # 让 systemd 读取新 unit
sudo systemctl enable --now mini-chat   # 开机自启 + 立即启动
sudo systemctl status mini-chat      # 查看状态
sudo journalctl -u mini-chat -f      # 实时看日志
```

> 💡 **提示：systemd 与优雅关闭的配合**
> `systemctl stop` 默认会给进程发 `SIGTERM`。我们第 29 章监听的是 `Ctrl-C`（`SIGINT`）。要让 systemd 停止时也走优雅关闭流程，可以在服务里同时监听 `SIGTERM`——Tokio 里用 `tokio::signal::unix::signal(SignalKind::terminate())`，和 `ctrl_c()` 一起放进 `select!`（[第 23 章](ch23-connection-management-shutdown.md)的思路）。systemd 会等 `TimeoutStopSec`（默认 90 秒）后才强杀，给了你充足的收尾时间。

> 💡 **提示**
> `Restart=on-failure` 只在非零退出码时重启；如果希望「无论怎么退出都拉起来」用 `Restart=always`。配合 `RestartSec` 避免崩溃时疯狂重启刷屏。那几个 `Protect*`/`NoNewPrivileges` 是 systemd 提供的沙箱加固，几乎零成本就能显著缩小攻击面，建议默认开上。

## 第 5 步：配置管理

硬编码在代码里的配置（监听地址、日志级别、连接上限……）一改就得重新编译，非常不灵活。生产服务应当把配置**外置**。两种常见做法：

**环境变量**（最简单，容器/systemd 都天然支持）。我们第 29 章已经用了 `CHAT_ADDR` 和 `RUST_LOG`。可以再扩展几个：

```rust
fn env_or<T: std::str::FromStr>(key: &str, default: T) -> T {
    std::env::var(key).ok().and_then(|v| v.parse().ok()).unwrap_or(default)
}

// 用法
let addr = std::env::var("CHAT_ADDR").unwrap_or_else(|_| "127.0.0.1:8080".into());
let max_conns: usize = env_or("CHAT_MAX_CONNS", 1000);
```

**配置文件**（结构复杂时更清晰）。可以用 `serde` 反序列化一个 TOML/YAML 文件（[第 16 章](../part3/ch16-serialization.md)的 serde 知识直接复用）：

```rust
#[derive(serde::Deserialize)]
struct Config {
    addr: String,
    max_conns: usize,
    log_level: String,
}
// let cfg: Config = toml::from_str(&std::fs::read_to_string("config.toml")?)?;
```

> 💡 **提示：12-Factor 与配置优先级**
> 业界的「12-Factor App」原则建议**配置放在环境里**，因为它和部署环境绑定、且不该进代码仓库。一个实用的组合是「配置文件给默认值，环境变量可覆盖」。日志级别用 `RUST_LOG` 环境变量控制（`tracing-subscriber` 的 `EnvFilter` 天然支持，见第 27 章），线上临时调高日志级别排查问题时非常方便，不用重启改代码。

> ⚠️ **坑：机密不要写进镜像或代码库**
> TLS 私钥、数据库密码这类机密，绝不能硬编码、也不能打进 Docker 镜像层（镜像层是可以被扒出来的）。用环境变量、挂载文件（`docker secret` / K8s Secret）或专门的密钥管理服务注入。

## 第 6 步：反向代理与负载均衡

生产环境里，你的 Rust 服务通常**不直接暴露在公网**，前面往往挡着一层 Nginx、HAProxy 或云厂商的负载均衡器（LB）。它们负责：

- **TLS 卸载（TLS termination）**：由代理层统一处理 HTTPS/TLS 加解密和证书管理，后端服务只收明文，省去每个服务各自配证书的麻烦。（当然，若是零信任内网或端到端加密需求，你仍可用[第 26 章](ch26-tls.md)的 rustls 让服务自己做 TLS。）
- **负载均衡**：把流量分摊到多个后端实例，实现水平扩展和高可用。
- **统一入口**：限流、访问日志、灰度、防护等策略集中在一处。

> 💡 **提示：长连接服务的负载均衡要注意什么**
> 我们的聊天服务是**长连接**（连上就一直挂着）。这类服务在负载均衡时有两个坑：
> 1. 传统 HTTP LB 按「请求」分发，对长连接不友好；要用支持 TCP/四层转发或 WebSocket 的模式。
> 2. **广播/房间状态在多实例间不共享**——用户 A 连在实例 1、用户 B 连在实例 2，A 发的话广播不到 B。要么用「粘性会话」把同一房间的人固定到同一实例，要么引入 Redis Pub/Sub、NATS 这类外部消息总线，让多实例之间也能互相广播。单实例够用时就先别上分布式，避免过早复杂化。

Nginx 做四层 TCP 转发的一个极简示例（放在 `stream` 块里）：

```nginx
stream {
    upstream chat_backend {
        server 127.0.0.1:8080;
        # server 127.0.0.1:8081;  # 多实例时加更多
    }
    server {
        listen 9000;
        proxy_pass chat_backend;
    }
}
```

## 第 7 步：资源限制——文件描述符上限（重要的坑）

这是网络服务上线最容易踩的一个坑，值得单独一节。

> ⚠️ **坑：连接数被文件描述符（fd）上限卡死**
> 在 Linux 里，**每个 TCP 连接都占一个文件描述符**。而系统对每个进程能打开的 fd 数量有上限（`ulimit -n`），很多发行版默认才 **1024**。也就是说，哪怕你的 Rust 服务用异步能轻松扛十万连接，只要没调 fd 上限，到 1000 出头就会开始 `Too many open files`、`accept` 失败、新连接进不来——而 CPU、内存明明都还很闲。这个现象极具迷惑性，排查半天才发现是 ulimit 的锅。

查看和临时调整当前 shell 的上限：

```bash
ulimit -n            # 查看当前软上限
ulimit -n 65536      # 临时调高（仅当前 shell 有效，且不能超过硬上限）
```

永久调整看你的部署方式：

- **systemd 部署**：在 unit 里写 `LimitNOFILE=65536`（第 4 步已经加了）。这是最推荐的方式，因为 systemd 启动的进程不看 `/etc/security/limits.conf`。
- **直接登录跑**：改 `/etc/security/limits.conf`，加 `appuser soft nofile 65536` 和 `appuser hard nofile 65536`。
- **Docker**：`docker run --ulimit nofile=65536:65536 ...`，或在编排平台里配置。

> 💡 **提示**
> 除了 fd，还有一些系统级 TCP 参数在超高并发时值得关注：`net.core.somaxconn`（accept 队列长度）、`net.ipv4.ip_local_port_range`（可用临时端口范围，影响能建立多少出站连接）、`net.ipv4.tcp_tw_reuse` 等。这些属于内核调优范畴，[第 28 章](ch28-performance-tuning.md)有更细的讨论，一般服务用不到，等真遇到瓶颈再动。

## 第 8 步：日志收集与监控对接

[第 27 章](ch27-observability.md)我们已经用 `tracing` 打了结构化日志、用 metrics 暴露了指标。上线后要把它们接入监控体系，才能「看得见」服务的健康状况。

**日志收集**：

- systemd 部署下，`tracing` 打到 stdout/stderr 的日志会被 `journald` 自动收走，用 `journalctl -u mini-chat` 就能查；再用 `promtail`/`vector`/`fluent-bit` 转发到 Loki、ELK 等集中式日志系统。
- 容器部署下，日志打到 stdout 即可，由容器运行时/编排平台统一采集。**所以服务本身不要自己写日志文件、也不要自己做日志轮转**，交给平台做，这是云原生的惯例。
- 生产环境建议用 JSON 格式日志便于机器解析：`tracing_subscriber::fmt().json()`。

**指标与监控**：

- 承接第 27 章，暴露一个 `/metrics` HTTP 端点给 **Prometheus** 抓取，关键指标比如：当前在线连接数、每秒消息数、广播延迟、`Lagged` 丢弃计数、错误计数等。
- 用 **Grafana** 把这些指标画成看板，配上告警规则（比如「连接数逼近 fd 上限」「错误率突增」时报警）。
- 有条件的话再接入分布式追踪（OpenTelemetry），排查跨服务的调用链。

> 💡 **提示：健康检查端点**
> 给服务加一个极简的 `/healthz` HTTP 端点（返回 200 即可），供负载均衡器和编排平台探活。探活失败时，LB 会自动把流量切走、编排平台会重启实例。这是让服务「自愈」的重要一环。

## 生产上线前：安全 & 健壮性检查清单

这是本章、也是全书最实用的一份「带走就能用」的东西。每次要把一个网络服务推上线之前，对照走一遍：

**输入与协议安全**

- [ ] **最大包长限制**：长度前缀协议一定要卡上限（我们第 29 章的 `MAX_FRAME_LEN`），否则一个恶意长度前缀就能把内存打爆。
- [ ] **输入校验**：所有来自客户端的数据都当作不可信——昵称长度/字符、消息长度、命令参数都要校验。信任边界永远在服务端。
- [ ] **反序列化安全**：`bincode`/serde 反序列化外部数据时，配合最大长度限制，警惕「解压炸弹」式的放大攻击。

**连接与资源**

- [ ] **连接数上限**：给服务设一个最大并发连接数（如用 `Semaphore` 限流），超了就拒绝或排队，别让连接无限增长拖垮机器。
- [ ] **超时**：读写超时、握手超时、空闲超时都要有（[第 24 章](ch24-timeout-heartbeat-backpressure.md)），及时清理僵死连接，防止 fd 泄漏。
- [ ] **心跳**：长连接服务加 Ping/Pong 心跳，识别并踢掉半死连接。
- [ ] **背压**：慢消费者不能拖垮整个服务（第 29 章对 `broadcast::Lagged` 的处理就是例子）。
- [ ] **文件描述符上限**：确认 `LimitNOFILE`/`ulimit -n` 调到了预期连接数以上（第 7 步那个大坑）。

**加密与机密**

- [ ] **TLS**：公网传输的敏感数据必须加密，自己做（rustls，[第 26 章](ch26-tls.md)）或由反向代理卸载。
- [ ] **机密管理**：私钥、密码不进代码库、不进镜像层，用环境变量/密钥服务注入。
- [ ] **最小权限**：服务用非 root 低权限用户运行；容器里也是。

**健壮性**

- [ ] **不 panic**：连接处理路径上用 `Result` + `?`，绝不 `unwrap()` 外部数据（[第 25 章](ch25-error-handling.md)）；单连接出错只隔离该连接，不影响全局。
- [ ] **优雅关闭**：收到 `SIGTERM`/`SIGINT` 时停止接新连接、给存量连接收尾时间（[第 23 章](ch23-connection-management-shutdown.md)），配合 systemd/编排的停止流程。
- [ ] **自动重启**：`Restart=on-failure`（systemd）或编排平台的重启策略，崩了能自愈。
- [ ] **健康检查**：暴露 `/healthz` 供探活。

**可观测性与运维**

- [ ] **结构化日志**：用 tracing，输出到 stdout 交给平台收集，生产用 JSON 格式（[第 27 章](ch27-observability.md)）。
- [ ] **日志脱敏**：日志里不要打印密码、token、完整身份证号等敏感信息；必要时做掩码。
- [ ] **指标与告警**：暴露 Prometheus 指标，Grafana 看板 + 关键告警规则。

**发布流程**

- [ ] **release 构建**：用 `--release` 并配好 `[profile.release]`（第 1 步）。
- [ ] **依赖审计**：定期跑 `cargo audit`（`cargo install cargo-audit` 后 `cargo audit`）检查依赖里的已知漏洞（RustSec 数据库）；用 `cargo deny` 管理许可证与依赖策略。
- [ ] **锁定依赖**：提交 `Cargo.lock`，保证构建可复现。
- [ ] **压测**：上线前用第 28 章的方法压一遍，心里有数它能扛多少。

> 💡 **提示**
> 这份清单不是让你每一条都必须满足才能上线，而是让你**有意识地对每一条做决定**——「这条我需要吗？如果不做，风险是什么？」。有意识地取舍，和「没想到就漏了」，是专业和业余的分水岭。

## 全书收尾：接下来去哪儿

如果你从第 1 章一路走到这里，恭喜——你已经完整走过了「用 Rust 做网络编程」的主干道：从字节和 socket 的基础，到二进制协议设计，到 Tokio 异步，再到生产级的健壮性、可观测性与部署。你现在有能力独立设计、实现并上线一个真实的网络服务。

但网络编程的世界还很大，这本书只是把地基打牢。想继续深入，这几个方向值得探索：

- **Web 框架 `axum`**：如果你要写的是 HTTP API 而非自定义 TCP 协议，`axum`（同样基于 Tokio/hyper）是当下最流行的选择，路由、提取器、中间件一应俱全。
- **gRPC 与 `tonic`**：跨服务的 RPC 通信标准，`tonic` 是 Rust 的一流 gRPC 实现，基于 HTTP/2，自带 Protobuf 代码生成。微服务架构里几乎绕不开。
- **QUIC 与 HTTP/3**：基于 UDP 的新一代传输协议，解决了 TCP 队头阻塞、连接迁移等老问题。Rust 生态有 `quinn`（QUIC）和 `h3`（HTTP/3），是很有前景的方向。
- **更深的性能与内核交互**：`io_uring`（`tokio-uring`）、eBPF、零拷贝、DPDK 等，追求极致性能时的进阶课题。
- **分布式系统**：当单机扛不住，就要面对一致性、共识（Raft）、服务发现、分布式追踪等更大的话题。

工具你已经握在手里了。剩下的，是去解决真实的问题——那才是真正学会网络编程的地方。

## 小结

- 上线的第一步是**编译好**：`--release` 加上 `[profile.release]` 的 `lto`/`codegen-units`/`strip`/`panic` 调优；用 musl 静态链接做出「拷到哪都能跑」的单文件。
- **打包与托管**：多阶段 Dockerfile 产出精简且非 root 的运行镜像；或用 systemd unit 实现自启、自动重启、资源限制与沙箱加固。
- **配置外置**（环境变量 / 配置文件）、**前置反向代理**（TLS 卸载 + 负载均衡，注意长连接的状态共享问题），并务必调高 **文件描述符上限**这个经典大坑。
- **可观测性**上，日志打到 stdout 交给平台收集、指标接 Prometheus/Grafana、加健康检查端点。
- 最后，那份**安全 & 健壮性检查清单**是本章的精华——把它收藏好，每次上线都过一遍。
- 全书到此结束。你已经具备把一个网络服务从零写到上线的完整能力，前路还很宽广，去构建真正有用的东西吧。
