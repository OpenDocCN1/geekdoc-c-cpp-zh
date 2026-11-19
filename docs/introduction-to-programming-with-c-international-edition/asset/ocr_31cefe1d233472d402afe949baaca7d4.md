```
52 82 16 72 19 70 44 56 29 33
54 64 99 14 23 22 94 79 55 2
60 86 34 4 31 63 84 89 7 78
43 93 97 45 25 38 28 26 85 49
47 65 57 67 73 69 32 71 24 66
92 98 96 77 6 75 17 61 58 13
35 81 18 15 5 68 91 50 76
0
```

Your program should display

The tickets cover all numbers

Suppose the file contains the numbers

```
11 48 51 42 8 74 1 41 36 53
52 82 16 72 19 70 44 56 29 33
0
```

Your program should display

The tickets don't cover all numbers

How do you mark a number as covered? You can declare an array with 99 bool elements. Each element in the array can be used to mark whether a number is covered. Let the array be isCovered. Initially, each element is false, as shown in Figure 7.2a. Whenever a number is read, its corresponding element is set to true. Suppose the numbers entered are 1, 2, 3, 99, 0. When number 1 is read, isCovered[1 - 1] is set to true (see Figure 7.2b). When number 2 is read, isCovered[2 - 1] is set to true (see Figure 7.2c). When number 3 is read, isCovered[3 - 1] is set to true (see Figure 7.2d). When number 99 is read, set isCovered[99 - 1] to true (see Figure 7.2e).

![](bbox=[0.25, 0.52, 0.9, 0.77])

FIGURE 7.2 If number i appears in a lotto ticket, isCovered[i-1] is set to true.

The algorithm for the program can be described as follows:

```
for each number k read from the file,
    mark number k as covered by setting isCovered[k - 1] true;

if every isCovered[i] is true
    The tickets cover all numbers
else
    The tickets don't cover all numbers
```