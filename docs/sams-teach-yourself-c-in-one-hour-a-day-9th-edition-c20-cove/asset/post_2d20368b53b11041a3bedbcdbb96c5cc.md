
## Tip

Remember to explicitly activate supported C++20 features. When using g++ or clang++, add -std=c++20 to the command line. MSVC users can enable /std:c++20 via the option C++ Language Standard under Project Properties.

## Input

## Listing 30.1 A Simple Multithreading Application Using std::jthread

```
#include <thread>
#include <stop_token>
#include <iostream>
using namespace std;

void ThreadFunction(std::stop_token stopSoon)
{
    while (true)
    {
        cout << "Worker thread: Hello!\n";
        std::this_thread::sleep_for(1s);
        if (stopSoon.stop_requested())
        {
            cout << "Worker thread: asked to end, bye\n";
            break;
        }
    }
}

int main()
{
    cout << "Main thread: Starting a worker thread\n";
    // Construct a thread object (it starts execution too)
    jthread thSayHello(ThreadFunction);
    // pause the main thread for 5 seconds
    this_thread::sleep_for(5s);
    cout << "Main thread: Sending a stop request to worker\n";
    // send a stop "request" to child thread (not a kill)
    thSayHello.request_stop();
    if (thSayHello.joinable())
    {
        cout << "Main thread: Waiting on worker to end\n";
        thSayHello.join(); // waiting on thread to end
        cout << "Main thread: wait has ended. Exiting now\n";
    }

    return 0;
}
```

## Output

Main thread: Starting a worker thread
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Worker thread: Hello!
Main thread: Sending a stop request to worker
Main thread: Waiting on worker to end
Worker thread: asked to end, bye
Main thread: wait has ended. Exiting now

## Analysis

The program in this example comprises two parts: main() and ThreadFunction(). main() executes the main thread of the application. It instantiates a worker thread that executes ThreadFunction(), in parallel. ThreadFunction(), defined in Lines 5 through 18, does nothing but output worker thread: Hello! on the screen every second. It's programmed to keep doing this forever until a stop signal is received, in the form std::stop_token stop_requested(). The main thread triggers the execution of the worker thread in Line 25, where ThreadFunction is passed as a parameter to the constructor of thread.

In Line 32, the main thread sends a signal requesting the worker to end. If ThreadFunction() chose not to handle the stop token in Line 12, this request is ignored. The method joinable() returns false if it was invoked from the same thread object. It helps ensure that a thread doesn't use join() on itself. For demonstration purposes, method joinable() is queried in Line 34 from the main thread on the worker thread object even though joinable() is certain to return true in this simple program. The actual act of getting main() to wait on the worker thread is executed in Line 37, using join().

Obviously, this is a very simple application that demonstrates the basics of instantiating a thread and waiting on it. Practical applications include sharing data between threads and therefore come with the added challenge of ensuring data integrity.

## How Can Threads Transact Data?

Threads can share variables. Threads have access to globally placed data. A thread can be created with a pointer to a shared object (`struct` or `class`) with data in it, as shown in Figure 30.1.

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_731_0.png)

Figure 30.1 Worker and user interface threads sharing data.

Different threads can communicate by accessing or writing data that is stored in a location in memory that can be accessed by all the threads and is therefore shared. In the previously mentioned example of the defragmenter where the worker thread knows the progress and the user interface thread needs to be informed of it, the worker thread can constantly store the progress, in percentage, as an integer that the user interface thread uses to display the progress.

This is a simple case, though: One thread creates information and the other consumes it. What would happen if multiple threads wrote to and read from the same location? Some threads might start reading data while some other threads have not finished writing it. The integrity of the data in question would be compromised. This is why we need thread synchronization.

## Using Mutexes and Semaphores to Synchronize Threads

Threads are OS-level entities, and the objects that you use to synchronize them are supplied by the OS, too. Most operating systems provide you with semaphores and mutexes for performing thread synchronization activity.

You use a mutex—that is, a mutual exclusion synchronization object—to ensure that one thread has access to a piece of code at a time. In other words, a mutex is used to bracket a section of code where a thread has to wait until another thread that is currently executing it is done and releases the mutex. The next thread acquires the mutex, does its job, and releases it.

C++ supplies you with an implementation of a mutex in the class `std::mutex`, which is available via the header `<mutex>`.

By using _semaphores_, you can control the number of threads that execute a section of code. A semaphore that allows access to only one thread at a time is also called a _binary semaphore_.

## C++20 Coroutines

C++20 introduces coroutines as an alternative that helps with efficient thread synchronization. Coroutines are functions that can be paused; that is, their execution can be suspended and restarted when suitable. The other thing that sets them apart from regular functions is that they do not use a stack. When suspended, a coroutine stores the state necessary to resume reliably outside the stack (for example, heap or free store).

## Summary

Multithreading isn’t a necessity in every scenario, and the decision to use it must be taken carefully, keeping the objectives of the application in perspective. Programming multithreaded applications requires patience and thoroughness. This lesson familiarized you with key terms related to multithreading so that you can continue your learning through hands-on practice assisted by online resources.

## Q&A

**Q. I am quite happy with the performance of my application. Should I still implement multithreaded capabilities?**

**A. No, not at all.** Multithreading isn’t required in every application. Only applications that need to perform tasks concurrently or that serve many users in parallel need multithreading.

## Workshop

The Workshop contains exercises to help solidify your understanding of the material covered. Try to complete the exercises before checking the answers in Appendix E.

## Exercise

- 1. What would happen to the worker thread in Listing 30.1 if the main thread didn’t use `join()`?

## Lesson 31. C++20 Modules and C++23

You are now familiar with C++ programming. You have learned recent additions that modernize the language: lambda expressions, automatic type deductions, ranges, views, and adapters to mention a few. We’ll now visit modules that have been introduced by the standard in C++20 but are yet to be consistently supported by popular compilers as of this writing. Before we close this lesson, we also briefly visit the amendments that C++23 is expected to bring.

In this lesson, you learn

- C++20 modules that are poised to replace header files
- New features expected in C++23
- Improving your C++ skills beyond this book

## Modules

Modules are an advancement of one of the most primitive yet well-established C++ features: header files. By now, you’re undoubtedly familiar with syntax such as

```
#include<header>
```

For instance:

```
#include<iostream>
```

## The Problem with #include<header>

#include<header> is a relic inherited from C. This directive is executed by the preprocessor and inserts the entire contents of <header> at the point in code where the inclusion is declared. When multiple headers are included, the preprocessor goes about inserting the text content inline, in the order of insertion. Headers often include other headers, and the preprocessor just adds to the burden on the compiler. This rather simple inclusion logic as a precursor to compilation brings a bunch of problems:

- It is unintelligent, and artifacts common to multiple headers are included repeatedly.
- It causes code explosion because code that is not relevant to the program being compiled also gets included and evaluated by the compiler.
- It slows down compilation time significantly and increases the probability of errors caused by duplicate artifact definition.
- The order of inclusion is important because other preprocessor directives such as #define MACRO with #ifdef and #ifndef influence the code that is to be compiled.

## C++20 Modules
