# Circle.h

```
// This header file contains the Circle class declaration.
#ifndef CIRCLE_H
#define CIRCLE_H
#include <cmath>
class Circle
{
   private:
      double radius;     // Circle radius
      int centerX, centerY; // Center coordinates
   public:
      Circle()
         // Default constructor
         // accepts no arguments
      {
         radius = 1.0;
         centerX = centerY = 0;
      }
      Circle(double r)
         // Constructor 2
         // accepts 1 argument
      {
         radius = r;
         centerX = centerY = 0;
      }
      Circle(double r, int x, int y) // Constructor 3
         // accepts 3 arguments.
      {
         radius = r;
         centerX = x;
         centerY = y;
      }
      void setRadius(double r)
      {
         radius = r;
      }
      int getXcoord()
      {
         return centerX;
      }
      int getYcoord()
      {
         return centerY;
      }
      double findArea()
      {
         return 3.14 * pow(radius, 2);
      }
}; // End Circle class declaration
#endif
```

As you look at Program 8-31, which follows, pay particular attention to its key parts. Line 5 includes the Circle.h header file that contains the Circle class definition. Then, on line 12, the program creates an array of four Circle objects. In lines 15 through 20 it uses a loop to call the setRadius method for each object. A second loop is used in lines 26 through 29 to call the findArea method for each object and display the result.