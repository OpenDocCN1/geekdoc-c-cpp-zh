```
public class Circle : IGeometricShape
{
    public double Radius { get; set; }
    public double Circumference => 2 * Math.PI * Radius;
    public double Area => Math.PI * Radius * Radius;
}
```

```
IGeometricShape circle = new Circle { Radius = 1 };
Square square = ((Square)circle); // no compiler error
var side = square.Side;
```

The line marked with the comment will compile without errors, although we can see from the code that the circle variable contains a value of type Circle which can't be cast to the Square type. The compiler does not perform the static analysis necessary to determine that the circle variable will always contain a value of type Circle. It only checks the type of the variable. Since the compiler allows downcasting from the base type (the IGeometricShape interface) to a derived type (the Square type) as it might be valid for certain values of the variable, our code will compile.

Despite that, no data corruption will happen because of this invalid cast. At runtime, the compiled code will not execute. It will throw an InvalidCastException when it detects that the value in the circle variable can't be cast to the Square type. This is an example of dynamic type safety in C#. To avoid the exception being thrown at runtime, we can include our own type checking code and handle different types in a different way:

```
if (shape is Square)
{
    Square square = ((Square)shape);
    var side = square.Side;
}
```

```
if (shape is Circle)
{
    Circle circle = ((Circle)shape);
    var radius = circle.Radius;
}
```

Since object is the base type for all reference types in .NET, static type checking can