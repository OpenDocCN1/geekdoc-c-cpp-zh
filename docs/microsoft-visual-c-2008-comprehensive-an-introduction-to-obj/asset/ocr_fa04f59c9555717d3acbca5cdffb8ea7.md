> Microsoft previously advised that you should create your own custom exceptions from the ApplicationException class. They have revised their thinking because in practice, they have not found the approach to be of significant value. For updates, visit http://msdn2.microsoft.com.

# TWO TRUTHS AND A LIE: UNDERSTANDING EXCEPTIONS

+   1. An exception is any error condition or unexpected behavior in an executing program.
+   2. The object-oriented techniques used to manage errors make up the group of methods known as behavior management.
+   3. In C#, all exceptions are objects that are members of the Exception class or one of its derived classes.

The lie is statement 2. The object-oriented techniques used to manage errors make up the group of methods known as exception handling.

# PURPOSELY GENERATING
A SystemException

You can deliberately generate a SystemException by forcing a program to contain an error. As an example, in every programming language, it is illegal to divide a value by zero because the operation is mathematically undefined. Consider the MilesPerGallon program in Figure 9-1. It is a simple program that prompts a user for two values and divides them. If the user enters nonzero integers, the program runs correctly and without incident. However, if the user enters 0 when prompted to enter gallons, division by 0 takes place and an error is generated. Figure 9-2 shows two executions of the program.

```
using System;
public class MilesPerGallon
{
    public static void Main()
    {
        int milesDriven;
        int gallonsOfGas;
        int mpg;
        Console.Write("Enter miles driven ");
        milesDriven = Convert.ToInt32(Console.ReadLine());
        Console.Write("Enter gallons of gas purchased ");
        gallonsOfGas = Convert.ToInt32(Console.ReadLine());
        mpg = milesDriven / gallonsOfGas;
        Console.WriteLine("You got {0} miles per gallon", mpg);
    }
}
```

Figure 9-1 MilesPerGallon program