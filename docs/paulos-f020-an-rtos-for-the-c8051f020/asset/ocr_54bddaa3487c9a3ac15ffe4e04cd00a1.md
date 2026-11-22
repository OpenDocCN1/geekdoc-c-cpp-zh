```
* Function type: Event-Waiting System call
*
* Description  : This system call causes a task to wait for a given event (interrupt).
*
*              It identifies
*              for which interrupt the task has to wait. Once identified - the task's
*              appropriate flag is set and the task is set in the waiting state by
*              causing a task swap - the task
*              would wait indefinitely for the interrupt as its timeout
*              variable would be set to 0
*              (NOT_TIMING) either during initialisation of the RTOS or
*              after expiry of its timeout
*              period due to other prior invocations of wait-inducing system calls.
*
* Arguments    : intnum     Represents the interrupt number associated with the given
*                          interrupt for
*                          which the calling task intends to wait
*
* Returns      : None
*
*********************************************************************************
*/
```

```
void OS_WAITI(uchar intnum)
{

    EA = 0;

    switch (intnum)
    {

#if (STAND_ALONE_ISR_00)
    case 0:
        task[Running].intnum = IE0_INT;   /* Task made to wait for
                                           external interrupt 0   */
        QShift();
        break;
#endif

#if ( (TICK_TIMER != 0) && ((STAND_ALONE_ISR_01) ) )
    case 1:                                /* Interrupt number 1 */
        task[Running].intnum = TF0_INT;   /* Task made to wait for
                                           timer 0 interrupt    */
        QShift();
        break;
#endif
```