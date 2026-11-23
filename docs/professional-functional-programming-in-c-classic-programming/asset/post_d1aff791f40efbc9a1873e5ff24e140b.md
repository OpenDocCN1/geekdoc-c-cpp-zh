
## Calling Curried Functions

Whether a function has been curried manually or automatically, or even created from scratch in this format, there are some common consequences regarding the way the function can and has to be used. A basic call to the function curriedAdd looks like this, passing in both parameters:

```
int result = curriedAdd(5)(3);
```

or:

```
var curriedAdd5 = curriedAdd(5);
var result = curriedAdd5(3);
```

At first glance, the way there are several pairs of parentheses on the line is confusing, but of course this is the result of the function chaining that currying creates. The call to the first function just takes one parameter, and it returns a second function which is being called with the second parameter list. Agreed, it does look unfamiliar, but it’s easy enough to get used to.

## The Class Context

Although examples so far have dealt with functions that are declared as lambda expressions or anonymous methods, currying works just as well with more conventional methods declared in C# classes. Both static class methods and instance methods can be curried. Classes also offer an easy way of making curried functions available for external calls. The following listing shows the class Calculator, which publishes curried versions of the Add and Mult functions for public consumption. This example uses static methods and fields, which is quite common with fully functional approaches, but the same techniques can be used equally well with instance methods and fields.

```
class Program {
    static void Main(string[] args) {
        // The results of these two calls are the same
        Console.WriteLine(Calculator.Add(20)(30));
        Console.WriteLine(Calculator.Add(20, 30));
    }
}

public static class Calculator {
    public static int Add(int x, int y) {
        return x + y;
    }

    public static readonly Func<int, Func<int, int>> AddC =
        Functional.Curry<int, int, int>(Add);

    public static int Mult(int x, int y) {
        return x * y;
    }

    public static readonly Func<int, Func<int, int>> MultC =
        Functional.Curry<int, int, int>(Mult);
}
```

Currying class methods is another situation where C# type inference lets you down, so you need to specify the generic type parameters on the Curry call explicitly. Unfortunately the compiler is also unable to distinguish between the field Add and the method Add in that same call to Curry. If that worked better, it would be possible to have both a curried and a normal method called Add because these two have different parameter lists. But the compiler complains about a line like this:

```
// invalid
public static readonly Func<int, Func<int, int>> Add =
    Functional.Curry<int, int, int>(Add);
```

It seems clear that the Add that’s passed to the curry function can only be the static method declared before, and not a reference to the static field Add because only the method is compatible with the type Func<int, int, int> that is expected by the Curry function. But C# is unable to infer this, so it becomes necessary to establish a naming convention that distinguishes between the original and the curried versions of the same functions. In these examples the curried functions all end in a capital C for “curried.”

The suggested syntax declares two curried functions that are independent from each other. In cases where there are dependencies between functions, it is unwise to rely on the compiler to initialize the static fields in a particular order. The safe approach is to have a static controller and to use that to initialize the static fields instead of in-place initialization. The following listing shows a version of the Calculator class that uses this alternative initialization approach:

```
public static class Calculator {
    static Calculator() {
        AddC = Functional.Curry<int, int, int>(Add);
        MultC = Functional.Curry<int, int, int>(Mult);
    }

    public static int Add(int x, int y) {
        return x + y;
    }

    public static int Mult(int x, int y) {
        return x * y;
    }

    public static readonly Func<int, Func<int, int>> AddC;
    public static readonly Func<int, Func<int, int>> MultC;
}
```

In some situations it can be useful to use properties instead of fields to publish curried versions of functions. There are at least three potential advantages to this approach that go hand in hand, and one that’s more general:

- 1. The precise mechanism used to “prepare” the function before it’s published can be much more complex than simple currying. Examples include memoization and precomputation, explained in Chapter 10.
- 2. When the cost of preparing functions and the number of functions prepared in some way rise, it becomes desirable to do this only when it is really needed. A property implementation allows the use of a create-on-demand approach, which can result in considerable efficiency improvements.
- 3. When a create-on-demand technique is used, the static constructor is not needed any more. This has the advantage of keeping related operations in one block instead of spreading things around.
- 4. Properties provide encapsulation of implementation logic, which is the typical reason to use properties for anything at all. If a class uses public fields and you see a need later to replace them with properties, your own code might not break because the calling syntax is identical. But you will still have to rebuild all consuming code because the IL generated for a field access is different from that used for a property access.

One downside is that the syntax for this technique isn't quite as concise anymore as the public field approach above. There is really no silver bullet for this; it all depends on the priorities of a particular use case.

The following example shows yet another implementation of the Calculator class. It uses static properties with a create-on-demand approach to currying. It also works without any “normal” functions in place, making the implementation of the curried functions almost entirely self-contained (with the exception of the private field — you will see later how it is possible to get rid of that field as well).

```
public static class Calculator {
    private static Func<int, Func<int, int>> add;
    public static Func<int, Func<int, int>> Add {
        get {
            if (add == null)
                add = Functional.Curry<int, int, int>((x, y) => x + y);
            return add;
        }
    }

    private static Func<int, Func<int, int>> mult;
    public static Func<int, Func<int, int>> Mult {
        get {
            if (mult == null)
                mult = Functional.Curry<int, int, int>((x, y) => x * y);
            return mult;
        }
    }
}
```

This last example is one that has purely academic value. It hasn’t been pointed out so far, but if there isn’t actually an existing function with multiple parameters, it’s much easier and more concise to create the functions in curried format from the start. Using curried format functions directly, the shortest version of the Calculator could look like this (neglecting the earlier arguments against using fields):

```
public static class Calculator4 {
    public static readonly Func<int, Func<int, int>> Add =
        x => y => x + y;
    public static readonly Func<int, Func<int, int>> Mult =
        x => y => x * y;
}
```

This implementation hardly needs any further explanation. It uses the syntax of a curried lambda expression and implements the calculation directly in the body of the final part of the expression instead of calling some other function for the result.

## What FCSlib Contains

The function Curry is provided by FCSlib in the class Functional. There are two sets of overloads, one that curries functions compatible with Func<...>, the other for Action<...>. The delegates Func<...> and Action<...> are part of .NET 3.5, and both have a number of overloads themselves, for functions taking up to four parameters. FCSlib takes this a few steps further by providing additional Func<...> and Action<...> delegates for functions with up to nine parameters.

There are nine variations of Curry that work with Func<...>, where the difference is the number of parameters the original function accepts. These overloads all follow the same pattern:

```
public static Func<T1, Func<T2, TR>> Curry<T1, T2, TR>( this Func<T1, T2, TR> func) {
    return par1 => par2 => func(par1, par2);
}
```

```
public static Func<T1, Func<T2, Func<T3, TR>>> Curry<T1, T2, T3, TR>( this Func<T1, T2, T3, TR> func) {
    return par1 => par2 => par3 => func(par1, par2, par3);
}
```

```
public static Func<T1, Func<T2, Func<T3, Func<T4, TR>>>> Curry<T1, T2, T3, T4, TR>(this Func<T1, T2, T3, T4, TR> func) {
    return par1 => par2 => par3 => par4 => func(par1, par2, par3, par4);
}
```

...

The schema for the overloads that accept Action<...> delegates is slightly different because the last element in the chain of functions is always an Action<T> instead of a Func<T, R>. Here are the first three overloads from that group for comparison:

```
public static Func<T1, Action<T2>> Curry<T1, T2>(this Action<T1, T2> action) {
    return par1 => par2 => action(par1, par2);
}
```

```
public static Func<T1, Func<T2, Action<T3>>> Curry<T1, T2, T3>( this Action<T1, T2, T3> action) {
    return par1 => par2 => par3 => action(par1, par2, par3);
}
```

```
public static Func<T1, Func<T2, Func<T3, Action<T4>>>> Curry<T1, T2, T3, T4>(
```
