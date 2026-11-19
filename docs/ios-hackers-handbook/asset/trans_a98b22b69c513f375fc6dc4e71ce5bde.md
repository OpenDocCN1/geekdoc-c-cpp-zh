

```
# Logging levels can also be defined for individual source files.
# 00 -86,4 +86,4 @@
# YOU MUST HAVE A MATCHING libusrp AS WELL!!
#-TRX.Path .../Transceiver/transceiver
#+TRX.Path .../TransceiverSM2/transceiver
#+FRX.Path .../Transceiver/transceiver
#+FTX.Path .../TransceiverSM2/transceiver
# GSM.RX ...
# 00 -182,3 +182,3 @@
# Things to query during registration updates.
#+Control.LUR.QueryIMEI
#+Control.LUR.QueryIMEI
# Optional Control.LUR.QueryIMEI
# 00 -197,3 +197,3 @@
# Maximum allowed ages of a TMSI, in hours.
#+Control.TMSTable.MaxAge 72
#+Control.TMSTable.MaxAge 24
```

```
# -259,3 +259,3 @@
# Location Area Code, 0-65535
# GSM.LAC 1000
# GSM.LAC 42
# Cell ID, 0-65535
# 00 -286,5 +286,5 @@
# Valid ARFCN range depends on the band.
# GSM.ARFCN 51
#+GSM.ARFCN 51
# ARFCN 975 is inside the US ISM-900 band and also in the GSM900 band.
#+GSM.ARFCN 975
# GSM.ARFCN 975
# ARFCN 207 was what we ran at BM2008, I think, in the GSM850 band.
# 00 -295,3 +295,3 @@
# Should probably include our own ARFCN
# GSM.Neighbors 39 41 43
#+GSM.Neighbors 39 41 975
# GSM.Neighbors 207
```

请务必根据您获准发射的频率，调整 GSM_ARFCN、GSM_ARFCN、GSM_Band 和 GSM_Neighbours。

请注意，默认情况下，您正在以所谓的 *开放配置* 运行 OpenBTS —— 这意味着任何尝试与测试网络注册的移动设备都将被允许。这可能会产生不想要的副作用，尤其是在您未正确限制发射功率和/或位于其他网络信号仅为弱信号的区域时。设备可能会无意中漫游到您的网络。为防止这种情况，您可以运行需要将每个 IMSI 与 Asterisk 注册的 *封闭配置*。

连接硬件后，您应执行简单检查，以确保一切设置正确。为此测试，您可以使用 `testcall` 功能，该功能稍后也将用于发送原始 GSM 第 3 层消息。

首先，安装 libmich 库（来自 https://github.com/mitshell/libmich，如果使用提供的虚拟机则不需要），这是一个用于使用 Python 虚拟机创建第 3 层消息的实用库。接下来，启动 OpenBTS 并将您的 iPhone 注册到测试网络。要选择测试网络，请在设置应用的运营商部分禁用网络自动选择，并选择名为 00101 的移动网络。

如果在查看或注册测试网络时遇到问题，可以尝试将 iPhone 切换到飞行模式至少 5 秒钟。之后禁用飞行模式并再次执行网络选择过程；您的手机将执行完整扫描。

注册到网络后，您可以模拟呼叫建立的第一阶段。使用以下命令为 iPhone 设置信道：

```
OpenBTS> tmsis
TMSI       IMSI                    IMEI (SV)              age used
0x4f5e0ccc 262XXXXXXXXXXXXXX 01XXXXXXXXXXXXXXX 293s 293s

1 TMSIs in table
OpenBTS> testcall 262XXXXXXXXXXXXXX 60
OpenBTS> calls
1804289383 TI=(1,0) IMSI=262XXXXXXXXXXXXXX Test from=0 0.931State=active
SIPSState=NULL (2 sec)
1 transactions in table
```

在前面的示例中，命令 `tmsis` 显示已注册 iPhone 的临时移动用户识别码（TMSI）到其国际移动用户识别码（IMSI）的映射，同时还包括国际移动设备识别码和软件版本（IMEISV）以及初始注册时间和最后使用时间。`testcall` 命令打开一个 UDP 套接字——默认在端口 28670 上——以及到由第二个参数中指定的 IMSI 的移动设备的信道。该信道应保持打开的秒数在第二个参数中指定。这样，您可以向 UDP 端口发送数据报，这些数据报将作为 GSM 第 3 层数据包转发到移动设备，反之亦然。任何时候，只能有一个 `testcall` 实例处于活动状态。要查看建立了哪些呼叫，可以使用 `calls` 命令。

然后在另一个终端中运行以下简单的 Python 脚本来模拟呼叫设置：

```python
import socket
import time

from libmich.formats import *

TESTCALL_PORT = 28670

tcsock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
tcsock.sendto(str(L3Mobile.SETUP()), ( '127.0.0.1', TESTCALL_PORT))
```

执行此脚本后，您的 iPhone 应该会响铃。请注意，在发送初始呼叫设置消息后，您并未跟踪状态转换；因此，手机在响铃时会显得冻结。如果此测试成功，只需关闭 OpenBTS 即可。

## 封闭配置和 Asterisk 拨号规则

在前面的描述中，您不需要配置 Asterisk，因为您正在以开放配置运行 OpenBTS。如果您想以封闭配置运行 OpenBTS，或在测试网络中在多个已注册手机之间拨打电话，则无法避免对 Asterisk 进行至少基本配置。作为最低要求，您可以将以下行附加到默认的 extensions.conf：

```
[sip-openbts]
exten => 6666,1,Dial(SIP/IMSI2620XXXXXXXXX)
exten => 7777,1,Dial(SIP/IMSI2620YYYYYYYYYYY)
```

以及以下行到默认的 sip.conf ：

```
[IMSI2620XXXXXXXXX]
callerid=6666
canreinvite=no
type=friend
context=sip-openbts
allow=gsm
host=dynamic
[IMSI2620YYYYYYYYYYY]
callerid=7777
canreinvite=no
type=friend
context=sip-openbts
allow=gsm
host=dynamic
```

请确保 sip.conf 和 extensions.conf 中的 context 和 IMSI 标识符匹配。

## 堆栈下的 RTOS

现代智能手机的蜂窝基带可以被视为一个独立子系统——它在自己的处理器上运行自己的操作系统，并配有专用协处理器（例如，DSP、加密和 3G 协处理器）。这可归因于蜂窝通信的实时要求。因此，蜂窝协议栈下的操作系统是专用实时操作系统，有时属于基带协议栈供应商的专有系统——如高通的 REX 所示。但更常见的是，蜂窝协议栈的所有者只是获得了商业可用操作系统的许可，以在其上运行蜂窝协议栈。这些操作系统的主要任务是高效且在实时约束下管理处理器、内存和附加设备等资源——这使它们通常看起来与桌面操作系统大不相同，尽管它们并非如此。

以下部分将简要介绍不同版本 iOS 设备中使用的三种不同实时操作系统。它们还将解释每种系统中任务/线程控制、任务/线程间通信和锁定机制、内存管理以及内存保护的工作原理。

## Nucleus PLUS

Nucleus PLUS 是由 Mentor Graphics 分发的广泛使用的商业 RTOS。它以源代码形式交付给付费的被许可人。S-Gold 2 和 X-Gold 608 的基带均运行在 Nucleus PLUS 上。不幸的是，目前没有关于 Nucleus PLUS 的优秀公开文档；不过，官方手册已泄露。

在 Nucleus PLUS 中，执行单元称为任务。任务可以在 Nucleus PLUS 中动态创建和删除，并在任务创建时定义的优先级下运行。对于每个优先级别，该级别上的所有任务都以轮询方式进行时间片轮转运行；它们也可以显式释放处理器。任务可以抢占优先级较低的其他任务。抢占可以被禁用——不仅可以全局禁用，也可以针对每个任务单独禁用。中断服务例程（ISR）是不同种类的执行单元。区分了几种不同类型的 ISR。第一种是用户 ISR，它不能使用任何 Nucleus PLUS 服务，并且需要自行保存和恢复其使用的寄存器。它们直接绑定到中断向量，并不通过 Nucleus PLUS 注册。接下来是低级 ISR（LISR），即一级中断处理程序；以及高级 ISR（HISR），即二级中断处理程序。LISR 对 Nucleus PLUS 服务的访问权限有限，并且绑定到中断向量，而 HISR 的调度方式类似于任务，并可以调用大多数 Nucleus PLUS 服务。

Nucleus PLUS 区分两种不同的内存分配方式：分区内存和动态内存。这两种内存类型都在内存池中管理，必须先定义内存池，然后才能从中进行分配。当无法立即执行分配时，任务可以被挂起，导致它们等待直到合适的内存块空闲出来。分区内存是一种仅允许以固定大小块进行分配的内存形式。每次调用分配函数都会从池中获取一个恰好为该固定大小的块。这种内存管理类型在嵌入式

