```
public interface IDisplay<T>
{
    void Show(T item);
}
```

code snippet Variance/IDisplay.cs

The ShapeDisplay class implements IDisplay<Shape> and uses a Shape object as an input parameter:

```
public class ShapeDisplay: IDisplay<Shape>
{
    public void Show(Shape s)
    {
        Console.WriteLine("{0} Width: {1}, Height: {2}", s.GetType().Name,
            s.Width, s.Height);
    }
}
```

code snippet Variance/ShapeDisplay.cs

Creating a new instance of ShapeDisplay returns IDisplay<Shape>, which is assigned to the shapeDisplay variable. Because IDisplay<T> is contra-variant, it is possible to assign the result to IDisplay<Rectangle> where Rectangle derives from Shape. This time the methods of the interface only define the generic type as input, and Rectangle fulfills all the requirements of a Shape:

```
static void Main()
{
    //...
    IDisplay<Shape> shapeDisplay = new ShapeDisplay();
    IDisplay<Rectangle> rectangleDisplay = shapeDisplay;
    rectangleDisplay.Show(rectangles[0]);
}
```

code snippet Variance/Program.cs

# GENERIC STRUCTS

Similar to classes, structs can be generic as well. They are very similar to generic classes with the exception of inheritance features. In this section you look at the generic struct Nullable<T>, which is defined by the .NET Framework.

An example of a generic struct in the .NET Framework is Nullable<T>. A number in a database and a number in a programming language have an important difference in their characteristics, as a number in the database can be null. A number in C# cannot be null. Int32 is a struct, and because structs are implemented as value types, they cannot be null. The problem exists not only with databases but also with mapping XML data to .NET types.

This difference often causes headaches and a lot of additional work to map the data. One solution is to map numbers from databases and XML files to reference types, because reference types can have a null value. However, this also means additional overhead during runtime.

With the structure Nullable<T>, this can be easily resolved. The following code segment shows a simplified version of how Nullable<T> is defined.

The structure Nullable<T> defines a constraint that the generic type T needs to be a struct. With classes as generic types, the advantage of low overhead would be gone, and because objects of classes can be null anyway, there's no point in using a class with the Nullable<T> type. The only overhead in addition to the T type defined by Nullable<T> is the hasValue Boolean field that defines whether the value is set or null. Other than that, the generic structure defines the read-only properties HasValue and Value and some operator overloads. The operator overload to cast the Nullable<T> type to T is defined as explicit because it can