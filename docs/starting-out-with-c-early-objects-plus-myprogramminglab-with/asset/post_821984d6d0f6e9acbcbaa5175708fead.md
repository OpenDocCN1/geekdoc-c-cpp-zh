
Although C++'s default arguments are very convenient, they are not totally flexible in their use. When an argument is left out of a function call, all arguments that come after it must be left out as well. In the displayStars function in Program 6-22, it is not possible to omit the argument for starsPerRow without also omitting the argument for numRows. For example, the following function call would be illegal:

```
displayStars(, 3); // Illegal function call!
```

It is possible, however, for a function to have some parameters with default arguments and some without. For example, in the following function, only the last parameter has a default argument:

```
// Function prototype
void calcPay(int empNum, double payRate, double hours = 40.0);
```

```
// Definition of function calcPay
void calcPay(int empNum, double payRate, double hours)
{
    double wages;
    wages = payRate * hours;
    cout << "Gross pay for employee number ";
    cout << empNum << " is " << wages << endl;
}
```

When calling this function, arguments must always be specified for the first two parameters (empNum and payRate) because they have no default arguments. Here are examples of valid calls:

```
calcPay(769, 15.75); // Uses default argument for hours
calcPay(142, 12.00, 20); // Specifies number of hours
```

When a function uses a mixture of parameters with and without default arguments, the parameters with default arguments must be declared last. In the calcPay function, hours could not have been declared before either of the other parameters. The following prototypes are illegal:

```
// Illegal prototype
void calcPay(int empNum, double hours = 40.0, double payRate);
```

```
// Illegal prototype
void calcPay(double hours = 40.0, int empNum, double payRate);
```

Here is a summary of the important points about default arguments:

- The value of a default argument must be a literal value or a named constant.
- When an argument is left out of a function call (because it has a default value), all the arguments that come after it must also be left out.
- When a function has a mixture of parameters both with and without default arguments, the parameters with default arguments must be defined last.

## 6.13 Using Reference Variables as Parameters

**CONCEPT:** A reference variable is a variable that references the memory location of another variable. Any change made to the reference variable is actually made to the one it references. Reference variables are sometimes used as function parameters.

Earlier you saw that arguments are normally passed to a function by value. This means that parameters receive only a copy of the value sent to them, which they store in the function’s local memory. Any changes made to the parameter’s value do not affect the value of the original argument.

Sometimes, however, we want a function to be able to change a value in the calling function (i.e., the function that called it). This can be done by making the parameter a reference variable.

You learned in Chapter 1 that variables are the names of memory locations that may hold data. When we use a variable we are accessing data stored in the memory location assigned to it. A *reference variable* is an alias for another variable. Instead of having its own memory location for storing data, it accesses the memory location of another variable. Any change made to the reference variable’s data is actually made to the data stored in the memory location of the other variable. When we use a reference variable as a parameter, it becomes an alias for the corresponding variable in the argument list. Any change made to the parameter is actually made to the variable in the calling function. When data is passed to a parameter in this manner, the argument is said to be *passed by reference*.

Reference variables are defined like regular variables, except there is an ampersand (&) between the data type and the name. For example, the following function definition makes the parameter `refVar` a reference variable:

```
void doubleNum(int &refVar)
{
    refVar *= 2;
}
```

You may place the space either before or after the ampersand. The doubleNum function heading could also have been written like this:

```
void doubleNum(int &refVar)
```

> NOTE: The variable `refVar` is called “a reference to an int.”

This function doubles `refVar` by multiplying it by 2. Because `refVar` is a reference variable, this action is actually performed on the variable that was passed to the function as an argument.

The prototype for a function with a reference parameter must have an ampersand as well. As in the function header, it goes between the data type and the variable name. If the variable name is omitted from the prototype, the ampersand simply follows the data type. All of the following prototypes for the doubleNum function are correct.

```
void doubleNum(int &refVar);
void doubleNum(int& refVar);
void doubleNum(int &);
void doubleNum(int&);
```

Your instructor will let you know which form to use.

> NOTE: The ampersand must appear in both the prototype and the header of any function that uses a reference variable as a parameter. It does not appear in the function call.

Program 6-23 demonstrates the use of a parameter that is a reference variable.

## Program 6-23

```
// This program uses a reference variable as a function parameter.
#include <iostream>
using namespace std;
// Function prototype. The parameter is a reference variable.
void doubleNum(int &refVar);
int main()
{
   int value = 4;
   cout << "In main, value is " << value << endl;
   cout << "Now calling doubleNum..." << endl;
   doubleNum(value);
   cout << "Now back in main, value is " << value << endl;
   return 0;
}
/********************************************************************
 *                             doubleNum                             *
 * This function's parameter is a reference variable. The &        *
 * tells us that. This means it receives a reference to the        *
 * original variable passed to it, rather than a copy of           *
 * variable's data. The statement refVar *= 2 is doubling the      *
 * data stored in the variable defined in main.                    *
 ********************************************************************/
void doubleNum(int &refVar)
{
   refVar *= 2;
}
```

## Program Output

```
In main, value is 4
Now calling doubleNum...
Now back in main, value is 8
```

The parameter refVar in Program 6-23 “points” to the value variable in function main. When a program works with a reference variable, it is actually working with the variable it references, or points to. This is illustrated in Figure 6-14.

## Figure 6-14

![](img/9245f44394d422ccff065269d9e9978e_397_0.png)

Using reference variables as function parameters is especially useful when the purpose of the function is to accept input values to be stored in variables of the calling function. Another use of reference parameters is when multiple values must be sent back from the function. If the function is computing and sending back a single value, it is generally considered more appropriate to use a value-returning function and send the value back with a return statement.

Program 6-24 is a modification of Program 6-23. It adds a function getNum, which accepts an input from the user and stores it in userNum. However, the parameter userNum is a reference to main’s variable value, so that is where the input data is actually stored. Program 6-24 also rewrites the function doubleNum as a value-returning function. Notice in line 19 how main must now store the value when doubleNum returns it.

## Program 6-24

```
// This program uses 2 functions: a void function with a reference
// variable as a parameter, and a value-returning function.
#include <iostream>
using namespace std;

// Function prototypes
void getNum(int &);
int doubleNum(int);

int main()
{
 int value;

 // Call getNum to get a number and store it in value
 getNum(value);

 // Call doubleNum, passing it the number stored in value
 // Assign value the number returned by the function
 value = doubleNum(value);

 // Display the resulting number
 cout << "That value doubled is " << value << endl;

 return 0;
}
