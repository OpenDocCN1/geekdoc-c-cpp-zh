> NOTE: Only variables may be passed by reference. If you attempt to pass a nonvariable argument, such as a literal, a constant, or an expression, into a reference parameter, an error will result. Using the doubleNum function as an example, the following statements will generate an error.
> 
> doubleNum(5); // Error
> doubleNum(userNum + 10); // Error

If a function uses more than one reference variable as a parameter, be sure to place the ampersand before each reference variable name. Here is the prototype and definition for a function that uses four reference variable parameters:

```
```cpp
// Function prototype with four reference variables
// as parameters.
void addThree(int &, int &, int &);

// Definition of addThree.
// All four parameters are reference variables.
void addThree(int &num1, int &num1, int &num2, int &num3)
{
    cout << "Enter three integer values: ";
    cin >> num1 >> num2 >> num3;
    sum = num1 + num2 + num3;
}
```
```

> WARNING! Don't get carried away with using reference variables as function parameters. Any time you allow a function to alter a variable that's outside the function, you are creating potential debugging problems. Reference variables should only be used as parameters when the situation requires them.

# Checkpoint

+   19. What kinds of values may be specified as default arguments?
+   
+   20. Write the prototype and header for a function called compute. The function should have three parameters: an int, a double, and a long (not necessarily in that order). The int parameter should have a default argument of 5, and the long parameter should have a default argument of 65536. The double parameter should not have a default argument.
+   
+   21. Write the prototype and header for a function called calculate. The function should have three parameters: an int, a reference to a double, and a long (not necessarily in that order.) Only the int parameter should have a default argument, which is 47.
+   
+   22. What is the output of the following program?

```
```cpp
#include <iostream>
using namespace std;
void test(int = 2, int = 4, int = 6);
```
```