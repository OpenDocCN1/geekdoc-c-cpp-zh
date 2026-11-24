```
string aString;
aString = "Hello";
cout << aString.at(1); // Prints 'e'
```

Although **string** is a class (not an array), the **string** class was written using the advanced C++ technique of **operator overloading** to give the **[ ]** operator another meaning (string component selection) in addition to its standard meaning (array element selection).As a consequence, a **string** object is similar to an array of characters but has special properties. Thus we can write the last statement in the preceding example in an alternative manner:
cout << aString[1]; // Also prints 'e'
Even though C++ supports this alternative syntax, we recommend using the **at** operation because it checks whether the requested position is within the valid range of positions for the given string. Accessing the string with array index notation doesn't perform this check.

# Out-of-Bounds Array Indexes

Given the declaration

```
float alpha[100];
```

the valid range of index values is 0 through 99. What happens if we execute the statement

```
alpha[i] = 62.4;
```

when **i** is less than 0 or when **i** is greater than 99? The result is that a memory location outside the array is accessed. C++ does not check for invalid (**out-of-bounds**) array indexes either at compile time or at run time. If **i** happens to be 100 in the preceding statement, the computer stores 62.4 into the next memory location past the end of the array, destroying whatever value was previously found there. It is entirely the programmer's responsibility to make sure that an array index does not step off either end of the array.

> Out-of-bounds array index An index value that, in C++, is either less than 0 or greater than the array size minus 1.

Array-processing algorithms often use For loops to step through the array elements one at a time. Here is a loop to zero out our 100-element **alpha** array (**i**