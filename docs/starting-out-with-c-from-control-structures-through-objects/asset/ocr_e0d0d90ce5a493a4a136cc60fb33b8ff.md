# Find the Error

Each of the following class declarations has errors. Locate as many as you can.

```
59. class Box
{
   private:
   double width;
   double length;
   double height;
   public:
   Box()
   { width = w; length = 1; height = h; }
   Box( Box b ) // Copy constructor
   { width = b.width;
      length = b.length;
      height = b.height; }
   ... Other member functions follow ...
};
```

```
60. class Circle
{
   private:
   double diameter;
   int centerX;
   int centerY;
   public:
   Circle(double d, int x, int y)
   { diameter = d; centerX = x; centerY = y; }
   // Overloaded operator
   void Circle=( Circle &right)
   { diameter = right.diameter;
      centerX = right.centerX;
      centerY = right.centerY; }
   ... Other member functions follow ...
};
```

```
61. class Point
{
   private:
   int xCoord;
   int yCoord;
   public:
   Point ( int x, int y)
   { xCoord = x; yCoord = y; }
   // Overloaded + operator
   void operator+( const &Point right)
   { xCoord += right.xCoord;
      yCoord += right.yCoord;
   }
   ... Other member functions follow ...
};
```