

(注意命令第1行末尾的`\`是反斜杠，它允许我们将同一命令继续在新一行上)

这将显示所有携带意外VLAN标签（本不应首先到达）的帧，以及将其发送到防火墙的设备的源MAC地址。

如果怀疑存在情况#3，请运行以下命令，该命令将显示所有未标记的流量（本不应首先到达）：

```
tcpdump -c 100 -eni (iface) not vlan
```

再次强调，本节描述的情况实际上不应该对防火墙性能产生多大影响（除非此类流氓流量的数量极其过度），但为了完整性起见而包含在内，并进一步说明为什么在大多数真实环境中我们不一定期望RX-DRP始终为零。

## CoreXL 许可

如果您购买了带有X个核心的Check Point防火墙设备，它会自动附带一个允许您配置最多X个防火墙工作进程的许可证。您可以随意为防火墙工作进程实例和/或SND/IRQ核心分配这X个核心。如果您的防火墙是开放硬件（Dell服务器、HP服务器等），您应该购买与系统中物理核心数量匹配的Check Point核心许可证。

例如，如果您购买了带有8个物理核心的开放硬件防火墙系统，但只从Check Point购买了2核心许可证，则只有2个核心可用于分配给防火墙工作进程和SND/IRQ处理。默认情况下，将有2个SND/IRQ实例和2个防火墙工作进程实例在相同的2个物理核心上运行，这是仅有2个物理核心的系统上的默认配置。在这种情况下，核心0和1将承受100%的负载，而剩余的六个核心将相对空闲。不用说，由于CPU快速缓存抖动，这2个许可核心很容易被压垮，并严重影响防火墙的整体性能。我们如何查看防火墙许可了多少个核心？

运行命令 fw ctl get int fwlic_num_of_allowed_cores。

为完全许可的8核心系统提供了示例输出：

```
[Expert@fwr8010:0]# fw ctl get int fwlic_num_of_allowed_cores
fwlic_num_of_allowed_cores = 8
```

## 图6-69：检查CoreXL许可状态

您也可以运行 cplic print。对于开放防火墙硬件许可证，请在输出中查找“CPSG-C-XX-U”；XX表示您的防火墙许可的核心数量：

```
[Expert@firewall:0]# cplic print
Host Expiration Features
______ 2.251 16Apr2015 CPSG-C-3-U CPSB-FW CPSB-VPN
CPSB-IPSA CPSB-DLP CPSB-SSLVPN-U CPSB-IA CPSB-ADNC CPSBG-VSX-25S CPSB-SWB CPSB-IPS CPSB-AV CPSB-URLF CPSB-ASPM CPSB-APCL CPSB-ABOT-L CK-
```

## 图6-70：许可为8个核心的开放硬件防火墙示例

对于大多数Check Point设备，您将看到：CPAP-SGXXXX，其中XXXX表示型号编号，该型号具有已知的核心数量：

```
[Expert@firewall]# cplic print
Host Expiration Features
______ 48.10 never CPAP-SG460X CPSB-FW CPSB-M-C-2
CPSB-VPN CPSB-NPM CPSB-LOGS CPSB-IA CPSB-SSLVPN-5 CPSB-ADNC CPSB-ASPM CPSB-IPS-S1 CPSB-URLF CPSB-APCL-S1 CPSB-AV CK-
```

## 图6-71：许可为2个核心的Check Point 4600设备示例

在运行中的防火墙上，您可以执行 `grep -c ^processor /proc/cpuinfo` 命令以查看存在的总核心数。但是，如果您想购买新的Check Point防火墙设备呢？您如何了解它有多少个核心？Check Point不发布其设备的硬件规格，但知名Check Point专家Tobias Lachmann编制了一份所有Check Point防火墙设备型号的用户报告核心规格列表。虽然Tobias不再维护此列表，但Oliver Fink已通过以下网址接管了它：https://lwf.fink.sk/category/security。

## 试用许可“核心拥挤”

这个问题可以用一张命运多舛的截图非常简洁地总结：

```
[Expert@fw:0]# fw ctl affinity -l -r
CPU 0: fw3
CPU 1: eth0 eth1 fw_2
CPU 2: fw_1 fw_5
CPU 3: fw_0 fw_4
All: fw_0 fw_2 vpn_d cpsat_monitor fwn fgd50 mpdaemon rad ir
The current license permits the use of CPUs 0, 1, 2, 3 only.
```

图6-72：显示许可“核心拥挤”影响的示例

什么鬼？我们可以看到总共有4个处理核心，但却有六个防火墙工作进程散落各处。但是它是怎么变成这样的呢？利用我们之前介绍的命令进行进一步调查可以有所帮助：

```
[Expert@fw:0]# grep -c ^processor /proc/cpuinfo
```

```
[Expert@fw:0]# fw ctl get int fwlic_num_of_allowed_cores
fwlic_num_of_allowed_cores = 4
```

## 图6-73：诊断许可“核心拥挤”

哎呀。这种情况可能发生在开放硬件防火墙上，其物理核心数量多于永久许可的核心数量。首次配置此示例防火墙时，它使用的是内置的15天试用期许可证，该许可证允许CoreXL使用不限数量的核心。由于总共有8个核心，因此在试用许可证下最初设置了默认分配的2个SND/IRQ核心和6个防火墙工作进程实例。但是，一旦应用了仅4个核心的永久许可证并重新启动防火墙，仍然分配了2个SND/IRQ和6个防火墙工作进程实例，并且它们全部被“挤压”到了上述命令输出所示的4个允许核心上。SND/IRQ和防火墙工作进程功能互相抢占，在某些情况下，不同的防火墙工作进程还在为同一个核心而争夺！不用说，CPU快速缓存将被无情地抖动，防火墙的整体性能将极其糟糕。

如果使用开放硬件防火墙，可能可以通过BIOS更改呈现给Gaia硬件的每个CPU的核心数量。如果在服务器BIOS中可行，请配置每个CPU适当的核心数量，使底层硬件呈现的核心总数与许可的核心总数匹配。

要纠正上述示例中描述的特定情况：运行 cpconfig，分配3个防火墙工作进程实例，然后重新启动防火墙。但是，即使执行此步骤后，正如您所料，剩余的4个未许可核心将几乎不做任何工作，而4个许可核心被迫承担全部流量负载；核心许可限制由Check Point代码主动强制执行。除非应用了错误的许可证，否则这种情况绝不应该发生在Check Point防火墙设备上，因为设备捆绑的许可证始终允许与实际物理核心相同数量的核心。有关此主题的更多阅读，请参见：sk122757。CoreXL实例之间的错误FW实例分配。

## 动态分发器

动态分发器始终处于活动状态，在SND/IRQ核心上执行，并决定哪个防火墙工作进程实例应接收新连接。动态分发器在R80.10+防火墙上默认启用。使用命令 fw ctl multik dynamic_dispatching get_mode 检查动态分发器的状态，它应该处于启用状态，并且您几乎肯定希望它保持这样。

动态分发器不再仅使用源IP和目标IP地址的哈希来为新连接做出此决定（这是R77.30及更早版本的默认设置），而是不断测量所有防火墙工作进程实例的CPU负载，并将新连接分配给负载最轻的防火墙工作进程实例。请注意，动态分发器仅在防火墙工作进程实例之间平衡负载；此功能不在各种SND/IRQ核心之间平衡或分配负载。多队列使SND/IRQ核心之间的负载保持相对平衡。

动态分发器对SND/IRQ核心造成的性能开销非常小，因为SND/IRQ核心执行的负载测量和新连接动态分配比旧的哈希方法更复杂。动态分发器功能默认启用，始终处于活动状态，并试图在所有防火墙工作进程实例之间平衡负载，无论防火墙的总体利用率如何。有关动态分发器的最新信息，请参见：sk105261：R77.30 / R80.10及更高版本中的CoreXL动态分发器。

## 动态分发器限制

动态分发器在处理所谓的“大象流”（又称“重型”连接）方面能力有限，后者是指单个连接以高速发送大量数据。与任何单个连接（包括大象流）关联的所有数据包必须由同一个防火墙工作进程实例处理，以避免潜在的乱序数据包传输。第12章将探讨此情况及应对措施。

