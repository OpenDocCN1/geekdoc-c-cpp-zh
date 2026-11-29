

## 第 11 章 在应用开发中了解和使用 ZEPHYR ZBUS

```
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 1: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 2: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by THREAD handler 3: temp = 30,
press = 3, humidity = 300
I: Sensor msg processed by CALLBACK fh1: temp = 40, press = 4,
humidity = 400
I: Sensor msg processed by CALLBACK fh2: temp = 40, press = 4,
humidity = 400
I: Sensor msg processed by CALLBACK fh3: temp = 40, press = 4,
humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh1: temp = 40,
press = 4, humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh2: temp = 40,
press = 4, humidity = 400
I: Sensor msg processed by WORK QUEUE handler dh3: temp = 40,
press = 4, humidity = 400
```

## Zephyr RTOS Wi-Fi 应用

Wi-Fi 是无线网络技术的品牌名称，可被计算机（笔记本电脑和台式机）、移动设备（智能手机和可穿戴设备）以及打印机、视频摄像头和支持 Wi-Fi 的传感器等其他设备用于接入互联网并相互交换信息。

支撑 Wi-Fi 的标准属于 IEEE 802.11 标准族。提供无线互联网连接的设备通常称为接入点。Wi-Fi 路由器既是接入点也是路由器。

无线局域网协议在 ISO-OSI 7 层模型的物理层和链路层工作。

802.11 数据链路层由两个子层组成：逻辑链路控制（LLC）层和介质访问控制（MAC）层。802.11 与其他 802 局域网使用相同的 802.2 LLC 和 48 位寻址。无线局域网的 MAC 协议细节与有线局域网不同。对于 802.3 以太网局域网，带载侦听多路访问/冲突检测（CSMA/CD）协议控制以太网站如何建立对线路的访问，以及如何检测和处理当两个或多个设备试图同时通过局域网通信时发生的冲突。

导致 Wi-Fi MAC 协议采用当前形式的问题（场景）包括以下内容 [1]：

- “近/远”问题
  - 对于站点（网络接口）检测冲突，它必须能够同时发送和监听。然而，在 802.11 WLAN 中，发送将淹没站点检测冲突的能力。
- “隐藏节点”问题
  - 这种情况发生在接入点两侧的两个站点都能听到来自该接入点的活动，但听不到彼此的活动时。这可能是由于距离影响或存在某些障碍物。
- 在电池供电设备中使用 Wi-Fi 时产生的对电源效率的需求，在这些设备中电池寿命考虑很重要

## 应对各种 Wi-Fi MAC 问题的方法

802.11 CSMA/CA（带载侦听多路访问/冲突避免）协议，或分布式协调功能（DCF），旨在处理“近/远”问题。在此协议中，希望发送的站点会监听无线传输活动；如果未检测到活动，它会等待一段随机选择的额外时间，然后在介质仍然空闲时发送。这种策略倾向于降低两个或多个站点同时开始发送的概率，并倾向于确保一定程度的公平性。

由于 CSMA/CA 无法保证不会发生冲突，802.11 使用显式确认（ACK）方案，涉及接收站点发送 ACK 数据包以确认数据包完好无损地到达。如果发送站点未检测到 ACK 帧，它将假设数据包未被接收，并在等待一段随机时间后重新发送。这种确认机制带来开销，这意味着 802.11 局域网的性能将低于等效的以太网局域网。

802.11 RTS/CTS 协议代表了试图解决“隐藏节点”问题的尝试。当使用 RTS/CTS 时，发送站点发送 RTS 并等待接入点用 CTS 回复。由于网络中的所有站点都能听到接入点，CTS 将导致它们延迟任何预定的传输，从而使发送站点有机会在不发生冲突的情况下发送并接收数据包确认。由于 RTS/CTS 通过暂时保留介质给网络增加了进一步的处理开销，因此通常仅在发送大数据包时使用，因为重传这些数据包代价高昂。

## 安全问题

IEEE 802.11 涉及身份验证和加密。身份验证证明特定站点就是其声称的站点，因此有权在给定覆盖区域内与第二个站点通信。在基础设施模式下，身份验证在 AP（接入点）和每个站点之间建立。

802.11 指定两种身份验证方法：开放式系统或共享密钥。

开放式系统允许任何客户端进行身份验证，只要其符合可能已设置的任何 MAC 地址过滤策略。所有身份验证数据包均未加密传输。

随着 Wi-Fi 标准的发展，已开发出各种共享密钥身份验证方案。从最不安全到最安全的身份验证方案顺序是 WEP、WPA、WPA2，然后是 WPA3 [2]。

较新的协议是在发现早期协议存在弱点后开发的。有线等效隐私（WEP）被证明存在许多缺陷，不应再使用。有现成的工具可用于破解 WEP 加密。出于此原因，Wi-Fi 联盟于 2004 年正式淘汰了 WEP Wi-Fi 加密标准。

WPA 于 2003 年推出，作为 WPA2 的垫脚石，WPA2 于 2004 年推出。

WPA3 是在发现 WPA2 漏洞的背景下开发的，于 2018 年发布。

WPA3 中添加的功能包括

- 通过防止暴力字典攻击提供暴力破解保护
- 公共网络隐私
- 物联网（IoT）安全支持
- 通过支持 192 位加密提供更强加密

现代 WPA3 路由器支持 WPA2/WPA3 过渡模式，因为并非所有连接到接入点的设备都支持 WPA2，这是一种特殊的混合模式，使用 WPA3-Personal（下文将详细介绍）和 WPA2-Personal，允许不支持 WPA3 的旧设备连接到路由器。

WPA2 易受密钥重装攻击（KRACK）的影响，黑客可以利用该攻击在安全连接过程中拦截和操纵新加密密钥的创建。然而，这是一种相对复杂的攻击，因此在无法使用 WPA3 的情况下，WPA2 可以提供有用的安全级别。

WPA3 要求所有连接使用受保护管理帧（PMF），这提供了额外的安全性。WPA3 可以使用 128 位 AES，但对于 WPA3-Enterprise 连接，需要 192 位 AES。

WPA3 有三个版本：

- WPA3-Personal
- WPA3-Enterprise
- Wi-Fi Enhanced Open

Wi-Fi Enhanced Open 旨在为“开放”网络上的用户提供 Wi-Fi 加密。无线路由器使用密钥加密网络流量。在 WPA-Personal 的情况下，此密钥是从路由器上设置的 Wi-Fi 密码计算得出的。出于安全考虑，使用难以猜测的强密码很重要。

### WPA3 SAE 密钥交换协议

SAE（对等同时身份验证）是一种密钥交换协议，它消除了加密密钥的重用，并还提供“前向保密”。前向保密防止攻击者解密先前记录的互联网连接，即使他们知道 WPA3 密码。SAE 还使用对等连接来建立交换，这可以防止中间人密钥拦截攻击。

### Wi-Fi 如何使用分配给它的无线频谱

Wi-Fi 可以使用 2.4 GHz ISM（工业科学医疗）频段和 5 GHz 频段。2.4 GHz 频段非常拥挤，因为它相对较窄，并且也被 BLE 和 Zigbee 等其他协议使用。相比之下，5 GHz 频段拥挤程度远低。虽然在理论上 Wi-Fi

