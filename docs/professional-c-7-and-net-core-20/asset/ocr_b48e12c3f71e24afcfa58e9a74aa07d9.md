The library is used from the console application where the result and remainder names are directly available:

```
private static void UseLibrary()
{
    var t = SimpleMath.Divide(5, 3);
    Console.WriteLine($"result: {t.result}, remainder: {t.remainder}");
}
```

Whereas the older Tuple type is a class, the new ValueTuple is a struct. This reduces the work needed by the garbage collector as value types are stored on the stack. The old Tuple type is implemented as an immutable class with read-only properties. With the new ValueTuple, the members are public fields. Public fields make this type mutable (code file Tuples/Program.cs):

```
static void Mutability()
{
    // old tuple is a immutable reference type
    Tuple<string, int> t1 = Tuple.Create("old tuple", 42);
    // t1.Item1 = "new string"; // not possible with Tuple

    // new tuple is a mutable value type
    (string s, int t) t2 = ("new tuple", 42);
    t2.s = "new string";
    t2.t = 43;
    t2.++;

    Console.WriteLine($"new string: {t2.s}, int: {t2.t}");
}
```

> NOTE It looks like Microsoft broke some rules with ValueTuple: Structs should be immutable, and fields should not be declared public. However, the new tuples can be compared to simple value types such as int and long; breaking the rules with tuples is completely excusable to also get best performance optimizations.

# Compatibility of ValueTuple with Tuple

The older tuple types haven't been used much because of the unkind naming. However, for programs using the Tuple type, there's an easy conversion to a ValueTuple.

The Tuple type can be converted to a ValueTuple by invoking the ToValueTuple extension method. As the old Tuple type doesn't offer the nicer names, you need to define the names with parentheses (code file Tuples/Program.cs):

```
static void TupleCompatibility()
{
    // convert Tuple to ValueTuple
    Tuple<string, int, bool> t1 = Tuple.Create("a string", 42, true,
        new Person("Katharina", "Nagel"));
    Console.WriteLine($"old tuple - string: {t1.Item1}, number: {t1.Item2},"
        + $" bool: {t1.Item3}, person: {t1.Item4}");
    (string s, int i, bool b, Person p) t2 = t1.ToValueTuple();
    Console.WriteLine($"new tuple - string: {t2.s}, number: {t2.i}, bool: {t2.b},"
        + $" person: {t2.p}");
    // ...
}
```