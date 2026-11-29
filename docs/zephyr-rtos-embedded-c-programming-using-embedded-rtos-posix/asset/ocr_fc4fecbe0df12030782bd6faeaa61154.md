```
while (count < COUNT_LIMIT) {
printf("%s: thread %ld Count= %d. Going into
wait...\n", __func__, my_id, count);
k_condvar_wait(&count_threshold_cv, &count_mutex,
K_FOREVER);
printf("%s: thread %ld Condition signal received.
Count= %d\n", __func__, my_id, count);
}
```

```
printf("%s: thread %ld Updating the value of
count...\n", __func__, my_id);
count += 125;
printf("%s: thread %ld count now = %d.\n", __func__,
my_id, count);
printf("%s: thread %ld Unlocking mutex.\n", __
func__, my_id);
k_mutex_unlock(&count_mutex);
}
```

The important thing to be aware of when reading this code is that a thread will block until another thread signals the condition being waited on. However, to make sense of the code, it is important to be aware of the fact that when the thread is blocked, the critical section mutex is released and then re-acquired just before the thread is woken up and the call returns.

Interestingly, the example uses a (global) array of thread structures to manage a collection of threads. The array is set up at the beginning of main.c along with macro invocations to create the required mutex and condition variable and to handle the allocation of stack memory.

```
#include <zephyr.h>
#include <arch/cpu.h>
#include <sys/arch_interface.h>
```