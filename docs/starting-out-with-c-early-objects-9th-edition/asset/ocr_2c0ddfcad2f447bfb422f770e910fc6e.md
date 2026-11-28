Some programmers prefer to declare pointers with the asterisk next to the type name, rather than the variable name. For example, the declaration shown above could be written as:

```
int* ptr;
```

This style of declaration might visually reinforce the fact that ptr’s data type is not int but pointer-to-int. Both declaration styles are correct.

Program 10-2 demonstrates a very simple usage of a pointer: storing and printing the address of another variable.

# Program 10-2

```
// This program stores the address of a variable in a pointer.
#include <iostream>
using namespace std;

int main()
{
   int x = 25; // int variable
   int *ptr; // Pointer variable, can point to an int

   ptr = &x; // Store the address of x in ptr
   cout << "The value in x is " << x << endl;
   cout << "The address of x is " << ptr << endl;
   return 0;
}
```

# Program Output

The value in x is 25
The address of x is 0x7e00

In Program 10-2, two variables are defined: x and ptr. The variable x is an int, while ptr is a pointer to an int. The variable x is initialized with 25, while ptr is assigned the address of x with the following statement:

```
ptr = &x;
```

Figure 10-2 illustrates the relationship between ptr and x.

# Figure 10-2

![](bbox=[0.3, 0.74, 0.7, 0.83])

As shown in Figure 10-2, the variable x is located at memory address 0x7e00 and contains the number 25, while the pointer ptr contains the address 0x7e00. In essence, ptr “points” to the variable x.