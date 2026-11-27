data. The constructor is defined outside of the class.

# Program 7-5

```
1 // This program uses a constructor to initialize a member variable.
2 #include <iostream>
3 #include <cmath>
4 using namespace std;
5
6 // Circle class declaration
7 class Circle
8 {
9   private:
10    double radius; // Member variable
11   public:
12    Circle(); // Member function prototypes
13    double getArea(); // Member function prototypes
14    double getRadius(); // Member function prototypes
15
16 // Circle member function implementation section
17 ***********************************************************/
18 Circle::Circle()
19 {
20   // This is the constructor. It initializes
21   // the member variable radius to 0.
22   radius = 0;
23 }
24
25 double Circle::getArea()
26 {
27   return 3.14 * pow(radius, 2);
```