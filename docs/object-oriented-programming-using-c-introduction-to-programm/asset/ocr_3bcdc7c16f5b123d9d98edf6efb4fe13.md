In the early 1990s, a joint committee of the American National Standards Institute (ANSI) and the International Standard Organization (ISO) standardized the syntax used in C++. The standardized rules are known as the ANSI/ISO Standard. Most newer compilers use the new standard, most older compilers use the older standard, and some compilers allow you to use whichever you prefer. The features of the language are almost entirely the same using any C++ compiler, but to access certain features, notably input and output operations, you must begin your C++ programs with slightly different statements.

# USING LIBRARIES, PREPROCESSOR DIRECTIVES, AND NAMESPACE

C++ programs often refer to variables and code that lie outside the source code the programmer actually writes. C++ is powerful in part because many of its functions have already been written for you. For example, finding the square root of a number can be a fairly complicated mathematical task, but the creators of C++ have written a function that calculates square roots. You can include this function, sqrt(), in your own C++ programs—but only if your programs can find it when you link to outside files to create executable files.

Header files are files that contain predefined values and routines, such as sqrt(). Their filenames usually have no extension or end in .h. In order for your C++ program to use these predefined routines, you must include a preprocessor directive—a statement that tells a program, called the preprocessor, what to do before compiling the program. In C++, all preprocessor directives begin with a pound sign (#), which is also called an octothorp.

The #include preprocessor directive tells the compiler to include a file as part of the finished product. In any program, you might include a special-purpose file you wrote, or you might include a file that is packaged with your C++ compiler. For example, to use the sqrt() function, you might use #include <math.h> or #include <cmath> depending on whether your compiler is old or new. You will need another include directive, #include <iostream.h> or #include <iostream>, to use C++ input and output statements.

> Do not include a semicolon at the end of a preprocessor directive. A preprocessor directive is not a C++ statement.

> The angle brackets in #include <math.h> indicate that the math.h file is found in the standard folder that holds include files. You could use quotation marks in place of the angle brackets, but the compiler would take a little longer to find your file, and you would be using an unconventional format for the include statement.

> Be careful that you do not include spaces around the filename within the angle brackets in an include statement. The compiler will search for a filename that begins and ends with spaces, and will not be able to find the file you intend to include.

To use specific C++ features in ANSI/ISO C++, you must also learn to access a namespace. A namespace is a mechanism for grouping features you want to include in a program. For example, to use the standard C++ input and output statements (which you will learn about in the next section), you can type the following near the top of your program file:

```
using namespace std;
```