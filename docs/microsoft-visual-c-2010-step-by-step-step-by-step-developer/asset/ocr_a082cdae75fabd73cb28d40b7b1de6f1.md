+   2. In Solution Explorer, right-click the AutomaticProperties project, point to Add, and then click Class. In the Add New Item—AutomaticProperties dialog box, in the Name text box, type Polygon.cs and then click Add.

The Polygon.cs file, holding the Polygon class, is created and added to the project and appears in the Code and Text Editor window.

+   3. Add the automatic properties NumSides and SideLength, shown here in bold, to the Polygon class:

```
class Polygon
{
    public int NumSides { get; set; }
    public double SideLength { get; set; }
}
```

+   4. Add the following default constructor to the Polygon class:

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

+   5. Display the Program.cs file in the Code and Text Editor window.

+   6. Add the statements shown here in bold to the DoWork method:

```
static void DoWork()
{
    Polygon square = new Polygon();
    Polygon triangle = new Polygon { NumSides = 3 };
    Polygon pentagon = new Polygon { SideLength = 15.5, NumSides = 5 };
}
```

These statements create Polygon objects. The square variable is initialized by using the default constructor. The triangle and pentagon variables are also initialized by using the default constructor, and then this code changes the value of the properties exposed by the Polygon class. In the case of the triangle variable, the NumSides property is set to 3, but the SideLength property is left at its default value of 10.0. For the pentagon variable, the code changes the values of the SideLength and NumSides properties.