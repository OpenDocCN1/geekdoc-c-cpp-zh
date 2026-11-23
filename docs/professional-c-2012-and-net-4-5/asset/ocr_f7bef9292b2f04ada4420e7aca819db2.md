```
```csharp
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
```
```

As a result, the program will run a number of loops and soon become unresponsive. The message “still running” is just written a few times to the console. Again, how soon the problem occurs depends on your system configuration, and the result will vary.

With Visual Studio 2012, you can run the program in debug mode, click the Break All button, and open the Parallel Tasks window (see Figure 21-2). Here, you can see that the threads have the status Deadlock.

![](bbox=[0.13, 0.69, 0.75, 0.81])

# FIGURE 21-2

A deadlock problem is not always as obvious as it is here. One thread locks s1 and then s2; the other thread locks s2 and then s1. In this case, you just need to change the order so that both threads perform the locks in the same order. However, the locks might be hidden deeply inside a method. You can prevent the problem by designing a good lock order in the initial architecture of the application, and by defining timeouts for the locks, as demonstrated in the next section.