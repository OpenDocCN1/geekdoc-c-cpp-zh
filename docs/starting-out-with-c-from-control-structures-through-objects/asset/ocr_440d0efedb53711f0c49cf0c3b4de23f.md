For example, suppose we wish to expand the Rectangle class so it throws one type of exception when a negative value is specified for the width, and another type of exception when a negative value is specified for the length. First, we declare two different exception classes, such as:

```
// Exception class for a negative width
class NegativeWidth
{
};

// Exception class for a negative length
class NegativeLength
{
};
```

An instance of NegativeWidth will be thrown when a negative value is specified for the width, and an instance of NegativeLength will be thrown when a negative value is specified for the length. The code for the modified Rectangle class is shown here. (These files are stored in the Student Source Code Folder Chapter 16\Rectangle Version 2.)

# Contents of Rectangle.h (Version 2)

```
1  // Specification file for the Rectangle class
2  #ifndef RECTANGLE_H
3  #define RECTANGLE_H
4  
5  class Rectangle
6  {
7   private:
8    double width;   // The rectangle's width
9    double length;  // The rectangle's length
10  public:
11   // Exception class for a negative width
12   class NegativeWidth
13   {
14    };
15   // Exception class for a negative length
16   class NegativeLength
17   {
18   };
19   // Default constructor
20   Rectangle()
21   { width = 0.0; length = 0.0; }
22  
23   // Mutator functions, defined in Rectangle.cpp
24   void setWidth(double);
25   void setLength(double);
26  
27   // Accessor functions
28   double getWidth() const
29   { return width; }
30  
31   double getLength() const
32   { return length; }
33 
```