```
/*\file Declare.cpp
\brief Example program for variable declarations.
   Copyright 2005 by Erik Sloegl
*/

#include <cstdlib>
#include <iostream>

using namespace std;

int main(int argc, char *argv[])
{
   int i = -3;
   cout << "An integer: " << i << endl;
   double x = 3.5;
   cout << "A double precision floating point number: ";
   cout << x << endl;
   bool b = true;
   cout << "A Boolean value: " << b << endl;
   char c = '$';
   cout << "A character: " << c << endl;

   return EXIT_SUCCESS;
}
```

# Listing 1.2: Examples of variable declarations

required to compile and link the C++ programs discussed in this book under
the Eclipse CDT and Microsoft Visual Studio IDEs.

# 1.2 Procedural programming in C++

While C++ is a language, which fully supports object-oriented programming
(and we will be making extensive use of this in subsequent chapters), algorithms
still need to be implemented using iteration, conditional statements,
and the like. These basic features of the language will be introduced in this
section.

# 1.2.1 Built-in data types and the definition and declaration of variables

In C++, the definition of a variable associates a name with a type and allocates
space in machine memory for the variable. In contrast, a declaration only
associates a name with a type; the requisite space for the variable is assumed
to have been allocated elsewhere. Each variable must be defined exactly once,
while its declaration may (need to) be repeated. In most cases, declaration