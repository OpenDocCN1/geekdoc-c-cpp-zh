
**Tip** Unlike variables declared in a method, which are not initialized by default, the fields in a class are automatically initialized to 0, false, or null depending on their type. However, it is still good practice to provide an explicit means of initializing fields.

## Naming and Accessibility

The following recommendations relate to the naming conventions for fields and methods based on the accessibility of class members:

- Identifiers that are public should start with a capital letter. For example, Area starts with “A” (not “a”) because it’s public. This system is known as the PascalCase naming scheme (because it was first used in the Pascal language).
- Identifiers that are not public (which include local variables) should start with a lowercase letter. For example, radius starts with “r” (not “R”) because it’s private. This system is known as the camelCase naming scheme.

There’s only one exception to this rule: class names should start with a capital letter, and constructors must match the name of their class exactly; therefore, a private constructor must start with a capital letter.

**Important** Don’t declare two public class members whose names differ only in case. If you do, developers using other languages that are not case sensitive, such as Microsoft Visual Basic, will not be able to use your class.

## Working with Constructors

When you use the new keyword to create an object, the runtime has to construct that object by using the definition of the class. The runtime has to grab a piece of memory from the operating system, fill it with the fields defined by the class, and then invoke a constructor to perform any initialization required.

A constructor is a special method that runs automatically when you create an instance of a class. It has the same name as the class, and it can take parameters, but it cannot return a value (not even void). Every class must have a constructor. If you don’t write one, the compiler automatically generates a default constructor for you. (However, the compiler-generated default constructor doesn’t actually do anything). You can write your own default constructor quite easily—just add a public method with the same name as the class that does not return value.

The following example shows the Circle class with a default constructor that initializes the radius field to 0:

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

## Overloading Constructors

You're almost finished, but not quite. You can now declare a Circle variable, point it to a newly created Circle object, and then call its Area method. However, there is still one last problem. The area of all Circle objects will always be 0 because the default constructor sets the radius to 0 and it stays at 0; the radius field is private, and there is no easy way of changing its value after it has been initialized. However, you should realize that a constructor is just a special kind of method and that it—like all methods—can be overloaded. Just as there are several versions of the Console.WriteLine method, each of which takes different parameters, so too can you write different versions of a constructor. You can add a constructor to the Circle class, with the radius as its parameter, like this:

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

> Note The order of the constructors in a class is immaterial: you can define constructors in whatever order you feel most comfortable with.

You can then use this constructor when creating a new Circle object, like this:

```
Circle c;
c = new Circle(45);
```

When you build the application, the compiler works out which constructor it should call based on the parameters that you specify to the new operator. In this example, you passed an int, so the compiler generates code that invokes the constructor that takes an int parameter.

You should be aware of a quirk of the C# language: if you write your own constructor for a class, the compiler does not generate a default constructor. Therefore, if you've written your own constructor that accepts one or more parameters and you also want a default constructor, you'll have to write the default constructor yourself.

## Partial Classes

A class can contain a number of methods, fields, and constructors, as well as other items discussed in later chapters. A highly functional class can become quite large. With C#, you can split the source code for a class into separate files so that you can organize the definition of a large class into smaller, easier to manage pieces. This feature is used by Microsoft Visual Studio 2010 for Windows Presentation Foundation (WPF) applications, where the source code that the developer can edit is maintained in a separate file from the code that is generated by Visual Studio whenever the layout of a form changes.

When you split a class across multiple files, you define the parts of the class by using the `partial` keyword in each file. For example, if the `Circle` class is split between two files called `circ1.cs` (containing the constructors) and `circ2.cs` (containing the methods and fields), the contents of `circ1.cs` look like this:

```
partial class Circle
{
    public Circle() // default constructor
    {
        this.radius = 0;
    }

    public Circle(int initialRadius) // overloaded constructor
    {
        this.radius = initialRadius;
    }
}
```

The contents of circ2.cs look like this:

```
partial class Circle
{
    private int radius;

    public double Area()
    {
        return Math.PI * this.radius * this.radius;
    }
}
```

When you compile a class that has been split into separate files, you must provide all the files to the compiler.

> **Note** You can define partial interfaces and structs in the same way.

In the following exercise, you will declare a class that models a point in two-dimensional space. The class will contain two private fields for holding the x and y coordinates of a point and will provide constructors for initializing these fields. You will create instances of the class by using the new keyword and calling the constructors.

## Write constructors and create objects

1. Start Visual Studio 2010 if it is not already running.

2. Open the Classes project located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 7\Classes folder in your Documents folder.

3. In Solution Explorer, double-click the file Program.cs to display it in the Code and Text Editor window.

4. Locate the Main method in the Program class.

The Main method calls the DoWork method, wrapped in a try block and followed by a catch handler. With this try/catch block, you can write the code that would typically go inside Main in the DoWork method instead, safe in the knowledge that it will catch and handle any exceptions.

5. Display the file Point.cs in the Code and Text Editor window.

This file defines a class called Point, which you will use to represent the location of a point defined by a pair of x and y coordinates. The Point class is currently empty.

6. Return to the Program.cs file, and locate the DoWork method of the Program class. Edit the body of the DoWork method, and replace the // to do comment with the following statement:

```
Point origin = new Point();
```

7. On the Build menu, click Build Solution.

The code builds without error because the compiler automatically generates the code for a default constructor for the Point class. However, you cannot see the C# code for this constructor because the compiler does not generate any source language statements.

8. Return to the Point class in the file Point.cs. Replace the // to do comment with a public constructor that accepts two int arguments called x and y and that calls the Console.WriteLine method to display the values of these arguments to the console, as shown in bold type in the following code example. The Point class should look like this:

```
class Point
{
    public Point(int x, int y)
    {
        Console.WriteLine("x:{0}, y:{1}", x, y);
    }
}
```
