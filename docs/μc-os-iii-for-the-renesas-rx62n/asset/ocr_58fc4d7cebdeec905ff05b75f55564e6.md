L6-2(8) The execution time of the test is computed (in microseconds) so that it can be displayed by µC/Probe. AppTestSel corresponds to the value of the “dial” on the µC/Probe application data screen.

The code for AppTaskTx() is shown in Listing 6-3.

```
static void AppTaskTx (void *p_arg)
{
    OS_ERR      err;
    OS_MSG_SIZE msg_size;
    CPU_TS      ts;
    APP_TEST    *p_test;

    (void)p_arg;

    while (DEF_ON) {
        LED_Toggle(5);
        p_test = (APP_TEST *)OSTaskQPend((OS_TICK   )0,
                                         (OS_OPT   )OS_OPT_PEND_BLOCKING,
                                         (OS_MSG_SIZE *)&msg_size,
                                         (CPU_TS   *)&ts,
                                         (OS_ERR   *)&err);
        (*p_test->Tx)((CPU_INT08U)msg_size);
    }
}
```

Listing 6-3 AppTaskTx()

L6-3(1) AppTaskTx() waits for a message to be sent by AppTaskRx().

L6-3(2) Once the message is received, AppTaskTx() executes the function at the current entry in AppTestTbl[]. The “Tx” function expects the index into AppTS_Start[], AppTS_End[], and AppTS_Delta[], where the measurement results are saved.