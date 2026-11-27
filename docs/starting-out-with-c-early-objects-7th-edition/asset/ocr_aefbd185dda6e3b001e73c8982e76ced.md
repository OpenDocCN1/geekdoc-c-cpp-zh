all of its constituent shapes to move in the same direction. The class itself is found in lines 70-78 of the Shapekinemator.h file, and its move() method is implemented in lines 126-129 of Shapekinemator.cpp.

# Contents of Shapekinemator.h

```
1 #include "cocos2d.h"
2 #include "cocos-ext.h"
3 #include "reactor.h"
4 #include "vector"
5
6 using namespace cocos2d;
7
8 class Shapekinemator : public CCNode {
9     // A global constant can be included in more than one cpp file,
10    // but only in the header to the output console
11    static const float kDefaultSpeed = kDefaultSpeed_MAX;
12 }
13     // A shape's direction and speed are set up to move in that direction,
14     // The new speed is a virtual member function,
15     class shape
16     public:
17         virtual void setAcceleration(float dx, int dy)
18         { dxw = dxw * dx; dy = dy; }
19         void setAcceleration(float dxw, int dy)
20         { dxw = dxw * dx; dy = dy; }
21         virtual void move() = 0;
22     protected:
23         float dxw, dy; // Direction of motion
24     };
25
26     // A singleShape is drawn at a given position in a specified color,
27     // and the singleShape is public shape
28     public:
29         virtual void draw() = 0;
30         void getPosition(int x, int y)
31         {
32             row = row/row; col = col/row;
33             setAcceleration(row, row, int col);
34         }
35         {
36             row = row/row; col = col/row;
37         }
38         { roww = row/row; col = col/row; }
39         { roww = row/row; col = col/row; }
40         void setColor(float r, float g, float b)
41     }
```