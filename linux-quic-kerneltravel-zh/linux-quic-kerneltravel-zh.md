# Linux QUIC：将新一代安全传输协议引入 Linux 内核

**作者：Xin Long（Red Hat）**

**关键词：** Linux 内核、QUIC、传输层协议、Socket API、TLS
1.3、Samba、NFS、内核网络

## 一、背景：为什么需要在 Linux 内核中实现 QUIC？

QUIC 是近年来互联网传输协议领域最重要的技术之一。它由 IETF
标准化，核心规范定义在 [RFC
9000](https://www.rfc-editor.org/rfc/rfc9000) 中。

与传统 TLS+TCP 不同，QUIC 基于 UDP 实现，将传输层功能与 TLS 1.3
加密握手紧密结合，原生支持多路复用、连接迁移以及现代拥塞控制和丢包恢复机制。

目前，QUIC 已经广泛应用于 HTTP/3
等互联网协议和服务。业界也出现了许多成熟的用户态 QUIC 实现，例如：

-   Microsoft MsQuic
-   Cloudflare quiche
-   ngtcp2
-   picoquic

这些实现大多运行在用户空间，通过 UDP Socket 与内核网络协议栈交互。

这种设计有其合理性。QUIC 将大部分传输层元数据加密，并运行在 UDP
之上，因此协议升级和功能扩展不必依赖操作系统内核的发布周期。应用可以通过升级用户态库，快速获得新协议特性。

那么，既然用户态 QUIC 已经相当成熟，为什么还需要将 QUIC 引入 Linux
内核？

实际上，随着 QUIC 的应用范围不断扩大，用户态实现也逐渐暴露出一些局限。

### 1.1 内核子系统开始需要 QUIC

越来越多的 Linux 内核子系统开始考虑采用 QUIC 作为底层传输协议。

典型场景包括：

-   **SMB：** SMB over QUIC 可以利用 QUIC
    提供的加密、多路复用和连接迁移能力。
-   **NFS：** RPC-over-QUIC 正在探索将 QUIC 引入现有 RPC 传输体系。
-   **其他存储和 RPC 系统：** 这些系统也可能从 QUIC
    的安全传输和多流能力中受益。

如果内核子系统需要使用用户态 QUIC
库，就必须在内核和用户空间之间增加额外的通信机制。

这不仅增加了系统架构的复杂性，也可能带来额外的数据拷贝、上下文切换和性能开销。

更重要的是，内核子系统无法像使用 TCP 一样，直接通过 Linux Socket
接口使用 QUIC。

### 1.2 Linux 已经拥有成熟的网络基础设施

Linux 内核网络协议栈经过多年发展，已经提供了大量成熟的基础设施，包括：

-   标准 Socket API；
-   网络数据包调度；
-   GSO（Generic Segmentation Offload）；
-   零拷贝传输机制；
-   拥塞控制和网络路径管理；
-   TLS、IPsec 等硬件offload框架。

如果 QUIC 能够直接集成到 Linux
网络协议栈中，就可以更充分地利用这些现有能力。

### 1.3 保持现有应用接口的兼容性

Linux 网络协议栈的一大优势是统一的 Socket 编程模型。

应用通常通过
`socket()`、`bind()`、`listen()`、`accept()`、`connect()`、`sendmsg()`
和 `recvmsg()` 等系统调用完成网络通信。

如果 Linux QUIC
能够提供类似的接口，那么现有应用就可以在较少修改的情况下，从 TCP 迁移到
QUIC。

基于这些考虑，我们开发了 **Linux QUIC**，尝试将 QUIC
作为一种原生传输协议集成到 Linux 内核网络协议栈中。

需要强调的是，Linux QUIC 并不是要取代现有的用户态 QUIC
实现，而是为那些需要内核集成的应用和子系统提供另一种选择。

本文将介绍 Linux QUIC 的设计思路、内核架构、Socket
API、应用场景，以及互操作性、模糊测试和性能评估结果。

------------------------------------------------------------------------

## 二、整体架构：用户态处理 TLS，内核态处理传输

将 QUIC 引入 Linux 内核，最大的设计挑战之一是如何处理 TLS。

QUIC 与 TLS+TCP 有一个重要区别：TLS 1.3
握手不是简单地运行在传输层之上的独立协议，而是与 QUIC 传输层紧密耦合。

QUIC 需要使用 TLS 握手产生的密钥来加密和解密传输数据包，同时还需要处理
Initial、Handshake 和 1-RTT 等不同加密级别。

如果把完整的 TLS 实现也放进 Linux
内核，就意味着内核需要承担证书验证、加密策略管理以及大量 TLS 相关功能。

这不仅会增加内核代码复杂度，也会造成与现有用户态 TLS 实现的重复。

因此，Linux QUIC 采用了一种混合架构：

**TLS 握手和安全策略留在用户空间，QUIC 传输层功能全部由内核实现。**

### 2.1 用户态与内核态的职责划分

Linux QUIC 将协议功能划分为两个部分。

**用户空间负责：**

-   TLS 1.3 握手消息的生成和处理；
-   证书验证；
-   TLS 加密策略；
-   密钥派生；
-   TLS 相关安全策略决策。

这些工作可以借助现有的 TLS 库，例如 GnuTLS 完成。

**Linux 内核负责：**

-   QUIC 数据包的生成和解析；
-   QUIC 加密数据包的处理；
-   拥塞控制；
-   丢包检测和重传；
-   流管理和调度；
-   流量控制；
-   Pacing；
-   网络路径管理和连接迁移。

TLS 握手过程中，用户态 TLS 库生成握手消息，并通过 QUIC Socket
的控制消息与内核交换数据。

当 TLS 库派生出相应的加密密钥后，再通过 Socket Option 将密钥安装到内核
QUIC 传输层。

![图 1：握手架构](linux-quic-kerneltravel-zh-assets/figure-01-handshake-architecture.png)

*图 1：握手架构。*

握手完成之后，QUIC 数据传输就完全由内核处理。

![图 2：用户数据架构](linux-quic-kerneltravel-zh-assets/figure-02-user-data-architecture.png)

*图 2：用户数据架构。*

这种设计既保留了现有 TLS 基础设施，也让 Linux QUIC
可以充分利用内核网络协议栈的能力。

这种架构有一个重要优势：

内核子系统可以使用原生 Linux QUIC Socket，而不需要自己实现
TLS，也不需要维护独立的用户态 QUIC 库通信机制。

### 2.2 QUIC Socket 的实现方式

Linux QUIC 引入了一个新的 Socket 协议类型：

``` c
#define IPPROTO_QUIC 261
```

它遵循 Linux 现有的 Socket 扩展方式，与 `IPPROTO_MPTCP`
等协议的设计思路类似。

这里需要注意，QUIC 并没有使用一个新的 IP 协议号，而是作为一个运行在 UDP
之上的 Socket 传输协议实现。

Linux QUIC 基于现有 UDP Tunnel 基础设施构建。

这样设计的原因是，QUIC 连接并不依赖传统的网络四元组（源 IP、源端口、目的
IP、目的端口）来唯一标识。

QUIC 使用 Connection ID（CID）标识连接，因此同一个 QUIC
连接可以在生命周期内更换 UDP 端点，实现连接迁移。

通过 UDP Tunnel 基础设施，Linux QUIC 可以更自然地融入现有 Linux
网络协议栈。

------------------------------------------------------------------------

## 三、Linux QUIC 的握手流程

Linux QUIC 需要同时支持两类使用者：

1.  普通用户态应用；
2.  Linux 内核子系统，例如 SMB 和 NFS。

这两类使用者的主要区别在于 TLS 握手的执行方式。

### 3.1 用户态应用的握手流程

对于普通用户态应用，TLS 握手由应用程序通过 TLS 库完成。

应用程序创建 QUIC Socket 后，将 Socket 文件描述符交给 TLS 库。

TLS 库负责生成和处理 TLS 握手消息，并通过 Linux QUIC
提供的握手接口与内核交换数据。

整个过程大致如下：

1.  应用创建 QUIC Socket；
2.  客户端调用 `connect()` 初始化本地连接；
3.  调用 `quic_handshake()` 启动 QUIC/TLS 握手；
4.  TLS 库生成 ClientHello 等握手消息；
5.  握手消息通过 Socket Control Message 发送给内核；
6.  内核处理 QUIC 数据包，并将收到的握手数据交给用户态；
7.  TLS 库完成密钥派生，并将加密密钥安装到内核；
8.  握手完成，进入正常的数据传输阶段。

这里有一个与传统 TCP Socket 不同的地方：

**对于 Linux QUIC，`connect()` 并不负责完成 QUIC 连接握手，它只执行本地
Socket 初始化。实际的 QUIC 握手通过 `quic_handshake()` 完成。**

服务器端的流程也类似。

服务器通过 `listen()` 和 `accept()` 接收连接，握手消息在相应的 QUIC
Socket 上继续交换，直到握手完成。

![图 3：用户态应用工作流程](linux-quic-kerneltravel-zh-assets/figure-03-userspace-workflow.jpg)

*图 3：用户态应用工作流程。*

### 3.2 内核子系统的握手流程

对于 SMB 和 NFS 这样的内核消费者，情况有所不同。

这些内核子系统不应该直接实现
TLS，也不应该在内核中重复实现证书验证和密钥派生。

Linux 已经有一套内核 TLS
握手基础设施，可以通过用户态守护进程提供握手服务。

Linux QUIC 利用这套机制与用户态的 `tlshd` 通信。

`tlshd` 是 `ktls-utils` 项目提供的 TLS 握手守护进程。

整体流程如下：

1.  内核子系统创建 QUIC Socket；
2.  内核通过 Handshake Infrastructure 发起 TLS 握手；
3.  `tlshd` 接收到握手请求；
4.  `tlshd` 使用用户态 TLS 库处理 TLS 握手和证书验证；
5.  TLS 密钥派生完成后，密钥被安装到内核 QUIC Socket；
6.  内核子系统开始通过 QUIC Socket 传输数据。

![图 4：内核消费者工作流程](linux-quic-kerneltravel-zh-assets/figure-04-kernel-consumer-workflow.jpg)

*图 4：内核消费者工作流程。*

------------------------------------------------------------------------

## 四、QUIC Socket 的核心数据结构

Linux QUIC 的核心数据结构是 `struct quic_sock`。

它表示一个 QUIC 连接，并在 Linux Socket 的基础上扩展了 QUIC
所需的传输层状态。

与传统 TCP Socket 相比，QUIC Socket 需要管理更多对象。

例如：

-   QUIC Streams；
-   Source Connection IDs 和 Destination Connection IDs；
-   QUIC Paths；
-   Packet Number Spaces；
-   Cryptographic Contexts；
-   Congestion Control；
-   输入和输出 Frame 队列；
-   定时器和丢包恢复状态。

论文中的核心结构可以简化表示为：

``` c
struct quic_sock {
        struct inet_sock       inet;
        struct list_head       reqs;

        struct quic_data       ticket;
        struct quic_data       token;
        struct quic_data       alpn;

        struct quic_stream_table streams;

        struct quic_conn_id_set source;
        struct quic_conn_id_set dest;

        struct quic_path_group   paths;

        struct quic_cong       cong;
        struct quic_pnspace    space[];
        struct quic_crypto     crypto[];

        struct quic_outqueue   outq;
        struct quic_inqueue    inq;

        struct quic_packet     packet;
        struct quic_timer      timers[];
};
```

其中几个关键成员值得关注。

### 4.1 Stream 管理

``` c
struct quic_stream_table streams;
```

一个 QUIC 连接可以包含多个相互独立的 Stream。

因此，QUIC Socket 需要维护 Stream Table，用于管理连接中的所有
Stream，以及它们各自的状态和流量控制信息。

### 4.2 Connection ID 管理

``` c
struct quic_conn_id_set source;
struct quic_conn_id_set dest;
```

QUIC 使用 Connection ID 而不是网络四元组作为连接标识。

Linux QUIC 因此需要专门管理本地和远端的 Connection ID。

内核还维护专门的 Connection ID Hash Table，用于根据收到的数据包中的
Connection ID 查找对应的 QUIC Socket。

### 4.3 网络路径管理

``` c
struct quic_path_group paths;
```

QUIC 支持连接迁移，因此一个连接可能在生命周期内使用不同的网络路径。

内核需要维护路径信息，并在网络地址发生变化时更新相应状态。

### 4.4 加密和拥塞控制

``` c
struct quic_cong cong;
struct quic_pnspace space[];
struct quic_crypto crypto[];
```

这些结构分别负责拥塞控制、Packet Number Space 和加密上下文。

由于 QUIC 不同加密级别使用独立的 Packet Number
Space，内核需要对这些状态进行独立管理。

通过这些数据结构，Linux QUIC 将一个 QUIC 连接所需的主要传输状态集中在
`quic_sock` 中，同时保留 Linux Socket 的基本组织方式。

------------------------------------------------------------------------

## 五、Linux QUIC Socket API 设计

Linux QUIC 的另一个重要工作是设计一套能够兼容现有 Linux Socket
编程模型的接口。

QUIC 与 TCP 不同，具有多流、连接迁移、密钥更新和异步事件等特性。

传统的 `send()` 和 `recv()` 接口无法完整表达这些信息。

因此，Linux QUIC 在传统 Socket API 的基础上增加了：

-   Ancillary Data（辅助控制消息）；
-   Socket Options；
-   Asynchronous Notifications（异步通知）；
-   Stream Peel-off（流剥离）。

### 5.1 Control Message：在数据收发过程中携带 QUIC 信息

Linux QUIC 通过 `sendmsg()` 和 `recvmsg()` 的辅助控制消息传递 QUIC
特有的信息。

定义如下：

``` c
#define SOL_QUIC 288

enum quic_cmsg_type {
        QUIC_STREAM_INFO,
        QUIC_HANDSHAKE_INFO,
};
```

目前主要包含两类控制消息。

**QUIC_STREAM_INFO**

用于指定当前数据属于哪个 QUIC Stream：

``` c
struct quic_stream_info {
        __s64 stream_id;
        __u32 stream_flags;
};
```

通过 `stream_id`，应用可以在同一个 QUIC Socket 上操作不同的 Stream。

**QUIC_HANDSHAKE_INFO**

用于标识 TLS 握手数据所属的加密级别：

``` c
struct quic_handshake_info {
        __u8 crypto_level;
};
```

QUIC 使用不同的加密级别处理握手数据，包括 Initial、Handshake 和
Application Data。

通过这类控制消息，用户态 TLS 库可以与内核 QUIC 传输层交换握手数据。

### 5.2 Socket Options：管理 QUIC 连接生命周期

Linux QUIC 使用 Socket Options 暴露协议特有的功能。

根据连接生命周期，可以分成三个阶段。

**第一阶段：连接建立之前**

应用可以配置 Transport Parameters、ALPN、Token 和 Session Ticket
等信息。

例如：

``` c
#define QUIC_SOCKOPT_TRANSPORT_PARAM  8
#define QUIC_SOCKOPT_CONFIG           9
#define QUIC_SOCKOPT_TOKEN           10
#define QUIC_SOCKOPT_ALPN            11
#define QUIC_SOCKOPT_SESSION_TICKET  12
```

**第二阶段：TLS 握手过程中**

安装 TLS 派生的加密密钥，以及传递 Transport Parameter 扩展信息。

``` c
#define QUIC_SOCKOPT_CRYPTO_SECRET       13
#define QUIC_SOCKOPT_TRANSPORT_PARAM_EXT 14
```

**第三阶段：握手完成之后**

管理 Stream、Connection ID、连接迁移和密钥更新等功能。

``` c
#define QUIC_SOCKOPT_EVENT                0
#define QUIC_SOCKOPT_STREAM_OPEN          1
#define QUIC_SOCKOPT_STREAM_RESET         2
#define QUIC_SOCKOPT_STREAM_STOP_SENDING  3
#define QUIC_SOCKOPT_CONNECTION_ID        4
#define QUIC_SOCKOPT_CONNECTION_CLOSE     5
#define QUIC_SOCKOPT_CONNECTION_MIGRATION 6
#define QUIC_SOCKOPT_KEY_UPDATE           7
```

这种设计将 QUIC 的特有功能整合到 Linux 已有的 Socket Option
机制中，应用不需要引入一套完全独立的系统调用接口。

### 5.3 Stream Peel-off：将 QUIC Stream 转换为独立 Socket

QUIC 的一个重要特性是，一个连接中可以同时存在多个独立 Stream。

但是，一些传统应用在设计时并没有考虑多流模型，而是默认一个 Socket
对应一条数据流。

为了方便这类应用使用 QUIC，Linux QUIC 引入了 Stream Peel-off 机制。

它允许应用将指定的 QUIC Stream 从原来的 QUIC Socket
中剥离出来，获得一个独立的 Socket 文件描述符。

示例：

``` c
/* Open a unidirectional stream */
optlen = sizeof(sinfo);
sinfo.stream_id = -1;
sinfo.stream_flags = MSG_STREAM_UNI;

ret = getsockopt(sockfd, SOL_QUIC,
                 QUIC_SOCKOPT_STREAM_OPEN,
                 &sinfo, &optlen);

if (ret)
        return -1;

/* Peel off the stream from the socket */
optlen = sizeof(pinfo);
pinfo.stream_id = sinfo.stream_id;

strmfd = getsockopt(sockfd, SOL_QUIC,
                    QUIC_SOCKOPT_STREAM_PEELOFF,
                    &pinfo, &optlen);

if (strmfd < 0)
        return -1;

/* Send messages without stream_info cmsg */
ret = send(strmfd, msg, strlen(msg), 0);
```

完成 Peel-off 之后，应用就可以像使用普通 TCP Socket 一样，通过 `send()`
和 `recv()` 操作这个 Stream，而不需要每次指定 `stream_id`。

这对于将原本基于 TCP 的应用迁移到 QUIC 非常有帮助。

### 5.4 Asynchronous Notifications：接收 QUIC 异步事件

QUIC 不仅仅是一个数据传输协议，还包含许多动态变化的状态。

例如：

-   Stream 打开或关闭；
-   Stream 流量控制窗口发生变化；
-   Connection ID 更新；
-   连接迁移；
-   加密密钥更新；
-   新 Token 或 Session Ticket 到达；
-   连接关闭。

这些事件无法简单地通过普通数据接收操作表达。

因此，Linux QUIC 提供异步通知机制，通过 `recvmsg()` 将 QUIC
事件交给应用。

论文中定义的事件类型包括：

``` c
enum quic_event_type {
        QUIC_EVENT_NONE,
        QUIC_EVENT_STREAM_UPDATE,
        QUIC_EVENT_STREAM_MAX_DATA,
        QUIC_EVENT_STREAM_MAX_STREAM,
        QUIC_EVENT_CONNECTION_ID,
        QUIC_EVENT_CONNECTION_CLOSE,
        QUIC_EVENT_CONNECTION_MIGRATION,
        QUIC_EVENT_KEY_UPDATE,
        QUIC_EVENT_NEW_TOKEN,
        QUIC_EVENT_NEW_SESSION_TICKET,
        QUIC_EVENT_MAX,
};
```

应用可以订阅自己关心的事件，并在收到通知后更新相应的协议状态。

其中，Stream 级别的流量控制通知尤其重要。应用可以根据这些通知实现自己的
Stream 调度策略。

------------------------------------------------------------------------

## 六、TLS 库集成：让 GnuTLS 支持 QUIC Socket

虽然 Linux QUIC 将传输层放在内核中，但普通用户态应用仍然需要通过 TLS
库完成握手。

为了让应用能够继续使用熟悉的 TLS 编程模型，我们还提出了 GnuTLS API
扩展。

接口设计如下：

``` c
/**
 * gnutls_quic_handshake:
 * @session: a #gnutls_session_t initialized for QUIC transport.
 *
 * Perform a TLS 1.3 handshake over a QUIC transport.
 *
 * Returns: %GNUTLS_E_SUCCESS on success, or a negative error code.
 */
int gnutls_quic_handshake(gnutls_session_t session);
```

应用仍然按照常规方式初始化 GnuTLS Session、配置证书和 TLS 参数，然后将
QUIC Socket 文件描述符关联到 Session。

最后调用：

``` c
gnutls_transport_set_int(session, fd);

ret = gnutls_quic_handshake(session);
```

GnuTLS 负责 TLS 1.3 握手，而 QUIC 数据包处理仍然完全由 Linux 内核完成。

这样既能够保持 TLS API 的一致性，也不需要在用户态重新实现 QUIC 传输层。

------------------------------------------------------------------------

## 七、Linux QUIC 的应用场景

Linux QUIC
并不仅仅是一个独立的传输协议实现，它的一个重要目标是让现有应用和内核子系统能够直接使用
QUIC。

目前已经探索或实现了多个应用场景。

### 7.1 Samba：将 SMB 传输切换到 QUIC

Linux QUIC 已经集成到 Samba 的客户端和服务器端。

这项工作由 Stefan Metzmacher 推进。

Samba 是一个很有代表性的应用场景，因为 SMB
涉及连接管理和大规模数据传输，能够比较真实地验证 QUIC 的实际应用能力。

集成过程中，Samba 原有的 SMB
协议处理逻辑基本保持不变，主要修改集中在底层传输层。

也就是说，Samba 可以通过 Linux QUIC Socket API，将原来的 TCP 传输切换为
QUIC，而不需要重新设计整个 SMB 协议栈。

这也验证了 Linux QUIC Socket API
的一个重要设计目标：尽可能降低现有应用迁移到 QUIC 的成本。

### 7.2 SMB 和 NFS：让内核子系统直接使用 QUIC

SMB 和 NFS 是 Linux QUIC 最重要的应用方向之一。

对于内核中的 SMB 和 NFS 实现，直接使用用户态 QUIC 库并不理想。

Linux QUIC 通过内核 Socket 接口和 Handshake
Infrastructure，为这些子系统提供统一的 QUIC 传输能力。

在论文撰写时：

-   SMB over QUIC 的 Linux 支持正在开发中，相关初始 Patchset
    已提交审查；
-   NFS over QUIC 则与 IETF 的 RPC-over-QUIC 工作方向相结合。

RPC-over-QUIC 的目标是让现有 RPC 应用（包括 NFSv4）能够使用 QUIC
作为底层传输，而不需要改变原有 RPC 语义。

这意味着，Linux QUIC 不仅可以服务于普通网络应用，还可以成为 Linux
内核存储和 RPC 子系统的基础传输设施。

### 7.3 HTTP/3 和 curl

除了内核消费者，Linux QUIC 也可以服务于传统用户态网络应用。

Linux QUIC 已经被实验性地集成到 curl 中，用于支持 HTTP/3。

此外，也有基于 Linux QUIC Socket API 实现的 HTTP/3 服务器原型。

这些工作说明，内核态 QUIC 并不局限于 SMB 和 NFS，也能够支持常规的 HTTP/3
应用。

### 7.4 其他潜在应用

除了上述场景，Linux QUIC 还可能应用于：

-   NVMe；
-   RPC 框架；
-   分布式存储系统；
-   VPN；
-   高性能网络服务。

这些应用通常需要安全、可靠并支持多路复用的传输能力，而 Linux QUIC
提供了统一的 Socket 接口和内核辅助传输处理能力。

------------------------------------------------------------------------

## 八、测试与验证

传输协议实现不仅要满足协议规范，还必须具备良好的互操作性、稳定性和性能。

Linux QUIC 主要通过以下三个方向进行验证：

1.  QUIC 互操作性测试；
2.  Syzkaller 模糊测试；
3.  性能测试。

### 8.1 QUIC 互操作性测试

Linux QUIC 使用 QUIC Interop Runner 与其他主流 QUIC
实现进行互操作性测试。

参与测试的实现包括：

-   MsQuic；
-   quiche；
-   picoquic；
-   ngtcp2；
-   neqo。

测试覆盖了 QUIC 的多个核心功能和扩展，包括：

  测试项目               测试内容
  ---------------------- ----------------
  Handshake              QUIC/TLS 握手
  Version Negotiation    版本协商
  Transfer               数据传输
  ChaCha20               ChaCha20 加密
  Key Update             密钥更新
  Retry                  Retry 机制
  Resumption             会话恢复
  0-RTT                  0-RTT 数据传输
  HTTP/3                 HTTP/3 支持
  Multi-connect          多连接场景
  QUIC v2                QUIC Version 2
  Rebind Port            端口变化
  Rebind Address         地址变化
  Connection Migration   连接迁移

下图展示了各项互操作性测试结果。

从整体结果来看，Linux QUIC 已经能够通过大量测试项目，并与多种成熟 QUIC
实现进行互操作。

![图 5：QUIC Interop Runner 功能测试结果](linux-quic-kerneltravel-zh-assets/figure-05-interop-functions.png)

*图 5：QUIC Interop Runner 功能测试结果。*

Interop Runner 还提供了受限网络环境下的吞吐量测试。

例如，在 10 Mbps 网络条件下，分别测试：

-   单独的 QUIC 流量；
-   QUIC 与 TCP 竞争同一网络带宽的场景。

下图展示了相关结果，Linux QUIC
在这两类场景下均表现出有竞争力的性能。

![图 6：QUIC Interop Runner 测量结果](linux-quic-kerneltravel-zh-assets/figure-06-interop-throughput.png)

*图 6：QUIC Interop Runner 测量结果。*

### 8.2 Syzkaller：持续进行内核模糊测试

网络协议栈是 Linux 内核中非常复杂的子系统，QUIC
又引入了大量新的状态机、Socket 操作和异步处理路径。

因此，除了常规功能测试，还需要持续进行内核模糊测试。

Linux QUIC 使用 Google 的
[Syzkaller](https://github.com/google/syzkaller)
进行覆盖率引导的模糊测试。

为了让 Syzkaller 能够理解 QUIC
Socket，项目增加了对应的系统调用描述和测试用例。

例如：

``` json
"enable_syscalls": [
    "socket$inet_quic",
    "socket$inet6_quic",
    "getsockopt$inet_quic6_*",
    "getsockopt$inet_quic_*",
    "setsockopt$inet_quic6_*",
    "setsockopt$inet_quic_*",
    "ioctl$sock_inet6_quic_*",
    "ioctl$sock_inet_quic_*",
    "getsockname",
    "getpeername",
    "bind",
    "listen",
    "connect",
    "accept",
    "accept4",
    "close",
    "shutdown",
    "sendmsg",
    "recvmsg"
]
```

这些描述让 Syzkaller 能够自动生成 QUIC 相关的测试工作负载。

测试范围包括：

-   QUIC Socket 创建和释放；
-   连接建立；
-   Stream 操作；
-   Transport Parameters 配置；
-   Socket Option 操作；
-   协议状态转换。

模糊测试从项目早期就已经开始，并且发现了多个 Bug 和边界条件问题。

对于一个新的 Linux 内核网络协议实现来说，持续进行 Syzkaller
测试是保证代码质量和长期稳定性的重要手段。

------------------------------------------------------------------------

### 8.3 性能评估

将 QUIC 实现放入 Linux
内核，并不意味着它在所有场景下都会自动获得性能优势。

实际性能还受到数据包处理、内存拷贝、加密计算、网络offload以及应用程序架构等因素影响。

Linux QUIC 主要进行了三组性能比较：

1.  与内核 TLS（kTLS）比较；
2.  与其他 QUIC 实现通过 Samba 工作负载比较；
3.  与其他 QUIC 实现通过 HTTP/3 工作负载比较。

#### 8.3.1 与 kTLS 的性能比较

首先，将 Linux QUIC 与 kTLS 进行比较。

实验使用连接到 100 Gbit/s 网络接口的测试系统，并在不同 MTU
配置下进行吞吐量测试。

下图展示了实验结果。

![图 7：与 kTLS 的性能比较](linux-quic-kerneltravel-zh-assets/figure-07-performance-vs-ktls.png)

*图 7：与 kTLS 的性能比较。*

从结果来看，Linux QUIC 在部分场景下仍然落后于 kTLS。

不过，在关闭 TCP GSO 或使用更大的 MTU 时，两者之间的性能差距明显缩小。

目前主要的额外开销来自两个方面：

**第一，STREAM Frame 构造过程中的额外内存拷贝。**

QUIC 需要将应用数据组织成 STREAM
Frame，这一过程会带来额外的数据处理开销。

**第二，QUIC Header Protection。**

QUIC 需要对数据包头部进行保护，这也增加了额外的加密计算开销。

这些结果表明，内核态 QUIC 虽然能够利用 Linux
网络基础设施，但仍然需要进一步优化数据包处理和内存管理路径。

#### 8.3.2 通过 Samba 与其他 QUIC 实现比较

第二组实验使用 Samba 工作负载，将 Linux QUIC 与其他用户态 QUIC
实现进行比较。

测试使用 10 Gigabit 网卡，并覆盖不同客户端和服务器操作系统组合。

主要比较对象包括：

-   Linux QUIC；
-   Windows MsQuic；
-   ngtcp2；
-   TCP。

下图展示了测试环境及结果。

![图 8：与其他 QUIC 实现进行 Samba 测试的测试环境](linux-quic-kerneltravel-zh-assets/figure-08-samba-testbed.png)

*图 8：与其他 QUIC 实现进行 Samba 测试的测试环境。*

![图 9：Linux QUIC 作为服务器时的 Samba 性能结果](linux-quic-kerneltravel-zh-assets/figure-09-samba-linux-server-results.png)

*图 9：Linux QUIC 作为服务器时的 Samba 性能结果。*

![图 10：Windows MsQuic 作为服务器时的 Samba 性能结果](linux-quic-kerneltravel-zh-assets/figure-10-samba-windows-server-results.png)

*图 10：Windows MsQuic 作为服务器时的 Samba 性能结果。*

实验结果显示：

-   Linux QUIC 作为服务器时，整体性能优于 TCP2，并且接近 MsQuic；
-   当服务器使用 Windows MsQuic 时，Linux QUIC 的表现则不如 MsQuic；
-   在较小数据包场景下，Linux QUIC 曾出现性能不佳的情况。

进一步分析发现，小数据包性能问题主要与较大的 ACK Delay 配置有关。较大的
ACK Delay 增加了传输延迟，进而影响吞吐量。

针对这一问题，Linux QUIC 增加了 Piggyback ACK
支持，以改善小数据包场景下的性能。

#### 8.3.3 通过 HTTP/3 与其他 QUIC 实现比较

第三组实验使用 HTTP/3 工作负载进行性能比较。

测试通过直接连接的 10 Gigabit 网卡进行，每种客户端和服务器组合重复测试
30 次。

测试任务是通过 HTTP/3 下载一个 1 GB 文件，并测量接收端的执行时间。

下图展示了不同客户端和服务器组合下的性能结果。

![图 11：通过 HTTP/3 进行的性能比较](linux-quic-kerneltravel-zh-assets/figure-11-http3-results.png)

*图 11：通过 HTTP/3 进行的性能比较。*

这组实验有几个值得注意的结论：

**首先，不存在一个在所有组合中都表现最好的客户端和服务器。**

应用架构和系统集成方式对性能的影响，有时甚至比 QUIC 实现本身更大。

**其次，基于 curl
的客户端通常比独立的互操作性测试客户端具有更好的性能。**

**最后，Nginx、Apache 和 Tengine
等生产级服务器的吞吐量通常低于轻量级互操作性测试服务器。**

这是因为生产级服务器需要承担更多应用层处理开销。

总体而言，HTTP/3 性能不仅取决于 QUIC
协议实现，还受到应用架构和整个系统软件栈的影响。

综合这些实验，目前还不能说 Linux QUIC
在所有场景下都优于其他实现，但它已经表现出与成熟用户态 QUIC
实现具有竞争力的性能。

------------------------------------------------------------------------

## 九、未来工作

Linux QUIC 仍然有多个值得继续推进的方向。

### 9.1 推进 Linux 内核主线集成

Linux QUIC 的长期目标是进入 Linux 主线内核。

整个实现涉及多个部分：

-   QUIC 基础设施；
-   传输层协议实现；
-   Socket API；
-   测试框架；
-   TLS 库集成。

这些部分需要通过相应的 Patch Series 逐步完成审查和集成。

与此同时，还需要推动 GnuTLS 等 TLS 库支持 QUIC
专用接口，使用户态应用能够使用统一的 TLS 编程模型。

最终目标是让 Linux 发行版能够原生提供 QUIC
支持，而不需要每个应用额外维护一套独立的 QUIC 传输实现。

### 9.2 硬件offload

硬件加速是 Linux QUIC 非常重要的未来发展方向。

目前 Linux 已经拥有 TLS 和 IPsec 的硬件offload框架。

Linux QUIC 也开始引入类似的基础设施，为未来的 QUIC 硬件offload做准备。

例如，项目正在探索 FPGA 网卡和商业网络硬件平台上的实现。

论文中给出的初步接口如下：

``` c
#define MAX_CONN_ID_SIZE 20
#define MAX_KEY_SIZE     32
#define IV_SIZE          12

enum quic_crypto_dir {
        QUIC_CRYPTO_DIR_RX,
        QUIC_CRYPTO_DIR_TX,
};

struct quic_crypto_info {
        struct sockaddr_storage daddr;
        struct sockaddr_storage saddr;

        u8 conn_id[MAX_CONN_ID_SIZE];
        u8 conn_id_len;

        u8 data_key[MAX_KEY_SIZE];
        u8 hdr_key[MAX_KEY_SIZE];
        u8 iv[IV_SIZE];

        u16 cipher;
};

struct quicdev_ops {
        int (*quic_dev_add)(struct net_device *dev,
                            enum quic_crypto_dir dir,
                            struct quic_crypto_info *info);

        void (*quic_dev_del)(struct net_device *dev,
                             enum quic_crypto_dir dir,
                             struct quic_crypto_info *info);
};
```

通过类似的接口，网络设备可以获取 QUIC
连接相关的加密信息，并在硬件中执行相应的数据包处理和加密操作。

如果能够充分利用硬件能力，就有机会降低高带宽环境下的 CPU
使用率，并进一步提高 QUIC 的吞吐量。

### 9.3 Socket API 的持续演进

QUIC 的应用场景仍在不断扩大，因此 Socket API
也需要随着实际需求持续演进。

为了提高不同操作系统之间的接口可移植性，相关 QUIC Socket API
扩展也已经提交到 IETF 进行讨论。

未来，应用开发者、存储系统和网络社区的反馈将继续影响接口设计。

------------------------------------------------------------------------

## 十、总结

QUIC
最初主要以用户态协议库的形式出现，这种架构有利于协议快速演进，但也限制了它与
Linux 内核子系统的直接集成。

Linux QUIC 尝试解决这个问题：在保留 TLS
安全策略和握手处理位于用户空间这一设计原则的同时，将 QUIC
的传输层功能完整地引入 Linux 内核。

通过新的 QUIC Socket 类型、Control Message、Socket Option、异步通知和
Stream Peel-off 机制，Linux QUIC 在尽可能保持传统 POSIX Socket
编程模型的同时，为 QUIC 的多流、连接迁移和密钥更新等特性提供了原生支持。

从 Samba、HTTP/3 到 SMB 和 NFS，Linux QUIC 展示了内核态 QUIC
在不同应用场景中的价值。

互操作性测试、Syzkaller 模糊测试和性能评估也为这一实现提供了初步验证。

当然，Linux QUIC
仍有不少工作需要继续完成，包括内存拷贝优化、数据包处理效率、硬件offload，以及进一步完善
Socket API。

**将 QUIC 引入 Linux 内核，并不是要否定用户态 QUIC，而是希望让 Linux
网络协议栈能够为更多应用提供一种原生、安全、高效的传输选择。**

随着 SMB、NFS 和其他内核子系统对 QUIC 的需求不断增长，内核态 QUIC
有望成为 Linux 网络基础设施中一个重要的新组成部分。

------------------------------------------------------------------------

## 参考资料与相关项目

1.  **QUIC RFC 9000**\
    https://www.rfc-editor.org/rfc/rfc9000

2.  **Linux QUIC 项目源码**\
    https://github.com/lxin/quic

3.  **Linux QUIC Mailing List**\
    https://lore.kernel.org/quic/

4.  **QUIC Socket API Extensions**\
    https://datatracker.ietf.org/doc/draft-lxin-quic-socket-apis/

5.  **Syzkaller**\
    https://github.com/google/syzkaller

6.  **QUIC Interop Runner**\
    https://github.com/quic-interop/quic-interop-runner

7.  **ktls-utils**\
    https://github.com/oracle/ktls-utils

8.  **Samba：New Transports in Samba --- QUIC and SMB-Direct Support**\
    https://www.samba.org/\~metze/presentations/2025/SDC/StefanMetzmacher_SDC2025-transports-rev1-compact.pdf

9.  **RPC-over-QUIC**\
    https://datatracker.ietf.org/doc/draft-cel-nfsv4-rpc-over-quicv1/

10. **GnuTLS**\
    https://www.gnutls.org/

------------------------------------------------------------------------

*本文根据 Xin Long 的英文论文《Linux QUIC: Bringing a Modern Secure
Transport into the
Kernel》整理改写。代码和接口示例以论文中的设计为基础，部分省略了与说明主题无关的细节。论文中的开发状态和实验结论均对应原论文撰写时的情况。*
