The result should be the same as if you initialized it to NULL, but technically 0 is an integer constant, and NULL is an address constant of 0.

> The next version of C, C++0x, has a new nullptr constant that represents a null pointer. When your C++ compiler supports this new version, use nullptr instead of 0 or NULL.

If you initialize the pointer to 0 or NULL, you must specifically assign the address of howOld to pAge. Here's code that shows how to do that:

```
int howOld = 50; // make a variable
int *pAge = 0; // make a pointer
pAge = &howOld; // put howOld's address in pAge
```

The first line creates a variable—howOld, whose type is unsigned short int—and initializes it with the value 50. The second line declares pAge to be a pointer to type unsigned short int and initializes the address to 0. You know that pAge is a pointer because of the asterisk (*) after the variable type and before the variable name.

The third and final line assigns the address of howOld to the pointer pAge. You can tell that the address of howOld is being assigned to the pointer because of the address of operator &. If the address of operator was not used, the value of howOld would be assigned instead of its address. That value might be a valid address somewhere in memory, but that would be entirely a coincidence.

> Assigning a nonpointer to a pointer variable is a common error. Fortunately, the compiler will detect this and fail with an “invalid conversion” error.

At this point, pAge has as its value the address of howOld. In turn, has the value 50. You could have accomplished this with fewer steps:

```
unsigned short int howOld = 50; // make a variable
unsigned short int *pAge = &howOld; // make pointer to howOld
```

pAge is a pointer that now contains the address of the howOld variable. Using pAge, you actually can determine the value of howOld, which in this case is 50. Accessing howOld by using the pointer pAge is called indirection because you are indirectly accessing howOld by means of pAge. Later this hour you see how to use indirection to access a variable’s value.