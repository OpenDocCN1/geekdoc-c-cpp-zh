The Box and Tent classes are the concrete classes at the tip of the inheritance hierarchy. They define a specific concrete shape and implement the member function draw() that draws the shape at its current position using the shape's specified color. The Box class defines a rectangular shape by specifying the position of its top left-hand corner together with its width and height. The Tent class defines a triangle with a horizontal base whose two other sides are equal in length and whose height is half the length of the base. A Tent object is specified by giving the position of the left end point of its base together with the length of the base. For example, a tent whose base has length 5 would look like this:

```
*
***
*****
```

The Box and Tent classes can be seen in Lines 46–66 of ShapeAnimator.h.

The ComplexShape class provides a mechanism for assembling a collection of simple shapes to form a single shape that can be moved using a single command. The class maintains a vector of pointers to Shape objects, and implements its move() method is by calling the move() methods of all the Shape objects in its collection. Likewise, ComplexShape has a setDirection() method that can be used to cause all of its constituent shapes to move in the same direction. The class itself is found in lines 70–78 of the ShapeAnimator.h file, and its move() method is implemented in lines 124–128 of ShapeAnimator.cpp.

# Contents of SortAnimator.h

```
1 #include <iostream>
2 #include <string>
3 #include <vector>
4 #include <windows.h>
5 using namespace std;
6
7 // A global constant can be included in more than one cpp file.
8 // This is the handle to the output console.
9 const HANDLE outHandle = GetStdHandle(STD_OUTPUT_HANDLE);
10
11 // A shape has a direction and is able to move in that direction.
12 // The move is a virtual member function
13 class Shape
14 {
15 public:
16     virtual void setDirection(int drow, int dcol) const
17     {dRow = drow; dCol = dcol;}
18     void getDirection(int &drow, int &dcol)
19     {drow = dRow; dcol = dCol;}
20     virtual void move()= 0;
21 private:
22     int dRow, dCol; // Direction of motion
23 };
24
25 // A SimpleShape is drawn at a given position in a specified color
26 class SimpleShape : public Shape
```