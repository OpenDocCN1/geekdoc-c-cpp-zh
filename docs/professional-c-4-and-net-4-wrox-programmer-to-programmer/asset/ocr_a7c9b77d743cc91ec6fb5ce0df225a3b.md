```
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
                Console.WriteLine("still running, {0}*, i);
            }
        }
    }
}
```

As a result, the program will run a number of loops and will soon be unresponsive. The message still running is just written a few times to the console. Again, how soon the problem happens depends on your system configuration, and the result will differ from time to time.

With Visual Studio 2010, you can run the program in debug mode, click the Break All button, and open the Parallel Tasks window (see Figure 20-2). Here, you can see that the threads are in the status Waiting-Deadlocked.

![](bbox=[0.1, 0.51, 0.75, 0.63])

The problem of deadlocks is not always as obvious as it is here. One thread locks s1 and then s2; the other thread locks s2 and then s1. You just need to change the order so that both threads perform the locks in the same order. However, the locks might be hidden deeply inside a method. You can prevent this problem by designing a good lock order from the beginning in the architecture of the application, and also by defining timeouts for the locks, which we show in the next section.

# SYNCHRONIZATION

It is best to avoid synchronization issues by not sharing data between threads. Of course, this is not always possible. If data sharing is necessary, you must use synchronization techniques so that only one thread at a time accesses and changes shared state. Remember the synchronization issues with race conditions and deadlocks. If you don’t pay attention to these issues, the reason for problems in applications is hard to find because threading issues occur only from time to time.

This section discusses synchronization technologies that you can use with multiple threads:

+   - lock statement
+   - Interlocked class