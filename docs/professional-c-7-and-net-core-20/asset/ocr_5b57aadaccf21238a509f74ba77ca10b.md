Old tuples can also be deconstructed to specific fields. The following example shows deconstructing the tuple t1 to the fields s, i, and b:

```
```csharp
static void TupleCompatibility()
{
    //...
    (string s, int i, bool b, Person p) = t1; // Deconstruct
    Console.WriteLine($"new tuple - string: {s}, number: {i}, bool: {b},
        Person: {p()}");
    //...
}
```
```

It's also possible to do this the other way around. New value tuples can be converted to tuples with the ToTuple method. Of course, then you need to specify the members using Item1, Item2, Item3, and so on.

```
```csharp
static void TupleCompatibility()
{
    // convert ValueTuple to Tuple
    (string s, int i, bool b, Person> t1 = t2.ToTuple();
    Console.WriteLine($"old tuple - string: {t1.Item1}, number: {t1.Item2}, " +
        $"bool: {t1.Item3}, Person: {t1.Item4}");
}
```
```

# # Infer Tuple Names

A new feature of C# 7.1 is the inference of tuple names. The Divide method declared earlier returns a tuple with the names result and remainder. The returned tuple is written to the variable t1 where these names are used to access the tuple fields. When you invoke the Divide method the second time, the tuple result is written to a tuple with the names res and rem. From the returned tuple, the result is written to res, and remainder is written to rem. t3 is created using a tuple literal where the res and rem fields are defined, and the values from tuple t1 are assigned accordingly. The fourth tuple in this example makes use of name inference. t4 is created using a tuple literal where the names are the same as names from tuple t1. Accessing the result and remainder fields without giving a name to the tuple members takes the same names as coming from t1. t4 also has members named result and remainder (code file Tuples/Program.cs):

```
```csharp
private static void TupleNames()
{
    var t1 = Divide(9, 4);
    Console.WriteLine($"{t1.result}, {t1.remainder}*");

    (int res, int rem) t2 = Divide(11, 3);
    Console.WriteLine($"{t2.res}, {t2.rem}");

    var t3 = (res: t1.result, rem: t1.remainder);

    // use inferred names
    var t4 = (t1.result, t1.remainder);
    Console.WriteLine($"{t4.result}, {t4.remainder}*");
}
```
```

> > NOTE Inference of tuple names requires at least C# 7.1. You need to specify this version using LangVersion in the csproj project file or by using the Project Settings in Visual Studio.