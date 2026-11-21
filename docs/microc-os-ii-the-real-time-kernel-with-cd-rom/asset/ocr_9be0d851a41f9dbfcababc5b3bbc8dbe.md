and OS_TASK_OPT_SAVE_FP). Each option consists of a bit. The option is selected when the bit is set (simply OR the above OS_TASK_OPT_??? constants).

# Listing 4.2 OSTaskCreateExt().

```
```c
INT8U  OSTaskCreateExt (void  (*task)(void *pd),
                         void  *pdata,
                         OS_STK *ptos,
                         INT8U  prio,
                         INT16U id,
                         OS_STK *pbos,
                         INT32U stk_size,
                         void  *pext,
                         INT16U opt)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_STK     *psp;
    INT8U      err;

#if OS_ARG_CHK_EN > 0
    if (prio > OS_LOWEST_PRIO) {                                 (1)
        return (OS_PRIO_INVALID);
    }
#endif
    OS_ENTER_CRITICAL();
    if (OSTCBPrioTbl[prio] == (OS_TCB *)0) {                     (2)
        OSTCBPrioTbl[prio] = (OS_TCB *)1;                        (3)
        OS_EXIT_CRITICAL();                                      (4)
    }
    if (((opt & OS_TASK_OPT_STK_CHK) != 0x0000) ||               (5)
        ((opt & OS_TASK_OPT_STK_CLR) != 0x0000)) {
    #if OS_STK_GROWTH == 1
        (void)memset(pbos, 0, stk_size * sizeof(OS_STK));
    #else
        (void)memset(ptos, 0, stk_size * sizeof(OS_STK));
    #endif
    }
}
```
```