
## Problem Solving Case Study

### Check for New Low

If current > preceding
If preceding < low
Set low to preceding
Set lowNumber to readingNumber - 1
Set lowRelative to precedingRelative

Here's the new version of the program:

```cpp
// Acoustic program
//
// Acoustic program
// This program inputs 12 sound-level readings, taken in a room
// at different frequencies. The first reading is used as a base
// value. For each reading, a value relative to the base is
// calculated and printed. The program ends by printing the
// lowest dip in the readings, where a dip is defined as a reading
// followed by a higher reading
//****************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
int main()
{
// Declare variables
float baseValue; // First reading
float preceding; // Reading preceding current
float precedingRelative; // Relative preceding current
float current; // Input during each iteration
float relative; // Current relative base value
float high; // Highest value input
float highRelative; // High minus base value
float low; // Lowest dip in the readings
float lowRelative; // Relative value of low
int highNumber; // Sequence number of high
int lowNumber; // Sequence number of lowest dip
int readingNumber; // Sequence number of current reading
// Declare and open input file
ifstream inData; // Input file of readings
inData.open("acoustic.dat");

if ( !inData )        // Did input file open correctly?
{
    // no
    cout << "Can't open input file." << endl;
    return 1;         // Terminate program
}

// Initialize variables and output
cout << setw(14) << "Reading Number" << setw(15)
     << "Actual Reading" << setw(18) << "Relative Reading"
     << endl;

inData >> baseValue;
preceding = baseValue;
precedingRelative = 0.0;
highNumber = 1;
lowNumber = 1;
high = baseValue;
low = baseValue;
highRelative = 0.0;
lowRelative = 0.0;
readingNumber = 1;
relative = 0.0;

// Write first line of output
cout << fixed << showpoint << setprecision(2) << setw(7)
     << readingNumber << setw(19)
     << baseValue << setw(15) << relative << endl;

readingNumber = 2;          // Initialize loop end
while (readingNumber <= 12)
{
    inData >> current;      // Input new reading
    relative = baseValue;   // Calculate new relative
    cout << setw(7) << readingNumber << setw(19)
         << setw(15) << relative << endl;

    if (current > high)     // Check for new high
    {
        high = current;
        highNumber = readingNumber;
        highRelative = relative;
    }

    if (current > preceding)  // Check for new low
    {
        if (preceding < low)
        {
            low = preceding;
            lowNumber = readingNumber - 1;
            lowRelative = precedingRelative;
        }
    }
    preceding = current;
    precedingRelative = relative;
    readingNumber++;
}

// Print high and low readings
cout << endl;
cout << "Highest reading number is " << highNumber << endl;
cout << "Highest reading is " << high << endl;
cout << "Highest relative value is " << highRelative
<< endl;
cout << endl;

cout << "Lowest dip is number " << lowNumber << endl;
cout << "Lowest dip reading is " << low << endl;
cout << "Lowest relative dip is " << lowRelative << endl;

inData.close();
return 0;
}
```

Here is the output:

| Reading Number | Actual Reading | Relative Reading |
|---|---|---|
| 1 | 86.00 | 0.00 |
| 2 | 86.50 | 0.50 |
| 3 | 88.00 | 2.00 |
| 4 | 83.50 | -2.50 |
| 5 | 88.30 | 2.30 |
| 6 | 89.60 | 3.60 |
| 7 | 84.10 | -5.90 |
| 8 | 84.10 | -5.90 |
| 9 | 86.70 | 0.70 |
| 10 | 79.30 | -6.70 |
| 11 | 74.00 | -12.00 |
| 12 | 73.50 | -12.50 |

Highest reading number is 6
Highest reading is 89.60
Highest relative value is 3.60

Lowest dip is number 7
Lowest dip reading is 80.10
Lowest relative dip is -5.90

## Loop-Testing Strategy

Even if a loop has been properly designed and verified, it is still important to test it rigorously: The chance of an error creeping in during the implementation phase is always present. Because loops allow us to input many data sets in one run, and because each iteration may be affected by preceding ones, the test data for a looping program is usually more extensive than that for a program with just sequential or branching statements. To test a loop thoroughly, we must check for the proper execution of both a single iteration and multiple iterations.

Remember that a loop has seven parts (corresponding to the seven questions in our checklist). A test strategy must test each part. Although all seven parts aren't implemented separately in every loop, the checklist reminds us that some loop operations serve multiple purposes, each of which should be tested. For example, the incrementing statement in a counter-controlled loop may be updating both the process and the ending condition, so it's important to verify that it performs both actions properly with respect to the rest of the loop.

To test a loop, we try to devise data sets that could cause the variables to go out of range or leave the files in improper states that violate either the loop postcondition (an assertion that must be true immediately after loop exit) or the postcondition of the module containing the loop.

It's also good practice to test a loop for four special cases: (1) when the loop is skipped entirely, (2) when the loop body is executed just once, (3) when the loop executes some normal number of times, and (4) when the loop fails to exit.

Statements following a loop often depend on its processing. If a loop can be skipped, those statements may not execute correctly. It's possible to execute a single iteration of a loop, the results can show whether the body performs correctly in the absence of the effects of previous iterations; this strategy can be very helpful when you're trying to isolate the source of an error. Obviously, it's important to test a loop under normal conditions, with a wide variety of inputs. If possible, you should test the loop with real data in addition to mock data sets. Count-controlled loops should be tested to confirm they execute exactly the right number of times. Finally, if there is any chance that a loop might never exit, your test data should try to make that happen.

Testing a program can be as challenging as writing it. To test a program, you need to step back, take a fresh look at what you've written, and then attack it in every way possible to make it fail. This isn't always easy to do, but it's necessary if your programs are going to be reliable. (A reliable program is one that works consistently and without errors regardless of whether the input data is valid or invalid.)

### Test Plans Involving Loops

In Chapter 5, we introduced formal test plans and discussed the testing of branches. Those guidelines still apply to programs with loops, but here we provide some additional guidelines that are specific to loops.

Unfortunately, when a loop is embedded in a larger program, it may be difficult to control and observe the conditions under which the loop executes using test data and output alone. In some cases we must use indirect tests. For example, if a loop reads floating-point values from a file and prints their average without echo printing those values, you cannot tell directly that the loop processes all the data—if the data values in the file are all the same, then the average appears correct as long as even one of them is processed. You must construct the input file so that the average is a unique value that can be arrived at only by processing all the data.

To simplify our testing of such loops, we would like to observe the values of the variables associated with the loop at the start of each iteration. How can we observe the values of variables while a program is running? Two common techniques are to use the system's debugger program and to include extra output statements designed solely for debugging purposes. We discuss these techniques in the "Testing and Debugging Hints" section.

Now let's look at some test cases that are specific to the different types of loops that we've seen in this chapter.

### Count-Controlled Loops

When a loop is count controlled, you should include a test case that specifies the output for all the iterations. It may help to add an extra column to the test plan that lists the iteration number. If the loop reads data and outputs a result, then each input value should produce a different output to make it easier to spot errors. For example, in a loop that is supposed to read and print 100 data values, it is easy to tell that the loop executes the correct number of iterations when the values are 1, 2, 3, ..., 100 than when they are all the same.

If the program inputs the iteration count for the loop, you need to test the cases in which an invalid count, such as a negative number, is input (an error message should be output and the loop should be skipped), a count of 0 is input (the loop should be skipped), a count of 1 is input (the loop should execute once), and some typical number of iterations is input (the loop should execute the specified number of times).

### Event-Controlled Loops

In an event-controlled loop, you should test the situation in which the event occurs before the loop, in the first iteration, and in a typical number of iterations. For example, if the event is that EOF occurs, then try test data consisting of an empty file, a file with one data set, and another file with several data sets. If your testing involves reading from test files, you should attach printed copies of the files to the test plan and identify each in some way so that the plan can refer to them. It also helps to identify where each iteration begins in the Input and Expected Output columns of the test plan.

When the event is output of a sentinel value, you need the following test cases: The sentinel is the only data set, the sentinel follows one data set, and the sentinel follows a typical number of data sets. Given that sentinel-controlled loops involve a priming read, it is especially important to verify that the first and last data sets are processed properly.

### Testing and Debugging Hints

- Plan your test data carefully to test all sections of a program.
- Beware of infinite loops, in which the expression in the While statement never becomes false. The symptom: The program doesn't stop. If you are on a system that monitors the execution time of a program, you may see a message such as "TIME LIMIT EXCEEDED."

If you have created an infinite loop, check your logic and the syntax of your loops. Be sure no semicolon appears immediately after the right parenthesis of the While condition:

```
while (Expression); // Wrong
Statement
```
