# Declaring Variables

+   1. A constant value cannot be changed after a program is compiled, but a variable can be changed.
+   2. A data type describes the format and size of a data item and the types of operations that can be performed with it.
+   3. A variable declaration requires a data type, name, and assigned value.

The false statement is #3. A variable declaration names a variable and reserves storage for it. It includes the data type that the variable will store, and an identifier. An assignment operator and assigned value can be included, but they are not required.

# Displaying Variable Values

You can display variable values by using the variable name within a WriteLine() method call. For example, Figure 2-1 shows a C# program that displays the value of the variable someMoney. Figure 2-2 shows the output of the program.

```
using System;
public class DisplaySomeMoney
{
    public static void Main()
    {
        double someMoney = 39.45;
        Console.WriteLine(someMoney);
    }
}
```

Figure 2-1 Program that displays a variable value

![](bbox=[0.305, 0.795, 0.75, 0.91])

Figure 2-2 Output of DisplaySomeMoney program