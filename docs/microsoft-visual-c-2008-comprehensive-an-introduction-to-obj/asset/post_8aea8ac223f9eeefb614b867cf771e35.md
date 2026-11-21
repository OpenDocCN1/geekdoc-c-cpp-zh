
```csharp
using System;
public class UseCalcPay
{
    public static void Main()
    {
        double myHours = 37.5;
        double myRate = 12.75;
        double grossPay;
        grossPay = CalcPay(myHours, myRate);
        Console.WriteLine("I worked {0} hours at {1} per hour",
        myHours, myRate);
        Console.WriteLine("My gross pay is {0}",
        grossPay.ToString("C"));
    }
    public static double CalcPay(double hours, double rate)
    {
        double gross;
        gross = hours * rate;
        return gross;
    }
}
```

Figure 6-14 Program using the CalcPay() method

![](img/eb7f478c8faf5839c481ed4df6f56c8b_241_0.png)

Figure 6-15 Output of UseCalcPay program

As an additional example, suppose you have a method named GetPrice() whose header is as follows:

```
double GetPrice(int itemNumber)
```

The method accepts an integer item number and returns its price. Further suppose that you want to ask the user to enter an item number from the keyboard so you can pass it to the GetPrice() method. You can get the value from the user, store it in a string, convert the string to an integer, pass the integer to the GetPrice() method, and store the returned value in a variable named price in four or five separate statements, or you can write the following:

```
price = GetPrice(Convert.ToInt32(Console.ReadLine()));
```

This statement contains a method call to `ReadLine()` within a method call to `Convert.ToInt32()`, within a method call to `GetPrice()`. When method calls are placed inside other method calls, the calls are **nested method calls**. When you write a statement with three nested method calls like the previous statement, the innermost method executes first. Its return value is then used as an argument to the intermediate method, and its return value is used as an argument to the outer method. There is no limit to how "deep" you can go with nested method calls.

> **TIP** Now that you have seen how to write methods that accept arguments, you might guess that the method header for the `Console.ReadLine()` method is `public static string ReadLine()`. You know the method returns a string, and you know it takes no parameters.

## TWO TRUTHS AND A LIE: WRITING A METHOD THAT RETURNS A VALUE

- 1. A method can return, at most, one value to a method that calls it.
- 2. The data type used in a method's `return` statement must be the same as the return type declared in the method's header.
- 3. If a method returns a value and you call the method, you must store the value in a variable that has the same data type as the method's parameter.

## PASSING AN ARRAY TO A METHOD

In Chapter 5, you learned that you can declare an array to create a list of elements, and that you can use any individual array element in the same manner as you would use any single variable of the same type. That is, suppose you declare an integer array as follows:

```
int[] someNums = new int[12];
```

You can subsequently print `someNums[0]` or add one to `someNums[1]`, just as you would for any integer. Similarly, you can pass a single array element to a method in exactly the same manner as you would pass a variable.

```csharp
using System;
public class PassArrayElement
{
    public static void Main()
    {
        int[] someNums = {10, 12, 22, 35};
        int x;
        Console.Write("\nAt beginning of Main() method.....");
        for(x = 0; x < someNums.Length; ++x)
            Console.Write("{0, 6}", someNums[x]);
        Console.WriteLine();
        MethodGetsOneInt(someNums[x]);
        Console.Write("At end of Main() method.........");
        for(x = 0; x < someNums.Length; ++x)
            Console.Write("{0, 6}", someNums[x]);
    }
    public static void MethodGetsOneInt(int oneVal)
    {
        Console.Write("In MethodGetsOneInt() {0}", oneVal);
        oneVal = 999;
        Console.WriteLine("   After change {0}", oneVal);
    }
}
```

Figure 6-16 PassArrayElement program

Consider the program shown in Figure 6-16. This program creates an array of four integers and prints them. Next, the program calls a method named MethodGetsOneInt() four times, passing each of the array elements in turn. The method prints the passed value, changes the number to 999, and then prints the number again. Finally, back in the Main() method, the four numbers print again. Figure 6-17 shows the output.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_243_0.png)

Figure 6-17 Output of PassArrayElement program

As you can see in Figure 6-17, the program displays the four original values, then passes each to the MethodGetsOneInt() method, where it is displayed and then changed to 999. After the method executes four times, the Main() method displays the four values again, showing that they are unchanged by the assignments within MethodGetsOneInt(). The oneVal variable is local to the MethodGetsOneInt() method; therefore, any changes to variables passed into the method are not permanent and are not reflected in the array declared in the Main() program. Each oneVal variable in the MethodGetsOneInt() method holds only a copy of the array element passed into the method, and the oneVal variable holding the assigned value of 999 exists only while the MethodGetsOneInt() method is executing.

Instead of passing a single array element to a method, you can pass an entire array as a parameter. You indicate that a method parameter must be an array by placing square brackets after the data type in the method's parameter list. When you pass an array to a method, changes you make to array elements within the method are permanent; that is, they are reflected in the original array that was sent to the method. Arrays, like all objects but unlike built-in types, are passed by reference; that is, the method receives the actual memory address of the array and has access to the actual values in the array elements.

> TIP
> You can create and pass an unnamed array to a method in a single step. For example, you can write the following:
> MethodThatAcceptsArray(new int[] { 45, 67, 89 });

The program shown in Figure 6-18 creates an array of four integers. After the integers are printed, the entire array is passed to a method named MethodGetsArray() in the shaded statement. Within the method header, the parameter is declared as an array by using square brackets after the parameter type. Within the method, the numbers are printed, which shows that they retain their values from Main() upon entering the method, but then the value 888 is assigned to each number. Even though MethodGetsArray() is a void method (meaning that nothing is returned to the Main() method), when the program prints the array for the second time within the Main() method, all of the values have been changed to 888, as you can see in Figure 6-19. Because arrays are passed by reference, the MethodGetsArray() method "knows" the address of the array declared in Main() and makes its changes directly to the original array that was declared in the Main() method.

You can pass a multidimensional array to a method by indicating the appropriate number of dimensions after the data type in the method header. For example, the following method headers accept two-dimensional arrays of ints and doubles, respectively:

```
public static void displayScores(int[] scoresArray)
public static bool areAllPricesHigh(double[] prices)
```

With jagged arrays, you can insert the appropriate number of square brackets after the data type in the method header. For example, the following method headers accept jagged arrays of ints and doubles, respectively:

```
public static void displayIDs(int[][] idArray)
public static double computeTotal(double[][] prices)
```

> OTS
> You probably have seen that methods can alter arrays after they are passed to them. When you use the Sort() and BinarySearch() methods, the methods change the array contents.

> HOT
> Recall that in Chapter 5 you learned how two-dimensional arrays are stored in computer memory
