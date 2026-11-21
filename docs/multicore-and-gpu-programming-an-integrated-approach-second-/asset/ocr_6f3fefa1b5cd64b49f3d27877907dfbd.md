Here are some examples of things that can go wrong:

+   • Acquiring (locking up) a resource and forgetting to release it.
+   • Locking a mutex in one thread and unlocking it in another. Most implementations describe such a sequence as producing undefined results (it may or it may not work).
+   • Releasing a resource that was never acquired.
+   • Using a resource without locking it up. Even read-only access can require a lockup.

Unfortunately, there is no magic recipe for learning how to properly use semaphores. We will start by distinguishing what are the roles a semaphore can play and identifying what are the software patterns involved for each of the roles. We will then proceed to apply these to a number of classical problems that have wide applicability in software design.

In our discussion we will refer to an implementation of a general semaphore that is described in Section 3.9.3. One can also use the excellent implementation provided by Qt’s QSemaphore class, or the C++20’s counting_semaphore if it is supported.

If your compiler does implement the counting_semaphore class template, one can replace the following lines (as used in the examples that follow):

```
```cpp
#include <semaphore.h>
...
semaphore s(10);
```
```

with these:

```
```cpp
#include <semaphore>
...
std::counting_semaphore s(10);
```
```

The only limitation when employing C++20 counting_semaphore instances is that the acquire and release methods have no parameters, hence the value of a semaphore can only be adjusted by –1 or +1 at a time.

A semaphore can be utilized in three distinct ways:

+   1. As a lock. Suitable semaphore type: binary or mutex.
+   2. As a resource counter. Suitable semaphore type: general.
+   3. As a signaling mechanism. In principle, both binary and counting semaphores can be used depending on the application (but not a mutex). However, as a general guideline, binary semaphores should be avoided in this case, as they cannot accumulate multiple signals/increments.

As will be demonstrated, a semaphore can serve multiple of the above roles at one time.

For each of the above uses, there is a pattern on how they can be deployed. These patterns are shown for the case of two threads in Table 3.1.