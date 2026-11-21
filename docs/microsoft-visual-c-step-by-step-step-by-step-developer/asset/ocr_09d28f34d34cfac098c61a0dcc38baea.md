In C#, all methods must be declared within a class. However, if you declare a method or a field as static, you can call the method or access the field by using the name of the class. No instance is required. This is how the Sqrt method of the Math class is declared:

```
class Math
{
    public static double Sqrt(double d)
    {
        ...
    }
    ...
}
```

You can invoke the Sqrt method like this:

```
double d = Math.Sqrt(42.24);
```

A static method does not depend on an instance of the class, and it cannot access any instance fields or instance methods defined in the class; it can use only fields and other methods that are marked as static.

# Creating a shared field

Defining a field as static makes it possible to create a single instance of a field that's shared among all objects created from a single class. (Nonstatic fields are local to each instance of an object.) In the following example, the static field NumCircles in the Circle class is incremented by the Circle constructor every time a new Circle object is created:

```
class Circle
{
    private int radius;
    public static int NumCircles = 0;

    public Circle() // default constructor
    {
        radius = 0;
        NumCircles++;
    }

    public Circle(int initialRadius) // overloaded constructor
    {
        radius = initialRadius;
        NumCircles++;
    }
}
```

All Circle objects share the same instance of the NumCircles field, so the statement NumCircles++; increments the same data every time a new instance is created. Notice that you cannot prefix NumCircles with the this keyword because NumCircles does not belong to a specific object.

You can access the NumCircles field from outside the class by specifying the Circle class rather than a Circle object, such as in the following example:

```
Console.WriteLine("Number of Circle objects: {0}", Circle.NumCircles));
```