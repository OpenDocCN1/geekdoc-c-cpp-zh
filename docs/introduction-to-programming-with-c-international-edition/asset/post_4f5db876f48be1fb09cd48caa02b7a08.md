
```
// The radius of this circle
double radius;

// Construct a default circle object
Circle();

// Construct a circle object
Circle(double);

// Return the area of this circle
double getArea();
}
#endif
```

Recall that the statements preceded by the pound sign (#) are preprocessor directives. They are interpreted by the C++ preprocessor. The preprocessor directive #ifndef stands for “if not defined.” Line 1 tests whether the symbol CIRCLE_H is already defined. If not, define the symbol in line 2 using the #define directive and the rest of the header file is included; otherwise, the rest of the header file is skipped. The #endif directive is used to indicate the end of header file. To avoid multiple-inclusion errors, define a class using the following template and convention for naming the symbol:

```
#ifndef ClassName_H
#define ClassName_H

A class header for the class named ClassName

#endif
```

If you replace Circle.h by CircleWithInclusionGuard.h in Listings 9.6 and 9.7, the program will not have the multiple-inclusion error.

- **9.12** What might cause multiple-inclusion errors? How do you prevent multiple inclusions of header files?
- **9.13** What is the #define directive for?

## 9.8 Inline Functions in Classes

*You can define short functions as inline functions to improve performance.*

Section 6.10, “Inline Functions,” introduced how to improve function efficiency using inline functions. When a function is implemented inside a class definition, it automatically becomes an inline function. This is also known as *inline definition*. For example, in the following definition for class A, the constructor and function f1 are automatically inline functions, but function f2 is not.

```
class A
{
public:
    A()
    {
        // Do something;
    }

    double f1()
    {
        // Return a number
    }
double f2();
};
```

There is another way to define inline functions for classes. You may define inline functions in the class's implementation file. For example, to define function f2 as an inline function, precede the inline keyword in the function header as follows:

```
// Implement function as inline
inline double A::f2()
{
    // Return a number
}
```

As noted in Section 6.10, short functions are good candidates for inline functions, but long functions are not.

- **9.14** How do you implement all functions inline in Listing 9.4, Circle.cpp?

## 9.9 Data Field Encapsulation

> Key Point
> Making data fields private protects data and makes the class easy to maintain.

The data fields radius in the Circle class in Listing 9.1 can be modified directly (e.g., circle1.radius = 5). This is not a good practice—for two reasons:

- First, data may be tampered with.
- Second, it makes the class difficult to maintain and vulnerable to bugs. Suppose you want to modify the Circle class to ensure that the radius is nonnegative after other programs have already used the Circle class. You have to change not only the Circle class, but also the programs that use the Circle class. This is because the clients may have modified the radius directly (e.g., myCircle.radius = -5).

To prevent direct modifications of properties, you should declare the data field private, using the private keyword. This is known as data field encapsulation. Making the radius data field private in the Circle class, you can define the class as follows:

```
class Circle
{
public:
    Circle();
    Circle(double);
    double getArea();
private:
    double radius;
};
```

A private data field cannot be accessed by an object through a direct reference outside the class that defines the private field. But often a client needs to retrieve and/or modify a data field. To make a private data field accessible, provide a get function to return the field's value. To enable a private data field to be updated, provide a set function to set a new value.

> Note
> Colloquially, a get function is referred to as an accessor, and a set function is referred to as a mutator.

A get function has the following signature:

```
returnType getPropertyName()
```

If the returnType is bool, by convention the get function should be defined as follows: bool accessor

```
bool isPropertyName()
```

A set function has the following signature:

```
void setPropertyName(dataType propertyValue)
```

Let us create a new circle class with a private data field radius and its associated accessor and mutator functions. The class diagram is shown in Figure 9.6. The new circle class is defined in Listing 9.9.

![](img/a3e51f581794c1a71fc8822a36605679_381_0.png)

**FIGURE 9.6** The Circle class encapsulates circle properties and provides get/set and other functions.

**LISTING 9.9** CircleWithPrivateDataFields.h

```
1 #ifndef CIRCLE_H
2 #define CIRCLE_H
3
4 class Circle
5 {
6 public:
7 Circle();
8 Circle(double);
9 double getArea();
10 double getRadius();
11 void setRadius(double);
12
13 private:
14 double radius;
15 };
16
17 #endif
```

Listing 9.10 implements the class contract specified in the header file in Listing 9.9.

**LISTING 9.10** CircleWithPrivateDataFields.cpp

```
1 #include "CircleWithPrivateDataFields.h"
2
3 // Construct a default circle object
4 Circle::Circle()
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

The getRadius() function (lines 22–25) returns the radius, and the setRadius(newRadius) function (line 28–31) sets a new radius into the object. If the new radius is negative, 0 is set to the radius in the object. Since these functions are the only ways to read and modify radius, you have total control over how the radius property is accessed. If you have to change the functions' implementation, you need not change the client programs. This makes the class easy to maintain.

Listing 9.11 is a client program that uses the Circle class to create a Circle object and modifies the radius using the setRadius function.

**LISTING 9.11** TestCircleWithPrivateDataFields.cpp

```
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

The area of the circle of radius 1 is 3.14159
The area of the circle of radius 5 is 78.5397
The area of the circle of radius 100 is 31415.9

The data field radius is declared private. Private data can be accessed only within their defining class. You cannot use circle.radius in the client program. A compile error would occur if you attempted to access private data from a client.

> Tip
> To prevent data from being tampered with and to make the class easy to maintain, the data fields in this book will be private.

- 9.15 What is wrong in the following code? (Use the Circle class defined in Listing 9.9, CircleWithPrivateDataFields.h)
- Circle c;
- cout << c.radius << endl;

- 9.16 What is an accessor function? What is a mutator function? What are the naming conventions for such functions?

- 9.17 What are the benefits of data field encapsulation?

## 9.10 The Scope of Variables

The scope of instance and static variables is the entire class, regardless of where the variables are declared.

Chapter 6 discussed the scope of global variables, local variables, and static local variables. Global variables are declared outside all functions and are accessible to all functions in its scope. The scope of a global variable starts from its declaration and continues to the end of the program. Local variables are defined inside functions. The scope of a local variable starts from its declaration and continues to the end of the block that contains the variable. Static local variables are permanently stored in the program so they can be used in the next call of the function.

The data fields are declared as variables and are accessible to all constructors and functions in the class. Data fields and functions can be in any order in a class. For example, all the following declarations are the same:

| class Circle<br>{<br>public:<br>Circle();<br>Circle(double);<br>double getArea();<br>double getRadius();<br>void setRadius(double);<br>private:<br>double radius;<br>}; | class Circle<br>{<br>public:<br>Circle();<br>Circle(double);<br>Circle(double);<br>private:<br>double radius;<br>public:<br>double getArea();<br>double getRadius();<br>void setRadius(double);<br>}; | class Circle<br>{<br>private:<br>double radius;<br>public:<br>double getArea();<br>double getRadius();<br>void setRadius(double);<br>public:<br>Circle();<br>Circle(double);<br>}; |
|---|---|---|
| (a) | (b) | (c) |
