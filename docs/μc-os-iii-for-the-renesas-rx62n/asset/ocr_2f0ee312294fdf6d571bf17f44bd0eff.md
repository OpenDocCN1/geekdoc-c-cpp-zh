```
```c
void  App_OS_StatTaskHook (void)          /* OS_APP_HOOKS.C    */
{
    /* Your code goes here! */
}

void  App_OS_SetAllHooks (void)          /* OS_APP_HOOKS.C    */
{
    CPU_SR_ALLOC();

    CPU_CRITICAL_ENTER();
    :
    OS_AppStatTaskHookPtr = App_OS_StatTaskHook;
    :
    CPU_CRITICAL_EXIT();
}

void  OSStatTaskHook (void)                /* OS_CPU_C.C        */
{
#if OS_CFG_APP_HOOKS_EN > 0u
    if (OS_AppStatTaskHookPtr != (OS_APP_HOOK_VOID)0) {     /* Call application hook */
        (*OS_AppStatTaskHookPtr)();
    }
#endif
}
```
```