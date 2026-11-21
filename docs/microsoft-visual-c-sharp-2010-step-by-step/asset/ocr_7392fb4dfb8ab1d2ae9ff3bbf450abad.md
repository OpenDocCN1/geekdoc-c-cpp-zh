a value. The following example shows the Circle class with a default constructor that initializes the radius field to 0:

```
class Circle
{
    private int radius;
    public Circle() // default constructor
    {
        radius = 0;
    }
    public double Area()
    {
        return Math.PI * radius * radius;
    }
}
```

> Note In C# parlance, the default constructor is a constructor that does not take any parameters. It does not matter whether the compiler generates it or you write it; it is still the default constructor. You can also write non-default constructors (constructors that do take parameters), as you will see in the upcoming section titled “Overloading Constructors.”

In this example, the constructor is marked as public. If this keyword is omitted, the constructor will be private (just like any other methods and fields). If the constructor is private, it cannot be used outside the class, which prevents you from being able to create Circle objects from methods that are not part of the Circle class. You might therefore think that private constructors are not that valuable. However, they do have their uses, but they are beyond the scope of the current discussion.

You can now use the Circle class and exercise its Area method. Notice how you use dot notation to invoke the Area method on a Circle object:

```
Circle c;
c = new Circle();
double areaOfCircle = c.Area();
```

# Overloading Constructors

You’re almost finished, but not quite. You can now declare a Circle variable, point it to a newly created Circle object, and then call its Area method. However, there is still one last problem. The area of all Circle objects will always be 0 because the default constructor sets the radius to 0 and it stays at 0; the radius field is private, and there is no easy way of changing its value after it has been initialized. However, you should realize that a constructor is just