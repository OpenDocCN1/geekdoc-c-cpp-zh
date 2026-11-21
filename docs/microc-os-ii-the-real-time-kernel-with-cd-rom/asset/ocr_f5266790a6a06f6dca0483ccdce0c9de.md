# Listing 8.7 Obtaining the status of a mutex. (Continued)

```
#if OS_EVENT_TBL_SIZE > 4
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 5
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 6
    *pdest++           = *psrc++;
#endif

#if OS_EVENT_TBL_SIZE > 7
    *pdest             = *psrc;
#endif
    OS_EXIT_CRITICAL();
    return (OS_NO_ERR);
}
```

OSMutexQuery() recieves two arguments: pevent contains a pointer to the mutex, which OSMutexCreate() returns when the mutex is created, and pdata, which is a pointer to a data structure (OS_MUTEX_DATA, see uCOS_II.H) that holds information about the mutex. Your application thus needs to allocate a variable of type OS_MUTEX_DATA that is used to receive the information about the desired mutex. I decided to use a new data structure because the caller should only be concerned with mutex-specific data, as opposed to the more generic OS_EVENT data structure. OS_MUTEX_DATA contains the mutex PIP (.OSMutexPIP), the priority of the task owning the mutex (.OSMutexPrio), and the value of the mutex (.OSMutexValue), which is set to 1 when the mutex is available and 0 if it's not. Note that .OSMutexPrio contains 0xFF if no task owns the mutex. Finally, OS_MUTEX_DATA contains the list of tasks waiting on the mutex (.OSEventTbl[]) and .OSEventGrp).

+   L8.7(1) As with all mutex calls, OSMutexQuery() determines whether the call is made from an ISR.

+   L8.7(2)

+   L8.7(3) If the configuration constant OS_ARG_CHK_EN is set to 1, OSMutexQuery() checks that the handle pevent is not a NULL pointer and that OSMutexCreate() has created the ECB being pointed to.

+   L8.7(4) OSMutexQuery() then loads the OS_MUTEX_DATA structure with the appropriate fields. We extract the PIP from the upper 8 bits of the .OSEventCnt field of the mutex.

+   L8.7(5) Next, we obtain the mutex value from the lower 8 bits of the .OSEventCnt field of the mutex. If the mutex is available (i.e., lower 8 bits set to 0xFF), then the mutex value is assumed to be 1.