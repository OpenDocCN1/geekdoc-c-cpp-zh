# LISTING 9.4 Continued

```
84:     lowerRight.setX(right);
85: }
86:
87: int Rectangle::getArea() const
88: {
89:     int width = right - left;
90:     int height = top - bottom;
91:     return (width * height);
92: }
93:
94: // compute area of the rectangle by finding corners,
95: // establish width and height and then multiply
96: int main()
97: {
98:     // initialize a local Rectangle variable
99:     Rectangle myRectangle(100, 20, 50, 80);
100:
101:     int area = myRectangle.getArea();
102:
103:     std::cout << "Area: " << area << "\n";
104:     std::cout << "Upper Left X Coordinate: ";
105:     std::cout << myRectangle.getUpperLeft().getX() << "\n";
106:     return 0;
107: }
```

When the Rectangle program in Listing 9.4 is run, here's the output:

Area: 3000
Upper Left X Coordinate: 20

Lines 3-14 in Listing 9.3 declare the class Point, which is used to hold a specific x, y coordinate on a graph.

The member variables x and y are declared in lines 12-13 to hold the values of the coordinates. Under the Cartesian coordinate system this class uses, as the x coordinate increases, the point moves to the right on the graph. As the y coordinate increases, the point moves upward. Other graphs use different systems.

The Point class uses inline accessors to get and set the x and y points declared on lines 7-10. Because the Point class uses the default constructor and destructor, their coordinates must be set explicitly.

Line 16 begins the declaration of a Rectangle class. A Rectangle consists of four points that represent the corners of the Rectangle.

The constructor for the Rectangle (line 19) takes four integers, called newTop, newLeft, newBottom, and newRight. The four parameters to the constructor are copied into four member variables, and then the four Points are established.

In addition to the accessor functions, Rectangle has a function named getArea() declared in line 42. Instead of storing the area as a variable, the getArea() function