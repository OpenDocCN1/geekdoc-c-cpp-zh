Coding styles can affect performance in other ways, as a more complicated situation shows. Here the matrix entries are either +1 or -1, with the successive entries alternating as in

```
1   -1   1   -1   .   .   .
-1   1  -1   1   .   .   .
 1  -1   1  -1   .   .   .
-1   1  -1   1   .   .   .
 .   .   .   .   .   .   .
 .   .   .   .   .   .   .
 .   .   .   .   .   .   .
```

The entry in the ith row and jth columns is simply -1 raised to the power of i+j. There are several options for implementation. We discuss the major ones next.

Option 1—We could use the standard mathematical library function pow() to compute the powers of -1 as in

```
a[i][j] = pow(-1, i+j);
```

in C. Unfortunately, this would involve the overhead of a function call. We might be able to use a macro on C or an inline function in C++ to perform the action performed by the function pow(). This point is discussed in the exercises.

Option 2—We could use a Boolean selection and the modulus operator % in statements such as the C code

```
if (((i+j) % 2) == 0)
a[i][j] = 1;
else
a[i][j] = -1;
```

or the Ada equivalent

```
if ((i+j) mod j) = 0)
a(i,j) : = 1;
else
a(i,j) : = -1;
end if;
```

The idea in each code fragment is to determine if the index is an even integer or an odd integer.