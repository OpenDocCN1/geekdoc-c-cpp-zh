```
/* Handle error */
}
mtx_destroy(&mutex);
for (size_t i = 0; i < NTHREADS; ++i) {
    cnd_destroy(&cond[i]);
}
return 0;
}
```

# 14.9.4 Compliant Solution (Windows, Condition Variables)

This compliant solution uses a CONDITION_VARIABLE object, available on Microsoft Windows (Vista and later):

```
#include <Windows.h>
#include <stdio.h>

CRITICAL_SECTION lock;
CONDITION_VARIABLE cond;

DWORD WINAPI run_step(LPVOID t) {
    static size_t current_step = 0;
    size_t my_step = (size_t)t;

    EnterCriticalSection(&lock);
    printf("Thread %zu has the lock\n", my_step);

    while (current_step != my_step) {
        printf("Thread %zu is sleeping...\n", my_step);

        if (!SleepConditionVariableCS(&cond, &lock, INFINITE)) {
            /* Handle error */
        }
        printf("Thread %zu woke up\n", my_step);
    }

    /* Do processing ... */
    printf("Thread %zu is processing...\n", my_step);

    current_step++;

    LeaveCriticalSection(&lock);

    /* Signal ALL waiting tasks */
    WakeAllConditionVariable(&cond);
}
```