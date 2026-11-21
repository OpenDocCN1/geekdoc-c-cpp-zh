# Accepting Console Input

+   1. The following is valid:
+   int age = Convert.ToInt32(Console.ReadLine());

+   2. The following is valid:
+   double payRate = Convert.ToDouble(Console.ReadLine());

+   3. The following is valid:
+   char middleInitial = Convert.ToChar(Console.ReadLine());

The false statement is #1. The method to convert a string to an integer is ToInt32(), not ToInt().

# You Do It

# Declaring and Using Variables

In the following steps, you will write a program that declares several integral variables, assigns values to them, and displays the results.

# To write a program with integral variables:

+   1. Open a new file in the text editor you are using to write your C# programs. Create the beginning of a program that will demonstrate variable use. Use the System namespace, name the class DemoVariables, and type the class-opening curly brace.

```
using System;
public class DemoVariables
{
```

+   2. In the Main() method, declare two variables (an integer and an unsigned integer) and assign values to them.

```
public static void Main()
{
    int anInt = -123;
    uint anUnsignedInt = 567;
```

+   3. Add a statement to display the two values.

```
Console.WriteLine("The int is {0} and the unsigned int is {1}.", anInt, anUnsignedInt);
```