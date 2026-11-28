
The good news is: Nothing special, get() for futures also handles exceptions. In fact, when get() is called and the background operation was or gets terminated by an exception, which was/is not handled inside the thread, this exception gets propagated again. As a result, to deal with exceptions of background operations, just do the same with get() as you would do when calling the operation synchronously.

For example, let's start a background task with an endless loop allocating memory to insert a new list element⁵

```
// concurrency/async2.cpp
#include <future>
#include <list>
#include <iostream>
#include <exception>
using namespace std;

void task1()
{
// endless insertion and memory allocation
// will sooner or later raise an exception
// BEWARE: this is bad practice
list<int> v;
while (true) {
for (int i=0; i<1000000; ++i) {
v.push_back(i);
}
cout.put('.').flush();
}
}

int main()
{
cout << "starting 2 tasks" << endl;
cout << "-- task1: process endless loop of memory consumption" << endl;
cout << "-- task2: wait for <return> and then for task1" << endl;

auto f1 = async(task1); // start task1() asynchronously (now or later or never)

cin.get(); // read a character (like getchar())

cout << "\nwait for the end of task1: " << endl;
try {
f1.get(); // wait for task1() to finish (raises exception if any)
}
catch (const exception& e) {
    cerr << "EXCEPTION: " << e.what() << endl;
}
```

5 Trying to consume memory until an exception occurs is bad practice, of course, which on some operating systems might cause trouble. So beware before trying this example out.

Sooner or later, the endless loop will raise an exception (probably a bad_alloc exception; see Section 4.3.1, page 43). This exception will terminate the thread because it isn't caught. The future object will keep this state until get() is called. With get(), the exception gets further propagated inside main().

Now we can summarize the interface of async() and futures as follows: async() gives a programming environment the chance to start in parallel some processing that is used later (where get() is called). In other words, if you have some independent functionality f, you can benefit from parallelization, if possible, by passing f to async() the moment you have all you need to call f and replacing the expression where you need the result or outcome of f by a get() for the future returned by async(). Thus, you have the same behavior but the chance of better performance because f might run in parallel before the outcome of f is needed.

## Waiting and Polling

You can call get() for a future<> only once. After get(), the future is in an invalid state, which can be checked only by calling valid() for the future. Any call other than destruction will result in undefined behavior (see Section 18.3.2, page 975, for details).

But futures also provide an interface to wait for a background operation to finish without processing its outcome. This interface is callable more than once and might be combined with a duration or timeout to limit the amount of waiting time.

Just calling wait() forces the start of a thread a future represents and waits for the termination of the background operation:

```
std::future<...> f(std::async(func)); // try to call func asynchronously
...
f.wait(); // wait for func to be done (might start background task)
```

Two other wait() functions exist for futures, but those functions do not force the thread to get started, if it hasn't started yet:

- With wait_for(), you can wait for a limited time for an asynchronously running operation by passing a duration:
  ```
  std::future<...> f(std::async(func)); // try to call func asynchronously
  ...
  f.wait_for(std::chrono::seconds(10)); // wait at most 10 seconds for func
  ```

- With wait_until(), you can wait until a specific timeout has reached:
  ```
  std::future<...> f(std::async(func)); // try to call func asynchronously
  ...
  f.wait_until(std::system_clock::now() + std::chrono::minutes(1));
  ```

Both wait_for() and wait_until() return one of the following:

- std::future_status::deferred if async() deferred the operation and no calls to wait() or get() have yet forced it to start (both function return immediately in this case)
- std::future_status::timeout if the operation was started asynchronously but hasn't finished yet (if the waiting expired due to the passed timeout)
- std::future_status::ready if the operation has finished

Using wait_for() or wait_until() especially allows to program to so-called speculative execution. For example, consider a scenario where we must have a usable result of a computation within a certain time, and it would be nice to have an accurate answer.⁶

```
int quickComputation(); // process result "quick and dirty"
int accurateComputation(); // process result "accurate but slow"

std::future<int> f; // outside declared because lifetime of accurateComputation()
                    // might exceed lifetime of bestResultInTime()

int bestResultInTime()
{
    // define time slot to get the answer:
    auto tp = std::chrono::system_clock::now() + std::chrono::minutes(1);

    // start both a quick and an accurate computation:
    f = std::async (std::launch::async, accurateComputation);
    int guess = quickComputation();

    // give accurate computation the rest of the time slot:
    std::future_status s = f.wait_until(tp);

    // return the best computation result we have:
    if (s == std::future_status::ready) {
        return f.get();
    }
    else {
        return guess; // accurateComputation() continues
    }
}
```

⁶ Thanks to Lawrence Crowl for pointing this out and providing an example.

Note that the future f can't be a local object declared inside bestResultInTime() because when the time was too short to finish accurateComputation() the destructor of the future would block until that asynchronous task has finished.

By passing a zero duration or a timestamp that has passed, you can simply “poll” to see whether a background task has started and/or is (still) running:

```
future<...> f (async(task)); // try to call task asynchronously
...
// do something while task has not finished (might never happen!)
while (f.wait_for(chrono::seconds(0)) != future_status::ready) {
    ...
}
```

Note, however, that such a loop might never end because, for example, on single-threaded environments, the call will be deferred until get() is called. So you either should call async() with the std::launch::async launch policy passed as first argument or check explicitly whether wait_for() returns std::future_status::deferred:

```
future<> f = async(task); // try to call task asynchronously
...
// check whether task was deferred:
if (f.wait_for(chrono::seconds(0)) != future_status::deferred) {
    // do something while task has not finished
    while (f.wait_for(chrono::seconds(0)) != future_status::ready) {
        ...
    }
}
...
auto r = f.get(); // force execution of task and wait for result (or exception)
...
```

Another reason for an endless loop here might be that the thread executing the loop has the processor and the other threads are not getting any time to make the future ready. This can reduce the speed of programs dramatically. The quickest fix is to call yield() (see Section 18.3.7, page 981) inside the loop:

```
std::this_thread::yield(); // hint to reschedule to the next thread
```

and/or sleep for a short period of time.

See Section 5.7, page 143, for details of durations and timepoints, which can be passed as arguments to wait_for() and wait_until(). Note that wait_for() and wait_until() usually will differ when dealing with system-time adjustments (see Section 5.7.5, page 160, for details).

## 18.1.2 An Example of Waiting for Two Tasks

This third program demonstrates a few of the abilities just mentioned:

```
// concurrency/async3.cpp

#include <future>
#include <thread>
#include <chrono>
#include <random>
#include <iostream>
#include <exception>
using namespace std;
```
