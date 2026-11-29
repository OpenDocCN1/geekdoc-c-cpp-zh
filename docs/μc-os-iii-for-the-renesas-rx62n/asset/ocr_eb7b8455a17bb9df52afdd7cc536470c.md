```
CPU_INT08U  Hours;
CPU_INT08U  Minutes;
CPU_INT08U  Seconds;

void  TimeOfDay (void  *p_arg)
{
    OS_ERR  err;

    (void)p_arg;

    while (DEF_ON) {
        OSTimeDlyHMSM(0,
                      1,
                      0,
                      0,
                      OS_OPT_TIME_HMSM_STRICT,
                     &err);
        /* Examine "err" to make sure the call was successful */
        Seconds++;
        if (Seconds > 59) {
            Seconds = 0;
            Minutes++;
            if (Minutes > 59) {
                Minutes = 0;
                Hours++;
                if (Hours > 23) {
                    Hours = 0;
                }
            }
        }
    }
}
```

# Listing 13-1 Faulty Time-Of-Day clock task

The most common methods of obtaining exclusive access to shared resources and to create critical sections are:

+   - disabling interrupts
+   - disabling the scheduler
+   - using semaphores
+   - using mutual exclusion semaphores (a.k.a. a mutex)