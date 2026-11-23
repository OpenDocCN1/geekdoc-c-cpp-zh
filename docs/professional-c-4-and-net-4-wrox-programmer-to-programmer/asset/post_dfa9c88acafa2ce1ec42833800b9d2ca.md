
occur more often than with a single-core CPU. The problem will occur with a single-core CPU because thread scheduling is preemptive, but not that often.

Figure 20-1 shows an assertion of the program, where the race condition occurred after 75,069 loops. You can start the application multiple times, and you will always get different results.

You can avoid the problem by locking the shared object. You can do this inside the thread by locking the variable state, which is shared among the threads, with the lock statement as shown. Only one thread can be inside the lock block for the state object. Because this object is shared among all threads, a thread must wait at the lock if another thread has the lock for state. As soon as the lock is accepted, the thread owns the lock and gives it up with the end of the lock block. If every thread changing the object referenced with the state variable is using a lock, the race condition no longer occurs.

![](img/70ec1e507fa16a933b9a183760a019c9_573_0.png)

## FIGURE 20-1

```csharp
public class SampleTask
{
    public void RaceCondition(object o)
    {
        Trace.Assert(o is StateObject, "o must be of type StateObject");
        StateObject state = o as StateObject;

        int i = 0;
        while (true)
        {
            lock (state) // no race condition with this lock
            {
                state.ChangeState(i++);
            }
        }
    }
}
```

code snippet ThreadingIssues/SampleTask.cs

Instead of performing the lock when using the shared object, you can make the shared object thread-safe. Here, the ChangeState() method contains a lock statement. Because you cannot lock the state variable itself (only reference types can be used for a lock), the variable sync of type object is defined and used with the lock statement. If a lock is done using the same synchronization object every time the value state is changed, race conditions no longer happen.

```csharp
public class StateObject
{
    private int state = 5;
    private object sync = new object();

    public void ChangeState(int loop)
    {
        lock (sync)
        {
            if (state == 5)
            {
                state++;
                Trace.Assert(state == 6, "Race condition occurred after " + loop + " loops");
            }
            state = 5;
        }
    }
}
```

code snippet ThreadingIssues/SampleTask.cs

## Deadlock

Too much locking can get you in trouble as well. In a deadlock, at least two threads halt and wait for each other to release a lock. As both threads wait for each other, a deadlock occurs and the threads wait endlessly.

To demonstrate deadlocks, two objects of type StateObject are instantiated and passed with the constructor of the SampleTask class. Two tasks are created: one task running the method Deadlock1() and the other task running the method Deadlock2() :

```csharp
var state1 = new StateObject();
var state2 = new StateObject();
new Task(new SampleTask(state1, state2).Deadlock1).Start();
new Task(new SampleTask(state1, state2).Deadlock2).Start();
```

code snippet ThreadingIssues/Program.cs

The methods Deadlock1() and Deadlock2() now change the state of two objects: s1 and s2. That's why two locks are generated. The method Deadlock1() first does a lock for s1 and next for s2. The method Deadlock2() first does a lock for s2 and then for s1. Now, it may happen from time to time that the lock for s1 in Deadlock1() is resolved. Next, a thread switch occurs, and Deadlock2() starts to run and gets the lock for s2. The second thread now waits for the lock of s1. Because it needs to wait, the thread scheduler schedules the first thread again, which now waits for s2. Both threads now wait and don't release the lock as long as the lock block is not ended. This is a typical deadlock.

```csharp
public class SampleThread
{
    public SampleThread(StateObject s1, StateObject s2)
    {
        this.s1 = s1;
        this.s2 = s2;
    }
    private StateObject s1;
    private StateObject s2;
    public void Deadlock1()
    {
        int i = 0;
        while (true)
        {
            lock (s1)
            {
                lock (s2)
                {
                    s1.ChangeState(i);
                    s2.ChangeState(i++);
                    Console.WriteLine("still running, {0}", i);
                }
            }
        }
    }
    public void Deadlock2()
    {
        int i = 0;
        while (true)
        {
            lock (s2)
            {
                lock (s1)
                {
                    s1.ChangeState(i);
                    s2.ChangeState(i++);
                    Console.WriteLine("still running, {0}", i);
                }
            }
        }
    }
}
```

As a result, the program will run a number of loops and will soon be unresponsive. The message still running is just written a few times to the console. Again, how soon the problem happens depends on your system configuration, and the result will differ from time to time.

With Visual Studio 2010, you can run the program in debug mode, click the Break All button, and open the Parallel Tasks window (see Figure 20-2). Here, you can see that the threads are in the status Waiting-Deadlocked.

![](img/70ec1e507fa16a933b9a183760a019c9_575_0.png)

The problem of deadlocks is not always as obvious as it is here. One thread locks s1 and then s2; the other thread locks s2 and then s1. You just need to change the order so that both threads perform the locks in the same order. However, the locks might be hidden deeply inside a method. You can prevent this problem by designing a good lock order from the beginning in the architecture of the application, and also by defining timeouts for the locks, which we show in the next section.

## SYNCHRONIZATION

It is best to avoid synchronization issues by not sharing data between threads. Of course, this is not always possible. If data sharing is necessary, you must use synchronization techniques so that only one thread at a time accesses and changes shared state. Remember the synchronization issues with race conditions and deadlocks. If you don’t pay attention to these issues, the reason for problems in applications is hard to find because threading issues occur only from time to time.

This section discusses synchronization technologies that you can use with multiple threads:

- lock statement
- Interlocked class
- Monitor class
- SpinLock struct
- WaitHandle class
- Mutex class
- Semaphore class
- Event classes
- Barrier class
- ReaderWriterLockSlim class

lock, Interlocked, and Monitor can be used for synchronization within a process. The classes Mutex, Event, SemaphoreSlim, and ReaderWriterLockSlim also offer synchronization among threads of multiple processes.

## lock Statement and Thread Safety

C# has its own keyword for the synchronization of multiple threads: the lock statement. The lock statement is an easy way to hold for a lock and release it.

Before adding lock statements, let's go into another race condition. The class SharedState demonstrates using shared state between threads and keeps an integer value:

```csharp
public class SharedState
{
    public int State { get; set; }
}
```

The class Job contains the method DoTheJob(), which is the entry point for a new task. With the implementation, the State of SharedState is incremented 50,000 times. The variable sharedState is initialized in the constructor of this class.

```csharp
public class Job
{
    SharedState sharedState;
    public Job(SharedState sharedState)
    {
        this.sharedState = sharedState;
    }
    public void DoTheJob()
    {
        for (int i = 0; i < 50000; i++)
        {
            sharedState.State += 1;
        }
    }
}
```

In the Main() method, a SharedState object is created and passed to the constructor of 20 task objects. All tasks are started. After starting the tasks, the Main() method does another loop to wait until every one of the 20 tasks is completed. After the tasks are completed, the summarized value of the shared state is written to the console. Having 50,000 loops and 20 tasks, a value of 1,000,000 could be expected. Often, however, this is not the case.

```csharp
class Program
{
    static void Main()
    {
        int numTasks = 20;
        var state = new SharedState();
        var tasks = new Task[numTasks];

        for (int i = 0; i < numTasks; i++)
        {
            tasks[i] = new Task(new Job(state).DoTheJob);
            tasks[i].Start();
        }

        for (int i = 0; i < numTasks; i++)
        {
            tasks[i].Wait();
        }

        Console.WriteLine("summarized {0}", state.State);
    }
}
```

code snippet SynchronizationSamples/Program.cs

Results received from multiple runs of the application are as shown here:

- summarized 765895
- summarized 776131
- summarized 774400
- summarized 871286

The behavior is different every time, but none of the results are correct. You get big differences between debug and release builds, and according to the types of CPUs that you are using. If you change the loop count for smaller values, you will get correct values many times — but not every time. The application is small enough to see the problem easily; the reason for such a problem can be hard to find in a large application.

You must add synchronization to this program. This can be done with the lock keyword.

The object's being defined with the lock statement means that you wait to get the lock for the specified object. You can pass only a reference type. Locking a value type would just lock a copy, and this wouldn't make any sense. Anyway, the C# compiler provides an error if value types are used with the lock statement. As soon as the lock is granted — only one thread gets the lock — the block of the lock statement can run. After the lock has been executed block, the lock for the object is released, and another thread waiting for the lock can be granted access to it.

```csharp
lock (obj)
{
    // synchronized region
}
```

To lock static members, you can place the lock on the type object:

```csharp
lock (typeof(StaticClass))
{
}
```

You can make the instance members of a class thread-safe by using the lock keyword. This way, only one thread at a time can access the methods DoThis() and DoThat() for the same instance.

```csharp
public class Demo
{
    public void DoThis()
    {
```
