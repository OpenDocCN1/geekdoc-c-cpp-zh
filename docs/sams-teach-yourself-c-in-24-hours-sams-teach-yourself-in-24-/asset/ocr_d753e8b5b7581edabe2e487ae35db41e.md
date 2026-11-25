# # Pointers, Addresses, and Variables

It is important to distinguish between a pointer, the address that the pointer holds, and the value at the address held by the pointer. This is the source of much of the confusion about pointers.

Consider the following code fragment:

```
int theVariable = 5;
int *pPointer = &theVariable;
```

theVariable is declared to be an integer variable initialized with the value 5. pPointer is declared to be a pointer to an integer; it is initialized with the address of theVariable. The address that pPointer holds is the address of theVariable. The value at the address that pPointer holds is 5. Figure 10.3 shows a schematic representation of theVariable and pPointer.

![](bbox=[0.12, 0.39, 0.72, 0.59])

# ## Manipulating Data by Using Pointers

After a pointer is assigned the address of a variable, you can use that pointer to access the data in that variable. The Pointer program in Listing 10.2 demonstrates how the address of a local variable is assigned to a pointer and how the pointer manipulates the values in that variable.

# ### LISTING 10.2 The Full Text of Pointer.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     int myAge; // a variable
6:     int *pAge = NULL; // a pointer
7:
8:     myAge = 5;
```