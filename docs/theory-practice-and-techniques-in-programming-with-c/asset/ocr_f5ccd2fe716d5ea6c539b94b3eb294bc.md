We have to be a little careful, though. When we declare a pointer p, this by itself does not declare any array. Before we start using p[i], we have to make sure that p points to some element in an array declared elsewhere, and that p[i] is within the range of that array

In a nutshell, whether ap is declared as an array or as a pointer, the following expressions are equivalent:

| Expression | Is the same as |
|---|---|
| ap | &ap[0] |
| ap + i | &ap[i] |
| *ap | ap[0] |
| *(ap+i) | ap[i] |

If a is declared as an array, enough memory is reserved to hold the specified number of elements, and a cannot be used as an lvalue (i.e. you cannot set a equal to a new address). If p is declared as a pointer, the declaration by itself does not reserve any memory to which p points; p can be used as an lvalue, and, in fact, before p is used as a pointer, it must be set to some valid address (the address of some variable or constant, or an array element).

# **Return by reference**

So far we have seen functions returning only values, whether functions were called by value or by reference. Functions can also return reference or pointers. The program below explains the concept of function returning pointer.

# **Program 2.3**

```
```cpp
/* to find greatest number in an array*/

#include <iostream>

using namespace std;

int main(){

int array[]= {8, 45, 5, 131, 2};

int size=5, * max;

int* fung(int *p1, int size);/*function returns pointer to

int*/
```
```