# Contents of Rectangle.h

```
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