# EXAMPLE

```
void FirstAndOnlyTask (void *p_arg)
{
    :

    #if OS_CFG_TASK_STAT_EN > 0
        OSStatTaskCPUUsageInit();    /* Compute CPU capacity with no task running */
    #endif
    OSTaskCreate();
    OSTaskCreate();    /* Create the other tasks    */
    ;
    while (DEF_ON) {
        ;
    }
}
```