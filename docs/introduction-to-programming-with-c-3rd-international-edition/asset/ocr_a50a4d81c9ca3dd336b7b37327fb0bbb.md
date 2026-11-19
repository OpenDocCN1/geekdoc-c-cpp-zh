```
5 {
6 radius = 1;
7 }
8
9 // Construct a circle object
10 Circle::Circle(double newRadius)
11 {
12 radius = newRadius;
13 }
14
15 // Return the area of this circle
16 double Circle::getArea()
17 {
18 return radius * radius * 3.14159;
19 }
20
21 // Return the radius of this circle
22 double Circle::getRadius()
23 {
24 return radius;
25 }
26
27 // Set a new radius
28 void Circle::setRadius(double newRadius)
29 {
30 radius = (newRadius >= 0) ? newRadius : 0;
31 }
```

The getRadius() function (lines 22–25) returns the radius, and the setRadius(newRadius) function (line 28–31) sets a new radius into the object. If the new radius is negative, 0 is set to the radius in the object. Since these functions are the only ways to read and modify radius, you have total control over how the radius property is accessed. If you have to change the functions' implementation, you need not change the client programs. This makes the class easy to maintain.

Listing 9.11 is a client program that uses the Circle class to create a Circle object and modifies the radius using the setRadius function.

# LISTING 9.11 TestCircleWithPrivateDataFields.cpp

```
1 #include <iostream>
2 #include "CircleWithPrivateDataFields.h"
3
4 using namespace std;

5 int main()
6 {
7 Circle circle1;
8 Circle circle2(5.0);
9
10 cout << "The area of the circle of radius "
11 << circle1.getRadius() << " is " << circle1.getArea() << endl;
12 cout << "The area of the circle of radius "
13 << circle2.getRadius() << " is " << circle2.getArea() << endl;
14
15 // Modify circle radius
16 circle2.setRadius(100);
17
18 cout << "The area of the circle of radius "
19 << circle2.getRadius() << " is " << circle2.getArea() << endl;
20
21 return 0;
}
```