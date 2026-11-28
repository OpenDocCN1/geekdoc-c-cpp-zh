```
Program 10-9 (continued)

23 // Display the array elements in reverse order
24 cout << "\\nThe numbers in set backwards are:\\n";
25 for (int index = 0; index < SIZE; index++)
26 {
27 numPtr--;
28 cout << *numPtr << " ";
29 }
30 return 0;
31 }
```

```
Program Output

The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5
```

> NOTE: Because numPtr is a pointer, the increment operator adds the size of one integer to numPtr, so it points to the next element in the array. Likewise, the decrement operator subtracts the size of one integer from the pointer.

Not all arithmetic operations may be performed on pointers. For example, you cannot use multiplication or division with pointers. The following operations are allowable:

+   - The ++ and -- operators may be used to increment or decrement a pointer variable.
+   - An integer may be added to or subtracted from a pointer variable. This may be performed with the + and – operators, or the += and -= operators.
+   - A pointer may be subtracted from another pointer.

# 10.5 Initializing Pointers

CONCEPT: Pointers may be initialized with the address of an existing object.

Remember that a pointer is designed to point to an object of a specific data type. When a pointer is initialized with an address, it must be the address of an object the pointer can point to. For instance, the following definition of pint is legal because myValue is an integer:

```
int myValue;
int *pint = &myValue;
```

The following is also legal because ages is an array of integers:

```
int ages[20];
int *pint = ages;
```

But the following definition of pint is illegal because myFloat is not an int:

```
float myFloat;
int *pint = &myFloat; // Illegal!
```