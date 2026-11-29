# # Chapter 11 Time Management

µC/OS-III provides time-related services to the application programmer.

In Chapter 9, “Interrupt Management” on page 165, it was established that µC/OS-III generally requires (as do most kernels) that the user provide a periodic interrupt to keep track of time delays and timeouts. This periodic time source is called a clock tick and should occur between 10 and 1000 times per second, or Hertz (see OS_CFG_TICK_RATE_HZ in OS_CFG_APP.H). The actual frequency of the clock tick depends on the desired tick resolution of the application. However, the higher the frequency of the ticker, the higher the overhead.

µC/OS-III provides a number of services to manage time as summarized in Table 11-1, and the code is found in OS_TIME.C.

| Function Name | Operation |
| :--- | :--- |
| OSTimeDly() | Delay execution of a task for “n” ticks |
| OSTimeDlyHMSM() | Delay a task for a user specified time in HH:MM:SS.mmm |
| OSTimeDlyResume() | Resume a delayed task |
| OSTimeGet() | Obtain the current value of the tick counter |
| OSTimeSet() | Set the tick counter to a new value |
| OSTimeTick() | Signal the occurrence of a clock tick |

Table 11-1 Time Services API summary

The application programmer should refer to Appendix A, “µC/OS-III API Reference” on page 383 for a detailed description of these services.