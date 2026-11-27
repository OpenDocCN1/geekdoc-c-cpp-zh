
public:
    void setWidth(double w)
    { pricePerSqYd = w; }

    void setDimensions(double len, double wid)
    { size.setDimensions(len, wid); // Convert feet to yards
        setWidth(wid / 3); }

    double getTotalPrice()
    { return (getArea() * pricePerSqYd); }
};

// ************************* Client program *************************
int main()
{
    double length; // To hold a length
    double width; // To hold a width
    carpet purchase; // This variable is a carpet object

    cout << "How long is the
    cin >> length;
    cout << "What is the width, in feet: ";
    cin >> width;
    cout << "What is the price per sq. yards: ";
    cin >> pricePerSqYd;

    cin >> purchase;

    purchase.setDimensions(length, width);
    purchase.setPricePerSqYd(pricePerSqYd);

    cout << "The total price of my new " << length << " x " << width
        << " carpet is $" << purchase.getTotalPrice() << endl;

    return 0;
}

Program Output with Example Input Shown in Bold
Room length in feet: 16 [Enter]
Room width in feet: 12 [Enter]
Carpet price per sq. yards: 22.99 [Enter]
The total price of my new 16 x 12 carpet is $449.78

Let's take a closer look at Program 7-11. Notice that the client program, which defines purchase, a Carpet object, only uses it to call carpet class functions, not Rectangle class functions. It does not even know that the Carpet class has a Rectangle object inside it. Notice also, in lines 39, 40, and 44, how carpet class functions call Rectangle functions. Just as the user program calls Carpet functions through the name of its Carpet object, the Carpet class functions must call Rectangle functions through the name of its Rectangle object. The rectangle object, defined in line 32, is named size. That is why the Carpet functions make calls like this: size.get()

## Checkpoint

7.20 Assume a class has a member variable named position that is an instance of the Location class. The Location class has a private member variable named latitude and a public member function called getLatitude. Which of the following lines of code would correctly get and return the value stored in latitude?

- A) return location.latitude;
- B) return location.getLatitude();
- C) return position.latitude;
- D) return position.getLatitude();

7.21 Write a class declaration for a class named Circle, which has the data member named radius, a double, and the following member functions. Write the code for these as inline functions.

7.22 Write a class declaration for a class named Circle that has the data members named radius, a double, and area, a Circle object declared in question 7.21. It also has member functions: setRadius, setArea, and getRadius. Write the code for these as inline functions.

7.23 Write 4 lines of code that might appear in a client program using the Pizza class to do the following:
Define an instance of the Pizza class named myPizza.
Call a Pizza function to set the price.
Call a Pizza function to set the size (i.e., the radius).
Call a Pizza function to return the price per square inch and then print it.

## 7.11 Focus on Software Engineering: Separating Class Specification, Implementation, and Client Code

CONCEPT: Usually class declarations are stored in their own header files and member function definitions are stored in their own files.

In the programs we've looked at so far, the class declaration, the member function definitions, and the application program that uses the class are all stored in one file. A more conventional way of designing C++ programs is to store these in three separate files. Typically, program components are stored in the following fashion:

- Class declaration file. A header file that contains a class declaration is called a class specification file. The name of the class specification file is usually the same as the name of the class, with a .h extension. For example, the Rectangle class would be declared in the file Rectangle.h

- Any program that uses the class should #include this header file.

- The member function definitions for a class are stored in a separate .cpp file, which is called the class implementation file. The file usually has the same name as the class, with the .cpp extension. For example the Rectangle class member functions would be defined in the file Rectangle.cpp.

- The class .cpp file should be compiled and linked with any application program that uses the class. This program, also known as the client program, or client code, is the one that includes the main function. This process can be automated with a project or make utility. Integrated development environments such as Visual Studio also provide the means to do this.

Let's see how we could rewrite Program 7.3, the rectangle program, using this design approach. First, the Rectangle class declaration would be stored in the following Rectangle.h file.

```
Contents of Rectangle.h
1 // File Rectangle.h - Rectangle class specification
2 #ifndef RECTANGLE_H
3 #define RECTANGLE_H
4 // Rectangle class declaration
5 class Rectangle
6 {
7 private:
8 double length;
9 double width;
10 public:
11 Rectangle();
12 bool setLength(double);
13 bool setWidth(double);
14 double getLength();
15 double getWidth();
16 double calcArea();
17 double calcPerimeter();
18 };
19 #endif
```

This is the specification file for the Rectangle class. It contains only the declaration of the Rectangle class. It does not contain any member function definitions. When we write other programs that use the `rectangle` class, we can have an `#include` directive that includes this file. That way, we won't have to write the class declaration in every program that uses `Rectangle` class.

This file also introduces two new preprocessor directives: `#ifndef` and `#endif`. The `#ifndef` directive that appears in line 2 is called an include guard. It prevents the header file from accidentally being included more than once. When your main program file has an `#include` directive for a header file, there is always the possibility that the header file will be included more than once. For example, if your main program file also has an `#include` directive for the second header file, the preprocessor will include the second header file twice. Unless an include guard has been written into the second header file, an error will occur when the compiler tries to process the declarations in the second header file twice. Let's see how an include guard works.

The word `#ifndef` stands for "if not defined". It is used to determine whether or not a specific constant has already been defined with a `#define` directive. When the `rectangle.h` file is being compiled, the `#ifndef` directive checks for the existence of a constant named `RECTANGLE_H`. If this constant has not been defined yet, it is defined by the `#define` directive in line 3 and the file is included. However, if the constant has already been defined, it means that this file has already been included in that case, it is not included a second time. Instead, everything between the `#ifndef` and `#endif` directives is ignored. Note that the constant name `RECTANGLE_H` and `#endif` directive should be written in all capital letters and is customarily named `FILENAME_H`, where `FILENAME` is the name of the header file.

Next we need an implementation file that contains the class member function definitions. The implementation file for the Rectangle class is Rectangle.cpp.

Contents of Rectangle.cpp

```
// File Rectangle.cpp -- Rectangle class function implementation file
#include "Rectangle.h"
//
// ****************************************************************
// Rectangle::setLength
//
// If the argument passed to the setLength function is zero or
// greater, it is copied into the member variable length, and true
// is returned. If the argument is negative, the value of length
// remains unchanged and false is returned.
// ****************************************************************
bool Rectangle::setLength(double len)
{
    bool validData = true;
    if (len >= 0) // If the len is valid
    length = len; // copy it to length
    else
    validData = false; // else leave length unchanged
    return validData;
}
//
// ****************************************************************
// Rectangle::setWidth
//
// If the argument passed to the setWidth function is zero or
// greater, it is copied into the member variable width, and true
// is returned. If the argument is negative, the value of width
// remains unchanged and false is returned.
// ****************************************************************
bool Rectangle::setWidth(double w)
