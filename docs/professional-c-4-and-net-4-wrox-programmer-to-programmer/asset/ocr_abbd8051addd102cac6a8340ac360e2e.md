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

Main thread ending now.
Thread MyNewThread started
Thread MyNewThread completed

If you change the IsBackground property used to start the new thread to true, the result shown at the console is different. You can have the same result as shown here — the start message of the new thread is shown but never the end message. You might not see the start message either, if the thread was prematurely ended before it had a chance to kick off.

Main thread ending now.
Thread MyNewThread started

Background threads are very useful for background tasks. For example, when you close the Word application, it doesn't make sense for the spell checker to keep its process running. The spell checker thread can be killed when the application is closed. However, the thread organizing the Outlook message store should remain active until it is finished, even if Outlook is closed.

# Thread Priority

You have learned that the operating system schedules threads. You have had a chance to influence the scheduling by assigning a priority to the thread.

Before changing the priority, you must understand the thread scheduler. The operating system schedules threads based on a priority, and the thread with the highest priority is scheduled to run in the CPU. A thread stops running and gives up the CPU if it waits for a resource. There are several reasons why a thread must wait; for example, in response to a sleep instruction, while waiting for disk I/O to complete, while waiting for a network packet to arrive, and so on. If the thread does not give up the CPU on its own, it is preempted by the thread scheduler. If a thread does have a time quantum, it can use the CPU continuously. If there are multiple threads running with the same priority waiting to get the CPU, the thread scheduler uses a round-robin scheduling principle to give the CPU to one thread after another. If a thread is preempted, it goes last to the queue.