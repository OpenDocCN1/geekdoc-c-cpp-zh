```
using System;

class ExampleClass
{
    static void Main()
    {
        Console.WriteLine("Hello, world!");
    }
}
```

C# is type safe. It puts more emphasis on type safety than C++. The only implicit conversions by default are those that are considered safe (such as widening of integers). This is enforced by the C# compiler and even at run-time. C# has an intrinsic type for Booleans (the System.Boolean type), and there are no implicit conversions between Booleans and integers, or between enumeration members and integers (except for literal 0). Any user-defined conversion must be marked as explicit or implicit.

Multiple inheritance is not supported by the language. A class can have only one base class but is allowed to implement any number of interfaces. This was a design decision by the language's lead architect to avoid complication, avoid dependency hell, and simplify architectural requirements throughout the CLI.

# Memory Management

The C# language has the new operator to allocate type instances from the memory. However, it does not have any statement, function, or operator to explicitly free the allocated managed memory. Instead, it is automatically garbage-collected. Garbage collection addresses memory leaks by freeing the programmer of responsibility for releasing memory that is no longer needed. It is a non-deterministic mechanism.

The CLR supports deterministic finalization with the dispose pattern (IDisposable behavior). C# leverages on this CLR feature with its using statement, as shown here:

```
public class ExampleApp
{
    public static void Main()
    {
        using(FileStream fs = new FileStream("log.txt"))
        using(StreamWriter log = new StreamWriter(fs))
            log.WriteLine("This is a log entry.");
    }
}
```

C# does not allow directly using pointers. However, reference types physically use pointers as their implementation, and you can use them only for referencing the objects behind them. No pointer arithmetic is available.

In C#, memory address pointers can only be used within blocks specifically marked as unsafe, and programs with unsafe code need appropriate permissions to run. Most object access is done through