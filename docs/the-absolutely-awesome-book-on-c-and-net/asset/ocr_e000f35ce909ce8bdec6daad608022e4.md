# Q45. What advantages do Collection classes have over Arrays?

Arrays are represented in memory as a contiguous block of memory with individual values in it stored in subsequent memory locations.

![](bbox=[0.135, 0.585, 0.455, 0.645])

Figure 1: Memory representation of an array

This allows efficient access to individual values since the memory location of each value in the array can easily be calculated from the index:

```
var array = new[] { 1, 2, 3, 4, 5 };
var item = array[2];
```

The time complexity of the operation is O(1). Changing a value at a specific index is just as efficient:

```
array[2] = 0;
```