the loop rather than at the beginning. Naturally, the C language provides a special language construct to handle such a situation. This looping statement is known as the do statement. The syntax of this statement is as follows:

Click here to view code image

```
do
   program statement (or statements)
while ( loop_expression );
```

Execution of the do statement proceeds as follows: the program statement is executed first. Next, the loop_expression inside the parentheses is evaluated. If the result of evaluating the loop_expression is TRUE, the loop continues and the program statement is once again executed. As long as evaluation of the loop_expression continues to be TRUE, the program statement is repeatedly executed. When evaluation of the expression proves FALSE, the loop is terminated, and the next statement in the program is executed in the normal sequential manner.

The do statement is simply a transposition of the while statement, with the looping conditions placed at the end of the loop rather than at the beginning.

Remember that, unlike the for and while loops, the do statement guarantees that the body of the loop is executed at least once.

In Program 4.8, you used a while statement to reverse the digits of a number. Go back to that program and try to determine what would happen if you typed in the number 0 instead of 13579. The loop of the while statement would never be executed, and you would simply end up with a blank line in your display (as a result of the display of the newline character from the second printf() statement). If you use a do statement instead of a while statement, you are assured that the program loop executes at least once, thus guaranteeing the display of at least one digit in all cases. Program 4.9 shows this revised program.

# Program 4.9 Implementing a Revised Program to Reverse the Digits of a Number

Click here to view code image

```
// Program to reverse the digits of a number

#include <stdio.h>

int main ()
{
   int number, right_digit;

   printf ("Enter your number.\n");
```