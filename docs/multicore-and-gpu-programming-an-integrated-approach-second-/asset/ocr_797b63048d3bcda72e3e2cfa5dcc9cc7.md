+   The time and space overhead for all thread-related operations, including spawning, communication, and switching, is a fraction of what is incurred for kernel-level threads. This feature earned user-level threads the names “lightweight threads,” “green threads,” or “microthreads.”

+   Hundreds or thousands of threads can be easily created and managed.

+   Custom thread schedulers can be employed or even written by the programmer.

+   As a third-party library is used, it is easier to port the software to different operating systems.

But not everything is rosy:

+   If a thread makes an operating system call that blocks the process, all the threads block. This means that non-blocking I/O calls should be preferred if fibers are involved.

+   Only a single core can be utilized by all the threads, as only one can be active at any time instance.

The inability to use multiple cores seems like a tombstone for the future of user-level threads. But what if we could combine kernel-level and user-level threads? This is the idea behind the concept of the fiber: while we can still use our kernel-level threads to create execution entities that can saturate the available cores of a system, each of these threads can create multiple user-level threads (fibers), for fine-tuning with minimum cost what each core will perform. In this section we will use the term thread to refer to the kernel generated and supported execution units and we will use the term fiber for the userland threads that the Boost fiber library creates and manages.

Fibers are provided by the boost::fiber library. This is a cross-platform library that utilizes native fiber support if available at the host operating system, like, e.g., Windows fibers, which benefits performance. Its API is very similar to the one provided by the std::thread standard. So, creating a fiber is as simple as passing a callable object to the fiber constructor. The parameters are passed by value, so if passing by reference is desired, the ref() and cref() functions can be utilized. Some examples:

```
#include <boost/fiber/all.hpp>

class Callablefoo {
    void operator()() {
    };
};

void foofunc(int i) {
    boost::fibers::fiber fiberSetup(Callablefoo &&x)
{
        boost::fibers::fiber f(ref(x));
        return f; // a move operation is performed. Fibers cannot be copied
}
```