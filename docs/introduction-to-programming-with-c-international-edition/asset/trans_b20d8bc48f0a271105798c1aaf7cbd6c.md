

## 匿名对象

Usually you create a named object and later access its members through its name. Occasionally you may create an object and use it once. In this case, you don’t have to name it. Such objects are called *anonymous objects*.

The syntax to create an anonymous object using the no-arg constructor is

```
ClassName()
```

The syntax to create an anonymous object using the constructor with arguments is

```
ClassName(arguments)
```

For example,

```
circle1 = Circle();
```

creates a `Circle` object using the no-arg constructor and copies its contents to `circle1`.

```
circle1 = Circle(5);
```

creates a `Circle` object with radius 5 and copies its contents to `circle1`.

For example, the following code creates `Circle` objects and invokes their `getArea()` function.

```
cout << "Area is " << Circle().getArea() << endl;
cout << "Area is " << Circle(3).getArea() << endl;
```

As you see from these examples, you may create an anonymous object if it will not be referenced later.

## 无参构造函数

### Caution

Please note that in C++, to create an anonymous object using the no-arg constructor, you have to add parentheses after the constructor name (e.g., `Circle()`). To create a named object using the no-arg constructor, you use the parentheses after the constructor name (e.g., use `Circle circle1` rather than `Circle circle1()`).
This is the required syntax, which you just have to accept.

## Check Point

**9.1** Describe the relationship between an object and its defining class. How do you define a class? How do you declare and create an object?

**9.2** What are the differences between constructors and functions?

**9.3** How do you create an object using a no-arg constructor? How do you create an object using a constructor with arguments?

**9.4** Once an object name is declared, can it be reassigned to reference another object?

**9.5** Assuming that the `Circle` class is defined in Listing 9.1, show the printout of the following code:

```
Circle c1(5);
Circle c2(6);
c1 = c2;
cout << c1.radius << " " << c2.radius << endl;
```

**9.6** What is wrong in the following code? (Use the `Circle` class defined in Listing 9.1, TestCircle.cpp.)

```
int main()
{
    Circle c1();
    cout << c1.getRadius() << endl;
    return 0;
}
```

```
int main()
{
    Circle c1(5);
    Circle c1(6);
    return 0;
}
```

**9.7** What is wrong in the following code?

```
class Circle
{
public:
    Circle()
    {
    }
    double radius = 1;
};
```

**9.8** Which of the following statements is correct?

Circle c;
Circle c();

**9.9** Suppose the following two are independent statements. Are they correct?

Circle c;
Circle c = Circle();

## 9.6 将类定义与实现分离

Separating class definition from class implementation makes the class easy to maintain.

C++ allows you to separate class definition from implementation. The class definition describes the contract of the class and the class implementation carries out the contract. The class definition simply lists all the data fields, constructor prototypes, and function prototypes. The class implementation implements the constructors and functions. The class definition and implementation may be in two separate files. Both files should have the same name but different extension names. The class definition file has an extension name .h (h means header) and the class implementation file the extension name .cpp. Listings 9.3 and 9.4 present the Circle class definition and implementation.

### LISTING 9.3 Circle.h

```
class Circle
{
public:
// The radius of this circle
double radius;
// Construct a default circle object
Circle()

// Construct a circle object
Circle(double);

// Return the area of this circle
double getArea();
}
```

![](img/a3e51f581794c1a71fc8822a36605679_375_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_376_0.png)

### Caution

It is a common mistake to omit the semicolon (;) at the end of the class definition.

### LISTING 9.4 Circle.cpp

```
#include "Circle.h"

// Construct a default circle object
Circle::Circle()
{
  radius = 1;
}

// Construct a circle object
Circle::Circle(double newRadius)
{
  radius = newRadius;
}

// Return the area of this circle
double Circle::getArea()
{
  return radius * radius * 3.14159;
}
```

The :: symbol, known as the binary scope resolution operator, specifies the scope of a class member in a class. Here, Circle:: preceding each constructor and function in the Circle class tells the compiler that these constructors and functions are defined in the Circle class. Listing 9.5 is a program that uses the Circle class. Such a program that uses the class is often referred to as a client of the class.

### LISTING 9.5 TestCircleWithHeader.cpp

```
#include <iostream>
#include "Circle.h"

using namespace std;

int main()
{
  Circle circle1;
  Circle circle2(5.0);

  cout << "The area of the circle of radius "
  << circle1.getRadius() << " is " << circle1.getArea() << endl;
  cout << "The area of the circle of radius "
  << circle2.getRadius() << " is " << circle2.getArea() << endl;

  // Modify circle radius
  circle2.radius = 100;
  cout << "The area of the circle of radius "
  << circle2.radius << " is " << circle2.getArea() << endl;

  return 0;
}
```

The area of the circle of radius 1 is 3.14159
The area of the circle of radius 5 is 78.5397
The area of the circle of radius 100 is 31415.9

There are at least two benefits for separating a class definition from implementation.

- 1. It hides implementation from definition. You can feel free to change the implementation. The client program that uses the class does not need to change as long as the definition is not changed.

- 2. As a software vendor, you can just provide the customer with the header file and class object code without revealing the source code for implementing the class. This protects the software vendor's intellectual property.

**Note**
To compile a main program from the command line, you need to add all its supporting files in the command. For example, to compile TestCircleWithDefinition.cpp using a GNU C++ compiler, the command is

g++ Circle.h Circle.cpp TestCircleWithHeader.cpp -o Main

**Note**
If the main program uses other programs, all of these program source files must be present in the project pane in the IDE. Otherwise, you may get linking errors. For example, to run TestCircleWithHeader.cpp, you need to place TestCircleWithHeader.cpp, Circle.cpp, and Circle.h in the project pane in Visual C++, as shown in Figure 9.5.

![](img/a3e51f581794c1a71fc8822a36605679_377_0.png)

FIGURE 9.5 For the program to run, you need to place all dependent files in the project pane.

## Check Point

- 9.10 How do you separate class definition from implementation?

- 9.11 What is the output of the following code? (Use the Circle class defined in Listing 9.3, Circle.h.)

```
int main()
{
 Circle c1;
 Circle c2(6);
 c1 = c2;
 cout << c1.getArea() << endl;
 return 0;
}
```

```
int main()
{
 cout << Circle(8).getArea()
 << endl;
 return 0;
}
```

## 9.7 防止多重包含

Inclusion guard prevents header files to be included multiple times.

It is a common mistake to include, inadvertently, the same header file in a program multiple times. Suppose Head.h includes Circle.h and TestHead.cpp includes both Head.h and Circle.h, as shown in Listings 9.6 and 9.7.

### Listing 9.6 Head.h

```
#include "Circle.h"
// Other code in Head.h omitted
```

### Listing 9.7 TestHead.cpp

```
#include "Circle.h"
#include "Head.h"
int main()
{
 // Other code in TestHead.cpp omitted
}
```

If you compile TestHead.cpp, you will get a compile error indicating that there are multiple definitions for Circle. What is wrong here? Recall that the C++ preprocessor inserts the contents of the header file at the position where the header is included. Circle.h is included in line 1. Since the header file for Circle is also included in head.h (see line 1 in Listing 9.6), the preprocessor will add the definition for the Circle class another time as result of including head.h in TestHead.cpp, which causes the multiple-inclusion errors.

The C++ #ifndef directive along with the #define directive can be used to prevent a header file from being included multiple times. This is known as inclusion guard. To make this work, you have to add three lines to the header file. The three lines are highlighted in Listing 9.8.

### Listing 9.8 CircleWithInclusionGuard.h

```
#ifndef CIRCLE_H
#define CIRCLE_H
class Circle
{
public:
```

