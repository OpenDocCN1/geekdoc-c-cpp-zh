Program 18-2 is a driver that demonstrates the DynamicStack class.

# Program 18-3

```
// This program demonstrates the dynamic stack.
#include <iostream>
#include "DynIntStack.h"
using namespace std;

int main()
{
   DynIntStack stack;
   int catchVar;

   cout << "Pushing 5\n";
   stack.push(5);
   cout << "Pushing 10\n";
   stack.push(10);
   cout << "Pushing 10\n";
   stack.push(10);
   cout << "Pushing 10\n";
   stack.push(10);

   cout << "Popping...\n";
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;
   stack.pop(catchVar);
   cout << catchVar << endl;

   cout << "Attempting to pop again... ";
   stack.pop(catchVar);
   return 0;
}
```

# Program Output

Popping...
Pushing 10
Pushing 10
Pushing 10
Popping...
10
10
10
10
Attempting to pop again... The stack is empty.

# 18.3 The STL stack Container

CONCEPT: The Standard Template Library