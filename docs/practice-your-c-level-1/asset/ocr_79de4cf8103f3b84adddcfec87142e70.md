therefore its handler can act as a catch-all for whatever is not caught.

+   25. Give a scenario in which you might want to implement the rethrowing and catching of an exception.
+   A scenario where this might occur would be in a case where you have local handling for the exception, but then at a higher level you have more general handling for that exception wherever it occurs in the code.

+   26. Give a reason/scenario where nested try blocks would be of value to your code.
+   We might, for example, have inner try blocks in order to catch all exception scenarios, however perhaps not all exception scenarios have been foreseen. An outer try block that catches the parent exception Exception will help your application to handle any such failure gracefully.

+   27. (6.0) Using exception filters, rewrite the code in question 19 to create two different DivideBy2Exception catch blocks, the first to handle the case when the divisor is >=10, the other for when the divisor < 10.

```
using System;
class DivideBy2Exception : Exception
{
//This simple class to define our new exception suffices for our exercise.
}
class Program
{
static void Main(string[] args)
{
float a = 10, b = 2; float c;
try
{
if ((b % 2) == 0)
{
throw new DivideBy2Exception(); //Here we throwing the exception.
}
c = a / b;
Console.WriteLine(c);
}
catch (DivideBy2Exception e) when (b >= 10)
{
Console.WriteLine(e.Message);
Console.WriteLine("Divisor divisible by 2 exception handling when divisor >= 10");
}
catch (DivideBy2Exception e) when (b < 10)
{
Console.WriteLine(e.Message);
Console.WriteLine("Divisor divisible by 2 exception handling when divisor < 10");
}
Console.ReadKey();
}
}
```