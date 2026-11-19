In the `printf` function, the “expressions” is a list of expressions whose values are to be printed out. Each expression is separated by a comma.

The control sequence includes constant strings to be printed (e.g., “i = ”), and control symbols to be used to convert the input/output from their numeric values that are stored in the computer to their character format displayed. The control symbol “%d” in the `scanf` and `printf` signifies that the next argument in the argument list is to be interpreted as a decimal number and “%f” signifies that the next argument is to be interpreted as a Floating-point number. The other control characters include “%c” for characters and “%s” for strings of characters. The symbols “\n” and “\t” signify the “newline” that puts the next output on a new line, and “\tab” puts the next output after a tab. If there is no “newline” or “\tab” at the end of the first output line, successive calls to `printf` (or `putchar`) will simply append the string or character to the previous output line.

In C++, a different library package and different I/O functions are used. When you use C++ specific features, your program name must have an extension .cpp for C++ program. If you use extension .c, your program will be considered to be a C program only, and you will obtain compilation errors for C++ specific features.

```
```cpp
#include <iostream> // iostream is the C++ library I/O package
using namespace std;
void main() {
int i, j, sum; // declaration
cout << "Enter an integer" << endl; // prompt for input
cin >> i; // read an integer and put in variable i
cout << "Enter an integer" << endl;
cin >> j; // read an integer and put in variable j
sum = i + j;
cout << "Sum is " << sum << endl; // print sum
}
```
```

A scenario of execution of the program is

```
```
Enter an integer
5
Enter an integer
7
Sum is 12
```
```

In the program, the functions `cin` and `cout` are C++ standard input and output functions. The function `endl` is the C++ `newline` function corresponding to C’s “\n”.

In C-formatted I/O, a programmer must specify the type of variables to be printed. In C++, the types are automatically recognized. This improvement simplifies printing statements in most cases. Unfortunately, we still have situations where we have to tell the program what type of data to print. For example, a character type in C/C++ is the same as an integer type. How do we tell the program that we want to print a character or an integer? The solution is type casting. The following example shows how a character type variable c, initialized to 68 and corresponding to the ASCII character “D”, is printed as integer 68 and as character “D” using `printf` and `std::cout`, respectively. The ASCII table is given in Appendix C.

```
```cpp
#include <iostream>
using namespace std;
```
```