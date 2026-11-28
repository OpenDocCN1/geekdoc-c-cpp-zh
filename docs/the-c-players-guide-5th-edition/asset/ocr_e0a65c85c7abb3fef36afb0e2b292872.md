# # LEVEL 41

# ## OPERATOR OVERLOADING

# Speedrun

+   - Operator overloading lets you define how certain operators work for types you make: +, -, *, /, %, ++, --, ==, !=, <=, >=, <, >. For example: `public static Point operator +(Point p1, Point p2) => new Point(p1.X + p2.X, p1.Y + p2.Y);`
+   - All operators must be public and static.
+   - Indexers let you define how the indexing operator works for your type with property-like syntax: `public double this[int index] { get => items[index]; set => items[index] = value; }`
+   - Custom conversions allow the system to cast to or from your type: `public static implicit operator Point3(Point2 p) => new Point3(p.X, p.Y, 0);`
+   - Custom conversions can be implicit or explicit. Use `implicit` when no data is lost; use `explicit` when data is lost.

The built-in types have some features that our types have been missing so far. For example, with `int`, you can do addition with the `+` operator:

```
```csharp
int a = 2;
int b = 3;
int c = a + b;
```
```

With arrays, lists, and dictionaries, you can use the indexing operator:

```
```csharp
int[] numbers = new int[] { 1, 2, 3 };
numbers[1] = 88;
Console.WriteLine(numbers[1]);
```
```

And you can cast from certain types to others. This code casts a `char` to a `short`:

```
```csharp
char theLetterA = 'a';
short theNumberA = (short)theLetterA;
```
```

You can define how operators, indexers, and casting conversions work for the types you create. That is the topic of this level.