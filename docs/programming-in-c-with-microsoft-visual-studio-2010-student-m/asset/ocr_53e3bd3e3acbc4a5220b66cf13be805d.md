```
foreach (TItem item in data)
{
    item.Print(); // item implements IPrintable, so it is safe
    // to call the Print method.
}
}
```

You can add a `where` clause for each type parameter that you define, and you can use multiple constraints on each type. You define multiple constraints by separating each constraint with a comma, like a class implementing multiple interfaces.

The following table summarizes the clauses that you can use to constrain a generic type.

| Constraint | Description |
| :--- | :--- |
| where T : struct | The type argument must be a value type. Any value type except Nullable can be specified. |
| where T : class | The type argument must be a reference type; this also applies to any class, interface, delegate, or array type. |
| where T : new() | The type argument must have a public parameterless constructor. When it is used together with other constraints, the new() constraint must be specified last. |
| where T : <base class name> | The type argument must be, or derive from, the specified base class. |
| where T : <interface name> | The type argument must be, or implement, the specified interface. Multiple interface constraints can be specified. The constraining interface can also be generic. |
| where T : U | The type argument that is supplied for T must be, or derive from, the argument that is supplied for U. This is called a naked type constraint. |

The following code example shows how to constrain two type parameters. The `T` type parameter must implement the `IComparable` and `IDisposable` interfaces. The `Y` type parameter must directly or indirectly derive from `T` (or be the same as `T`), and provide a default constructor.