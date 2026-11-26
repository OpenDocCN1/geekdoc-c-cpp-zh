```
int function(void *dummy) {
    if (add_data() != 0) {
        return -1; /* Report error */
    }
    print_data();
    free(tss_get(key));
    return 0;
}

/* ... Other functions are unchanged */
```

# 14.1.3 Compliant Solution

This compliant solution invokes a destructor function registered during the call to `tss_create()` to automatically free any thread-specific storage:

```
#include <threads.h>
#include <stdio.h>

/* Global key to the thread-specific storage */
tss_t key;
enum { MAX_THREADS = 3 };

/* ... Other functions are unchanged */

void destructor(void *data) {
    free(data);
}

int main(void) {
    thrd_t thread_id[MAX_THREADS];

    /* Create the key before creating the threads */
    if (thrd_success != tss_create(&key, destructor)) {
        /* Handle error */
    }

    /* Create threads that would store specific storage */
    for (size_t i = 0; i < MAX_THREADS; i++) {
        if (thrd_success != thrd_create(&thread_id[i], function, NULL)) {
            /* Handle error */
        }
    }

    for (size_t i = 0; i < MAX_THREADS; i++) {
        if (thrd_success != thrd_join(thread_id[i], NULL)) {
            /* Handle error */
        }
    }
}
```