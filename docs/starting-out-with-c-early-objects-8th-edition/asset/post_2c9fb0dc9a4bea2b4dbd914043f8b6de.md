
### Program 7-1 (continued)

```cpp
19 int main()
20 {
21     // Define 2 Circle objects
22     Circle circle1,
23         circle2;
24
25     // Call the setRadius function for each circle
26     circle1.setRadius(1);     // This sets circle1's radius to 1.0
27     circle2.setRadius(2.5);   // This sets circle2's radius to 2.5
28
29     // Call the getArea function for each circle and
30     // display the returned result
31     cout << "The area of circle1 is " << circle1.getArea() << endl;
32     cout << "The area of circle2 is " << circle2.getArea() << endl;
33
34     return 0;
35 }
```

### Program Output

The area of circle1 is 3.14
The area of circle2 is 19.625

## Accessors and Mutators

Notice in lines 13 and 16 of Program 7-1 how the class member functions setRadius and getArea use the member variable radius. They do not need to use the dot operator to reference it because member functions of a class can access member variables of the same class like regular variables, without any extra notation. Notice also that the class member function getArea only uses, but does not modify, the member variable radius. A function like this, that uses the value of a class variable but does not change it, is known as an accessor. The function setRadius, on the other hand, modifies the contents of radius. A member function like this, which stores a value in a member variable or changes its value, is known as a mutator. Some programmers refer to mutators as set functions or setter functions because they set the value of a class variable and refer to accessors as get functions or getter functions because they just retrieve or use the value.

## 7.5 Defining Member Functions

CONCEPT: Class member functions can be defined either inside or outside the class declaration.

Class member functions are defined similarly to regular functions. Except for a few special cases we will look at later, they have a function header that includes a return type (which may be void), a function name, and a parameter list (which may possibly be empty). The statements that carry out the actions of the function are contained within a pair of braces that follow the function header.

When we defined the `Circle` class in the previous section, we defined its two member functions within the class declaration itself. When a class function is defined there, it is called an _inline function_. Inline functions provide a convenient way to contain function information within a class declaration, but they can only be used when a function body is very short, usually a single line. When a function body is longer, we place a prototype for the function in the class declaration, instead of the function definition itself. We then put the function definition outside the class declaration, either following it or in a separate file.

Even though the two functions in our `Circle` class are short enough to be written as inline functions, we will rewrite them as regular functions, defined outside the class declaration, to illustrate how this is done. Inside the class declaration the functions will be replaced by the following prototypes:

```
void setRadius(double);
double getArea();
```

Following the class declaration we will place a _function implementation_ section containing the following function definitions:

```
void Circle::setRadius(double r)
{   radius = r;
}

double Circle::getArea()
{   return 3.14 * pow(radius, 2);
}
```

Notice that these look like ordinary functions except that the class name and a double colon (::) are placed after the function return type, just before the function name. The :: symbol is called the _scope resolution operator_. It is needed to indicate that these are class member functions and to tell the compiler which class they belong to.

> **WARNING!** The class name and scope resolution operator are an extension of the function name. When a function is defined outside the class declaration, these must be present and must be located immediately before the function name in the function header.

Here are some additional examples to illustrate how the scope resolution is used when a class function is defined outside the class declaration.

```
double getArea()        // Wrong! The class name and scope
                          // resolution operator are missing.

Circle::double getArea() // Wrong! The class name and scope
                           // resolution operator are misplaced.

double Circle::getArea()  // Correct!
```

Program 7-2 revises Program 7-1 to define the class member functions outside the class.

## Program 7-2

```cpp
1 // This program demonstrates a simple class with member functions
2 // defined outside the class declaration.
3 #include <iostream>
4 #include <cmath>
5 using namespace std;
6
7 // Circle class declaration
8 class Circle
9 { private:
10 double radius; // This is a member variable.
11
12 public:
13 void setRadius(double); // These are just prototypes
14 double getArea(); // for the member functions.
15 };
16
17 // The member function implementation section follows. It contains the
18 // actual function definitions for the Circle class member functions.
19
20 /**********************************************************************
21 * Circle::setRadius *
22 * This function copies the argument passed into the parameter to *
23 * the private member variable radius. *
24 ***********************************************************************/
25 void Circle::setRadius(double r)
26 { radius = r;
27 }
28
29 /**********************************************************************
30 * Circle::getArea *
31 * This function calculates and returns the Circle object's area. *
32 * It does not need any parameters because it already has access *
33 * to the member variable radius. *
34 ***********************************************************************/
35 double Circle::getArea()
36 { return 3.14 * pow(radius, 2);
37 }
38
39 /**********************************************************************
40 * main *
41 ***********************************************************************/
42 int main()
43 {
44 Circle circle1, // Define 2 Circle objects
45 circle2;
46
47 circle1.setRadius(1); // This sets circle1's radius to 1.0
48 circle2.setRadius(2.5); // This sets circle2's radius to 2.5
```

### Program 7-2 (continued)

```cpp
// Get and display each circle's area
cout << "The area of circle1 is " << circle1.getArea() << endl;
cout << "The area of circle2 is " << circle2.getArea() << endl;

return 0;
}
```

Program Output is the same as for Program 7-1.

## Naming Conventions for Class Member Functions

Program 7-3 provides another example using classes and objects. It declares and implements a Rectangle class that has two private member variables and five public member functions. Notice that the names of the member functions in Program 7-3 all begin with the word set or the word get. Functions setLength and setWidth are mutator, or set, functions. It is common to name a mutator with the word set followed by the name of the member variable whose value it is setting. As you would expect, the setLength function sets the value of the length member variable and the setWidth function sets the value of the width member variable.

Member functions getLength and getWidth are accessor, or get, functions. It is common to name an accessor with the word get followed by the name of the member variable whose value it is getting. Function getLength returns the value stored in the length member variable, while getWidth returns the value stored in the width member variable. The member function getArea also has a name that begins with get because it gets and returns the area, even though it calculates this value rather than retrieving it from a member variable.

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
    double getLength();
    double getWidth();
    double getArea();
};
```

(program continues)
