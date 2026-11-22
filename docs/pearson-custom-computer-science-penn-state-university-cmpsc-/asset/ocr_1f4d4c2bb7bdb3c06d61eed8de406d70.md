The counter is updated in line 25 and then the user is asked for the next number. When all the numbers are entered, the user terminates the loop by entering 'Q' or 'q'. If one or more numbers are entered, their average is displayed.

The string-to-numeric conversion functions can also help with a common input problem. Using cin >> and then calling cin.get causes problems because the >> operator leaves the newline character in the keyboard buffer. When the cin.get function executes, the first character it sees in the keyboard buffer is the newline character, so it reads no further.

The same problem exists when a program uses cin >> and then calls cin.getline to read a line of input. For example, look at the following code. (Assume idNumber is an int and name is a char array.)

```
// Get the user's ID number.
cout << "What is your ID number? ";
cin >> idNumber;
// Get the user's name.
cout << "What is your name? ";
cin.getline(name, NAME_SIZE);
```

Let's say the user enters 25 and presses Enter when the cin >> statement in line 3 executes. The value 25 will be stored in idNumber, and the newline character will be left in the keyboard buffer. When the cin.getline function is called in line 7, the first character it sees in the keyboard buffer is the newline character, so it reads no further. It will appear that the statement in line 7 was skipped.

One work-around that we have used in this text is to call cin.ignore to skip over the newline character just before calling cin.getline. Another approach is to use cin.getline to read all of a program's input, including numbers. When numeric input is needed, it is read into a char array as a string and then converted to the appropriate numeric data type. Because you aren't mixing cin >> with cin.getline, the problem of the remaining newline character doesn't exist. Program 11 shows an example.

# Program 11

```
// This program demonstrates how the getline function can
// be used for all of a program's input.
#include <iostream>
#include <cstdlib>
#include <iomanip>
using namespace std;

int main()
{
   const int INPUT_SIZE = 81;   // Size of input array
   const int NAME_SIZE = 30;    // Size of name array
   char input[INPUT_SIZE];      // To hold a line of input
   char name[NAME_SIZE];        // To hold a name
   int idNumber;                // To hold an ID number
   int age;                     // To hold an age
   double income;               // To hold income
   (program continues)
```