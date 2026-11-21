```
public static void LoopFore()
{
    for(int x = 0; x < 5; ++x)
    {
        Console.WriteLine("Foreground count: {0}", x);
        Thread.Sleep(300);
    }
    Console.WriteLine("Foreground loop finished.");
}

public static void LoopBack()
{
    for(int x = 0; x < 5; ++x)
    {
        Console.WriteLine("Background count: {0}", x);
        Thread.Sleep(300);
    }
    Console.WriteLine("Background loop finished.");
}
```

Figure 15-8 (continued)

![](bbox=[0.203, 0.46, 0.745, 0.745])

Figure 15-9 Output of the TestBackgroundThread program

The application in Figure 15-10 contains only two small changes from the one in Figure 15-8:

+   » The class name is changed to TestBackgroundThread2.

+   » The number of loops in the LoopBack() method (the delegate to the backgroundThread object) is increased.