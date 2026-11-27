
The IntegerList class allows you to store and retrieve numbers in a dynamically allocated array of integers. Here is a synopsis of the members.

| Member | Description |
|---|---|
| list | A pointer to an int. This member points to the dynamically allocated array of integers. |
| numElements | An integer that holds the number of elements in the dynamically allocated array. |
| isValid | This function validates a subscript into the array. It accepts a subscript value as an argument, and returns boolean true if the subscript is in the range 0 through numElements - 1. If the value is outside that range, boolean false is returned. |
| Constructor | The class constructor accepts an int argument that is the number of elements to allocate for the array. The array is allocated and each element is set to zero. |
| setElement | The setElement member function sets a specific element of the list array to a value. The first argument is the element subscript, and the second argument is the value to be stored in that element. The function uses isValid to validate the subscript. If an invalid subscript is passed to the function, the program aborts. |
| getElement | The getElement member function retrieves a value from a specific element in the list array. The argument is the subscript of the element whose value is to be retrieved. The function uses isValid to validate the subscript. If the subscript is valid, the value is returned. If the subscript is invalid, the program aborts. |

Program 13-15 demonstrates the class. A loop uses the setElement member to fill the array with 9s and prints an asterisk on the screen each time a 9 is successfully stored. Then another loop uses the getElement member to retrieve the values from the array and prints them on the screen. Finally, a statement uses the setElement member to demonstrate the subscript validation by attempting to store a value in element 50.

Program 13-15

```cpp
// This program demonstrates the IntegerList class.
#include <iostream>
#include "IntegerList.h"
using namespace std;

int main()
{
   const int SIZE = 20;
   IntegerList numbers(SIZE);
   int val, x;

// Store 9s in the list and display an asterisk
// each time a 9 is successfully stored.

for (x = 0; x < SIZE; x++)
{
    numbers.setElement(x, 9);
    cout << "* ";
}
cout << endl;

// Display the 9s.
for (x = 0; x < SIZE; x++)
{
    val = numbers.getElement(x);
    cout << val << " ";
}
cout << endl;

// Attempt to store a value outside the list's bounds.
numbers.setElement(50, 9);

// Will this message display?
cout << "Element 50 successfully set.\n";
return 0;
}
```

Program Output
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *
9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9 9
Error: Invalid subscript

## 13.15 Focus on Object-Oriented Design: The Unified Modeling Language (UML)

> CONCEPT: The Unified Modeling Language provides a standard method for graphically depicting an object-oriented system.

When designing a class it is often helpful to draw a UML diagram. UML stands for Unified Modeling Language. The UML provides a set of standard diagrams for graphically depicting object-oriented systems. Figure 13-18 shows the general layout of a UML diagram for a class. Notice that the diagram is a box that is divided into three sections. The top section is where you write the name of the class. The middle section holds a list of the class's member variables. The bottom section holds a list of the class's member functions.

### Figure 13-18

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_801_0.png)

Earlier in this chapter you studied a Rectangle class that could be used in a program that works with rectangles. The first version of the Rectangle class that you studied had the following member variables:

- width
- length

The class also had the following member functions:

- setWidth
- setLength
- getWidth
- getLength
- getArea

From this information alone we can construct a simple UML diagram for the class, as shown in Figure 13-19.

### Figure 13-19

| Rectangle |
|---|
| width |
| length |
| setWidth() |
| setLength() |
| getWidth() |
| getLength() |
| getArea() |

The UML diagram in Figure 13-19 tells us the name of the class, the names of the member variables, and the names of the member functions. The UML diagram in Figure 13-19 does not convey many of the class details, however, such as access specification, member variable data types, parameter data types, and function return types. The UML provides optional notation for these types of details.

### Showing Access Specification in UML Diagrams

The UML diagram in Figure 13-19 lists all of the members of the Rectangle class but does not indicate which members are private and which are public. In a UML diagram you may optionally place a - character before a member name to indicate that it is private, or a + character to indicate that it is public. Figure 13-20 shows the UML diagram modified to include this notation.

### Figure 13-20

| Rectangle |
|---|
| - width |
| - length |
| + setWidth() |
| + setLength() |
| + getWidth() |
| + getLength() |
| + getArea() |

### Data Type and Parameter Notation in UML Diagrams

The Unified Modeling Language also provides notation that you may use to indicate the data types of member variables, member functions, and parameters. To indicate the data type of a member variable, place a colon followed by the name of the data type after the name of the variable. For example, the width variable in the Rectangle class is a double. It could be listed as follows in the UML diagram:

```
- width : double
```

> NOTE: In UML notation the variable name is listed first, then the data type. This is the opposite of C++ syntax, which requires the data type to appear first.

The return type of a member function can be listed in the same manner: After the function's name, place a colon followed by the return type. The Rectangle class's getLength function returns a double, so it could be listed as follows in the UML diagram:

```
+ getLength() : double
```

Parameter variables and their data types may be listed inside a member function's parentheses. For example, the Rectangle class's setLength function has a double parameter named len, so it could be listed as follows in the UML diagram:

```
+ setLength(len : double) : void
```

Figure 13-21 shows a UML diagram for the Rectangle class with parameter and data type notation.

### Figure 13-21

| Rectangle |
|---|
| - width : double |
| - length : double |
| + setWidth(w : double) : void |
| + setLength(len : double) : void |
| + getWidth() : double |
| + getLength() : double |
| + getArea() : double |

### Showing Constructors and Destructors in a UML Diagram

There is more than one accepted way of showing a class constructor in a UML diagram. In this book we will show a constructor just as any other function, except we will list no return type. For example, Figure 13-22 shows a UML diagram for the third version of the InventoryItem class that we looked at.

### Figure 13-22

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_803_0.png)

## Focus on Object-Oriented Design: Finding the Classes and Their Responsibilities

> CONCEPT: One of the first steps in creating an object-oriented application is determining the classes that are necessary, and their responsibilities within the application.

So far you have learned the basics of writing a class, creating an object from the class, and using the object to perform operations. This knowledge is necessary to create an object-oriented application, but it is not the first step in designing the application. The first step is to analyze the problem that you are trying to solve and determine the classes that you will need. In this section we will discuss a simple technique for finding the classes in a problem and determining their responsibilities.

### Finding the Classes

When developing an object-oriented application, one of your first tasks is to identify the classes that you will need to create. Typically, your goal is to identify the different types of real-world objects that are present in the problem, and then create classes for those types of objects within your application.
