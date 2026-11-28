below `thread.Start();`: Both threads will run in parallel. The scheduler will let each thread run for a while, juggling them and the threads in other processes.

A complete multi-threaded program may look like this:

```
Thread thread = new Thread(CountTo100);
thread.Start();
Console.WriteLine("Main Thread Done");
```

```
void CountTo100()
{
    for (int index = 0; index < 100; index++)
        Console.WriteLine(index + 1);
}
```

Both threads write stuff in the console window, but you cannot predict how the scheduler will run them. The text “Main Thread Done” could appear before all the numbers, after all the numbers, or somewhere in the middle. I just ran it once and got the following:

```
1
2
3
Main Thread Done
4
...
```

Rerunning it produces a different order.

One thread can wait for another to finish before proceeding using **Thread’s Join** method. For example, the following makes two threads that count to 100 and waits for both to finish:

```
Thread thread1 = new Thread(CountTo100);
thread1.Start();
Thread thread2 = new Thread(CountTo100);
thread2.Start();
```

```
thread1.Join();
thread2.Join();
Console.WriteLine("Main Thread Done");
```

Repeatedly running this code and viewing its output can be extremely helpful for understanding how threads are scheduled. It’s not just a back-and-forth. Each thread gets a chunk of time in (seemingly) unpredictable lengths. One thread will display the first 13 numbers, and then the second gets to 22, then the first gets up to 18, and so on.

You will not see “Main Thread Done” in the middle of the numbers this time because the main thread will not reach that line until both counting threads finish.

You cannot directly task a thread with additional methods to run, but you could design a system where tasks are placed in a list somewhere, and the thread runs indefinitely, checking to see if new jobs have appeared for it to run. Once a thread finishes, it is over. You would just make a new thread for any other work.

# Sharing Data with a Thread

Our first pass with threads did not allow them to share any data. The method the thread ran had no parameters and a `void` return type. Alternatively, we can use a single `object`-typed