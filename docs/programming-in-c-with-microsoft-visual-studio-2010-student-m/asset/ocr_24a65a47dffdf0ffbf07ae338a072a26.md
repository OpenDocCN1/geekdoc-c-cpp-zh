```
...
    private int value;
}
```

Notice the following points about the operator + method:

+   - All operators must be public.
+   - All operators must be static. Operators are never polymorphic and cannot use the virtual, abstract, override, or sealed modifier.

Tip: When declaring highly stylized functionality (such as operators), it is useful to adopt a naming convention for the parameters. For example, developers often use lhs and rhs (acronyms for left-hand side and right-hand side, respectively) for binary operators.

When you use the + operator on two expressions of type Hour, the Visual C# compiler automatically converts your code to a call to your operator + method. Take the following code example as an example.

```
Hour Example(Hour a, Hour b)
{
    return a + b;
}
```

The Visual C# compiler converts the previous code into code that resembles the following code example (this is pseudocode and not legal Visual C# syntax).

```
Hour Example(Hour a, Hour b)
{
    return Hour.operator +(a,b); // pseudocode
}
```

There is one final rule that you must follow when declaring an operator: at least one of the parameters must always be of the containing type. In the preceding operator + method example for the Hour class, one of the parameters, a or b, must be an Hour object. In this example, both parameters are Hour objects.

Operators follow the usual overloading rules, and you can overload an operator as many times as you want in a class as long as the Visual C# compiler can distinguish between each overload (the signatures must be unique in the class). For example, you can define an additional implementation of the operator + method to add an integer (a number of hours) to an Hour object—the first