Having added a public constructor, you can now use the Circle class and exercise its Area method. Notice how you use dot notation to invoke the Area method on a Circle object:

```
Circle c;
c = new Circle();
double areaOfCircle = c.Area();
```

# Overloading constructors

You can now declare a Circle variable, use it to reference a newly created Circle object, and then call its Area method. However, there is one last problem: The area of all Circle objects will always be 0, because the default constructor sets the radius to 0. Moreover, the radius field is private, and there is no easy way to change its value after it has been initialized.

A constructor is just a special kind of method, and like all methods, it can be overloaded. Just as there are several versions of the Console.WriteLine method, each of which takes different parameters, you can write different versions of a constructor. So, you can add another constructor to the Circle class with a parameter that specifies what radius to use, like this:

```
class Circle
{
 private int radius;
 public Circle() // default constructor
 {
 radius = 0;
 }
 public Circle(int initialRadius) // overloaded constructor
 {
 radius = initialRadius;
 }
 public double Area()
 {
 return Math.PI * radius * radius;
 }
}
```

![](bbox=[0.1, 0.67, 0.13, 0.71])

> Note. The order of the constructors in a class is immaterial; you can define constructors in the order you feel most comfortable with.

You can then use this constructor when you create a new Circle object, such as in the following:

```
var c = new Circle(45);
```

When you build the application, the compiler determines which constructor it should call based on the parameters that you specify to the new operator. In this example, you passed an int, so the compiler generates code that invokes the constructor that takes an int parameter.