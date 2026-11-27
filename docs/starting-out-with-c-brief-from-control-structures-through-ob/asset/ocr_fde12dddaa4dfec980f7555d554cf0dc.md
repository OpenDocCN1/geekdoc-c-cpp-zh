+   • The member function definitions for a class are stored in a separate .cpp file called the class implementation file. The file usually has the same name as the class, with the .cpp extension. For example, the Rectangle class's member functions would be defined in the file Rectangle.cpp.

+   • Any program that uses the class should #include the class's header file. The class's .cpp file (that which contains the member function definitions) should be compiled and linked with the main program. This process can be automated with a project or make utility. Integrated development environments such as Visual Studio also provide the means to create the multi-file projects.

Let's see how we could rewrite Program 13-1 using this design approach. First, the Rectangle class declaration would be stored in the following Rectangle.h file. (This file is stored in the Student Source Code Folder Chapter 13\Rectangle Version 1.)

# Contents of Rectangle.h (Version 1)

```
1 // Specification file for the Rectangle class.
2 #ifndef RECTANGLE_H
3 #define RECTANGLE_H
4 
5 // Rectangle class declaration.
6 
7 class Rectangle
8 {
9 private:
10 double width;
11 double length;
12 public:
13 void setWidth(double);
14 void setLength(double);
15 double getWidth() const;
16 double getLength() const;
17 double getArea() const;
18 };
19 
20 #endif
```

This is the specification file for the Rectangle class. It contains only the declaration of the Rectangle class. It does not contain any member function definitions. When we write other programs that use the Rectangle class, we can have an #include directive that includes this file. That way, we won't have to write the class definition in every program that uses the Rectangle class.

This file also introduces two new preprocessor directives: #ifndef and #endif. The #ifndef directive that appears in line 2 is called an include guard. It prevents the header file from accidentally being included more than once. When your main program file has an #include directive for a header file, there is always the possibility that the header file will have an #include directive for a second header file. If your main program file also has an #include directive for the second header file, then the preprocessor will include the second header file twice. Unless an include guard has been written into the second header file, an error will occur because the compiler will process the declarations in the second header file twice. Let's see how an include guard works.