```
public class Circle
{
private double radius;
public double Area()
{return (Math.PI * radius * radius);}
public double Diameter()
{return (2 * radius);}
public double Circumference()
{return (2 * Math.PI * radius);}
public void setRadius(double r)
{radius = r;}
public double getRadius()
{return (radius);}
public Circle(double r)
{radius = r;}
}
```

58. Instantiate an object of the modified class Circle with a radius of 2 and another one with a radius of 4. Print the area, circumference and diameter of these objects to two decimal places. using System;

```
// /*put the class definition here*/
class Program
{
static void Main(string[] args)
{
Circle circle01 = new Circle(2);
Circle circle02 = new Circle(4);
Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
\n{1:0.00}\n{2:0.00}\n{3:0.00} respectively.", circle01.getRadius(),
circle01.Area(), circle01.Circumference(), circle01.Diameter());
Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
\n{1:0.00}\n{2:0.00}\n{3:0.00} respectively.", circle02.getRadius(),
circle02.Area(), circle02.Diameter(), circle02.Circumference());
Console.ReadKey();
}
}
```

# 59. Polymorphism

As seen earlier, the class Car is a descendant of the class Vehicle. If we have an object car01 of class Car, explain why is it valid to write the following code:

```
Vehicle v01 = car01;
```

The code in question is valid because it is a feature of polymorphism. Polymorphism is a characteristic of object oriented programming. One of the characteristics of polymorphism is that an object of a descendant class can be assigned to a variable that is of the same type as any of its ancestor classes.

# 60. Member modifiers

What does each of these member modifier keywords mean?

+   1. virtual
+   2. abstract
+   3. override
+   4. new
+   5. sealed
+   6. static

+   1. virtual – a virtual member is one that can be overridden in a descendant class (think of this keyword as saying “you have permission to override this member in descendant classes if you want”). The overridden version of the member is now the one that pertains to the overriding class and its descendant classes.
+   2. abstract – an abstract member is a member that is unimplemented (for example abstract methods have just a semicolon in the body) and it *must* be overridden in every non-abstract descendant class.
+   3. override – this is a keyword that is used to override an inherited *virtual*, *abstract* or *override* (i.e. you can re-