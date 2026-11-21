

符合前面讨论过的条件。但是，一旦防火墙工作器实例在完全启用优先队列（模式 9）的情况下达到 100% 利用率，默认的先进先出（FIFO）排队策略将被暂停，该防火墙工作器上的所有重型连接都将获得最低排队优先级。一旦防火墙工作器实例的利用率降至 100% 以下，所有数据包（包括与大象流相关的数据包）的正常 FIFO 处理将恢复。

检查防火墙是否因负载高而实际启用了优先队列的最简单方法，是通过 cpview 工具的 Advanced...PrioQ 屏幕：

```
CPVIEW.Advanced.PrioQ
-------------------------------------------
Overview SysInfo Network CPU Software-blades Advanced
-------------------------------------------
CPU-Profiler Memory Network SecureXL ClusterXL CoreXL PrioQ S
-------------------------------------------
Overview Instances
-------------------------------------------
PrioQ General Information
-------------------------------------------
PrioQ enabled 0
Number of active queues 8
Queue length limit 512
packet limit/conn 128
```

图 12-164：使用 cpview 检查优先队列状态

在未启用 USFW 的防火墙上，优先队列功能默认设置为仅评估器（模式 1），我建议保持此设置，除非你已确凿识别出大象流/重型连接的存在，并且它们正在为对延迟敏感的连接造成明显的性能问题。虽然在 R80.30 中优先队列仍未默认完全启用（模式 9），但这是一个成熟的功能，并且很可能在未来版本中默认完全启用。要启用完整的优先队列处理，请运行命令 fw ctl multik prioq，并从出现的菜单中选择“On”选项。将需要重新启动。有关优先队列功能的最新信息，请参阅：sk105762: 防火墙优先队列（R77.30 / R80.10 及更高版本）。

如果启用了 USFW，则支持优先队列，但仅限静态优先级模式；实时负载不能用于优先级分类。这意味着，虽然可以创建静态排队规则，将大象流/重型连接排在防火墙工作器实例处理队列的最后，但你必须事先知道大象流的属性才能进行设置。如果启用了 USFW，则无法使用实时连接和 CPU 负载信息来进行动态优先队列调整。有关如何通过 $FWDIR/conf/prioq.conf 配置文件为具有已知属性的大象流设置静态优先队列处理的说明，请参见 sk105762: 防火墙优先队列（R77.30 / R80.10 及更高版本）的第 4 部分。

如果优先队列已启用，并且由于防火墙工作器实例中的 CPU 饱和而变为活动状态，则可能会增加由于饱和工作器上的 CoreXL 输入队列溢出而导致丢包的几率，如这里所述：sk61143: CoreXL 因 "fwmultik inbound packet_from_dispatcher Reason: Instance is currently fully utilized" 而丢弃流量。如果遇到这种特定情况，我建议首先使用本章中描述的其他大象流缓解策略来缓解此问题。就像接口环形缓冲区一样，增加 CoreXL 输入队列缓冲区应被视为最后的手段，因为它只是掩盖了问题的症状，而不是解决实际问题本身。

最后注意一点：优先队列功能在 2 核防火墙上可能无法按预期运行，应保持禁用状态。

## 使用 fast_accel 强制加速大象流

![](img/5214c9d373b0b50ce0e82c177e1d30e2_432_0.png)

虽然使用 fast_accel 功能可确保在 SXL 路径中高效处理大象流量，但这样做会禁用该流量的几乎所有防火墙检测，无论你的访问控制和威胁防护策略如何规定。因此，经过此功能基本列入白名单的流量流中可能会发生各种不好的事情，在使用前需要进行仔细的风险分析。如果涉及的系统之一或两者不受信任和/或不在你组织的直接管理控制之下，则不建议使用 fast_accel。

如果事先知道大象流的属性，则可以基本上强制在 SecureXL 内处理该大象流的数据包。这样做将消除此功能匹配的大象流与在防火墙工作器实例中处理的对延迟敏感的连接之间的竞争，因为大象流的数据包现在是在 SND/IRQ 核上处理的。

无论防火墙是否启用了 USFW，fast_accel 功能均可用，但你可能需要在防火墙上加载最新的 Jumbo HFA 才能获得此功能。fast_accel 功能在任何初始防火墙代码版本（包括 R80.30）中均不存在，后来通过 Jumbo HFA 添加。假设我们有一个具有以下已知属性的大象流：

- 源 IP：192.168.4.96
- 目标 IP：192.168.99.0/24
- 目标端口：22
- IP 协议：6 (TCP)

将此流量强制进入 SND/IRQ 核上的完全加速 SXL 路径的语法如下：

```
fw ctl fast_accel add 192.168.4.96 192.168.99.0/24 22 6
fw ctl fast_accel enable
fw ctl fast_accel show_table
```

```
[Expert@FW]# fw ctl fast_accel show_table
```

| # | 源 IP | 目标 IP | D-端口 | 协议 | 命中次数 |
|---|---|---|---|---|---|
| 1) | 192.168.4.96/32 | 192.168.99.0/24 | 22 | 6 | 0 |

图 12-165：带有命中次数的 fw ctl fast_accel show_table 输出

如果出错，现有的 fast_accel 条目无法编辑；你必须使用 fw ctl fast_accel delete 命令将其删除，然后重新添加。请注意，fw ctl fast_accel show_table 命令将显示已添加的各种 fast_accel 指令的命中次数统计信息，要重置这些统计信息，请执行 fw ctl fast_accel reset_stats 命令。

由于此功能可能具有敏感性，对 fast_accel 功能所做的所有配置更改的审核日志都存储在文件 $FWDIR/log/fw_fast_accel.log 中。有关此功能的更多信息，请参见 sk156672: 适用于 R80.20 及更高版本的 SecureXL 快速加速器 (fw fast_accel) 和 sk139772: 适用于非可扩展平台 R77.30/R80.10 的 SecureXL 快速加速器 (sim fastaccel)。

## SecureXL 速率限制与网络配额

该功能引入于 R76，并在 R77.10 中进一步增强，这是一个非常有用但被低估的功能，由运行在 SND/IRQ 核上的 SecureXL 的可疑活动监控 (SAM) 命令 fw sam_policy add quota 组成。它允许创建灵活、快速响应的 SAM 规则，以限制源（或目标）IP 地址、网络或地理国家/地区可消耗的新连接请求数、并发连接数、总数据包数和/或总有效载荷数据字节数。配额强制执行直接由 SecureXL 执行，对于限制大象流的带宽（甚至新连接）消耗非常有用。请注意，Check Point 不断增强此速率限制功能，因此请务必查看 sk112454: 如何为 DoS 缓解配置速率限制规则，以获取最新更新。

这里我们看到 fw sam_policy add quota 命令的用法：

```
[Expert@gw-34149f:0]# fw sam_policy add quota
add quota: bad number of arguments
NAME: fw sam add quota - add a rule with quota limits
USAGE:
fw sam_policy add ... quota [flush true]
[source-negated true] source SOURCE
[destination-negated true] destination DESTINATION
[service-negated true] service SERVICE
[LIMIT-NAME LIMIT-VALUE] [LIMIT-NAME LIMIT-VALUE] ...
[track TRACK]
OPTIONS:
flush: load quota rules
SOURCE: range, cidr, cc or asn,...
SERVICE: IPPROTO/[PORT-(PORT)]...
LIMIT-NAME: concurrent-conns, new-conn-rate, pkt-rate,
byte-rate, concurrent-conns-ratio, new-conn-rate-ratio,
pkt-rate-ratio, byte-rate-ratio
TRACK: source or service
```

图 12-166：fw sam_policy add quota 的速率限制选项

请注意，不仅可以为数据包和字节计数速率建立限制，以强制减慢大象流及其关联数据包的速度，从而为对延迟敏感的连接让路，还可以限制新连接速率。

![](img/5214c9d373b0b50ce0e82c177e1d30e2_435_0.png)

不要将 fw sam_policy add quota 命令与更早的 fw sam 命令和较新的 fw sam_policy add ip 命令混淆。虽然后两个命令当然可以用于阻止流量，但强制执行将在防火墙工作器实例的 F2F 路径中进行。这可行，但比使用 fw sam_policy add quota 命令效率低得多，该命令强制执行

