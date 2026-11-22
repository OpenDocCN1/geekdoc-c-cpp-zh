
- 1. A waiting thread has to acquire a std::unique_lock using the same mutex as in the signaling phase. Note that std::lock_guard cannot be used here.
- 2. While being locked call either cv.wait(), cv.wait_for(), or wait_until() using the aforementioned condition variable. The lock is released automatically in order to ensure that other threads can acquire the mutex again.
- 3. In case (i) the condition variable cv is notified, (ii) the timeout of cv.wait() or cv.wait_for() expires, or (iii) a spurious wake-up occurs, the thread is awakened, and the lock is reacquired. At this point, we have to check whether the globally shared state indicates to proceed or to wait (sleep) again.

An exemplary implementation of a sleeping thread that is signaled by the master thread is shown in Listing 4.17. Initially, we define the mutex, the condition variable, and the globally shared state in Lines 12-14. Subsequently, we spawn a thread that iteratively probes whether the global time_for_breakfast is true and afterwards is put to sleep. Hence, a spurious wake-up would result in another round of wait due to the incorrect value of the shared state. Note that the loop can be avoided if we specify the predicate with the help of a closure as demonstrated in Lines 29-30. Finally, we alter the shared state in the master thread (Line 42) and notify the waiting thread.

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <mutex> // std::mutex
#include <chrono> // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {

std::mutex mutex;
std::condition_variable cv;
bool time_for_breakfast = false; // globally shared state

// to be called by thread
auto student = [&]() -> void {

{ // this is the scope of the lock
std::unique_lock<std::mutex> uniqueLock(mutex);

// check the globally shared state
while (!time_for_breakfast) {
// lock is released during wait
cv.wait(uniqueLock);
}

// alternatively, you can specify the
// predicate directly using a closure
// cv.wait(uniqueLock,
// [&](){ return time_for_breakfast; });
} // lock is finally released
std::cout << "Time to make some coffee!" << std::endl;
};
// create the waiting thread and wait for 2 s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

{
    // prepare the alarm clock
    std::lock_guard<std::mutex> lock_guard(mutex);
    time_for_breakfast = true;
} // here the lock is released

// ring the alarm clock
cv.notify_one();

// wait until breakfast is finished
my_thread.join();
}
```

Listing 4.17: Signaling of a sleeping student in the morning.

## PLAYING PING PONG WITH CONDITION VARIABLES

In the following, we write simple program consisting of two threads that mutually write “ping” and “pong” to the command line. While thread 0 is writing “ping” to std::cout, thread 1 is still sleeping and waiting to be signaled by thread 0 to perform the “pong”. After thread 0 has written its “ping” it alters a shared binary variable indicating that the program is in the “pong” state, subsequently signals thread 1 using a condition variable, and finally goes to sleep. The described procedure is repeated with interchanged roles until we reach a fixed number of iterations or encounter another user-defined condition for termination. For the sake of simplicity we neglect the termination condition and let the program run forever.

The corresponding code is shown in Listing 4.18. Its structure is quite simple: we define two closures, ping (Line 16) and pong (Line 33), which are executed by two independent threads (Lines 50–53). The global binary state of the program indicating if we are in the ping or pong phase is encoded in the variable is_ping in Line 14. Both threads wait for the other one to perform their print statement in a wait-loop using cv.wait, together with a closure checking the predicate (Line 21 and Line 38). Note that in this example the notification is moved to the locked scope to avoid unnecessary clutter in the source code.

```
#include <iostream>    // std::cout
#include <thread>      // std::thread
#include <mutex>       // std::mutex
#include <chrono>      // std::this_thread::sleep_for
#include <condition_variable> // std::condition_variable

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
std::mutex mutex;
std::condition_variable cv;

bool is_ping = true; // globally shared state

auto ping = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return is_ping;});

    // print "ping" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "ping" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

auto pong = [&] () -> void {
  while (true) {

    // wait to be signaled
    std::unique_lock<std::mutex> unique_lock(mutex);
    cv.wait(unique_lock, [&](){return !is_ping;});

    // print "pong" to the command line
    std::this_thread::sleep_for(1s);
    std::cout << "pong" << std::endl;

    // alter state and notify other thread
    is_ping = !is_ping;
    cv.notify_one();
  }
}

std::thread ping_thread(ping);
std::thread pong_thread(pong);
ping_thread.join();
pong_thread.join();
}
```

Listing 4.18: Playing ping pong with condition variables.

## ONE-SHOT SYNCHRONIZATION USING FUTURES AND PROMISES

Condition variables are useful in case many threads perform non-trivial, or repetitive synchronization patterns. An example for the latter is our ping pong application where two threads reuse one condition variable for potentially infinite signaling steps. The overhead of defining a condition variable, another distinct global state, the notification of the invoked threads, and the subsequent probing using cv.wait in a locked scope seems to be a bit out of scale if we aim to signal one or more threads only once as performed in the introductory alarm clock example. The amount of source code can be drastically reduced for so-called one-shot synchronization scenarios by using futures and promises. This technique initially proposed by Scott Meyers [4] exploits the synchronization property of a future f and its corresponding promise p as explained in Section 4.2.

In order to demonstrate the advantages of this approach we reimplement the alarm clock example from the beginning of this section. The workflow of the communication pattern is straightforward:

- 1. We pass a future f of any type (assume std::future<void> for simplicity) to the function modeling the sleeping student.
- 2. The future f is immediately accessed at the beginning of the function body with a call to f.get().
- 3. The corresponding promise p is fulfilled in the master thread by writing any value to p via p.set_value(). The actual value is irrelevant.

Synchronization between the issuing master thread and the sleeping student is achieved since the access to a future's values via f.get() blocks until the fulfilling of the corresponding promise with p.set_value(). The implementation of the described approach is straightforward and needs no further explanation.

```
#include <iostream> // std::cout
#include <thread> // std::thread
#include <future> // std::future
#include <chrono> // std::this_thread::sleep_for

// convenient time formats (C++14 required)
using namespace std::chrono::literals;

int main() {
// create pair (future, promise)
std::promise<void> promise;
auto future = promise.get_future();

// to be called by thread
auto student = [&] () -> void {
future.get(); // blocks until fulfilling promise
std::cout << "Time to make coffee!" << std::endl;
};

// create the waiting thread and wait for 2s
std::thread my_thread(student);
std::this_thread::sleep_for(2s);

// ring the alarm clock
promise.set_value();
}
```
