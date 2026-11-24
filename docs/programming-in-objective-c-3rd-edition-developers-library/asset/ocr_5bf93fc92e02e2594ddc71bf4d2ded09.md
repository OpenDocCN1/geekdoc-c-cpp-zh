```
for ( n = 1; n <= 200; n = n + 1 )
    triangularNumber += n;

NSLog (@"The 200th triangular number is %i", triangularNumber);

[pool drain];
return 0;
}
```

# Program 5.2 Output

The 200th triangular number is 20100

Some explanation is needed for Program 5.2. The method employed to calculate the 200th triangular number is really the same as that used to calculate the 8th triangular number in the previous program: The integers from 1 to 200 are summed.

The variable triangularNumber is set equal to 0 before the for statement is reached. In general, you need to initialize all variables to some value (just like your objects) before you use them in your program. As you’ll learn later, certain types of variables are given default initial values, but it’s safer not to rely on that and you should set them anyway.

The for statement enables you to avoid having to explicitly write each integer from 1 to 200. In a sense, this statement generates these numbers for you.

The general form of the for statement is as follows:

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

The three expressions enclosed within the parentheses—init_expression, loop_condition, and loop_expression—set up the environment for the program loop. The program statement that immediately follows (which is, of course, terminated by a semicolon) can be any valid Objective-C program statement and constitutes the body of the loop. This statement is executed as many times as specified by the parameters set up in the for statement.

The first component of the for statement, labeled init_expression, is used to set the initial values before the loop begins. In Program 5.2, this portion of the for statement is used to set the initial value of n to 1. As you can see, an assignment is a valid form of an expression.

The second component of the for statement specifies the condition(s) necessary for the loop to continue. In other words, looping continues as long as this condition is satisfied. Again referring to Program 5.2, the loop_condition of the for statement is specified by the following relational expression:

```
n <= 200
```

This expression can be read as “n less than or equal to 200.” The “less than or equal to” operator (which is the less than character [<] followed immediately by the equals sign [=]) is only one of several relational operators provided in the Objective-C