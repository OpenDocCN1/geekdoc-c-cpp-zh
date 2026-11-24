sets up two index variables: i and j, which initialize to 0 and 100, respectively, before the loop begins. Each time after the body of the loop is executed, the value of i is incremented by 1 and the value of j is decremented by 10.

Just as you might need to include more than one expression in a particular field of the for statement, you also might need to omit one or more fields from the statement. You can do this simply by omitting the desired field and marking its place with a semicolon. The most common application for the omission of a field in the for statement occurs when no initial expression needs to be evaluated. You can simply leave the init_expression field blank in such a case, as long as you still include the semicolon:

```
for ( ; j <= 100; ++j )
{ ... }
```

This statement might be used if j were already set to some initial value before the loop was entered.

A for loop that has its looping_condition field omitted effectively sets up an infinite loop—that is, a loop that theoretically will be executed forever. Such a loop can be used as long as some other means is used to exit from the loop (such as executing a return, break, or goto statement, as discussed later in this book).

You can also define variables as part of your initial expression inside a for loop. This is done using the typical ways we’ve defined variables in the past. For example, the following can be used to set up a for loop with an integer variable counter both defined and initialized to the value 1, like so:

```
for ( int counter = 1; counter <= 5; ++counter )
```

The variable counter is known only throughout the execution of the for loop (it’s called a local variable) and cannot be accessed outside the loop. As another example, the following for loop defines two integer variables and sets their values accordingly:

```
for ( int n = 1, triangularNumber = 0; n <= 200; ++n )
triangularNumber += n;
```

A final loop variant, for performing what’s known as fast enumerations on collections of objects is described in detail in Chapter 15, “Numbers, Strings, and Collections.”

# # The while Statement

The while statement further extends the Objective-C language’s repertoire of looping capabilities. The syntax of this frequently used construct is as follows:

```
while ( expression )
program statement
```

The expression specified inside the parentheses is evaluated. If the result of the expression evaluation is TRUE, the program statement that immediately follows is executed. After execution of this statement (or statements, if enclosed in braces), expression