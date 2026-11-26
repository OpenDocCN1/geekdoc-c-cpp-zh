```
/* Signal ALL waiting tasks */
if (thrd_success != cnd_broadcast(&cond)) {
    /* Handle error */
}
printf("Thread %zu is exiting...\n", my_step);
if (thrd_success != mtx_unlock(&mutex)) {
    /* Handle error */
}
return 0;
}
```

Awakening all threads solves and guarantees the liveness property because each thread will execute its condition predicate test, and exactly one will succeed and continue execution.

# 14.9.3 Compliant Solution (Using cond_signal() with a Unique Condition Variable per Thread)

Another compliant solution is to use a unique condition variable for each thread (all associated with the same mutex). In this case, cond_signal() wakes up only the thread that is waiting on it. This solution is more efficient than using cond_broadcast() because only the desired thread is awakened.

The condition predicate of the signaled thread must be true; otherwise, a deadlock will occur.

```
#include <stdio.h>
#include <threads.h>

enum { NTHREADS = 5 };

mtx_t mutex;
cnd_t cond[NTHREADS];

int run_step(void *t) {
    static size_t current_step = 0;
    size_t my_step = *(size_t *)t;

    if (thrd_success != mtx_lock(&mutex)) {
    /* Handle error */
    }

    printf("Thread %zu has the lock\n", my_step);

    while (current_step != my_step) {
    printf("Thread %zu is sleeping...\n", my_step);

    if (thrd_success != cnd_wait(&cond[my_step], &mutex)) {
    /* Handle error */
    }
```