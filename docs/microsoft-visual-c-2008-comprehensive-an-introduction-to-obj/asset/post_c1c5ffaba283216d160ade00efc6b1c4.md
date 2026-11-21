
```
using System;
public class BorderDemo
{
    public static void Main()
    {
        DisplayWithBorder("Ed");
        DisplayWithBorder("Theodore");
        DisplayWithBorder("Jennifer Ann");
    }
    public static void DisplayWithBorder(string word)
    {
        const int EXTRA_STARS = 4;
        const string SYMBOL = "*";
        int size = word.Length + EXTRA_STARS;
        for(int x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine();
        Console.WriteLine(SYMBOL + " " + word + " " + SYMBOL);
        for(int x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine("in");
    }
}
```

Figure 6-29 The BorderDemo program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_254_0.png)

Figure 6-30 Output of the BorderDemo program

You can overload the DisplayWithBorder() method. Overloading methods involves writing multiple methods with the same name, but with different parameter types. For example, in addition to the DisplayWithBorder() method shown in Figure 6-28, you could use the method shown in Figure 6-31.

```
public static void DisplayWithBorder(int number)
{
    const int EXTRA_STARS = 4;
    const string SYMBOL = "*";
    int size = EXTRA_STARS + 1;
    int leftOver = number;
    int x;
    while(leftOver >= 10)
    {
        leftOver = leftOver / 10;
        ++size;
    }
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine();
    Console.WriteLine(SYMBOL + " " + number + " " + SYMBOL);
    for(x = 0; x < size; ++x)
        Console.Write(SYMBOL);
    Console.WriteLine("\n\n");
}
```

Figure 6-31 The DisplayWithBorder() method with an integer parameter

In the version of the DisplayWithBorder() method in Figure 6-31, the parameter is an int. The method used to determine how many asterisks to display is to discover the number of digits in the parameter by repeatedly dividing by 10. For example, when the argument to the method is 456, leftOver is initialized to 456. Because it is at least 10, it is divided by 10, giving 45, and size is increased to 2. Then 45 is divided by 10, giving 4, and size is increased to 3. Because 4 is not at least 10, the loop ends, and the program has determined that the parameter contains three digits. The rest of the method executes like the original version that accepts a string parameter.

> NOTE The DisplayWithBorder() method does not work correctly if a negative integer is passed to it because the negative sign occupies an additional display space. To rectify the problem, you could modify the method to add an extra symbol to the border when a negative argument is passed in, or you could force all negative numbers to be their positive equivalent.

If both versions of DisplayWithBorder() are included in a program and you call the method using a string, as in DisplayWithBorder("Ed"), the first version of the method shown in Figure 6-28 executes. If you use an integer as the argument in the call to DisplayWithBorder(), as in DisplayWithBorder(456), then the method shown in Figure 6-31 executes. Figure 6-32 shows a program that demonstrates several method calls, and Figure 6-33 shows the output.

```csharp
using System;
public class BorderDemo2
{
    public static void Main()
    {
        DisplayWithBorder("Ed");
        DisplayWithBorder(3);
        DisplayWithBorder(456);
        DisplayWithBorder(897654);
        DisplayWithBorder("Veronica");
    }

    public static void DisplayWithBorder(string word)
    {
        const int EXTRA_STARS = 4;
        const string SYMBOL = "*";
        int size = word.Length + EXTRA_STARS;
        int x;

        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine(SYMBOL + " " + word + " " + SYMBOL);
        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine("\n\n");
    }

    public static void DisplayWithBorder(int number)
    {
        const int EXTRA_STARS = 4;
        const string SYMBOL = "*";
        int size = EXTRA_STARS + 1;
        int leftOver = number;

        while(leftOver >= 10)
        {
            leftOver = leftOver / 10;
            ++size;
        }

        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine();
        Console.WriteLine(SYMBOL + " " + number + " " + SYMBOL);
        for(x = 0; x < size; ++x)
            Console.Write(SYMBOL);
        Console.WriteLine("\n\n");
    }
}
```

Figure 6-32 The BorderDemo2 program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_257_0.png)

Figure 6-33 Output of the BorderDemo2 program

Methods are overloaded correctly when they have the same identifier but their parameter types are different. For example, you could write several methods with the same identifier and one could accept an int, another two ints, and another three ints. A fourth version could accept an int followed by a double int, and another could accept a double followed by an int. Yet another version could accept no parameters. The parameter identifiers in overloaded methods do not matter; it is only the method identifier and parameter list types that cause a method to be overloaded.

Instead of overloading methods, you can choose to use methods with different names to accept the diverse data types, and you can place a decision within your program to determine which version of the method to call. However, it is more convenient to use one method name and then let the compiler determine which method to use. Overloading a method also makes it more convenient for other programmers to use your method in the future. Frequently, you create overloaded methods in your classes not because you need them immediately, but because you know client programs might need multiple versions in the future, and it is easier for programmers to remember one reasonable name for tasks that are functionally identical except for parameter types.

> In this book you have seen the Console.WriteLine() method used with a string parameter, a numeric parameter, and with no parameter. You have also seen it used with several parameters when you use a format string along with several variables. Therefore, you know Console.WriteLine() is an overloaded method.

### TWO TRUTHS AND A LIE: OVERLOADING METHODS

- 1. The following methods are overloaded:
  - public static void Method(int a)
  - public static void Method(double d)
- 2. The following methods are overloaded:
  - public static void Method(int a)
  - public static void Method(int a, int b)
- 3. The following methods are overloaded:
  - public static void Method(int a)
  - public static void Method(int a, int b, int c)
- The false answer is 2. Overloaded methods must have the same name, but a different parameter list.

## AVOIDING AMBIGUOUS METHODS

When you overload a method, you run the risk of creating ambiguous methods—a situation in which the compiler cannot determine which method to use. Every time you call a method, the compiler decides whether a suitable method exists; if so, the method executes, and if not, you receive an error message.

For example, suppose you write two versions of a simple method, as in the program in Figure 6-34. The class contains two versions of a method named SimpleMethod()—one that takes a double and int, and one that takes an int and a double.

```
using System;
public class AmbiguousMethods
{
    public static void Main()
    {
        int iNum = 20;
        double dNum = 4.5;
        SimpleMethod(iNum, dNum); // calls first version
        SimpleMethod(dNum, iNum); // calls second version
        SimpleMethod(iNum, iNum); // error! Call is ambiguous.
    }
    public static void SimpleMethod(int i, double d)
    {
        Console.WriteLine("Method receives int and double");
    }
    public static void SimpleMethod(double d, int i)
    {
        Console.WriteLine("Method receives double and int");
    }
}
```

Figure 6-34 Program containing ambiguous method call
