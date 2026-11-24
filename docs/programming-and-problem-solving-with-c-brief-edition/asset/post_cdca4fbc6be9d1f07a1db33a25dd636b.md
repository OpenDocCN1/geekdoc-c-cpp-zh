
## Count-Controlled Loops

A count-controlled loop uses a variable we call the _loop control variable_ in the loop test. Before we enter a count-controlled loop, we have to _initialize_ (set the initial value of) the loop control variable and then test it. Then, as part of each iteration of the loop, we must _increment_ (increase by 1) the loop control variable. Here's an example of a program that repeatedly outputs "Hello!" on the screen:

```
// This program demonstrates a count-controlled loop
#include <iostream>
using namespace std;
int main()
{
   int loopCount; // Loop control variable
   loopCount = 1; // Initialization
   while (loopCount <= 10) // Test
   {
      cout << "Hello!" << endl;
      loopCount = loopCount + 1; // Incrementation
   }
   return 0;
}
```

In the Hello program, loopCount is the loop control variable. It is set to 1 before loop entry. The While statement tests the expression

```
loopCount <= 10
```

and executes the loop body as long as the expression is true. Inside the loop body, the main action we want to be repeated is the output statement. The last statement in the loop body increments loopCount by adding 1 to it.

Notice the form of the statement in which we increment the loop control variable:

```
variable = variable + 1;
```

This statement adds 1 to the current value of the variable, and the result replaces the old value. Variables that are used this way are called _counters_. In the Hello program, loopCount is incremented with each iteration of the loop—we use it to count the iterations. The loop control variable of a count-controlled loop is always a counter.

Of course, we've encountered another way of incrementing a variable in C++. The incrementation operator (++) increments the variable that is its operand. The statement

```
loopCount++;
```

has precisely the same effect as the assignment statement

```
loopCount = loopCount + 1;
```

From here on, we typically use the ++ operator, as do most C++ programmers.

When designing loops, it is the programmer's responsibility to see that the condition to be tested is set correctly (initialized) before the While statement begins. The programmer also must make sure that the condition changes within the loop so that it eventually becomes false; otherwise, the loop is never exited.

```
loopCount = 1;
while (loopCount <= 10)
{
    .
    .
    .
    loopCount++;
}
```

A loop that never exits is called an infinite loop because, in theory, the loop executes forever. In the preceding code, omitting the incrementation of loopCount at the bottom of the loop leads to an infinite loop; the While expression is always true because the value of loopCount is forever 1. If your program goes on running for much longer than you expected, chances are that you've created an infinite loop. You may have to issue an operating system command to stop the program.

How many times does the loop in our Hello program execute—9 or 10? To answer this question, we have to look at the initial value of the loop control variable and then at the test to see what its final value is. Here we've initialized loopCount to 1, and the test indicates that the loop body is executed for each value of loopCount up through 10. If loopCount starts at 1 and runs up to 10, the loop body is executed 10 times. If we want the loop to execute 11 times, we have to either initialize loopCount to 0 or change the test to

```
loopCount <= 11
```

Remember the program we developed in Chapter 2 that prints a chessboard? Here is the algorithm:

- Repeat four times
- Output five whiteRows
- Output five blackRows

Because we didn't know how to write loops then, we had to repeat the code four times. Here is the revised program with the code written using a loop:

```
//********************************************************
// This program prints a chessboard pattern that is built up from
// basic strings of white and black characters.
//********************************************************
#include <iostream>
#include <string>
using namespace std;

const string BLACK = "*********"; // Define a line of a black square
const string WHITE = "         "; // Define a line of a white square

int main ()
{
   string whiteRow; // A row beginning with a white square
   string blackRow; // A row beginning with a black square
   int loopCount = 0; // A loop counter initialized to zero

   // Create a white-black row by concatenating the basic strings
   whiteRow = WHITE + BLACK + WHITE + BLACK +
              WHITE + BLACK + WHITE + BLACK;
   // Create a black-white row by concatenating the basic strings
   blackRow = BLACK + WHITE + BLACK + WHITE +
              BLACK + WHITE + BLACK + WHITE;

   while (loopCount < 4)
   {
      // Print four counts of white-black/black-white
      { // Print five white-black rows
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
         cout << whiteRow << endl;
      } // Print five black-white rows
      { // Print five black-white rows
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
         cout << blackRow << endl;
      } loopCount++;
   }

   return 0;
}
```

## Event-Controlled Loops

Several kinds of event-controlled loops exist: sentinel controlled, end-of-file controlled, and flag controlled. In all of these loops, the termination condition depends on some event occurring while the loop body is executing.

### Sentinel-Controlled Loops

Loops are often used to read in and process long lists of data. Each time the loop body is executed, a new piece of data is read and processed. Often a special data value, called a sentinel or trailer value, is used to signal the program that no more data remains to be processed. Looping continues as long as the data value read is not the sentinel; the loop stops when the program recognizes the sentinel. In other words, reading the sentinel value is the event that controls the looping process.

A sentinel value must be something that never shows up in the normal input to a program. For example, if a program reads calendar dates, we could use February 31 as a sentinel value:

```
// This code is incorrect:

while ( !(month == 2 && day == 31) )
{
    cin >> month >> day; // Get a date
    : // Process it
}
```

There is a problem in the loop in this example. The values of month and day are not defined before the first pass through the loop. Somehow we have to initialize these variables. We could assign them arbitrary values, but then we would run the risk that the first values input are the sentinel values, which would then be processed as data. Also, it's inefficient to initialize variables with values that are never used.

We can solve this problem by reading the first set of data values before entering the loop. This practice is called a priming read. (The idea is similar to priming a pump by pouring a bucket of water into the mechanism before starting it.) Let's add the priming read to the loop:

```
// This is still incorrect:

cin >> month >> day; // Get a date--priming read
while ( !(month == 2 && day == 31) ) // Get a date
{
    cin >> month >> day; // Get a date
    : // Process it
}
```

With the priming read, if the first values are the sentinel values, then the loop correctly does not process them. We've solved one problem, but now there is a problem when the first values input are valid data. The first thing the program does inside the loop is to get a date, thereby destroying the values obtained by the priming read. Thus the first date in the data list is never processed. Given the priming read, the first thing that the loop body should do is process the data that's already been read. But at what point do we then read the next data set? We do this last in the loop. In this way, the While condition is applied to the next data set before it gets processed. Here's how it looks:

```
// This version is correct:

cin >> month >> day; // Get a date--priming read
while ( !(month == 2 && day == 31) )
{
    : // Process it
    cin >> month >> day; // Get the next date
}
```

This segment works correctly. The first data set is read in; if it is not the sentinel, it gets processed. At the end of the loop, the next data set is read in, and we go back to the beginning of the loop. If the new data set is not the sentinel, it gets processed just like the first. When
