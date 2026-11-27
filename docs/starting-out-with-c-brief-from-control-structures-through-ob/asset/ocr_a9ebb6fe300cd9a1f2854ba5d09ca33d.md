# Contents of Rectangle.h

```
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
   private:
      double width;
      double length;

   public:
      // Default constructor
      Rectangle()
      {
         width = 0.0;
         length = 0.0;
      }

      // Constructor #2
      Rectangle(double w, double len)
      {
         width = w;
         length = len;
      }

      double getWidth() const
      {
         return width;
      }

      double getLength() const
      {
         return length;
      }

      double getArea() const
      {
         return width * length;
   }
};
#endif
```

This class is designed to hold data about a rectangle. It specifies two constructors. The default constructor, in lines 11 through 13, simply initializes the width and length member variables to 0.0. The second constructor, in lines 16 through 18, takes two arguments, which are assigned to the width and length member variables. Now let's look at a class that is derived from the Rectangle class:

# Contents of Cube.h

```
#ifndef CUBE_H
#define CUBE_H

#include "Rectangle.h"

class Cube : public Rectangle
{
   protected:
      double height;
      double volume;

   public:
      // Default constructor
      Cube() : Rectangle()
      {
         height = 0.0; volume = 0.0;
      }
```