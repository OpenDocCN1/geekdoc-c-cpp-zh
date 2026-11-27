# ## 2.10 Determining the Size of a Data Type

**CONCEPT:** The `sizeof` operator may be used to determine the size of a data type on any system.

Chapter 1 discussed the portability of the C++ language. As you have seen in this chapter, one of the problems of portability is the lack of common sizes of data types on all machines. If you are not sure what the sizes of data types are on your computer, C++ provides a way to find out.

A special operator called `sizeof` will report the number of bytes of memory used by any data type or variable. Program 2-17 illustrates its use. The first line that uses the operator is line 10:

```
cout << "The size of an integer is " << sizeof(int);
```

The name of the data type or variable is placed inside the parentheses that follow the operator. The operator returns the number of bytes used by that item. This operator can be invoked anywhere you can use an unsigned integer, including in mathematical operations.

```
// This program determines the size of integers, long
// integers, and long doubles.
#include <iostream>
using namespace std;

int main()
{
   long double apple;

   cout << "The size of an integer is " << sizeof(int);
   cout << " bytes.\n";
   cout << "The size of a long integer is " << sizeof(long);
   cout << " bytes.\n";
   cout << "An apple can be eaten in " << sizeof(apple);
   cout << " bytes!\n";
   return 0;
}
```

```
Program Output
The size of an integer is 4 bytes.
The size of a long integer is 4 bytes.
An apple can be eaten in 8 bytes!
```