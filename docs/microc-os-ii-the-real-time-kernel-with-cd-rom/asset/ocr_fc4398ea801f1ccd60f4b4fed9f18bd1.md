```
OS_STK *Comm1Stk[1024];
COMM_DATA Comm1Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 1 */

OS_STK *Comm2Stk[1024];
COMM_DATA Comm2Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 2 */

void main (void)
{
    INT8U err;

    .

    OSInit();              /* Initialize µC/OS-II */

    .

    /* Create task to manage COM1 */
    OSTaskCreate(CommTask,
                 (void *)&Comm1Data,
                 &Comm1Stk[1023],
                 25);

    /* Create task to manage COM2 */
    OSTaskCreate(CommTask,
                 (void *)&Comm2Data,
                 &Comm2Stk[1023],
                 26);

    .

    OSStart();             /* Start Multitasking */
}

void CommTask (void *pdata) /* Generic communication task */
{
    for (;;) {
        .                  /* Task code */
        .
    }
}
```