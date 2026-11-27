# Contents of Rectangle.h (Version 4)

```
1 // Specification file for the Rectangle class
2 // This version has a constructor.
3 #ifndef RECTANGLE_H
4 #define RECTANGLE_H
5
6 class Rectangle
7 {
8    private:
9       double width;
10      double length;
11
12   public:
13      Rectangle(double, double); // Constructor
14      void setWidth(double);
15      void setLength(double);
16
17      double getWidth() const
18      { return width; }
19
20      double getLength() const
21      { return length; }
22
23      double getArea() const
24      { return width * length; }
25 };
26 #endif
```

# Contents of Rectangle.cpp (Version 4)

```
1 // Implementation file for the Rectangle class.
2 // This version has a constructor that accepts arguments.
3 #include "Rectangle.h" // Needed for the Rectangle class
4 #include <iostream> // Needed for cout
5 #include <cstdlib> // Needed for the exit function
6
7 using namespace std;
8
9 //********************************************************
10 // The constructor accepts arguments for width and length. *
11 //********************************************************
12
13 Rectangle::Rectangle(double w, double len)
14 {
15    width = w;
16    length = len;
17 }
18
19 //********************************************************
20 // setWidth sets the value of the member variable width. *
21 //********************************************************
22
23 void Rectangle::setWidth(double w)
24 {
25    if (w >= 0)
26       width = w;
```