```
{
    public override double Area() => 1.720477401 * Math.Pow(length,2);
    public override double Perimeter() => length * 5;
    public Pentagon(double x) : base(x){}
}
public class Hexagon : Shape
{
    public override double Area() => 2.598076211 * Math.Pow(length, 2);
    public override double Perimeter() => length * 6;
    public Hexagon(double x) : base(x){}
}
```

70. Instantiate an object of each of class Circle, Triangle, Square, Pentagon, Hexagon, each with a side length/radius of 6.2. Put each of them into a List<Shape> object named shapelist.

```
using System;
using System.Collections.Generic; // for the List<T> class

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Circle circle01 = new Circle(6.2);
            Triangle triangle01 = new Triangle(6.2);
            Square square01 = new Square(6.2);
            Pentagon pentagon01 = new Pentagon(6.2);
            Hexagon hexagon01 = new Hexagon(6.2);

            List<Shape> shapelist = new List<Shape>();
            shapelist.Add(circle01); shapelist.Add(triangle01); shapelist.Add(square01);
            shapelist.Add(pentagon01); shapelist.Add(hexagon01);
            Console.ReadKey();
        }
    }
}
```

Note: The usage of List<Shape> in this exercise is to show you that you can put an object of a derived class into a collection which has the same type as its ancestor class, without the need to cast the object that you are putting in.

71. Extending the answer above, using a foreach loop go through the list created and print out the following data about each item in the list: 1. The class of the item (Use instance method object.GetType()) 2. Its area (to two decimal places) 3. Its perimeter (to two decimal places) Add the following code to Main:

```
foreach (Shape z in shapelist)
{
    Console.WriteLine();
    Console.WriteLine("Object class = {0:0.00}", z.GetType().Name);
    Console.WriteLine("Its area = {0:0.00}", z.Area());
    Console.WriteLine("Its perimeter = {0:0.00}", z.Perimeter());
}
```

In C# 6.0 this solution can be written as follows: (Ensure that you have using static System.Console; as part of your using declarations):

```
foreach (Shape z in shapelist)
{
    WriteLine();
    WriteLine($"{z.GetType().Name:0.00}");
```