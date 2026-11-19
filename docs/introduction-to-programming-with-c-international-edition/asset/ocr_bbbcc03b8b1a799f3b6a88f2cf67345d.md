**7.36 (Swap case) Rewrite the swapCase function in Programming Exercise 6.46 to obtain a new string s2 in which the uppercase letters are changed to lowercase and lowercase to uppercase in s1 using the following function header:

void swapCase(const char s1[], char s2[])

Write a test program that prompts the user to enter a string and invokes this function, and displays the new string. The sample run is the same as in Programming Exercise 6.46.

**7.37 (Count occurrence of each letter in a string) Write a function that counts the occurrence of each letter in the string using the following header:

void count(const char s[], int counts[])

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

**7.38 (Convert float to string) Write a function that converts a floating-point number to a C-String using the following header:

void ftoa(double f, char s[])

Write a test program that prompts the user to enter a floating-point number and displays each digit and the decimal point separated by a space. Here is a sample run:

```
Enter a number: 232.45 [Enter]
The number is 2 3 2 . 4 5
```

**7.39 (Business: check ISBN-13) Rewrite Programming Exercise 5.51 using a C-string rather than a string for storing the ISBN numbers. Write the following function that obtains the checksum from the first 12 digits:

int getChecksum(const char s[])

Your program should read the input as a C-string. The sample runs are the same as in Programming Exercise 5.51.