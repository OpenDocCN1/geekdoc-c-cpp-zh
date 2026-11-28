Program 15-9, which follows, illustrates the use of these classes. The program starts out by creating two simple shapes, a tent and a box, in lines 5–6. The box is created near the left edge of the screen while the tent is near the bottom edge. In lines 16–22, the program moves the box to the right at the same time that it is moving the tent upwards, stopping the motion of the two shapes after 14 steps. Lines 25–30 continue to move the box to the right for 49 more steps. At that point, lines 31–38 create a complex shape composed of the tent and the box, setting the box to move left and the tent to move down. The complex shape is then moved for 13 steps. After that, the box continues to move left for 37 steps (lines 47–53).

```
```cpp
#include "ShapeAnimator.h"
int main()
{
   // Create a tent and a box
   shared_ptr<Tent> tent = make_shared<Tent>(20, 10, 13);
   shared_ptr<Box> box = make_shared<Box>(5, 10, 4, 7);

   // Draw the tent and the box
   tent->draw();
   box->draw();

   // Set direction of motion for the two shapes
   tent->setDirection(-1, 0); // Tent moves straight up
   box->setDirection(0, 1); // Box moves to the right

   // Simultaneously move the tent and the box
   for (int k = 0; k < 12; k++)
   {
      Sleep(75);
      tent->move();
      box->move();
   }
   box->move(); tent->move();

   // Move the box farther to the right
   for (int k = 0; k < 48; k++)
   {
      Sleep(75);
      box->move();
   }

   // Create a complex shape composed of the tent and the box
   vector<shared_ptr<Shape>> myShapes {tent, box};
   shared_ptr<ComplexShape>
   cS = make_shared<ComplexShape>(myShapes);

   // Set directions for the two shapes
   tent->setDirection(1, 0);
   box->setDirection(0, -1);

   // Move the complex shape: this moves both the
   // tent and the box
   for (int k = 0; k < 12; k++)
   {
```
```