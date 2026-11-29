```
#define NUM_THREADS 3
#define TCOUNT 10
#define COUNT_LIMIT 12
static int count;
K_MUTEX_DEFINE(count_mutex);
K_CONDVAR_DEFINE(count_threshold_cv);
#define STACK_SIZE (1024)
K_THREAD_STACK_ARRAY_DEFINE(tstacks, NUM_THREADS, STACK_SIZE);
static struct k_thread t[NUM_THREADS];
```

The threads are created and started in the function main() whose code is given in this code snippet:

```
void main(void) {
    long t1 = 1, t2 = 2, t3 = 3;
    int i;
    count = 0;
    k_thread_create(&t[0], tstacks[0], STACK_SIZE,
        watch_count,
        INT_TO_POINTER(t1), NULL, NULL, K_PRIO_PREEMPT(10),
        0, K_NO_WAIT);
    k_thread_create(&t[1], tstacks[1], STACK_SIZE, inc_count,
        INT_TO_POINTER(t2), NULL, NULL, K_PRIO_PREEMPT(10),
        0, K_NO_WAIT);
    k_thread_create(&t[2], tstacks[2], STACK_SIZE, inc_count,
        INT_TO_POINTER(t3), NULL, NULL, K_PRIO_PREEMPT(10),
        0, K_NO_WAIT);
    /* Wait for all threads to complete */
    for (i = 0; i < NUM_THREADS; i++) {
        k_thread_join(&t[i], K_FOREVER);
    }
}
```