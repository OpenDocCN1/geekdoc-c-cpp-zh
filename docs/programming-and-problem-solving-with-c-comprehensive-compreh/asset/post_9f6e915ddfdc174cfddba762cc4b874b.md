
## Event-Controlled Loops

Several kinds of event-controlled loops exist: sentinel controlled, end-of-file controlled, and flag controlled. In all of these loops, the termination condition depends on some event occurring while the loop body is executing.

### Sentinel-Controlled Loops

Loops are often used to read in and process long lists of data. Each time the loop body is executed, a new piece of data is read and processed. Often a special data value, called a *sentinel* or *trailer value*, is used to signal the program that no more data remains to be processed. Looping continues as long as the data value read is *not* the sentinel; the loop stops when the program recognizes the sentinel. In other words, reading the sentinel value is the event that controls the looping process.

A sentinel value must be something that never shows up in the normal input to a program. For example, if a program reads calendar dates, we could use February 31 as a sentinel value:

```
// This code is incorrect:
while ( !(month == 2 && day == 31) )
{
cin >> month >> day; // Get a date
} // Process it
```

There is a problem in the loop in this example. The values of **month** and **day** are not defined before the first pass through the loop. Somehow we have to initialize these variables. We could assign them arbitrary values, but then we would run the risk that the first values input are the sentinel values, which we would then be processed as data. Also, it's inefficient to initialize variables with values that are never used.

We can solve this problem by reading the first set of data values *before* entering the loop. This practice is called a *priming read*. (The idea is similar to priming a pump by pouring a bucket of water into the mechanism before starting it.) Let's add the priming read to the loop:

```
// This is still incorrect:
cin >> month >> day;
while ( !(month == 2 && day == 31) )
{
    cin >> month >> day;
    :
}
```

With the priming read, if the first values input are the sentinel values, then the loop correctly does not process them. We've solved one problem, but now there is a problem when the first values input are valid data. The first thing the program does inside the loop is to get a date, thereby destroying the values obtained by the priming read. Thus the first thing in the data list is never processed. Given the priming read, the _first_ thing that the loop body should do is process the data that's already been read. But at what point do we then read the next data set? We do this _last_ in the loop. In this way, the While condition is applied to the next data set before it gets processed. Here's how it looks:

```
// This version is correct:
cin >> month >> day;
while ( !(month == 2 && day == 31) )
{
    :
    cin >> month >> day;
}
```

This segment works correctly. The first data set is read in; if it is not the sentinel, it gets processed. At the end of the loop, the next data set is read in, and we go back to the beginning of the loop. If the new data set is not the sentinel, it gets processed just like the first. When the sentinel value is read, the While expression becomes **false** and the loop exits (_without_ processing the sentinel).

Often the problem dictates the value of the sentinel. For example, if the problem does not allow data values of 0, then the sentinel value should be 0. Sometimes a combination of values is invalid. The combination of February and 31 as a date is such a case. Sometimes a range of values (negative numbers, for example) is the sentinel.

When you process **char** data one line of input at a time, the newline character ('\n') often serves as the sentinel. Here's a program that reads and prints all of the characters from one line of an input file:

```
// EchoLine program
// This program reads and echoes the characters from one line
// of an input file.
//****************************************************************************
#include <iostream>
#include <fstream>    // For file I/O
using namespace std;
int main()
{
   char inChar;        // An input character
   ifstream inFile;    // Data file
   inFile.open("text.dat");  // Attempt to open input file
   if (!inFile)        // Was it opened?
   {
      cout << "Can't open the input file.";  // No--print message
      return 1;         // Terminate program
   }
   inFile.get(inChar); // Get first character
   while (inChar != '\n')
   {
      cout << inChar;   // Echo it
      inFile.get(inChar); // Get next character
   }
   cout << endl;
   return 0;
}
```

Notice that for this particular task we use the **get** function, not the >> operator, to input a character. Recall that the >> operator skips whitespace characters— including blanks and newlines—to find the next data value in the input stream. In this program, we want to input **every** character, even a blank and especially the newline character.

What if there aren't any invalid data values that you can use as a sentinel? Then you may have to input an extra value in each iteration, a value whose only purpose is to signal the end of the data. For example, the second value on each line of the following data set is used to indicate whether more data is present. When the sentinel value is 0, there is no more data; when it is 1, there is more data.

| Data Values | Sentinel Values |
| :--- | :--- |
| 10 | 1 |
| 0 | 1 |
| -5 | 1 |
| 8 | 1 |
| -1 | 1 |
| 47 | 0 |

It's extremely rare to encounter a problem that needs to be solved with this technique. Most programs input multiple data values in each iteration. As a program's input becomes more complex, the more likely it is that some combination of values will be invalid. (That also implies we need to be more careful to check that the input is correct!)

What happens if you forget to enter the sentinel value? In an interactive program, the loop executes again, prompting for input. At that point, you can enter the sentinel value. If the input to the program comes from a file, once all the data has been read, the loop body is executed again. However, there isn't any data left—because the computer has reached the end of the file—so the file stream enters the fail state. In the next section, we describe a way to use the end-of-file situation as an alternative to using a sentinel.

Before we move on, we should mention an issue that is related not to the design of loops but rather to C++ language usage. In Chapter 5, we talked about the common mistake of using the assignment operator (=) instead of the relational operator (==) in an if condition. This same mistake can happen when you write While statements. See what happens when we use the wrong operator in the previous example:

```
cin >> dataValue >> sentinel;
while (sentinel = 1)    // Whoops
{
:
cin >> dataValue >> sentinel;
}
```

This mistake creates an infinite loop. The While expression is now an assignment expression, not a relational expression. The expression's value is 1 (interpreted in the loop test as true because it's nonzero), and its side effect is to store the value 1 into sentinel, replacing the value that was just input into the variable. Because the While expression is always true, the loop never stops.

## End-of-File-Controlled Loops

You have already learned that an input stream (such as cin or an input file stream) goes into the fail state (1) if it encounters unacceptable input data, (2) if the program tries to open a nonexistent input file, or (3) if the program tries to read past the end of an input file. Let’s look at the third of these three possibilities.

After a program has read the last piece of data from an input file, the computer is at the end of the file (EOF, for short). At this moment, the stream state is in a successful state. But if we try to input even one more data value, the stream goes into the fail state. We can use this fact to our advantage: To write a loop that inputs an unknown number of data items, we can use the failure of the input stream as a form of sentinel.

In Chapter 5, we described how to test the state of an I/O stream. In a logical expression, we use the name of the stream as though it were a Boolean variable:
if (inFile)

In such a test, the result is **true** if the most recent I/O operation succeeded, or **false** if it failed. In a While statement, testing the state of a stream works in the same way. Suppose we have a data file containing integer values. If **inData** is the name of the file stream in our program, here’s a loop that reads and echoes all of the data values in the file:

```
inData >> intVal;        // Get first value
while (inData)           // While the input succeeded .
{
    cout << intVal << endl; // Echo it
    inData >> intVal;       // Get next value
}
```

Let’s trace this code, assuming the file contains three values: 10, 20, and 30. The priming read inputs the value 10. The While condition is **true** because the input succeeded, and the computer executes the loop body. First the body prints out the value 10, and then it inputs the second data value, 20. Looping back to the loop test, the expression **inData** is **true** because the input succeeded. The body executes again, printing the value 20 and reading the value 30 from the file. Looping back to the test, the expression is **true**. Even though we are at the end of the file, the stream state is still okay—the previous input operation succeeded. The body executes a third time, printing the value 30 and executing the input statement. This time, the input statement fails because we’re trying to read beyond the end of the file. The stream **inData** enters the fail state. Looping back to the loop test, the value of the expression is **false** and we exit the loop.
When we write EOF-controlled loops like the previous example, we expect
