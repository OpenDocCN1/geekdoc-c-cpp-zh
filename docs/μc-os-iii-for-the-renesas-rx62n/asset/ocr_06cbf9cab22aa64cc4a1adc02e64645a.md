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
```