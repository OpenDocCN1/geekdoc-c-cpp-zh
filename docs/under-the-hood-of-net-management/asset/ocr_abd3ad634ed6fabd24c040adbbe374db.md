This ability is useful for writing reusable delegates, but oftentimes delegates are scoped within a method. The concept of anonymous methods shown in Listing 4-43 was introduced as an alternative to named methods.

```
public delegate void Function(string info);

public void CallFunction()
{
    Function function = delegate(string info) { Debug.WriteLine(info); };
    function("This method is anonymous");
}
```

**Listing 4-43:** Associating an anonymous method with a delegate.

More innovations in the .NET languages took place, and anonymous functions were introduced. Lambda expressions further reduced the amount of typing necessary to create a delegate. In addition, standardized, generic delegate types were introduced to the .NET framework to easily create delegates when necessary. Delegates without return types are known as Actions, and those with return types are known as Funcs. The last generic parameter of a Func type is the return type.

```
Action<string> function = info => Debug.WriteLine(info);
function("Created from a lambda");
```

**Listing 4-44:** A simple lambda action.

Despite the progression of delegate usage in the .NET languages, the story behind the scenes remains largely the same. The compiler creates a static delegate definition and a named method, and places the code contained within the lambda expression inside of that named method. It then creates the delegate, if it does not already exist, and calls it. Anonymous methods and functions are really just syntactic sugar.