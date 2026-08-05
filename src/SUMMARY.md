# 目录

[前言：写在最前面](README.md)

---

# 第一部分 · 网络基础（零基础也能懂）

- [第 1 章 网络编程到底是什么](part1/ch01-what-is-network-programming.md)
- [第 2 章 数据是怎么在网上跑的：TCP/IP 分层模型](part1/ch02-tcp-ip-model.md)
- [第 3 章 三个核心概念：IP、端口与 Socket](part1/ch03-ip-port-socket.md)
- [第 4 章 TCP 与 UDP：两种传输方式](part1/ch04-tcp-vs-udp.md)
- [第 5 章 字节、字节序与文本编码](part1/ch05-bytes-and-encoding.md)

# 第二部分 · 用 Rust 写第一个网络程序

- [第 6 章 Rust 标准库 std::net 概览](part2/ch06-std-net-overview.md)
- [第 7 章 手写第一个 TCP Echo 服务器与客户端](part2/ch07-first-tcp-echo.md)
- [第 8 章 用多线程同时服务多个客户端](part2/ch08-multithreaded-server.md)
- [第 9 章 UDP 编程实战](part2/ch09-udp.md)
- [第 10 章 阻塞式 IO 的极限与线程池](part2/ch10-blocking-io-limits.md)

# 第三部分 · 处理字节流：设计二进制协议

- [第 11 章 缓冲、粘包与拆包问题](part3/ch11-buffering-and-framing-problem.md)
- [第 12 章 分帧（Framing）：长度前缀与分隔符](part3/ch12-framing.md)
- [第 13 章 设计属于你自己的二进制协议](part3/ch13-design-binary-protocol.md)
- [第 14 章 用 bytes 高效操作缓冲区](part3/ch14-bytes-crate.md)
- [第 15 章 用 nom 优雅地解析协议](part3/ch15-nom-parsing.md)
- [第 16 章 序列化：手写、serde 与 bincode](part3/ch16-serialization.md)

# 第四部分 · 异步网络编程（Tokio）

- [第 17 章 为什么需要异步：C10K 问题](part4/ch17-why-async-c10k.md)
- [第 18 章 Future 与 async/await 的原理](part4/ch18-future-async-await.md)
- [第 19 章 Tokio 入门](part4/ch19-tokio-intro.md)
- [第 20 章 写一个异步 Echo 服务器](part4/ch20-async-echo.md)
- [第 21 章 codec 与 Framed：把协议接到异步 IO](part4/ch21-codec-framed.md)
- [第 22 章 异步并发模式：任务、通道与共享状态](part4/ch22-async-concurrency-patterns.md)

# 第五部分 · 打造高性能生产级服务

- [第 23 章 连接管理与优雅关闭](part5/ch23-connection-management-shutdown.md)
- [第 24 章 超时、心跳与背压](part5/ch24-timeout-heartbeat-backpressure.md)
- [第 25 章 健壮的错误处理](part5/ch25-error-handling.md)
- [第 26 章 TLS 加密通信（rustls）](part5/ch26-tls.md)
- [第 27 章 可观测性：日志、tracing 与 metrics](part5/ch27-observability.md)
- [第 28 章 性能调优与压测](part5/ch28-performance-tuning.md)
- [第 29 章 综合实战：从零实现一个迷你聊天服务器](part5/ch29-capstone-chat-server.md)
- [第 30 章 部署、运维与安全清单](part5/ch30-deployment-ops.md)

---

# 附录

- [附录 A 常用网络 crate 速查](appendix/a-crates-cheatsheet.md)
- [附录 B 网络调试工具：nc、tcpdump 与 Wireshark](appendix/b-debug-tools.md)
- [附录 C 术语表](appendix/c-glossary.md)
