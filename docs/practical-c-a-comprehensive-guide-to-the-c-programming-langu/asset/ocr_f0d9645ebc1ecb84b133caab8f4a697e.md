# # 5.4 COMMON PITFALLS AND HOW TO AVOID THEM

C is a powerful language, but it also has some pitfalls that can lead to bugs and other issues. Here are some common pitfalls and how you can avoid them:

+   1. Memory Leaks: A memory leak occurs when you allocate memory (with `malloc`, for example) but never free it. Over time, this can consume all of your program's memory and cause it to crash. To avoid memory leaks, make sure to free any memory that you allocate when you're done with it.

+   2. Buffer Overflows: A buffer overflow occurs when you write more data to a buffer than it can hold. This can overwrite other data and lead to unpredictable behavior. To avoid buffer overflows, always check that there is enough space in the buffer before writing to it.

+   3. Null Pointer Dereferencing: If you try to dereference a null pointer, your program will crash. To avoid this, always check that a pointer is not null before dereferencing it.

+   4. Uninitialized Variables: Using the value of a variable before it has been initialized can lead to unpredictable behavior. To avoid this, always initialize your variables before using them.

+   5. Ignoring Return Values: Many functions in C return a value that indicates whether the function succeeded or failed. Ignoring this return value can mean that you miss errors. To avoid this, always check the return value of functions.