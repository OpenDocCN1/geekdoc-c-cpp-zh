

以下 paniclog 示例描述了在特定已启动内核中发生的内核恐慌。恐慌发生是因为 CPU 尝试从地址 0x41414140 预取下一条指令。这表明基于栈的缓冲区溢出用大量 `a` 字符覆盖了存储的寄存器值和存储的返回地址。然而，paniclog 中最重要的信息是 `lr` 寄存器的值，因为它包含了溢出函数调用后的下一条指令的地址。在这种情况下，这使你能够找到导致溢出的代码。然而，这种调试方法非常有限，不允许你从代码被调用的位置进行回溯，并确定或找到用于到达有问题代码的输入。尽管如此，这种方法一直是所有公开的、iOS 4.3 之前的用于越狱设备的漏洞在内核利用开发期间的主要调试方法。只有在 iOS 4.3 发布后，内核黑客才成功使用了 iOS 内核中包含的更强大的调试能力。

长期以来，通过对 iOS `kernelcache` 文件的二进制分析，已知用于 Mac OS X 内核调试的内核调试协议 KDP 也被编译进了 iOS 内核。要激活它，需要 `debug` 启动参数，或者必须启动一个打补丁的内核。自 `limera1n` bootrom 漏洞（由 George Hotz 创建）发布以来，这对于较新设备（如 iPhone 4）已成为可能。但由于公开越狱工具中的内核补丁存在问题，最初尝试使用它失败了，KDP 被认为被 Apple 在 iOS 上损坏或禁用。然而，过了一段时间后，发现 KDP 实际上部分可用，并且只导致部分功能，在启动时会立即导致内核崩溃。这些信息使得可以追踪公开内核补丁中问题的原因。如今 KDP 完全可用。

最初，使用 KDP 进行 iOS 内核调试是只有 iOS 越狱开发团队成员才能做到的事情，因为他们是唯一能够启动任意内核，或使用启动参数启动最近 iOS 版本的人。这种情况在 Chronic Dev Team 发布名为 `sn1re` 的越狱工具开源版本时首次改变。有了这段代码，每个人最终都能启动不同的内核或提供任意启动参数。与此同时，iPhone Dev Team 将此功能添加到了他们的 `redsn0w` 工具中，使普通最终用户也能使用此功能。现在，启动带有激活 KDP 的内核就像使用 `-a` 选项设置 `debug` 启动参数一样简单：

```
$ ./redsn0w -j -a "debug=0x9*"
```

debug 启动参数实际上是一个位字段，允许你选择或取消选择某些 KDP 功能。表 9-1 列出了你可以通过切换相应位来使用的可能调试功能。支持的位与 Mac OS X 内核调试中可用的位相同，可以从 Apple 提供的内核调试文档中提取。

然而，某些调试功能根本无法按预期工作或完全无法工作。在恐慌或不可屏蔽中断（NMI）时创建内核转储的选项似乎无法工作，原因是 iPhone 内缺乏以太网设备。其他选项（例如在 NMI 时进入调试器）据 Apple 开发者报告应该可以工作，但当你尝试时，它们只会导致恐慌，然后重启。这可能是由另一个损坏的内核补丁引起的。在较新的 iDevice 上，可以通过同时按住电源按钮和音量减按钮几秒钟来触发 NMI。

## 表 9-1: 由 debug 启动参数选择的调试选项

| 名称 | 值 | 描述 |
| :--- | :--- | :--- |
| DB_HALT | 0x01 | 启动时暂停并等待调试器连接。 |
| DB_PRT | 0x02 | 导致内核 printf() 语句发送到控制台。 |
| DB_NMI | 0x04 | 应在 NMI 时暂停。 |
| DB_KPRT | 0x08 | 导致内核 kprintf() 语句发送到控制台。 |
| DB_SLOG | 0x20 | 将诊断信息输出到系统日志。 |
| DB_ARP | 0x40 | 允许调试器进行 ARP 和路由，以便跨路由器调试。 |
| DB_LOG_PI_SCRN | 0x100 | 禁用图形恐慌对话框。 |

在 iPhone 等设备上使用 KDP 之前，你需要解决一些问题。KDP 是一种 UDP 协议，可以通过以太网或串行接口使用，而这两种端口在 iPhone 上都找不到。然而，iPhone 扩展坞连接器引脚定义显示，至少可以通过引脚 12 和 13 访问一个串行端口。这些引脚可用于构建 iPhone 扩展坞连接器转串行适配器。你可以在本书网站（www.wiley.com/go/ioshackershandbook）上找到相关指南，其中解释了完整的扩展坞连接器引脚定义、所需零件和构建过程。

一旦你拥有一个将 iPhone 连接到串行端口的扩展坞连接器转串行适配器，你就会遇到 GNU 调试器（GDB）及其 KDP 支持的另一个问题。默认情况下，GDB 不支持通过串行使用 KDP，因为即使使用串行，KDP 仍将每条消息封装在伪以太网和 UDP 数据包中。由于这个问题不仅影响 iOS，还影响 Mac OS X 内核调试，因此已存在解决方案。2009 年，David Elliott 创建了一个名为 SerialKDPProxy 的工具，它充当 UDP 到串行 KDP 的代理。你应该使用原始工具的一个分支，该分支可在 Github https://github.com/stefanesser/serialKDProxy 上找到，因为原始工具与 Mac OS X Lion 结合使用时无法正常工作。此工具的用法如下：

```
$ ./SerialKDProxy /dev/tty.<serial device name>
Opening /dev/tty.<serial device name>
Waiting for packets, pid=577
AppleH3CamIn: CPU time-base regs mapped at DART translated address:
0x0104502fmail_ipop_setup_config:192 cmd->resetup_cyclesAppleH3CamIn:
:seDriver:
pdieOpenpnit: driver advertises bootloader pages
AppleNANDLegacyFTL::_FTLInit: driver advertises WhiteningData
0x1815MU:: start: DOW00: 1050mV
tart: set VUCKK_PRE1 to 950
AppleD1815PMU::start:A2 x 4 = 8 ,IIAppleNANDFTL::_publishServices:
Creating block device of 3996906 sectors of 8192 bytes
AppleNANDFTL::_publishServices: block device created, ready for work
AppleNANDFTL::setPowerStamappings
```

有了这个设置，你终于可以使用 GDB 连接到等待调试器的 iOS 内核。为了获得最佳效果，你应该使用 iOS SDK 中提供的 GDB 二进制文件，因为它已带有所有必要的 ARM 支持。要让 GDB 通过 SerialKDPProxy 通信，请将其配置为远程 KDP 目标，并告诉它连接到 localhost：

```
$ /Developer/Platforms/iPhoneOS.platform/Developer/usr/bin/gdb -arch armv7 GNU gdb 6.3.50-20050815 (Apple version gdb-1705)
(Fri Jul 1 10:51:44 UTC 2011)
This GDB was configured as
"--host=x86_64-apple-darwin --target=arm-apple-darwin"...
(gdb) target remote-kdp
(gdb) attach 127.0.0.1
Connected.
```

当你尝试此时使用调试器时，你会发现可用性非常有限，因为 GDB 对正在调试的实际目标一无所知。回溯功能无法按预期工作，只显示一个未知条目。另外，检查命令错误地以 ARM 模式而不是 Thumb 模式反汇编代码：

```
(gdb) bt
#0 0x8006e110 in ?? ()
(gdb) x/5i $pc
0x8006e110: undefined
0x8006e114: rscle r2, sp, r0, ls1 #24
0x8006e118: rscsle r2, r9, r0, ls1 #28
0x8006e11c: ldrrni r4, {r1}, -r0, asr #12
0x8006e120: mrrc2 7, 15, pc, r4, cr15
```

要获得正确的反汇编，你必须强制 GDB 考虑 CPSR 寄存器中的 T 位：

```
(gdb) x/6i $pc:
0x8006e111: undefined
0x8006e113: b.n 0x8006e114
0x8006e115: cmp r4, #0
0x8006e117: beq.n 0x8006e0f4
0x8006e119: cmp r6, #0
0x8006e11b: beq.n 0x8006e110
```

解决损坏的回溯问题并不容易。要获得良好的回溯，你需要向 GDB 提供一个符号化的内核二进制文件。使用解密并解包的 kernelcache 二进制文件可以改善情况，但它只提供一组非常小的内核符号。完整的内核符号集不可用，因为 Apple 不希望任何人调试 iOS 内核。因此，它不向公众提供 iOS 内核调试工具包。然而，提供的 Mac OS X 内核调试工具包对于 iOS 内核调试仍然有用，因为它允许你使用类似 dynamics BinDiff 的工具，该工具甚至可以跨 CPU 架构移植符号。或者，idaiostoolkit 为某些 iOS 内核提供了一组更大的已移植内核符号。

这些内核符号的用法如下：
```
/Developer/Platforms/iPhoneOS.platform/Developer/usr/bin/gdb -arch armv7
kernelcache.symbolized
(gdb) target remote-kdp
(gdb) attach 127.0.0.1
Connected.
(gdb) bt
#0 0x8006e110 in sub_8006E03C ()
#1 0x8006e19e in Debugger ()
#2 0x8007402a in sub_80074020 ()
#3 0x8000a490 in kdp_set_ip_and_mac_addresses ()
#4 0x8000a4c8 in sub_8000AC14 ()
#5 0x80020cf6 in sub_80020C98 ()
#6 0x8006c31c in sub_8006C300 ()
```

现在你可以随意设置断点。此演示在地址 0x8017484a 处设置了一个断点，该地址是调用 copyin() 的地址，该调用导致了 paniclog 演示中的基于栈的缓冲区溢出。它位于 setgroups() 系统调用内部：

```
(gdb) break *0x8017484a
Breakpoint 2 at 0x8017484a
(gdb) c
Continuing.
```

