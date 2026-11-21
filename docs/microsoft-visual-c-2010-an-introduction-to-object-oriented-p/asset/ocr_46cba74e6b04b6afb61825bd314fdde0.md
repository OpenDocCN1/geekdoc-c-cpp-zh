# You Do It

# Creating and Using an Array

In the next steps, you will create a small array to see how they are used. The array will hold salaries for four categories of employees.

To create a program that uses an array:

+   1. Open a new text file in your text editor.

+   2. Begin the class that will demonstrate array use by typing the following:

```
using System;
public class ArrayDemo1
{
    public static void Main()
    {
```

+   3. Declare and create an array that holds four double values by typing:

```
double[] payRate = {6.00, 7.35, 8.12, 12.45};
```

+   4. To confirm that the four values have been assigned, display them using the following code:

```
for(int x = 0; x < payRate.Length; ++x)
    Console.WriteLine("Pay rate {0} is {1}",
        x, payRate[x].ToString("C"));
```

+   5. Add the two closing curly brackets that end the Main() method and the ArrayDemo1 class.

+   6. Save the program as ArrayDemo1.cs.

+   7. Compile and run the program. The program's output appears in Figure 6-24.

![](bbox=[0.145, 0.705, 0.535, 0.885])

Figure 6-24 Output of ArrayDemo1 program