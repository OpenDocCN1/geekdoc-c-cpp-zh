

LED_Off(0u);                                       (13)

while (DEF_ON) {                                   (14)
    for (i = 7u; i <= 12u; i++) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }

    for (i = 11u; i >= 7u; i--) {
        LED_On(i);
        OSTimeDlyHMSM(0u, 0u, 0u, 100u,
                     OS_OPT_TIME_HMSM_STRICT,
                     &err);
        LED_Off(i);
    }
}

### 清单 8-1 AppTaskStart()

- 18-1(1) AppTaskStart() 首先调用 BSP_Init()（参见 BSP-C）来初始化 YRDKRX62N 上使用的外设。BSP 代表“板级支持包”，它是一组用于与常见外设（如 LED、ADC、DAC、UART 等）接口的函数。换句话说，BSP 函数使使用这些外设变得容易。

BSP_Init() 随后调用 LED_Init()，该函数初始化驱动评估板上 LED 的 I/O 端口。一旦 I/O 初始化完成，LED_Init() 就会关闭所有 LED。

- 18-1(2) 调用 CPU_Init() 来初始化 µC/CPU 模块提供的 CPU 服务。

- 18-1(3) 调用位于 BSP_TICK_C.c 中的 OS_CPU_TickInit() 来设置 µC/OS-III 时钟中断。时钟中断使用 CMT0。

- 18-1(4) 调用 OSStatTaskCPUUsageInit() 来确定 CPU 的“容量”。µC/OS-III 仅运行其内部任务 1/10 秒，并确定空闲任务循环的最大时间。循环次数被计数并存储在变量 OSStatTaskCtr 中。此值在 OSStatTaskCPUUsageInit() 返回前保存在 OSStatTaskCtrMax 中。OSStatTaskCtrMax 用于在添加其他任务时确定 CPU 使用率。具体来说，当向应用程序添加任务时，由于其他任务消耗 CPU 周期，空闲任务递增 OSStatTaskCtr（每 1/10 秒重置一次）的次数会减少。CPU 使用率由以下公式确定：

OSStatTaskCPUUsage(%) = (100 - (100 x OSStatTaskCtr / OSStatTaskCtrMax))

OSStatTaskCPUUsage 的值可以通过 µC/Probe 在运行时使用圆形仪表或其他显示对象进行显示。

- 18-1(5) 初始化 µC/LIB 内存管理服务。TCP/IP 协议栈使用此功能。

- 18-1(6) 调用 AppProbe_Init()（参见 APP_PROBE.C）来初始化 µC/Probe，以便通过 RS-232C 或 TCP/IP 使用。此外，µC/Probe 可以通过 J-Link 接口与 RX 配合使用。J-Link 接口可以同时由 µC/Probe 和 HEW 调试器使用。换句话说，µC/Probe 可以通过 RS-232C、TCP/IP 或 J-Link 的调试端口与 YRDKRX62N 进行接口通信。使用 J-Link 端口的好处是，与 RS-232C 或 TCP/IP 不同，不需要 µC/Probe 目标驻留软件。

- 18-1(7) 在 TCP/IP 初始化之前，打开 LED #14、#5、#8 和 #11；

- 18-1(8) 通过调用 BSP_GraphicLCD_Init()（参见 BSP_GLCD.C）初始化 OKAYA 96x64 图形 LCD。

- 18-1(9) 图形显示屏以粗体显示单词“Micrium”，随后在接下来的两行显示“µC/OS-III”和“µC/TCP-IP”，如下所示。

```
" Micrium "
"µC/OS-III"
"µC/TCP-IP"
```

- 18-1(10) 调用 AppTCPIP_Init() 来初始化此应用程序所需的所有必要 TCP/IP 协议栈服务。具体来说，µC/TCP-IP 协议栈与 µC/DHCPc 结合使用，以便通过此接口使用 µC/Probe。有关 TCP/IP 协议栈服务的更多详细信息将在后续章节中描述。

- 18-1(11) AppHTTPS_Init() 初始化 HTTP 服务器。有关 AppHTTPS_Init() 的描述，请参见清单 8-4。

- 18-1(12) 调用 CPU_IntDisMeasMaxCurReset() 来重置 µC/CPU 模块的中断禁用时间测量功能。这样做是为了在测量最大中断禁用时间时不考虑初始化代码。

- 18-1(13) 关闭所有 LED；

- 18-1(14) 此任务按顺序打开和关闭 LED #7 到 #12，然后反转序列。

AppTaskStart() 调用 AppTCPIP_Init() 来初始化并启动 TCP/IP 协议栈。此函数在清单 8-2 中显示。

```
static void AppTCPIP_Init (NET_ERR *perr)
{
    NET_IF_NBR   if_nbr;
    CPU_BOOLEAN  link_state;

*perr = NET_INIT;                           (1)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>        (2)
    return;
}

if_nbr = NetIF_Add((void   *)&NetIF_API_Ether,   (3)
                   (void   *)&NetIF_API_Controller, (4)
                   (void   *)&NetIF_BSP_Controller, (5)
                   (void   *)&NetIF_Dev_CFG_Controller, (6)
                   (void   *)&NetIF_API_Controller, (7)
                   (void   *)&NetIF_Phy_CFG_Controller, (8)
                   (NET_ERR *)perr);                           (9)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>
    return;
}
}
#if (APP_CFG_DHCPc_MODULE_EN == 0u)
    AppTCPIP_CfgStaticAddr(&if_nbr, &err);
    if (*perr != NET_IF_ERR_NONE) {
        <display error on graphical LCD>
        return;
    }
#endif

NetIF_Start(if_nbr, &err);
if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>
    return;
}

link_state = NetIF_LinkStateGet(if_nbr,
                                &err);
if (link_state == NET_IF_LINK_DOWN) {
    <retry for 30 seconds>
}

#if (APP_CFG_DHCPc_MODULE_EN == 0u)
    <display IP address on graphical LCD>
#else
    AppDHCPc_Init(&dhcp_err);
    if (dhcp_err != DHCPc_ERR_NONE) {
        *perr = NET_IF_ERR_INIT_INCOMPLETE;
        <display error on graphical LCD>
        return;
    }
#endif
```

### 清单 8-2 AppTCPIP_Init()

- 18-2(1) Net_Init() 是网络协议栈初始化函数。

- 18-2(2) 如果初始化过程失败，将在图形 LCD 上显示错误。

- 18-2(3) NetIF_Add() 是一个网络接口函数，负责初始化网络设备驱动程序。第一个参数是以太网 API 函数的地址。if_nbr 是此函数返回的接口索引号。第一个接口是索引号 1。如果配置了回环接口，则其接口索引号为 0。如果在 TCP/IP 协议栈配置中禁用了回环接口，则接口索引号 0 变为保留，且不分配给任何添加的接口。

- 18-2(4) 第二个参数是设备 API 函数的地址。

- 18-2(5) 第三个参数是设备 BSP 数据结构的地址。

- 18-2(6) 第三个参数是设备配置数据结构的地址。

- 18-2(7) 第四个参数是 PHY API 函数的地址。如果不存在 PHY，则传递 NULL 地址。

- 18-2(8) 第五个参数是 PHY 配置数据结构的地址。如果不存在 PHY，则传递 NULL 地址。

- 18-2(9) 错误代码用于验证函数执行的结果。

- 18-2(10) 如果在应用程序中未启用 µC/DHCPc 模块，则通过调用 AppTCPIP_CfgStaticAddr() 配置静态 IP 地址。此函数在清单 8-3 中显示。

- 18-2(11) NetIF_Start() 使网络接口准备好接收和传输数据。

- 18-2(12) 检查接口链路状态，以确保在继续之前接口处于活动状态。这是通过 NetIF_LinkStateGet() API 调用完成的。如果检测到链路状态为下，则等待链路变为活动状态 30 秒。

- 18-2(13) 如果在应用程序中未启用 µC/DHCPc 模块，则在图形 LCD 上显示配置的静态 IP 地址。

- 18-2(14) 如果在应用程序中启用了 µC/DHCPc 模块，则 AppDHCPc_Init() 对其进行初始化。

```
static void AppTCPIP_CfgStaticAddr( NET_IP_NBR   if_nbr,
                                    NET_ERR      *perr)
{
    NET_IP_ADDR  ip;
    NET_IP_ADDR  mask;
    NET_IP_ADDR  gateway;
    CPU_BOOLEAN  cfg_success;

    ip       = NetASCII_Str_to_IP((CPU_CHAR *)"10.10.1.65",
                                   perr);               /* (1) */
    mask     = NetASCII_Str_to_IP((CPU_CHAR *)"255.255.255.0",
                                   perr);               /* (2) */
    gateway  = NetASCII_Str_to_IP((CPU_CHAR *)"10.10.1.1",
                                   perr);               /* (3) */

    cfg_success = NetIP_CfgStaticAddr(if_nbr,
                                      ip,
                                      mask,
                                      gateway,
                                      perr);

    (void)&cfg_success;
}
```

### 清单 8-3 AppTCPIP_CfgStaticAddr()

- 18-3(1) 定义网络接口使用的 IP 地址。NetASCII_Str_to_IP() 将人类可读的地址转换为协议栈所需的格式。在此示例中，使用 10.10.1.0 网络中的 10.10.1.65 地址，子网掩码为 255.255.255.0。要在不同网络上运行代码，必须自定义此地址、子网掩码和默认网关 IP 地址。

- 18-3(2) 这定义了网络接口使用的子网掩码。

- 18-3(3) 这定义了网络接口使用的默认网关地址。

- 18-3(4) NetIP_CfgStaticAddr() 配置接口所需的网络参数（IP 地址、子网掩码和默认网关 IP 地址）。每个接口可以配置多个网络参数集；换句话说，一个接口可以有多个 IP 地址。可以重复 (1) 到 (4) 的行。

