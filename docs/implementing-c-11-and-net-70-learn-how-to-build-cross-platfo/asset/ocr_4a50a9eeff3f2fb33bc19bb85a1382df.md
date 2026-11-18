TimeOnly object is {timeOnly} with {timeOnly.Microsecond } microseconds and {timeOnly.Nanosecond } nanoseconds.
"""";

+   7. As you may have noticed, the TimeOnly object is very similar to DateTime, but it does not have the date part in it.

+   8. And finally, we will add the following code to demonstrate the new API of the TimeOffset data type:

```
var timeSpan = new TimeSpan(19, 3, 40, 20, 30, 30);
Console.WriteLine(""""
TimeSpan object is {timeSpan} with {timeSpan.Microseconds } microseconds and {timeSpan.Nanoseconds } nanoseconds.
Ticks per microsecond: {TimeSpan.TicksPerMicrosecond}.
Nanoseconds per tick: {TimeSpan.NanosecondsPerTick}.
"""");
```

As you may have noticed, this data type has some additional constant static fields, namely TicksPerMicrosecond and NanosecondsPerTick.

+   9. And now, to see our code in action, we can replace the content of the Program.cs file inside the project folder with the following:

```
using CorelibraryImprovements;
```

```
Console.WriteLine("Demonstrating time-related data type improvements.");
TimeDataTypeImprovements.DemoNewTimeFeatures();
```

And if we now run the application, the output of it is expected to look similar to what is displayed in figure 3.1:

![](bbox=[0.24, 0.71, 0.75, 0.84])

Figure 3.1: Demonstration of new time-related APIs