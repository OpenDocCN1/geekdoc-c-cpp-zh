

## MITRE CWE

- CWE-252, 未检查的返回值
- CWE-253, 函数返回值检查不正确
- CWE-390, 检测到错误条件但未采取行动
- CWE-391, 未检查的错误条件
- CWE-476, NULL 指针解引用

## 13.3.15 参考文献

| | |
|---|---|
| [DHS 2006] | 安全处理所有错误 |
| [Henricson 1997] | 建议 12.1, "检查函数报告的所有错误" |
| [ISO/IEC 9899:2011] | 子句 7.21.7.10, "ungetc 函数" |
| [VU#159523] | |

## 14 并发 (CON)

### 14.1 CON30-C. 清理线程特定存储

The `tss_create()` function creates a thread-specific storage pointer identified by a key. Threads can allocate thread-specific storage and associate the storage with a key that uniquely identifies the storage by calling the `tss_set()` function. If not properly freed, this memory may be leaked. Ensure that thread-specific storage is freed.

`tss_create()` 函数创建一个由键标识的线程特定存储指针。线程可以通过调用 `tss_set()` 函数分配线程特定存储，并将存储与唯一标识该存储的键关联。如果未正确释放，此内存可能会泄漏。确保释放线程特定存储。

#### 14.1.1 不符合规范的代码示例

In this noncompliant code example, each thread dynamically allocates storage in the `get_data()` function, which is then associated with the global key by the call to `tss_set()` in the `add_data()` function. This memory is subsequently leaked when the threads terminate.

在此不符合规范的代码示例中，每个线程在 `get_data()` 函数中动态分配存储，然后通过 `add_data()` 函数中对 `tss_set()` 的调用将其与全局键关联。当线程终止时，此内存随后会泄漏。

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

#### 14.1.2 符合规范的解决方案

In this compliant solution, each thread explicitly frees the thread-specific storage returned by the tss_get() function before terminating:

在此符合规范的解决方案中，每个线程在终止前显式释放由 `tss_get()` 函数返回的线程特定存储：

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

#### 14.1.3 符合规范的解决方案

This compliant solution invokes a destructor function registered during the call to `tss_create()` to automatically free any thread-specific storage:

此符合规范的解决方案调用在 `tss_create()` 调用期间注册的析构函数，以自动释放任何线程特定存储：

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

#### 14.1.4 风险评估

Failing to free thread-specific objects results in memory leaks and could result in a denial-of-service attack.

未能释放线程特定对象会导致内存泄漏，并可能导致拒绝服务攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| CON30-C | 中等 | 不太可能 | 中等 | P4 | L3 |

### 14.2 CON31-C. 不要在锁定时销毁互斥量

Mutexes are used to protect shared data structures being concurrently accessed. If a mutex is destroyed while a thread is blocked waiting for that mutex, critical sections and shared data are no longer protected.

互斥量用于保护正在被并发访问的共享数据结构。如果在线程阻塞等待该互斥量时销毁互斥量，则临界区和共享数据将不再受到保护。

The C Standard, 7.26.4.1, paragraph 2 [ISO/IEC 9899:2011], states

> The mtx_destroy function releases any resources used by the mutex pointed to by mtx. No threads can be blocked waiting for the mutex pointed to by mtx.

C 标准，7.26.4.1，第 2 段 [ISO/IEC 9899:2011] 规定：

> mtx_destroy 函数释放由 mtx 指向的互斥量所使用的任何资源。没有线程可以阻塞等待由 mtx 指向的互斥量。

This statement implies that destroying a mutex while a thread is waiting on it is undefined behavior.

此语句意味着在线程等待互斥量时销毁它是未定义行为。

#### 14.2.1 不符合规范的代码示例

This noncompliant code example creates several threads that each invoke the do_work() function, passing a unique number as an ID. The do_work() function initializes the lock mutex if the argument is 0 and destroys the mutex if the argument is max_threads - 1. In all other cases, the do_work() function provides normal processing. Each thread, except the final cleanup thread, increments the atomic completed variable when it is finished.

此不符合规范的代码示例创建多个线程，每个线程调用 `do_work()` 函数并传递一个唯一编号作为 ID。`do_work()` 函数在参数为 0 时初始化锁互斥量，在参数为 max_threads - 1 时销毁互斥量。在所有其他情况下，`do_work()` 函数提供正常处理。除了最后的清理线程外，每个线程在完成时都会递增原子变量 `completed`。

Unfortunately, this code contains several race conditions, allowing the mutex to be destroyed before it is unlocked. Additionally, there is no guarantee that lock will be initialized before it is passed to mtx_lock(). Each of these behaviors is undefined.

不幸的是，此代码包含多个竞争条件，允许在解锁之前销毁互斥量。此外，无法保证 `lock` 在传递给 `mtx_lock()` 之前已初始化。这些行为均为未定义行为。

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

#### 14.2.2 符合规范的解决方案

This compliant solution eliminates the race conditions by initializing the mutex in main() before creating the threads and by destroying the mutex in main() after joining the threads:

此符合规范的解决方案通过在创建线程之前在 `main()` 中初始化互斥量，并在加入线程之后在 `main()` 中销毁互斥量，消除了竞争条件：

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

#### 14.2.3 风险评估

Destroying a mutex while it is locked may result in invalid control flow and data corruption.

在锁定时销毁互斥量可能导致控制流无效和数据损坏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| CON31-C | 中等 | 可能 | 高 | P4 | L3 |

#### 14.2.4 相关指南

| | |
|---|---|
| MITRE CWE | CWE-667, 锁定不当 |

#### 14.2.5 参考文献

| | |
|---|---|
| [ISO/IEC 9899:2011] | 7.26.4.1, "mtx_destroy 函数" |

