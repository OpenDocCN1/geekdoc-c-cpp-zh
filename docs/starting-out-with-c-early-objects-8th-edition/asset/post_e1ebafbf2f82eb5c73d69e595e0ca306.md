
Program 6-22 illustrates the use of default function arguments. It has a function that displays asterisks on the screen. This function receives arguments specifying how many rows of asterisks to display and how many asterisks to print on each row. Default arguments are provided to display 1 row of 10 asterisks.

## Program 6-22

```
// This program demonstrates the use of default function arguments.
#include <iostream>
using namespace std;

// Function prototype with default arguments
void displayStars(int starsPerRow = 10, int numRows = 1);

int main()
{
    displayStars(); // starsPerRow & numRows use defaults (10 & 1)
    cout << endl;
    displayStars(5); // starsPerRow 5. numRows uses default value 1
    cout << endl;
    displayStars(7, 3); // starsPerRow 7. numRows 3. No defaults used.
    return 0;
}

/********************************************************************
*                     displayStars
* This function displays a rectangle made of asterisks.
* If arguments are not passed to it, it uses the default
* arguments 10 for starsPerRow and 1 for numRows.
********************************************************************/
void displayStars(int starsPerRow, int numRows)
{
    // Nested loop. The outer loop controls the rows and
    // the inner loop controls the number of stars per row.
    for (int row = 1; row <= numRows; row++)
    {
        for (int star = 1; star <= starsPerRow; star++)
            cout << '*';
        cout << endl;
    }
}
```

## Program Output

```
**********
*****
*******
*******
*******
```

Although C++’s default arguments are very convenient, they are not totally flexible in their use. When an argument is left out of a function call, all arguments that come after it must be left out as well. In the displayStars function in Program 6-22, it is not possible to omit the argument for starsPerRow without also omitting the argument for numRows. For example, the following function call would be illegal:

```
displayStars( , 3); // Illegal function call!
```

It is possible, however, for a function to have some parameters with default arguments and some without. For example, in the following function, only the last parameter has a default argument:

```
// Function prototype
void calcPay(int empNum, double payRate, double hours = 40.0);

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

// Illegal prototype
void calcPay(double hours = 40.0, int empNum, double payRate);
```

Here is a summary of the important points about default arguments:

- The value of a default argument must be a literal value or a named constant.
- When an argument is left out of a function call (because it has a default value), all the arguments that come after it must also be left out.
- When a function has a mixture of parameters both with and without default arguments, the parameters with default arguments must be defined last.

## 6.13 Using Reference Variables as Parameters

CONCEPT: A reference variable is a variable that references the memory location of another variable. Any change made to the reference variable is actually made to the one it references. Reference variables are sometimes used as function parameters.

Earlier you saw that arguments are normally passed to a function by value. This means that parameters receive only a copy of the value sent to them, which they store in the function’s local memory. Any changes made to the parameter’s value do not affect the value of the original argument.

Sometimes, however, we want a function to be able to change a value in the calling function (i.e., the function that called it). This can be done by making the parameter a reference variable.

You learned in Chapter 1 that variables are the names of memory locations that may hold data. When we use a variable we are accessing data stored in the memory location assigned to it. A *reference variable* is an alias for another variable. Instead of having its own memory location for storing data, it accesses the memory location of another variable. Any change made to the reference variable’s data is actually made to the data stored in the memory location of the other variable. When we use a reference variable as a parameter, it becomes an alias for the corresponding variable in the argument list. Any change made to the parameter is actually made to the variable in the calling function. When data is passed to a parameter in this manner, the argument is said to be *passed by reference*.

Reference variables are defined like regular variables, except there is an ampersand (&) between the data type and the name. For example, the following function definition makes the parameter *refVar* a reference variable:

```
void doubleNum(int &refVar)
{
   refVar *= 2;
}
```

You may place the space either before or after the ampersand. The doubleNum function heading could also have been written like this:

```
void doubleNum(int& refVar)
```

NOTE: The variable refVar is called “a reference to an int.”

This function doubles *refVar* by multiplying it by 2. Because *refVar* is a reference variable, this action is actually performed on the variable that was passed to the function as an argument.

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
/**********************************************************************
* doubleNum                                                            *
* This function's parameter is a reference variable. The &             *
* tells us that. This means it receives a reference to the             *
* original variable passed to it, rather than a copy of that           *
* variable's data. The statement refVar *= 2 is doubling the           *
* data stored in the value variable defined in main.                   *
**********************************************************************/
void doubleNum (int &refVar)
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
