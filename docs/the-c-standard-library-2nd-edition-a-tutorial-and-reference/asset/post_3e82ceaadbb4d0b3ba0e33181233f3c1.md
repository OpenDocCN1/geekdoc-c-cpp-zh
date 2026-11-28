
This page intentionally left blank

## Chapter 18
## Concurrency

Modern system architectures usually support running multiple tasks and multiple threads at the same time. Especially when multiple processor cores are provided, the execution time of programs can significantly improve when multiple threads are used.

However, executing things in parallel also introduces new challenges. Instead of doing one statement after the other, multiple statements can be performed simultaneously, which can result in such problems as concurrently accessing the same resources, so that creates, reads, writes, and deletions don’t take place in an expected order and provide unexpected results. In fact, concurrent access to data from multiple threads easily can become a nightmare, with such problems as deadlocks, whereby threads wait for each other, belonging to the simple cases.

Before C++11, there was no support for concurrency in the language and the C++ standard library, although implementations were free to give some guarantees. With C++11, this has changed. Both the core language and the library were improved to support concurrent programming (see Section 4.5, page 55):

- The core language now defines a memory model that guarantees that updates on two different objects by two different threads are independent of each other, and has introduced a new keyword `thread_local` for defining variables with thread-specific values.
- The library now provides support to start multiple threads, including passing arguments, return values, and exceptions across thread boundaries, as well as means to synchronize multiple threads, so we can synchronize both the control flow and data access.

The library provides its support on different levels. For example, a high-level interface allows you to start a thread including passing arguments and dealing with results and exceptions, which is based on a couple of low-level interfaces for each of these aspects. On the other hand, there are also low-level features, such as mutexes or even atomics dealing with relaxed memory orders.

This chapter introduces these library features. Note that the topic of concurrency and the description of the libraries provided for it can fill books. So, here, I introduce general concepts and typical examples for the average application programmer, with the main focus on the high-level interfaces.

For any details, especially of the tricky low-level problems and features, please refer to the specific books and articles mentioned. My first and major recommendation for this whole topic of concurrency is the book C++ Concurrency in Action by Anthony Williams (see [Williams:C++ Conc]). Anthony is one of the world key experts on this topic, and this chapter would not have been possible without him. Besides a preview of his book, he provided a first implementation of the standard concurrency library (see [JustThread]), wrote several articles, and gave valuable feedback, which all helped me to present this topic in what, hopefully, is a useful way. But in addition, I'd like to thank a few other concurrency experts who helped me to write this chapter: Hans Boehm, Scott Meyers, Bartosz Milewski, Lawrence Crowl, and Peter Sommerlad.

The chapter is organized as follows:

- First, I introduce various ways to start multiple threads. After both the high-level and the low-level interfaces are introduced, details of starting a thread are presented.
- Section 18.4, page 982, offers a detailed discussion of the problem of synchronizing threads. The main problem is concurrent data access.
- Finally, various features to synchronize threads and concurrent data access are discussed:
  - Mutexes and locks (see Section 18.5, page 989), including call_once() (see Section 18.5.3, page 1000)
  - Condition variables (see Section 18.6, page 1003)
  - Atomics (see Section 18.7, page 1012)

### 18.1 The High-Level Interface: async() and Futures

For novices, the best starting point to run your program with multiple threads is the high-level interface of the C++ standard library provided by std::async() and class std::future<>:

- async() provides an interface to let a piece of functionality, a callable object (see Section 4.4, page 54), run in the background as a separate thread, if possible.
- Class future<> allows you to wait for the thread to be finished and provides access to its outcome: return value or exception, if any.

This section introduces this high-level interface in detail, extended by an introduction to class std::shared_future<>, which allows you to wait for and process the outcome of a thread at multiple places.

### 18.1.1 A First Example Using async() and Futures

Suppose that we have to compute the sum of two operands returned by two function calls. The usual way to program that would be as follows:

```
func1() + func2()
```

This means that the processing of the operands happens sequentially. The program will first call func1() and then call func2() or the other way round (according to language rules, the order is undefined). In both cases, the overall processing takes the duration of func1() plus the duration of func2() plus computing the sum.

These days, using the multiprocessor hardware available almost everywhere, we can do better. We can at least try to run func1() and func2() in parallel so that the overall duration takes only the maximum of the duration of func1() and func2() plus processing the sum.
Here is a first program doing that:

```cpp
// concurrency/async1.cpp

#include <future>
#include <thread>
#include <chrono>
#include <random>
#include <iostream>
#include <exception>
using namespace std;

int doSomething (char c)
{
  // random-number generator (use c as seed to get different sequences)
  std::default_random_engine dre(c);
  std::uniform_int_distribution<int> id(10,1000);

  // loop to print character after a random period of time
  for (int i = 0; i<10; ++i) {
    this_thread::sleep_for(chrono::milliseconds(id(dre)));
    cout.put(c).flush();
  }

  return c;
}

int func1 ()
{
  return doSomething('.');
}

int func2 ()
{
  return doSomething('+');
}

int main()
{
  std::cout << "starting func1() in background"
            << " and func2() in foreground." << std::endl;
}

// start func1() asynchronously (now or later or never):
std::future<int> result1(std::async(func1));

int result2 = func2();   // call func2() synchronously (here and now)

// print result (wait for func1() to finish and add its result to result2
int result = result1.get() + result2;

std::cout << "\nresult of func1()+func2(): " << result
          << std::endl;
}
```

To visualize what happens, we simulate the complex processes in func1() and func2() by calling doSomething(), which from time to time prints a character passed as argument¹ and finally returns the value of the passed character as int. From time to time is implemented using a random-number generator to specify intervals, which std::this_thread::sleep_for() uses as timeouts for the current thread (see Section 17.1, page 907, for details of random numbers, and Section 18.3.7, page 981, for details of sleep_for()). Note that we need a unique seed for the constructor of the random-number generator (here, we use the passed character c) to ensure that the generated random-number sequences differ.

Instead of calling:
int result = func1() + func2();
we call:
std::future<int> result1(std::async(func1));
int result2 = func2();
int result = result1.get() + result2;

So, first, we try to start func1() in the background, using std::async(), and assign the result to an object of class std::future:
std::future<int> result1(std::async(func1));

Here, async() tries to start the passed functionality immediately asynchronously in a separate thread. Thus, func1() ideally starts here without blocking the main() function. The returned future object is necessary for two reasons:

1. It allows access to the “future outcome” of the functionality passed to async(). This outcome might be either a return value or an exception. The future object has been specialized by the return type of the functionality started. If just a background task was started that returns nothing it has to be std::future<void>.
2. It is necessary to ensure that sooner or later, the passed functionality gets called. Note that I wrote that async() tries to start the passed functionality. If this didn’t happen we need the future object to force a start when we need the result or want to ensure that the functionality was

¹ Output by concurrent threads is possible but might result in interleaved characters (see Section 4.5, page 56).
