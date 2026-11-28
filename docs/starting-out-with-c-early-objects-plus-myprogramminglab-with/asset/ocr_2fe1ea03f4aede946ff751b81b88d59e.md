The itoa function is similar to atoi, but it works in reverse. It converts a numeric integer into a string representation of the integer. The itoa function accepts three arguments: the integer value to be converted, a pointer to the location in memory where the string is to be stored, and a number that represents the base of the converted value. Here is an example:

```
const int SIZE = 15;
char numArray[SIZE];
itoa(1200, numArray, 10);
cout << numArray << endl;
```

This program segment converts the integer value 1200 to a string. The string is stored in the array numArray. The third argument, 10, means the number should be written in decimal, or base 10 notation. The output of the cout statement is

1200

WARNING! As always, C++ performs no array bounds checking. Make sure the array whose address is passed to itoa is large enough to hold the converted number, including the null terminator.

Now let's look at Program 12-10, which uses a string-to-number conversion function, atoi. It allows the user to enter a series of values, or the letters Q or q to quit. The average of the numbers is then calculated and displayed.

# Program 12-10

```
1 // This program demonstrates the strtcmp and atoi functions.
2 #include <iostream>
3 #include <cstring> // For strcmp
4 #include <cstdlib> // For atoi
5 using namespace std;
6
7 int main()
8 {
9 // Array used to read numbers in string form
10 const int LENGTH = 20;
11 char input[LENGTH];
12
13 int total = 0; // Running total
14 count = 0; // Number of numbers read
15 double average; // Average
16
17 // Read numbers and computer total of numbers
18 cout << "This program will average a series of numbers.\n";
19 cout << "Enter the first number or Q to quit: ";
20 cin.getline(input, LENGTH);
21 while((strcmp(input, "Q") != 0) && (strcmp(input, "q") != 0))
22 {
23 // Keep a running total
24 total += atoi(input);
25
26 // Keep track of how many numbers are entered
27 count++;
28
```