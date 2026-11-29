# EXAMPLE

```
void TaskX (void *p_arg)
{
    (void)p_arg;

    while (DEF_ON) {
        ;
        OS??Post();       /* Posts with OS_OPT_POST_NO_SCHED option     */
        /* Check "err"                                 */
        OS??Post();
        /* Check "err"                                 */
        OS??Post();
        /* Check "err"                                 */
        ;
        OSSched();    /* Run the scheduler             */
        ;
    }
}
```