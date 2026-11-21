![](bbox=[0.31, 0.075, 0.79, 0.23])

# Figure 11-11 Output of TwoErrors program

If you reverse the two statements within the try block in the TwoErrors program, the process changes. If you use the try block in Figure 11-12, division by zero does not take place because the invalid array access throws an Exception first.

```
using System;
public class TwoErrors2
{
    public static void Main()
    {
        int num = 13, denom = 0, result;
        int[] array = {22, 33, 44};
        try
        {
            result = array[num];
            result = num / denom;
        }
        catch(DivideByZeroException error)
        {
            Console.WriteLine("In first catch block: ");
            Console.WriteLine(error.Message);
        }
        catch (IndexOutOfRangeException error)
        {
            Console.WriteLine("In second catch block: ");
            Console.WriteLine(error.Message);
        }
    }
}
```

# Figure 11-12 The TwoErrors2 program

The first statement within the try block in Figure 11-12 attempts to access element 13 of a three-element array, so the program throws an IndexOutOfRangeException. The try block is abandoned, and the first catch block is examined and found unsuitable because the Exception is of the wrong type—it is not a DivideByZeroException