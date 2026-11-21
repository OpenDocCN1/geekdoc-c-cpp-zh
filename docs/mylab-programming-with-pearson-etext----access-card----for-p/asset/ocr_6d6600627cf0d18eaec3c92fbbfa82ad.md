```
a. if (0)
   cout << "0 is true";
   else
   cout << "0 is false";
   cout << endl;
b. if (1)
   cout << "1 is true";
   else
   cout << "1 is false";
   cout << endl;
c. if (-1)
   cout << "-1 is true";
   else
   cout << "-1 is false";
   cout << endl;
```

Note: This is an exercise only. This is not intended to illustrate programming style you should follow.

# Simple Loop Mechanisms

Most programs include some action that is repeated a number of times. For example, the program in Display 2.8 computes the gross pay for one worker. If the company employs 100 workers, then a more complete payroll program would repeat this calculation 100 times. A portion of a program that repeats a statement or group of statements is called a loop. The C++ language has a number of ways to create loops. One of these constructions is called a while statement or while loop. We will first illustrate its use with a short toy example and then do a more realistic example.

The program in Display 2.12 contains a simple while statement shown in color. The portion between the braces, { and }, is called the body of the while loop; it is the action that is repeated. The statements inside the braces are executed in order, then they are executed again, then again, and so forth until the while loop ends. In the first sample dialogue, the body is executed three times before the loop ends, so the program outputs He11o three times. Each repetition of the loop body is called an iteration of the loop, and so the first sample dialogue shows three iterations of the loop.

The meaning of a while statement is suggested by the English word while. The loop is repeated while the Boolean expression in the parentheses is satisfied. In Display 2.12 this means that the loop body is repeated as long as the value of the variable count_down is greater than 0. Let's consider the first sample dialogue and see how the while loop performs. The user types in 3 so the cin statement sets the value of count_down to 3. Thus, in this case, when the program reaches the while statement, it is certainly true that count_down is greater than 0, so the statements in the loop body are executed. Every time the loop body is repeated, the following two statements are executed: