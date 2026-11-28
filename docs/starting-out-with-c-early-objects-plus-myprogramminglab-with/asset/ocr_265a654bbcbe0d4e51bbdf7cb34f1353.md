Let's look at Program 8-2 more carefully. In line 9, the hours array is defined using the named constant NUM_EMPLOYEES as the size declarator. This creates the hours array with six elements, hours[0] through hours[5]. In lines 16 and 17 a for loop is used to input a value into each array location. Notice that count, the loop control variable, is also used as the subscript for the hours array. Each time the loop iterates, count will have a different value, so a different array element will be accessed.

Because the for loop initializes count to 0, the first time the loop iterates, the user input value is read into hours[0]. The next time the loop iterates, count equals 1, so this time the user input value is read into hours[1]. This continues until, on the last iteration, count equals 5, and the final user input value is read into hours[5]. The for loop test condition is written so that when count reaches NUM_EMPLOYEES, which equals 6, the loop will stop.

The program's second for loop appears in lines 22 and 23. It works in a similar fashion, except that this loop is using cout to display each array element's value rather than cin to read a value into each array element. In line 22 the count variable is re-initialized to 0, so the first time the loop iterates, the value stored in hours[0] is displayed. The next time the loop iterates, count equals 1, so this time the value stored in hours[1] is displayed. This continues until, on the final iteration, count equals 5 and the value stored in hours[5] is displayed.

# Reading Data from a File into an Array

Sometimes you will need to read data from a file and store it in an array. The process is straightforward. Simply open the file and use a loop to read each item from the file, storing each item in an array element. The loop should iterate until either the array is filled or the end of the file is reached. Program 8-3 modifies Program 8-2 to read the data from a file.

# Program 8-3

```
// This program reads employee work hours from a file
// and stores them in an int array. It uses one loop
// to input the hours and another to display them.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 6; // Sets number of employees
   int hours[NUM_EMPLOYEES]; // Holds each employee's hours
   int count = 0; // Loop control variable counts
   // how many data items have been read in
   ifstream datafile; // Input file stream object

   // Open the data file.
   datafile.open("work.dat");
   if (!datafile)
      cout << "Error opening data file\n";
```