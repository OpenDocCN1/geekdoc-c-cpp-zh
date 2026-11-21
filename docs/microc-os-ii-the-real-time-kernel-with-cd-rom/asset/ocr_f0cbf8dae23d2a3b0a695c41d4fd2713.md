# Example

```
OS_EVENT *DispSem;

void Task (void *pdata)
{
    INT8U err;

    pdata = pdata;
    while (1) {
        .
        .
        DispSem = OSSemDel(DispSem, OS_DEL_ALWAYS, &err);
        if (DispSem == (OS_EVENT *)0) {
        /* Semaphore has been deleted */
        }
        .
        .
    }
}
```