+   1. A waiting thread has to acquire a std::unique_lock using the same mutex as in the signaling phase. Note that std::lock_guard cannot be used here.

+   2. While being locked call either cv.wait(), cv.wait_for(), or wait_until() using the aforementioned condition variable. The lock is released automatically in order to ensure that other threads can acquire the mutex again.

+   3. In case (i) the condition variable cv is notified, (ii) the timeout of cv.wait() or cv.wait_for() expires, or (iii) a spurious wake-up occurs, the thread is awaken, and the lock is reacquired. At this point, we have to check whether the globally shared state indicates to proceed or to wait (sleep) again.

An exemplary implementation of a sleeping thread that is signaled by the master thread is shown in Listing 4.17. Initially, we define the mutex, the condition variable, and the globally shared state in Lines 12-14. Subsequently, we spawn a thread that iteratively probes whether the global time_for_breakfast is true and afterwards is put to sleep. Hence, a spurious wake-up would result in another round of wait due to the incorrect value of the shared state. Note that the loop can be avoided if we specify the predicate with the help of a closure as demonstrated in Lines 29-30. Finally, we alter the shared state in the master thread (Line 42) and notify the waiting thread.

```
1|#include <iostream> // std::cout
2|#include <thread> // std::thread
3|#include <mutex> // std::mutex
4|#include <chrono> // std::this_thread::sleep_for
5|#include <condition_variable> // std::condition_variable
6|
7|// convenient time formats (C++14 required)
8|using namespace std::chrono::literals;
9|
10|int main() {
11|
12| std::mutex mutex;
13| std::condition_variable cv;
14| bool time_for_breakfast = false; // globally shared state
15|
16| // to be called by thread
17| auto student = [&]() -> void {
18|
19| { // this is the scope of the lock
20| std::unique_lock<std::mutex> uniqueLock(mutex);
21|
22| // check the globally shared state
23| while (!time_for_breakfast) {
24| // lock is released during wait
25| cv.wait(uniqueLock);
26| }
27|
28| // alternatively, you can specify the
29| // predicate directly using a closure
30| // cv.wait(uniqueLock,
31| // [&](){ return time_for_breakfast; });
32| } // lock is finally released
```