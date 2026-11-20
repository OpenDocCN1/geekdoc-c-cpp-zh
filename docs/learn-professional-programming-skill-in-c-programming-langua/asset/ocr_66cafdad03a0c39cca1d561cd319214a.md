the original problem is called divide and conquer algorithm. There are the following two examples of divide and conquer algorithms:

+   - The Binary Search Algorithm
+   - The Quick Sort Algorithm

# The Binary Search Algorithm

Searching is the process of finding the location of an element in an array. There are two types of searching such as linear search and binary search. Binary search is the process of finding the location of an element with the help of the mid position of an array. In this process first of all the array is sorted in ascending order and the mid value is calculated. The mid value is then compares with the given element being searched for. If they are equal, the search has been completed successfully. If the search element is less than the mid value of the array then the search process is repeated in the left half of the array and if the search element is greater than the mid value of array then the search process is repeated in the right half of the array. Each time the mid value is calculated and compare with the given item until the whole array is completely searched.

To calculate the mid value of an array the first index and the last index are first added with each other then divided by 2. The mid value must be integer. If it contains the float part then ignore it and take only the integer part. The following formula is used to calculate the mid value of an array:

Mid = (int) (first_index + Last_index) / 2

# Program # 43

Write a recursive function that searches a given element in an array using the binary search mechanism.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
#define N 10		//define the size of the array
```