```
int Top;
int Right;
int Bottom;
};
```

The first two members of the RECTANGLE structure type correspond to the coordinates of the top-left point of a rectangle, and the next two to the coordinates of the bottom-right point. You can use this in an elementary example dealing with the objects in the yard as follows:

![](bbox=[0.1, 0.27, 0.15, 0.34])

```
// Ex7_01.cpp
// Exercising structures in the yard
#include <iostream>
using std::cout;
using std::endl;
```

```
// Definition of a struct to represent rectangles
struct RECTANGLE
{
   int Left;          // Top-left point
   int Top;           // coordinate pair
   int Right;         // Bottom-right point
   int Bottom;        // coordinate pair
};
```

```
// Prototype of function to calculate the area of a rectangle
long Area(const RECTANGLE& aRect);

// Prototype of a function to move a rectangle
void MoveRect(RECTANGLE& aRect, int x, int y);
```

```
int main(void)
{
   RECTANGLE Yard = { 0, 0, 100, 120 };
   RECTANGLE Pool = { 30, 40, 70, 80 };
   RECTANGLE Hut1, Hut2;

   Hut1.Left = 70;
   Hut1.Top = 10;
   Hut1.Right = Hut1.Left + 25;
   Hut1.Bottom = 30;

   Hut2 = Hut1;       // Define Hut2 the same as Hut1
   MoveRect(Hut2, 10, 90); // Now move it to the right position

   cout << endl
        << "Coordinates of Hut2 are "
        << "Hut2.Left < " << * << Hut2.Top << " and "
        << "Hut2.Right < " << * << Hut2.Bottom;

   cout << endl
        << "The area of the yard is "
```