time, it gives up and moves on, potentially trying again later. This prevents threads from blocking indefinitely and reduces the likelihood of deadlock.

```
#include

#include

#include

#include

std::timed_mutex timed_mtx;

void task(int id) {

if (timed_mtx.try_lock_for(std::chrono::milliseconds(100))) {

std::cout << "Thread " << id << " acquired the lock.\n";

std::this_thread::sleep_for(std::chrono::milliseconds(200));

timed_mtx.unlock();

} else {
```