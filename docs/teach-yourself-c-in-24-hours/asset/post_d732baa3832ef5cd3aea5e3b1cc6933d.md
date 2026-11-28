
## LISTING 9.3 Continued

```cpp
int getRight() const { return right; }
Point getUpperLeft() const { return upperLeft; }
Point getLowerLeft() const { return lowerLeft; }
Point getUpperRight() const { return upperRight; }
Point getLowerRight() const { return lowerRight; }
void setUpperLeft(Point location);
void setLowerLeft(Point location);
void setUpperRight(Point location);
void setLowerRight(Point location);
void setTop(int newTop);
void setLeft(int newLeft);
void setBottom(int newBottom);
void setRight(int newRight);
int getArea() const;
private:
Point upperLeft;
Point upperRight;
Point lowerLeft;
Point lowerRight;
int top;
int left;
int bottom;
int right;
};
```

## LISTING 9.4 The Full Text of Rectangle.cpp

```cpp
#include "Rectangle.hpp"

Rectangle::Rectangle(int newTop, int newLeft, int newBottom, int newRight)
{
top = newTop;
left = newLeft;
bottom = newBottom;
right = newRight;

upperLeft.setX(left);
upperLeft.setY(top);

upperRight.setX(right);
upperRight.setY(top);

lowerLeft.setX(left);
lowerLeft.setY(bottom);

lowerRight.setX(right);
lowerRight.setY(bottom);
}

void Rectangle::setUpperLeft(Point location)
{
upperLeft = location;
26: upperRight.setY(location.getY());
27: lowerLeft.setX(location.getX());
28: top = location.getY();
29: left = location.getX();
30: }
31:
32: void Rectangle::setLowerLeft(Point location)
33: {
34: lowerLeft = location;
35: upperRight.setY(location.getY());
36: upperLeft.setX(location.getX());
37: bottom = location.getY();
38: left = location.getX();
39: }
40:
41: void Rectangle::setLowerRight(Point location)
42: {
43: lowerRight = location;
44: lowerLeft.setY(location.getY());
45: upperRight.setX(location.getX());
46: bottom = location.getY();
47: right = location.getX();
48: }
49:
50: void Rectangle::setUpperRight(Point location)
51: {
52: upperRight = location;
53: upperLeft.setY(location.getY());
54: lowerRight.setX(location.getX());
55: top = location.getY();
56: right = location.getX();
57: }
58:
59: void Rectangle::setTop(int newTop)
60: {
61: top = newTop;
62: upperLeft.setY(top);
63: upperRight.setY(top);
64: }
65:
66: void Rectangle::setLeft(int newLeft)
67: {
68: left = newLeft;
69: upperLeft.setX(left);
70: lowerLeft.setX(left);
71: }
72:
73: void Rectangle::setBottom(int newBottom)
74: {
75: bottom = newBottom;
76: lowerLeft.setY(bottom);
77: lowerRight.setY(bottom);
78: }
79:
80: void Rectangle::setRight(int newRight)
81: {
82: right = newRight;
83: upperRight.setX(right);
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

Lines 3–14 in Listing 9.3 declare the class Point, which is used to hold a specific x, y coordinate on a graph.

The member variables x and y are declared in lines 12–13 to hold the values of the coordinates. Under the Cartesian coordinate system this class uses, as the x coordinate increases, the point moves to the right on the graph. As the y coordinate increases, the point moves upward. Other graphs use different systems.

The Point class uses inline accessors to get and set the x and y points declared on lines 7–10. Because the Point class uses the default constructor and destructor, their coordinates must be set explicitly.

Line 16 begins the declaration of a Rectangle class. A Rectangle consists of four points that represent the corners of the Rectangle.

The constructor for the Rectangle (line 19) takes four integers, called newTop, newLeft, newBottom, and newRight. The four parameters to the constructor are copied into four member variables, and then the four Points are established.

In addition to the accessor functions, Rectangle has a function named getArea() declared in line 42. Instead of storing the area as a variable, the getArea() function computes the area in lines 87–92 of Listing 9.4. To do this, it computes the width and the height of the rectangle and then multiplies those two values.

Getting the x coordinate of the upper-left corner of the rectangle requires that you access the upperLeft point and ask that point for its x value. Because getUpperLeft() is a function of Rectangle, it can directly access the private data of Rectangle, including upperLeft member variable. Because upperLeft is a Point and a point's x value is private, getUpperLeft() cannot directly access this data. Instead, it must use the public accessor getX() to obtain the value.

Line 96 of Listing 9.4 is the beginning of the body of the actual program. Until line 99, no memory has been allocated and nothing has been executed. The only thing accomplished in the preceding lines is to tell the compiler how to make Point and Rectangle objects, in case they are ever needed.

In line 99, we define a Rectangle by passing in values for top, left, bottom, and right.

In line 101, we make a local variable, area, of type int. This variable holds the area of the Rectangle that was created, initializing it with the value returned by Rectangle's getArea() function.

A client of Rectangle could create a Rectangle object and get its area without ever looking at the implementation of getArea().

By looking at the header file in Listing 9.3, which contains the declaration of the Rectangle class, a programmer knows that getArea() returns an int. How getArea() accomplishes this is not a concern to users of class Rectangle. In fact, the author of Rectangle could change the function without affecting programs that use the Rectangle class.

## Summary

A C++ programmer doesn't have to use classes or objects at all. Programs could consist simply of variables and functions, removing the need to master the complex concepts of object-oriented programming.

Few programmers go this route. Why? Because you can be much more effective if you design a program as a series of classes that interact with each other.

Developing classes makes code more reusable. If an object that's useful in one program would be useful in another, the class can be reused. A word processor's Spellchecker class could be added to a web browser or any other tool where users write text. The spell-checking object's capabilities would work the same in any program.

Classes also make code more reliable. The tasks a program requires are packaged with the data necessary to get that work done. By thinking of a program as a set of objects that each have specific tasks to perform, the work is spread out and organized. When problems crop up, it’s easier to determine the class where the error occurs.

## Q&A

Q. If using a const function to change a class causes a compiler error, why shouldn’t I just leave out the word const and be sure to avoid errors?

A. If your function logically shouldn’t change the class, using the keyword const is a good way to enlist the compiler in helping you find silly mistakes. For example, consider what happens if the getSpeed( ) function has this line

```
if (speed == 100) std::cout << "Maximum speed reached\n";
```

This code contains an error that the compiler will catch if the getSpeed( ) function is declared const. The statement, which is supposed to check whether speed equals 100, accidentally assigns the value 100 to the member variable. Because this assignment changes the class in a constant function, the compiler can find this assignment.

This kind of mistake can be tough to find simply by scanning the code—the eye often sees only what it expects to see. More important, the program might appear to run correctly, but speed has now been set to a bogus number.

Q. How did grasshopper ice cream get its name, considering the fact that insects would be disgusting dessert ingredients?

A. The term grasshopper has been used to describe several different green foods and liquids, including desserts, pies, and cocktails. If you go to a bar and order a grasshopper, you get a deep-green drink flavored by crème de menthe, crème de cacao, and fresh cream.

A grasshopper pie is made with Oreo cookies, melted marshmallows, crème de menthe, crème de cacao, and whipped cream.

Grasshopper milkshakes and ice cream are made with crème de menthe-flavored mint ice cream.

The origin for all these grasshoppers is Tujaque’s, the second-oldest restaurant in New Orleans and the place the cocktail was first mixed. When Philibert
