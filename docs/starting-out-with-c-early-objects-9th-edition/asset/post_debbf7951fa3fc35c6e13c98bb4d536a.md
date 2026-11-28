
7.22 Write a class declaration for a class named Pizza that has the data members price, a double, and size, a Circle object (declared in question 7.21). It also has member functions: setPrice, setSize, and costPerSqIn. Write the code for these as inline functions.

7.23 Write four lines of code that might appear in a client program using the Pizza class to do the following:
- Define an instance of the Pizza class named myPizza.
- Call a Pizza function to set the price.
- Call a Pizza function to set the size (i.e., the radius).
- Call a Pizza function to return the price per square inch and then print it.

## 7.11 Focus on Software Engineering: Separating Class Specification, Implementation, and Client Code

CONCEPT: Usually class declarations are stored in their own header files and member function definitions are stored in their own .cpp files.

In the programs we've looked at so far, the class declaration, the member function definitions, and the application program that uses the class are all stored in one file. A more conventional way of designing C++ programs is to store these in three separate files. Typically, program components are stored in the following fashion:

- Class declarations are stored in their own header files. A header file that contains a class declaration is called a class specification file. The name of the class specification file is usually the same as the name of the class, with a .h extension. For example, the Rectangle class would be declared in the file Rectangle.h.
- Any program that uses the class should #include this header file.
- The member function definitions for a class are stored in a separate .cpp file, which is called the class implementation file. The file usually has the same name as the class, with the .cpp extension. For example the Rectangle class member functions would be defined in the file Rectangle.cpp.
- The class .cpp file should be compiled and linked with the application program that uses the class. This program, also known as the client program, or client code, is the one that includes the main function. This process can be automated with a project or make utility. Integrated development environments such as Visual Studio also provide the means to create multi-file projects.

Let's see how we could rewrite Program 7-3, the rectangle program, using this design approach. First, the Rectangle class declaration would be stored in the following Rectangle.h file.

### Contents of Rectangle.h

```cpp
1 // Rectangle.h is the Rectangle class specification file.
2 #ifndef RECTANGLE_H
3 #define RECTANGLE_H
4
5 // Rectangle class declaration
6 class Rectangle
7 {
8    private:
9       double length;
10      double width;
11    public:
12      bool setLength(double);
13      bool setWidth(double);
14      double getLength();
15      double getWidth();
16      double calcArea();
17 };
18 #endif
```

This is the specification file for the Rectangle class. It contains only the declaration of the Rectangle class. It does not contain any member function definitions. When we write other programs that use the Rectangle class, we can have an #include directive that includes this file. That way, we won't have to write the class declaration in every program that uses the Rectangle class.

This file also introduces two new preprocessor directives: #ifndef and #endif. The #ifndef directive that appears in line 2 is called an include guard. It prevents the header file from accidentally being included more than once. When your main program file has an #include directive for a header file, there is always the possibility that the header file will have an #include directive for a second header file. If your main program file also has an #include directive for the second header file, the preprocessor will include the second header file twice. Unless an include guard has been written into the second header file, an error will occur because the compiler will process the declarations in the second header file twice. Let's see how an include guard works.

The word #ifndef stands for “if not defined.” It is used to determine whether or not a specific constant has already been defined with another #define directive. When the Rectangle.h file is being compiled, the #ifndef directive checks for the existence of a constant named RECTANGLE_H. If this constant has not been defined yet, it is immediately defined in line 3, and the rest of the file is included. However, if the constant has already been defined, it means that this file has already been included. In that case, it is not included a second time. Instead, everything between the #ifndef and #endif directives is skipped. Note that the constant used in the #ifndef and #define directives should be written in all capital letters and is customarily named FILENAME_H, where FILENAME is the name of the header file.

Next we need an implementation file that contains the class member function definitions. The implementation file for the Rectangle class is Rectangle.cpp.

### Contents of Rectangle.cpp

```cpp
1 // Rectangle.cpp is the Rectangle class function implementation file.
2 #include "Rectangle.h"
3
4 /**********************************************************************
5  *
6  * Rectangle::setLength
7  * If the argument passed to the setLength function is zero or
8  * greater, it is copied into the member variable length, and true
9  * is returned. If the argument is negative, the value of length
10 * remains unchanged and false is returned.
11 ************************************************************************/
12 bool Rectangle::setLength(double len)
13 {
14    bool validData = true;
15
16    if (len >= 0)      // If the len is valid
17       length = len;   // copy it to length
18    else
19       validData = false;   // else leave length unchanged
20
21    return validData;
22 }
23
24 /**********************************************************************
25  *
26  * Rectangle::setWidth
27  * If the argument passed to the setWidth function is zero or
28  * greater, it is copied into the member variable width, and true
29  * is returned. If the argument is negative, the value of width
30 * remains unchanged and false is returned.
31 ************************************************************************/
32 bool Rectangle::setWidth(double w)
33 {
34    bool validData = true;
35
36    if (w >= 0)     // If w is valid
37       width = w;   // copy it to width
38    else
39       validData = false; // else leave width unchanged
40
41    return validData;
42 }
43
44 /**********************************************************************
45  *
46  * Rectangle::getLength
47  * This function returns the value in member variable length.
48 ************************************************************************/
49 double Rectangle::getLength()
50 {
51    return length;
52 }
53
54 /***********************************************************************
55 * Rectangle::getWidth *
56 * This function returns the value in member variable width. *
57 ************************************************************************/
58 double Rectangle::getWidth()
59 {
60    return width;
61 }
62
63 /***********************************************************************
64 * Rectangle::calcArea *
65 * This function calculates and returns the area of the rectangle. *
66 ************************************************************************/
67 double Rectangle::calcArea()
68 {
69    return length * width;
70 }
```

Look at the code for the five functions. Notice that the three accessor functions, getLength, getWidth, and calcArea, are the same as those that appeared in Program 7-3. However, a change has been made to the two mutator functions, setLength and setWidth, to illustrate another way that public class functions can safeguard private member data. In Program 7-3, the setLength and setWidth functions use a default value for length and width if invalid data is passed to them. In the Rectangle.cpp code, these two functions return a Boolean value indicating whether or not the value received was stored in the member variable. If a valid argument is received, it is stored in the member variable and true is returned. If an invalid argument is received, the member variable is left unchanged and false is returned. The client program that uses this class must test the returned Boolean value to determine how to proceed.

Now look at line 2, which has the following #include directive:

```cpp
#include "Rectangle.h"
```

This directive includes the Rectangle.h file, which contains the Rectangle class declaration. Notice that the name of the header file is enclosed in double-quote characters ( " ) instead of angled brackets ( < >). When you include a C++ system header file, such as iostream, you enclose the name of the file in angled brackets. This indicates that the file is located in the compiler's include file directory. That is the directory or folder where all of the standard C++ header files are located. When you include a header file that you have written, such as a class specification file, you enclose the name of the file in double quote marks. This indicates that the file is located in the current project directory.

Any file that uses the Rectangle class must have an #include directive for the Rectangle.h file. We need to include Rectangle.h in the class specification file because the functions in this file belong to the Rectangle class. Before the compiler can process a function with Rectangle:: in its name, it must have already processed the Rectangle class declaration.

Program 7-12 is a modified version of Program 7-3. Notice that it is much shorter than Program 7-3 because it does not contain the Rectangle class declaration or member function definitions. Instead, it is designed to be compiled and linked with the class specification and implementation files. Program 7-12 only needs to contain the client code that creates and uses a Rectangle object.
