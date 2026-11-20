
```
cout << endl;
```

In (a), the `while` loop produces nothing, the statement never executes. In (b), the `do...while` loop outputs the number 11 and also changes the value of `i` to 16. This is expected because in a `do...while`, the statement must *always* execute at least once.

A `do...while` loop can be used for input validation. Suppose that a program prompts a user to enter a test score, which must be greater than or equal to 0 and less than or equal to 50. If the user enters a score less than 0 or greater than 50, the user should be prompted to re-enter the score. The following `do...while` loop can be used to accomplish this objective:

```
int score;

do
{
    cout << "Enter a score between 0 and 50: ";
    cin >> score;
    cout << endl;
}
while (score < 0 || score > 50);
```

## EXAMPLE 5-20

### Divisibility Test by 3 and 9

Suppose that $m$ and $n$ are integers and $m$ is nonzero. Then $m$ is called a **divisor** of $n$ if $n = mI$ for some integer $I$; that is, when $m$ divides $n$, the remainder is 0.

Let $n = a_d 10^d + a_{d-1} 10^{d-1} + \dots + a_0$ be an integer. Let $s = a_d + a_{d-1} + \dots + a_1 + a_0$ be the sum of the digits of $n$. It is known that $n$ is divisible by 3 and 9 if $s$ is divisible by 3 and 9. In other words, an integer is divisible by 3 and 9 if and only if the sum of its digits is divisible by 3 and 9.

For example, suppose $n = 27193257$. Then $s = 2 + 7 + 1 + 9 + 3 + 2 + 5 + 7 = 36$. Because 36 is divisible by both 3 and 9, it follows that 27193257 is divisible by both 3 and 9.

Next, we write a program that determines whether a positive integer is divisible by 3 and 9 by first finding the sum of its digits and then checking whether the sum is divisible by 3 and 9.

To find the sum of the digits of a positive integer, we need to extract each digit of the number. Consider the number 951372. Note that $951372 \, \% \, 10 = 2$, which is the last digit of 951372. Also note that $951372 / 10 = 95137$; that is, when the number is divided by 10, it removes the last digit. Next, we repeat this process on the number 95137. Of course, we need to add the extracted digits.

Suppose that sum and num are int variables and the positive integer is stored in num. We thus have the following algorithm to find the sum of the digits:

```
sum = 0;
do
{
    sum = sum + num % 10; // extract the last digit and add it to sum
    num = num / 10;       // remove the last digit
} while (num > 0);
```

Using this algorithm, we can write the following program that uses a do...while loop to implement the preceding divisibility test algorithm.

```
//Program: Divisibility test by 3 and 9
#include <iostream>
using namespace std;
int main()
{
    int num, temp, sum;
    cout << "Enter a positive integer: ";
    cin >> num;
    cout << endl;
    temp = num;
    sum = 0;
    do
    {
        sum = sum + num % 10; //extract the last digit
        num = num / 10;       //remove the last digit
    }
    while (num > 0);
    cout << "The sum of the digits = " << sum << endl;
    if (sum % 9 == 0)
        cout << temp << " is divisible by 3 and 9" << endl;
    else if (sum % 3 == 0)
        cout << temp << " is divisible by 3, but not 9" << endl;
    else
        cout << temp << " is not divisible by 3 or 9" << endl;
}
```

### Sample Run 1

Enter a positive integer: 27193257

The sum of the digits = 36

27193257 is divisible by 3 and 9

### Sample Run 2

Enter a positive integer: 609321

The sum of the digits = 21

609321 is divisible by 3, but not 9

### Sample Run 3

Enter a positive integer: 161905102

The sum of the digits = 25

161905102 is not divisible by 3 or 9

## Choosing the Right Looping Structure

All three loops have their place in C++. If you know, or the program can determine in advance, the number of repetitions needed, the **for** loop is the correct choice. If you do not know, and the program cannot determine in advance the number of repetitions needed, and it could be 0, the **while** loop is the right choice. If you do not know, and the program cannot determine in advance the number of repetitions needed, and it is at least 1, the **do...while** loop is the right choice.

## break and continue Statements

The **break** statement, when executed in a **switch** structure, provides an immediate exit from the **switch** structure. Similarly, you can use the **break** statement in **while**, **for**, and **do...while** loops to immediately exit from the loop structure. The **break** statement is typically used for two purposes:

- To exit early from a loop.
- To skip the remainder of the **switch** structure.

After the **break** statement executes, the program continues to execute with the first statement after the structure. The use of a **break** statement in a loop can eliminate the use of certain (flag) variables. The following C++ code segment helps illustrate this idea. (Assume that all variables are properly declared.)

```
sum = 0;
isNegative = false;

cin >> num;

while (cin && !isNegative)
{
    if (num < 0) //if num is negative, terminate the loop
        //after this iteration
    {
        cout << "Negative number found in the data." << endl;
        isNegative = true;
    }
    else
    {
        sum = sum + num;
        cin >> num;
    }
}
```

This while loop is supposed to find the sum of a set of positive numbers. If the data set contains a negative number, the loop terminates with an appropriate error message. This while loop uses the flag variable isNegative to signal the presence of a negative number. The variable isNegative is initialized to false before the while loop. Before adding num to sum, a check is made to see if num is negative. If num is negative, an error message appears on the screen and isNegative is set to true. In the next iteration, when the expression in the while statement is evaluated, it evaluates to false because !isNegative is false. (Note that because isNegative is true, !isNegative is false.)

The following while loop is written without using the variable isNegative:

```
sum = 0;
cin >> num;

while (cin)
{
    if (num < 0) //if num is negative, terminate the loop
    {
        cout << "Negative number found in the data." << endl;
        break;
    }

    sum = sum + num;
    cin >> num;
}
```

In this form of the while loop, when a negative number is found, the expression in the if statement evaluates to true; after printing an appropriate message, the break statement terminates the loop. (After executing the break statement in a loop, the remaining statements in the loop are discarded.)

The `break` statement is an effective way to avoid extra variables to control a loop and produce an elegant code. However, `break` statements must be used very sparingly within a loop. An excessive use of these statements in a loop will produce spaghetti-code (loops with many exit conditions) that can be very hard to understand and manage. You should be extra careful in using `break` statements and ensure that the use of the `break` statements makes the code more readable and not less readable. If you're not sure, don't use `break` statements.

The `continue` statement is used in `while`, `for`, and `do...while` structures. When the `continue` statement is executed in a loop, it skips the remaining statements in the loop and proceeds with the next iteration of the loop. In a `while` and `do...while` structure, the `expression` (that is, the loop-continue test) is evaluated immediately after the `continue` statement. In a `for` structure, the `update statement` is executed after the `continue` statement, and then the loop `condition` (that is, the loop-continue test) executes.

If the previous program segment encounters a negative number, the `while` loop terminates. If you want to discard the negative number and read the next number rather than terminate the loop, replace the `break` statement with the `continue` statement, as shown in the following example:

```
sum = 0;
cin >> num;

while (cin)
{
    if (num < 0)
    {
        cout << "Negative number found in the data." << endl;
        cin >> num;
        continue;
    }

    sum = sum + num;
    cin >> num;
}
```

It was stated earlier that all three loops have their place in C++ and that one loop can often replace another. The execution of a `continue` statement, however, is where the `while` and `do...while` structures differ from the `for` structure. When the `continue` statement is executed in a `while` or a `do...while` loop, the update statement may not execute. In a `for` structure, the update statement `always` executes.
