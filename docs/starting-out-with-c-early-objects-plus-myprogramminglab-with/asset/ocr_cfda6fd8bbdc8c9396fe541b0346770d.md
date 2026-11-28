variable name is omitted from the prototype, the ampersand simply follows the data type. All of the following prototypes for the doubleNum function are correct.

```
void doubleNum(int &refVar);
void doubleNum(int& refVar);
void doubleNum(int &);
void doubleNum(int&);
```

Your instructor will let you know which form to use.

> NOTE: The ampersand must appear in both the prototype and the header of any function that uses a reference variable as a parameter. It does not appear in the function call.

Program 6-23 demonstrates the use of a parameter that is a reference variable.

# Program 6-23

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

# Program Output

```
In main, value is 4
Now calling doubleNum...
Now back in main, value is 8
```