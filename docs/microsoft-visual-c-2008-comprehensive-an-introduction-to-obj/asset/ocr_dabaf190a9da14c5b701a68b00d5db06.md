# USING THE string DATA TYPE

In C#, you use the **string** data type to hold a series of characters. The value of a `string` is always expressed within double quotation marks. For example, the following statement declares a string named firstName and assigns "Jane" to it:

```
string firstName = "Jane";
```

When you assign a literal (such as "Jane") to a string, you can compare the string to another string using the == and != operators in the same ways that you compare numeric or character variables. For example, the program in Figure 2-11 declares three string variables. Figure 2-12 shows the results: strings that contain "Amy" and "Amy" are considered equal, but strings that contain "Amy" and "Matthew" are not.

```
using System;
public class CompareNames1
{
    public static void Main()
    {
        string name1 = "Amy";
        string name2 = "Amy";
        string name3 = "Matthew";
        Console.WriteLine("compare {0} to {1}: {2}",
            name1, name2, name1 == name2);
        Console.WriteLine("compare {0} to {1}: {2}",
            name1, name3, name1 == name3);
    }
}
```

Figure 2-11 Program that compares two strings using == operator (not recommended)

![](bbox=[0.216, 0.673, 0.656, 0.803])

Figure 2-12 Output of CompareNames1 program

> Later in this chapter, you learn how to aid a user to be able to enter data into a program from the keyboard.

Besides the == comparison operator, you can use several prewritten methods to compare strings. The advantage to using these other methods is that other classes you eventually will create use methods with the same names to compare their objects.