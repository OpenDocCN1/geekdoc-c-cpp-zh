2. Modify the Rectangle class as follows:
class Rectangle : Polygon
{
    public override void Draw()
    {
        Console.WriteLine("Drawing: Rectangle");
    }
}

3. Add a new class, Triangle, as follows:
class Triangle : Polygon
{
    public override void Draw()
    {
        Console.WriteLine("Drawing: Triangle");
    }
}

4. Modify the Main method as follows:
static void Main(string[] args)
{
    List<Polygon> polygons = new List<Polygon>();
    polygons.Add(new Polygon());
    polygons.Add(new Rectangle());
    polygons.Add(new Triangle());

    foreach (Polygon p in polygons)
    {
        p.Draw();
    }
}

5. Select Debug > Start Without Debugging. A console window displays the drawing message for each polygon.

6. SAVE your project.

PAUSE. Leave the project open to use in the next exercise.

In this exercise, the definitions of the Polygon and the Rectangle class are simplified to emphasize the concept of polymorphism. The base class provides a single Draw method. The important thing to note here is the virtual keyword, which allows the derived classes to override the method. This is in contrast to the abstract keyword from the earlier examples in which the base class is not providing a default definition of the method.

Both the Rectangle and Triangle classes override the base class Draw method with their own definition by using the override keyword. The Main method generates the following output:

Drawing: Polygon
Drawing: Rectangle
Drawing: Triangle

The List<Polygon> data type is capable of storing a collection of objects that are of the Polygon type or types that derive from Polygon. The foreach loop is iterating over a collection of Polygon objects. The underlying type of the first object is Polygon, but the second and third objects in the collection are actually Rectangle and Triangle objects that just happen to be cast as a Polygon. The runtime will look at the actual underlying type and