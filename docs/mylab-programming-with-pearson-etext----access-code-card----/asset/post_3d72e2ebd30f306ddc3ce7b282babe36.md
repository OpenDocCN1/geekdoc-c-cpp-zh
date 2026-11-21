

```
// Fig. 6.21: fig06_21.cpp
// Using default arguments.
#include <iostream>
using namespace std;

// function prototype that specifies default arguments
unsigned int boxVolume( unsigned int Length = 1, unsigned int width = 1,
   unsigned int height = 1 );

int main()
{
   // no arguments--use default values for all dimensions
   cout << "The default box volume is: " << boxVolume();

   // specify length; default width and height
   cout << "\n\nThe volume of a box with length 10,\n"
      << "width 1 and height 1 is: " << boxVolume( 10 );

   // specify length and width; default height
   cout << "\n\nThe volume of a box with length 10,\n"
      << "width 5 and height 1 is: " << boxVolume( 10, 5 );

   // specify all arguments
   cout << "\n\nThe volume of a box with length 10,\n"
      << "width 5 and height 2 is: " << boxVolume( 10, 5, 2 )
      << endl;
} // end main

// function boxVolume calculates the volume of a box
unsigned int boxVolume( unsigned int Length, unsigned int width,
   unsigned int height )
{
   return Length * width * height;
} // end function boxVolume
```

```
The default box volume is: 1

The volume of a box with length 10,
width 1 and height 1 is: 10

The volume of a box with length 10,
width 5 and height 1 is: 50

The volume of a box with length 10,
width 5 and height 2 is: 100
```

Fig. 6.21 | Using default arguments.

ment. The last call (line 25) passes arguments for length, width and height, thus using no default values. Any arguments passed to the function explicitly are assigned to the function’s parameters from left to right. Therefore, when boxVolume receives one argument, the function assigns the value of that argument to its Length parameter (i.e., the leftmost parameter in the parameter list). When boxVolume receives two arguments, the function assigns the values of those arguments to its length and width parameters in that order. Finally, when boxVolume receives all three arguments, the function assigns the values of those arguments to its length, width and height parameters, respectively.

> Good Programming Practice 6.5
> Using default arguments can simplify writing function calls. However, some programmers feel that explicitly specifying all arguments is clearer.

## 6.17 Unary Scope Resolution Operator

It's possible to declare local and global variables of the same name. C++ provides the unary scope resolution operator (::) to access a global variable when a local variable of the same name is in scope. The unary scope resolution operator cannot be used to access a local variable of the same name in an outer block. A global variable can be accessed directly without the unary scope resolution operator if the name of the global variable is not the same as that of a local variable in scope.

Figure 6.22 shows the unary scope resolution operator with local and global variables of the same name (lines 6 and 10). To emphasize that the local and global versions of variable number are distinct, the program declares one variable int and the other double.

```
1 // Fig. 6.22: fig06_22.cpp
2 // Unary scope resolution operator.
3 #include <iostream>
4 using namespace std;
5 
6 // global variable named number
7 int number = 7; // global variable named number
8 
9 int main()
10 {
11 double number = 10.5; // local variable named number
12 
13 // display values of local and global variables
14 cout << "Local double value of number = " << number
15 << "\n::Global int value of number = " << ::number << endl;
16 } // end main
```

```
Local double value of number = 10.5
Global int value of number = 7
```

Fig. 6.22 | Unary scope resolution operator.

> Good Programming Practice 6.6
> Always using the unary scope resolution operator (::) to refer to global variables makes it clear that you're intending to access a global variable rather than a nonglobal variable.

> Software Engineering Observation 6.12
> Always using the unary scope resolution operator (::) to refer to global variables makes programs easier to modify by reducing the risk of name collisions with nonglobal variables.

**Error-Prevention Tip 6.7**
Always using the unary scope resolution operator (::) to refer to a global variable eliminates logic errors that might occur if a nonglobal variable hides the global variable.

**Error-Prevention Tip 6.8**
Avoid using variables of the same name for different purposes in a program. Although this is allowed in various circumstances, it can lead to errors.

## 6.18 Function Overloading

C++ enables several functions of the same name to be defined, as long as they have different signatures. This is called **function overloading**. The C++ compiler selects the proper function to call by examining the number, types and order of the arguments in the call. Function overloading is used to create several functions of the same name that perform similar tasks, but on **different data types**. For example, many functions in the math library are overloaded for different numeric types—the C++ standard requires `float`, `double` and `long double` overloaded versions of the math library functions discussed in Section 6.3.

**Good Programming Practice 6.7**
Overloading functions that perform closely related tasks can make programs more readable and understandable.

### Overloaded square Functions

Figure 6.23 uses overloaded square functions to calculate the square of an int (lines 7–11) and the square of a double (lines 14–18). Line 22 invokes the int version of function square by passing the literal value 7. C++ treats whole number literal values as type int. Similarly, line 24 invokes the double version of function square by passing the literal value 7.5, which C++ treats as a double. In each case the compiler chooses the proper function to call, based on the type of the argument. The last two lines of the output window confirm that the proper function was called in each case.

```
1 // Fig. 6.23: fig06_23.cpp
2 // Overloaded square functions.
3 #include <iostream>
4 using namespace std;
5
6 // function square for int values
7 int square( int x )
8 {
9 cout << "square of integer " << x << " is ";
10 return x * x;
11 } // end function square with int argument
12
```

```
13 // function square for double values
14 double square( double y )
15 {
16    cout << "square of double  " << y << " is ";
17    return y * y;
18 } // end function square with double argument
19
20 int main()
21 {
22    cout << square( 7 ); // calls int version
23    cout << endl;
24    cout << square( 7.5 ); // calls double version
25    cout << endl;
26 } // end main
```

square of integer 7 is 49
square of double 7.5 is 56.25

Fig. 6.23 | Overloaded square functions. (Part 2 of 2)

### How the Compiler Differentiates Among Overloaded Functions

Overloaded functions are distinguished by their signatures. A signature is a combination of a function’s name and its parameter types (in order). The compiler encodes each function identifier with the types of its parameters (sometimes referred to as name mangling or name decoration) to enable type-safe linkage. Type-safe linkage ensures that the proper overloaded function is called and that the types of the arguments conform to the types of the parameters.

Figure 6.24 was compiled with GNU C++. Rather than showing the execution output of the program (as we normally would), we show the mangled function names produced in assembly language by GNU C++. Each mangled name (other than main) begins with two underscores (__) followed by the letter Z, a number and the function name. The number that follows Z specifies how many characters are in the function’s name. For example, function square has 6 characters in its name, so its mangled name is prefixed with _Z6. The function name is then followed by an encoding of its parameter list. In the parameter list for function nothing (line 25; see the fourth output line), c represents a char, i represents an int, fR represents a float & (i.e., a reference to a float) and Rd represents a double & (i.e., a reference to a double). In the parameter list for function nothing1, i represents an int, f represents a float, c represents a char and Ri represents an int &. The two square functions are distinguished by their parameter lists; one specifies d for double and the other specifies f for int. The return types of the functions are not specified in the mangled names. Overloaded functions can have different return types, but if they do, they must also have different parameter lists. Again, you cannot have two functions with the same signature and different return types. Function-name mangling is compiler specific. Also, function main is not mangled, because it cannot be overloaded.

**Common Programming Error 6.10**
Creating overloaded functions with identical parameter lists and different return types is a compilation error.

