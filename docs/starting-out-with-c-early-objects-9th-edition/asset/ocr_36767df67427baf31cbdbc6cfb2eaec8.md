```
51 /***********************************************************************
52 * Rectangle::getWidth *
53 * This function returns the value in member variable width. *
54 ************************************************************************/
55 double Rectangle::getWidth()
56 {
57    return width;
58 }
59
60 /***********************************************************************
61 * Rectangle::calcArea *
62 * This function calculates and returns the area of the rectangle. *
63 ************************************************************************/
64 double Rectangle::calcArea()
65 {
66    return length * width;
67 }
```

Look at the code for the five functions. Notice that the three accessor functions, getLength, getWidth, and calcArea, are the same as those that appeared in Program 7-3. However, a change has been made to the two mutator functions, setLength and setWidth, to illustrate another way that public class functions can safeguard private member data. In Program 7-3, the setLength and setWidth functions use a default value for length and width if invalid data is passed to them. In the Rectangle.cpp code, these two functions return a Boolean value indicating whether or not the value received was stored in the member variable. If a valid argument is received, it is stored in the member variable and true is returned. If an invalid argument is received, the member variable is left unchanged and false is returned. The client program that uses this class must test the returned Boolean value to determine how to proceed.

Now look at line 2, which has the following #include directive:

```
#include "Rectangle.h"
```

This directive includes the Rectangle.h file, which contains the Rectangle class declaration. Notice that the name of the header file is enclosed in double-quote characters ( " ) instead of angled brackets ( < >). When you include a C++ system header file, such as iostream, you enclose the name of the file in angled brackets. This indicates that the file is located in the compiler's include file directory. That is the directory or folder where all of the standard C++ header files are located. When you include a header file that you have written, such as a class specification file, you enclose the name of the file in double quote marks. This indicates that the file is located in the current project directory.

Any file that uses the Rectangle class must have an #include directive for the Rectangle.h file. We need to include Rectangle.h in the class specification file because the functions in this file belong to the Rectangle class. Before the compiler can process a function with Rectangle:: in its name, it must have already processed the Rectangle class declaration.

Program 7-12 is a modified version of Program 7-3. Notice that it is much shorter than Program 7-3 because it does not contain the Rectangle class declaration or member function definitions. Instead, it is designed to be compiled and linked with the class specification and implementation files. Program 7-12 only needs to contain the client code that creates and uses a Rectangle object.