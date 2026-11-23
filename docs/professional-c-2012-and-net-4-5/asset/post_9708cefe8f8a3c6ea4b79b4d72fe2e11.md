
With the Main method, a Barrier instance is created. In the constructor, you can specify the number of participants. In the example, this number is 3 (numberTasks + 1) because there are two created tasks, and the Main method itself is a participant as well. Using Task.Run, two tasks are created to fork the iteration through the collection into two parts. After starting the tasks, using SignalAndWait, the main method signals its completion and waits until all remaining participants either signal their completion or remove themselves as participants from the barrier. As soon as all participants are ready, the results from the tasks are zipped together with the Zip extension method:

```
static void Main()
{
    const int numberTasks = 2;
    const int partitionSize = 100000;
    var data = new List<string>(FillData(partitionSize * numberTasks));
    var barrier = new Barrier(numberTasks + 1);
    var tasks = new Task<int>[numberTasks];
    for (int i = 0; i < numberTasks; i++)
    {
        int jobNumber = i;
        tasks[i] = Task.Run(() => CalculationInTask(jobNumber, partitionSize,
        barrier, data));
    }
    barrier.SignalAndWait();
    var resultCollection = tasks[0].Result.Zip(tasks[1].Result, (c1, c2) =>
    {
        return c1 + c2;
    });
    char ch = 'a';
    int sum = 0;
    foreach (var x in resultCollection)
    {
        Console.WriteLine("{0}, count: {1}", ch++, x);
        sum += x;
    }
    Console.WriteLine("main finished {0}", sum);
    Console.WriteLine("remaining {0}", barrier.ParticipantsRemaining);
}
```

## ReaderWriterLockSlim

In order for a locking mechanism to allow multiple readers, but only one writer, for a resource, the class ReaderWriterLockSlim can be used. This class offers a locking functionality whereby multiple readers can access the resource if no writer locked it, and only a single writer can lock the resource.

The ReaderWriterLockSlim class has properties to acquire a read lock that are blocking and nonblocking, such as EnterReadLock and TryEnterReadLock, and to acquire a write lock with EnterWriteLock and TryEnterWriteLock. If a task reads first and writes afterward, it can acquire an upgradable read lock with EnterUpgradableReadLock or TryEnterUpgradableReadLock. With this lock, the write lock can be acquired without releasing the read lock.

Several properties of this class offer information about the held locks, such as CurrentReadCount, WaitingReadCount, WaitingUpgradeableReadCount, and WaitingWriteCount.

The following example creates a collection containing six items and a ReaderWriterLockSlim object. The method ReaderMethod acquires a read lock to read all items of the list and write them to the console. The method WriterMethod tries to acquire a write lock to change all values of the collection. In the Main method, six threads are started that invoke either the method ReaderMethod or the method WriterMethod (code file ReaderWriterSample/Program.cs):

```
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Wrox.ProCSharp.Threading
{
   class Program
   {
      private static List<int> items = new List<int>() { 0, 1, 2, 3, 4, 5 };
      private static ReaderWriterLockSlim rwl =
         new ReaderWriterLockSlim(LockRecursionPolicy.SupportsRecursion);

      static void ReaderMethod(object reader)
      {
         try
         {
            rwl.EnterReadLock();

            for (int i = 0; i < items.Count; i++)
            {
               Console.WriteLine("reader {0}, loop: {1}, item: {2}",
                  reader, i, items[i]);
               Thread.Sleep(40);
            }
         }
         finally
         {
            rwl.ExitReadLock();
         }
      }

      static void WriterMethod(object writer)
      {
         try
         {
            while (!rwl.TryEnterWriteLock(50))
            {
               Console.WriteLine("Writer {0} waiting for the write lock",
                  writer);
               Console.WriteLine("current reader count: {0}",
                  rwl.CurrentReadCount);
            }

            Console.WriteLine("{0} acquired the lock, writer",
               writer);
            for (int i = 0; i < items.Count; i++)
            {
               items[i]++;
               Thread.Sleep(50);
            }
            Console.WriteLine("Writer {0} finished", writer);
         }
         finally
         {
            rwl.ExitWriteLock();
         }
      }

      static void Main()
      {
          var taskFactory = new TaskFactory(TaskCreationOptions.LongRunning,
          TaskContinuationOptions.None);
          var tasks = new Task[6];
          tasks[0] = taskFactory.StartNew(WriterMethod, 1);
          tasks[1] = taskFactory.StartNew(ReaderMethod, 1);
          tasks[2] = taskFactory.StartNew(ReaderMethod, 2);
          tasks[3] = taskFactory.StartNew(ReaderMethod, 3);
          tasks[4] = taskFactory.StartNew(ReaderMethod, 4);
          tasks[5] = taskFactory.StartNew(ReaderMethod, 4);
          for (int i = 0; i < 6; i++)
          tasks[i].Wait();
      }
   }
}
```

Running the application, the following shows that the first writer gets the lock first. The second writer and all readers need to wait. Next, the readers can work concurrently, while the second writer still waits for the resource:

```
Writer 1 acquired the lock
Writer 2 waiting for the write lock
current reader count: 0
Writer 2 waiting for the write lock
current reader count: 0
Writer 2 waiting for the write lock
current reader count: 0
Writer 1 finished
reader 1, loop: 0, item: 1
reader 4, loop: 0, item: 1
Writer 2 waiting for the write lock
current reader count: 4
reader 2, loop: 0, item: 1
reader 3, loop: 0, item: 1
reader 4, loop: 1, item: 2
reader 1, loop: 1, item: 2
reader 3, loop: 1, item: 2
reader 2, loop: 1, item: 2
Writer 2 waiting for the write lock
current reader count: 4
reader 4, loop: 2, item: 3
reader 1, loop: 2, item: 3
reader 3, loop: 2, item: 3
reader 2, loop: 2, item: 3
Writer 2 waiting for the write lock
current reader count: 4
reader 4, loop: 3, item: 4
reader 2, loop: 3, item: 4
reader 3, loop: 3, item: 4
reader 1, loop: 3, item: 4
reader 4, loop: 4, item: 5
reader 2, loop: 4, item: 5
reader 3, loop: 4, item: 5
Writer 2 waiting for the write lock
current reader count: 4
reader 2, loop: 4, item: 5
reader 3, loop: 4, item: 5
reader 4, loop: 5, item: 6
reader 1, loop: 5, item: 6
reader 2, loop: 5, item: 6
reader 3, loop: 5, item: 6
Writer 2 waiting for the write lock
current reader count: 4
Writer 2 acquired the lock
Writer 2 finished
```

## TIMERS

The .NET Framework offers several Timer classes that can be used to invoke a method after a given time interval. The following table lists the Timer classes and their namespaces, as well as their functionality:

| NAMESPACE | DESCRIPTION |
| :--- | :--- |
| System.Threading | The Timer class from the System.Threading namespace offers core functionality. In the constructor, you can pass a delegate that should be invoked at the time interval specified. |
| System.Timers | The Timer class from the System.Timers namespace is a component, because it derives from the Component base class. Therefore, you can drag-and-drop it from the toolbox to the design surface of a server application such as a Windows service. This Timer class uses System.Threading.Timer. But provides an event-based mechanism instead of a delegate. |
| System.Windows.Forms | With the Timer classes from the namespaces System.Threading and System.Timers, the callback or event methods are invoked from a different thread than the calling thread. Windows Forms controls are bound to the creator thread. Calling back into this thread is done by the Timer class from the System.Windows.Forms namespace. |
| System.Web.UI | The Timer from this namespace is an AJAX Extension that can be used with web pages. |
| System.Windows.Threading | The DispatcherTimer class from the System.Windows.Threading namespace is used by WPF applications. DispatcherTimer runs on the UI thread. |

Using the System.Threading.Timer class, you can pass the method to be invoked as the first parameter in the constructor. This method must fulfill the requirements of the TimerCallback delegate, which defines a void return type and an object parameter. With the second parameter, you can pass any object, which is then received with the object argument in the callback method. For example, you can pass an Event object to signal the caller. The third parameter specifies the time span during which the callback should be invoked the first time. With the last parameter, you specify the repeating interval for the callback. If the timer should fire only once, set the fourth parameter to the value -1.

If the time interval should be changed after creating the Timer object, you can pass new values with the Change method (code file TimerSample/Program.cs):

```
private static void ThreadingTimer()
{
    var t1 = new System.Threading.Timer(TimeAction, null,
        TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(3));
    Thread.Sleep(15000);
    t1.Dispose();
}
```
