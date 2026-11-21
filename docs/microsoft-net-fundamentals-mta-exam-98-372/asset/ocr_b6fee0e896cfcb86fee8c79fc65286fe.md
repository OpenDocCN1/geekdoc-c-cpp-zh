```
public double GetArea()
{
    return length * width;
}
```

+   2. Modify the code of the Program class to the following code:

```
class Program
{
    static void Main(string[] args)
    {
        Rectangle rect = new Rectangle();
        rect.Length = 10.0;
        rect.Width = 20.0;
        double area = rect.GetArea();
        Console.WriteLine(
            "Area of Rectangle: {0}", area);
    }
}
```

+   3. Select Debug > Start Without Debugging. A console window displays the area of the rectangle.

+   4. SAVE your project.

PAUSE. Leave the project open to use in the next exercise.

In this exercise, you have modified the Rectangle class to introduce two properties, Length and Width. The properties are very often defined with a public access modifier. If you closely look at the code for Length, the get accessor simply returns the value of the data field length. However, the set accessor checks for the new value being assigned to the property (using the value keyword) and modifies the data field length only if the value is positive. The private fields Length and width are also called backing fields for the properties that respectively expose them.

> TAKE NOTE
> The usual programming pattern is that all the data fields of a class should be declared private, and that the access to these private fields should be provided via public properties that check the data values for validity.

The Rectangle class also does not declare any explicit constructor. In this case, the users of the class (the Main method) must use the default constructor and rely on properties to initialize the class data.

The Main method uses the properties Length and Width to set the data for the rect object. If you try to set either Length or Width to a negative value, it will be ignored; in that case, the data fields will still have their original values of 0.

While defining properties, you can exclude either the get or set accessor. If you don't include a set accessor, you don't provide a way to set the value of the property; as a result, you have a read-only property. In contrast, if you don't include the get accessor, you don't provide a way to get the value of the property. As a result, you have a write-only property.

# Auto Implemented Properties

Auto implemented properties enable you to quickly specify a property of a class without having to write code to Get and Set the property.

C# introduced auto-implemented properties beginning with version 3 to simplify the property declaration when there is no additional logic specified in the get and the set accessors.