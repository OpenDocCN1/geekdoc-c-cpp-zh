```
void OS_WAITP(void)
{

    EA = 0;

    if (((task[Running].flags & SIGV_Flag)==SIGV_Flag) /* If the periodic */
    {
        task[Running].flags &= ~SIGV_Flag;    /* interval time has elapsed, the  */
        EA = 1;                               /* task continues to   */
    }                                         /* execute.            */

    else
    {
        /* Else the task   */
        task[Running].flags |= SIGV_Flag;     /* enters the waiting  */
        QShift();                             /* state.              */
    }
}
/*******************************************************************/
*/
```