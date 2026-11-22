

```
0000462111 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 3)
0000462123 AO_GATT: Active_l_philo[2] Evt(Sig=EAT_SIG, Pool=1, Ref= 3)
0000462135 Internal Obj=l_philo[2] Sig=EAT_SIG Source=Philo_thinking
0000462146 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462158 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462159 ==QS:TX: Obj=l_philo[1] Sig=QTIMEOUT_INTERNAL Source=Philo_thinking New=Philo_hungry
0000462171 AO_GATT: Active_l_philo[1] Evt(Sig=EAT_SIG, Pool=1, Ref= 2)
0000462183 QM_RX: QPrio= 2, CurrPrio= 5
0000462195 QM_RX: QPrio= 2, CurrPrio= 5
0000462207 TE_ARM : Obj=l_philo[1], timeEvt Act=l_philo[1] nTicks= 8 Interval= 0
    QSINT: Obj=l_philo[1] State=Philo_eating
0000462219 GC_TX: Obj=l_philo[1] Sig=EAT_SIG Source=Philo_hungry New=Philo_eating
0000462231 GC_ATT : Evt(Sig=EAT_SIG, Pool=1, Ref= 1)
0000462243 AO_GATT: Active_l_philo[1] Evt(Sig=EAT_SIG, Pool=1, Ref= 1)
0000462255 Internal Obj=l_philo[0] Sig=EAT_SIG Source=Philo_thinking
0000462265 GC :
0000462277 NP_FUT: Obj=lMsPoolSTO nFree= 10
0000527134 QF_IntR: IsrNest= 1, CurrPrio=255
    TICK : Ctr= 8
0000527153 QF_IntR: IsrNest= 1, CurrPrio=255
0000592281 QF_IntR: IsrNest= 1, CurrPrio=255
... ... ...
```

清单 11.1 中显示的 QS 跟踪日志包含相当详细的信息，因为大多数 QS 记录都已启用（未在 QS 过滤器中被阻止）。以下项目要点突出了跟踪中最有趣的部分，并说明如何解读跟踪数据：

- QS 日志始终包含 QSPY 应用程序版本号、运行的日期和时间，以及 QSPY 主机应用程序使用的所有配置选项。
- 日志通常以 *字典记录* 开头，这些记录提供内存中各种对象地址与其符号名称之间的映射。字典条目没有时间戳。
- 在字典之后，您会看到主动对象初始化。例如，EQ.INIT 记录表示使用 l_tableQueueSto 缓冲区进行事件队列初始化。在此之后，AO.ADD 跟踪记录显示添加了优先级为 6 的 Table 对象。此时，时钟 tick 中断尚未配置，因此所有时间戳均为 0000000000（时间戳始终位于前八列）。
- 主动对象初始化可以包含封装在主动对象内的项目的字典条目。例如，Table 的初始化封装了 l_table 对象的一个对象字典条目，以及状态处理程序 QHsm_top、Table_initial 和 Table_serving 的三个函数字典条目。最后，从 QHsm_top 到 Table_serving 的最顶层初始转换被执行。
- 在主动对象初始化之后，中断被启用，第一个 Tick 中断在时间戳 0000070346 处到达。您可以通过唯一优先级号来确定中断类型。例如，Tick 中断的优先级为 0xFF == 255。
- Tick 中断发生七次。您可以通过比较 Tick 1 和 Tick 2 中断入口之间的时间戳来确定滴答速率，即 ((0000135566 - 0000070346)/7 = 65220 ~= 0x10000)。在 DPP 应用程序的情况下，时间戳由以 1.193182MHz 运行的振荡器驱动的 8254 定时器/计数器的计数器-0 提供。8254 的同一计数器-0 还每 0x10000 个计数生成一次时钟 tick 中断（18.2Hz DOS tick）。
- 在时间戳 0000461783 处进入的 Tick 7 中断中，您会看到一个时间事件向 l_philo[1] 主动对象发布 TIMEOUT_SIG 事件。这会在应用程序中触发大量活动。事实上，在下一个 Tick 8 之前，会发生超过 42 条跟踪记录。

**注意**

QSPY 人类可读格式中包含各种跟踪记录的许多晦涩名称。本书代码中提供的“QSPY 参考手册”（参见第 11.6.6 节）包含所有预定义 QS 跟踪记录及其参数的文档。

## 11.3 QS 目标组件

Quantum Spy 跟踪系统的目标驻留组件称为 QS。QS 目标组件由环形缓冲区、QS 过滤器以及添加到 QEP、QF、QK 和应用程序中的插桩代码组成，如图 11.3 所示。

![](img/7492738fd56bd2632c3f3134e0cf0873_584_0.png)

**图 11.3：QS 目标组件的结构。**

使用 QS 进行软件跟踪比原始 `printf()` 语句要少侵入性得多，因为所有数据格式化都从目标系统中移除，并在事后于主机上完成。此外，目标代码时间关键路径中产生的数据日志记录开销已降低到仅将数据存储到跟踪缓冲区，通常不包括将数据发送出目标设备的开销。在 QS 中，数据日志记录和发送到主机被分离，因此目标系统通常可以在时间关键路径之外执行传输——例如，通过目标 CPU 的空闲循环。

从目标中移除数据格式化的一个良好副产品是，与格式化输出相比，实现了自然的数据压缩。例如，单个字节的 ASCII 表示需要两个十六进制数字（以及三个十进制数字），因此避免格式化至少使数据密度提高两倍。在此自然压缩的基础上，QS 还使用数据字典和压缩格式信息等技术，在实践中相比于展开的人类可读格式，压缩比可达 4 到 5 倍。

显然，QS 无法完全消除软件跟踪的开销。但借助 QS 中提供的细粒度过滤器，您可以将此影响降至所需的最小程度。为了最大灵活性，QS 使用两个互补的过滤器级别（参见图 11.3）。第一级是基于跟踪记录类型的过滤，例如进入状态或发布事件。此级别在整个系统中对所有状态机和事件发布全局生效。第二级过滤是特定于组件的。例如，您可以设置过滤器仅跟踪特定的状态机对象。结合这两种互补的过滤条件，可实现非常选择性的跟踪功能。

大多数 QS 跟踪记录都带有时间戳。QS 提供了一个高效的 API 来获取特定于平台的时间戳信息。如果在目标系统中拥有合适的定时器-计数器资源，您可以向 QS 提供所需的精确时间戳信息。时间戳大小可配置为 1、2 或 4 字节。

QS 的最大优势之一是其数据传输协议。QS 协议非常轻量，但包含国际标准化组织（ISO）定义的高级别数据链路控制（HDLC）协议 [HDLC] 的许多元素。该协议具有检测传输错误的机制，并允许在出现任何错误（例如由于 RAM 缓冲区溢出导致的数据丢失）后立即重新同步。

最后，QS 包含一个用于实现向主机传输数据的轻量级 API。该 API 支持任何实现策略（轮询、中断、DMA 等）和任何物理传输层（例如，串行端口、SPI、USB、以太网、数据文件等）。

### 11.3.1 QS 源代码组织

清单 11.2 显示了构成 C 语言中 QS 软件跟踪组件的平台无关目录和文件。C++ 版本的结构几乎相同，只是实现文件的扩展名为 .cpp。

```
Listing 11.2 Platform-independent QS source code organization

<qp>\<qp\>     - QP/C root directory (<qp>\<qp\>cpp for QP/C++)
|--include/    - QP platform-independent header files
|   +--qe.h    - QS platform-independent active interface
|   +--qa_dummy.h - QS platform-independent inactive interface
+--qs/         - QS target component
|   +--source/ - QS platform-independent source code (*.C files)
++qs_pkg.h - internal_packet-scope interface for QS implementation
++qs.c - internal ring buffer and formatted output functions
++qs_.c - definition of basic unformatted output functions
++qs_blk.c - definition of byte-oriented interface QS_getBlock()
++qs_byte.c - definition of byte-oriented interface QS_getByte()
++qs_f32.c - definition of 32-bit floating point output QS_f32()
++qs_f64.c - definition of 64-bit floating point output QS_f64()
++qs_mem.c - definition of memory-block output
++qs_str.c - definition of zero-terminated string output
++ports\ - Platform-specific QP ports
++*. - Platform-specific QP examples
++...\ 
++...\ 
```

QS 源文件通常每个文件只包含一个函数或一个数据结构定义。这种设计旨在将 QS 部署为细粒度库，以便与您的应用程序静态链接。细粒度意味着 QS 库由多个小型松耦合模块（目标文件）组成，而不是一个包含所有功能的单一模块。

### 11.3.2 QS 平台无关头文件

qs.h 和 qs_dummy.h

与大多数 C 或 C++ 软件跟踪系统一样，QS 严重依赖 C 预处理器，以便在编译时启用或禁用跟踪插桩，而无需更改已插桩的源代码。

> **注意**
> 
> 大多数 QS 功能以预处理器宏的形式提供。取决于全局宏 Q_SPY，QS 功能要么被定义为提供实际的 QS 服务，要么被“虚拟化”以防止在未定义全局宏 Q_SPY 时生成任何代码。这样一来，QS 插桩可以始终保留在代码中，但仅在使用宏 Q_SPY 定义编译代码时才会激活。您通常通过编译器选项（通常是 -D）在外部定义宏 Q_SPY。

清单 11.3 显示了平台无关头文件 <qp>\qp\include\qs.h，该文件指定了所有 QS 功能的活动接口。平台无关头文件 <qp>\qp\include\qs_dummy.h（如清单 11.4 所示）指定了

