# 第 26 章 TLS 加密通信（rustls）

> 这一章解决一个生产环境绕不开的问题：**怎么让通信内容别人看不懂、也改不了？** 到目前为止，我们写的所有 TCP 服务器传的都是**明文**——数据在网线上裸奔，任何能碰到这条线路的人都能偷看甚至偷偷改掉。读完本章，你会用 `rustls` 给现有的 TCP 服务加一层 TLS 加密，而且会惊喜地发现：**上层协议代码几乎一行都不用动**。

## 明文的问题：明信片 vs 密封信

回想一下前面章节写的 echo 服务器：客户端发 `hello`，服务器原样发回 `hello`。这几个字节从客户端出发，要经过家里的路由器、运营商的机房、若干骨干网设备，最后才到服务器。

问题在于：**这一路上的每一个中间设备，理论上都能看到你发的原文**。

打个比方：

- **明文通信 = 寄明信片**。你写的内容直接印在卡片上，从邮局到投递员，任何经手的人扫一眼就全看见了。更糟的是，坏人还能拿橡皮擦改掉几个字，你和收件人都发现不了。
- **加密通信 = 寄密封信，而且是那种一旦被拆开就会留下痕迹的信封**。经手的人只知道「有一封信要送到某地」，但拆不开、看不懂里面写了啥，想偷改也会被发现。

网络上真实存在的威胁，我们一般叫**中间人攻击（Man-in-the-Middle, MITM）**：攻击者坐在你和服务器中间，既能**窃听**（读你的密码、聊天记录），又能**篡改**（把你转账的收款人偷偷换掉）。TLS 要解决的，就是这三件事：

1. **机密性（Confidentiality）**：内容加密，中间人看不懂。
2. **完整性（Integrity）**：内容被改动了，接收方能立刻发现。
3. **身份认证（Authentication）**：你能确认「对面真的是那个网站」，而不是冒名顶替的假货。

## TLS、证书、公私钥、CA 的直觉

**TLS（Transport Layer Security，传输层安全）** 是给 TCP「加一层安全外壳」的协议。它的前身叫 SSL（Secure Sockets Layer，安全套接层），现在大家口头还常说「SSL」，但实际用的都是 TLS 了。你天天见的网址前缀 `https://` 里的那个 `s`，就是「HTTP 跑在 TLS 上」的意思。

我们不深入密码学，只建立几个够用的直觉：

**公钥和私钥（public key / private key）** 是一对配套的钥匙，最神奇的性质是：**用其中一把锁上的东西，只能用另一把打开**。

- **私钥（private key）**：自己藏好，绝不外泄。
- **公钥（public key）**：可以大大方方给所有人。

于是可以玩出一个魔法：别人用你的**公钥**加密一段话，那么全世界只有握着**私钥**的你能解开。这样双方就能在不安全的网络上，安全地商量出一个只有彼此知道的「会话密钥」，之后用这个密钥高速地加解密后续数据。

> 💡 **提示**：真实的 TLS 握手（handshake）比这复杂得多，还涉及密钥交换算法、对称加密等。但作为使用者，你只要记住这个直觉：「公钥能给所有人，私钥要自己藏好，两者配对使用」，就足够读懂后面的代码了。

那**证书（certificate）** 又是什么？光有公钥还不够——你怎么知道拿到的这把「公钥」真的是淘宝的，而不是中间人塞给你的假货？这就需要一个「权威机构」来担保。

**CA（Certificate Authority，证书颁发机构）** 就是这个权威机构，类似现实中的「公证处」。淘宝把自己的公钥和域名信息交给 CA，CA 核验身份后，用**CA 自己的私钥**签发一张**证书**——这张证书本质上就是「CA 盖了章的、写着『这个公钥属于 taobao.com』的文件」。

你的操作系统和浏览器里，**预装了一批受信任的 CA 的公钥**（叫「根证书」）。当你连接淘宝时：

```text
1. 淘宝把它的证书发给你（里面有淘宝的公钥 + CA 的签名）
2. 你用系统里预装的 CA 公钥，去验证这张证书上的签名
3. 签名有效 → 「嗯，可信的 CA 盖过章了，这公钥确实是淘宝的」
4. 于是你放心地用这个公钥，开始安全通信
```

一句话：**CA 用它的信誉，把「公钥」和「身份」绑在了一起，让你不必自己去核实每一个网站。**

## 认识 rustls 与 tokio-rustls

在 Rust 里做 TLS，主流有两条路：一条是绑定 OpenSSL 这个 C 库，另一条是用纯 Rust 实现的 **rustls**。本书选 rustls，因为它纯 Rust、内存安全、默认配置就很安全、也不用为编译时链接 C 库发愁。

- `rustls`：TLS 协议的核心实现（同步、与 IO 无关）。
- `tokio-rustls`：把 rustls 接到 Tokio 的异步 IO 上，提供 `TlsAcceptor`（服务端）和 `TlsConnector`（客户端）。

> 📦 **依赖**：
> ```toml
> [dependencies]
> tokio = { version = "1", features = ["full"] }
> tokio-rustls = "0.26"
> rustls = "0.23"
> rustls-pemfile = "2"
> ```
> `tokio-rustls 0.26` 内部依赖的正是 `rustls 0.23`，版本要对得上，否则类型会不兼容。

## 先生成一张自签名证书（本地测试用）

生产环境的证书应该向 CA 申请（后面会讲）。但本地开发调试，我们可以自己给自己签发一张**自签名证书（self-signed certificate）**——也就是「自己既当申请人、又当 CA 给自己盖章」。这种证书浏览器/客户端默认不信任（因为盖章的不是受信任的 CA），仅用于测试。

**方式一：用 `openssl` 命令行**（大多数系统自带）：

```bash
# 生成私钥 key.pem 和自签名证书 cert.pem，有效期 365 天
# CN=localhost 表示这张证书是给主机名 localhost 用的
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout key.pem -out cert.pem \
  -days 365 -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost"
```

跑完你会得到两个文件：`cert.pem`（证书，含公钥）和 `key.pem`（私钥）。它们都是 **PEM 格式**——一种用 `-----BEGIN ...-----` / `-----END ...-----` 包起来的 Base64 文本格式，人眼能看到一堆字母。

**方式二：用 Rust 的 `rcgen` crate** 直接在代码里生成，适合写自动化测试：

```rust
// Cargo.toml 里加：rcgen = "0.13"
use std::fs;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 为主机名 localhost 生成一张自签名证书
    let cert = rcgen::generate_simple_self_signed(vec!["localhost".to_string()])?;
    fs::write("cert.pem", cert.cert.pem())?;
    fs::write("key.pem", cert.signing_key.serialize_pem())?;
    println!("已生成 cert.pem 与 key.pem");
    Ok(())
}
```

> ⚠️ **坑**：自签名证书**只能用于本地测试**，千万别拿去生产。生产环境要用受信任 CA 签发的证书，比如免费的 [Let's Encrypt](https://letsencrypt.org/)。用自签证书的线上服务，用户浏览器会弹出刺眼的「不安全」警告；如果为了消警告而让客户端「无脑信任所有证书」，等于把 TLS 的身份认证给废了，中间人攻击又回来了。

## 服务端：给 TCP 加上 TLS 外壳

思路很简单，跟平时写 TCP 服务器几乎一样，只多了两步：**开机时加载证书和私钥、构建一份 `ServerConfig`**；**每次 `accept` 到裸 TCP 连接后，用 `TlsAcceptor` 把它「升级」成加密连接**。

先看加载 PEM 文件的辅助函数，用 `rustls-pemfile` 解析：

```rust
use std::fs::File;
use std::io::BufReader;
use std::path::Path;

use rustls::pki_types::{CertificateDer, PrivateKeyDer};

/// 从 PEM 文件里读出证书链（一个文件里可能有多张证书）
fn load_certs(path: &Path) -> std::io::Result<Vec<CertificateDer<'static>>> {
    let mut reader = BufReader::new(File::open(path)?);
    // rustls_pemfile::certs 返回一个迭代器，逐个产出证书
    rustls_pemfile::certs(&mut reader).collect()
}

/// 从 PEM 文件里读出私钥（取第一个）
fn load_private_key(path: &Path) -> std::io::Result<PrivateKeyDer<'static>> {
    let mut reader = BufReader::new(File::open(path)?);
    // private_key 会自动识别 PKCS#8 / RSA / EC 等常见私钥格式
    rustls_pemfile::private_key(&mut reader)?.ok_or_else(|| {
        std::io::Error::new(std::io::ErrorKind::InvalidData, "PEM 文件里没找到私钥")
    })
}
```

> 💡 **提示**：`CertificateDer`、`PrivateKeyDer` 是 rustls 的类型（DER 是证书的二进制编码格式，PEM 则是它的 Base64 文本外衣）。`rustls-pemfile` 的活儿，就是把 PEM 文本「脱壳」成 rustls 认识的 DER 类型。

现在写完整的 TLS echo 服务器：

```rust
use std::sync::Arc;

use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;
use tokio_rustls::TlsAcceptor;

use std::path::Path;
use std::fs::File;
use std::io::BufReader;
use rustls::pki_types::{CertificateDer, PrivateKeyDer};

fn load_certs(path: &Path) -> std::io::Result<Vec<CertificateDer<'static>>> {
    let mut reader = BufReader::new(File::open(path)?);
    rustls_pemfile::certs(&mut reader).collect()
}

fn load_private_key(path: &Path) -> std::io::Result<PrivateKeyDer<'static>> {
    let mut reader = BufReader::new(File::open(path)?);
    rustls_pemfile::private_key(&mut reader)?.ok_or_else(|| {
        std::io::Error::new(std::io::ErrorKind::InvalidData, "PEM 文件里没找到私钥")
    })
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 一些平台需要安装默认的加密后端（rustls 0.23 起）
    rustls::crypto::ring::default_provider()
        .install_default()
        .expect("安装默认加密后端失败");

    // 1. 加载证书与私钥
    let certs = load_certs(Path::new("cert.pem"))?;
    let key = load_private_key(Path::new("key.pem"))?;

    // 2. 构建服务端 TLS 配置
    let config = rustls::ServerConfig::builder()
        .with_no_client_auth() // 不要求客户端也出示证书（最常见）
        .with_single_cert(certs, key)?;

    // 3. 用配置造一个 TlsAcceptor，注意用 Arc 包起来好共享
    let acceptor = TlsAcceptor::from(Arc::new(config));

    let listener = TcpListener::bind("127.0.0.1:8443").await?;
    println!("TLS echo 服务器监听 127.0.0.1:8443");

    loop {
        let (tcp_stream, peer) = listener.accept().await?;
        let acceptor = acceptor.clone(); // TlsAcceptor 内部是 Arc，clone 很便宜

        tokio::spawn(async move {
            // 4. 关键一步：把裸 TCP 流「升级」成加密的 TlsStream
            //    这一步内部会完成 TLS 握手
            let mut tls_stream = match acceptor.accept(tcp_stream).await {
                Ok(s) => s,
                Err(e) => {
                    eprintln!("[{peer}] TLS 握手失败: {e}");
                    return;
                }
            };

            // 5. 之后就跟普通 TCP 完全一样地读写！
            let mut buf = vec![0u8; 1024];
            loop {
                match tls_stream.read(&mut buf).await {
                    Ok(0) => break, // 对方关闭连接
                    Ok(n) => {
                        if tls_stream.write_all(&buf[..n]).await.is_err() {
                            break;
                        }
                    }
                    Err(e) => {
                        eprintln!("[{peer}] 读取出错: {e}");
                        break;
                    }
                }
            }
        });
    }
}
```

对照一下 [第 20 章](../part4/ch20-async-echo.md) 的异步 echo，你会发现读写循环那一段**一模一样**。全部的不同，只集中在开头的「加载证书 + 构建 config + 用 acceptor 升级 stream」。

## 客户端：用 TlsConnector 连接

客户端要做的事对称：构建一份 `ClientConfig`（告诉它「信任哪些证书」），用 `TlsConnector` 去连。

因为我们用的是自签名证书、系统 CA 里没有它，所以要**手动把自己那张 `cert.pem` 加进信任列表**（生产环境连正规网站时，用系统自带的根证书即可，无需这一步）。

```rust
use std::sync::Arc;

use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;
use tokio_rustls::TlsConnector;
use rustls::pki_types::ServerName;

use std::path::Path;
use std::fs::File;
use std::io::BufReader;
use rustls::pki_types::CertificateDer;

fn load_certs(path: &Path) -> std::io::Result<Vec<CertificateDer<'static>>> {
    let mut reader = BufReader::new(File::open(path)?);
    rustls_pemfile::certs(&mut reader).collect()
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    rustls::crypto::ring::default_provider()
        .install_default()
        .expect("安装默认加密后端失败");

    // 1. 建一个「信任根」集合，把服务器那张自签证书塞进去
    let mut root_store = rustls::RootCertStore::empty();
    for cert in load_certs(Path::new("cert.pem"))? {
        root_store.add(cert)?;
    }
    // 生产环境连正规网站可改用系统根证书：
    // root_store.extend(webpki_roots::TLS_SERVER_ROOTS.iter().cloned());

    // 2. 构建客户端配置
    let config = rustls::ClientConfig::builder()
        .with_root_certificates(root_store)
        .with_no_client_auth();

    let connector = TlsConnector::from(Arc::new(config));

    // 3. 先建普通 TCP 连接
    let tcp_stream = TcpStream::connect("127.0.0.1:8443").await?;

    // 4. 指定「我要连的服务器名字」——必须和证书里的 CN/SAN 一致
    let domain = ServerName::try_from("localhost")?.to_owned();

    // 5. 升级成 TLS 连接（这里完成握手 + 证书校验）
    let mut tls_stream = connector.connect(domain, tcp_stream).await?;

    // 6. 之后又是熟悉的读写
    tls_stream.write_all(b"hello over TLS").await?;
    let mut buf = vec![0u8; 1024];
    let n = tls_stream.read(&mut buf).await?;
    println!("收到回显: {}", String::from_utf8_lossy(&buf[..n]));

    Ok(())
}
```

> ⚠️ **坑**：`ServerName` 里填的名字**必须**和证书里的 `CN` 或 `subjectAltName（SAN）`匹配，否则 rustls 会拒绝握手并报证书校验错误。上面我们生成证书时特意写了 `CN=localhost` 和 `DNS:localhost`，所以这里填 `"localhost"` 才对得上。这不是 bug，正是 TLS 身份认证在起作用——它在阻止你连到一个「名字对不上」的服务器。

## 为什么上层协议代码几乎不用改？

这是本章最想让你记住的一点。看看 `tokio_rustls::server::TlsStream<S>` 的类型签名会发现：**它同样实现了 `AsyncRead` 和 `AsyncWrite`**。

也就是说，凡是「接收一个实现了 `AsyncRead + AsyncWrite` 的东西」的代码，都能无缝换成 `TlsStream`。第 21 章我们用 `Framed` 把 codec 接到 IO 上：

```rust
use tokio_util::codec::{Framed, LinesCodec};

// 之前：Framed 包裹裸 TcpStream
// let mut framed = Framed::new(tcp_stream, LinesCodec::new());

// 现在：Framed 包裹 TlsStream —— 唯一的改动就是把变量换了一下！
// let mut framed = Framed::new(tls_stream, LinesCodec::new());
```

`Framed`、你的 codec、你的业务逻辑，统统不知道也不关心「底下这层到底加没加密」。加密与解密由 `TlsStream` 在读写时**默默完成**。这正是 Rust 里 trait 抽象的威力：**把「加密」做成了一层可插拔的中间件**。

```text
      业务逻辑 / 协议解析（第 13、21 章）
                 │  读写的是「帧 / 行」，无感知
      ┌──────────┴──────────┐
      │  Framed + Codec      │
      └──────────┬──────────┘
                 │  读写的是「字节」
   ┌─────────────┴─────────────┐
   │   TlsStream（本章新增的一层） │  ← 在这里加密/解密
   └─────────────┬─────────────┘
                 │  读写的是「加密后的字节」
              TcpStream
```

> 🔬 **动手试试**：先跑起 TLS echo 服务器，然后用 `openssl s_client` 当客户端连它，亲手体验一次握手：
> ```bash
> openssl s_client -connect 127.0.0.1:8443 -CAfile cert.pem
> ```
> 连上后（会打印一大堆证书和握手信息），直接敲几个字回车，服务器会把它原样回显给你。再对比一下：把普通（明文）echo 服务器用 `nc 127.0.0.1 端口` 连接时，`tcpdump` 能直接抓到你打的原文；而 TLS 连接抓到的全是乱码——这就是加密的直观证据。

## 小结

- 明文通信像寄**明信片**，谁都能看能改；TLS 加密像寄**防拆的密封信**，解决了机密性、完整性、身份认证三个问题，抵御**中间人攻击**。
- **公钥可以公开、私钥必须自己藏好**；**CA** 用自己的信誉给「公钥属于谁」盖章，签发**证书**；你的系统预装了受信任 CA 的根证书。
- 用 `rustls` + `tokio-rustls`：服务端加载证书私钥（用 `rustls-pemfile` 解析 PEM）→ 构建 `ServerConfig` → 用 `TlsAcceptor` 把 `accept` 到的流升级成 `TlsStream`；客户端对称地用 `ClientConfig` + `TlsConnector`。
- 本地测试可用 `openssl` 或 `rcgen` 生成**自签名证书**，但它**仅限测试**；生产请用 Let's Encrypt 等受信任 CA 的证书。
- `TlsStream` 同样实现 `AsyncRead/AsyncWrite`，所以 `Framed`、codec、业务逻辑**几乎一行不用改**——加密是一层可插拔的中间件。

服务加密之后，它就更接近能上线的样子了。可上线不等于省心：线上服务一旦出问题，你得能**看见它内部在发生什么**。下一章 [第 27 章](ch27-observability.md)，我们就来聊聊可观测性——日志、tracing 与 metrics，让你的服务从「黑盒」变成「透明」。
