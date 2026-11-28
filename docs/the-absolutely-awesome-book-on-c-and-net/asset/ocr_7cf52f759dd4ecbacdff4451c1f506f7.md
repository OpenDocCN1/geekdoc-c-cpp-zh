```
var thread = new Thread(DoProcess);
thread.Start();
// CPU intensive code
thread.Join();
```

In this example, I create a thread and start it immediately. While that thread is running, I can independently run other code on my existing thread. Once I'm ready, I call the Join method which blocks the current thread until the other one completes its work. If the other thread has already completed the processing by then, the execution on the current thread continues immediately. The work for the other thread is specified as a delegate which is passed to the Thread class constructor:

```
private void DoProcess()
{
// CPU intensive code
}
```

Today, direct use of the Thread class is discouraged in favor of other available APIs for multithreaded programming. The most recent and recommended abstraction to use is the Task class from the Task Parallel Library. Using it, the sample above would be implemented as follows:

```
var task = Task.Run((Action)DoProcess);
// CPU intensive code
task.Wait();
```

The code looks very similar, but the benefit of using the Task class over the Thread class is the abstraction layer between tasks and threads.

A task doesn't directly represent a thread. The task scheduler at the CLR (Common Language Runtime) level is responsible for scheduling the tasks instead. It manages its own thread pool (a group of pre-allocated threads) and schedules the tasks to be executed by the threads in it. This allows it to better optimize the execution of work than the programmer could if she/he directly used the Thread class.

Multithreaded programming is typically used for CPU intensive processing, also called CPU-bound work. In contrast, asynchronous programming is used for the so-called I/O-bound work. These are file system or network operations which take a long time to complete but don't require any CPU processing during that time. When an I/O