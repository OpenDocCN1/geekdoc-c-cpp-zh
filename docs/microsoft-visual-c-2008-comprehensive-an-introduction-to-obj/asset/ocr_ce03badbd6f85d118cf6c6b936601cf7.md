# To write a program that uses a method to swap two values:

+   1. Open your editor and begin the SwapProgram as follows:

```
using System;
public class SwapProgram
{
    public static void Main()
    {
```

+   2. Declare two integers and display their values. Call the Swap() method and pass in the addresses of the two variables to swap. Because the parameters already have assigned values, and because you want to alter those values in Main(), you can use reference parameters. After the method call, display the two values again. Add the closing curly brace for the Main() method.

```
int first = 34, second = 712;
Console.Write("Before swap first is {0}", first);
Console.WriteLine(" and second is {0}", second);
Swap(ref first, ref second);
Console.Write("After swap first is {0}", first);
Console.WriteLine(" and second is {0}", second);
}
```

+   3. Create the Swap() method as shown. You can swap two values by storing the first value in a temporary variable, then assigning the second value to the first variable. At this point, both variables hold the value originally held by the second variable. When you assign the temporary variable's value to the second variable, the two values are reversed.

```
public static void Swap(ref int one, ref int two)
{
    int temp;
    temp = one;
    one = two;
    two = temp;
}
```

+   4. Add the closing curly brace for the class. Save the file as SwapProgram.cs. Compile and execute the program. Figure 6-38 shows the output.

![](bbox=[0.2, 0.75, 0.65, 0.88])

Figure 6-38 Output of SwapProgram program