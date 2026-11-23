The Main method of the program defines arrays of four ManualResetEventSlim objects and four Calculator objects. Every calculator is initialized in the constructor with a ManualResetEventSlim object, so every task gets its own event object to signal when it is completed. Now, the Task class is used to enable different tasks to run the calculation (code file EventSample/Program.cs):

```
class Program
{
    static void Main()
    {
        const int taskCount = 4;
        var mVents = new ManualResetEventSlim[taskCount];
        var waitHandles = new WaitHandle[taskCount];
        var calcs = new Calculator[taskCount];
        for (int i = 0; i < taskCount; i++)
        {
            mVents[i] = new ManualResetEventSlim(false);
            waitHandles[i] = mVents[i].WaitHandle;
            calcs[i] = new Calculator(mVents[i]);
            Task.Run(() => calcs[i].Calculation(i + 1, i + 3));
        }
        //...
    }
}
```

The WaitHandle class is now used to wait for any one of the events in the array. WaitAny waits until any one of the events is signaled. In contrast to ManualResetEvent, ManualResetEventSlim does not derive from WaitHandle. That's why a separate collection of WaitHandle objects is kept, which is filled from the WaitHandle property of the ManualResetEventSlim class. WaitAny returns an index value that provides information about the event that was signaled. The returned value matches the index of the WaitHandle array that is passed to WaitAny. Using this index, information from the signaled event can be read:

```
for (int i = 0; i < taskCount; i++)
{
    int index = WaitHandle.WaitAny(waitHandles);
    if (index == WaitHandle.WaitTimeout)
    {
        Console.WriteLine("Timeout!");
    }
    else
    {
        mVents[index].Reset();
        Console.WriteLine("*finished task for {index}, result: {calcs[index].Result}");
    }
}
```

When starting the application, you can see the tasks doing the calculation and setting the event to inform the main thread that it can read the result. At random times, depending on whether the build is a debug or release build and on your hardware, you might see different orders and a different number of tasks performing calls:

+   Task 4 starts calculation
+   Task 5 starts calculation
+   Task 6 starts calculation
+   Task 7 starts calculation
+   Task 8 starts calculation
+   finished task for 3, result: 10
+   Task 4 is ready
+   finished task for 0, result: 4
+   Task 6 is ready
+   finished task for 1, result: 6
+   Task 5 is ready
+   finished task for 2, result: 8