# 7.1 Introduction

A single array can store a large collection of data.

Often, you will have to store a large number of values during the execution of a program. Suppose, for instance, that you need to read 100 numbers, compute their average, and determine how many numbers are above the average. First, your program reads the numbers and computes their average, and then compares each number with the average to determine whether it is above the average. To accomplish this, the numbers must all be stored in variables. You have to declare 100 variables and repeatedly write almost identical code 100 times. Writing a program this way would be impractical. So, how do you solve this problem?

An efficient, organized approach is needed. C++ and most other high-level languages provide a data structure, the array, which stores a fixed-size sequential collection of elements of the same type. In the present case, you can store all 100 numbers into an array and access them through a single array variable. The solution is given in Listing 7.1.

```
LISTING 7.1 AnalyzeNumbers.cpp
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6 const int NUMBER_OF_ELEMENTS = 100;
7 double numbers[NUMBER_OF_ELEMENTS];
8 double sum = 0;
9
10 for (int i = 0; i < NUMBER_OF_ELEMENTS; i++)
11 {
12 cout << "Enter a new number: ";
13 cin >> numbers[i];
14 sum += numbers[i];
15 }
16
17 double average = sum / NUMBER_OF_ELEMENTS;
18
19 int count = 0; // The number of elements above average
20 for (int i = 0; i < NUMBER_OF_ELEMENTS; i++)
21 if (numbers[i] > average)
22 count++;
23
24 cout << "Average is " << average << endl;
25 cout << "Number of elements above the average " << count << endl;
26
27 return 0;
28 }
```

The program declares an array of 100 elements in line 7, stores numbers into the array in line 13, adds each number to sum in line 11, and obtains the average in line 17. Then it compares each number in the array with the average to count the number of values above the average (lines 19–22).

You will be able to write this program after completing this chapter. This chapter introduces single-dimensional arrays. Chapter 8 will introduce two-dimensional and multidimensional arrays.