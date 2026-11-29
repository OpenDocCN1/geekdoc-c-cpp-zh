![](bbox=[0.32, 0.14, 0.74, 0.29])

Figure 13.1: The array named Scott has five spaces for char data

![](bbox=[0.32, 0.39, 0.74, 0.53])

Figure 13.2: The fourth element of Scott now contains 'Q'

You can also store values inside the array ahead of time when you declare the array. To do so, you need to enclose the values of the appropriate type in brackets and separate the values with a comma. Below are two examples, one an array where each element is of type char and another where each element is of type int.

```
```c
char Scott[5] = { 'S', 'c', 'o', 't', 't' };
int John[5] = {99, 5, 1, 22, 7};
```
```

Note that, in the C and C++ language, arrays of characters intended to be treated as a string must contain a special character called the null character¹ or

¹Often abbreviated NUL; Note that this is not the same as the NULL pointer