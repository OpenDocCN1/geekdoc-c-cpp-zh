# # Handling the bad_alloc Exception Thrown by new

The new operator throws a system-defined exception of type bad_alloc if it is unable to allocate the requested storage. For example, the following program attempts to allocate an array of two integers using the new operator inside a try block. If the allocation fails, the resulting bad_alloc exception is caught in the attached catch block and the program is terminated with an appropriate error message. If the allocation succeeds, the program proceeds on to print the two numbers 10 and 20. The bad_alloc type is defined in the header file new, which must be included in programs that refer to it.

```
// This program demonstrates the use of the bad_alloc
// exception.
#include <iostream>
#include <cstdlib>
#include <new> // Needed to use bad_alloc
using namespace std;
int main()
{
   int *p;
   try
   {
      p = new int[2];
      p[0] = 10;
      p[1] = 20;
   }
   catch(bad_alloc)
   {
      cout << "Memory cannot be allocated.";
      exit(1);
   }
   cout << p[0] << " " << p[1];
   return 0;
}
```

Program Output
10 20

# ## Unwinding the Stack

If an exception is thrown in a try block that has a catch block capable of handling the exception, control transfers from the throw point to the catch block. Assuming that the catch block executes to completion without throwing further exceptions, returning from the function, or terminating the program, execution will continue at the first statement after the sequence of catch blocks attached to the try block.

If the function does not contain a catch block capable of handling the exception, control passes out of the function, and the exception is automatically rethrown at the point of the call in the calling function. By this process, an exception can propagate backwards along the chain of function calls until the exception is thrown out of a try block that has a catch block that can