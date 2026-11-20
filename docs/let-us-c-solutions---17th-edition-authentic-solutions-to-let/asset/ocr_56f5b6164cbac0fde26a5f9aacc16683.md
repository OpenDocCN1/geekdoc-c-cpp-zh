Unused elements will be filled with 0's or garbage

(f) What will happen if you assign a value to an element of an array whose subscript exceeds the size of the array?

Answer:

Other data may be overwritten

(g) When you pass an array as an argument to a function, what actually gets passed?

Answer:

Address of the array

(h) If you don't initialize a static array, what will be the elements set to?

Answer:

0

(i) if int s[5] is a one-dimensional array of integers, which of the following refers to the third element in the array using pointer notation?

Answer:

+   1. * (s + 2)

[B] Attempt the following questions:

(a) Twenty-five numbers are entered from the keyboard into an array. Write a program to find out how many of them are positive, how many are negative, how many are even and how many odd.

Program:

```
/* Program to count positive, negative, odd & even nos in an array
*/
#include <stdio.h>
int main()
{
int num[25], i, neg = 0, pos = 0, odd = 0, even = 0;
printf ("Enter 25 elements of array");
for (i = 0; i <= 24; i++)
```