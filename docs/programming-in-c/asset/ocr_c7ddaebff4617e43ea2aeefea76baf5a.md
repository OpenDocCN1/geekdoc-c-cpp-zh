Num = num % 10 will assign the remainder equal to 4 to num. Therefore, case 4 in the second switch will be true and four will be printed.

Assume you have expressed your desire to continue and enter 16.

Since num >= 20 will be false and switch (m) will be ignored, switch (num) will be executed. Case 16 matches the switch (16). Therefore, SIXTEEN will be printed. The correctness of the program can be checked for any number in the range of 0 to 99.

The expression associated with the switch can be of type char, since char can also be considered an integer. For instance, the switch statement can be of the form

```
char m ;
switch (m)
{
    case 'a' : s1 ;
    break ;
    case 'b' : s2 ;
    break ;
}
```

If m evaluates to 'a', s1 will be executed and if it is 'b', s2 will be executed. Remember! the label of case has to be a constant expression.

Other characters such as +, - etc. can be used as case labels since their integer values are known from ASCII table.

```
int op ;
switch (op)
{
    case '+' : s1 ; break ;
    case '/' : s2 ; break ;
}
```

Here, when op is + , s1 will be executed and when it is / , s2 will be executed.

You can try these by writing programs.

# break, continue, AND return

The keywords while, for and switch test the condition on top, while do ...while checks at the bottom for quitting the loop. The break statement helps immediate exit from any part of the loop as demonstrated with the switch statement. It can be used with any other loop construct or anywhere in the program. When the break statement is executed it goes to the bottom of the block. Recall that a block is a group of statements enclosed between an opening brace and the corresponding closing brace.

The continue statement is related to break. When continue is executed, it causes the next iteration of the corresponding loop, do ... while, or while loop to begin. Therefore, continue takes the program to the top of the block, whereas in the for loop it causes the next increment operation, followed by checking whether the condition is true or false in order to decide the next course of action. This is similar to skipping the current execution and continuing with the next operation after incrementing. The statement continue skips the rest of the statements in the loop for that iteration, whereas break terminates the loop.