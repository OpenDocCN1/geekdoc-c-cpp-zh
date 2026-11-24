Similarly, there is no aggregate I/O of arrays:¹

```
cout << one; // Not valid
```

Nor is there aggregate arithmetic on arrays:

```
one = one + two; // Not valid
```

Comparison of arrays is possible, but it doesn't do what you expect:

```
if (one == two) // Not what you expect
```

Rather than comparing the values stored in the two arrays, this statement checks whether the arrays are stored at the same address in memory. Similarly, attempting to return an array as the value of a value-returning function passes back the memory address of the first element of the array:

```
return one; // Returns address of the first element of one
```

The only thing you can do to an array as a whole is to pass it as an argument to a function:

```
DoSomething(one);
```

Passing an array as an argument gives the function access to the entire array. The following table compares arrays and structs with respect to aggregate operations.

| Aggregate Operation | Arrays | Structs |
| :--- | :--- | :--- |
| I/O | No (except C strings) | No |
| Assignment | No | Yes |
| Arithmetic | No | No |
| Comparison | No | No |
| Argument passage | By reference | By value or by reference |
| Return as a function's return value | No | Yes |