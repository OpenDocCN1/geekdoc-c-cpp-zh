
Draw() function doesn't create a new Pen object each time it is called. A positive side effect is that adding the ability to draw using different line styles will now be a piece of cake, because all that's needed is to change the pen's properties.

## Standard Pens

Sometimes, you don't want full flexibility to change the properties of a Pen object you use. In this case, you can use the System::Drawing::Pens class that defines a large number of standard pens that draw a line of width 1 in a given color. For example, Pens::Black and Pens::Beige are standard pens that draw in black and beige, respectively. Note that you cannot modify a standard pen — what you see is what you get. Consult the documentation for the Pens class for the full list of standard pen colors.

## Defining a Rectangle

Add the definition of the class encapsulating CLR Sketcher rectangles to Elements.h:

```
public ref class Rectangle : Element
{
protected:
    int width;
    int height;

public:
    Rectangle(Color color, Point p1, Point p2)
    {
        pen = gcnew Pen(color);
        this->color = color;
        position = Point(Math::Min(p1.X, p2.X), Math::Min(p1.Y, p2.Y));
        width = Math::Abs(p1.X - p2.X);
        height = Math::Abs(p1.Y - p2.Y);
        boundRect = System::Drawing::Rectangle(position, Size(width, height));
    }

    virtual void Draw(Graphics^ g) override
    {
        g->DrawRectangle(pen, position.X, position.Y, width, height);
    }
}
```

A rectangle is defined by the top-left corner position and the width and height so you have defined class members to store these. As in the MFC version of Sketcher, you need to figure out the coordinates of the top-left corner from the points supplied to the constructor. Here, you define the value of the inherited boundRect member of the class as a System::Drawing::Rectangle using a constructor that accepts a Point object specifying the top-left corner as the first argument. The second argument is a System::Drawing::Size object encapsulating the width and height of the rectangle. The Draw() function draws the rectangle on the form using the DrawRectangle() function for the Graphics object, g, which is passed to the Draw() function.

## Defining a Circle

The definition of the Circle class in Elements.h is also very straightforward:

```
public ref class Circle : Element
{
protected:
    int width;
    int height;

public:
    Circle(Color color, Point center, Point circum)
    {
        pen = gcnew Pen(color);
        this->color = color;
        int radius = safe_cast<int>(Math::Sqrt(
            (center.X-circum.X)*(center.X-circum.X) +
            (center.Y-circum.Y)*(center.Y-circum.Y)));
        position = Point(center.X - radius, center.Y - radius);
        width = height = 2*radius;
        boundRect = System::Drawing::Rectangle(position, Size(width, height));
    }

    virtual void Draw(Graphics^ g) override
    {
        g->DrawEllipse(pen, position.X, position.Y, width, height);
    }
};
```

The two points that are passed to the constructor are the center and a point on the circumference of the circle. The radius is the distance between these two points, and the Math::Sqrt() function calculates this. You need the width and height of the rectangle enclosing the circle to draw it, and the value of each of these is twice the radius. To draw the circle, you use the DrawEllipse() function for the Graphics object, g.

## Defining a Curve

A class to represent a curve is a little trickier, as you will draw it as a series of line segments joining a set of points. As in the MFC version of Sketcher, you need a way to store an arbitrary number of points in a Curve object. An STL/CLR container looks to be a promising solution, and a vector<Point> container is a good choice for storing the points on a curve. Here's how the Curve class definition looks based on that:

```
public ref class Curve : Element
{
private:
    vector<Point>^ points;

public:
    Curve(Color color, Point p1, Point p2)
    {
        pen = gcnew Pen(color);
        this->color = color;
        points = gcnew vector<Point>();
        position = p1;
        points->push_back(p2 - Size(position));

        // Find the minimum and maximum coordinates
        int minX = p1.X < p2.X ? p1.X : p2.X;
        int minY = p1.Y < p2.Y ? p1.Y : p2.Y;
        int maxX = p1.X > p2.X ? p1.X : p2.X;
        int maxY = p1.Y > p2.Y ? p1.Y : p2.Y;
        int width = Math::Max(2, maxX - minX);
        int height = Math::Max(2, maxY - minY);
        boundRect = System::Drawing::Rectangle(minX, minY, width, height);
    }

    // Add a point to the curve
    void AddPoint(Point p)
    {
        points->push_back(p - Size(position));

        // Modify the bounding rectangle to accommodate the new point
        if(p.X < boundRect.X)
        {
            boundRect.Width = boundRect.Right - p.X;
            boundRect.X = p.X;
        }
        else if(p.X > boundRect.Right)
        {
            boundRect.Width = p.X - boundRect.Left;
        }

        if(p.Y < boundRect.Y)
        {
            boundRect.Height = boundRect.Bottom - p.Y;
            boundRect.Y = p.Y;
        }
        else if(p.Y > boundRect.Bottom)
        {
            boundRect.Height = p.Y - boundRect.Top;
        }
    }

    virtual void Draw(Graphics^ g) override
    {
        Point previous(position);
        Point temp;
        for each(Point p in points)
        {
            temp = position + Size(p);
            g->DrawLine(pen, previous, temp);
            previous = temp;
        }
    }
};
```

Don't forget to add a #include directive for the cliext/vector header to Elements.h. You will also need a using directive for the cliext namespace.

You create a Curve object initially from the first two points on the curve. The first point, p1, defines the position of the curve, so you store it in position. Because you draw the curve relative to the origin, the second point must be specified relative to position, so you calculate this by subtracting a Size object you construct from p2 and store the result in the points container. The addition and subtraction operators that the Point class defines provide for adding or subtracting a Size object, respectively. Size is a value class with properties Width and Height, typically of a rectangle. Width is treated as the X component and Height as the Y component for the purposes of the addition and subtraction operators in the Point class. You add subsequent points to the vector<Point> container by calling the Add() member function after modifying the coordinates of each point so it is defined relative to position.

The constructor creates the initial bounding rectangle for the curve from the first two points by obtaining the minimum and maximum coordinate values and using these to determine the top-left point coordinates and the width and height of the rectangle, respectively. A curve could conceivably be a vertical or horizontal line that would result in a width or height of 0, so the width and height are always set to at least 2. The Add() function updates the object referenced by boundRect to accommodate the new point that it adds to the container.

The Right property of a System::Drawing::Rectangle object corresponds to the sum of the x coordinate for the top-left position and the width. The Bottom property is the sum of the y coordinate and the height. These properties are get-only. There are also Left and Top properties that are get-only, and these correspond to the x coordinate of the left edge and the y coordinate of the top edge of the rectangle, respectively. The x, y, Width, and Height properties of a System::Drawing::Rectangle object are the x and y coordinates of the top-left corner and the width and height, respectively; you can get and set these properties.

You commence drawing the curve in the Draw() method by first initializing the previous variable to position, which defines the start point for the first line segment. You then iterate through the points in the points container, obtaining the absolute coordinates of each point by adding a Size object constructed from p to position. The DrawLine() member of the Graphics object draws the line; then, you store the last absolute point in previous so it becomes the first point for the next line segment. You will be able to improve this rather cumbersome mechanism for drawing a curve considerably in the next chapter.

## Implementing the MouseMove Event Handler

The MouseMove event handler creates a temporary Element object of the current type. Add a private member, tempElement, to the Form1 class of type Element^ to store the reference to the temporary element, and initialize it to nullptr in the initialization list for the Form1 constructor. This temporary element will be stored eventually in the sketch by the MouseUp event handler, because the MouseUp event signals the end of a drawing process for an element, but you'll deal with this in the next chapter. Don't forget to add a #include directive for the Elements.h header at the beginning of the Form1.h header file; otherwise, the compiler will not recognize the Element type and the code won't compile.

You want to create an element in the MouseMove event handler only when the drawing member of the Form1 class is true, because this is how the MouseDown event handler records that the drawing of an element has started. Here's the code for implementing the MouseMove event handler that you added to the Form1 class earlier:

```
private: System::Void Form1_MouseMove(System::Object^ sender,
System::Windows::Forms::MouseEventArgs^ e)
{
```
