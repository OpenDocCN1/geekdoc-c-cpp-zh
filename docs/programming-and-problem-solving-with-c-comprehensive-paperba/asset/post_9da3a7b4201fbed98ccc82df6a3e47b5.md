
Consider a sample data set:

| Reading Number | Actual Reading | Relative Reading |
|---|---|---|
| 1 | 86.0 | 0.0 |
| 2 | 86.5 | 0.5 |
| 3 | 88.0 | 2.0 |
| 4 | 83.5 | -2.5 |
| 5 | 88.3 | 2.3 |
| 6 | 89.6 | 3.6 |
| 7 | 80.1 | -5.9 |
| 8 | 84.0 | -2.0 |
| 9 | 86.7 | 0.7 |
| 10 | 79.3 | -6.7 |
| 11 | 74.0 | -12.0 |
| 12 | 73.5 | -12.5 |

The maximum reading for this data set was number 6 at 89.6 decibels. The lowest was reading 12 at 73.5 decibels.

“Scan the list” in our by-hand algorithm translates into a loop. Now that we understand the process, let’s design the looping algorithm using our checklist.

- 1. What is the condition that ends the loop? Because there are exactly 12 values in a set of readings, we use a counter to control the loop. When it exceeds 12, the loop exits.

- 2. How should the condition be initialized? The first value will be input before the loop is used because it is a special case—it is the value that is subtracted from all the other values to get their relative values. Also, its relative value is automatically 0.0. Thus the first iteration of the loop gets the second value, so the counter will start at 2.

- 3. How should the condition be updated? The counter should be incremented at the end of each iteration.

- 4. What is the process being repeated? The process reads a value, echo prints it, subtracts the first value from the new value, prints the result, and checks whether the new value should replace the current high or low value.

- 5. How should the process be initialized? The first number must be read in. Its relative value is automatically printed as 0.0. It is the initial high and low, and it is also saved as the base reading. The sequence number for both the high and low values will be set to 1 and their relative values will be 0.0.

- 6. How should the process be updated? In each iteration, a new current reading is input. If the current reading is greater than high, it replaces the current high. If the current reading is lower than the current low, then it becomes the new low. We must also save the reading number of the highest and lowest values, and their relative values.

- 7. What is the state of the program on exiting the loop? Twelve readings have been input and echo printed together with 12 relative values. The loop control variable equals 13. high contains the greatest value read, highNumber the number of that value, and highRelative the relative value for that reading. Low contains the lowest value, lowNumber holds the number of that reading, and lowRelative has the corresponding relative value.

## Problem-Solving Case Study

## ASSUMPTIONS: At least 12 real numbers will be input, and all will be within the proper range.

## Main Module

- Initialize process
- Initialize loop ending condition
- WHILE readingNumber <= 12 DO
- Update process
- Update ending condition
- Print high and low readings
- Close file

## Initialize Process

- Open input file
- IF not opened okay
- Write error message
- Return 1
- Print heading for output
- Get baseValue
- Print readingNumber 1, baseValue, relativeValue 0.0
- Set high to baseValue
- Set highNumber to 1
- Set highRelative to 0.0
- Set low to baseValue
- Set lowNumber to 1
- Set lowRelative to 0.0

## Initialize Loop Ending Condition

- Set readingNumber to 2

## Update Process

- Get current
- Set relative to current - baseValue
- Print readingNumber, current, relative
- Check for new high
- Check for new low

## Update Loop Ending Condition

Increment readingNumber

## Print High and Low Readings

- Print 'Highest reading number is ', highNumber
- Print 'Highest reading is ', high
- Print 'Highest relative value is ', highRelative
- Print 'Lowest reading number is ', lowNumber
- Print 'Lowest reading is ', low
- Print 'Lowest relative value is ', lowRelative

## Check for New High

```
IF current > high
    Set high to current
    Set highNumber to readingNumber
    Set highRelative to relative
```

## Check for New Low

```
IF current < low
    Set low to current
    Set lowNumber to readingNumber
    Set lowRelative to relative
```

## MODULE STRUCTURE CHART

![](img/072322c3be4443731901ac3fb2a79d1a_308_0.png)

## Problem-Solving Case Study

Here is the program:

```cpp
//************************************************************
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a
// base value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// highest reading and the lowest reading.
//************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
int main()
{
   // Declare variables
   float baseValue;        // First reading
   float current;          // Input during each iteration
   float relative;         // Current minus base value
   float high;             // Highest value input
   float highRelative;     // High minus base value
   float low;              // Lowest value input
   float lowRelative;      // Low minus base value
   int highNumber;         // Sequence number of high
   int lowNumber;          // Sequence number of low
   int readingNumber;      // Sequence number of current reading
   // Declare and open input file
   ifstream inData;        // Input file of readings
   inData.open("acoustic.dat");
   if ( !inData )          // Did input file open correctly?
   {   // no
      cout << "Can't open input file." << endl
           << "Terminate program" << endl;
      return 1;
   }
   // Initialize variables and output
   readingNumber = 1;
   relative = 0.0;
   cout << setw(14) << "Reading Number" << setw(15)
        << "Actual Reading" << setw(18) << "Relative Reading"
        << endl;
   inData >> baseValue;    // Input base value
   // Write first line of output
   cout << fixed << showpoint << setprecision(2) << setw(7)
   << readingNumber << setw(19) << baseValue << setw(15)
   << relative << endl;

   // Initialize process
   high = baseValue;
   highNumber = 1;
   highRelative = 0.0;
   low = baseValue;
   lowNumber = 1;
   lowRelative = 0.0;
   readingNumber = 2;
   // Initialize loop ending
   while (readingNumber <= 12)
   {
   inData >> current; // Input new reading
   relative = current - baseValue; // Calculate new relative
   cout << setw(7) << readingNumber << setw(19) << current
   << setw(19) << relative << endl;
   if (current > high) // Check for new high
   {
   high = current;
   highNumber = readingNumber;
   highRelative = relative;
   }
   if (current < low) // Check for new low
   {
   low = current;
   lowNumber = readingNumber;
   lowRelative = relative;
   }
   readingNumber++; // Increment reading number
   }

   // Print high and low readings
   cout << endl;
   cout << "Highest reading number is " << highNumber << endl;
   cout << "Highest reading is " << high << endl;
   cout << "Highest relative value is " << highRelative << endl;
   cout << endl;
   cout << "Lowest reading number is " << lowNumber << endl;
   cout << "Lowest reading is " << low << endl;
   cout << "Lowest relative value is " << lowRelative << endl;

   inData.close();
   return 0;
}
```

## Problem-Solving Case Study

Here is the output:

![](img/072322c3be4443731901ac3fb2a79d1a_311_0.png)

Now that you have written the program, you call the president of the consulting firm and fax her the results. After studying the results, she is silent for a moment. “Oh. Right. I’m sorry,” she says. “But I told you to keep track of the wrong value. We’re not interested in the lowest value, but in the lowest dip in the readings. You see, the last value is almost always the lowest because it’s the lowest tone, and we know that most rooms respond poorly to bass notes. There’s nothing we can do about that. But the lowest dip in the readings often occurs with a higher tone, and that’s usually a sign of a problem that we can fix. Can you change the program to output the lowest dip?” You confirm that a dip is a reading followed by a higher reading.

Now you have to figure out how to recognize a dip in the readings. You draw some graphs with random squiggles on them and pick out the lowest dips by hand. Then you make up some data sets that would generate the graphs. You find that a dip is usually a series of decreasing values followed by increasing values. But it can also just be a series of equal values followed by greater values. The bottom of a dip is merely the lowest value before values start increasing. You know how to keep track of a lowest value, but how do you tell if it is followed by a greater value?
