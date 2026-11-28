```
```csharp
static Point Method2(Point a)
{
    Console.WriteLine($"Method2 - start: x = {a.X}, y = {a.Y}");
    a.X = 1; // will not compile
    a = new Point(1, a.Y);
    Console.WriteLine($"Method2 - end: x = {a.X}, y = {a.Y}");
    return a;
}
```
```

The console output will now be as expected:

```
Method1 - start: x = 0, y = 0
Method2 - start: x = 0, y = 0
Method2 - end: x = 1, y = 0
Method1 - end: x = 1, y = 0
```

Because a struct is a value type, its value cannot be set to null. A newly created struct will always have all its fields set to their default value:

```
```csharp
Point nullValue = null; // will not compile
Point defaultValue = default(Point); // will set all fields to
default value
var x = defaultValue.X; // will set x to 0
var y = defaultValue.Y; // will set y to 0
```
```

Since structs can't have a custom default (parameterless) constructor defined, there's no way to change this default initialization. Invoking the parameterless constructor is equivalent to using the default expression for that struct.

```
```csharp
Point defaultValue = new Point(); // equivalent to default
```
```

Of course, custom parameterized constructors are supported and can set the initial value of all fields to any value.