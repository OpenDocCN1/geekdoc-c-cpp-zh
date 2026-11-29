
Listing 4-2 shows the code for AppTaskStart() which is the first task that µC/OS-III starts, once main() calls OSStart().

```
static void AppTaskStart (void *p_arg)
{
    OS_ERR  err;

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    NET_ERR  net_err;
#endif

    (void)&p_arg;

    BSP_Init();                                                (1)
    CPU_Init();                                                (2)
    OS_CPU_TickInit();                                         (3)

#if (OS_CFG_STAT_TASK_EN > 0)
    OSStatTaskCPUUsageInit(&err);                              (4)
#endif

    Mem_Init();                                                (5)

#if (APP_CFG_PROBE_COM_MODULE_EN > 0)
    AppProbeInit(&err);                                        (6)
#endif

    OSTaskCreate((OS_TCB     *)&AppBlinkyTaskTCB,              (7)
                 (CPU_CHAR   *)"Blinky Task",
                 (OS_TASK_PTR )AppBlinkyTask,
                 (void       *)0,
                 (OS_PRIO     )BLINKY_TASK_PRIO,
                 (CPU_STK     *)&AppBlinkyTaskStk[0],
                 (CPU_STK_SIZE)BLINKY_TASK_STK_SIZE / 10u,
                 (CPU_STK_SIZE)BLINKY_TASK_STK_SIZE,
                 (OS_MSG_QTY  )0u,
                 (OS_TICK     )0u,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR),
                 (OS_ERR     *)&err);

    BSP_GraphLCD_Init();                                       (8)
    AppGraphLCD_Demo();                                        (9)

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    AppTCPIP_Init(&net_err);                                   (10)
#endif
}
#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_IntDisMeasMaxCurReset();
#endif

AppTCBpCfg = DEF_TRUE;

OSTaskDel((AppTaskStartTCB,
           &err));

while (DEF_ON) {
    ;
}
}
```

Listing 4-2 AppTaskStart()

- **L4-2(1)** AppTaskStart() starts by calling BSP_Init() ( see BSP.C ) to initialize peripherals used on the YRDKRX62N. BSP stands for Board Support Package, and it is a collection of functions that are provided to interface to common peripherals such as LEDs, ADCs, DACs, UARTs and more. In other words, BSP functions make it easy to use these peripherals.

- **L4-2(2)** CPU_Init() is called to initialize the CPU services provided by the µC/CPU module.

- **L4-2(3)** OS_CPU_TickInit() which is found in BSP_TICK_C.C is called to setup the µC/OS-III tick interrupt. The tick interrupt uses CMT0.

- **L4-2(4)** OSStatTaskCPUUsageInit() is called to determine the “capacity” of the CPU. µC/OS-III runs “only” its internal tasks for 1/10 of a second and determines the maximum amount of time the idle task loops. The number of loops is counted and placed in the variable OSStatTaskCtr. This value is saved in OSStatTaskCtrMax just before OSStatTaskCPUUsageInit() returns. OSStatTaskCtrMax is used to determine the CPU usage when other tasks are added. Specifically, as tasks are added to the application, OSStatTaskCtr (which is reset every 1/10 of a second) is incremented less by the idle task because other tasks consume CPU cycles. CPU usage is determined by the following equation:

```
OSStatTaskCPUUsage_{(k)} = (100 - \frac{100 \times OSStatTaskCtr}{OSStatTaskCtrMax})
```

The value of OSStatTaskCPUUsage can be displayed at run-time by µC/Probe by using a circular gauge or other display object.

- **L4-2(5)** The µC/LIB memory management services are initialized. This functionality is used by the TCP/IP stack.

- **L4-2(6)** AppProbe_Init() (see APP_PROBE.C) is called to initialize µC/Probe to be used either via RS-232C or TCP/IP. In addition, µC/Probe can be used with the RX through the J-Link interface. The J-Link interface can be used simultaneously by µC/Probe and the HEW debugger. In other words, µC/Probe can interface with the YRDKRX62N with either RS-232C, TCP/IP or the debug port through the J-Link. The benefit of using the J-Link port is that, unlike RS-232C or TCP/IP, the µC/Probe target resident software is not required.

- **L4-2(7)** The 'blinky' task (AppBlinkyTask()) is created.

- **L4-2(8)** The OKAYA 96x64 graphics LCD is initialized by calling BSP_GraphLCD_Init() (see BSP_GLCD.C).

- **L4-2(9)** The graphics display shows the word "Micrium" in bold followed by "uC/OS-III" and "uC/TCP-IP" on the next two lines as shown below.

```
" Micrium "
"uC/OS-III"
"uC/TCP-IP"
```

- **L4-2(10)** AppTCPIP_Init() is called to initialize all the necessary TCP/IP stack services needed by this application. Specifically, the µC/TCP-IP stack is used in conjunction with µC/DHCPc in order to use µC/Probe through this interface. More details on TCP/IP stack services are described in the subsequent chapters.

- **L4-2(11)** CPU_IntDisMeasMaxCurReset() is called to reset the interrupt disable time measurement feature of the µC/CPU module. This is done to not consider initialization code in the measurement of maximum interrupt disable time.

- **L4-2(12)** The start task then gets deleted as it is no longer needed.

- **L4-2(13)** The while loop is actually not necessary because OSTaskDel() should not return.

## 4-5 SUMMARY

The Renesas HEW is a powerful tool that allows developers to edit, compile, assemble, link and debug embedded applications.

µC/Probe is a powerful tool that allows target variables to be displayed and changed at run-time. The Trial version is limited to displaying and/or changing up to eight application variables at a time. However, because µC/OS-III kernel awareness is built-into µC/Probe, there is no limitation on the display of the important run-time information about µC/OS-III (task status, semaphores, queues, etc.).

The display screens in µC/Probe only show µC/OS-III variables. However, µC/Probe allows any variable in the target to be monitored, as long as the variable is declared global or static. In fact, it is fairly easy to add the application task to the task list.

Variables are updated on the µC/Probe data screen as quickly as the interface permits it. µC/Probe is demonstrated using a TCP/IP connection over an Ethernet port. µC/Probe can also interface through the serial port (RS-232C), and the J-Link Debugger. With RS-232C and TCP/IP, target resident code is required to allow the communication with µC/Probe. For this reason, µC/Probe would only be able to update the workspace when the target is running. When µC/Probe is communicating through the J-Link debug interface, target resident code is not required.

## PCB Tilt Direction using an Accelerometer

This example builds on the first example and demonstrates the following:

- Use of an accelerometer to determine the tilt of the evaluation board
- Use of a mutex in the I²C driver to provide exclusive access to this resource
- Use of the µC/OS-III delay function

In this demo, channel 0 of the RX62N's RIIC (Renesas I²C Bus Interface) is used to communicate with an Analog Devices ADXL345 accelerometer. The accelerometer measures the acceleration of gravity for three axes, two of which are used to determine the inclination of the board. The direction of inclination is displayed by illuminating one of the 12 LEDs laid out in a circular pattern. By careful rolling of the board, it is possible to "roll" the illuminated LED round the circle. All the LEDs turn back on if the board is put back on a flat surface (or the original angled surface).

Start HEW and open the following workspace:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNUx\GNURX.hws
```

Right-click on the “uC/OS-III-Ex2” tab on the top-left of the HEW workspace as shown on Figure 5-1 and select “Set as Current Project”. A message box asks to save the modifications in the session settings. Click “No” to dismiss the message box. HEW tries to connect to the YRDKRX62N on-board J-Link, as described on Chapter 4, “Connecting to the Target” on page 717. After connecting to the target, press the “F7” key to ensure the project is built. Click “Yes” to confirm the download of the module, after the project is built. If a dialog box requests files to be located, click “Cancel” to dismiss it.
