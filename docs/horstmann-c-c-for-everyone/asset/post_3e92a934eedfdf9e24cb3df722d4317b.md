
### R6.15 You are given two arrays denoting x- and y-coordinates of a set of points in the plane. For plotting the point set, we need to know the x- and y-coordinates of the smallest rectangle containing the points.

![](img/a735f9b626e35f219906b2e4385b73b7_321_0.png)

How can you obtain these values from the fundamental algorithms in Section 6.2?

### R6.16 Solve the problem described in Section 6.4 by sorting the array first. How do you need to modify the algorithm for computing the total?

### R6.17 Solve the task described in Section 6.5 using an algorithm that removes and inserts elements instead of switching them. Write the pseudocode for the algorithm, assuming that functions for removal and insertion exist. Act out the algorithm with a sequence of coins and explain why it is less efficient than the swapping algorithm developed in Section 6.5.

### R6.18 Develop an algorithm for finding the most frequently occurring value in an array of numbers. Use a sequence of coins. Place paper clips below each coin that count how many other coins of the same value are in the sequence. Give the pseudocode for an algorithm that yields the correct answer, and describe how using the coins and paper clips helped you find the algorithm.

### R6.19 Give pseudocode for a function that rotates the elements of an array by one position, moving the initial element to the end of the array, like this:

![](img/a735f9b626e35f219906b2e4385b73b7_321_1.png)

### R6.20 Give pseudocode for a function that removes all negative values from a partially filled array, preserving the order of the remaining elements.

### R6.21 Suppose values is a `sorted` partially filled array of integers. Give pseudocode that describes how a new value can be inserted in its proper position so that the resulting array stays sorted.

### R6.22 A `run` is a sequence of adjacent repeated values. Give pseudocode for computing the length of the longest run in an array. For example, the longest run in the array with elements `1 2 5 5 3 1 2 4 3 2 2 2 3 6 5 5 6 3 1` has length 4.

### R6.23 Write pseudocode for an algorithm that fills the first and last column as well as the first and last row of a two-dimensional array of integers with -1.

### R6.24 True or false?
- a. All elements of an array are of the same type.
- b. Arrays cannot contain strings as elements.
- c. Two-dimensional arrays always have the same number of rows and columns.
- d. Elements of different columns in a two-dimensional array can have different types.
- e. A function cannot return a two-dimensional array.
- f. All array parameters are reference parameters.
- g. A function cannot change the dimensions of a two-dimensional array that is passed as a parameter.

### R6.25 How do you perform the following tasks with vectors in C++?
- a. Test that two vectors contain the same elements in the same order.
- b. Copy one vector to another.
- c. Fill a vector with zeroes, overwriting all elements in it.
- d. Remove all elements from a vector.

### R6.26 True or false?
- a. All elements of a vector are of the same type.
- b. Vector subscripts must be integers.
- c. Vectors cannot contain strings as elements.
- d. Vectors cannot use strings as subscripts.
- e. All vector parameters are reference parameters.
- f. A function cannot return a vector.
- g. A function cannot change the length of a vector that is a reference parameter.

## PROGRAMMING EXERCISES

### PG6.1 Write a program that initializes an array with ten random integers and then prints four lines of output, containing
- Every element at an even index.
- Every even element.
- All elements in reverse order.
- Only the first and last element.

### PG6.2 Write array functions that carry out the following tasks for an array of integers:
- a. Swap the first and last element in an array.
- b. Shift all elements by one to the right and move the last element into the first position. For example, 1 4 9 16 25 would be transformed into 25 1 4 9 16.
- c. Replace all even elements with 0.
- d. Replace each element except the first and last by the larger of its two neighbors.
- e. Remove the middle element if the array length is odd, or the middle two elements if the length is even.
- f. Move all even elements to the front, otherwise preserving the order of the elements.
- g. Return the second-largest element in the array.
- h. Return true if the array is currently sorted in increasing order.
- i. Return true if the array contains two adjacent duplicate values.
- j. Return true if the array contains duplicate values (which need not be adjacent).
For each function, provide a test program.

### P6.3 Modify the largest.cpp program to mark both the smallest and the largest element.

### P6.4 Reimplement How to 6.1 without removing the minimum from the array of scores. Instead, compute the final score as the difference of the sum and the minimum of the scores.

### P6.5 Write a function void remove_min that removes the minimum value from a partially filled array without calling other functions.

### P6.6 Write a function that computes the alternating sum of all elements in an array. For example, if alternating_sum is called with an array containing

```
1 4 9 16 9 7 4 9 11
```

then it computes

```
1 - 4 + 9 - 16 + 9 - 7 + 4 - 9 + 11 = -2
```

### P6.7 Write a function that implements the algorithm developed in Section 6.5.

### P6.8 Write a function reverse that reverses the sequence of elements in an array. For example, if reverse is called with an array containing

```
1 4 9 16 9 7 4 9 11
```

then the array is changed to

```
11 9 4 7 9 16 9 4 1
```

### P6.9 Write a function

```
bool equals(int a[], int a_size, int b[], int b_size)
```

that checks whether two arrays have the same elements in the same order.

### P6.10 Write a function

```
bool same_set(int a[], int a_size, int b[], int b_size)
```

that checks whether two vectors have the same elements in some order, ignoring duplicates. For example, the two arrays

```
1 4 9 16 9 7 4 9 11
```

and

```
11 11 7 9 16 4 1
```

would be considered identical. You will probably need one or more helper functions.

### P6.11 Write a function

```
bool same_elements(int a[], int b[], int size)
```

that checks whether two arrays have the same elements in some order, with the same multiplicities. For example,

```
1 4 9 16 9 7 4 9 11
```

and

11 1 4 9 16 9 7 4 9

would be considered identical, but

1 4 9 16 9 7 4 9 11

and

11 11 7 9 16 4 1 4 9

would not. You will probably need one or more helper functions.

### P6.12 Write a function that removes duplicates from an array. For example, if remove_duplicates is called with an array containing

1 4 9 16 9 7 4 9 11

then the array is changed to

1 4 9 16 7 11

Your function should have a reference parameter for the array size that is updated when removing the duplicates.

### P6.13 A run is a sequence of adjacent repeated values. Write a program that generates a sequence of 20 random die tosses and prints the die values, marking the runs by including them in parentheses, like this:

1 2 (5) 3 1 2 4 3 (2 2 2) 3 6 (5 5) 6 3 1

Use the following pseudocode:

```
Set a Boolean variable in_run to false.
For each valid index i in the array
If in_run
If values[i] is different from the preceding value
Print }.
in_run = false
If not in_run
If values[i] is the same as the following value
Print {.
in_run = true
Print values[i].
If in_run, print }.
```

### P6.14 Write a program that generates a sequence of 20 random die tosses and prints the die values, marking only the longest run, like this:

1 2 5 5 3 1 2 4 3 (2 2 2) 3 6 5 6 3 1

If there is more than one run of maximum length, mark the first one.

### P6.15 Write a program that generates a sequence of 20 random values between 0 and 99, prints the sequence, sorts it, and prints the sorted sequence. Use the sort function from the standard C++ library.

### P6.16 Write a program that produces ten random permutations of the numbers 1 to 10. To generate a random permutation, you need to fill an array with the numbers 1 to 10 so that no two elements have the same contents. You could do it by brute force, by
