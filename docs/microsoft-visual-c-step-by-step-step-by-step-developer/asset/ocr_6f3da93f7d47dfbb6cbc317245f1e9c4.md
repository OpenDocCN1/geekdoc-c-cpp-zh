```
{
    throw new ArgumentException("Value cannot be converted to base " +
        baseToConvert.ToString());
}
}
```

+   5. Add the following statements shown in bold to the ConvertToBase method, after the statement block that throws the ArgumentException exception.

```
public static int ConvertToBase(this int i, int baseToConvertTo)
{
    ...
    int result = 0;
    int iterations = 0;
    do
    {
        int nextDigit = i % baseToConvertTo;
        i /= baseToConvertTo;
        result += nextDigit * (int)Math.Pow(10, iterations);
        iterations+=;
    }
    while (i != 0);
    return result;
}
```

This code implements a well-known algorithm that converts a number from base 10 to a different number base. (Chapter 5, "Using compound assignment and iteration statements," presents a version of this algorithm for converting a decimal number to an octal.)

+   6. Display the Program.cs file in the Code and Text Editor window.

+   7. Add the following using directive after the using System; directive at the top of the file:

```
using Extensions;
```

This statement brings the namespace containing the Utils class into scope. The compiler might display the warning "using directive is unnecessary"; however, the ConvertToBase extension method will not be visible in the Program.cs file if you don't perform this task.

+   8. Add the following statements shown in bold to the doWork method of the Program class, replacing the // TODO: comment:

```
static void doWork()
{
    int x = 591;
    for (int i = 2; i <= 10; i++)
    {
        Console.WriteLine("{0} in base {1} is {2}.", x, i, x.ConvertToBase(i));
    }
}
```

This code creates an int named x and sets it to the value 591. (You can pick any integer value you want.) The code then uses a loop to print out the value 591 in all number bases between 2 and 10.

Notice that ConvertToBase appears as an extension method in IntelliSense when you type the period (.) after x in the Console.WriteLine statement.