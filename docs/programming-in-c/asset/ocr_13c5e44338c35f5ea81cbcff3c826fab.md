the character variable in the calling function will point to the same location. Thus, both in the calling function and in the called function, the variable is accessible, although under different names. Any modification made to the character variable either in the calling function or the called function affects both.

While calling by reference, we have to pass the address of the variable. If the variable is declared by value such as int a, then we have to pass &a. If it was declared as a pointer to say, an integer such as int *ip, then ip has to be passed.

# FUNCTION 'RETURN BY REFERENCE'

So far we have seen functions returning only a value, irrespective of whether they were called by value or by reference. Functions can also return reference or pointers.

Whenever a function is to return a pointer, this has to be indicated by the following:

# Function Declaration

Declare the function as returning pointers. For instance,

```
int * fun1() ;
char * fun2() ;
float * fun3 (int a, float * b, char * c ) ;
```

The difference is the insertion of pointer(*) between the return data type and the function name.

# Function Declarator

This will be in the same format as the prototype or function declaration. For instance,

```
float * fun3 (int a, float * b, char * c)
```

to match the third function declaration in above example.

# Function Call

We may call

```
fun3 (x, &y, z);
```

Here, x is a variable and &y is an address. Although z looks like a value, it is in fact a reference to character, since prototype has the declaration char * c.

# Return Statements

The program will obviously return an address or pointer.

# CASE STUDY: Finding the Greatest Number in an Array

The example below explains the concept of a function returning a pointer.

```
/* Example E12x3 to find the greatest number in an array*/
#include <stdio.h>
```