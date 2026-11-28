![](bbox=[0.06, 0.11, 0.13, 0.2])

Here is a function template for the square function:

```
template <class T>
T square(T number)
{
    return number * number;
}
```

The beginning of a function template is marked by a _template prefix_, which begins with the key word template. Next is a set of angled brackets that contains one or more generic data types used in the template. A generic data type starts with the key word class, followed by a parameter name that stands for the data type. The example just given only uses one, which is named T. (If there were more, they would be separated by commas.) After this, the function definition is written as usual, except the type parameters are substituted for the actual data type names. In the example the function header reads

```
T square(T number)
```

T is the type parameter, or generic data type. The header defines square as a function that returns a value of type T and uses a parameter, number, which is also of type T.

As mentioned before, the compiler examines each call to square and fills in the appropriate data type for T. For example, the following call uses an int argument:

```
int y, x = 4;
y = square(x);
```

This code will cause the compiler to generate the function:

```
int square(int number)
{
    return number * number;
}
```

while the statements

```
double y, d = 6.2
y = square(d);
```

will result in the generation of the function

```
double square(double number)
{
    return number * number;
}
```

Program 16-6 demonstrates how this function template is used.

# Program 16-6

```
// This program uses a function template.
#include <iostream>
#include <iomanip>
using namespace std;
```