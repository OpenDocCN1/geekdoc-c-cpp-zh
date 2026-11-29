# 19-1 GENERAL STATISTICS – RUN-TIME

The following is a list of µC/OS-III variables that are not associated to any specific task:

# OSCfg_TickWheel[i].NbrEntries

The tick wheel contains up to OS_CFG_TICK_WHEEL_SIZE “spokes” (see OS_CFG_APP.H), and each spoke contains the .NbrEntries field, which holds the current number of entries in that spoke.

# OSCfg_TickWheel[i].NbrEntriesMax

The .NbrEntriesMax field holds the maximum (i.e., peak) number of entries in a spoke.

# OSCfg_TmrWheel[i].NbrEntries

The tick wheel contains up to OS_CFG_TMR_WHEEL_SIZE “spokes” (see OS_CFG_APP.H), and each spoke contains the .NbrEntries field, which holds the current number of entries in that spoke.

# OSCfg_TmrWheel[i].NbrEntriesMax

The .NbrEntriesMax field holds the maximum (i.e., peak) number of entries in a spoke.

# OSIdleTaskCtr

This variable contains a counter that is incremented every time the idle task infinite loop runs.

# OSIntNestingCtr

This variable contains the interrupt nesting level. 1 means servicing the first level of interrupt nesting, 2 means the interrupt was interrupted by another interrupt, etc.

# OSIntDisTimeMax

This variable contains the maximum interrupt disable time (in CPU_TS units).

# OSRunning

This variable indicates that multitasking has started.

# OSIntQNbrEntries

This variable indicates the current number of entries in the interrupt handler queue.