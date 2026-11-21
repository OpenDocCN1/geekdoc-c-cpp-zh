```
{
    return String.Format(
        "Width = {0}, Length = {1}",
        Width, Length);
}
```

# Casting Between Types

The runtime allows you to convert an object to any of its base types. This process is also called as casting.

The derived classes have an "is-a" relationship with the base class. For example, we can say that the Rectangle is a Polygon. An object of the Rectangle class has effectively three data types in this case; the object is a Rectangle, the object is also a Polygon, and the object is also of type Object. As the previous section pointed out, everything implicitly inherits from System.Object.

The runtime allows you to cast an object to its class or to any of its base classes. For example you can say:

```
Polygon p = new Rectangle(10, 20);
```

Here a new Rectangle object is created and is cast to its base type Polygon. C# doesn't require any special syntax here because a cast to base type is considered safe conversion. This is also referred to as an implicit cast.

Cast is also possible the other way round. For example, you can say:

```
Object o = new Rectangle(10, 20);
```

...

```
Rectangle r = (Rectangle) o;
```

Here a Rectangle object is first assigned to an Object (the ultimate base class) and the resultant object is then cast back as a Rectangle. When the latter assignment happens, an explicit cast is required because you are converting a more general object to a less general object. An explicit cast is performed by placing the class name in parenthesis in front of an expression. The runtime checks if the value of o is compatible with the Rectangle class. If at execution time the value of variable o is not compatible with the Rectangle class, the runtime throws a System.InvalidCastException.

# The is Operator

To avoid runtime errors, such as the InvalidCastException, the is operator can be used to check if the cast is allowed before actually performing the cast:

```
if (o is Rectangle)
{
    Rectangle r = (Rectangle) o;
}
```

Here the runtime will check the value of the object o. The cast statement is executed only if o contains a Rectangle object or something that inherits from Rectangle.