

```
ethtool -S Lan1 | grep -i errors
    rx_errors: 0
    tx_errors: 0
    rx_length_errors: 0
    rx_over_errors: 0
    rx_crc_errors: 0
    rx_frame_errors: 0
    rx_missed_errors: 0
    tx_aborted_errors: 0
    tx_carrier_errors: 0
    tx_fifo_errors: 0
    tx_heartbeat_errors: 0
    tx_window_errors: 0
    rx_long_length_errors: 0
    rx_short_length_errors: 0
    rx_align_errors: 0
    rx_csum_offload_errors: 0
```

### 图 2-20: 使用 ethtool 查看网卡错误计数器

我们关注的具体字段如下：

- `rx_errors`: (带有错误的帧；下列所有值的总和)
- `rx_length_errors`
- `rx_crc_errors`
- `rx_frame_errors`
- `rx_align_errors`

这里的任何非零值都可能表明电缆故障，或网络电缆附近存在电磁干扰，尤其是当电缆布线长度超过 50 米时。尝试使用至少符合 Cat5 标准的新电缆用于短距离布线；如果使用 Cat5e 电缆时问题仍然存在，你可以尝试使用 Cat6 电缆，它在较长电缆布线中比 Cat5e 更能抵抗干扰。另外，如果该接口的“carrier”计数器非零，则可能是在接收帧期间链路完整性丢失时 RX-ERR 计数器递增，从而导致单个损坏的帧使 RX-ERR 计数器递增。

还有一个需要注意的特殊情况：如果你注意到有大量 RX-ERR 事件，并且已经在验证电缆/交换机端口和寻找电磁干扰来源方面把自己弄疯了，那么可能有一个简单的答案！RX-ERR 计数器是否正好每两秒递增 1？如果是，这是一个已知问题，即 Cisco 交换机的 BPDU 被错误地计为错误数据包。此问题很久以前已修复，但似乎仍然偶尔出现，有关更多详细信息，请参见以下内容：sk115963: “接收错误”，适用于连接到启用生成树协议（IEEE 802.1D）的 Cisco 交换机的 Check Point 机器接口。

## RX-DRP 怎么样？

你可能会好奇为什么本章没有介绍 RX-DRP，即 RX“黑暗三角”的最后一个成员。通常，此计数器与连接网络的健康状况没有直接关系，将在第 6 章中介绍。

## 越来越罕见但仍然致命：双工不匹配

你是否有任何接口以快速以太网（100Mbps）速度运行？

```
ethtool (interface)
```

```
[Expert@FW:0]# ethtool eth1-02
Settings for eth1-02:
        Supported ports: [ TP ]
        Supported link modes:   10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Supported pause frame use: Symmetric
        Supports auto-negotiation: Yes
        Supported FEC modes: Not reported
        Advertised link modes:  10baseT/Half 10baseT/Full
                                100baseT/Half 100baseT/Full
                                1000baseT/Full
        Advertised pause frame use: Symmetric
        Advertised auto-negotiation: Yes
        Advertised FEC modes: Not reported
        Speed: 100Mb/s
        Duplex: Full
        Port: Twisted Pair
        PHYAD: 1
        Transceiver: internal
        Auto-negotiation: on
        MDI-X: off (auto)
        Supports Wake-on: d
        Wake-on: d
                Current message level: 0x00000007 (7)
                                   drv probe link
Link detected: yes
```

### 图 2-21: 使用 ethtool 检查网卡速度

网络接口速度和双工可以轻松从防火墙的 Gaia Web 界面或 clish 中更改，通常会选择“自动协商”，但如果有必要，可以取消选中并将接口的速度/双工硬编码：

![](img/5214c9d373b0b50ce0e82c177e1d30e2_79_0.png)

### 图 2-22: Gaia Web 界面网卡速度设置

希望你的防火墙上所有网卡都以千兆速度（1000Mbps）或更高运行。如果任何接口以快速以太网（100Mbps）速度运行，请警惕双工不匹配，这会导致这些接口的总吞吐量在负载增加时急剧下降，伴随着快速增加的帧丢失。双向网络性能都会受到影响，但从全双工端发送到半双工端的流量受到更严重的降级，因为第 2 层不会立即捕捉到更频繁的帧丢失。

## 两种双工的故事

假设设备 F 和设备 H 通过交叉电缆连接。F 硬编码为 100Mbps 全双工，H 硬编码为 100Mbps 半双工。如果 F 正在发送帧，而 H 在存在双工不匹配的同时开始发送帧，则会发生所谓的“半碰撞”。H 将检测到碰撞，将帧记录为延迟，然后在可忽略的退避延迟（通常远小于 1 毫秒）后再次尝试发送同一帧。但是，由于 F 设置为全双工且禁用了碰撞检测，F 不知道它刚刚发送的帧已损坏并丢失。现在由 F 上的 TCP 堆栈来确定该帧中包含的数据包已丢失并重新发送；不幸的是，此过程比让网卡简单重新传输要长几个数量级，在这种情况下，要成功将完整数据包从 F 传送到 H 所施加的延迟肯定会很明显。

随着网络流量总量的增加，半碰撞（因此也是数据包丢失）的速率会增加，有用的网络吞吐量会迅速下降。设备 H 将记录 CRC、帧和晚期碰撞接口错误；如果发生晚期碰撞，H 不会尝试再次发送帧，因此也会存在从 H 到 F 的帧丢失。设备 F 不会记录晚期碰撞，但倾向于记录短帧和帧错误，因为 H 在感觉到发生碰撞时会在帧中途突然停止传输。

希望上述示例已澄清确保不存在双工不匹配的必要性。下一个问题是，你的 100Mbps 接口是否能够以千兆速度运行？在现代 Check Point 硬件上，所有端口至少都支持千兆以太网。检查交换机的功能，它可能已升级以支持千兆速度，但防火墙的网卡仍硬编码为 100Mbps。修复它！如果防火墙和交换机都支持千兆并设置为自动，但它们似乎无法以 1000Mbps 建立链路，请检查你的网络电缆。普通的 5 类（Cat5）电缆无法以千兆速度建立链路，并会尝试回退到 100Mbps（或根本无法工作）。千兆速度需要 Cat5e 或更好的是 Cat6 电缆。千兆以太网及更高标准的一大显著优势是，双工不匹配极不可能发生，因为正确的双工协商从千兆以太网规范开始最终成为强制性要求。

## 防火墙硬件健康检查

硬件问题可能以你意想不到的方式严重影响防火墙性能。在防火墙上运行此命令：`cpsstat -f sensors os`。你将看到类似这样的输出：

```
[Expert@firewall:0]# cpsstat -f sensors os
```

| 名称 | 值 | 单位 | 类型 | 状态 |
|------|-------|------|------|--------|
| CPU 2 温度 | 87 | 摄氏度 | 温度 | 1 |
| 主板温度 | 29 | 摄氏度 | 温度 | 0 |
| CPU 1 温度 | 42 | 摄氏度 | 温度 | 0 |

| 名称 | 值 | 单位 | 类型 | 状态 |
|------|-------|------|------|--------|
| 机箱风扇 2 | 1985 | 转/分 | 风扇 | 0 |
| 机箱风扇 3 | 2033 | 转/分 | 风扇 | 0 |
| CPU 2 风扇 | 0 | 转/分 | 风扇 | 1 |
| CPU 1 风扇 | 6026 | 转/分 | 风扇 | 0 |
| 机箱风扇 1 | 2008 | 转/分 | 风扇 | 0 |

### 图 2-23: 使用 cpsstat 检查温度和风扇速度

看出问题了吗？CPU #2 的风扇已故障，因此它运行温度极高。CPU 几乎肯定正在被降频到较低时钟速度，以免真的起火冒烟。这可能看起来像是一个离奇的极端情况，但我在现场多次遇到过。显然需要为防火墙办理 RMA，但不要尝试打开 Check Point 设备的机箱以重新插拔 CPU 风扇电缆，因为这样做可能会使防火墙保修失效。硬件健康信息也可在

