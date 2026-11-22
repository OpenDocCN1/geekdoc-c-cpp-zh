The segment of code finds the sum of the digits of a number collected by the variable n. Note that the cin >> n; has been used as the initialization expression. This is perfectly valid and it is executed only once in the beginning similar to the normal initialization expression. Also note the updation expression n /= 10; which is different from normal incrementation/decrementation. Since there are two statements to be executed repeatedly they are enclosed within the braces.

+   5. Consider the following for statement. It does not have any of the three components required for loop. (But the two semicolons are mandatory.)

```
for( ; )
```

This sets up an infinite loop.

+   6. Some programming circumstances, require time delay to be set up. The time-delay can be provided with the help of the following loop.

```
for(i=0; i<=10000; i++);
```

The loop is repeated 10000 times without performing anything thereby setting up a time delay. Note the presence of a semicolon after the loop, it indicates a null statement.

# 6.4 The do-while Loop

The do-while loop is another looping structure provided by C++, which is less frequently used when compared to while loop and for loop. Unlike while loop and for loop, this is a post-tested or exit-controlled looping structure. The syntax of the looping structure is as follows:

```
do
{
    statements;
}
while(test-expression);
```

As far as the syntax is concerned, it starts with the keyword do. The keyword is followed by a block of one or more statements, which are expected to be executed repeatedly, enclosed within a pair of braces. The set of statements form the body of the loop. The set of statements are then followed by another keyword while, which is then followed by a test-expression enclosed within a pair of parentheses. Note the presence of semicolon after the closing parenthesis of the test-expression.

Execution sequence effected by do-while loop is as follows. The statements in the body of the loop get executed once and then the control goes to the test-expression. The test-expression is evaluated. If it evaluates to true then, the body of the loop is re-entered. After the statements in the body of the loop get executed for the second time, the control goes back to the test-expression. Once again the test-expression is evaluated. If it evaluates to true, again the body of the loop gets executed. This is repeated as long as the test-expression evaluates to true. Once the test-expression evaluates to false, the loop is exited and the control goes to the first statement following the looping construct.

The execution sequence effected by do-while looping construct can best be grasped by the following flowchart segment: