```
// output double array
private static void DisplayArray(double[] inputArray)
{
    foreach (var element in inputArray)
    {
        Console.Write("{0} ", element);
    }
    Console.WriteLine();
}

// output char array
private static void DisplayArray(char[] inputArray)
{
    foreach (var element in inputArray)
    {
        Console.Write("{0} ", element);
    }
    Console.WriteLine();
}
}
```

> Array intArray contains: 1 2 3 4 5 6
> Array doubleArray contains: 1.1 2.2 3.3 4.4 5.5 6.6 7.7
> Array charArray contains: H E L L O

# Fig. 20.1 | Using overloaded methods to display arrays of different types. (Part 2 of 2).

The program begins by declaring and initializing three arrays—six-element int array intArray (line 10), seven-element double array doubleArray (line 11) and five-element char array charArray (line 12). Then, lines 14–19 output the arrays.

When the compiler encounters a method call, it attempts to locate a method declaration that has the same method name and parameters that match the argument types in the method call. In this example, each DisplayArray call exactly matches one of the DisplayArray method declarations. For example, line 15 calls DisplayArray with intArray as its argument. At compile time, the compiler determines argument intArray’s type (i.e., int[]), attempts to locate a method named DisplayArray that specifies a single int[] parameter (which it finds at lines 23–31) and sets up a call to that method. Similarly, when the compiler encounters the DisplayArray call at line 17, it determines argument doubleArray’s type (i.e., double[]), then attempts to locate a method DisplayArray that specifies a single double[] parameter (which it finds at lines 34–42) and sets up a call to that method. Finally, when the compiler encounters the DisplayArray call at line 19, it determines argument charArray’s type (i.e., char[]), then attempts to locate a method named DisplayArray that specifies a single char[] parameter (which it finds at lines 45–53) and sets up a call to that method.

Study each DisplayArray method. Note that the array type (int, double or char) appears in one location in each method—the method header (lines 23, 34 and 45). Each foreach statement header (lines 25, 36 and 47) uses var to infer the element type