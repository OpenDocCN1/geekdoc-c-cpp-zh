# The as operator

The as operator fulfills a similar role to is but in a slightly truncated manner. You use the as operator like this:

```
WrappedInt wi = new WrappedInt();
...
object o = wi;
WrappedInt temp = o as WrappedInt;
if (temp is not null)
{
    ... // Cast was successful
}
```

Like the is operator, the as operator takes an object and a type as its operands. The runtime attempts to cast the object to the specified type. If the cast is successful, the result is returned and, in this example, is assigned to the WrappedInt variable temp. If the cast is unsuccessful, the as operator evaluates to the null value and assigns that to temp instead.

> Note There's a little more to the is and as operators than is described here; Chapter 12 discusses them in greater detail.

# The switch statement revisited

If you need to check a reference against several types, you can use a series of if...else statements in conjunction with the is operator. The following example assumes that you have defined the Circle, Square, and Triangle classes. The constructors take the radius (radius) or side length (side) of the geometric shape as the parameter:

```
var c = new Circle(42);    // Circle of radius 42
var s = new Square(55);    // Square of side 55
var t = new Triangle(33);  // Equilateral triangle of side 33
...
object o = s;
if (o is Circle myCircle)
{
    ... // o is a Circle, a reference is available in myCircle
}
else if (o is Square mySquare)
{
    ... // o is a Square, a reference is available in mySquare
}
else if (o is Triangle myTriangle)
{
    ... // o is a Triangle, a reference is available in myTriangle
}
```