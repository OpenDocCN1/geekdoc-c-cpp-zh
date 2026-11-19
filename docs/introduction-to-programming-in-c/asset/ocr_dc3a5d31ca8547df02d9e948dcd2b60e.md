that contain counts of the array elements by dimension. The stride between adjacent elements of the same array is one byte. Also, each element of a character array is accessed by specifying appropriate indexing.

For example, the following character array is defined to contain twenty elements.

```
char a [20];
```

The elements of a character array are accessed in the same way that elements of other arrays are accessed, i.e., by providing the name of the array and then the index to the desired element. The elements of the array a, which is declared above, are uninitialized. However, they may be filled by accessing individual elements as targets of assignments. For example, the value A is assigned to element 0 of the array a by the following statement.

```
a[0] = 'A';
```

The following for loop fills the remainder of this array, elements 1 through 19, with a succession of ASCII capital letters in ascending order starting with the letter B.

```
for (int i = 1, i < 19, ++i )
    a[i] = a[i-1] + 1;
```

Be aware that the assignment statement in the scope of this loop uses the concept that characters in the ASCII character set are represented within the internal character variables of the program as numbers that exist in the range of -128 through 127.

Accordingly, the appropriate numbers are stored internally within the elements of the char array, and they await presentation as characters when they are the operands of cout