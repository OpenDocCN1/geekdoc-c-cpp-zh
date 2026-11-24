
this approach. An initial value for the square root (guess) is calculated, goodEnough is set to false, and the loop continues recalculating guess until the absolute value of guess*guess is within 0.001 of the original value. Function fabs in <cmath> calculates the absolute value.

```
// ********
// This program calculates a square root using approximations.
// ********
#include <iostream>
#include <cmath>
using namespace std;

int main ()
{
  float square;
  float guess;
  cout << "Enter a floating-point value" << endl;
  cin >> square;
  guess = square / 4.0;
  bool goodEnough = false;
  while (!goodEnough)
  {
    guess = ((square / guess) + guess) / 2.0;
    cout << guess << endl;
    goodEnough = fabs(square - guess*guess) < 0.001;
  }
  cout << "The square root of " << square << " is " << guess
       << endl;
  return 0;
}
```

Here is the output from a sample run:

```
Enter a floating-point value
66.3
10.2875
8.36611
8.14547
8.14248
The square root of 66.3 is 8.14248
```

## Looping Subtasks

We have been looking at ways to use loops to affect the flow of control in programs. In fact, looping by itself does nothing. The loop body must perform a task for the loop to accomplish something. In this section, we look at three tasks—counting, summing, and keeping track of a previous value—that often are performed in loops.

### Counting

A common task in a loop is to keep track of the number of times the loop has been executed. For example, the following program fragment reads and counts input characters until it comes to a period. (inChar is of type char; count is of type int.) The loop in this example has a counter variable, but the loop is not a count-controlled loop because the variable is not being used as a loop control variable.

```
count = 0; // Initialize counter
cin.get(inChar); // Read the first character
while (inChar != '.')
{
    count++; // Increment counter
    cin.get(inChar); // Get the next character
}
```

The loop continues until a period is read. After the loop is finished, count contains one less than the number of characters read. That is, it counts the number of characters up to, but not including, the sentinel value (the period). Notice that if a period is the first character, the loop body is not entered and count contains 0, as it should. We use a priming read here because the loop is sentinel controlled.

### Iteration counter

A counter variable that is incremented with each iteration of a loop.

The counter variable in this example is called an iteration counter because its value equals the number of iterations through the loop.

According to our definition, the loop control variable of a count-controlled loop is an iteration counter. However, as you’ve just seen, not all iteration counters are loop control variables.

### Summing

Another common looping task is to sum a set of data values. Notice in the following example that the summing operation is written the same way, regardless of how the loop is controlled.

```
sum = 0; // Initialize the sum
count = 1;
while (count <= 10)
{
    cin >> number; // Input a value
    sum = sum + number; // Add the value to sum
    count++;
}
```

We initialize sum to 0 before the loop starts so that the first time the loop body executes, the statement

```
sum = sum + number;
```

adds the current value of sum (0) to number to produce the new value of sum. After the entire code fragment has executed, sum contains the total of the ten values read, count contains 11, and number contains the last value read.

In the preceding example, count is being incremented in each iteration. For each new value of count, there is a new value for number. Does this mean we could decrement count by 1 and inspect the previous value of number? No. Once a new value has been read into number, the previous value is gone forever—that is, unless we’ve saved it in another variable. We’ll see how to do so in the next section.

Let's look at another example. We want to count and sum the first ten odd numbers in a data set. We need to test each number to see if it is even or odd. (We can use the modulus operator to find out: If number % 2 equals 1, number is odd; otherwise, it's even.) If the input value is even, we do nothing. If it is odd, we increment the counter and add the value to our sum. We use a flag to control the loop because this is not a normal count-controlled loop. Here is a listing of the application and the output.

```
//************************************************************
// This program reads and sums odd numbers until 10 numbers
// have been read.
//************************************************************
#include <iostream>
using namespace std;

int main ()
{
   int count = 0; // Initialize event counter
   int sum = 0;   // Initialize sum
   bool lessThanTen = true;  // Initialize loop control flag
   int number;         // Used for reading
   cout << "Enter a data set that contains at least 10 odd numbers"
       << endl;
   while (lessThanTen)
   {
      cin >> number;    // Get the next value
      if (number % 2 == 1)  // Is the value odd?
      {
         count++;       // Yes--increment counter
         sum = sum + number; // Add value to sum
         lessThanTen = (count < 10); // Update loop control flag
      }
   }
   cout << "The sum of the first 10 odd numbers is " << sum
       << "." << endl;
   return 0;
}
```

Sample output:

![](img/2f70687b46b1c97cd2f65c31b526af4b_288_0.png)

In this example, there is no relationship between the value of the counter variable and the number of times the loop is executed. We could have written the While expression this way:

```
while (count < 10)
```

### Event counter

but this might mislead a reader into thinking that the loop is count controlled in the normal way. Instead, we control the loop with the flag lessThanTen to emphasize that count is incremented only when an odd number is read. The counter in this example is an event counter; it is initialized to 0 and incremented only when a certain event occurs. The counter in the previous example was an iteration counter; it was initialized to 1 and incremented during each iteration of the loop. Before we leave this example, we need to point out a shortcut we used in the code. Look at the following two statements:

```
int count = 0; // Initialize event counter
int sum = 0; // Initialize sum
```

We declared these two variables and initialized them in the same statement. This practice is quite legal. In fact, we used this shortcut once before in an earlier program. Did you notice it? In Chapter 3, we look at this construct a little more closely.

### Keeping Track of a Previous Value

Sometimes we want to remember the previous value of a variable. Suppose we want to write a program that counts the number of not-equal operators (!=) in a file that contains a C++ program. We can do so by simply counting the number of times an exclamation mark (!) followed by an equal sign (=) appears in the input. One way in which to accomplish this task is to read the input file one character at a time, keeping track of the two most recent characters—that is, the current value and the previous value. In each iteration of the loop, a new current value is read and the old current value becomes the previous value. When EOF is reached, the loop is finished. Here’s a program that counts not-equal operators in this way:

![](img/2f70687b46b1c97cd2f65c31b526af4b_289_0.png)

```
while (inFile)
{
   if (currChar == '=' &&  // Test for !=
       prevChar == '!')
           count++;        // Increment counter
   prevChar = currChar;    // Update previous value to current
   inFile.get(currChar);   // Get next value
}
cout << count << " != operators were found." << endl;
return 0;
}
```

File myfile.dat:

```
<= !!! ==' ]= | =!
```

Output:

![](img/2f70687b46b1c97cd2f65c31b526af4b_290_0.png)

Study this loop carefully, because it's going to come in handy. There are many problems in which you must keep track of the last value read in addition to the current value.

## SOFTWARE MAINTENANCE CASE STUDY: Making a Program General

MAINTENANCE TASK: In Chapter 5, we updated program Mortgage to read from the keyboard and take interest rates as either decimals or percentages. Several friends are currently using the program and one has asked if it could be modified to give the total amount of interest paid over the term of the loan. Now that you know about loops, you can enclose the program in a loop. A negative loan amount doesn't make any sense, so let's use a negative value to end the program.

You realize that what started out as a program to help your parents has turned into a general-purpose program to handle loans of many kinds. Rather than modify program Mortgage, you decide to create a new program called LoanPayments based on program Mortgage. The original functionality will remain, the total amount of interest over the period of the loan will be shown, and the user can continue entering values.

CHANGES: Because you worked on the program so recently, you do not need to study a listing. The following changes will be required:

- Change the name of the program and update its documentation.
- Update the prompt to say that a negative loan amount ends the program.
- Calculate the total amount of interest.
- Print the total amount of interest.
- Enclose the whole program within a loop.
