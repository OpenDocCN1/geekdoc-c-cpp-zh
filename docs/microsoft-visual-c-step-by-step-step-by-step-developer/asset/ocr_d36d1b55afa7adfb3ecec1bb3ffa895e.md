```
temp = first - second;
Console.WriteLine("Subtract: result is {temp}");
temp = first * second;
Console.WriteLine("Multiply: result is {temp}");
temp = first / second;
Console.WriteLine("Divide: result is {temp}");
}
```

This code creates two Complex objects that represent the complex values (10 + 4i) and (5 + 2i). The code displays them and then tests each of the operators you just defined, displaying the results in each case.

+   13. On the Debug menu, select Start Without Debugging.

Verify that the application displays the results shown in the following image:

![](bbox=[0.246, 0.335, 0.553, 0.513])

+   14. Close the application, and return to the Visual Studio 2022 programming environment.

You have now created a type that models complex numbers and supports basic arithmetic operations.

# Overriding the equality operators

The default implementation of the equality operators for a class looks at the address of the class in memory. Two instances of a class are considered equal if they have the same address—that is, they reference the same object. If you want to test for equality based on the contents of the fields in a class, you can override the == and != operators.

For a struct, the == and != operators examine the contents of the fields. Two instances of a struct are considered equal if their fields have the same value. This is one of the fundamental differences between a reference type (such as a class) and a value type.

The default implementation of the == and != operators for a struct uses a generalized technique known as reflection to discover the fields so it can compare their contents. While this process will work for any struct, and the implementation has been refined over various iterations of .NET, it can be slow—especially if you’re comparing many thousands of structs in a collection. For this reason, you may want to provide your own custom, optimized version of the == and != operators.