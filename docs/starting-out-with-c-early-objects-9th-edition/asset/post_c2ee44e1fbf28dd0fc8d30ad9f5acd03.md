
## Program 7-3 (continued)

```cpp
// Member function implementation section

/********************************************************************
* Rectangle::setLength
* This function sets the value of the member variable length.
* If the argument passed to the function is zero or greater, it is
* copied into length. If it is negative, 1.0 is assigned to length.*
********************************************************************/
void Rectangle::setLength(double len)
{
if (len >= 0.0)
length = len;
else
{
length = 1.0;
cout << "Invalid length. Using a default value of 1.0\n";
}
}

/********************************************************************
* Rectangle::setWidth
* This function sets the value of the member variable width.
* If the argument passed to the function is zero or greater, it is
* copied into width. If it is negative, 1.0 is assigned to width. *
********************************************************************/
void Rectangle::setWidth(double w)
{
if (w >= 0.0)
width = w;
else
{
width = 1.0;
cout << "Invalid width. Using a default value of 1.0\n";
}
}

/********************************************************************
* Rectangle::getLength
* This function returns the value in member variable length. *
********************************************************************/
double Rectangle::getLength()
{
return length;
}

/********************************************************************
* Rectangle::getWidth
* This function returns the value in member variable width. *
********************************************************************/
double Rectangle::getWidth()
{
return width;
}
```

## Program 7-3 (continued)

```cpp
/********************************************************************
* Rectangle::calcArea
* This function calculates and returns the area of the rectangle. *
********************************************************************/
double Rectangle::calcArea()
{
   return length * width;
}
/********************************************************************
*                     main                     *
********************************************************************/
int main()
{
   Rectangle box;       // Declare a Rectangle object
   double boxLength, boxWidth;
   // Get box length and width
   cout << "This program will calculate the area of a rectangle.\n";
   cout << "What is the length? ";
   cin >> boxLength;
   cout << "What is the width? ";
   cin >> boxWidth;
   // Call member functions to set box dimensions
   box.setLength(boxLength);
   box.setWidth(boxWidth);
   // Call member functions to get box information to display
   cout << "\nHere is the rectangle's data:\n";
   cout << "Length: " << box.getLength() << endl;
   cout << "Width : " << box.getWidth() << endl;
   cout << "Area  : " << box.calcArea() << endl;
   return 0;
}
```

### Program Output with Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the length? 3[Enter]
What is the width? -1[Enter]
Invalid width. Using a default value of 1.0
Here is the rectangle's data:
Length: 3
Width : 1
Area : 3

### Program Output with Different Example Input Shown in Bold

This program will calculate the area of a rectangle.
What is the length? 10.1[Enter]
What is the width? 5[Enter]
Here is the rectangle's data:
Length: 10.1
Width : 5
Area : 50.5

## Avoiding Stale Data

In the Rectangle class, the getLength and getWidth member functions return the values stored in the length and width member variables, but the calcArea member function returns the result of a calculation. You might wonder why the area of the rectangle is not also stored in a member variable. The area is not stored because it could potentially become stale. When the value of an item is dependent on other data and that item is not updated when the other data is changed, we say that the item has become stale. If the area of the rectangle were stored in a member variable, its value would become incorrect as soon as either the length or width member variable changed.

When designing a class, you should normally not use a member variable to store a calculated value that could potentially become stale. Instead, provide a member function that calculates the value, using the most current data, and then returns the result of the calculation.

## More on Inline Functions

When designing a class, you will need to decide which member functions to write as inline functions within the class declaration and which ones to define outside the class. Inline functions are handled completely differently by the compiler than regular functions are. An understanding of this difference may help you decide which to use when.

A lot goes on behind the scenes each time a regular function is called. A number of special items, such as the address to return to when the function has finished executing and the values of the function arguments, must be stored in a section of memory called the stack. In addition, local variables are created and a location is reserved to hold the function's return value. All this overhead, which sets the stage for a function call, takes CPU time. Although the time needed is small, it can add up if a function is called many times, as in a loop.

An inline function, on the other hand, is not called in the conventional sense at all. Instead, in a process known as inline expansion, the compiler replaces every call to the function with the actual code of the function itself. This means that if the function is called from multiple places in the program, the entire body of its code will be inserted multiple times, increasing the size of the program. This is why only a function with very few lines of code should be written as an inline function. In fact, if the function is too large to make the inline expansion practical, the compiler will ignore the request to handle the function this way. However, when a member function is small, it can improve performance to write it as an inline function because there is less overhead when you don't make actual function calls.

## Checkpoint

7.1 Which of the following shows the correct use of the scope resolution operator in a member function definition?
A) InvItem::void setOnHand(int units)
B) void InvItem::setOnHand(int units)

7.2 An object's private member variables can be accessed from outside the object by
A) public member functions
B) any function
C) the dot operator
D) the scope resolution operator

7.3 Assuming that soap is an instance of the Inventory class, which of the following is a valid call to the setOnHand member function?
A) setOnHand(20);
B) soap::setOnHand(20);
C) soap.setOnHand(20);
D) Inventory.setOnHand(20);

7.4 Complete the following code skeleton to declare a class called Date. The class should contain member variables and functions to store and retrieve the month, day, and year components of a date.

```
class Date
{
 private:
 public:
 }
```

## 7.6 Constructors

CONCEPT: A constructor is a member function that is automatically called when a class object is created.

A constructor is a special public member function that is automatically called to construct a class object when it is created. If the programmer does not write a constructor, C++ automatically provides one. You never see it, but it runs silently in the background each time your program defines an object. Often, however, programmers write their own constructor when they create a class. If they do this, in addition to constructing each newly created object of the class, it will execute whatever code the programmer has included in it. Most often programmers use a constructor to initialize an object's member variables. However, it can do anything a normal function can do.

> NOTE: Information on how to denote a constructor in UML can be found in Appendix F on this book's companion website at pearsonhighered.com/gaddis.

A constructor looks like a regular function except that its name must be the same as the name of the class it is a part of. This is how the compiler knows that a particular member function is a constructor. Also, a constructor is not allowed to have a return type.
