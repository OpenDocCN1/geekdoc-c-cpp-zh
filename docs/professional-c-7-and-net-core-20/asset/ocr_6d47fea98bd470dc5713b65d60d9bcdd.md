You do this with the Compose method, as shown in the following code snippet (code file UsingStatic/FunctionalExtensions.cs):

```
public static class FunctionalExtensions
{
    //...
    public static Func<T1, TResult> Compose<T1, T2, TResult>(
        Func<T1, T2> f1, Func<T2, TResult> f2) =>
        a => f2(f1(a));
}
```

This generic method defines three type parameters and two parameters of the delegate type Func. Just remember, the delegate Func<T, TResult> references a method with one argument and a return type that can be of a different type. The Compose method accepts two Func parameters to pass two methods that are combined to one. The first method (f1) passed to Compose can have two different types—one for input (T1) and one for output (T2)—whereas the second method (f2) passed needs the same input type (T2) as the output type (T2) of the first method and can have a different output type (TResult). The Compose method itself returns a Func delegate with the same input type (T1) as the first method, and the same output type as the second method (TResult). The implementation might look a little scary because two lambda operators follow one after the other. This construct will become clear as you understand what the method returns: a method. The method that is returned is of type Func<T1, TResult>. After the first lambda operator, a => f2(f1(a)), defines this method. The variable a is of type T1, and the return of the method is of type TResult, which is the same result type as returned from f2. f2 receives f1 with the input as parameter.

To use the Compose method, first two delegates f1 and f2 are created that add 1 or 2 to the input. These delegates are combined with the Compose method. The Compose method can be invoked without a class name because the using static declaration opens the static members of the class FunctionalExtensions. After creating f3 with the Compose method, the f3 method is invoked (code file UsingStatic/Program.cs):

```
using System;
using static System.Console;
using static UsingStatic.FunctionalExtensions;

namespace UsingStatic
{
    class Program
    {
        static void Main()
        {
            //...
            Func<int, int> f1 = x => x + 1;
            Func<int, int> f2 = x => x + 2;
            Func<int, int> f3 = Compose(f1, f2);
            WriteLine(f3(19));
            //WriteLine(41);
            //...
        }
    }
}
```

The result written to the console is, of course, 42.

As the Compose method is declared, the parameter types can be different between the input and the output. In the following code snippet, the first method passed to the Compose method receives a string and returns a Person object, the second method receives a Person and returns a string. If the compiler can't identify the parameter type from the variable and the return type, the concrete delegate type must be specified as shown with the method that receives a string and returns a Person. The variable name alone doesn't help