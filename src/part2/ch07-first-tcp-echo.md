# 第 7 章 手写第一个 TCP Echo 服务器与客户端

> **本章解决什么问题**：上一章我们把 `std::net` 的地图看了一遍，都是「纸上谈兵」。这一章要真刀真枪：写出你人生中第一个能跑、能连、能对话的网络程序。
>
> **读完你能干什么**：你会亲手实现一个 **Echo（回声）服务器**——你发什么，它原样发回什么；再写一个配套客户端。你会逐行看懂 `bind`、`accept`、`read`、`write_all` 每一步在干嘛，学会用系统自带的 `nc` 命令去连你自己写的服务器。最后我们会留一个悬念：为什么它「一次只能陪一个人聊天」？

「回声服务器」是网络编程界的「Hello World」。它逻辑极简——收到啥、原样送回啥——所以能让你把注意力全放在**网络骨架**上，而不被业务逻辑分心。

---

## 7.1 先把项目建起来

```bash
cargo new tcp-echo
cd tcp-echo
```

这会生成一个标准 Rust 项目。我们等会儿要写两个可执行程序：服务器和客户端。最简单的组织方式是用 **binary targets（二进制目标）**——在 `src/bin/` 目录下每放一个 `.rs` 文件，就是一个独立的可执行程序。

目录结构规划成这样：

```text
tcp-echo/
├── Cargo.toml
└── src/
    └── bin/
        ├── server.rs   # 服务器
        └── client.rs   # 客户端
```

> 💡 **提示**：放在 `src/bin/` 下的每个文件都能用 `cargo run --bin 文件名` 单独运行。`src/main.rs` 可以删掉不用，或者留着不管它。

`Cargo.toml` 保持默认即可，我们**不需要任何第三方依赖**：

```toml
[package]
name = "tcp-echo"
version = "0.1.0"
edition = "2021"

[dependencies]
# 空的！本章只用标准库
```

> 📦 **依赖**：本章零依赖。所有能力都来自 `std::net`、`std::io`、`std::thread`（本章其实连 thread 都还没用到）。

---

## 7.2 服务器：一行一行盖起来

新建 `src/bin/server.rs`，我们先看完整代码，再逐段拆解。

```rust
use std::io::{Read, Write};
use std::net::{TcpListener, TcpStream};

fn main() {
    // 1. 绑定地址：占住 127.0.0.1 的 8080 端口
    let listener = TcpListener::bind("127.0.0.1:8080")
        .expect("绑定 8080 端口失败（是不是被别的程序占了？）");
    println!("服务器已启动，正在 127.0.0.1:8080 等待连接...");

    // 2. 循环接客：每来一个连接就处理一个
    for stream in listener.incoming() {
        match stream {
            Ok(stream) => {
                let peer = stream.peer_addr().unwrap();
                println!("新客户端连上来了：{}", peer);
                // 3. 处理这个连接（处理完才会回到循环顶部等下一个）
                handle_client(stream);
                println!("客户端 {} 断开了", peer);
            }
            Err(e) => {
                eprintln!("接受连接出错：{}", e);
            }
        }
    }
}

// 处理单个客户端：把它发来的每一段数据，原样回写
fn handle_client(mut stream: TcpStream) {
    let mut buf = [0u8; 1024]; // 1KB 的读缓冲区

    loop {
        // 4. 从连接里读数据
        let n = match stream.read(&mut buf) {
            Ok(0) => {
                // 读到 0 字节 = 对方关闭了连接，正常收尾
                return;
            }
            Ok(n) => n,          // 成功读到 n 个字节
            Err(e) => {
                eprintln!("读取出错：{}", e);
                return;
            }
        };

        // 5. 把刚读到的这 n 个字节，原样写回去
        if let Err(e) = stream.write_all(&buf[..n]) {
            eprintln!("写回出错：{}", e);
            return;
        }
    }
}
```

现在逐段精读。

### 第 1 步：`TcpListener::bind`

```rust
let listener = TcpListener::bind("127.0.0.1:8080").expect("...");
```

`bind`（绑定）向操作系统申请：「把 `127.0.0.1:8080` 这个地址端口交给我，以后打到这里的连接都归我处理。」成功就返回一个 `TcpListener`。

`bind` 返回的是 `Result`，我们用 `expect(...)` 取值。它和 `unwrap()` 一样，出错就 panic，只是能附一句自定义的错误说明，方便排查。

> ⚠️ **坑**：如果这个端口已经被别的程序占了（比如你上一个服务器没关干净），`bind` 就会失败，报 `Address already in use`。解决办法：换个端口，或者把占用端口的旧进程关掉。

### 第 2 步：`incoming()` 循环接客

```rust
for stream in listener.incoming() {
```

`listener.incoming()` 返回一个「迭代器」，你可以理解成「源源不断的连接队列」。每循环一次，就意味着 `accept` 了一个新连接。

这里有个关键点：**这个 `for` 循环里会「阻塞」**。当没有客户端连进来时，程序会**卡在** `incoming()` 这一步，安安静静地等，CPU 也不空转。一旦有连接来了，才拿到一个 `stream` 往下走。

> 💡 **提示**：`for stream in listener.incoming()` 其实是 `loop { let (stream, _) = listener.accept()?; ... }` 的简写。两种写法你都会在 Rust 网络代码里见到，效果一样。

每个 `stream` 是 `Result<TcpStream>`，所以我们用 `match` 分成成功和失败两路。成功就调 `handle_client` 去处理。

### 第 3、4 步：读数据

```rust
let n = match stream.read(&mut buf) {
    Ok(0) => return,   // 对方关了连接
    Ok(n) => n,
    Err(e) => { eprintln!("读取出错：{}", e); return; }
};
```

`stream.read(&mut buf)` 尝试把数据读进我们的 `buf` 缓冲区，返回值是「实际读到了多少字节」。这里三种情况要分清：

- **`Ok(0)`**：读到 0 字节，这是一个**约定**——代表「对方已经关闭了连接，没有更多数据了」。我们就正常返回，结束这个客户端。**新手最容易漏掉这个判断，导致死循环狂读 0 字节。**
- **`Ok(n)`（n > 0）**：成功读到了 `n` 个字节，它们躺在 `buf[0..n]` 里。
- **`Err(e)`**：读的时候出错了（比如网络异常），打印一下、结束。

> ⚠️ **坑**：`read` 读到的 `n` **不保证**等于对方一次 `write` 发过来的量。对方发 `"hello"`（5 字节），你可能一次 `read` 就拿到 5 字节，也可能拿到 3 字节、下次再拿 2 字节。因为 TCP 是**没有消息边界的字节流**！对回声服务器来说这无所谓（读多少回多少），但等你要传「一条一条的消息」时，这就是个大问题。这正是[第 11 章「粘包与拆包」](../part3/ch11-buffering-and-framing-problem.md)的主题，先记住这个坑。

### 第 5 步：写回去

```rust
stream.write_all(&buf[..n])?;
```

`&buf[..n]` 是一个「切片」，表示 `buf` 里前 `n` 个真正有数据的字节（后面的都是没用的 0，别一股脑把整个 1024 字节都发出去）。

用 **`write_all`** 而不是 `write`：`write_all` 保证把这 `n` 个字节**全部**写出去（内部会循环重试），而 `write` 有可能只写一部分就返回。入门阶段无脑用 `write_all` 最省心。

写回成功后，`loop` 回到顶部继续 `read`——于是这个客户端后续再发什么，都会被继续回声。直到它断开（`read` 返回 `Ok(0)`），`handle_client` 才返回，`main` 里的 `for` 循环才去接待下一个客户端。

---

## 7.3 跑起来，用 nc 测试

先把服务器跑起来：

```bash
cargo run --bin server
```

看到 `服务器已启动，正在 127.0.0.1:8080 等待连接...` 就说明它在候客了。此时终端会「卡住」不返回——这是正常的，它在阻塞等待连接。

**另开一个终端**，用 `nc`（netcat，一个瑞士军刀般的网络工具，macOS/Linux 一般自带）连上去：

```bash
nc 127.0.0.1 8080
```

现在你敲一行字，比如 `hello world`，回车。你会看到服务器**原样把 `hello world` 回给你**——回声成功！再敲几行试试，每一行都会被弹回来。

同时，服务器那个终端会打印：

```text
新客户端连上来了：127.0.0.1:54321
```

（`54321` 是操作系统临时分配给 `nc` 客户端的端口，每次可能不同。）

按 `Ctrl + C` 或 `Ctrl + D` 关掉 `nc`，服务器会打印 `客户端 ... 断开了`，然后回到等待下一个连接的状态。

> 💡 **提示**：没有 `nc`？`telnet 127.0.0.1 8080` 也能测。Windows 用户可以在 WSL 里操作，或用 `telnet`。关于这些调试工具的详细用法，见[附录 B](../appendix/b-debug-tools.md)。

> 🔬 **动手试试**：`nc` 连上后，先别敲字。切回服务器终端观察——它是不是「静悄悄」的？因为它正阻塞在 `read` 上等你输入。这个「卡着等」的画面，就是第 10 章要讲的**阻塞**的直观样子，你现在亲眼见到了。

---

## 7.4 客户端：自己写一个，不再依赖 nc

`nc` 好用，但我们是来学 Rust 的，得会自己写客户端。新建 `src/bin/client.rs`：

```rust
use std::io::{self, BufRead, Read, Write};
use std::net::TcpStream;

fn main() {
    // 1. 主动连接服务器
    let mut stream = TcpStream::connect("127.0.0.1:8080")
        .expect("连接服务器失败（服务器开了吗？）");
    println!("已连接到服务器！输入文字回车发送，Ctrl+D 退出。");

    // 2. 从「标准输入」逐行读用户敲的字
    let stdin = io::stdin();
    for line in stdin.lock().lines() {
        let mut line = line.expect("读取输入失败");
        line.push('\n'); // 把换行补回去，跟 nc 的行为一致

        // 3. 把这一行发给服务器
        stream.write_all(line.as_bytes()).expect("发送失败");

        // 4. 读服务器回声，并打印
        let mut buf = [0u8; 1024];
        let n = stream.read(&mut buf).expect("接收失败");
        if n == 0 {
            println!("服务器关闭了连接。");
            break;
        }
        // 服务器回来的是字节，转成字符串打印（回声内容我们知道是文本）
        print!("服务器回声：{}", String::from_utf8_lossy(&buf[..n]));
    }
}
```

逐段看：

- **`TcpStream::connect("127.0.0.1:8080")`**：客户端的第一步，也是唯一的「建立连接」动作。注意客户端**不需要 `bind`**——操作系统会自动给它分配一个临时端口。连接成功就得到一个可读可写的 `TcpStream`。
- **`stdin().lock().lines()`**：从标准输入（键盘）一行一行读你敲的字。`BufRead` trait 提供了方便的 `lines()`。
- **`write_all(line.as_bytes())`**：`TcpStream` 收发的是字节 `&[u8]`，字符串要用 `.as_bytes()` 转成字节再发。
- **`read` + `String::from_utf8_lossy`**：读回服务器的字节，再转回字符串打印。`from_utf8_lossy` 的意思是「尽量当 UTF-8 文本解析，遇到非法字节用 � 替代而不崩溃」，对付演示够用了。

跑一下（**先确保服务器还开着**）：

```bash
cargo run --bin client
```

然后敲字、回车，你会看到「服务器回声：...」。恭喜，一整套**你自己写的**客户端 ↔ 服务器通信打通了！

> ⚠️ **坑**：如果客户端报「连接服务器失败」，八成是服务器没启动，或者端口不对。先确认服务器那个终端还在运行、还停在等待状态。

---

## 7.5 悬念：它一次只能陪一个人

现在做个实验，你会发现一个「设计缺陷」。

> 🔬 **动手试试**：保持服务器运行，开**两个** `nc` 终端同时连它。
>
> ```bash
> # 终端 A
> nc 127.0.0.1 8080
> # 终端 B（另开一个）
> nc 127.0.0.1 8080
> ```
>
> 先在终端 A 敲字，回声正常。然后切到终端 B 敲字——**它没反应！** 只有当你把终端 A 的 `nc` 关掉（`Ctrl+C`）之后，终端 B 才突然「活」过来，开始回声。

为什么会这样？回头看服务器的 `main`：

```rust
for stream in listener.incoming() {
    // ...
    handle_client(stream); // ← 卡在这里！
}
```

`handle_client` 内部是个 `loop`，只要客户端 A 不断开，它就一直在里面 `read`/`write`，**永远不会返回**。而 `main` 里的 `for` 循环必须等 `handle_client` 返回后，才能进入下一轮去 `accept` 客户端 B。

换句话说：**我们的服务器是「单线程 + 阻塞」的，同一时刻只能服务一个客户端**。客户端 B 虽然 TCP 层面连上了（被操作系统的连接队列接住了），但我们的程序根本没空搭理它，它只能干等。

这在现实中当然不能忍——哪有服务器一次只招待一位客人的？

> 💡 **提示**：问题的根子在于「阻塞」：程序卡在 `read` 上等 A 的数据，就没法同时去理 B。破局的思路有好几种，最直接的一种是——**给每个客户端单独派一个「分身」去服务**。这正是[第 8 章](./ch08-multithreaded-server.md)要讲的**多线程**。

---

## 小结

- 用 `cargo new` + `src/bin/` 放多个二进制目标，`cargo run --bin server` / `--bin client` 分别运行，**全程零第三方依赖**。
- 服务器四步走：`bind`（占端口）→ `incoming()`/`accept`（接客，会阻塞等待）→ `read`（收数据）→ `write_all`（回数据）。
- **`read` 返回 `Ok(0)` 代表对方关闭连接**，必须判断，否则会死循环；`read` 到的字节数不等于对方一次 `write` 的量（TCP 是无边界字节流，坑在第 11 章展开）。
- 客户端只需 `connect` 一步，**不用 `bind`**；收发的是字节 `&[u8]`，字符串要 `.as_bytes()` 发、`from_utf8_lossy` 收。
- 用 `nc 127.0.0.1 8080` 就能测试你的服务器，非常方便。
- **本章服务器的致命局限：单线程阻塞，一次只能服务一个客户端。** 第二个客户端只能干等。

下一章，我们用 `std::thread::spawn` 给每个连接开一个线程，让服务器同时招待成百上千位客人——先把「能同时服务」这件事跑通。
