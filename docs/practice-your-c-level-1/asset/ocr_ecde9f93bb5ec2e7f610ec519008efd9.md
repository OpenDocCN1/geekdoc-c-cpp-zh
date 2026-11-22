# Chapter 32. Exceptions

The concept of exceptions is a very important one in C# as it provides a means to gracefully handle abnormal situations that might occur during program execution. This chapter presents exercises which aid in understanding the concept of exceptions and also help in clarifying the appropriate and necessary placement of exception handling within C# programs.

| 1. | **What is an exception?**
An exception is an alarm notification raised by the C# runtime engine, third party libraries, or even your own application code due to unacceptable situations/conditions in any of the C# runtime engine, the third party libraries, your application or even the computer itself. Such examples of unacceptable conditions include but are not limited to: attempted division by 0, attempted access beyond array bounds, attempted access of non-existent files/directories, as well as out of memory errors.
Exceptions were designed to ensure that you the programmer handle aberrant situations gracefully.
When such conditions arise, the running of the program will actually be aborted unless you the programmer have written code to "catch" the exception.
In order to "catch" exceptions, the code that is liable to "throw" exceptions must be contained in a try block, as exceptions are only caught when you actually try to catch them. |
| 2. | **Why should you make sure that you catch every exception that might be thrown?**
1. One key reason for catching every exception is that the program stops running when an exception is thrown but not explicitly caught! Abnormal program termination is not acceptable to end users.
2. Catching exceptions ensures that the application has an opportunity to recover from errors gracefully, ensuring that the end user at worst suffers only minimal loss due to the exception condition(s). |
| 3. | **Run the program below and observe the exception that it will throw.**
```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int a = 5;
        int b = 0;
        Console.WriteLine(a / b);
        Console.WriteLine("After the calculation\n");
        Console.ReadKey();
    }
}
```
This will throw a System.DivideByZeroException exception.
The program will not even get to the line which outputs the string "After the calculation". |
| 4. | **Modify the program in the preceding exercise to catch the exception that was thrown. Your exception catch block should print out the statement "I caught the exception!"**
```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int a = 5;
        int b = 0;
        try
        {
            Console.WriteLine("{0}/{1}={2}", a, b, (a/b));
        }
``` |