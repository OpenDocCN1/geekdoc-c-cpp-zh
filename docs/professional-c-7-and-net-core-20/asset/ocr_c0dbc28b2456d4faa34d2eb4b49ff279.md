```
int remainder = dividend % divisor;
return (result, remainder);
}
```

The result is deconstructed into the result and remainder variables:

```
private static void ReturningTuples()
{
    (int result, int remainder) = Divide(7, 2);
    Console.WriteLine($"{7} / 2 - result: {result}, remainder: {remainder}");
}
```

> NOTE Using tuples, you can avoid declaring method signatures with out parameters. out parameters cannot be used with async methods; this restriction does not apply with tuples.

# Behind the Scenes

Using the new tuple syntax, the C# compiler creates ValueTuple structures behind the scenes. .NET defines multiple ValueTuple structures for one to seven generic parameters, and another one where the eighth parameter can be another tuple. Using a tuple literal results in an invocation of tuple.Create. The Tuple structure defines fields named Item1, Item2, Item3, and so on to access all the items (code file Tuples/Program.cs):

```
private static void BehindTheScenes()
{
    (string s, int i) t1 = ("magic", 42); // tuple literal
    Console.WriteLine($"[{t1.Item1}, {t1.Item2}]");
    ValueTuple<string, int> t2 = ValueTuple.Create("Magic", 42);
    Console.WriteLine($"[{t2.Item1}, {t2.Item2}]");
}
```

How does the naming of the fields come from returning tuples from methods? A method signature, as shown here with the Divide method,

```
public static (int result, int remainder) Divide(int dividend, int divisor)
```

is translated to the return of a ValueTuple with the TupleElementNames attribute for the return type:

```
[return: TupleElementNames(new string[] { "result", "remainder" })]
public static ValueTuple<int, int> Divide(int dividend, int divisor)
```

When using this manner of invoking the method, the compiler reads the information from the attribute to match the names to the ItemX fields. With the invocation, the ItemX fields are used instead of the nicer names.

With the automatic usage of the TupleElementNames attribute, a method returning a tuple can be declared inside a library (code file TuplesLib/SimpleMath.cs):

```
public class SimpleMath
{
    public static (int result, int remainder) Divide(int dividend, int divisor)
    {
        int result = dividend / divisor;
        int remainder = dividend % divisor;
        return (result, remainder);
    }
}
```