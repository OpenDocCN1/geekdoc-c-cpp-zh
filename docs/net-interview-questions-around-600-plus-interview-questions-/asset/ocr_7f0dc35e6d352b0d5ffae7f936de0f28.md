![](bbox=[0.196, 0.083, 0.865, 0.439])

Figure : 3.1 Debug thread window

# (A) What is Thread.Join() in threading?

There are two versions of Thread.Join :

+   - Thread.Join().
+   - Thread.Join(Integer).

The Thread.join(Integer) this returns a Boolean value.

The Thread.join method is useful for determining if a thread has completed before starting another task. The Joint method waits a specified amount of time for a thread to end. If the thread ends before the time-out, Join returns true; otherwise it returns False. Once you call Join, the calling procedure stops and waits for the thread to signal that it is done.

Example you have “Thread1” and “Thread2” and while executing “Thread1” you call “Thread2.Join()”.So “Thread1” will wait until “Thread2” has completed its execution and the again invoke “Thread1”.

Thread.Join(Integer) ensures that threads do not wait for a long time. If it exceeds a specific time which is provided in integer the waiting thread will start.

# (A) What are Daemon threads and how can a thread be created as Daemon?

Daemon thread’s run in background and stop automatically when nothing is running program. Example of a Daemon thread is “Garbage collector”. Garbage collector runs until some .NET code is running or else its idle.

You can make a thread Daemon by

```
Thread.Isbackground=true
```