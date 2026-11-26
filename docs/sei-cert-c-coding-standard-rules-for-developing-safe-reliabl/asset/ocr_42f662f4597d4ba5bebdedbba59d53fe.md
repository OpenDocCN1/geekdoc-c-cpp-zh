```
if (data != NULL) {
/* Print data */
}

int function(void *dummy) {
if (add_data() != 0) {
return -1; /* Report error */
}
print_data();
return 0;
}

int main(void) {
thrd_t thread_id[MAX_THREADS];
/* Create the key before the threads */
/* thrd_success != tss_create(&key, NULL)) {
/* Handle error */
}

/* Create threads that would store specific storage */
for (size_t i = 0; i < MAX_THREADS; i++) {
if (thrd_success != thrd_create(&thread_id[i], function, NULL))
/* Handle error */
}
}

for (size_t i = 0; i < MAX_THREADS; i++) {
if (thrd_success != thrd_join(thread_id[i], NULL)) {
/* Handle error */
}
}

tss_delete(key);
return 0;
}
```

# 14.1.2 Compliant Solution

In this compliant solution, each thread explicitly frees the thread-specific storage returned by the tss_get() function before terminating:

```
#include <threads.h>
#include <stdio.h>

/* Global key to the thread-specific storage */
tss_t key;
```