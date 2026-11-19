# 9.3.8 Template Functions

Template functions is the name of another C++ capability, which extends the flexibility of functions. This flexibility is achieved by allowing multiple functions that are procedurally alike but that operate on parameters of different types to be subsumed into a single function definition. As we saw above, a function can be written to find and return the larger of two int values. Likewise, a function could be written to find and return the larger of two doubles or the larger of two chars according to a specific collating sequence. The procedural code of the three functions will be identical. However, the parameter types and return-types of the three functions will vary. The template syntax for functions allows the programmer to specify at compile time the parameter types and return-type of the function call. This is done with the keyword template, the open- and close-angle brackets (<>), and the keyword class. In this context, the word class introduces a parameter type or a return-type. In the example below, the term X is the fill-in for the parameter type and for the return-type of the function. The program uses the function three times to find and display the larger of two ints, two doubles and two chars. The variable types of the input parameters and of the assign-to variable determine the form of the function that is called to satisfy each of the three occurrences of the function name in the program's main() below.

```
```cpp
#include <iostream>
using namespace std;
#include <cstdlib>
template <class X>
X findLarger ( X v1, X v2 ) // define template function
{ X max;
max = (v1 > v2) ? v1 : v2;
return max; }
```
```