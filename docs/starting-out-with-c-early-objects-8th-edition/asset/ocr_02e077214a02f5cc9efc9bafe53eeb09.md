# Program 15-7

```
```cpp
// This program illustrates the use of the various Shape
// classes and subclasses to do graphic animation.
#include "ShapeAnimator.h"
int main()
{
   // Create a tent and a box
   Tent tent(11, 5, 13);
   Box box(5, 65, 4, 7);

   // Draw the tent and the box
   tent.draw();
   box.draw();

   // Set initial direction of motion for the two shapes
   tent.setDirection(0, 1);   // Tent moves horizontally to the right
   box.setDirection(0, -1);   // Box moves horizontally to the left

   // Simultaneously move the tent and the box, this makes them
   // move toward each other
   for (int k = 0; k <= 20; k++)
   {
      Sleep(75);
      tent.move();
      box.move();
   }

   // Create a complex shape composed of the tent and the box
   Shape *myShapes[] = {&tent, &box};
   ComplexShape cS(myShapes, 2);

   // Set direction for the complex shape and  move the
   // complex shape: this moves both the tent and the box
   // diagonally to the right
   cS.setDirection(1, 1);
   for (int k = 0; k < 12; k++)
   {
      Sleep(75);
      cS.move();
   }

   // Move the box by itself horizontally to the right
   box.setDirection(0, 1);
   for (int k = 0; k < 10; k ++)
   {
      Sleep(75);
      box.move();
   }

   return 0;
}
```
```