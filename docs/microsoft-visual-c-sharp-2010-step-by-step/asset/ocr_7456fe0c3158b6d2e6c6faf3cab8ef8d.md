```
public int Side3Length
{
    set { this.side3Length = value; }
}
```

When you create an instance of a class, you can initialize it by specifying values for any public properties that have set accessors. This means that you can create `Triangle` objects and initialize any combination of the three sides, like this:

```
Triangle trl = new Triangle { Side3Length = 15 };
Triangle trl2 = new Triangle { Side1Length = 15, Side3Length = 20 };
Triangle trl3 = new Triangle { Side2Length = 12, Side3Length = 17 };
Triangle trl4 = new Triangle { Side1Length = 9, Side2Length = 12,
    Side3Length = 19 };
```

This syntax is known as an object initializer. When you invoke an object initializer in this way, the C# compiler generates code that calls the default constructor and then calls the set accessor of each named property to initialize it with the value specified. You can specify object initializers in combination with non-default constructors as well. For example, if the `Triangle` class also provided a constructor that took a single string parameter describing the type of triangle, you could invoke this constructor and initialize the other properties like this:

```
Triangle trl5 = new Triangle("Equilateral triangle") { Side1Length = 3,
    Side2Length = 3,
    Side3Length = 3 };
```

The important point to remember is that the constructor runs first and the properties are set afterward. Understanding this sequencing is important if the constructor sets fields in an object to specific values and the properties that you specify change these values.

You can also use object initializers with automatic properties, as you will see in the next exercise. In this exercise, you will define a class for modeling regular polygons, which contains automatic properties for providing access to information about the number of sides the polygon contains and the length of these sides.

# Define automatic properties, and use object initializers

+   1. In Visual Studio 2010, open the AutomaticProperties project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 15\AutomaticProperties folder in your Documents folder.

The AutomaticProperties project contains the Program.cs file, defining the Program class with the Main and DoWork methods that you saw in previous exercises.