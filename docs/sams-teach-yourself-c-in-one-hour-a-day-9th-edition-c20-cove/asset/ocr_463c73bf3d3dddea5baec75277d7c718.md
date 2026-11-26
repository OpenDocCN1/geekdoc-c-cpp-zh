Threads can share variables. Threads have access to globally placed data. A thread can be created with a pointer to a shared object (`struct` or `class`) with data in it, as shown in Figure 30.1.

![](bbox=[0.15, 0.13, 0.85, 0.5])

Figure 30.1 Worker and user interface threads sharing data.

Different threads can communicate by accessing or writing data that is stored in a location in memory that can be accessed by all the threads and is therefore shared. In the previously mentioned example of the defragmenter where the worker thread knows the progress and the user interface thread needs to be informed of it, the worker thread can constantly store the progress, in percentage, as an integer that the user interface thread uses to display the progress.

This is a simple case, though: One thread creates information and the other consumes it. What would happen if multiple threads wrote to and read from the same location? Some threads might start reading data while some other threads have not finished writing it. The integrity of the data in question would be compromised. This is why we need thread synchronization.

# Using Mutexes and Semaphores to Synchronize Threads

Threads are OS-level entities, and the objects that you use to synchronize them are supplied by the OS, too. Most operating systems provide you with semaphores and mutexes for performing thread synchronization activity.

You use a mutex—that is, a mutual exclusion synchronization object—to ensure that one thread has access to a piece of code at a time. In other words, a mutex is used to bracket a section of code where a thread has to wait until another thread that is currently executing it is done and releases the mutex. The next thread acquires the mutex, does its job, and releases it.