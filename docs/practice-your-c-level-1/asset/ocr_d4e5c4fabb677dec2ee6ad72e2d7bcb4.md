```
{
    Console.WriteLine("I caught the exception!");
}
Console.WriteLine("After the array index access violation\n");
Console.ReadKey();
}
```

```
using System;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        try
        {
            iArray[arrayIndex] = 1500;
        }
        catch (System.IndexOutOfRangeException)
        {
            Console.WriteLine("I caught the exception!");
        }
        finally
        {
            Console.WriteLine("Finally block:Code ran at {0} ", DateTime.Now);
            Console.WriteLine("After the array index access violation\n");
            Console.ReadKey();
        }
    }
}
```

Note: You can modify the array index to bring it within bounds and rerun the code to confirm that indeed the finally block is run whether or not the try/catch block was invoked.

# 19. Deliberately throwing an exception

Write a program which divides a given float value by another (hardcode the values for testing). Throw the exception ApplicationException when the divisor is divisible by 2. Also ensure that you catch the built-in DivideByZeroException exception.

The catch block for the ApplicationException should print out the message “Divisor divisible by 2 exception.”

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 10, b = 2;
            float c;
            try
            {
                if ((b % 2) == 0)
                {
                    throw new ApplicationException("Divisor divisible by 2 exception");
                }
                c = a / b;
                Console.WriteLine(c);
            }
            catch (ApplicationException e)
            {
                Console.WriteLine(e.Message);
            }
        }
    }
}
```