```
// The radius of this circle
double radius;
// Construct a default circle object
Circle() {}
// Construct a circle object
Circle(double);
// Return the area of this circle
double getArea();
};
#endif
```

Recall that the statements preceded by the pound sign (#) are preprocessor directives. They are interpreted by the C++ preprocessor. The preprocessor directive #ifndef stands for “if not defined.” Line 1 tests whether the symbol CIRCLE_H is already defined. If not, define the symbol in line 2 using the #define directive and the rest of the header file is included; otherwise, the rest of the header file is skipped. The #endif directive is needed to indicate the end of header file.

To avoid multiple-inclusion errors, define a class using the following template and convention for naming the symbol:

```
#ifndef ClassName_H
#define ClassName_H
A class header for the class named ClassName
#endif
```

If you replace Circle.h by CircleWithInclusionGuard.h in Listings 9.6 and 9.7, the program will not have the multiple-inclusion error.

+   9.12 What might cause multiple-inclusion errors? How do you prevent multiple inclusions of header files?

+   9.13 What is the #define directive for?

# 9.8 Inline Functions in Classes

You can define short functions as inline functions to improve performance.

Section 6.10, “Inline Functions,” introduced how to improve function efficiency using inline functions. When a function is implemented inside a class definition, it automatically becomes an inline function. This is also known as inline definition. For example, in the following definition for class A, the constructor and function f1 are automatically inline functions, but function f2 is not.

```
class A
{
public:
A()
{
// Do something;
}
}
double f1()
{
// Return a number
}
```