# Rust 网络编程：从入门到精通

一本面向零基础读者的 Rust 网络编程教程（mdBook），从网络基础讲起，逐步深入二进制协议设计，最终开发高性能生产级网络程序。

📖 **在线阅读**：<https://zhenbodou.github.io/netbook/>

## 内容结构

- **第一部分 · 网络基础**：网络编程是什么、TCP/IP 分层、IP/端口/Socket、TCP vs UDP、字节序与编码
- **第二部分 · 用 Rust 写第一个网络程序**：`std::net`、TCP/UDP echo、多线程服务器、阻塞 IO 的极限
- **第三部分 · 设计二进制协议**：粘包/拆包、分帧、自定义协议、`bytes`、`nom`、序列化
- **第四部分 · 异步网络编程（Tokio）**：C10K、Future/async/await、Tokio、Codec/Framed、并发模式
- **第五部分 · 高性能生产级服务**：优雅关闭、超时/心跳/背压、错误处理、TLS、可观测性、压测调优、聊天服务器实战、部署运维

## 本地构建

```bash
# 安装 mdBook
cargo install mdbook

# 本地预览
mdbook serve --open

# 构建静态站点（输出到 book/）
mdbook build
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动用 mdBook 构建并发布到 GitHub Pages（见 `.github/workflows/deploy.yml`）。
