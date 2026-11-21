# Example 1

This example shows that the argument that `Task1()` receives is not used, so the pointer `pdata` is set to `NULL`. Note that I assume the stack grows from high to low memory because I pass the address of the highest valid memory location of the stack `Task1Stk[]`. If the stack grows in the opposite direction for the processor you are using, pass `&Task1Stk[0]` as the task's top-of-stack.

Assigning `pdata` to itself is used to prevent compilers from issuing a warning about the fact that `pdata` is not being used. In other words, if I had not added this line, some compilers would have complained about 'WARNING - variable `pdata` not used.'

```
OS_STK  Task1Stk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II         */
    .
    OSTaskCreate(Task1,
                 (void *)0,
                 &Task1Stk[1023],
                 25);
    .
    OSStart();                   /* Start Multitasking          */
}

void Task1 (void *pdata)
{
    pdata = pdata;               /* Prevent compiler warning    */
    for (;;) {
        .                        /* Task code                   */
        .
    }
}
```

# Example 2

You can create a generic task that can be instantiated more than once. For example, a task that handles a serial port could be passed the address of a data structure that characterizes the specific port (i.e., port address and baud rate). Note that each task has its own stack space and its own (different) priority. In this example, I arbitrarily decided that COM1 is the most important port of the two.