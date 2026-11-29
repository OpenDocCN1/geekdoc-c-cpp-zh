F5-9(3) Each entry in the table contains three fields: .NbrEntriesMax, .NbrEntries and .FirstPtr.

.NbrEntries indicates the number of tasks linked to this table entry.

.NbrEntriesMax keeps track of the highest number of entries in the table. This value is reset when the application code calls OSSstatReset().

.FirstPtr contains a pointer to a doubly linked list of tasks (through the tasks OS_TCB) belonging to the list, at that table position.

The counter is incremented by OS_TickTask() each time the task is signaled by the tick ISR.

Tasks are automatically inserted in the tick list when the application programmer calls a OSTimeDly???() function, or when an OS???Pend() call is made with a non-zero timeout value.

# Example 5-1

Using an example to illustrate the process of inserting a task in the tick list, let’s assume that the tick list is completely empty, OS_CFG_TICK_WHEEL_SIZE is configured to 12, and the current value of OSTickCtr is 10 as shown in Figure 5-10. A task is placed in the tick list when OSTimeDly() is called and assume OSTimeDly() is called as follows:

```
:
OSTimeDly(1, OS_OPT_TIME_DLY, &err);
:
```

Referring to the µC/OS-III reference manual in Appendix A, notice that this action indicates to µC/OS-III to delay the current task for 1 tick. Since OSTickCtr has a value of 10, the task will be put to sleep until OSTickCtr reaches 11 or at the very next clock tick interrupt.

Tasks are inserted in the OSCfg_TickWheel[] table using the following equation:

MatchValue                   = OSTickCtr + dly
Index into OSCfg_TickWheel[] = MatchValue % OS_CFG_TICK_WHEEL_SIZE

Where “dly” is the value passed in the first argument of OSTimeDly() (or, 1 in this example.

We therefore obtain the following: