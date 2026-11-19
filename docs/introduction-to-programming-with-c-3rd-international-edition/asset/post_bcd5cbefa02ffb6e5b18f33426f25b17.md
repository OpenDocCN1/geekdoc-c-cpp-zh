
cout << "circle2.getNumberOfObjects() returns "
<< circle2.getNumberOfObjects() << endl;
return 0;
}
```

```
Number of circle objects created: 0
The area of the circle of radius 1 is 3.14159
Number of circle objects created: 1
The area of the circle of radius 5 is 78.5397
Number of circle objects created: 2
The area of the circle of radius 3.3 is 34.2119
circle1.getNumberOfObjects() returns 2
circle2.getNumberOfObjects() returns 2
```

Static variables and functions can be accessed without creating objects. Line 8 displays the number of objects, which is 0, since no objects have been created.

The main function creates two circles, circle1 and circle2 (lines 10, 16). The instance variable radius in circle1 is modified to 3.3 (line 22). This change does not affect the instance variable radius in circle2, since these two instance variables are independent. The static variable numberOfObjects becomes 1 after circle1 is created (line 10), and it becomes 2 after circle2 is created (line 16).

You can access static data fields and functions from the instances of the class—e.g., circle1.getNumberOfObjects() in line 27 and circle2.getNumberOfObjects() in line 29. But it is better to access them from the class name—e.g., Circle::getNumberOfObjects() in lines 27 and 29. circle1.getNumberOfObjects() and circle2.getNumberOfObjects() could be replaced by Circle::getNumberOfObjects(). This improves readability, because the reader can easily recognize the static function getNumberOfObjects().

> **Tip** Use ClassName::functionName(arguments) to invoke a static function and ClassName::staticVariable to access static variables. This improves readability, because the user can easily recognize the static function and data in the class.

> **Tip** How do you decide whether a variable or function should be instance or static? A variable or function that is dependent on a specific instance of the class should be an instance variable or function. A variable or function that is not dependent on a specific instance of the class should be a static variable or function. For example, every circle has its own radius. Radius is dependent on a specific circle. Therefore, radius is an instance variable of the Circle class. Since the getArea function is dependent on a specific circle, it is an instance function. Since numberOfObjects is not dependent on any specific instance, it should be declared static.

- 10.15 A data field and function can be declared as instance or static. What are the criteria for deciding?
- 10.16 Where do you initialize a static data field?
- 10.17 Suppose function f() is static defined in class C and c is an object of the C class. Can you invoke c.f(), C::f(), or c::f()?

## 10.6 Constant Member Functions

C++ also enables you to specify a constant member function to tell the compiler that the function should not change the value of any data fields in the object.

You used the const keyword to specify a constant parameter to tell the compiler that the parameter should not be changed in the function. You can also use the const keyword to specify a constant member function (or simply const function) to tell the compiler that the function does not change the data fields in the object. To do so, place the const keyword at the end of the function header. For example, you may redefine the Circle class in Listing 10.6 as shown in Listing 10.9, and the header file is implemented in Listing 10.10.

### LISTING 10.9 CircleWithConstantMemberFunctions.h
```cpp
#ifndef CIRCLE_H
#define CIRCLE_H

class Circle
{
public:
    Circle();
    Circle(double);
    double getArea() const;
    double getRadius() const;
    void setRadius(double);
    static int getNumberOfObjects();

private:
    double radius;
    static int numberOfObjects;
};
#endif
```

### LISTING 10.10 CircleWithConstantMemberFunctions.cpp
```cpp
#include "CircleWithConstantMemberFunctions.h"

int Circle::numberOfObjects = 0;

// Construct a circle object
Circle::Circle()
{
    radius = 1;
    numberOfObjects++;
}

// Construct a circle object
Circle::Circle(double newRadius)
{
    radius = newRadius;
    numberOfObjects++;
}

// Return the area of this circle
double Circle::getArea() const
{
    return radius * radius * 3.14159;
}

// Return the radius of this circle
double Circle::getRadius() const
{
    return radius;
}

// Set a new radius
void Circle::setRadius(double newRadius)
{
    radius = (newRadius >= 0) ? newRadius : 0;
}

// Return the number of circle objects
int Circle::getNumberOfObjects()
{
    return numberOfObjects;
}
```

Only instance member functions can be defined as constant functions. Like constant parameters, constant functions are for defensive programming. If your function mistakenly changes the value of data fields in a function, a compile error will be reported. Note that you can define only instance functions constant, not static functions. An instance get function should always be defined as a constant member function, because it does not change the contents of the object. If a function does not change the object being passed, you should define the parameter constant using the const keyword like this:

```cpp
void printCircle(const Circle& c)
{
    cout << "The area of the circle of "
        << c.getRadius() << " is " << c.getArea() << endl;
}
```

Note that this code will not compile if the getRadius() or getArea() function is not defined const. If you use the Circle class defined in Listing 9.9, the preceding function will not compile, because the getRadius() and getArea() are not defined const. However, if you use the Circle class defined in Listing 10.9, the preceding function will compile, because the getRadius() and getArea() are defined const.

**Tip** You can use the const modifier to specify a constant reference parameter or a constant member function. You should use the const modifier consistently whenever appropriate.

**10.18** True or false? Only instance member functions can be defined as constant functions.

**10.19** What is wrong in the following class definition?

```cpp
class Count
{
public:
    int count;
    Count(int c)
    {
        count = c;
    }
    Count()
    {
        count = 0;
    }

    int getCount() const
    {
        return count;
    }

    void incrementCount() const
    {
        count++;
    }
};
```

### 10.20 What is wrong in the following code?

```cpp
#include <iostream>
using namespace std;

class A
{
    public:
    A():
    double getNumber();

    private:
    double number;
};

A::A()
{
    number = 1;
}

double A::getNumber()
{
    return number;
}

void printA(const A& a)
{
    cout << "The number is " << a.getNumber() << endl;
}

int main()
{
    A myObject;
    printA(myObject);

    return 0;
}
```

![img/ee1edca5e149dc7b6a059a942086b278_416_0.png](img/ee1edca5e149dc7b6a059a942086b278_416_0.png)

## 10.7 Thinking in Objects

The procedural paradigm focuses on designing functions. The object-oriented paradigm couples data and functions together into objects. Software design using the object-oriented paradigm focuses on objects and operations on objects.

This book has introduced fundamental programming techniques for problem solving using loops, functions, and arrays. The study of these techniques lays a solid foundation for object-oriented programming. Classes provide more flexibility and modularity for building reusable software. This section uses the object-oriented approach to improve the solution for a problem introduced in Chapter 3. Observing the improvements, you will gain insight on the differences between the procedural programming and object-oriented programming and see the benefits of developing reusable code using objects and classes.

Listing 3.2, ComputeAndInterpretBMI.cpp, presented a program for computing body mass index. The program cannot be reused in other programs. To make the code reusable, define a function to compute body mass index as follows:

```cpp
double getBMI(double weight, double height)
```

This function is useful for computing body mass index for a specified weight and height. However, it has limitations. Suppose you need to associate the weight and height with a person’s name and birth date. You may declare separate variables to store these values. But these values are not tightly coupled. The ideal way to couple them is to create an object that contains them. Since these values are tied to individual objects, they should be stored in instance data fields. You can define a class named BMI, as shown in Figure 10.11.

![img/ee1edca5e149dc7b6a059a942086b278_417_0.png](img/ee1edca5e149dc7b6a059a942086b278_417_0.png)

### FIGURE 10.11 The BMI class encapsulates BMI information.

The BMI class can be defined as in Listing 10.11.

### LISTING 10.11 BMI.h
```cpp
1 #ifndef BMI_H
2 #define BMI_H
3
4 #include <string>
5 using namespace std;
6
7 class BMI
8 {
9 public:
```
