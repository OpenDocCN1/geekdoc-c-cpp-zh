NOTE: A pointer that contains the address 0 is called a null pointer.

The if statement determines whether iptr points to address 0. If it does, then the new operator was unable to allocate enough memory for the array. In this case, an error message is displayed and the return statement terminates the function.

WARNING! The address 0 is considered an unusable address. Most computers store special operating system data structures in the lower areas of memory. Anytime you use the new operator with an older compiler, you should always test the pointer for the NULL address before you use it.

When a program is finished using a dynamically allocated chunk of memory, it should release it for future use. The delete operator is used to free memory that was allocated with new. Here is an example of how delete is used to free a single variable, pointed to by iptr:

```
delete iptr;
```

If iptr points to a dynamically allocated array, the [] symbol must be placed between delete and iptr:

```
delete [] iptr;
```

WARNING! Only use pointers with delete that were previously used with new. If you use a pointer with delete that does not reference dynamically allocated memory, unexpected problems could result!

Program 9-14 demonstrates the use of new and delete. It asks for sales figures for any number of days. The figures are stored in a dynamically allocated array, and then totaled and averaged.

Appendix G discusses garbage collection in .NET. You can download Appendix G from the book's companion Web site at www.pearsonhighered.com/gaddis.

# Program 9-14

```
```cpp
// This program totals and averages the sales figures for any
// number of days. The figures are stored in a dynamically
// allocated array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double *sales,     // To dynamically allocate an array
          total = 0.0, // Accumulator
          average;     // To hold average sales
```
```