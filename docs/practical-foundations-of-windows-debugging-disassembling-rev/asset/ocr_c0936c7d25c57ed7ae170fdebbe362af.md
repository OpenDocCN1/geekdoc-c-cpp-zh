# Note: Initialized and Uninitialized Data

A bit of additional information about initialized and uninitialized variables that is useful to know: an executable program on Windows is divided into different sections. One of them is called .data where all global and static variables (including pointers) are put.

Consider this C or C++ data definition:

```
int array[1000000]; // size 4,000,000 bytes or 3.815Mb
```

We would expect the size of .EXE file to be about 4Mb. However, the program size on a disk is only 32Kb. This is because the uninitialized array contains only information about its size. When we launch the program, this array is recreated from its size information and filled with zeroes. The size of the program in memory becomes about 4Mb.

In the case of the initialized array the program size on disk 3.84Mb:

```
int array[1000000] = { 12 };
```

This is because the array was put into a .data section and contains the following sequence of integers { 12, 0, 0, 0, 0 ... }.