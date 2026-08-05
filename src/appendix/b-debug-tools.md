# 附录 B 网络调试工具：nc、tcpdump 与 Wireshark

写网络程序，一半时间在写代码，另一半在**排查为什么连不上、为什么收到的字节不对**。本附录汇总最常用的命令行与图形工具，每个给出用途、安装、示例命令，以及在本书场景下怎么用。

> 💡 **提示**：调试网络问题的黄金顺序是「**从下往上、从外往里**」：先确认端口在监听（`ss`/`lsof`）→ 再确认能连上（`nc`/`telnet`）→ 再看字节对不对（`tcpdump`/Wireshark）→ 最后才怀疑业务逻辑。

## B.1 nc / ncat：瑞士军刀

**用途**：手动建立 TCP/UDP 连接，充当临时客户端或服务器，测试收发字节。是验证网络程序最快的工具。

**安装**：

| 平台 | 命令 |
|---|---|
| macOS | 系统自带 `nc`；`brew install nmap` 得到功能更全的 `ncat` |
| Debian/Ubuntu | `sudo apt install netcat-openbsd`（或 `ncat`：`sudo apt install ncat`） |
| Fedora/RHEL | `sudo dnf install nmap-ncat` |

**常用命令**：

```bash
# 当客户端：连到本地 8080 端口，键盘输入即发送，收到的原样打印
nc 127.0.0.1 8080

# 当服务器：监听 8080，等一个连接进来（-l 监听，-k 让 ncat 连接断开后继续监听）
nc -l 8080
ncat -lk 8080

# UDP 模式（-u）：测试 UDP 服务
nc -u 127.0.0.1 9000

# 端口连通性探测（-z 只扫描不发数据，-v 打印结果）
nc -zv 127.0.0.1 8080

# 发一段固定内容后立即读回复（配合管道）
printf 'ping\n' | nc 127.0.0.1 8080
```

**本书场景**：写完 [第 7 章](../part2/ch07-first-tcp-echo.md) 的 echo 服务器后，先别急着写客户端——直接 `nc 127.0.0.1 8080`，敲一行字看它是否原样回显。服务器还没写好时，也可以用 `nc -l 8080` 假扮服务器，让你的客户端连上来调试。

> ⚠️ **坑**：macOS 自带的 `nc`（BSD 版）和 Linux 的 `netcat-openbsd`、`ncat` 参数不完全一致（比如 `-k`、`-c` 行为不同）。脚本里最好统一用 `ncat`。

## B.2 telnet：老牌文本协议测试

**用途**：交互式连 TCP 端口，特别适合测试**基于文本行**的协议（HTTP、SMTP、Redis 等），手敲命令看回复。

**安装**：`brew install telnet` / `sudo apt install telnet`（很多系统已弃用，可用 `nc` 代替）。

```bash
telnet 127.0.0.1 8080
# 连上后手敲：
GET / HTTP/1.0
（回车两次）
```

> 💡 **提示**：`telnet` 能做的 `nc` 基本都能做，且 `nc` 更适合二进制。新手记住 `nc` 一个就够。

## B.3 curl：测 HTTP / TLS

**用途**：命令行 HTTP 客户端，测你写的 HTTP 服务、看响应头、验证 TLS 握手与证书。

**安装**：绝大多数系统自带；否则 `brew install curl` / `sudo apt install curl`。

```bash
# 看完整请求/响应过程（-v 详细）
curl -v http://127.0.0.1:8080/

# 只看响应头（-I 发 HEAD 请求）
curl -I http://127.0.0.1:8080/

# POST JSON
curl -X POST http://127.0.0.1:8080/api \
  -H 'Content-Type: application/json' \
  -d '{"name":"tcp"}'

# 测自签名 TLS 服务：-k 跳过证书校验，--cacert 指定自己的 CA
curl -v https://127.0.0.1:8443/ -k
curl -v https://127.0.0.1:8443/ --cacert ca.pem
```

**本书场景**：测 [第 23 章](../part5/ch26-tls.md) 的 TLS 服务时，`curl -v https://... -k` 能直接打印握手过程和协商出的 TLS 版本、加密套件。

## B.4 ping / traceroute：连通性与路径

**用途**：`ping` 测主机是否可达、往返延迟；`traceroute` 看数据包经过哪些路由跳。

```bash
ping 8.8.8.8              # Ctrl+C 结束，看丢包率和 RTT
ping -c 4 example.com     # 只发 4 个包

traceroute example.com    # Linux/macOS
tracert example.com       # Windows
```

> ⚠️ **坑**：`ping`/`traceroute` 走的是 ICMP，很多服务器和防火墙会**屏蔽 ICMP**。ping 不通不代表服务不可用，还得用 `nc -zv` 测具体端口。

## B.5 ss / netstat：看监听端口与连接状态

**用途**：列出本机在监听哪些端口、有哪些连接、处于什么状态（`LISTEN`、`ESTABLISHED`、`TIME_WAIT`…）。`ss` 是 `netstat` 的现代替代品，更快。

```bash
# 列出所有 TCP 监听端口，含进程名（Linux）
ss -tlnp
#  -t TCP  -l 只看 LISTEN  -n 数字显示端口  -p 显示进程

# 看所有 TCP 连接及状态
ss -tan

# 过滤某个端口
ss -tanp '( sport = :8080 or dport = :8080 )'

# 老系统用 netstat
netstat -tlnp        # Linux
netstat -an -p tcp   # macOS（macOS 无 -p 显示进程，改用 lsof）
```

**本书场景**：服务启动后 `ss -tlnp | grep 8080` 确认它真的在监听、监听在 `0.0.0.0` 还是仅 `127.0.0.1`（远程连不上常因为只绑了本地回环）。观察大量 `TIME_WAIT` 可帮助理解 [第 8 章](../part1/ch04-tcp-vs-udp.md) 讲的连接关闭状态机。

## B.6 lsof -i：查端口占用（排查 Address already in use）

**用途**：查哪个进程占用了某端口，专治启动时报 `Address already in use`。

```bash
# 谁占用了 8080
lsof -i :8080

# 只看 TCP，含监听
lsof -iTCP -sTCP:LISTEN -n -P

# 找到 PID 后杀掉（确认是自己的僵尸进程再杀！）
kill -9 <PID>
```

> ⚠️ **坑**：`Address already in use`（`EADDRINUSE`）通常有两种原因：
> 1. **上一个进程没退干净**——用 `lsof -i :端口` 找到并结束它。
> 2. **端口处于 `TIME_WAIT`**——重启服务时端口还没释放。开发期可在 socket 上设置 `SO_REUSEADDR`（用 `socket2` crate，见 [附录 A](./a-crates-cheatsheet.md)），Tokio 的 `TcpSocket` 也提供 `set_reuseaddr`。

## B.7 tcpdump：命令行抓包

**用途**：在终端抓取并显示流经网卡的数据包，适合服务器上没有图形界面时排查。

**安装**：多数 Linux 自带；macOS 自带；否则 `sudo apt install tcpdump`。

```bash
# 抓本地回环上 8080 端口的包（-i 指定网卡；本地通信走 lo/lo0）
sudo tcpdump -i lo0 -n port 8080          # macOS 回环是 lo0
sudo tcpdump -i lo  -n port 8080          # Linux 回环是 lo

# 常用选项组合：-n 不解析主机名/端口名，-X 同时以十六进制+ASCII 显示负载
sudo tcpdump -i lo0 -nX port 8080

# 抓包存文件，之后用 Wireshark 打开分析
sudo tcpdump -i lo0 -w capture.pcap port 8080
```

**读懂输出**：一行典型输出

```
12:00:01.123456 IP 127.0.0.1.54321 > 127.0.0.1.8080: Flags [S], seq 0, win 65535, length 0
```

| 字段 | 含义 |
|---|---|
| `12:00:01.123456` | 时间戳 |
| `127.0.0.1.54321 > 127.0.0.1.8080` | 源 IP.端口 → 目的 IP.端口 |
| `Flags [S]` | TCP 标志位：`S`=SYN、`.`=ACK、`P`=PSH、`F`=FIN、`R`=RST |
| `seq 0` / `ack 1` | 序列号 / 确认号 |
| `win 65535` | 接收窗口大小 |
| `length 0` | 负载字节数（0 表示纯控制包，如握手） |

连续三行 `Flags [S]` → `Flags [S.]` → `Flags [.]` 就是经典的 **TCP 三次握手**。

> ⚠️ **坑**：本机之间（`127.0.0.1`）的流量**只走回环网卡**，一定要 `-i lo0`（macOS）或 `-i lo`（Linux），指定 `-i en0`/`eth0` 是抓不到的。

## B.8 Wireshark：图形化抓包分析

**用途**：`tcpdump` 的图形化增强版，能可视化每个包、按协议解码、跟踪整条 TCP 流。分析自定义二进制协议时几乎必备。

**安装**：官网 <https://www.wireshark.org> 下载；macOS `brew install --cask wireshark`；Ubuntu `sudo apt install wireshark`。

**基本用法**：

1. 选择网卡开始抓包（本地测试选 `Loopback: lo0` / `Loopback: lo`）。
2. 在顶部**显示过滤器**输入框里过滤，例如：
   - `tcp.port == 8080` —— 只看 8080 的流量
   - `tcp.flags.syn == 1` —— 只看含 SYN 的握手包
   - `ip.addr == 127.0.0.1 && tcp.port == 8080`
3. 右键任意一个包 → **Follow → TCP Stream**，把一整条连接的收发字节按时间拼在一起，客户端与服务器数据用不同颜色区分。
4. 底部**字节面板**同时显示十六进制和 ASCII——分析自定义协议时，可对照你的「长度前缀 + 负载」格式（见 [第 22 章](../part4/ch21-codec-framed.md)），逐字节核对分帧是否正确。

**看三次握手**：过滤 `tcp.flags.syn==1 || tcp.flags.fin==1`，就能清楚看到 SYN、SYN-ACK、ACK 建立连接，以及 FIN/ACK 关闭连接的全过程，配合 [第 8 章](../part1/ch04-tcp-vs-udp.md) 阅读效果最佳。

> 💡 **提示**：`tcpdump -w capture.pcap` 在服务器上抓包，拷回本地用 Wireshark 打开——服务器抓包 + 本地分析是运维常用组合。

## B.9 openssl s_client：测 TLS 握手与证书

**用途**：手动发起一次 TLS 握手，打印协商结果、服务器证书链，排查 TLS 问题。

```bash
# 连接并显示证书链、协议版本、加密套件
openssl s_client -connect 127.0.0.1:8443

# 指定 SNI 主机名（虚拟主机/证书按域名区分时必需）
openssl s_client -connect example.com:443 -servername example.com

# 只看服务器证书内容
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  | openssl x509 -noout -text

# 强制某个 TLS 版本，排查版本协商问题
openssl s_client -connect 127.0.0.1:8443 -tls1_3
```

**读输出重点**：`Protocol` 行看协商出的 TLS 版本；`Cipher` 看加密套件；`Verify return code` 为 `0 (ok)` 表示证书校验通过，自签名证书会看到 `18 (self signed certificate)` 之类的非零码。

**本书场景**：调试 [第 23 章](../part5/ch26-tls.md) 用 `rustls` 搭的 TLS 服务时，`openssl s_client` 能独立于你的客户端验证「服务器证书和握手本身」有没有问题，快速把锅从服务器和客户端里分离出来。

## B.10 实操建议：用抓包观察第 7 章 echo 程序收发字节

把工具串起来，完整走一遍 [第 7 章](../part2/ch07-first-tcp-echo.md) echo 程序的调试流程：

1. **启动服务**：`cargo run`，让 echo 服务器监听 `127.0.0.1:8080`。
2. **确认在监听**：另开一个终端 `ss -tlnp | grep 8080`（macOS 用 `lsof -i :8080`），确认端口和进程都对。
3. **开始抓包**：再开一个终端

   ```bash
   sudo tcpdump -i lo0 -nX port 8080     # macOS；Linux 用 -i lo
   ```
4. **制造流量**：回到第一个空闲终端

   ```bash
   printf 'hello\n' | nc 127.0.0.1 8080
   ```
5. **观察结果**：
   - `nc` 那侧应原样回显 `hello`。
   - `tcpdump` 那侧能看到：三次握手（`[S]`/`[S.]`/`[.]`）→ 一个带 `[P.]` 且 `length 6` 的包（客户端发的 `hello\n`）→ 服务器回一个同样 `length 6` 的包（echo 回来的字节）→ 最后 `[F.]` 关闭连接。`-X` 会在负载区打印出 `hello` 的 ASCII。
6. **进阶**：改用 `tcpdump -w echo.pcap port 8080` 存包，再用 Wireshark 打开，**Follow TCP Stream** 直观对照发出去和收回来的字节完全一致——这就从抓包层面证明了 echo 逻辑正确。

> 💡 **提示**：抓包时看到发出 6 字节、却分两次收到（比如先 4 后 2），正好是理解 [第 11 章](../part3/ch12-framing.md) **粘包/拆包**问题的第一手素材——TCP 是字节流，不保证一次 `read` 对应一次 `write`。
