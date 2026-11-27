# Figure 9-5

![](bbox=[0.2, 0.13, 0.8, 0.21])

one to numbers, you are actually adding 1 * sizeof(short) to numbers. If you add two to numbers, the result is numbers + 2 * sizeof(short), and so forth. On a PC, this means the following are true, because short integers typically use two bytes:

```
```
*(numbers + 1) is actually *(numbers + 1 * 2)
*(numbers + 2) is actually *(numbers + 2 * 2)
*(numbers + 3) is actually *(numbers + 3 * 2)
```
```

and so forth.

This automatic conversion means that an element in an array can be retrieved by using its subscript or by adding its subscript to a pointer to the array. If the expression *numbers, which is the same as *(numbers + 0), retrieves the first element in the array, then *(numbers + 1) retrieves the second element. Likewise, *(numbers + 2) retrieves the third element, and so forth. Figure 9-6 shows the equivalence of subscript notation and pointer notation.

# Figure 9-6

![](bbox=[0.2, 0.53, 0.8, 0.61])

> > **NOTE:** The parentheses are critical when adding values to pointers. The * operator has precedence over the + operator, so the expression *number + 1 is not equivalent to *(number + 1). *number + 1 adds one to the contents of the first element of the array, while *(number + 1) adds one to the address in number, then dereferences it.

Program 9-6 shows the entire contents of the array being accessed, using pointer notation.

# Program 9-6

```
```
1 // This program processes an array using pointer notation.
2 #include <iostream>
3 using namespace std;
4
```
```