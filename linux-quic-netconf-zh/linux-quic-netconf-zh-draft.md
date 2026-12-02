# Linux QUIC：动机、设计与应用

## 动机（Motivation）

### 1. QUIC 的主要特点

QUIC 是一种基于 UDP 的现代传输协议，主要特点包括：

- **传输层与 TLS 握手相结合**：QUIC 将 TLS 1.3 集成到传输协议中，提供安全的连接建立机制。
- **多路复用（Multiplexed Streams）**：在单个连接上支持多个独立的数据流，避免 TCP 层队头阻塞（Head-of-Line Blocking）。
- **连接迁移（Connection Migration）**：使用连接 ID（Connection ID）标识连接，而不是依赖 IP 地址和端口号，使连接能够在网络切换时继续保持。

### 2. 内核子系统的应用需求

将 QUIC 引入 Linux 内核，可以为内核态网络应用提供统一的安全传输层，潜在应用包括：

- **SMB**
- **NFS**
- **NVMe**

### 3. 标准 Socket 接口

通过标准 Socket API，为用户态和内核态应用提供统一的 QUIC 接入方式，使现有 TLS/TCP 应用能够以熟悉的编程模型轻松使用 QUIC。

#### 用户态应用

**kTLS -> QUIC**

```diff
 #include <gnutls/abstract.h>
 
 Server:
 
 {
-	listenfd = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
+	listenfd = socket(AF_INET, SOCK_STREAM, IPPROTO_QUIC);
 	bind(listenfd, (struct sockaddr *)&saddr, sizeof(saddr));
 	listen(listenfd, 1);
 	sockfd = accept(listenfd, NULL, NULL);
 
 	global_init();
 	gnutls_certificate_allocate_credentials(&x509_cred);
 	gnutls_certificate_set_x509_key_mem(x509_cred, &serv_cert,
 					    &serv_key, GNUTLS_X509_FMT_PEM);
 	gnutls_init(&session, GNUTLS_SERVER);
 	gnutls_handshake_set_timeout(session, 0);
 	gnutls_priority_set_direct(session, PRIO, NULL);
 	gnutls_credentials_set(session, GNUTLS_CRD_CERTIFICATE, x509_cred);
 	gnutls_transport_set_int(session, sockfd);
 
-	gnutls_handshake(session);
+	gnutls_quic_handshake(session);
 
 	gnutls_deinit(session);
 	gnutls_certificate_free_credentials(x509_cred);
 	gnutls_global_deinit();
 
-	send(sockfd, buf, sizeof(buf), 0);
+	send(sockfd, buf, sizeof(buf), (MSG_SYN | MSG_FIN));
 	recv(sockfd, NULL, 0, 0);
 
 	close(sockfd);
 	close(listenfd);
 }
 
 Client:
 
 {
-	sockfd = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);
+	sockfd = socket(AF_INET, SOCK_STREAM, IPPROTO_QUIC);
 	connect(sockfd, (struct sockaddr *)&saddr, addrlen);
 
 	global_init();
 	gnutls_certificate_allocate_credentials(&x509_cred);
 	gnutls_init(&session, GNUTLS_CLIENT);
 	gnutls_handshake_set_timeout(session, 0);
 	gnutls_priority_set_direct(session, PRIO, NULL);
 	gnutls_credentials_set(session, GNUTLS_CRD_CERTIFICATE, x509_cred);
 
 	gnutls_transport_set_int(session, sockfd);
-	gnutls_handshake(session);
+	gnutls_quic_handshake(session);
 
 	gnutls_deinit(session);
 	gnutls_certificate_free_credentials(x509_cred);
 	gnutls_global_deinit();
 
 	recv(sockfd, buf, sizeof(buf), 0);
 
 	close(sockfd);
 }
```


#### 内核态应用

**kTLS -> QUIC**

```diff
 #include <net/handshake.h>
 
 Server:
 
 {
-	__sock_create(&init_net, family, SOCK_STREAM, IPPROTO_TCP, &sock, 1);
+	__sock_create(&init_net, family, SOCK_STREAM, IPPROTO_QUIC, &sock, 1);
 	quic_test_bind_device(sock->sk, dev);
 	kernel_bind(sock, (void *)&la, sizeof(la));
 	kernel_listen(sock, 1);
 	kernel_accept(sock, &newsock, 0);
 	filp = sock_alloc_file(newsock, 0, NULL);
 
 	tls_server_hello_x509(&args, gfp);
 
-	outmsg.msg_flags = 0;
+	outmsg.msg_flags = (MSG_QUIC_STREAM_NEW | MSG_QUIC_STREAM_FIN);
 	kernel_sendmsg(sock, &outmsg, &iov, 1, len);
 	kernel_recvmsg(sock, &inmsg, &iov, 1, len, (int)(*flags));
 
 	fput(filp);
 	sock_release(sock);
 }
 
 Client:
 
 {
-	__sock_create(&init_net, family, SOCK_STREAM, IPPROTO_TCP, &sock, 1);
+	__sock_create(&init_net, family, SOCK_STREAM, IPPROTO_QUIC, &sock, 1);
 	kernel_connect(sock, (void *)&ra, sizeof(ra), 0);
 	filp = sock_alloc_file(sock, 0, NULL);
 
 	tls_client_hello_x509(&args, gfp);
 
 	kernel_recvmsg(sock, &inmsg, &iov, 1, len, (int)(*flags));
 	fput(filp);
 }
```

### 4. 性能优化

将 QUIC 实现引入内核，可以进一步优化内核态应用的数据传输路径：

- **减少系统调用开销（Syscall Overhead）**：内核态应用可以直接使用内核 Socket API，避免不必要的用户态与内核态切换。
- **减少数据拷贝（Data Movement）**：数据可以在内核子系统与 QUIC 协议栈之间直接传递，减少不必要的数据拷贝。
- **支持网卡加密 Offload（NIC Crypto Offload）**：利用网卡的加密能力，降低 CPU 加密开销。

### 5. 基于 ALPN 的应用分发

利用 TLS ALPN（Application-Layer Protocol Negotiation），可以在同一个 QUIC 监听端口上支持不同的上层应用协议。

例如：

- `listen(PORT: 443 | ALPN: smbd)`
- `listen(PORT: 443 | ALPN: ksmbd)`
- `listen(PORT: 443 | ALPN: h3)`

这样可以通过 ALPN 在连接建立阶段识别应用协议，并将连接分发给相应的内核子系统或不同进程的用户态应用。

---

## 设计（Design）

### 1. 整体架构

```text
  ┌──────┐  ┌──────┐
  │Samba │  │ Curl │ ...
  └──────┘  └──────┘
  ┌──────────────────────────────────────────┐
  │           gnutls_quic_handshake()        │<─────────────┐
  └──────────────────────────────────────────┘       ┌─────────────┐
   {send/recvmsg()}      {set/getsockopt()}          │    tlshd    │
   [CMSG handshake_info] [SOCKOPT_CRYPTO_SECRET]     └─────────────┘
                         [SOCKOPT_TRANSPORT_PARAM_EXT]    │   ^
                │ ^                  │ ^                  │   │
  Userspace     │ │                  │ │                  │   │
  ──────────────│─│──────────────────│─│──────────────────│───│───────
  Kernel        │ │                  │ │                  │   │
                v │                  v │                  v   │
  ┌──────────────────┬───────────────────────┐       ┌─────────────┐
  │ protocol, timer, │ socket (IPPROTO_QUIC) │<──┐   │ handshake   │
  │                  ├───────────────────────┤   │   │netlink APIs │
  │ common, family,  │ outqueue  |  inqueue  │   │   └─────────────┘
  │                  ├───────────────────────┤   │      │       │
  │ stream, connid,  │         frame         │   │   ┌─────┐ ┌─────┐
  │                  ├───────────────────────┤   │   │     │ │     │
  │ path, pnspace,   │         packet        │   │───│ SMB │ │ NFS │...
  │                  ├───────────────────────┤   │   │     │ │     │
  │ cong, crypto     │       UDP tunnels     │   │   └─────┘ └─────┘
  └──────────────────┴───────────────────────┘   └──────┴───────┘
```

- QUIC 协议栈位于内核网络子系统中，主要负责传输协议处理、连接管理、数据流管理、拥塞控制和加密数据处理。
- 用户态 GnuTLS 与内核 QUIC Socket 协作完成 TLS 握手。
- 对于内核态应用，`tlshd` 通过内核握手 Netlink API 提供 TLS 握手服务。

### 2. QUIC Socket

- **协议号**：使用 `IPPROTO_QUIC (261)`，类似于 `IPPROTO_MPTCP (262)`。
- **传输方式**：QUIC 基于 UDP，通过 UDP Tunnel 实现，而不是作为 UDP 的 Upper Layer Protocol。
- **与 kTLS 的区别**：kTLS 为 TCP 提供 TLS 加密能力，QUIC 则是一个独立的传输层协议，拥有自己的连接、数据流、包处理和拥塞控制机制。

### 3. GnuTLS QUIC Handshake API

为 GnuTLS 增加 `gnutls_quic_handshake()` 接口，使其能够通过 Linux QUIC Socket 完成 TLS 1.3 握手。

开发分支：https://github.com/lxin/gnutls/commits/quic-handshake/

### 4. tlshd（TLS Handshake Netlink API）

利用 Linux 已有的内核 TLS 握手框架，复用用户态 TLS 实现，避免在内核中重新实现 TLS 1.3 握手逻辑。

- In-Kernel TLS Handshake: https://docs.kernel.org/networking/tls-handshake.html
- tlshd: https://github.com/oracle/ktls-utils

---

## 应用（Applications）

### 1. Samba

Samba 已经实现 SMB over QUIC 支持。

https://samba.plus/blog/detail/milestone-group-completed-samba-now-fully-supports-smb-over-quic

### 2. KSMB

Linux 内核 SMB 已经提交了SMB over QUIC了支持。

https://lore.kernel.org/linux-cifs/20260428154604.222551-1-henrique.carvalho@suse.com/

### 3. NFS

NFS over QUIC 已经在制定标准了：

https://datatracker.ietf.org/doc/html/draft-cel-nfsv4-rpc-over-quicv1-06

### 4. Curl

Curl 基于 Linux QUIC Socket 实现 HTTP/3 支持，目前处于实验阶段。

https://github.com/moritzbuhl/curl/tree/linux_curl

---

## 性能对比（Performance）

基于 100G 网卡，使用 iperf 对 Linux QUIC、kTLS 和 TCP 进行吞吐量实测。

### 1. MTU = 1500

```text
Data Size   Protocol                                      Gbits/sec
-------------------------------------------------------------------
1024B       QUIC         ####                                  2.27
            kTLS         #####                                 3.26

4096B       QUIC         #####                                 3.02
            kTLS         ###########                           6.97

16384B      QUIC         #####                                 3.36
            kTLS         ###############                       9.74

65536B      QUIC         #####                                 3.48
            kTLS         ################                      10.8
```

### 2. MTU = 9000

```text
Data Size   Protocol                                      Gbits/sec
-------------------------------------------------------------------
1024B       QUIC         ###                                   3.66
            kTLS         ###                                   3.72

4096B       QUIC         #####                                 5.87
            kTLS         #######                               8.92

16384B      QUIC         ######                                7.03
            kTLS         #########                             11.2

65536B      QUIC         #######                               8.04
            kTLS         ##########                            11.4
```

### 3. 对比分析

目前 Linux QUIC 的吞吐量与 kTLS 仍有一定差距，主要受以下因素影响：

- **缺少 GSO 分片 Offload**：大包还不能像 TCP 那样交给网卡批量拆包，CPU 只能逐个包硬扛。
- **发送路径多一次拷贝**：当前 TX 路径上还存在一次额外的数据内存拷贝。
- **包头保护加密开销**：QUIC 不光加密载荷，连包号所在的数据包头部也要额外加密保护。
- **流帧头部更长**：多路复用的 Stream 帧头开销天然比单纯的 TCP/TLS 记录层要厚一截。

此外，MTU 从 1500 增加到 9000 后，QUIC 吞吐量显著提升，进一步说明当前实现对 per-packet 处理开销较为敏感。

### 4. 优化方向

- **GSO/GRO**：完善 UDP Tunnel GSO/GRO 支持，减少包处理开销。
- **Zero-copy**：优化 QUIC TX/RX 数据路径，减少不必要的数据拷贝。
- **网卡加密 Offload**：利用网卡硬件加速 QUIC AEAD 加密和 Header Protection。

---

## 未来工作（Future Work）

### 1. 内核网络子系统支持

补充和完善 QUIC 所依赖的内核网络基础设施：

- UDP Tunnel：支持 IP/IP6 options 的发送路径。
- UDP_TUNNEL GSO：将 `skb->inner_ipproto` 扩展为 `u16`。
- QUIC diag：增加 `diag.c` 模块，支持连接状态查询。
- SKB 释放统计：支持 kfree_skb_reason()，完善 QUIC SKB 释放原因统计。
- Security Hooks：增加必要的安全检查和 LSM 集成。
- Zero-copy: 支持 QUIC 数据从用户发送到加密的Zero-copy

### 2. 网卡加密 Offload

为 QUIC 增加网卡加密 Offload 支持：

- 实现 `struct quicdev_ops`，提供类似 `struct tlsdev_ops` 和 `struct xfrmdev_ops` 的网卡加密 Offload 接口。A
- 支持已有 QUIC 加密 Offload 能力的 Broadcom 网卡。

### 3. Socket API 扩展

继续完善 QUIC Socket API，支持更多 QUIC 接口和应用场景。

https://datatracker.ietf.org/doc/html/draft-lxin-quic-socket-apis

### 4. QUIC 协议扩展

跟进 QUIC 标准及其扩展：

- Multipath QUIC（MPQUIC）：探索多路径传输支持及其内核实现。
- 其他 QUIC 扩展：根据标准进展逐步完善内核协议栈。
