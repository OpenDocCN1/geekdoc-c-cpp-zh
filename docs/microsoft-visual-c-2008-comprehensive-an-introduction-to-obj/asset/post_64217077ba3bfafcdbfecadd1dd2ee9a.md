
## TWO TRUTHS AND A LIE: USING MULTIPLE TYPE PARAMETERS

- A type parameter is used for a method's first parameter; other parameters and the return type must be specified nongenerically.
- You can only declare a type parameter once in the type parameter list, but the type parameter can appear any number of times in the method's parameter list.
- You can declare multiple type parameters to stand for different types in the same method.

*The last statement is false. A type parameter can be used for a method's return type and for any number of local variables.*

## OVERLOADING GENERIC METHODS

Like other methods, generic methods can be overloaded. Figure 20-13 contains overloaded Display() methods. The first version accepts one parameter and the second version accepts two. Figure 20-14 shows the output.

```csharp
using System;
public class OverloadedDemo
{
    public static void Main()
    {
        Student stu = new Student(123, "Carmen");
        Student stu2 = new Student(234, "Robin");
        Display(stu);
        Display(stu, stu2);
        Display(45);
        Display(56, 67);
    }
    public static void Display<T>(T first)
    {
        Console.WriteLine("First is {0}; there is no second", first);
    }
    public static void Display<T>(T first, T second)
    {
        Console.WriteLine("First is {0}, and second is {1}",
            first, second);
    }
}
```

Figure 20-13 The OverloadedDemo class

![](img/eb7f478c8faf5839c481ed4df6f56c8b_923_0.png)

Figure 20-14 Output of the OverloadedDemo program

When you create more than one generic method in a program, you can reuse the type parameter names. For example, it is fine to have two methods that both use T as a generic parameter type. However, it is also fine to use different identifiers for the types in different methods.

NOTE You learned about ambiguous method calls in Chapter 6.

When you overload generic methods, you risk creating ambiguous method calls, just as you do when you overload nongeneric methods. For example, the following two method headers could not coexist in a program:

```csharp
public static void Display<T>(T first, T second)
public static void Display<T, U>(T first, U second)
```

If you call Display() with two integer arguments, for example, neither version of Display() is a better match than the other. The call would be ambiguous between the following methods:

```csharp
Display<int>(int, int)
Display<int, int>(int, int)
```

However, you can overload a generic method with a nongeneric one, even if they have the same number of parameters. For example, you could include the following two method declarations in a program:

```csharp
public static void Display(int first, int second)
public static void Display<T>(T first, T second)
```

TIP A program on your Student Disk named OverloadedDemo2.cs proves that a call to Display() that uses two integers as arguments uses the first version method. Other calls use the second version.

When you call the Display() method using two integer arguments, the first version is a better match because it explicitly defines the needed arguments as ints; when you call Display() with any other type of arguments, the second version is a better match.

- Generic methods can be overloaded as long as you use different type parameter names in each version.
- When you overload generic methods, you risk creating ambiguous method calls, just as you do when you overload nongeneric methods.
- You can overload a generic method with a nongeneric one, even if they have the same number of parameters.

## UNDERSTANDING THE NEED FOR TYPE CONSTRAINTS AND HOW TO USE THEM

Suppose you want to create a generic method named FindLargest() that finds the largest of three values. You might first code the integer version, as shown in Figure 20-15. The method accepts three integer parameters. If the first is larger than the second, the first is stored in a variable named largest; otherwise, the second one is stored there. Then, if the third parameter is larger than largest, its value replaces the value stored in largest.

```csharp
public static int FindLargest(int val1, int val2, int val3)
{
   int largest;
   if(val1 > val2)
      largest = val1;
   else
      largest = val2;
   if(val3 > largest)
      largest = val3;
   return largest;
}
```

Figure 20-15 FindLargest() method that compares three ints

After you test the FindLargest() method by writing a program that calls it using three integer arguments and verifying that the largest value is displayed, you might want to generalize the method to accept any parameter type. You could replace all the instances of int with a generic type, as shown in Figure 20-16. Although this approach seems reasonable, the method in Figure 20-16 does not compile. Figure 20-17 shows the compiler error messages.

```csharp
public static T FindLargest<T>(T val1, T val2, T val3)
{
    T largest;
    if(val1 > val2)
        largest = val1;
    else
        largest = val2;
    if(val3 > largest)
        largest = val3;
    return largest;
}

>>>DON'T DO IT
This program does not compile
because it requires a type constraint.
```

Figure 20-16 Incorrectly parameterized FindLargest() method

```
C:\C#\Chapter.20\cs> FindLargestDemo.cs
Microsoft (R) Visual C# 2008 Compiler version 3.5.21022.8
for Microsoft (R) .NET Framework version 3.5
Copyright (C) Microsoft Corporation. All rights reserved.

FindLargestDemo.cs(12,10): error CS0019: Operator '>' cannot be applied to
operands of type 'T' and 'T'
FindLargestDemo.cs(16,10): error CS0019: Operator '>' cannot be applied to
operands of type 'T' and 'T'

C:\C#\Chapter.20>
```

Figure 20-17 Error messages generated by method in Figure 20-16

The error messages in Figure 20-17 indicate that the greater-than operator cannot be applied to objects of type T. In reality, if T stood for int or double or another numeric type, the operator could be applied, but the compiler does not assume you will only use data types for which > is a defined operation. Unless every operation in the method can be performed on any data type, the method will not compile.

## IMPLEMENTING ICOMPARABLE AND USING COMPARETO()

To be able to write a generic FindLargest() method, you avoid the use of the greater-than sign in the code. An alternate way to compare two objects of any data type is to use the CompareTo() method to compare objects. In Chapter 8, you learned that when a class implements an interface, the class must contain its own specific versions of the methods defined within the interface. In other words, implementing an interface provides a guarantee that a class will contain specific methods. When a class implements the `IComparable<T>` interface, it must contain a `CompareTo()` method. The structures that correspond to the simple data types, such as `Int32` and `Double`, all implement this interface. For example, two integers, `x` and `y`, can be compared using the following expression:

```csharp
x.CompareTo(y)
```

NOTE You first learned about the `CompareTo()` method in Chapter 2 and the `IComparable` interface in Chapter 7. You write your own interfaces in Chapter 8.

In this expression, `x` and `y` can use the `CompareTo()` method because they are implicitly promoted to their structure type (`Int32`), and that type implements the `IComparable<T>` interface. The `CompareTo()` method returns the following:

- 0 when `x` and `y` are equal
- A negative number when `x` is less than `y`
- A positive number when `x` is greater than `y`

When you create a class that implements `IComparable<T>`, you must declare a `CompareTo()` method that follows the same model. For example, Figure 20-18 contains a `Student` class that implements `IComparable`. This class differs from the earlier `Student` class (in Figure 20-4) in the shaded areas:

- The `IComparable` interface is listed in the class header. It indicates that a `Student` will be comparable to another `Student`.
- The `CompareTo()` method is implemented to return 0, 1, or -1 depending on whether the `Student` object used to invoke the method has an `IDNumber` equal to, greater than, or less than the `Student` that will be used as an argument to the `CompareTo()` method. Comparing `Student`s based on their ID numbers is the programmer’s choice; when you create a student class, you might decide `Student`s should be compared on the basis of their names, or some other field that `Student` objects contain. For the generic method to work, it does not matter how `Student`s are compared; it only matters that they are compared using a `CompareTo()` method that follows the usual format.
