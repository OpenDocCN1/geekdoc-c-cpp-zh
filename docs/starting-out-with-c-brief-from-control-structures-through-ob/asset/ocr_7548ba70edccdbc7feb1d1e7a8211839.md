# Program 6-23

```
// This program shows that a static local variable is only
// initialized once.
#include <iostream>
using namespace std;

void showStatic(); // Function prototype

int main()
{
   // Call the showStatic function five times.
   for (int count = 0; count < 5; count++)
      showStatic();

   return 0;
}

//**************************************************************
// Definition of function showStatic.                            *
// statNum is a static local variable. Its value is displayed    *
// and then incremented just before the function returns.        *
//**************************************************************
void showStatic()
{
   static int statNum = 5;

   cout << "statNum is " << statNum << endl;
   statNum++;
}
```

# Program Output

```
statNum is 5
statNum is 6
statNum is 7
statNum is 8
statNum is 9
```

Even though the statement that defines statNum in line 24 initializes it to 5, the initialization does not happen each time the function is called. If it did, the variable would not be able to retain its value between function calls.

# Checkpoint

+   6.16 What is the difference between a static local variable and a global variable?
+   6.17 What is the output of the following program?

```
#include <iostream>
using namespace std;

void myFunc(); // Function prototype

int main()
{
```