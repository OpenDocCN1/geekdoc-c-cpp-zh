
## 6.11 Static Local Variables

If a function is called more than once in a program, the values stored in the function's local variables do not persist between function calls. This is because local variables are destroyed when a function terminates and are then re-created when the function starts again. This is shown in Program 6-20.

### Program 6-20

```
// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;

void showLocal(); // Function prototype

int main()
{
   showLocal();
   showLocal();
   return 0;
}

/**************************************************************
 *                     showLocal                              *
 * This function sets, displays, and then changes the         *
 * value of local variable localNum before returning.         *
 **************************************************************/
void showLocal()
{
   int localNum = 5; // Local variable

   cout << "localNum is " << localNum << endl;
   localNum = 99;
}
```

### Program Output

```
localNum is 5
localNum is 5
```

Even though in line 25 the last statement in the showLocal function stores 99 in localNum, the variable is destroyed when the function terminates. The next time the function is called, localNum is re-created and initialized to 5 all over again.

Sometimes, however, it's desirable for a program to “remember” what value is stored in a local variable between function calls. This can be accomplished by making the variable static. Static local variables are not destroyed when a function returns. They exist for the entire lifetime of the program, even though their scope is only the function in which they are defined. Program 6-21 uses a static local variable to count how many times a function is called.

### Program 6-21

```
// This program uses a static local variable.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times
   for (int count = 0; count < 5; count++)
      showStatic();
   return 0;
}

****************************************************
* showStatic                                       *
* This function keeps track of how many times it   *
* has been called by incrementing a static local   *
* variable, numCalls, each time it is called.      *
****************************************************/
void showStatic()
{
   static int numCalls = 0; // Static local variable
   cout << "This function has been called "
        << ++numCalls << " times. " << endl;
}
```

### Program Output

```
This function has been called 1 times.
This function has been called 2 times.
This function has been called 3 times.
This function has been called 4 times.
This function has been called 5 times.
```

In Program 6-21 numCalls is defined and initialized to 0 in line 23. It is incremented in line 26 once each time the showStatic function is called, and because it is a static variable, it retains its value between calls. You might think that every time the function is called, numCalls would be reinitialized to 0. But this does not happen because a variable is only initialized when it is first created, and static variables are only created once during the running of the program. If we had not initialized numCalls, it would automatically have been initialized to 0 because numeric static local variables, like global variables, are initialized to 0 if the programmer does not initialize them.

### Checkpoint

6.16 What is the difference between a static local variable and a global variable?

6.17 What is the output of the following program?

```
#include <iostream>
using namespace std;
void myFunc(); // Function prototype
int main()
{
   int var = 100;
   cout << var << endl;
   myFunc();
   cout << var << endl;
   return 0;
}
// Definition of function myFunc
void myFunc()
{
   int var = 50;
   cout << var << endl;
}
```

6.18 What is the output of the following program?

```
#include <iostream>
using namespace std;
void showVar(); // Function prototype
int main()
{
   for (int count = 0; count < 10; count++)
      showVar();
   return 0;
}
// Definition of function showVar
void showVar()
{
   static int var = 10;
   cout << var << endl;
   var++;
}
```

## 6.12 Default Arguments

> CONCEPT: Default arguments are passed to parameters automatically if no argument is provided in the function call.

It's possible to assign default arguments to function parameters. A default argument is passed to the parameter when the actual argument is left out of the function call. The default arguments are usually listed in the function prototype. Here is an example:

```
void showArea(double length = 20.0, double width = 10.0);
```

Because parameter names are not required in function prototypes, the example prototype could also be declared like this:

```
void showArea(double = 20.0, double = 10.0);
```

In either case, the default arguments, which must be literal values or constants, have an = operator in front of them.

Notice that in both example prototypes, the function showArea has two double parameters. The first is assigned the default argument 20.0 and the second is assigned the default argument 10.0. Here is the definition of the function:

```
void showArea(double length, double width)
{
   double area = length * width;
   cout << "The area is " << area << endl;
}
```

The default argument for length is 20.0, and the default argument for width is 10.0. Because both parameters have default arguments, they may optionally be omitted in the function call, as shown here:

```
showArea();
```

In this function call, both default arguments will be passed to the parameters. Parameter length will receive the value 20.0, and width will receive the value 10.0. The output of the function will be

```
The area is 200
```

The default arguments are only used when the actual arguments are omitted from the function call. In the following call, the first argument is specified, but the second is omitted:

```
showArea(12.0);
```

The value 12.0 will be passed to length, while the default value 10.0 will be passed to width. The output of the function will be

```
The area is 120
```

Of course, all the default arguments may be overridden. In the following function call, arguments are supplied for both parameters:

```
showArea(12.0, 5.5);
```

The output of this function call will be

```
The area is 66
```

> NOTE: A function's default arguments should be assigned in the earliest occurrence of the function name. This will usually be the function prototype. However, if a function does not have a prototype, default arguments may be specified in the function header. The showArea function could be defined as follows:
> 
> void showArea(double length = 20.0, double width = 10.0)
> {
>    double area = length * width;
>    cout << "The area is " << area << endl;
> }

### Program 6-22

```
// This program demonstrates the use of default function arguments.
#include <iostream>
using namespace std;

// Function prototype with default arguments
void displayStars(int starsPerRow = 10, int numRows = 1);

int main()
{
   displayStars();   // starsPerRow & numRows use defaults (10 & 1)
   cout << endl;
   displayStars(5);  // starsPerRow 5. numRows uses default value 1
   cout << endl;
   displayStars(7, 3); // starsPerRow 7. numRows 3. No defaults used.
   return 0;
}

/**************************************************************
 *                     displayStars                             *
 * This function displays a rectangle made of asterisks.        *
 * If arguments are not passed to it, it uses the default       *
 * arguments 10 for starsPerRow and 1 for numRows.              *
 ****************************************************************/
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

### Program Output

```
****************

****

************

************

************
```
