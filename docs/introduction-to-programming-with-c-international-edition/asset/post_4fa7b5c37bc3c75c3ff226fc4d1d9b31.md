
```
Enter list1: 5 2 5 6 6 1 [Enter]
Enter list2: 5 5 2 6 1 6 [Enter]
Two lists are identical
```

```
Enter list1: 5 5 5 6 6 1 [Enter]
Enter list2: 5 2 5 6 1 6 [Enter]
Two lists are not identical
```

### 7.24 (Pattern recognition: consecutive four equal numbers)
Write the following function that tests whether the array has four consecutive numbers with the same value.

```
bool isConsecutiveFour(const int values[], int size)
```

Write a test program that prompts the user to enter a series of integers and displays if the series contains four consecutive numbers with the same value. Your program should first prompt the user to enter the input size—i.e., the number of values in the series. Assume the maximum number of values is 80. Here are sample runs:

```
Enter the number of values: 8 [Enter]
Enter the values: 3 4 5 5 5 4 5 [Enter]
The list has consecutive fours
```

```
Enter the number of values: 9 [Enter]
Enter the values: 3 4 5 5 6 9 5 4 5 [Enter]
The list has no consecutive fours
```

### 7.25 (Game: Sum of even or odd faces)
Write a program that rolls three dice and displays the sum of faces of the three dice if either all the faces have an even number or all the faces have an odd number. Otherwise, the program displays the largest number amongst the faces of the three dice.

### 7.26 (Merge two sorted)
Write the following function that merges two sorted lists into a new sorted list:

```
void merge(const int list1[], int size1, const int list2[], int size2, int list3[], int size3)
```

Implement the function in a way that takes size1 + size2 comparisons. Write a test program that prompts the user to enter two sorted lists and display the merged list. Here is a sample run. Note that the first number in the input indicates the number of the elements in the list. This number is not part of the list. Assume the maximum list size is 80.

```
Enter list1: 5 1 5 16 61 111 [Enter]
Enter list2: 4 2 4 5 6 6 [Enter]
The merged list is 1 2 4 5 5 6 16 61 111
```

### 7.27 (Sorted?)
Write the following function that returns true if the list is already sorted in increasing order:

```
bool isSorted(const int list[], int size)
```

Write a test program that prompts the user to enter a list and displays whether the list is sorted or not. Here is a sample run. Note that the first number in the input indicates the number of the elements in the list. This number is not part of the list. Assume the maximum list size is 80.

```
Enter list: 8 10 1 5 16 61 9 11 1 [Enter]
The list is not sorted
```

```
Enter list: 10 1 1 3 4 4 5 7 9 11 21 [Enter]
The list is already sorted
```

### 7.28 (Partition of a list)
Write the following function that partitions the list using the first element, called a pivot:

```
int partition(int list[], int size)
```

After the partition, the elements in the list are rearranged so that all the elements before the pivot are less than or equal to the pivot and the element after the pivot are greater than the pivot. The function also returns the index where the pivot is located in the new list. For example, suppose the list is {5, 2, 9, 3, 6, 8}. After the partition, the list becomes {3, 2, 5, 9, 6, 8}. Implement the function in a way that takes size number of comparisons.

Write a test program that prompts the user to enter a list and displays the list after the partition. Here is a sample run. Note that the first number in the input indicates the number of the elements in the list. This number is not part of the list. Assume the maximum list size is 80.

```
Enter list: 8 10 1 5 16 61 9 11 1 [Enter]
After the partition, the list is 9 1 5 1 10 61 11 16
```

### 7.29 (Area of a polygon)
Write a program that prompts the user to enter the points of a convex polygon and display its area. Assume that the polygon has six end points and the points are entered clockwise. For the definition of a convex polygon, see www.mathopenref.com/polygonconvex.html. Hint: The total area of a polygon is the sum of the areas of the small triangles as shown in Figure 7.11.

![](img/a3e51f581794c1a71fc8822a36605679_329_0.png)

FIGURE 7.11 A convex polygon can be divided into small nonoverlapping triangles.

Here is a sample run of the program:

```
Enter the coordinates of six points:
8.5 5 10 11.4 5.5 7.8 6 -5.5 0 -7 -3.5 -3.5 [Enter]
The total area is 183.95
```

### 7.30 (Replace: space with underscore)
Write a program that prompts the user to enter a string and replaces all spaces in it with underscores.

### 7.31 (Common Elements)
Write a program that prompts the user to enter two arrays of 10 integers and displays the common elements that appear in both arrays. Here is a sample run.

```
Enter list1: 8 5 10 1 6 16 61 9 11 2 [Enter]
Enter list2: 4 2 3 10 3 34 35 67 3 1 [Enter]
The common elements are 10 1 2
```

## Section 7.11

### 7.32 (Display longest string)
Rewrite the longest function in Programming Exercise 6.42 to find the longest amongst the two strings using C-strings with the following header:

```
string longest(const char s1[], const char s2[],
char longestString[])
```

Write a test program that prompts the user to enter two C-strings and displays the longest one. For example, if two strings are Welcome and Programming, the output is Programming.

### 7.33 (Palindrome string)
Modify Programming Exercise 4.17 by using the following function to find the whether C-string s is a palindrome or not. The function returns the length of the string if it is a palindrome, it returns -1. Otherwise, it returns

```
int isPalindrome(const char s[])
```

Write a test program that reads a C-string, invokes the function and checks whether the string is a palindrome or not. The program returns the length of the string if it is a palindrome.

### 7.34 (Occurrences of a specified character)
Rewrite the count function in Programming Exercise 6.44 to find the number of occurrences of a specified character in a C-string using the following header:

```
int count(const char s[], char a)
```

Write a test program that reads a string and a character and displays the number of occurrences of the character in the string. The sample run is the same as in Programming Exercise 6.44.

### 7.35 (Count the letters in a string)
Write a function that counts the number of letters in a C-string using the following header:

```
int countLetters(const char s[])
```

Write a test program that reads a C-string and displays the number of letters in the string. Here is a sample run of the program:

```
Enter a string: 2010 is coming [Enter]
The number of letters in 2010 is coming is 8
```

### 7.36 (Swap case)
Rewrite the swapCase function in Programming Exercise 6.46 to obtain a new string s2 in which the uppercase letters are changed to lowercase and lowercase to uppercase in s1 using the following function header:

```
void swapCase(const char s1[], char s2[])
```

Write a test program that prompts the user to enter a string and invokes this function, and displays the new string. The sample run is the same as in Programming Exercise 6.46.

### 7.37 (Count occurrence of each letter in a string)
Write a function that counts the occurrence of each letter in the string using the following header:

```
void count(const char s[], int counts[])
```

where counts is an array of 26 integers. counts[0], counts[1], ..., and counts[25] count the occurrence of a, b, ..., and z, respectively. Letters are not case-sensitive, i.e., letter A and a are counted the same as a.

Write a test program that reads a string, invokes the count function, and displays the non-zero counts. Here is a sample run of the program:

```
Enter a string: Welcome to New York! [Enter]
c: 1 times
e: 3 times
k: 1 times
l: 1 times
m: 1 times
n: 1 times
o: 3 times
r: 1 times
t: 1 times
w: 2 times
y: 1 times
```

### 7.38 (Convert float to string)
Write a function that converts a floating-point number to a C-String using the following header:

```
void ftoa(double f, char s[])
```

Write a test program that prompts the user to enter a floating-point number and displays each digit and the decimal point separated by a space. Here is a sample run:

```
Enter a number: 232.45 [Enter]
The number is 2 3 2 . 4 5
```

### 7.39 (Business: check ISBN-13)
Rewrite Programming Exercise 5.51 using a C-string rather than a string for storing the ISBN numbers. Write the following function that obtains the checksum from the first 12 digits:

```
int getChecksum(const char s[])
```

Your program should read the input as a C-string. The sample runs are the same as in Programming Exercise 5.51.
