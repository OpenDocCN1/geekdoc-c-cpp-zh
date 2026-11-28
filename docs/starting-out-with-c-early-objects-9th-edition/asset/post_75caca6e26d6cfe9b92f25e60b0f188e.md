
## Summary of Vector Member Functions

Table 8-3 provides a summary of the vector member functions we have discussed, as well as some additional ones.

### Table 8-3 Vector Member Functions

| Member Function | Description |
|---|---|
| `at(position)` | Returns the value of the element located at *position* in the vector. Example: `x = vect.at(5); // Assigns the value of vect[5] to x.` |
| `capacity()` | Returns the maximum number of elements that may be stored in the vector without additional memory being allocated. (This is not the same value as returned by the size member function.) Example: `x = vect.capacity(); // Assigns the capacity of vect to x.` |
| `clear()` | Clears a vector of all its elements. Example: `vect.clear(); // Removes all the elements from vect.` |
| `empty()` | Returns true if the vector is empty. Otherwise, it returns false. Example: `if (vect.empty()); // If the vector is empty cout << "The vector is empty."; // the message is displayed.` |
| `pop_back()` | Removes the last element from the vector. Example: `vect.pop_back(); // Removes the last element of vect, thus // reducing its size by 1.` |
| `push_back(value)` | Stores a value in the last element of the vector. If the vector is full or empty, a new element is created. Example: `vect.push_back(7); // Stores 7 in the last element of vect.` |
| `reverse()` | Reverses the order of the elements in the vector (the last element becomes the first element, and the first element becomes the last element). Example: `vect.reverse(); // Reverses the order of the element in vect.` |
| `resize(n)`<br>`resize(n, value)` | Resizes a vector to have n elements, where n is greater than the vector's current size. If the optional value argument is included, each of the new elements will be initialized with that value. Example where vect currently has four elements: `vect.resize(6,99); // Adds two elements to the end of the vector, // each initialized to 99.` |
| `size()` | Returns the number of elements in the vector. Example: `numElements = vect.size();` |
| `swap(vector2)` | Swaps the contents of the vector with the contents of *vector2*. Example: `vect1.swap(vect2); // Swaps the contents of vect1 and vect2.` |

## Checkpoint

- 8.27 What header file must you #include in order to define vector objects?
- 8.28 Write definition statements for the following three vector objects: frogs (an empty vector of ints), lizards (a vector of 20 doubles), and toads (a vector of 100 chars, with each element initialized to 'Z').
- 8.29 Define gators to be an empty vector of ints and snakes to be a 10-element vector of doubles. Then write a statement that stores the value 27 in gators and a statement that stores the value 12.897 in element 4 of snakes.

## 8.13 Arrays of Objects

### CONCEPT: Elements of arrays can be class objects.

You have learned that all the elements in an array must be of the same data type, and you have seen arrays of many different simple data types, like int arrays and string arrays. However, arrays can also hold more complex data types, such as programmer-defined structures or objects. All that is required is that each element hold a structure of the same type or an object of the same class.

Let's look at arrays of objects. You define an array of objects the same way you define any array. If, for example, a class named Circle has been defined, here is how you would create an array that can hold four Circle objects:

```
Circle circle[4];
```

The four objects are circle[0], circle[1], circle[2], and circle[3].

Notice that the name of the class is Circle, with a capital C. The name of the array is circle, with a lowercase c. You will recall from Chapter 7, that the convention is to begin the name of a class with a capital letter and the name of a variable or object with a lowercase letter. Calling a class function for one of these objects is just like calling a class function for any other object, except that a subscript must be included to identify which of the objects in the array is being referenced. For example, the following statement would call the findArea function of circle[2].

```
circle[2].findArea();
```

Program 8-31 illustrates these ideas by creating and using an array of Circle class objects. Here is the definition of the Circle class it uses. It is a variation of the Circle class introduced in Chapter 7.

* This section should be skipped until later if Chapter 7 has not yet been covered.

### Circle.h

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

### Program 8-31

```
// This program uses an array of objects.
// The objects are instances of the Circle class.
#include <iostream>
#include <iomanip>
#include "Circle.h" // Circle class declaration file
using namespace std;

const int NUM_CIRCLES = 4;

int main()
{
   Circle circle[NUM_CIRCLES]; // Define an array of Circle objects

   // Use a loop to initialize the radius of each object
   for (int index = 0; index < NUM_CIRCLES; index++)
   {
      double r;
      cout << "Enter the radius for circle " << (index+1) << ": ";
      cin >> r;
      circle[index].setRadius(r);
   }

   // Use a loop to get and print out the area of each object
   cout << fixed << showpoint << setprecision(2);
   cout << "\nHere are the areas of the " << NUM_CIRCLES
        << " circles.\n";
   for (int index = 0; index < NUM_CIRCLES; index++)
   {
      cout << "circle " << (index+1) << setw(8)
           << circle[index].findArea() << endl;
   }
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter the radius for circle 1: 0[Enter]
Enter the radius for circle 2: 2[Enter]
Enter the radius for circle 3: 2.5[Enter]
Enter the radius for circle 4: 10[Enter]

Here are the areas of the 4 circles.
circle 1 0.00
circle 2 12.56
circle 3 19.63
circle 4 314.00

> NOTE: Whenever an array of objects is created with no constructor arguments, the default constructor, if one exists, runs for every object in the array. This occurred in Program 8-31.

When the array of Circle objects was first created, the default constructor executed for each object in the array and assigned its radius the value 1.0. We never saw this because the call made to the setRadius member function of each object replaced its 1.0 with the new value passed to setRadius. If we commented out lines 15 through 20 of Program 8-31, no calls would be made to setRadius. So every object in the array would still have a radius of 1.0 when the loop on lines 26 through 29 gets and prints the area. The output would look like this:

```
Here are the areas of the 4 circles.
circle 1 3.14
circle 2 3.14
circle 3 3.14
circle 4 3.14
```

This version of Program 8-31 can be found in the Chapter 8 programs folder on the book’s companion website with the name pr8-31B.cpp.

It is also possible to create an array of objects and have another constructor called for each object. To do this you must use an initialization list. The following array definition and initialization list creates four Circle objects and initializes them to the same four values that were input in the original Program 8-31 sample run.

```
Circle circle[NUM_CIRCLES] = {0.0, 2.0, 2.5, 10.0};
```

This invokes the constructor that accepts one double argument and sets the radii shown here.

| Object | radius |
|---|---|
| circle[0] | 0.0 |
| circle[1] | 2.0 |
| circle[2] | 2.5 |
| circle[3] | 10.0 |

If the initialization list had been shorter than the number of objects, any remaining objects would have been initialized by the default constructor. For example, the following statement invokes the constructor that accepts one double argument for the first three objects and causes the default constructor to run for the fourth object. The fourth object is assigned a default radius of 1.0.

```
Circle circle[NUM_CIRCLES] = {0.0, 2.0, 2.5};
```

This is illustrated in Program 8-32.

### Program 8-32

```
1 // This program demonstrates how an overloaded constructor
2 // that accepts an argument can be invoked for multiple objects
3 // when an array of objects is created.
4 #include <iostream>
5 #include <iomanip>
6 #include "Circle.h" // Circle class declaration file
7 using namespace std;
8
```
