

重点将放在针对 nRF52840 DK 开发板构建的应用程序上。nRF52840 DK 板的 Renode 仪表板信息如图 10-12 所示。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_534_0.png)

### 图 10-12. Renode 仪表板 – nRF52840 DK 板信息

运行示例应用程序产生的 UART 输出可以在仪表板处理器网页的 UART 输出窗口中显示。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_535_0.png)

### 图 10-13. 适用于 nRF52840 DK 板的 Renode Hello World

单击“外设”选项卡可获取 Renode 仿真中支持的各种设备外设的信息。

| 软件 | 硬件 | 外设 |
|---|---|---|
| 0x40027000-0x40028000 usbd | usb | Nordic nrf-usbd |
| 0x40028000-0x40029000 qspi | flash-controller | Nordic nrf-qspi |
| 0x4002f000-0x40030000 spi3 | spi | Nordic nrf-spim |
| 0x50000000-0x50000500 gpio0 | gpio | Nordic nrf-gpio |
| 0x50000300-0x50000800 gpio1 | gpio | Nordic nrf-gpio |
| 0x5002a000-0x5002b000 cryptocell | crypto | Nordic nrf-cc310 |
| 0x5021b000-0x5022c000 cryptocell310 | crypto | ARM cryptocell-310 |
| 0x4000e100-0x4000ed00 nvic | interrupt-controller | ARM v7m-nvic |

### 图 10-14. Renode – 仿真中可用的受支持模拟外设

单击 zephyr（蓝色风筝）图标将显示 Zephyr 设备驱动程序源代码。

单击“外设”选项卡中表格第二列中的链接（如果存在）将显示 C# 仿真器代码，例如，针对 uart0。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_536_0.png)

### 图 10-15. Renode – UART 驱动程序仿真的 C# 源代码

研究设备驱动程序源代码和仿真器源代码是学习如何为新设备编写驱动程序代码以及如何为这些设备编写仿真器代码的好方法。

## 在 Renode 中构建 nRF52840 DK 应用程序并运行它

“就餐哲学家”示例是广泛使用的场景，用于演示多线程和“死锁可能性”的发生。

它是用于测试目标板及其 Renode 仿真的示例之一。在 Renode 中运行该示例时，结果将显示在 Renode 板仪表板上。

可以通过手动输入适当的监视器命令在 Renode 中运行就餐哲学家示例。稍后，这些命令可以收集为一个 Renode 脚本。

第一步是使用 Zephyr west 工具为特定目标板构建就餐哲学家演示，例如：

```
west build -b nrf52840dk_nrf52840 -p=auto -- -force -d dining_philosophers_demo ./zephyr/samples/philosophers
```

west 工具会创建一个构建目录，项目将在其中构建。如果一切顺利，它将包含一个 zephyr 子目录，编译后的应用程序（名为 zephyr.elf）将位于其中。

要在 Renode 中运行应用程序代码，需要先启动 renode，然后在监视器窗口中输入单个命令，或者调用包含多个命令的 renode 脚本文件。

在包含 renode 的目录中，运行 renode 命令，这将打开 renode 监视器窗口。

当命令输入到监视器窗口时，输出将写入启动 renode 的 PowerShell 窗口。

在 renode 中运行仿真的基本模式如下：

- 1. 创建一台机器（如果未提供显式名称，则会自动生成一个，例如 machine-0）mach create。
- 2. 加载目标设备机器的 renode 平台描述，LoadPlatformDescription @platforms/cpus/nrf52840.repl。
- 3. 加载要在 renode 仿真器中运行的二进制文件 sysbus LoadELF @C:\ncs\dining_philosophers_demo\zephyr\zephyr.elf。
- 4. 显示将显示 uart 消息的 uart 控制台：
  - showAnalyzer sysbus.uart0
- 5. 使用 start 命令启动仿真。
- 6. 注：仿真可以使用 pause 命令暂停。

以下屏幕截图演示了运行仿真的过程。

```
PS C:\Users\...> renode.exe
(renode) Starting machine emulation...
... [truncated for brevity, actual image contains many lines of log output] ...
13:21:09.466 [WARNING] mcu: Unhandled write to offset 0x0A8, value 0x00000011
```

### 图 10-16. 运行应用程序时的 PowerShell 控制台输出

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_540_0.png)

### 图 10-17. 运行应用程序时的 Renode 监视器控制台输出

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_540_1.png)

### 图 10-18. 运行应用程序时的 Renode UART 终端窗口输出

## 总结及后续方向

本章概述了 Renode 及其在开发和测试 Zephyr 应用程序中的实用性。Renode 是一个庞大且复杂的工具，学习曲线陡峭。可探索的领域包括使用 C# 创建设备和外设仿真 [4] 以及开发利用 Renode 集成的 Robot framework 测试套件的自动化测试流程 [5]。Renode 提供各种 Python 钩子 [6]。Python 可用于仿真简单设备，并且可以从 Renode 命令行监视器调用 Python 脚本。

## 参考文献

- 1. https://en.wikipedia.org/wiki/Pmod_Interface
- 2. www.mikroe.com/click-boards
- 3. https://renode.io/
- 4. https://renode.readthedocs.io/en/latest/advanced/writing-peripherals.html
- 5. https://renode.readthedocs.io/en/latest/introduction/testing.html
- 6. https://renode.readthedocs.io/en/latest/basic/using-python.html

## 在应用程序开发中理解和使用 Zephyr ZBus

### Zephyr ZBus

ZBus 与用于基于 Linux 的系统的 DBus 有许多共同概念。与关注在独立虚拟内存空间中运行的进程之间通信的 DBus 不同，ZBus 关注 Zephyr RTOS 线程之间的通信。

ZBus 的基础模式是观察者模式，其中一个线程可以将消息广播给所有有兴趣接收此类消息的观察者。ZBus 也可用于多对多通信目的。ZBus 支持的通信模式是发布/订阅和消息传递。基于 ZBus 的通信使用共享内存，其性质可以是同步或异步的。

ZBus 的基本抽象是通道。Zephyr 线程向通道发布消息并从通道读取消息。线程还可以观察通道，并在通道被修改时从总线接收通知。

ZBus 架构在图 11-1 中以概念方式说明。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_543_0.png)

### 图 11-1. ZBus 架构的概念概览

使用 ZBus 的应用程序逻辑与硬件无关。应用程序线程通过此总线与其他线程通信。通过 ZBus 相互通信的线程不需要知道彼此的详细信息。从这个意义上说，这些线程彼此解耦。

### ZBus 架构

ZBus 的架构（如下图所示）由以下部分组成：

- 一组通道，每个通道都有一个唯一标识符和控制元数据信息
- 虚拟分布式事件分发器（VDED），它提供用于向观察者发送通知的总线逻辑
- 线程（订阅者线程）和回调（监听器线程），它们执行从总线发布、读取和接收通知的操作

如图 11-2 所示。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_544_0.png)

### 图 11-2. ZBus 架构的示意图概览

可以在通道上执行的 ZBus 操作是发布、读取和订阅。

发布和读取不能在 ISR（中断服务例程）上下文中使用，因为底层操作可能会阻塞。这是因为发布和复制涉及互斥锁定步骤，随后是与共享内存区域之间的内存复制。

ZBus 观察者的注册可以是静态或动态的。静态观察者注册在编译时定义且无法删除。但是，可以通过调用 zbus_obs_set_enable() 方法来抑制它。动态观察者注册可以根据需要在运行时添加和删除。

Zephyr 文档提供了在基于传感器的应用程序中使用 ZBus 的一个相当典型的可能用例。该示例背后的场景在图 11-3 中说明。

