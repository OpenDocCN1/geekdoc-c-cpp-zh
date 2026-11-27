Variables do not persist between function calls.
This is because local variables are destroyed
when a function terminates and are then re-
created when the function starts again. This is
shown in Program 6-20.

# Program 6-20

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
   showLocal();
   return 0;
}

//*********************************************************
// Definition of function showLocal *************************
// This function declares a local variable and then changes *
// the value of that local variable before returning. *
//*********************************************************
void showLocal()
{
   int localNum = 5; // Local variable

   // Use localNum while it is accessible
   cout << "localNum is " << localNum << endl;
   localNum = 99;
   cout << "localNum is " << localNum << endl;
}
```

```
Program Output
localNum is 5
localNum is 5
```

Even though in line 25 the last statement in the
showLocal function stores 99 in localNum, the
variable is destroyed when the function
terminates. The next time the function is called,
localNum is re-created and initialized to 5 all over
again.

Sometimes, however, it's desirable for a program