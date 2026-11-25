
## Activities

- 1. Take the comments out of the String program in Listing 20.3 that contain code. Rerun the Employee program in Listing 20.4 to reveal how often these functions are called.

- 2. Modify the ArrayFunction program in Listing 20.6 to reject inappropriate input.

To see solutions to these activities, visit this book's website at http://cplusplus.cadenhead.org.

*This page intentionally left blank*

## Using New Features of C++0x

### What You'll Learn in This Hour:

- How to create safer null pointers
- How to make constant expressions
- How to assign auto-typed variables
- How to use the new range-based for loop

### The Next Version of C++

Since the C++ programming language was created by Bjarne Stroustrup in 1979, it has undergone several significant revisions.

In 1983, its name was changed from C with Classes to C++, and numerous features such as virtual functions, operator overloading, and references were added. Two years later, the first edition of Stroustrup's book The C++ Programming Language was published, offering a full reference to a language that had not yet become an official standard.

In 1989, version 2.0 of C++ came out and included such features as multiple inheritance, static member functions, and abstract classes.

Nine years later, the C++ standards committee published the standardized version of the language, a version described informally as C++98.

As this book is written, work continues on the next version of C++. It was originally expected to be done in either 2008 or 2009, dates that gave it the nickname C++0x. (The 0x stands in for the final two numbers in the year.)

Although C++0x has yet to be published, over its long gestation period the leading C++ tools already have added some of its features. You can begin taking advantage of several significant improvements to the language today.

## Null Pointer Constant

As you learned during Hour 10, “Creating Pointers,” it’s important when using pointers to make sure they always have a value. A pointer that is not initialized could be pointing to anything in memory. These wild pointers, as they are called, pose a security and stability risk to your programs.

To prevent this, pointers are assigned a null value when created. This can be done by using either 0 or NULL as the value:

```
int *pBuffer = 0;
int *pBuffer = NULL;
```

These are both accomplishing the same thing. NULL is a preprocessor macro that is converted to either 0 (an integer) or 0L (a long).

Setting null pointers in this manner works well in almost all circumstances, but it creates an ambiguity when a class relies on function overloading. Consider an overloaded function that takes either a character pointer or an integer as an argument:

```
void displayBuffer(char *);
void displayBuffer(int);
```

If this function is called with a null pointer, the displayBuffer(int) member function will be called, despite the fact that this is probably not what the programmer intended.

C++0x addresses this pointer problem with the addition of a new keyword, nullptr, that represents the value of a null pointer:

```
int *pBuffer = nullptr;
```

The constant 0 also remains valid as a null pointer value, for reasons of backward compatibility, but nullptr is preferred.

A nullptr value is not implicitly converted to integer types except for bool values. For Booleans, nullptr converts to the value false.

The Swapper program (Listing 21.1) gives one variable the value of another using a pointer.

### LISTING 21.1 The Full Text of Swapper.cpp

```
#include <iostream>

int main()
{
  int value1 = 12500;
  int value2 = 1700;
  int *pointer2 = nullptr;
  // give pointer the address of value2
  pointer2 = &value2;
  // dereference the pointer and assign to value1
  value1 = *pointer2;
  pointer2 = 0;
  std::cout << "value1 = " << value1 << '\n';
  return 0;
}
```

Run Swapper to produce the following output:

value1 = 1700

The pointer2 variable is initialized as a null pointer, then assigned the address of the value2 variable on line 10. This is dereferenced and stored in value1 (line 12), replacing its original value.

> Your compiler might fail with an error message such as “nullptr” was not declared in this scope.” This error indicates that your C++ development environment does not support the C++0x features described during this hour—or that you’re not compiling with these features turned on. The GNU Compiler Collection version 4.6.0 supports C++0x, as long as you compile with the command-line option -std=c++0x. Even if your compiler doesn’t support these features, they should be simple enough to learn even without hands-on experience trying them out.

## Compile-Time Constant Expressions

C++ compilers do everything they can to make programs run faster, optimizing the code that you’ve written wherever possible. One simple opportunity for increased efficiency is when two constants are added together, as in this sample code:

```
const int decade = 10;
int year = 2011 + decade;
```

Because both halves of the expression 2011 + decade are constants, compilers evaluate the expression and store it in compiled form as the result 2021. The compiler acts as if year were assigned the value 2021.

Functions can use the const keyword to return a constant value:

```
const int getCentury()
{
    return 100;
}
```

For this reason, you might think the following expression has the potential to be optimized:

```
int year = 2011 + getCentury();
```

Although the member function returns a constant, the function itself might not be constant. It might change global variables or call nonconstant member functions.

C++0x adds constant expressions to the language with the constexpr keyword:

```
constexpr int getCentury()
{
    return 100;
}
```

The constant expression must have a non-void return type and contain return expression as its contents. The expression returned only can contain literal values, calls to other constant expressions or variables that also have been defined with constexpr.

The following statement defines a variable to be constexpr:

```
const int century = 100;
constexpr year = 2011 + century;
```

The Circle program (Listing 21.2) makes use of a constant expression to represent the value of PI, using it to calculate the area of a circle based on a radius value entered by the user.

### LISTING 21.2 The Full Text of Circle.cpp

```
#include <iostream>

// get an approximate value of PI
constexpr double getPi()
{
    return (double) 22 / 7;
}

int main()
{
    float radius;
    std::cout << "Enter the radius of the circle: ";
    std::cin >> radius;

    // the area equals PI * the radius squared
    double area = getPi() * (radius * radius);

    std::cout << "\nCircle's area: " << area << "\n";

    return 0;
}
```

Here's sample output for the program for a radius of 11:

Enter the radius of the circle: 11
Circle's area: 380.286

C++ does not have a keyword for the value PI. A reasonable approximation of its value suitable for some uses is to divide 22 by 7. When stored as a double in C++ it equals 3.14286, the value of PI rounded to five places.

The Circle program calculates 22 / 7 as a constant expression. The function can do this because it contains only one statement, the return expression, and only includes literals, constants, or constant expressions.

> The constexpr keyword is not supported in Microsoft Visual Studio 10, so you can't take advantage of the new feature if you're doing C++ programming in that development environment. It should be available in the next version.

## Auto-Typed Variables

One of the first things you learned about variables in C++ is that the size of built-in data types such as long and double can be different on different implementations.

The sizeof() function tells you how many bytes a type occupies:

```
std::cout << "Integers require " << sizeof(int) << " bytes."
```

The new auto keyword in C++0x enables a type to be inferred based on the value that's initially assigned to it. The compiler figures out the proper data type.

Here's an example:

```
auto index = 3;
auto gpa = 2.25F;
auto rate = 500 / 3.0;
```

These statements create an index variable that holds an int value, a gpa variable that holds a float and a rate variable that holds a double. The literal assigned to the variables at initialization determines the type of the variable.
