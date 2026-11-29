µC/OS-III may need to place literally hundreds of tasks (if an application has that many tasks) in the tick list. The tick list is implemented in such a way that it does not take much CPU time to determine if time has expired for those tasks placed in the tick list and, possibly makes those tasks ready to run. The tick list is implemented as shown in Figure 5-9.

![](bbox=[0.15, 0.26, 0.8, 0.56])

Figure 5-9 Empty Tick List

F5-9(1) The tick list consists of a table (OSCfg_TickWheel[] ) and a counter (OSTickCtr).

F5-9(2) The table contains up to OS_CFG_TICK_WHEEL_SIZE entries, which is a compile time configuration value (see OS_CFG_APP.H). The number of entries depends on the amount of memory (RAM) available to the processor and the maximum number of tasks in the application. A good starting point for OS_CFG_TICK_WHEEL_SIZE may be: #Tasks / 4. It is recommended not to make OS_CFG_TICK_WHEEL_SIZE an even multiple of the tick rate. If the tick rate is 1000 Hz and one has 50 tasks in the application, avoid setting OS_CFG_TICK_WHEEL_SIZE to 10 or 20 (use 11 or 23 instead). Actually, prime numbers are good choices. Although it is not really possible to plan at compile time what will happen at run time, ideally, the number of tasks waiting in each entry of the table will be distributed uniformly.