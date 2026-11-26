
## MITRE CWE

- CWE-252, Unchecked Return Value
- CWE-253, Incorrect Check of Function Return Value
- CWE-390, Detection of Error Condition without Action
- CWE-391, Unchecked Error Condition
- CWE-476, NULL Pointer Dereference

## 13.3.15 Bibliography

| | |
|---|---|
| [DHS 2006] | Handle All Errors Safely |
| [Henricson 1997] | Recommendation 12.1, "Check for All Errors Reported from Functions" |
| [ISO/IEC 9899:2011] | Subclause 7.21.7.10, "The ungetc Function" |
| [VU#159523] | |

## 14 Concurrency (CON)

### 14.1 CON30-C. Clean up thread-specific storage

The `tss_create()` function creates a thread-specific storage pointer identified by a key. Threads can allocate thread-specific storage and associate the storage with a key that uniquely identifies the storage by calling the `tss_set()` function. If not properly freed, this memory may be leaked. Ensure that thread-specific storage is freed.

#### 14.1.1 Noncompliant Code Example

In this noncompliant code example, each thread dynamically allocates storage in the `get_data()` function, which is then associated with the global key by the call to `tss_set()` in the `add_data()` function. This memory is subsequently leaked when the threads terminate.

```
#include <threads.h>
#include <stdint.h>

/* Global key to the thread-specific storage */
tss_t key;
enum { MAX_THREADS = 3 };

int *get_data(void) {
  int *arr = (int *)malloc(2 * sizeof(int));
  if (arr == NULL) {
    return arr; /* Report error */
  }
  arr[0] = 10;
  arr[1] = 42;
  return arr;
}

int add_data(void) {
  int *data = get_data();
  if (data == NULL) {
    return -1; /* Report error */
  }

  if (thrd_success != tss_set(key, (void *)data)) {
    /* Handle error */
  }
  return 0;
}

void print_data(void) {
  /* Get this thread's global data from key */
  int *data = tss_get(key);
  if (data != NULL) {
  /* Print data */
  }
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

#### 14.1.2 Compliant Solution

In this compliant solution, each thread explicitly frees the thread-specific storage returned by the tss_get() function before terminating:

```
#include <threads.h>
#include <stdio.h>

/* Global key to the thread-specific storage */
tss_t key;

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

#### 14.1.3 Compliant Solution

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

    tss_delete(key);
    return 0;
}
```

#### 14.1.4 Risk Assessment

Failing to free thread-specific objects results in memory leaks and could result in a denial-of-service attack.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| CON30-C | Medium | Unlikely | Medium | P4 | L3 |

### 14.2 CON31-C. Do not destroy a mutex while it is locked

Mutexes are used to protect shared data structures being concurrently accessed. If a mutex is destroyed while a thread is blocked waiting for that mutex, critical sections and shared data are no longer protected.

The C Standard, 7.26.4.1, paragraph 2 [ISO/IEC 9899:2011], states

> The mtx_destroy function releases any resources used by the mutex pointed to by mtx. No threads can be blocked waiting for the mutex pointed to by mtx.

This statement implies that destroying a mutex while a thread is waiting on it is undefined behavior.

#### 14.2.1 Noncompliant Code Example

This noncompliant code example creates several threads that each invoke the do_work() function, passing a unique number as an ID. The do_work() function initializes the lock mutex if the argument is 0 and destroys the mutex if the argument is max_threads - 1. In all other cases, the do_work() function provides normal processing. Each thread, except the final cleanup thread, increments the atomic completed variable when it is finished.

Unfortunately, this code contains several race conditions, allowing the mutex to be destroyed before it is unlocked. Additionally, there is no guarantee that lock will be initialized before it is passed to mtx_lock(). Each of these behaviors is undefined.

```
#include <stdatomic.h>
#include <stddef.h>
#include <threads.h>

mtx_t lock;
/* Atomic so multiple threads can modify safely */
atomic_int completed = ATOMIC_VAR_INIT(0);
enum { max_threads = 5 };

int do_work(void *arg) {
  int *i = (int *)arg;
  if (*i == 0) { /* Creation thread */
    if (thrd_success != mtx_init(&lock, mtx_plain)) {
      /* Handle error */
    }
    atomic_store(&completed, 1);
  } else if (*i < max_threads - 1) { /* Worker thread */
    if (thrd_success != mtx_lock(&lock)) {
      /* Handle error */
    }
    /* Access data protected by the lock */
    atomic_fetch_add(&completed, 1);
    if (thrd_success != mtx_unlock(&lock)) {
    /* Handle error */
    }
  } else { /* Destruction thread */
  mtx_destroy(&lock);
  }
  return 0;
}

int main(void) {
thrd_t threads[max_threads];

for (size_t i = 0; i < max_threads; i++) {
if (thrd_success != thrd_create(&threads[i], do_work, &i)) {
/* Handle error */
}
}

for (size_t i = 0; i < max_threads; i++) {
if (thrd_success != thrd_join(threads[i], 0)) {
/* Handle error */
}
}

return 0;
}
```

#### 14.2.2 Compliant Solution

This compliant solution eliminates the race conditions by initializing the mutex in main() before creating the threads and by destroying the mutex in main() after joining the threads:

```
#include <stdatomic.h>
#include <stddef.h>
#include <threads.h>

mtx_t lock;
/* Atomic so multiple threads can increment safely */
atomic_int completed = ATOMIC_VAR_INIT(0);
enum { max_threads = 5 };

int do_work(void *dummy) {
if (thrd_success != mtx_lock(&lock)) {
/* Handle error */
}

/* Access data protected by the lock */
atomic_fetch_add(&completed, 1);
if (thrd_success != mtx_unlock(&lock)) {
/* Handle error */
}
return 0;
}

int main(void) {
thrd_t threads[max_threads];

if (thrd_success != mtx_init(&lock, mtx_plain)) {
/* Handle error */
}

for (size_t i = 0; i < max_threads; i++) {
	if (thrd_success != thrd_create(&threads[i], do_work, NULL)) {
		/* Handle error */
	}
}

for (size_t i = 0; i < max_threads; i++) {
	if (thrd_success != thrd_join(threads[i], 0)) {
		/* Handle error */
	}
}

mtx_destroy(&lock);
return 0;
}
```

#### 14.2.3 Risk Assessment

Destroying a mutex while it is locked may result in invalid control flow and data corruption.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| CON31-C | Medium | Probable | High | P4 | L3 |

#### 14.2.4 Related Guidelines

| | |
|---|---|
| MITRE CWE | CWE-667, Improper Locking |

#### 14.2.5 Bibliography

| | |
|---|---|
| [ISO/IEC 9899:2011] | 7.26.4.1, "The mtx_destroy Function" |
