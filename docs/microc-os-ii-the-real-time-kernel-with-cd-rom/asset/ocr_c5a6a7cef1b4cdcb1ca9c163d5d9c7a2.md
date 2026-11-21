# Figure 3.9 Statistic task initialization.

![](bbox=[0.08, 0.13, 0.9, 0.46])

F3.9(1) The first function that you must call in μC/OS-II is OSInit(), which initializes μC/OS-II.

F3.9(2) Next, you need to install the interrupt vector that performs context switches. Note that on some processors (specifically the Motorola 68HC11), you do not need to install a vector because the vector is already resident in ROM.

F3.9(3) You must create TaskStart() by calling either OSTaskCreate() or OSTaskCreateExt().

F3.9(4) After you are ready to multitask, call OSStart(), which schedules TaskStart() for execution because it has the highest priority.

F3.9(5) TaskStart() is responsible for initializing and starting the ticker. You want to initialize the ticker in the first task to execute because you don't want to receive a tick interrupt until you are actually multitasking.

F3.9(6) Next, TaskStart() calls OSStatInit(). OSStatInit() determines how high the idle counter (OSIdleCtr) can count if no other task in the application is executing. A Pentium II running at 333MHz increments this counter to a value of about 15,000,000. OSIdleCtr is still far from wrapping around the 4,294,967,296 limit of a 32-bit value. At the rate processor speeds are getting, it will not be too long before OSIdleCtr overflows. If overflow becomes a problem, you can always introduce some software delays in OSTaskIdleHook(). Because OS_TaskIdle() really doesn't execute any useful code, it's OK to throw away CPU cycles.

F3.9(7) OSStatInit() starts off by calling OSTimeDly(), which puts TaskStart() to sleep for two ticks. This action is done to synchronize OSStatInit() with the ticker. μC/OS-II then picks the next highest priority task that is ready to run, which happens to be OS_TaskStat().

F3.9(8) The code for OS_TaskStat() is discussed later, but as a preview, the very first thing OS_TaskStat() does is check to see if the flag OSStatRdy is set to FALSE and then delays for two seconds if it is.