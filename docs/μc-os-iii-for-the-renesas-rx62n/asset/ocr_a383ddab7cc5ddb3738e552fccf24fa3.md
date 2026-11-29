# EXAMPLE

```
void main (void)
{
    OS_ERR err;

    ;
    OSInit(&err);    /* Initialize uC/OS-III */
    ;
    ;
    OSSchedRoundRobinCfg(DEF_ENABLED,
                         10,
                         &err);

    /* Check "err" */
    ;
    ;
    OSStart(&err);    /* Start Multitasking */
}
```