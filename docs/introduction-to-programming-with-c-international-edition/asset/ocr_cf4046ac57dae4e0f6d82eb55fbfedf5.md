10.10 If the highlighted code in Check Point 10.9 is changed to
void increment(Count& c, int times)
what will be the printout?

10.11 If the highlighted code in Check Point 10.9 is changed to
void increment(Count& c, int& times)
what will be the printout?

10.12 Can you change the highlighted code in Check Point 10.9 to the following?
void increment(const Count& c, int times)

# 10.4 Array of Objects

You can create an array of any objects just like an array of primitive values or strings.

In Chapter 7, arrays of primitive type elements and strings were created. You can create arrays of any objects. For example, the following statement declares an array of 10 Circle objects:

```
Circle circleArray[10]; // Declare an array of ten Circle objects
```

The name of the array is circleArray, and the no-arg constructor is called to initialize each element in the array. So, circleArray[0].getRadius() returns 1, because the no-arg constructor assigns 1 to radius.

You can also use the array initializer to declare and initialize an array using a constructor with arguments. For example,

```
Circle circleArray[3] = {Circle(3), Circle(4), Circle(5)};
```

Listing 10.5 gives an example that demonstrates how to use an array of objects. The program summarizes the areas of an array of circles. It creates circleArray, an array composed of 10 Circle objects; it then sets circle radii with radius 1, 2, 3, 4, ..., and 10 and displays the total area of the circles in the array.

# LISTING 10.5 TotalArea.cpp

```
1 #include <iostream>
2 #include <iomanip>
3 #include "CircleWithPrivateDataFields.h"
4 using namespace std;
5
6 // Add circle areas
7 double sum(Circle circleArray[], int size)
8 {
9   // Initialize sum
10 double sum = 0;
11
12 // Add areas to sum
13 for (int i = 0; i < size; i++)
14   sum += circleArray[i].getArea();
15
16 return sum;
17 }
18
19 // Print an array of circles and their total area
20 void printCircleArray(Circle circleArray[], int size)
```