
When you create a thread with the Thread class, you can define whether it should be a foreground or background thread by setting the property IsBackground. The Main() method sets the IsBackground property of the thread t1 to false (which is the default). After starting the new thread, the main thread just writes an end message to the console. The new thread writes a start and an end message, and in between sleeps for 3 seconds. The 3 seconds provide a good chance for the main thread to finish before the new thread completes its work.

```
class Program
{
    static void Main()
    {
        var t1 = new Thread(ThreadMain)
        {
            Name = "MyNewThread", IsBackground = false
        };
        t1.Start();
        Console.WriteLine("Main thread ending now.");
    }

    static void ThreadMain()
    {
        Console.WriteLine("Thread {0} started", Thread.CurrentThread.Name);
        Thread.Sleep(3000);
        Console.WriteLine("Thread {0} completed", Thread.CurrentThread.Name);
    }
}
```

code snippet ThreadSamples/Program.cs

When you start the application, you will still see the completion message written to the console, although the main thread completed its work earlier. The reason is that the new thread is a foreground thread as well.

```
Main thread ending now.
Thread MyNewThread started
Thread MyNewThread completed
```

If you change the IsBackground property used to start the new thread to true, the result shown at the console is different. You can have the same result as shown here — the start message of the new thread is shown but never the end message. You might not see the start message either, if the thread was prematurely ended before it had a chance to kick off.

```
Main thread ending now.
Thread MyNewThread started
```

Background threads are very useful for background tasks. For example, when you close the Word application, it doesn't make sense for the spell checker to keep its process running. The spell checker thread can be killed when the application is closed. However, the thread organizing the Outlook message store should remain active until it is finished, even if Outlook is closed.

## Thread Priority

You have learned that the operating system schedules threads. You have had a chance to influence the scheduling by assigning a priority to the thread.

Before changing the priority, you must understand the thread scheduler. The operating system schedules threads based on a priority, and the thread with the highest priority is scheduled to run in the CPU. A thread stops running and gives up the CPU if it waits for a resource. There are several reasons why a thread must wait; for example, in response to a sleep instruction, while waiting for disk I/O to complete, while waiting for a network packet to arrive, and so on. If the thread does not give up the CPU on its own, it is preempted by the thread scheduler. If a thread does have a time quantum, it can use the CPU continuously. If there are multiple threads running with the same priority waiting to get the CPU, the thread scheduler uses a round-robin scheduling principle to give the CPU to one thread after another. If a thread is preempted, it goes last to the queue.

The time quantum and round-robin principles are used only if multiple threads are running at the same priority. The priority is dynamic. If a thread is CPU-intensive (requires the CPU continuously without waiting for resources), the priority is lowered to the level of the base priority that is defined with the thread. If a thread is waiting for a resource, the thread gets a priority boost and the priority is increased. Because of the boost, there is a good chance that the thread gets the CPU the next time that the wait ends.

With the Thread class, you can influence the base priority of the thread by setting the Priority property. The Priority property requires a value that is defined by the ThreadPriority enumeration. The levels defined are Highest, AboveNormal, Normal, BelowNormal, and Lowest.

> Be careful when giving a thread a higher priority, because this may decrease the chance for other threads to run. You can change the priority for a short time if necessary.

## Controlling Threads

The thread is created by invoking the Start() method of a Thread object. However, after invoking the Start() method, the new thread is still not in the Running state, but in the Unstarted state. The thread changes to the Running state as soon as the operating system thread scheduler selects the thread to run. You can read the current state of a thread by reading the property ThreadState.

With the Thread.Sleep() method, a thread goes into the WaitSleepJoin state and waits until it is woken up again after the time span defined with the Sleep() method has elapsed.

To stop another thread, you can invoke the method Thread.Abort(). When this method is called, an exception of type ThreadAbortException is thrown in the thread that receives the abort. With a handler to catch this exception, the thread can do some cleanup before it ends. The thread also has a chance to continue running after receiving the ThreadAbortException as a result of invoking Thread.ResetAbort(). The state of the thread receiving the abort request changes from AbortRequested to Aborted state if the thread does not reset the abort.

If you need to wait for a thread to end, you can invoke the Thread.Join() method. Thread.Join() blocks the current thread and sets it to the WaitSleepJoin state until the thread that is joined is completed.

## THREAD POOLS

Creating threads takes time. When you have different short tasks to do, you can create a number of threads in advance and send requests as they should be done. It would be nice if this number increased as more threads were needed and decreased as needed to release resources.

There is no need to create such a list on your own. The list is managed by the ThreadPool class. This class increases and decreases the number of threads in the pool as they are needed, up to the maximum number of threads. The maximum number of threads in a pool is configurable. With a dual-core CPU, the default number is set to 1,023 worker threads and 1,000 I/O threads. You can specify the minimum number of threads that should be started immediately when the pool is created and the maximum number of threads that are available in the pool. If there are more jobs to process, and the maximum number of threads in the pool has already been reached, the newest jobs are queued and must wait for a thread to complete its work.

The following sample application first reads the maximum number of worker and I/O threads and writes this information to the console. Then, in a for loop, the method JobForThread() is assigned to a thread from the thread pool by invoking the method ThreadPool.QueueUserWorkItem() and passing a delegate of type WaitCallback. The thread pool receives this request and selects one of the threads from the pool to invoke the method. If the pool is not already running, the pool is created and the first thread is started. If the pool is already running and one thread is free to do the task, the job is forwarded to that thread.

```
using System;
using System.Threading;

namespace Wrox.ProCSharp.Threading
{
    class Program
    {
        static void Main()
        {
            int nWorkerThreads;
            int nCompletionPortThreads;
            ThreadPool.GetMaxThreads(out nWorkerThreads, out nCompletionPortThreads);
            Console.WriteLine("Max worker threads: {0}, " +
                "I/O completion threads: {1}",
                nWorkerThreads, nCompletionPortThreads);

            for (int i = 0; i < 5; i++)
            {
                ThreadPool.QueueUserWorkItem(new WaitCallback(JobForAThread));
                Thread.Sleep(3000);
            }
        }

        static void JobForAThread(object state)
        {
            for (int i = 0; i < 3; i++)
            {
                Console.WriteLine("loop {0}, running inside pooled thread {1}", i, Thread.CurrentThread.ManagedThreadId);
                Thread.Sleep(50);
            }
        }
    }
}
```

code snippet ThreadPoolSamples/Program.cs

When you run the application, you can see that 50 worker threads are possible with the current settings. The five jobs are processed by just two pooled threads. Your experience may be different, and you can also change the sleep time with the job and the number of jobs to process to get very different results.

```
Max worker threads: 1023, I/O completion threads: 1000
loop 0, running inside pooled thread 4
loop 0, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 2, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 3
loop 2, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 4
loop 0, running inside pooled thread 3
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 4
```

Thread pools are very easy to use. However, there are some restrictions:

- All thread pools are background threads. If all foreground threads of a process are finished, all background threads are stopped. You cannot change a pooled thread to a foreground thread.
- You cannot set the priority or name of a pooled thread.
