# C.4.1 An Initial Pointer Bug

Pointer bugs are typically the most difficult to find. This is because there are two levels
of data involved in the usage of a pointer or reference: (1) the value of the pointer itself,
and (2) the value of the data to which the pointer refers.

The program below illustrates a pointer bug that is about as simple as they come. The
program intends to initialize a pointer variable A to NULL, which is the pointer version
of zero. Next, the program assigns a value of 9 to the location that the pointer variable A
references. Then the program displays the value that the pointer A references. It looks
simple enough. We expect that the assignment of the value 9 to the location pointed to by
variable A will also somehow assign a value to the pointer variable. Nevertheless, the
program fails.

```
// This program uses a pointer variable to access a memory
// location within the program.
#include <iostream>
#include <cstdlib>
using namespace std;

int main( )
{
   int* A = NULL;
   *A = 9;
   cout << "Memory location pointed to by pointer variable A contains "
        << *A << endl;
   return EXIT_SUCCESS;
}
```

The following output is from a run of the program on a version of Microsoft Windows.

This output will continue by asking you to send a dump of the program to Microsoft via
the Internet. This is something that we should not do because we need to determine first