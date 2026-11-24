```
   number /= 10;
   }
   }
   return 0;
}
```

# Program 5.8 Output

```
Enter your number.
13579
9
7
5
3
1
```

# The do Statement

The two looping constructs discussed thus far in this chapter both test the conditions before the loop is executed. Therefore, the body of the loop might never be executed if the conditions are not satisfied. When developing programs, you sometimes want to have the test made at the end of the loop instead of at the beginning. Naturally, the Objective-C language provides a special language construct to handle such a situation, known as the do statement. The syntax of this statement is as follows:

```
do
   program statement
while ( expression );
```

Execution of the do statement proceeds as follows: program statement is executed first. Next, the expression inside the parentheses is evaluated. If the result of evaluating expression is true, the loop continues and program statement is again executed. As long as the evaluation of expression continues to be true, program statement is repeatedly executed. When the evaluation of the expression proves false, the loop is terminated and the next statement in the program is executed in the normal sequential manner.

The do statement is simply a transposition of the while statement, with the looping conditions placed at the end of the loop instead of at the beginning.

Program 5.8 used a while statement to reverse the digits of a number. Go back to that program and try to determine what would happen if the user had typed in the number 0 instead of 13579. The loop of the while statement would never have been executed, and nothing would have been displayed for output. If you were to use a do statement instead of a while statement, you would be assured that the program loop would be executed at least once, thus guaranteeing the display of at least one digit in all cases. Program 5.9 illustrates the use of the do statement.

# Program 5.9

Click here to view code image

```
// Program to reverse the digits of a number
```