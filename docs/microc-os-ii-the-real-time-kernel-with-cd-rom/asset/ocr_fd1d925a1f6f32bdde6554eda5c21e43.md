# Example

```
```c
void Task (void *pdata)
{
    INT16U time_us;
    .
    .
    .
    for (;;) {
    .
    .
    .
    PC_ElapsedStart();
    /* Code you want to measure the execution time */
    time_us = PC_ElapsedStop();
    .
    .
    .
    }
}
```
```