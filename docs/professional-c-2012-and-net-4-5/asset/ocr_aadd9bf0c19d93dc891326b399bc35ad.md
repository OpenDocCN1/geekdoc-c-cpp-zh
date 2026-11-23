# Pointer Syntax

After you have marked a block of code as unsafe, you can declare a pointer using the following syntax:

```
int* pWidth, pHeight;
double* pResult;
byte*[] pFlags;
```

This code declares four variables: pWidth and pHeight are pointers to integers, pResult is a pointer to a double, and pFlags is an array of pointers to bytes. It is common practice to use the prefix p in front of names of pointer variables to indicate that they are pointers. When used in a variable declaration, the symbol * indicates that you are declaring a pointer (that is, something that stores the address of a variable of the specified type).

> NOTE C++ developers should be aware of the syntax difference between C++ and C#. The C# statement int* px, py; corresponds to the C++ statement int *px, *py;. In C#, the * symbol is associated with the type, rather than the variable name.

When you have declared variables of pointer types, you can use them in the same way as normal variables, but first you need to learn two more operators.

+   & means take the address of, and converts a value data type to a pointer—for example int to *int. This operator is known as the address operator.

+   * means get the content of this address, and converts a pointer to a value data type—for example, *float to float. This operator is known as the indirection operator (or the dereference operator).

You can see from these definitions that & and * have opposite effects.

> NOTE You might be wondering how it is possible to use the symbols & and * in this manner because these symbols also refer to the operators for bitwise AND (&) and multiplication (*). Actually, it is always possible for both you and the compiler to know what is meant in each case because with the pointer meanings, these symbols always apply to a single variable. By contrast, bitwise AND and multiplication are binary operators—they require two operands.

The following code shows examples of how to use these operators:

```
int x = 10;
int* px, *py;
px = &x;
py = px;
*py = 20;
```

You start by declaring an integer, x, with the value 10 followed by two pointers to integers, px and py. You then set px to point to x (that is, you set the content of px to the address of x). Then you assign the value of px to py, so that py also points to x. Finally, in the statement *py = 20, you assign the value 20 as the contents of the location pointed to by py—in effect changing x to 20 because py happens to point to x. Note that there is no particular connection between the variables py and x. It is just that at the present time, py happens to point to the memory location at which x is held.