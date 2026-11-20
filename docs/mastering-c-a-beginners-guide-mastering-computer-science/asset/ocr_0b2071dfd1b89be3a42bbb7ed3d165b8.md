Objects group state and behavior, and methods represent the behavioral part of the objects:

```
using System;
public class Circle
{
    private int radius;
    public void SetRadius(int radius)
    {
        this.radius = radius;
    }
    public double Area()
    {
        return this.radius * this.radius *
        Math.PI;
    }
}
public class Methods
{
    static void Main()
    {
        Circle c = new Circle();
        c.SetRadius(5);
        Console.WriteLine(c.Area());
    }
}
```

We have a Circle class in the code example. We define two methods.

+   1. private int radius: We have one member field. It is the radius of the circle. The private keyword is an access specifier. It explains that the variable is restricted to the outside world. If we want to modify this variable