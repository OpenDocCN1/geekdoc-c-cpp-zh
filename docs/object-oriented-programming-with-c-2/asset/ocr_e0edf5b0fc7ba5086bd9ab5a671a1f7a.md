We know that variables are to be declared before they are used in a program. Declaration of a variable tells the compiler to perform the following:

+   1. Allocate a location in memory. The no. of bytes in the location depends on the data type of the variable.
+   2. Establish a mapping between the address of the location and the name of the variable.

# EXAMPLE

The declaration `int i;` tells the compiler to reserve a location in memory. We know that the size of a variable of `int` type is two bytes. So the location would be two bytes wide. If the location is:

![](bbox=[0.23, 0.235, 0.42, 0.295])

| Variable Name | Address of the location |
|---|---|
| i | 100 |

A mapping between the variable name and the address of the location is established. Note that the address of the first byte of the location becomes the address of the variable. The address of a variable is also a number, numeric data item. It can also be retrieved and stored in another variable. A variable which can store the address of another variable is called a **pointer**.

# 11.2 Pointer Operators—&, *

C++ provides two special operators known as **pointer operators**. They are `&` and `*`. `&` stands for ‘**Address of**’ and it is used to retrieve the address of a variable. `*` stands for ‘**value at address**’ and it is used to access the value at a location by means of its address.

Since a pointer is also a variable, it also should be declared before it is used. The syntax of declaring a pointer variable is as follows:

```
data-type *variable_name;
```

data-type is any valid data type supported by C++ or any user-defined type and variable-name is the name of the pointer variable. The presence of `*` before variable_name indicates that it is a pointer variable.

# EXAMPLE

```
int *ip;
```

ip is declared to be a pointer variable of int type.

```
float *fp;
```

fp is declared to be a pointer variable of float type.

# Program 11.1 To Illustrate the Concept of Pointers and Pointer Operators [&, *]

```
#include <iostream.h>
```

```
int main(void)
```