starting address of the array in Program 10-5, the first element is retrieved when numbers is dereferenced. So, how could the entire contents of an array be retrieved using the indirection operator? Remember, array elements are stored together in memory, as illustrated in Figure 10-3.

# Figure 10-3

![](bbox=[0.05, 0.23, 0.85, 0.33])

It makes sense that if numbers is the address of numbers[0], values could be added to numbers to get the addresses of the other elements in the array. It's important to know, however, that pointers do not work like regular variables when used in mathematical statements. In C++, when you add a value to a pointer, you are actually adding that value times the size of the data type being pointed to by the pointer. In other words, if you add one to numbers, you are actually adding 1 * sizeof(short) to numbers. If you add two to numbers, the result is numbers + 2 * sizeof(short), and so forth. On a PC, this means the following are true, because short integers typically use 2 bytes:

```
*(numbers + 1) is the value at address numbers + 1 * 2

*(numbers + 2) is the value at address numbers + 2 * 2

*(numbers + 3) is the value at address numbers + 3 * 2
```

and so forth.