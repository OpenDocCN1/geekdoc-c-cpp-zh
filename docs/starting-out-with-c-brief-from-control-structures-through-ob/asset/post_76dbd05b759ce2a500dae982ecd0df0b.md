
10.10 When complete, the following program skeleton will search for the string “Windy” in the array place. If place contains “Windy” the program will display the message “Windy found.” Otherwise it will display “Windy not found.”

```
#include <iostream>
// include any other necessary header files
using namespace std;

int main()
{
   char place[] = "The Windy City";
   // Complete the program. It should search the array place
   // for the string “Windy” and display the message “Windy
   // found” if it finds the string. Otherwise, it should
   // display the message “Windy not found.”

   return 0;
}
```

## 10.5 String/Numeric Conversion Functions

**CONCEPT:** The C++ library provides functions for converting a string representation of a number to a numeric data type and vice versa. These functions require the `cstdlib` header file to be included.

There is a great difference between a number that is stored as a string and one stored as a numeric value. The string “26792” isn’t actually a number, but a series of ASCII codes representing the individual digits of the number. It uses six bytes of memory (including the null terminator). Because it isn’t an actual number, it’s not possible to perform mathematical operations with it, unless it is first converted to a numeric value.

Several functions exist in the C++ library for converting string representations of numbers into numeric values, and vice versa. Table 10-4 shows some of these. Note that all of these functions require the `cstdlib` header file.

| Function | Description |
| :--- | :--- |
| atoi | Accepts a C-string as an argument. The function converts the C-string to an integer and returns that value. Example Usage: num = atoi("4569"); |
| atol | Accepts a C-string as an argument. The function converts the C-string to a long integer and returns that value. Example Usage: lnum = atol("500000"); |
| atof | Accepts a C-string as an argument. The function converts the C-string to a double and returns that value. Example Usage: fnum = atof("3.14159"); |
| itoa | Converts an integer to a C-string.* The first argument, value, is the integer. The result will be stored at the location pointed to by the second argument, string. The third argument, base, is an integer. It specifies the numbering system that the converted integer should be expressed in (8 = octal, 10 = decimal, 16 = hexadecimal, etc.). Example Usage: itoa(value, string, base); |

*The `itoa` function is not supported by all compilers.

## The atoi Function

The atoi function converts a string to an integer. It accepts a C-string argument and returns the converted integer value. Here is an example of how to use it:

```
int num;
num = atoi("1000");
```

In these statements, atoi converts the string "1000" into the integer 1000. Once the variable num is assigned this value, it can be used in mathematical operations or any task requiring a numeric value.

## The atol Function

The atol function works just like atoi, except the return value is a long integer. Here is an example:

```
long bigNum;
bigNum = atol("5000000");
```

## The atof Function

The atof function accepts a C-string argument and converts it to a double. The numeric double value is returned, as shown here:

```
double num;
num = atof("12.67");
```

Although the atof function returns a double, you can still use it to convert a C-string to a float. For example, look at the following code.

```
float x;
x = atof("3.4");
```

The atof function converts the string "3.4" to the double value 3.4. Because 3.4 is within the range of a float, it can be stored in a float variable without the loss of data.

> NOTE: If a string that cannot be converted to a numeric value is passed to any of these functions, the function's behavior is undefined by C++. Many compilers, however, will perform the conversion process until an invalid character is encountered. For example, atoi("123x5") might return the integer 123. It is possible that these functions will return 0 if they cannot successfully convert their argument.

## The itoa Function

The itoa function is similar to atoi, but it works in reverse. It converts a numeric integer into a string representation of the integer. The itoa function accepts three arguments: the integer value to be converted, a pointer to the location in memory where the string is to be stored, and a number that represents the base of the converted value. Here is an example:

```
char numArray[10];
itoa(1200, numArray, 10);
cout << numArray << endl;
```

This program segment converts the integer value 1200 to a string. The string is stored in the array numArray. The third argument, 10, means the number should be written in decimal, or base 10 notation. The output of the cout statement is

1200

> WARNING! As always, C++ performs no array bounds checking. Make sure the array whose address is passed to atoi is large enough to hold the converted number, including the null terminator.

Now let's look at Program 10-7, which uses a string-to-number conversion function, atoi. It allows the user to enter a series of values, or the letters q or Q to quit. The average of the numbers is then calculated and displayed.

## Program 10-7

```
// This program demonstrates the atoi function.
#include <iostream>
#include <cctype> // For tolower
#include <cstring> // For strcmp
#include <cstdlib> // For atol
using namespace std;
int main()
{
   const int SIZE = 20; // Array size
   char input[SIZE]; // To hold user input
   int total = 0; // Accumulator
   int count = 0; // Loop counter
   double average; // To hold the average of numbers
   // Get the first number.
   cout << "This program will average a series of numbers.\n";
   cout << "Enter the first number or Q to quit: ";
   cin.getline(input, SIZE);
   // Process the number and subsequent numbers.
   while (tolower(input[0]) != 'q')
   {
      total += atoi(input); // Keep a running total
      count++; // Count the numbers entered
      // Get the next number.
      cout << "Enter the next number or Q to quit: ";
      cin.getline(input, SIZE);
   }
   // If any numbers were entered, display their average.
   if (count != 0)
   {
      average = static_cast<double>(total) / count;
      cout << "Average: " << average << endl;
   }
   return 0;
}
```

## Program Output with Example Input Shown in Bold

This program will average a series of numbers.

Enter the first number or Q to quit: 74 [Enter]

Enter the next number or Q to quit: 98 [Enter]

Enter the next number or Q to quit: 23 [Enter]

Enter the next number or Q to quit: 54 [Enter]

Enter the next number or Q to quit: Q [Enter]

Average: 62.25

In line 22, the following while statement uses the tolower function to determine whether the first character entered by the user is “q” or “Q”.

```
while (tolower(input[0]) != 'q')
```

If the user hasn’t entered ‘Q’ or ‘q’ the loop performs an iteration. The following statement, in line 24, uses atoi to convert the string in input to an integer and adds its value to total:

```
total += atoi(input); // Keep a running total
```

The counter is updated in line 25 and then the user is asked for the next number. When all the numbers are entered, the user terminates the loop by entering ‘q’ or ‘Q’. If one or more numbers are entered, their average is displayed.

The string-to-numeric conversion functions can also help with a common input problem. Recall from Chapter 3 that using cin >> and then calling cin.get causes problems because the >> operator leaves the newline character in the keyboard buffer. When the cin.get function executes, the first character it sees in the keyboard buffer is the newline character, so it reads no further.

The same problem exists when a program uses cin >> and then calls cin.getline to read a line of input. For example, look at the following code. (Assume idNumber is an int and name is a char array.)

```
1 // Get the user's ID number.
2
3 cout << "What is your ID number? ";
4 cin >> idNumber;
5
6 // Get the user's name.
7 cout << "What is your name? ";
8 cin.getline(name, NAME_SIZE);
```

Let’s say the user enters 25 and presses Enter when the cin >> statement in line 3 executes. The value 25 will be stored in idNumber, and the newline character will be left in the keyboard buffer. When the cin.getline function is called in line 7, the first character it sees in the keyboard buffer is the newline character, so it reads no further. It will appear that the statement in line 7 was skipped.

One work-around that we have used in this book is to call cin.ignore to skip over the newline character just before calling cin.getline. Another approach is to use
