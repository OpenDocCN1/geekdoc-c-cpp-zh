

Table 9.19. USB主机相关寄存器的位值及其功能。

| 位 | 名称 | 复位值 | 功能 |
|---|---|---|---|
| | | | USB设备控制寄存器 (USBDEVCTL) |
| 7 | DEV | 1 | 0: USB控制器在电缆的OTG A端运行。1: USB控制器在电缆的OTG B端运行。 |
| 6 | FSDEV | 0 | 1: 端口上未检测到全速设备。0: 端口上已检测到全速设备。 |
| 5 | LSDEV | 0 | 1: 端口上未检测到低速设备。0: 端口上已检测到低速设备。 |
| 4:3 | VBUS | 0x0 | 0x0: 低于SessionEnd。VBUS被检测为低于0.5V。0x1: 高于SessionEnd。VBUS被检测为高于0.5V且低于1.5V。0x2: 高于AValid。VBUS被检测为高于1.5V且低于4.75V。0x3: 高于VBUSValid。VBUS被检测为高于4.75V。 |
| 2 | HOST | 0 | 0: USB控制器作为设备运行。1: USB控制器作为主机运行。 |
| 1 | HOSTREQ | 0 | 0: 无效。1: 进入SUSPEND模式时发起主机协商。 |
| 0 | SESSION | 0 | 0: 会话结束。1: 会话开始。 |
| | | | USB类型端点0寄存器 (USBTYPE0) |
| 7:6 | SPEED | 0x0 | 0x0 ~ 0x1: 保留。0x2: 全速。0x3: 低速。 |
| | | | USB NAK限制寄存器 (USBNAKLMT) |
| 4:0 | NAKLMT | 0x0 | EP0 NAK限制：该字段指定在接收到一连串NAK响应后的帧数。 |
| | | | USB发送功能地址端点0~7寄存器 (USBTXFUNCADDR0~7) |
| 6:0 | ADDR | 0x0 | 设备地址：指定目标设备的USB总线地址。 |
| | | | USB接收功能地址端点1~7寄存器 (USBRXFUNCADDR1~7) |
| 6:0 | ADDR | 0x0 | 设备地址：指定目标设备的USB总线地址。 |
| | | | USB主机发送配置类型端点寄存器1~7 (USBTXTYPE1~7) |
| 7:6 | SPEED | 0x0 | 0x0: 目标使用与USB控制器相同的连接速度（默认）。0x1: 保留。0x2: 全速。0x3: 低速。 |
| 5:4 | PROTO | 0x0 | 0x0: 控制。0x1: 同步。0x2: 批量。0x3: 中断。 |
| 3:0 | TEP | 0x0 | 目标端点号：软件必须将此值配置为在设备枚举期间返回给USB控制器的发送端点描述符中包含的端点号。 |
| | | | USB主机配置接收端点寄存器1~7 (USBRXTYPE1~7) |
| 7:6 | SPEED | 0x0 | 0x0: 目标使用与USB控制器相同的连接速度（默认）。0x1: 保留。0x2: 全速。0x3: 低速。 |
| 5:4 | PROTO | 0x0 | 0x0: 控制。0x1: 同步。0x2: 批量。0x3: 中断。 |
| 3:0 | TEP | 0x0 | 目标端点号：软件必须将此值设置为在设备枚举期间返回给USB控制器的接收端点描述符中包含的端点号。 |

这些寄存器与USB主机发送配置类型端点1~7 (USBTXTYPE1~USBTXTYPE7)寄存器类似，未在图9.28中显示。

## 9.4.6.2 USB设备相关寄存器

只有一个寄存器，USB设备功能地址 (USBFADDR)，是专门为设备设计的。这是一个8位寄存器，但只有7位，即位6:0或位字段FUNCADDR用于定义通过SET_ADDRESS命令接收到的设备功能地址。

## 9.4.6.3 USB主机/设备相关寄存器

此组包含相当多的寄存器，因为这些寄存器既可由主机和设备使用，也可用于OTG模式：

- USB电源寄存器 (USBPOWER)
- USB测试模式寄存器 (USBTEST)
- USB端点索引 (USBEPIX)
- USB最大发送数据端点1~7 (USBTXMAXP1~USBTXMAXP7)
- USB最大接收数据端点1~7 (USBRXMAXP1~USBRXMAXP7)
- USB控制和状态端点0低 (USBCSRL0)
- USB控制和状态端点0高 (USBCSRH0)
- USB接收字节计数端点0 (USBCOUNT0)
- USB发送控制和状态端点1~7低 (USBTXCSRL1~USBTXCSRL7)
- USB发送控制&状态端点1~7高 (USBTXCSRH1~USBTXCSRH7)
- USB最大接收数据端点1~7 (USBRXMAXP1~USBRXMAXP7)
- USB接收控制和状态端点1~7低 (USBRXCSRL1~USBRXCSRL7)
- USB接收控制和状态端点1~7高 (USBRXCSRH1~USBRXCSRH7)

图9.29显示了这些寄存器的位字段。此组中大多数寄存器是成对的，一个用于OTG A/主机，另一个用于OTG B/设备。这些寄存器的位字段和功能如表9.20所示。

![](img/29c1e26d256d271a32813b5132218e81_797_0.png)

图9.29. USB主机/设备相关寄存器。

| 位 | 名称 | 复位值 | 功能 |
|---|---|---|---|
| 7:4 | Reserved | 0x2 | 保留 |
| 3 | RESET | 0 | 0: 结束总线上的RESET信号。1: 启用总线上的RESET信号。 |
| 2 | RESUME | 0 | 0: 结束总线上的RESUME信号。1: 当设备处于SUSPEND模式时启用RESUME信号。 |
| 1 | SUSPEND | 0 | 0: 无效。1: 启用SUSPEND模式。 |
| 0 | PWRDNPHY | 0 | 关闭PHY：0: 无效。1: 关闭内部USB PHY。 |

## 9.4.6.4 USB FIFO相关寄存器

此组中的寄存器用于控制和管理FIFO的操作：

- USB发送FIFO起始地址 (USBTXFIFOADD) 寄存器
- USB接收FIFO起始地址 (USBRXFIFOADD) 寄存器
- USB发送动态FIFO大小 (USBTXFIFOSZ) 寄存器
- USB接收动态FIFO大小 (USBRXFIFOSZ) 寄存器

图9.30显示了这些寄存器的位字段。此组中的所有寄存器都是成对的，一个用于OTG A/主机，另一个用于OTG B/设备。然而，

| 位 | 名称 | 复位值 | 功能 |
|---|---|---|---|
| 7 | ISOUP | 0 | 同步更新：0: 无效。1: USB控制器在USBTXCSRLn寄存器中设置TXPKTRDY位时，等待SOF令牌，然后再通过USB发送数据包。如果发生错误，数据包将在当前帧或微帧结束时发送。此位在批量端点或DMA模式下无效。 |
| 6 | SOFTCON | 0 | 软连接/连接：0: USB D+/D-线处于高阻态。1: USB D+/D-线已启用。 |
| 5:4 | Reserved | 0x2 | 保留 |
| 3 | RESET | 0 | 0: 总线上不存在RESET信号。1: 总线上存在RESET信号。 |
| 2 | RESUME | 0 | 0: 结束总线上的RESUME信号。1: 当设备处于SUSPEND模式时启用RESUME信号。 |
| 1 | SUSPEND | 0 | 0: 当软件读取中断寄存器或设置上述RESUME位时，此位被清除。1: USB控制器处于SUSPEND模式。 |
| 0 | PWRDNPHY | 0 | 关闭PHY：0: 无效。1: 关闭内部USB PHY。 |
| 7 | FORCEH | 0 | 强制主机模式：0: 无效。1: 当SESSION位设置时，无论USB控制器是否连接到任何外设，都强制USB控制器进入主机模式。 |
| 6 | FIFOACC | 0 | FIFO访问：0: 无效。1: 将端点0发送FIFO中的数据包传输到端点0接收FIFO。 |
| 5 | FORCEFS | 0 | 强制全速：0: USB控制器以低速运行。1: 在接收到USB RESET时，强制USB控制器进入全速模式。 |

表9.20c. USB主机/设备相关寄存器的位值及其功能。

| 位 | 名称 | 复位值 | 功能 |
|---|---|---|---|
| | | | USB测试模式寄存器 (USBTEST)—OTG B/设备 |
| 7 | Reserved | 0 | 保留。 |
| 6 | FIFOACC | 0 | FIFO访问：0: 无效；1: 将端点0发送FIFO中的数据包传输到端点0接收FIFO。 |
| 5 | FORCEFS | 0 | 强制全速模式：0: USB控制器以低速运行；1: 在操作USB设备时，强制USB控制器以全速模式运行。 |
| | | | USB端点索引 (USBEPIDX) 寄存器—OTG A/主机和OTG B/设备 |
| 7:4 | Reserved | 0x0 | 保留。 |
| 3:0 | EPIDX | 0x0 | 端点索引：此位字段配置在读取或写入USB控制器的某个端点寄存器时访问哪个端点。值0x0对应端点0，值0x7对应端点7。 |
| | | | USB最大发送数据端点1–7 (USBMAXP1–USBMAXP7) 寄存器—OTG A/主机 & OTG B/设备 |
| 15:11 | Reserved | 0x0 | 保留。 |
| 10:0 | MAXLOAD | 0x00 | 此字段指定每次事务的最大有效载荷字节数。 |
| | | | USB最大接收数据端点1–7 (USBMAXP1–USBMAXP7) 寄存器—OTG A/主机 & OTG B/设备 |
| 15:11 | Reserved | 0x0 | 保留。 |
| 10:0 | MAXLOAD | 0x000 | 此字段指定每次事务的最大有效载荷字节数。 |
| | | | USB控制和状态端点0低 (USBCSRL0) 寄存器—OTG A/主机 |
| 7 | NAKTO | 0 | NAK超时：0: 无超时；1: 指示端点0在接收到NAK响应的时间超过USBNAKLMT寄存器设置的时间后已停止。 |
| 6 | STATUS | 0 | STATUS数据包：0: 无请求；1: 指示STATUS事务。此位必须与TXRDY或REQPKT位同时设置。 |
| 5 | REQPKT | 0 | 请求数据包：0: 无请求；1: 请求IN事务。当RXRDY位设置时，此位被清除。 |
| 4 | ERROR | 0 | 错误：0: 无错误；1: 已尝试三次与目标进行事务但无响应。当TXRDY位设置时，此位被清除。 |
| 3 | SETUP | 0 | SETUP数据包：0: 无SETUP令牌；1: 对于该事务发送SETUP令牌而非OUT令牌。此位应与TXRDY位同时设置。 |
| 2 | STALLED | 0 | 停止：0: 未收到握手；1: 已收到STALL握手。软件必须清除此位。 |
| 1 | TXRDY | 0 | 发送数据包就绪：0: 此位自动清除；1: 软件在将数据包加载到TX FIFO后设置此位。在这种情况下，USBTXIS寄存器中的EP0位也会被设置。如果TXRDY和SETUP位都设置，则发送SETUP数据包。如果仅设置TXRDY，则发送OUT数据包。数据包传输后，此位自动清除。 |
| 0 | RXRDY | 0 | 接收数据包就绪：0: 未接收到数据包；1: 指示RX FIFO中已接收到数据包。在这种情况下，USBTXIS寄存器中的EP0位也会被设置。软件必须在从FIFO读取数据包后清除此位，以确认数据已被读取。 |
| | | | USB控制和状态端点0低 (USBCSRL0) 寄存器—OTG B/设备 |
| 7 | SETENDC | 0 | SETUP结束清除：向此位写入1会清除SETEND位。 |
| 6 | RXRDYC | 0 | RXRDY清除：向此位写入1会清除RXRDY位。 |
| 5 | STALL | 0 | 发送停止：0: 无效；1: 终止当前事务并发送STALL握手。 |
| 4 | SETEND | 0 | SETUP结束控制：当控制事务在DATAEND位设置之前结束时，此位被设置。假定控制事务在DATAEND位设置之前结束。在这种情况下，USBTXIS寄存器中的EP0位也会被设置。 |
| 3 | DATAEND | 0 | 数据结束：0: 无效；1: 在以下情况设置此位：为最后一个数据包设置TXRDY时。在卸载最后一个数据包后清除RXRDY时。为零长度数据包设置TXRDY时。 |

