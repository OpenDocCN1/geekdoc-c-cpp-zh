```
{
std::cout << "Hello, World!\n";
}
```

The line #include <iostream> instructs the compiler to include the declarations of the standard stream I/O facilities as found in iostream.

Without these declarations, the expression std::cout << "Hello, World!\n" would make no sense. The operator << ("put to") writes its second argument onto its first. In this case, the string literal "Hello, World!\n" is written onto the standard output stream std::cout. A string literal is a sequence of characters surrounded by double quotes. In a string literal, the backslash pg10564057

character \ followed by another character denotes a single “special character.” In this case, \n is the newline character, so that the characters written are Hello, World! followed by a newline.

The std:: specifies that the name cout is to be found in the standard-library namespace (§2.4.2, Chapter 14). I usually leave out the std:: when discussing standard features; §2.4.2 shows how to make names from a namespace visible without explicit qualification.

Essentially all executable code is placed in functions and called directly or indirectly from main(). For example:

```
#include <iostream>
using namespace std;
// make names from std visible without std:: (§2.4.2)
double square(double x)
// square a double precision floating-point number
{
```