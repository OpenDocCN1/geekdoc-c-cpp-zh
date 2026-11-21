a vector with five values linearly spaced between 3 and 15, including the 3 and 15:

```
>> ls = linspace(3,15,5)
ls =
 3 6 9 12 15
```

Similarly, the logspace function creates a logarithmically spaced vector; logspace(x,y,n) creates a vector with n values in the inclusive range from 10^x to 10^y. If n is omitted, the default is 50 points. For example:

```
>> logspace(1,5,5)
ans =
 10 100 1000 10000 100000
```

Vector variables can also be created using existing variables. For example, a new vector is created here consisting, first of all, of the values from nv followed by all values from ls:

```
>> newvec = [nv ls]
newvec =
 1 3 5 7 9 3 6 9 12 15
```

Putting two vectors together like this to create a new one is called concatenating the vectors.

# 2.1.1.2 Referring to and Modifying Elements

The elements in a vector are numbered sequentially; each element number is called the index, or subscript. In MATLAB, the indices start at 1. Normally, diagrams of vectors and matrices show the indices. For example, for the variable newvec created earlier the indices 1–10 of the elements are shown above the vector:

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| newvec | 1 | 3 | 5 | 7 | 9 | 3 | 6 | 9 | 12 | 15 |

A particular element in a vector is accessed using the name of the vector variable and the index or subscript in parentheses. For example, the fifth element in the vector newvec is a 9.

```
>> newvec(5)
ans =
 9
```

The expression newvec(5) would be pronounced “newvec sub 5”, where sub is short for subscript. A subset of a vector, which would be a vector itself, can also