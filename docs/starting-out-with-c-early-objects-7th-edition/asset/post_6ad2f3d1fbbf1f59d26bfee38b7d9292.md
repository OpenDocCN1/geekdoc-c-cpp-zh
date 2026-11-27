
accessor, or get, functions. It is common to name an accessor with the word get followed by the name of the member variable whose value it is getting. Function getlength returns the value stored in the length member variable, while getwidth returns the value stored in the width member variable. The member function getarea also has a name that begins with get because it calculates and returns the area, even though it does not get a value rather than retrieving it from a member variable.

## Program 7-3

```cpp
// This program implements a Rectangle class.
#include <iostream>
using namespace std;

// Rectangle class declaration
class Rectangle
{
   private:
      double length;
      double width;
   public:
      void setLength(double);
      void setWidth(double);
      double getLength() const;
      double getWidth() const;
      double getArea() const;
};

// Member function implementation section
*****************************************************************
* This function sets the value of the member variable length. *
* If the argument passed to the function is zero or greater,  *
* it is copied into length. If it is negative, 0 is assigned to length.*
*****************************************************************/
void Rectangle::setLength(double len)
{
    if (len >= 0)
        length = len;
    else
    {
        length = 1.0;
        cout << "Invalid length. Using a default value of 1.0\n";
    }
}
//*****************************************************************
* setWidth function *
* This function sets the value of the member variable width. *
* If the argument passed to the function is zero or greater, it is *
* copied into width. If it is negative, 1.0 is assigned to width. *
*****************************************************************/
void Rectangle::setWidth(double w)
{
    if (w >= 0)
        width = w;
    else
    {
        width = 1.0;
        cout << "Invalid width. Using a default value of 1.0\n";
    }
}

53 /* Rectangle::getLength
54 *
55 * This function returns the value in member variable length. *
56 *
57 double Rectangle::getLength()
58 {
59 return length;
60 }
61
62 /* Rectangle::getWidth
63 *
64 * This function returns the value in member variable width. *
65 *
66 double Rectangle::getWidth()
67 {
68 return width;
69 }
70
71 /* Rectangle::getArea
72 *
73 * This function calculates and returns the area of the rectangle. *
74 *
75 double Rectangle::getArea()
76 {
77 return length * width;
78 }
79
80 /* main
81 *
82 int main()
83 {
84 Rectangle box; // declare a Rectangle object
85 double boxLength, boxWidth;

// Get box length and width
cout << "This program will calculate the area of a rectangle.\n";
cout << "What is the rectangle's length? ";
cin >> length;
cout << "What is the width? ";
cin >> width;

// Call member functions to set box dimensions
box.setLength(length);
box.setWidth(width);

// Call member functions to get box information to display
cout << "\nHere is the rectangle's data:\n";
cout << "Length: " << box.getLength() << endl;
cout << "Width: " << box.getWidth() << endl;
cout << "Area: " << box.getArea() << endl << endl;

return 0;
}
```

Program Output with Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the rectangle's length? 10 Enter
What is the width? 20 Enter

Here is the rectangle's data:
Length: 10
Width: 20
Area: 200

Program Output with Different Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the rectangle's length? 5 Enter
What is the width? 10 Enter

Here is the rectangle's data:
Length: 5
Width: 10
Area: 50

We mentioned earlier that when designing a class it is common practice to make all member variables private and to provide public set and get functions for accessing those variables. This safeguards the data. Functions outside the class can only access the member data through calls to the public member functions and these functions can validate data before it is stored in the member variables. If this is not done, data might be corrupted or modified in a way that might adversely affect the behavior of an object of the class. Notice in Program 7-3 how the two set functions are written to filter out invalid data. Rather than allow an invalid value to be stored in a member variable, they use a default value if the data passed to them is not acceptable.

## Avoiding State Data

In the Rectangle class, the getLength and getWidth member functions return the values stored in the length and width member variables, but the getArea member function does not return the area of a rectangle. Your program might wonder why the area of the rectangle is not also stored in a member variable. The area is not stored because it could potentially become stale. When the value of an item is dependent on other data and that item is not updated whenever the other data is changed, it is said that the item has become stale. The area of the rectangle were stored in a member variable, its value would become incorrect as soon as either the length or width member variables changed.

When designing a class, you should normally not use a member variable to store a calculated value that could potentially become stale. Instead, provide a member function that calculates the value, using the most current data, and then returns the result of the calculation.

## More on Inline Functions

When designing a class, you will need to decide which member functions to write as inline functions within the class declaration and which ones to define outside the class. Inline functions are handled completely differently by the compiler than regular functions are. An understanding of this difference may help you decide which to use when.

A lot goes on behind the scenes each time a regular function is called. A number of special items, such as the address to return to when the function has finished executing and the values of the function arguments must be stored in a section of memory called the stack. In addition, local variables are created and a location is reserved to hold the function's return value. All this overhead, which sets the stage for a function call, takes CPU time. Although the time needed is small, it can add up if a function is called many times, as in a loop.

An inline function, on the other hand, is not called in the conventional sense at all. Instead, in a process known as inline expansion, the compiler replaces every call to the function with the actual code of the function itself. This means that if the function is called from multiple places in the program, the entire body of its code will be inserted into the program at each call site. This is why only a function with very few lines of code should be written as an inline function. In fact, if the function is too large to make the inline expansion practical, the compiler will ignore the request to handle the function this way. However, when a member function is small, using inline expansion can improve performance because it eliminates the reduced overhead of not having to make actual function calls.

## Checkpoint

7.1 Which of the following shows the correct use of the scope resolution operator in a member function definition?

- A) fraction::void setDenominator(int)
- B) void fraction::setDenominator(int)

7.2 An object's private member variables can be accessed from outside the object by

- A) public member functions
- B) any function
- C) the dot operator
- D) the scope resolution operator

7.3 Assuming that `scap` is an instance of the Inventory class, which of the following is a valid call to the `setItemNum` member function?

- A) `setItemNum(20);`
- B) `scap.setItemNum(20);`
- C) `scap.setItemNum(20);`
- D) `Inventory::setItemNum(20);`

7.4 Complete the following code skeleton to declare a class called `Date`. The class should contain member variables and functions to store and retrieve the month, day, and year components of a date.

```cpp
class Date
{
    // ...
public:
```

## 7.6 Constructors

CONCEPT: A constructor is a member function that is automatically called when a class object is created.

A constructor is a special public member function that is automatically called to construct a class object when it is created. If a class object does not exist, you cannot write C++ statements that provide one. You never see it, but it runs silently in the background each time your program defines an object. Often, however, programmers write their own constructor when they create a class. If they do this, in addition to constructing each newly created object of the class, it will
