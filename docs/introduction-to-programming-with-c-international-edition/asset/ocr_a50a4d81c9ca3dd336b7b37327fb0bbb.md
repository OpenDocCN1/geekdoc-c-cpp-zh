```
```cpp
5 {
6   radius = 1;
7 }
8 // Construct a circle object
9 Circle::Circle(double newRadius)
10 {
11   radius = newRadius;
12 }
13 // Return the area of this circle
14 double Circle::getArea()
15 {
16   return radius * radius * 3.14159;
17 }
18 // Return the radius of this circle
19 double Circle::getRadius()
20 {
21   return radius;
22 }
23 // Set a new radius
24 void Circle::setRadius(double newRadius)
25 {
26   radius = (newRadius >= 0) ? newRadius : 0;
27 }
```
```

The getRadius() function (lines 22–25) returns the radius, and the setRadius(newRadius) function (line 28–31) sets a new radius into the object. If the new radius is negative, 0 is set to the radius in the object. Since these functions are the only ways to read and modify radius, you have total control over how the radius property is accessed. If you have to change the functions' implementation, you need not change the client programs. This makes the class easy to maintain.

Listing 9.11 is a client program that uses the Circle class to create a Circle object and modifies the radius using the setRadius function.

# LISTING 9.11 TestCircleWithPrivateDataFields.cpp

```
```cpp
1 #include <iostream>
2 #include "CircleWithPrivateDataFields.h"
3 using namespace std;
4 int main()
5 {
6   Circle circle1;
7   Circle circle2(5.0);
8   cout << "The area of the circle of radius "
9       << circle1.getRadius() << " is " << circle1.getArea() << endl;
10  cout << "The area of the circle of radius "
11      << circle2.getRadius() << " is " << circle2.getArea() << endl;
12  // Modify circle radius
13  circle2.setRadius(100);
14  cout << "The area of the circle of radius "
15      << circle2.getRadius() << " is " << circle2.getArea() << endl;
16  return 0;
17 }
```
```