+   **TWO TRUTHS AND A LIE: UNDERSTANDING THREAD PROPERTIES**
+   
+   1. The Thread property CurrentThread makes a Thread become the currently running Thread.
+   2. The Thread property IsAlive returns true or false, indicating whether the Thread is alive.
+   3. The Thread property Name allows you to assign a name to a Thread.
+   
+   The false statement is #1. The Thread property CurrentThread gets the currently running Thread.

# WORKING WITH THE LIMITATIONS OF PARAMETERLESS THREADSTART DELEGATES

In Figures 15-8 and 15-10, the methods LoopFore() and LoopBack() are very similar. The only differences are in the number of repetitions in each loop and the description displayed in each WriteLine() statement. It would be convenient to write a single method that accepts the repetition value and the name of the currently executing thread to a single method, but a ThreadStart delegate method must be parameterless. You can solve this problem by encapsulating the ThreadStart method in its own class.

For example, Figure 15-12 shows an application in which a nonstatic class named ThreadTest is created. The class contains fields that can hold the name of a Thread and a number of loop repetitions. The class constructor accepts values for both of these and assigns them to the fields. In the Main() method, two instances of this class are created, and then each Thread is instantiated using one of the two ThreadTest object's Loop() methods. The result is identical to the output shown in Figure 15-11 because each Thread uses its own version of the Loop() method as its ThreadStart delegate.

```
using System;
using System.Threading;
class TestBackgroundThread3
{
    public static void Main()
    {
        ThreadTest foreTest = new ThreadTest("Foreground", 5);
        ThreadTest backTest = new ThreadTest("Background", 100);
        Thread foregroundThread = new Thread(foreTest.Loop);
        Thread backgroundThread = new Thread(backTest.Loop);
        backgroundThread.IsBackground = true;
        foregroundThread.Start();
        backgroundThread.Start();
    }
}
```

Figure 15-12 The TestBackgroundThread3 class (continued)