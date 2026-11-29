of these resources is limited, or the resources can be used by only one program at a time. We demonstrate a part of the exception-handling mechanism that enables a program to use a resource, then guarantee that it will be released for use by other programs, even if an exception occurs. We show several properties of Class System.Exception (the base class of all exception classes) and discuss how you can create and use your own exception classes.

You'll see various C# features for working with values that can be null, including:

+   - C# 6's null-conditional operator (?.), which determines whether a reference is null before using it to call a method or access a property.
+   - The null-coalescing operator (??), which returns is left operand's value if it's not null and returns its right operand's value, otherwise.
+   - Nullable types, which specify that a value-type variable may contain a value or null.

Finally, we'll Present C# 6's exception filters that specify a condition for catching an exception.

# 13.2 Example: Divide by Zero without Exception Handling

Let's revisit what happens when errors arise in a console app that does not use exception handling. Figure 13.1 inputs two integers from the user, then divides the first integer by the second, using integer division to obtain an int result. In this example, an exception is thrown (i.e., an exception occurs) when a method detects a problem and is unable to handle it.

```
// Fig. 13.1: DivideByZeroNoExceptionHandling.cs
// Integer division without exception handling.
using System;

class DivideByZeroNoExceptionHandling
{
   static void Main()
   {
      // get numerator
      Console.Write("Please enter an integer numerator: ");
      var numerator = int.Parse(Console.ReadLine());

      // get denominator
      Console.Write("Please enter an integer denominator: ");
      var denominator = int.Parse(Console.ReadLine());

      // divide the two integers, then display the result
      var result = numerator / denominator;
      Console.WriteLine(
         $"\nResult: {numerator} / {denominator} = {result}");
   }
}
```