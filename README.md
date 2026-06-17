# 🕵️ tcpdump + Wireshark 抓包分析完整教程

> Comprehensive Packet Capture & Analysis Tutorial — Master Network Troubleshooting with tcpdump and Wireshark

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![tcpdump](https://img.shields.io/badge/tcpdump-4.99+-green)](https://www.tcpdump.org/)
[![Wireshark](https://img.shields.io/badge/Wireshark-4.0+-brightgreen)](https://www.wireshark.org/)

---

## 📖 目录 / Table of Contents

- [一、原理讲解 / Principles](#一原理讲解--principles)
- [二、部署步骤 / Deployment](#二部署步骤--deployment)
  - [Docker 部署 / Docker Deployment](#docker-部署--docker-deployment)
  - [原生安装 / Native Installation](#原生安装--native-installation)
- [三、配置示例 / Configuration Examples](#三配置示例--configuration-examples)
- [四、常用命令 / Common Commands](#四常用命令--common-commands)
- [五、常见问题 / FAQ](#五常见问题--faq)
- [六、高级技巧 / Advanced Tips](#六高级技巧--advanced-tips)
- [☕ 支持 / Support](#-支持--support)

---

## 一、原理讲解 / Principles

### 抓包基本原理 / Packet Capture Fundamentals

网络抓包（Packet Capture）是指通过软件或硬件手段截获网络中传输的数据包，并对其进行分析的过程。其核心原理是**将网络接口设置为混杂模式（Promiscuous Mode）**，从而捕获所有经过该接口的数据包，而不仅仅是发往本机的数据包。

Packet capture is the process of intercepting and analyzing data packets traversing a network. The core principle is placing the **network interface into promiscuous mode**, allowing it to capture all packets passing through, not just those addressed to the local machine.

### 工作流程 / Workflow

```
Application Data → TCP/UDP Segmentation → IP Packetization → 
Data Link Framing → Physical Transmission → Capture Point → 
tcpdump/Wireshark Analysis
```

### tcpdump vs Wireshark

| 特性 / Feature | tcpdump | Wireshark |
|---|---|---|
| 界面 / Interface | 命令行 / CLI | 图形化 / GUI |
| 适用场景 / Use Case | 远程服务器、无桌面环境 | 桌面分析、深度调试 |
| 资源消耗 / Resource Usage | 极低 / Very Low | 中等 / Moderate |
| 过滤能力 / Filtering | BPF 语法 / BPF Syntax | BPF 语法 + 图形化过滤 |
| 协议分析 / Protocol Analysis | 基础 / Basic | 深度 / Deep (3000+ 协议) |
| 实时捕获 / Live Capture | ✅ | ✅ |
| 离线分析 / Offline Analysis | ✅ | ✅ |
| 流追踪 / Stream Follow | ❌ 需手动 | ✅ TCP/UDP/HTTP 流 |

### BPF 过滤语法基础 / BPF Filter Syntax Basics

Berkeley Packet Filter (BPF) 是 tcpdump 和 Wireshark 通用的包过滤语言。其基本语法结构为：

Berkeley Packet Filter (BPF) is the universal packet filtering language for both tcpdump and Wireshark:

```
[protocol] [direction] [host/port/net] [logical operator] [expression]
```

| 元素 / Element | 示例 / Example | 说明 / Description |
|---|---|---|
| 协议 / Protocol | `tcp`, `udp`, `icmp`, `arp` | 匹配指定协议 |
| 方向 / Direction | `src`, `dst`, `src or dst` | 数据包方向 |
| 主机 / Host | `host 192.168.1.1`, `net 10.0.0.0/8` | 源/目标地址 |
| 端口 / Port | `port 80`, `portrange 22-53` | 源/目标端口 |
| 逻辑 / Logic | `and`, `or`, `not` | 组合表达式 |

---

## 二、部署步骤 / Deployment

### Docker 部署 / Docker Deployment

#### 使用 tcpdump Docker 镜像 / Using tcpdump Docker Image

```bash
# 1. 拉取镜像 / Pull image
docker pull corfr/tcpdump

# 2. 捕获本机 eth0 流量 / Capture traffic on local eth0
docker run --rm --net=host --privileged \
  -v /tmp/capture:/capture \
  corfr/tcpdump -i eth0 -w /capture/dump.pcap

# 3. 使用特定过滤器 / Use specific filter
docker run --rm --net=host --privileged \
  -v /tmp/capture:/capture \
  corfr/tcpdump -i eth0 tcp port 80 -w /capture/http.pcap
```

#### 使用 Wireshark Docker / Using Wireshark in Docker

```bash
# 拉取 Linux 无 GUI 版本（用于分析已有 pcap）
# Pull headless Wireshark (tshark) for analyzing existing pcaps
docker pull nzyme/wireshark

# 分析 pcap 文件 / Analyze pcap files
docker run --rm -v /tmp/capture:/data nzyme/wireshark \
  tshark -r /data/dump.pcap -Y "http.request" -T fields -e http.host -e http.request.uri

# Wireshark 完整镜像（需 X11 转发）
# Full Wireshark image (requires X11 forwarding)
docker pull linuxserver/wireshark

# 启动带 GUI 的 Wireshark / Start Wireshark with GUI
docker run -d --name=wireshark \
  -e PUID=1000 -e PGID=1000 \
  -e TZ=Asia/Shanghai \
  -p 3000:3000 \
  -v /tmp/capture:/config \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  linuxserver/wireshark
# 访问 http://localhost:3000 使用 WebGUI / Access via http://localhost:3000
```

#### Docker Compose 方案 / Docker Compose Setup

创建 `docker-compose.yml`:

```yaml
version: '3.8'

services:
  sniffer:
    image: corfr/tcpdump
    container_name: network-sniffer
    network_mode: host
    privileged: true
    volumes:
      - ./captures:/captures
    command: -i eth0 -s 0 -w /captures/$(date +%Y%m%d_%H%M%S).pcap
    restart: unless-stopped
```

```bash
# 启动抓包容器 / Start capture container
docker-compose up -d

# 停止抓包 / Stop capture
docker-compose down
```

### 原生安装 / Native Installation

#### Ubuntu/Debian

```bash
# 安装 tcpdump / Install tcpdump
sudo apt update
sudo apt install -y tcpdump

# 安装 Wireshark / Install Wireshark
sudo apt install -y wireshark

# 将用户加入 wireshark 组（无需 root 即可抓包）
# Add user to wireshark group (capture without root)
sudo usermod -aG wireshark $USER
# 重新登录生效 / Re-login for changes to take effect

# 安装 tshark（Wireshark 命令行工具）
# Install tshark (Wireshark CLI tool)
sudo apt install -y tshark
```

#### CentOS/RHEL/Fedora

```bash
# 安装 tcpdump / Install tcpdump
sudo yum install -y tcpdump
# 或 / or
sudo dnf install -y tcpdump

# 安装 Wireshark / Install Wireshark
sudo yum install -y wireshark
# 或 / or
sudo dnf install -y wireshark

# 添加非 root 抓包权限 / Add non-root capture capability
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/tcpdump
```

#### macOS

```bash
# 使用 Homebrew 安装 / Install via Homebrew
brew install tcpdump wireshark

# 如果安装 GUI 版本 / For GUI version
brew install --cask wireshark
```

---

## 三、配置示例 / Configuration Examples

### 场景 1：捕获 HTTP 流量 / Capture HTTP Traffic

```bash
# 抓取所有 HTTP 请求和响应
# Capture all HTTP requests and responses
sudo tcpdump -i eth0 -nn tcp port 80 -w http_traffic.pcap

# 实时查看 HTTP 请求行
# Live view of HTTP request lines
sudo tcpdump -i eth0 -A -nn 'tcp port 80 and (tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x47455420 or tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x504f5354)'
```

### 场景 2：捕获 DNS 查询 / Capture DNS Queries

```bash
# 抓取所有 DNS 流量 (端口 53)
# Capture all DNS traffic (port 53)
sudo tcpdump -i eth0 -nn -vvv udp port 53

# 只显示 DNS 查询而非响应
# Show only DNS queries (not responses)
sudo tcpdump -i eth0 -nn 'udp port 53 and udp[10:2] & 0x8000 = 0'

# 跟踪特定域名的 DNS 解析
# Track DNS resolution for specific domain
sudo tcpdump -i eth0 -nn 'udp port 53 and host 8.8.8.8'
```

### 场景 3：捕获 TCP 三次握手 / Capture TCP Three-way Handshake

```bash
# 监控 TCP 连接建立过程
# Monitor TCP connection establishment
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & (tcp-syn) != 0 and host 192.168.1.100'

# 仅捕获 SYN 包（发起连接）
# Capture only SYN packets (connection initiation)
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# 捕获 SYN-ACK 包（服务器响应）
# Capture SYN-ACK packets (server response)
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack != 0'

# 捕获 RST 包（连接重置）
# Capture RST packets (connection reset)
sudo tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-rst != 0'
```

### 场景 4：按 IP 和端口过滤 / Filter by IP and Port

```bash
# 特定源 IP / Specific source IP
sudo tcpdump -i eth0 src host 10.0.0.5

# 特定目标 IP / Specific destination IP
sudo tcpdump -i eth0 dst host 172.16.0.1

# 源 IP + 目标端口组合 / Source IP + destination port combo
sudo tcpdump -i eth0 'src host 10.0.0.5 and dst port 3306'

# 排除特定 IP / Exclude specific IP
sudo tcpdump -i eth0 not host 192.168.1.1

# 子网过滤 / Subnet filtering
sudo tcpdump -i eth0 net 10.0.0.0/8
```

### 场景 5：捕获 ICMP (Ping) / Capture ICMP (Ping)

```bash
# 捕获所有 ICMP 流量 / Capture all ICMP traffic
sudo tcpdump -i eth0 icmp

# 仅捕获回显请求 (ping) / Capture only echo requests
sudo tcpdump -i eth0 'icmp[icmptype] = icmp-echo'

# 仅捕获回显响应 (pong) / Capture only echo replies
sudo tcpdump -i eth0 'icmp[icmptype] = icmp-echoreply'

# 带时间戳的详细输出 / Detailed output with timestamps
sudo tcpdump -i eth0 -tttt -vv icmp
```

### 场景 6：捕获 VLAN 和 MPLS 流量 / Capture VLAN & MPLS Traffic

```bash
# 捕获特定 VLAN / Capture specific VLAN
sudo tcpdump -i eth0 vlan 100

# 捕获 MPLS 流量 / Capture MPLS traffic
sudo tcpdump -i eth0 mpls

# 捕获带 VLAN 标签的特定 IP / Capture specific IP with VLAN tag
sudo tcpdump -i eth0 'vlan and host 10.0.0.1'
```

---

## 四、常用命令 / Common Commands

### tcpdump 命令速查表 / tcpdump Command Cheat Sheet

| 命令 / Command | 说明 / Description |
|---|---|
| `tcpdump -i eth0` | 监听 eth0 接口 / Listen on eth0 interface |
| `tcpdump -i any` | 监听所有接口 / Listen on all interfaces |
| `tcpdump -n` | 不解析主机名（更快） / Don't resolve hostnames (faster) |
| `tcpdump -nn` | 不解析主机名和端口名 / Don't resolve hostnames or ports |
| `tcpdump -X` | 以十六进制和 ASCII 显示包 / Hex + ASCII output |
| `tcpdump -A` | 以 ASCII 显示包内容 / Show packet content as ASCII |
| `tcpdump -v` | 详细输出 / Verbose output |
| `tcpdump -vvv` | 最详细输出 / Maximum verbose output |
| `tcpdump -c 100` | 只抓 100 个包 / Capture only 100 packets |
| `tcpdump -s 0` | 抓取完整包（默认 65535 字节） / Full packet capture |
| `tcpdump -s 256` | 只抓每个包前 256 字节 / First 256 bytes of each packet |
| `tcpdump -w file.pcap` | 写入文件 / Write to file |
| `tcpdump -r file.pcap` | 从文件读取 / Read from file |
| `tcpdump -e` | 显示链路层头 / Show link-layer header |
| `tcpdump -q` | 静默模式 / Quiet mode |
| `tcpdump -t` | 不显示时间戳 / Suppress timestamp |
| `tcpdump -tttt` | 人类可读时间戳 / Human-readable timestamp |
| `tcpdump -z gzip` | 自动压缩保存文件 / Auto-compress save files |
| `tcpdump -G 300` | 每 300 秒轮换文件 / Rotate file every 300 seconds |
| `tcpdump -C 100` | 每 100MB 轮换文件 / Rotate file every 100MB |
| `tcpdump -W 10` | 最多保留 10 个轮换文件 / Keep max 10 rotated files |

### 高级管道技巧 / Advanced Pipe Techniques

```bash
# 实时统计各 IP 流量 / Real-time traffic stats by IP
sudo tcpdump -nn -i eth0 -c 10000 | awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -rn

# 实时监控 HTTP 状态码 / Real-time HTTP status code monitoring
sudo tcpdump -nn -A -i eth0 'tcp port 80' 2>/dev/null | grep -E 'HTTP/1\.[01] [0-9]{3}'

# 统计各协议占比 / Protocol distribution stats
sudo tcpdump -nn -i eth0 -c 5000 2>/dev/null | awk -F' ' '{print $2}' | sort | uniq -c | sort -rn

# 持续监控 TCP 重传 / Continuous TCP retransmission monitoring
sudo tcpdump -i eth0 'tcp[tcpflags] & (tcp-retrans) != 0' -nn

# 分析延迟最大的前 10 个连接 / Top 10 highest latency connections
sudo tcpdump -nn -i eth0 'tcp[tcpflags] & (tcp-syn) != 0' -c 10000 2>/dev/null | \
  grep -oP 'IP \K[0-9.]+.[0-9]+ > [0-9.]+.[0-9]+' | sort | uniq -c | sort -rn | head -10
```

### tshark 命令速查 / tshark Command Reference

```bash
# 列出所有接口 / List all interfaces
tshark -D

# 实时捕获 / Live capture
tshark -i eth0

# 读取 pcap 文件 / Read pcap file
tshark -r capture.pcap

# 按协议统计 / Protocol hierarchy statistics
tshark -r capture.pcap -z io,phs

# 提取 HTTP 请求 / Extract HTTP requests
tshark -r capture.pcap -Y "http.request" -T fields -e http.host -e http.request.uri

# 提取 DNS 查询 / Extract DNS queries
tshark -r capture.pcap -Y "dns.qry.name" -T fields -e dns.qry.name

# 追踪 TCP 流 / Follow TCP stream
tshark -r capture.pcap -z follow,tcp,ascii,0

# 导出对象（HTTP 文件） / Export objects (HTTP files)
tshark -r capture.pcap --export-objects "http,/tmp/exported"

# 统计会话 / Conversation statistics
tshark -r capture.pcap -z conv,tcp

# IO 图表数据 / IO graph data
tshark -r capture.pcap -z io,stat,1
```

---

## 五、常见问题 / FAQ

### Q1: 为什么 tcpdump 显示 "permission denied"?

**原因**: 抓包需要 `CAP_NET_RAW` 和 `CAP_NET_ADMIN` 权限。

**解决 / Solution**:

```bash
# 使用 sudo / Use sudo
sudo tcpdump -i eth0

# 或给予 tcpdump 必要的 capability
# Or grant tcpdump the required capability
sudo setcap cap_net_raw,cap_net_admin+eip /usr/sbin/tcpdump
```

### Q2: 非 root 用户如何抓包？

**方法 / Method**:

```bash
# 1. 安装 Wireshark 时自动创建 wireshark 组
# The wireshark group is auto-created during installation

# 2. 将自己加入该组 / Add yourself to the group
sudo usermod -aG wireshark $USER

# 3. 退出后重新登录 / Logout and re-login

# 4. 使用 dumpcap（Wireshark 的抓包引擎）
# Use dumpcap (Wireshark's capture engine)
dumpcap -i eth0 -w capture.pcap
```

### Q3: 捕获文件太大怎么办？

**方法 / Methods**:

```bash
# 1. 使用轮换捕获 / Use rotating capture
tcpdump -i eth0 -w daily_capture.pcap -G 3600 -W 24

# 2. 限制每个包大小 / Limit packet size
tcpdump -i eth0 -s 256 -w sample.pcap

# 3. 使用更精确的过滤器 / Use more precise filters
tcpdump -i eth0 'tcp port 80 and host example.com' -w filtered.pcap

# 4. 压缩文件 / Compress files
tcpdump -i eth0 -w capture.pcap -z gzip
```

### Q4: 如何分析 HTTPS/TLS 流量？

**方法 / Methods**:

```bash
# 1. 捕获 TLS 握手信息（证书、SNI 等）
# Capture TLS handshake info (certificates, SNI, etc.)
tcpdump -i eth0 'tcp port 443' -nn -vvv -X

# 2. 提取 SNI（服务器名称指示）
# Extract SNI (Server Name Indication)
tcpdump -i eth0 -nn 'tcp port 443 and tcp[((tcp[12:1] & 0xf0) >> 2):4] = 0x16030100' -X

# 3. 设置 SSLKEYLOGFILE 环境变量解密
# Set SSLKEYLOGFILE env var for decryption
export SSLKEYLOGFILE=/tmp/keys.log
# 然后在 Wireshark 中加载该文件
# Then load this file in Wireshark: Edit → Preferences → Protocols → TLS → Pre-Master-Secret log filename
```

### Q5: WireGuard/IPSec 流量如何抓包？

**回答**: VPN 加密的流量在隧道接口上可以抓明文包，在物理接口上抓的是加密包。

```bash
# 物理接口：加密流量 / Physical interface: encrypted traffic
sudo tcpdump -i eth0 udp port 51820 -nn

# 隧道接口：明文流量 / Tunnel interface: decrypted traffic
sudo tcpdump -i wg0 -nn

# 同时抓两个接口 / Capture both interfaces concurrently
sudo tcpdump -i any -nn 'host 10.0.0.1 or udp port 51820'
```

### Q6: 如何找到网络中带宽占用最高的 IP？

```bash
# 方法 1：按字节统计 / Method 1: Count by bytes
sudo tcpdump -nn -i eth0 -c 10000 2>/dev/null | \
  awk '{for(i=1;i<=NF;i++) if($i ~ /^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/ && $i !~ /255$/) print $i}' | \
  sort | uniq -c | sort -rn | head -20

# 方法 2：使用 nethogs 工具 / Method 2: Use nethogs
sudo nethogs eth0

# 方法 3：使用 iftop / Method 3: Use iftop
sudo iftop -i eth0 -n
```

### Q7: tcpdump 输出中的标志位含义？

```
[S] = SYN — 连接发起 / Connection initiation
[S.] = SYN-ACK — 连接确认 / Connection acknowledgment
[.] = ACK — 确认 / Acknowledgment
[F] = FIN — 连接结束 / Connection termination
[F.] = FIN-ACK — 结束确认 / Termination acknowledgment
[P] = PUSH — 推送数据 / Data push
[R] = RST — 连接重置 / Connection reset
[R.] = RST-ACK — 重置确认 / Reset acknowledgment
[FP] = FIN+PUSH — 结束并推送 / Finish with push
[.] = (无标志) / (No flags) — Keep-alive 或窗口更新 / Keep-alive or window update
```

### Q8: Wireshark 常用显示过滤器？

| 过滤器 / Filter | 说明 / Description |
|---|---|
| `http` | 仅 HTTP 流量 / Only HTTP traffic |
| `tcp.port == 443` | TCP 端口 443 / TCP port 443 |
| `ip.addr == 192.168.1.1` | 特定 IP / Specific IP |
| `tcp.analysis.retransmission` | 重传包 / Retransmitted packets |
| `tcp.analysis.flags` | 异常 TCP 标志 / Abnormal TCP flags |
| `dns.qry.name contains "example"` | 包含特定域名的 DNS / DNS with specific domain |
| `tls.handshake.type == 1` | TLS Client Hello |
| `icmp.type == 8` | ICMP Echo Request (Ping) |
| `frame.time_delta > 1` | 帧间隔大于 1 秒 / Frame delta > 1 second |
| `tcp.window_size == 0` | 零窗口通告 / Zero window advertisement |

### Q9: 如何捕获特定应用程序的流量？

```bash
# 方法 1：找到应用的 PID 再过滤端口
# Method 1: Find PID, then filter by port
PID=$(pgrep -f "nginx")
ss -tnp | grep $PID

# 方法 2：使用 netstat 找到端口
# Method 2: Use netstat to find ports
netstat -tlnp | grep $PID

# 方法 3：使用 cilium 或 eBPF 工具（高级）
# Method 3: Use cilium or eBPF tools (advanced)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_sendto { printf("%d %s\n", pid, comm); }'
```

### Q10: 如何长时间后台抓包？

```bash
# nohup 方式在后台运行 / Run in background with nohup
nohup sudo tcpdump -i eth0 -s 0 \
  -w /data/capture_$(date +%Y%m%d).pcap \
  -G 86400 -W 7 \
  'not arp and not icmp' \
  > /dev/null 2>&1 &

# 使用 systemd 服务（推荐） / Use systemd service (recommended)
sudo cat > /etc/systemd/system/tcpdump.service << 'EOF'
[Unit]
Description=Network Packet Capture Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/sbin/tcpdump -i eth0 -s 0 -G 3600 -W 24 -w /data/capture_%Y%m%d_%H%M%S.pcap
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now tcpdump.service
```

---

## 六、高级技巧 / Advanced Tips

### 使用 eBPF 增强抓包 / Enhanced Capture with eBPF

现代 Linux 内核支持 eBPF (Extended Berkeley Packet Filter)，可实现高性能、可编程的包处理：

Modern Linux kernels support eBPF for high-performance, programmable packet processing:

```bash
# 安装 bpftool / Install bpftool
sudo apt install -y linux-tools-common linux-tools-$(uname -r)

# 列出现有 BPF 程序 / List existing BPF programs
sudo bpftool prog list

# 使用 bpftrace 跟踪网络事件 / Trace network events with bpftrace
sudo apt install -y bpftrace
sudo bpftrace -e 'kprobe:tcp_connect { printf("Connect: %s -> %d\n", comm, pid); }'
```

### 使用 Zeek (Bro) 进行流量分析 / Traffic Analysis with Zeek

Zeek（原名 Bro）是一个强大的网络分析框架：

```bash
# Docker 部署 Zeek / Deploy Zeek with Docker
docker pull zeek/zeek
docker run --rm --net=host --privileged \
  -v $(pwd)/logs:/logs \
  zeek/zeek -i eth0 /logs

# 分析 Zeek 日志 / Analyze Zeek logs
cat logs/conn.log | zeek-cut uid proto service duration orig_bytes resp_bytes
cat logs/http.log | zeek-cut host uri status_code
cat logs/dns.log | zeek-cut query rcode
```

### 使用 nDPI 进行深度包检测 / Deep Packet Inspection with nDPI

```bash
# Docker 部署 nDPI / Deploy nDPI with Docker
docker pull ntop/ndpi
docker run --rm --net=host --privileged ntop/ndpi ndpiReader -i eth0
```

### 性能优化 / Performance Optimization

| 优化项 / Optimization | 方法 / Method | 效果 / Effect |
|---|---|---|
| 环形缓冲区 / Ring Buffer | `tcpdump -B 4096` (默认 2048KB) | 减少丢包 / Reduce drops |
| 内核包过滤 / Kernel Filtering | 使用精确 BPF 表达式 | 减少用户态拷贝 |
| 禁用 DNS 解析 / Disable DNS | `-nn` 参数 | 提升 30-50% 性能 |
| 限制包大小 / Limit Size | `-s 256` | 减少磁盘 I/O |
| 使用 PF_RING / Use PF_RING | 安装 PF_RING 驱动 | 零拷贝捕获 |
| 使用 AF_PACKET v3 | Linux 3.2+ 默认支持 | 批量包处理 |

### 大数据包分析 / Large-Scale Packet Analysis

```bash
# 使用 split 分片 / Split with pcap_split
# 安装 / Install: apt install pcaputils
pcap_split -f large_capture.pcap -o split/ -p part

# 使用 Wireshark 的 editcap 裁剪
# Use Wireshark editcap to trim
editcap -c 5000 large_capture.pcap small_parts.pcap  # 每 5000 包一个文件

# 合并多个 pcap / Merge multiple pcaps
mergecap -w merged.pcap part1.pcap part2.pcap part3.pcap

# 时间范围裁剪 / Time range trimming
editcap -A "2024-01-01 10:00:00" -B "2024-01-01 11:00:00" big.pcap one_hour.pcap
```

---

## 📚 推荐资源 / Recommended Resources

- [tcpdump 官方手册 / Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [Wireshark 官方文档 / Official Documentation](https://www.wireshark.org/docs/)
- [Wireshark 展示过滤器参考 / Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [BPF 语法指南 / BPF Syntax Guide](https://biot.com/capstats/bpf.html)
- [CloudShark — 在线 pcap 分析 / Online pcap analysis](https://www.cloudshark.org/)
- [PacketLife — 抓包技巧 / Packet capture tips](https://packetlife.net/)

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**
```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
