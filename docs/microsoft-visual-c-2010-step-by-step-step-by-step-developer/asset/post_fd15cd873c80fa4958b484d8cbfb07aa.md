

```
// specify length for side1Length, default values for the others
public Triangle(int length1)
{
    this.side1Length = length1;
    this.side2Length = this.side3Length = 10;
}

// specify length for side1Length and side2Length,
// default value for side3Length
public Triangle(int length1, int length2)
{
    this.side1Length = length1;
    this.side2Length = length2;
    this.side3Length = 10;
}

// specify length for all sides
public Triangle(int length1, int length2, int length3)
{
    this.side1Length = length1;
    this.side2Length = length2;
    this.side3Length = length3;
}
```

Depending on how many fields a class contains and the various combinations you want to enable for initializing the fields, you could end up writing a lot of constructors. There are also potential problems if many of the fields have the same type: you might not be able to write a unique constructor for all combinations of fields. For example, in the preceding Triangle class, you could not easily add a constructor that initializes only the side1Length and side3Length fields because it would not have a unique signature; it would take two int parameters, and the constructor that initializes side1Length and side2Length already has this signature. One possible solution is to define a constructor that takes optional parameters, and specify values for the parameters as named arguments when you create a Triangle object. However, a better and more transparent solution is to initialize the private fields to their default values and define properties, like this:

```
public class Triangle
{
    private int side1Length = 10;
    private int side2Length = 10;
    private int side3Length = 10;

    public int Side1Length
    {
        set { this.side1Length = value; }
    }

    public int Side2Length
    {
        set { this.side2Length = value; }
    }

    public int Side3Length
    {
        set { this.side3Length = value; }
    }
}
```

When you create an instance of a class, you can initialize it by specifying values for any public properties that have set accessors. This means that you can create `Triangle` objects and initialize any combination of the three sides, like this:

```
Triangle tri1 = new Triangle { Side3Length = 15 };
Triangle tri2 = new Triangle { Side1Length = 15, Side3Length = 20 };
Triangle tri3 = new Triangle { Side2Length = 12, Side3Length = 17 };
Triangle tri4 = new Triangle { Side1Length = 9, Side2Length = 12,
    Side3Length = 18 };
```

This syntax is known as an object initializer. When you invoke an object initializer in this way, the C# compiler generates code that calls the default constructor and then calls the set accessor of each named property to initialize it with the value specified. You can specify object initializers in combination with non-default constructors as well. For example, if the `Triangle` class also provided a constructor that took a single string parameter describing the type of triangle, you could invoke this constructor and initialize the other properties like this:

```
Triangle tri5 = new Triangle("Equilateral triangle") { Side1Length = 3,
    Side2Length = 3,
    Side3Length = 3 };
```

The important point to remember is that the constructor runs first and the properties are set afterward. Understanding this sequencing is important if the constructor sets fields in an object to specific values and the properties that you specify change these values.

You can also use object initializers with automatic properties, as you will see in the next exercise. In this exercise, you will define a class for modeling regular polygons, which contains automatic properties for providing access to information about the number of sides the polygon contains and the length of these sides.

### Define automatic properties, and use object initializers

- 1. In Visual Studio 2010, open the AutomaticProperties project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 15\AutomaticProperties folder in your Documents folder.

The AutomaticProperties project contains the Program.cs file, defining the Program class with the Main and DoWork methods that you saw in previous exercises.

- 2. In Solution Explorer, right-click the AutomaticProperties project, point to Add, and then click Class. In the Add New Item—AutomaticProperties dialog box, in the Name text box, type Polygon.cs and then click Add.

The Polygon.cs file, holding the Polygon class, is created and added to the project and appears in the Code and Text Editor window.

- 3. Add the automatic properties NumSides and SideLength, shown here in bold, to the Polygon class:

```
class Polygon
{
    public int NumSides { get; set; }
    public double SideLength { get; set; }
}
```

- 4. Add the following default constructor to the Polygon class:

```
class Polygon
{
    ...
    public Polygon()
    {
        this.NumSides = 4;
        this.SideLength = 10.0;
    }
}
```

In this exercise, the default polygon is a square with sides 10 units long.

- 5. Display the Program.cs file in the Code and Text Editor window.

- 6. Add the statements shown here in bold to the DoWork method:

```
static void DoWork()
{
    Polygon square = new Polygon();
    Polygon triangle = new Polygon { NumSides = 3 };
    Polygon pentagon = new Polygon { SideLength = 15.5, NumSides = 5 };
}
```

These statements create Polygon objects. The square variable is initialized by using the default constructor. The triangle and pentagon variables are also initialized by using the default constructor, and then this code changes the value of the properties exposed by the Polygon class. In the case of the triangle variable, the NumSides property is set to 3, but the SideLength property is left at its default value of 10.0. For the pentagon variable, the code changes the values of the SideLength and NumSides properties.

- 7. Add the following code to the end of the DoWork method:

```
static void DoWork()
{
    ...
    Console.WriteLine("Square: number of sides is {0}, length of each side is {1}",
        square.NumSides, square.SideLength);
    Console.WriteLine("Triangle: number of sides is {0}, length of each side is {1}",
        triangle.NumSides, triangle.SideLength);
    Console.WriteLine("Pentagon: number of sides is {0}, length of each side is {1}",
        pentagon.NumSides, pentagon.SideLength);
}
```

These statements display the values of the NumSides and SideLength properties for each Polygon object.

- 8. On the Debug menu, click Start Without Debugging.

Verify that the program builds and runs, writing the message shown here to the console:

![](img/d9ef2aad03011fc9c19e1bfdac39751d_342_0.png)

- 9. Press the Enter key to close the application and return to Visual Studio 2010.

In this chapter, you saw how to create and use properties to provide controlled access to data in an object. You also saw how to create automatic properties and how to use properties when initializing objects.

- If you want to continue to the next chapter
  - Keep Visual Studio 2010 running, and turn to Chapter 16.
- If you want to exit Visual Studio 2010 now
  - On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 15 Quick Reference

| To | Do this |
| :--- | :--- |
| Declare a read/write property for a structure or class | Declare the type of the property, its name, a get accessor, and a set accessor. For example:
struct ScreenPosition
{
    ...
    public int X
    {
        get { ... }
        set { ... }
    }
    ...
} |
| Declare a read-only property for a structure or class | Declare a property with only a get accessor. For example:
struct ScreenPosition
{
    ...
    public int X
    {
        get { ... }
    }
    ...
} |
| Declare a write-only property for a structure or class | Declare a property with only a set accessor. For example:
struct ScreenPosition
{
    ...
    public int X
    {
        set { ... }
    }
    ...
} |
| Declare a property in an interface | Declare a property with just the get or set keyword, or both. For example:
interface IScreenPosition
{
    int X { get; set; } // no body
    int Y { get; set; } // no body
} |

