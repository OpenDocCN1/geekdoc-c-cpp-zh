# # Static Local Variables

If a function is called more than once in a program, the values stored in the function's local variables do not persist between function calls. This is because the local variables are destroyed when the function terminates and are then re-created when the function starts again. This is shown in Program 21.

```
Program 21

// This program shows that local variables do not retain
// their values between function calls.
#include <iostream>
using namespace std;

// Function prototype
void showLocal();

int main()
{
   showLocal();
   showLocal();
   return 0;
}

//****************************************************************
 // Definition of function showLocal.                            *
 // The initial value of localNum, which is 5, is displayed.     *
 // The value of localNum is then changed to 99 before the       *
 // function returns.                                            *
 //****************************************************************
void showLocal()
{
   int localNum = 5; // Local variable
   cout << "localNum is " << localNum << endl;
   localNum = 99;
}
```

```
Program Output

localNum is 5
localNum is 5
```

Even though in line 28 the last statement in the showLocal function stores 99 in localNum, the variable is destroyed when the function returns. The next time the function is called, localNum is re-created and initialized to 5 again.

Sometimes it's desirable for a program to “remember” what value is stored in a local variable between function calls. This can be accomplished by making the variable static.