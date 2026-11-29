
- 4. https://microchipdeveloper.com/wireless:ble-link-layer-packet-types
- 5. www.bluetooth.com/specifications/assigned-numbers/generic-access-profile
- 6. https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrf/samples/bl.html
- 7. https://docs.zephyrproject.org/latest/samples/bluetooth/bluetooth.html
- 8. https://antmicro.com/blog/2022/04/developing-and-testing-ble-on-nrf52840-with-renode-and-zephyr/

## Zephyr RTOS 和以太网、Wi-Fi 和 TCP/IP

网络是物联网的核心，Zephyr 提供了广泛的嵌入式 TCP/IP 网络支持。本章假设您已具备计算机网络和 TCP/IP 的基本了解。重点将放在使用 Zephyr RTOS 网络框架开发应用程序。

Zephyr 的网络协议栈是 Zephyr OS 的协议栈实现。与大多数网络协议栈一样，它具有分层架构，其中与给定层关联的接口为其他层提供服务。在 Zephyr 中，要纳入应用程序的网络协议栈功能是通过选择所需的 Kconfig 选项来指定的。

Zephyr 的网络协议栈包含许多组件，其架构在图 8-1 至 8-3 的图表中进行了总结，从应用层一直到物理层。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_388_0.png)

图 8-1. 网络应用

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_388_1.png)

图 8-2. 网络协议

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_389_0.png)

图 8-3. 网络设备驱动程序

Zephyr 网络应用程序可以使用 Zephyr 提供的应用层协议库。或者，可以开发直接使用 Zephyr 的 BSD Sockets API 实现的网络应用程序。Zephyr 还提供了网络管理 API，可用于配置网络并设置网络参数，例如网络链路选项、启动扫描（在适用时）、监听网络配置事件等。Zephyr 的网络接口 API 可用于执行诸如为网络接口分配 IP 地址、使网络接口下线等操作。

Zephyr 支持的应用层协议包括 CoAP、LwM2M 和 MQTT。

Zephyr 支持的 TCP/IP 第 3 层和第 4 层协议包括 IPv6、IPv4、UDP、TCP、ICMPv4 和 ICMPv6，这些协议通过 BSD Sockets API 访问。

Zephyr 支持的第 2 层（链路层）网络技术包括以太网、IEEE 802.15.4、Bluetooth 和 CAN 总线。

底层设备驱动程序负责物理层的网络数据包发送和接收。

实现 Zephyr 网络应用程序的常见做法是在用户空间上下文中运行应用程序代码，在内核空间上下文中运行网络协议栈代码。

Zephyr 网络接口抽象层在为网络接口提供通用 API 功能方面发挥着重要作用，尤其是设置网络接口上线或下线的能力。发送和接收数据的数据传输通过网络接口进行。在 Zephyr 中，网络接口不能在运行时创建。作为构建过程的一部分，会创建一个包含网络接口信息的特殊链接器节，并在链接时用它们填充该节。网络接口通过使用 NET_DEVICE_INIT() 宏或更专用的变体来创建。在以太网的情况下，应使用 ETH_NET_DEVICE_INIT() 宏，因为如果启用了 CONFIG_NET_VLAN，它会自动创建 VLAN 接口。网络初始化宏主要用于网络设备驱动程序实现。

可以通过调用 net_if_up() 使网络接口上线，通过调用 net_if_down() 使其下线。在 Zephyr 中，默认行为是当网络设备上电时，网络接口也会上线。网络接口可以通过 struct net_if * 指针或通过网络接口索引来引用。可以通过调用 net_if_get_by_index() 从其索引解析网络接口，并通过调用 net_if_get_by_iface() 从接口指针解析。

对于 IP 网络，必须正确设置网络设备的 IP 地址。IP 地址可以通过 DHCPv4 自动设置，也可以通过使用 net_if_ipv4_addr_add() 等 API 函数手动设置。

Zephyr 网络框架提供了一种对特定类别数据包进行优先级排序的机制。其目的是使高优先级数据包能够比低优先级数据包更早发送或接收。为了支持数据包优先级，Zephyr 提供了 CONFIG_NET_TC_TX_COUNT 和 CONFIG_NET_TC_RX_COUNT 选项。

CONFIG_NET_TC_TX_COUNT 用于定义网络设备可以拥有的 Tx（发送）流量类数量，CONFIG_NET_TC_RX_COUNT 用于定义网络设备可以拥有的 Rx（接收）流量类数量。

然后可以将网络数据包优先级映射到流量类，以便高优先级数据包能够在低优先级数据包之前处理。这涉及每个优先级的一个队列，每个队列的处理由单独的线程处理，较高的流量类值对应较低的线程优先级值。在传输类的情况下，如果类数为 0，传输网络流量会直接推送到驱动程序，没有任何队列。在接收类的情况下，计数值为 0 表示所有网络流量将从驱动程序推送到应用程序线程，没有任何中间 RX 队列。设备驱动程序和应用程序之间存在一个接收套接字队列。禁用 RX 线程的效果是，通常在 IRQ 上下文中运行的网络设备驱动程序会将数据包一直处理到应用程序。这种处理的一个后果是，如果 RX 处理相对于数据包到达速率耗时，则其他传入数据包可能会丢失。

在启用 USERSPACE 支持的情况下，当前实现中至少需要启用 1 个 TX 线程和 1 个 RX 线程。Zephyr 可用于为以太网等网络技术配置混杂模式（在适用时）。如果启用了 CONFIG_NET_PROMISCUOUS_MODE，则网络设备驱动程序能够接收的所有网络数据包都将被接受。如果未配置混杂模式，则只有以太网设备 MAC 地址的目标数据包才会被接受。通常，混杂模式用于监控所有流量。它通常不会在内存和处理资源有限的嵌入式系统上配置。

## Zephyr 和网络管理

RFC 2863 标准涉及管理信息库（MIB）中用于管理网络接口的托管对象的那一部分。它识别了 Zephyr 的两个接口状态，即管理状态和操作状态。管理状态指示接口是上线还是下线。在 Zephyr 中，它由 NET_IF_UP 标志表示，由应用程序控制。可以通过调用 net_if_up() 或 net_if_down() 函数更改其值。仅仅因为接口处于上线状态并不意味着它已准备好发送或接收数据包。操作状态表示内部接口状态。每当应用程序使接口上线/下线（管理状态更改）、接口被驱动程序/L2 通知 PHY（第 1 层）状态已更改，或接口被驱动程序/L2 通知其加入/离开网络时，操作状态都会更新。

PHY 状态由 NET_IF_LOWER_UP 标志表示，可以通过 net_if_carrier_on() 和 net_if_carrier_off() 函数更改。默认情况下，新初始化的接口会设置该标志。例如，在以太网中，当以太网电缆连接或断开时，载波状态会发生变化。

网络关联状态由 NET_IF_DORMANT 标志表示，可以通过 net_if_dormant_on() 和 net_if_dormant_off() 更改。在 Wi-Fi 的情况下，当 Wi-Fi 驱动程序成功连接到接入点时，休眠状态会发生变化。Wi-Fi 驱动程序在初始化期间将休眠状态设置为 ON，当它检测到已建立与 Wi-Fi 网络的连接时，休眠状态设置为 OFF。

Zephyr 网络 API 提供了多种用于测试接口状态的函数，例如 net_if_is_admin_up()、net_if_is_carrier_ok() 和 net_if_is_dormant()。

Zephyr 网络支持非常全面，可用的应用层 API 列表包括许多用于 IoT 应用程序的协议，例如

- CoAP
- CoAP 客户端
- HTTP 客户端
