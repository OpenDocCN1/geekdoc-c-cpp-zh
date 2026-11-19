# Programming Problems Using Heap Memory

# 8.1 Sort an Array

This problem asks you to write a program that reads integers from a file, sorts the numbers, and writes the sorted numbers to another file.

# 8.1.1 Generate Test Input and Expected Output

. A common problem for many software developers is to create versatile test cases. If a developer types test cases by hand, only small test cases can be created. Without good test cases, it is difficult to test whether a sorting program is correct. Without a correct sorting program, it is difficult to generate large test cases. Fortunately, for sorting integers, two Linux commands can solve this problem easily: (1) The `shuf` command can shuffle numbers. (2) The `sort` command can sort numbers. Section 5.2.3 explained how to use the `shuf` and `sort`. This section is a review. For the `shuf` command, `-i` specifies the range of the numbers; `-n` specifies how many numbers are selected. The output can be saved in a file by using `>`. The following command shuffles numbers between 1 and 100, selects 30 of them, and saves them to a file called `test1`. This is the input file for a test case.

```
shuf -i 1-100 -n 30 > test1
```

The `sort` command can read inputs from a file and sort the numbers:

```
sort -n test1 > expected1
```

Adding `-n` after `sort` treats the input values as numbers, not strings. This is the expected output of the test case.

# 8.1.2 Sort Integers

The header file declares the sort function:

```
// CH08:sort/mysort.h

#ifndef MYSORT_H
#define MYSORT_H
void mysort(int * arr, int len);
#endif
```