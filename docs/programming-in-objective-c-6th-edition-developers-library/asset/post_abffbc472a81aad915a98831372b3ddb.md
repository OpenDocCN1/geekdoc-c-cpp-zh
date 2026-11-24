
Click here to view code image

```
What triangular number do you want?
12
Triangular number 12 is 78
What triangular number do you want?
25
Triangular number 25 is 325
What triangular number do you want?
50
Triangular number 50 is 1275
What triangular number do you want?
75
Triangular number 75 is 2850
What triangular number do you want?
83
Triangular number 83 is 3486
```

The program consists of two levels of for statements. The outermost for statement is as follows:

Click here to view code image

```
for ( counter = 1; counter <= 5; ++counter )
```

This specifies that the program loop is to be executed precisely five times. The value of counter is initially set to 1 and is incremented by 1 until it is no longer less than or equal to 5 (in other words, until it reaches 6).

Unlike the previous program examples, the variable counter is not used anywhere else within the program. Its function is solely as a loop counter in the for statement. Nevertheless, because it is a variable, you must declare it in the program.

The program loop actually consists of all the remaining program statements, as indicated by the braces. You might be able to more easily comprehend the way this program operates if you conceptualize it as follows:

Click here to view code image

```
For 5 times
{
   Get the number from the user.
   Calculate the requested triangular number.
   Display the results.
}
```

The portion of the loop referred to in the preceding as Calculate the requested triangular number actually consists of setting the value of the variable triangularNumber to 0 plus the for loop that calculates the triangular number. Therefore, a for statement is actually contained within another for statement. This is perfectly valid in Objective-C, and nesting can continue even further to any desired level.

The proper use of indentation becomes even more critical when dealing with more sophisticated program constructs, such as nested for statements. At a quick glance, you can easily determine which statements are contained within each `for` statement.

## for Loop Variants

Before leaving this discussion of the `for` loop, we should mention some of the syntactic variations that are permitted in forming this loop. When writing a `for` loop, you might discover that you want to initialize more than one variable before the loop begins, or perhaps you want to evaluate more than one expression each time through the loop. You can include multiple expressions in any of the fields of the `for` loop, as long as you separate such expressions by commas. For example, in the `for` statement that begins

![](img/5c938370611bc26a999128688b854a97_96_0.png)

```
for ( i = 0, j = 0; i < 10; ++i )
...
```

the value of `i` is set to `0` and the value of `j` is set to `0` before the loop begins. The two expressions `i = 0` and `j = 0` are separated from each other by a comma, and both expressions are considered part of the `init_expression` field of the loop. As another example, the `for` loop that starts

![](img/5c938370611bc26a999128688b854a97_96_1.png)

```
for ( i = 0, j = 100; i < 10; ++i, j -= 10 )
...
```

sets up two index variables: `i` and `j`, which are initialized to `0` and `100`, respectively, before the loop begins. Each time after the body of the loop is executed, the value of `i` is incremented by `1` and the value of `j` is decremented by `10`.

Just as you might need to include more than one expression in a particular field of the `for` statement, you also might need to omit one or more fields from the statement. You can do this simply by omitting the desired field and marking its place with a semicolon. The most common application for the omission of a field in the `for` statement occurs when no initial expression needs to be evaluated. You can simply leave the `init_expression` field blank in such a case, as long as you still include the semicolon:

```
for ( ; j != 100; ++j )
...
```

This statement might be used if `j` were already set to some initial value before the loop was entered.

A `for` loop that has its `looping_condition` field omitted effectively sets up an infinite loop—that is, a loop that theoretically will be executed forever. Such a loop can be used as long as some other means is used to exit from the loop (such as executing a `return`, `break`, or `goto` statement, as discussed later in this book).

You can also define variables as part of your initial expression inside a `for` loop. This is done using the typical ways we’ve defined variables in the past. For example, the following can be used to set up a `for` loop with an integer variable counter both defined and initialized to the value `1`, like so:

![](img/5c938370611bc26a999128688b854a97_96_2.png)

```
for ( int counter = 1; counter <= 5; ++counter )
```

The variable `counter` is known only throughout the execution of the `for` loop (it’s called a `local` variable) and cannot be accessed outside the loop.

A final `for` loop variant, for performing what’s known as _fast enumerations_ on collections of objects is described in detail in Chapter 15, “Numbers, Strings, and Collections.”

## The while Statement

The `while` statement further extends the Objective-C language’s repertoire of looping capabilities. The syntax of this frequently used construct is as follows:

```
while ( expression )
    program statement
```

The _expression_ specified inside the parentheses is evaluated. If the result of the _expression_ evaluation is true, the _program statement_ that immediately follows is executed. After execution of this statement (or statements, if enclosed in braces), _expression_ is again evaluated. If the result of the evaluation is true, the _program statement_ is again executed. This process continues until _expression_ finally evaluates false, at which point the loop is terminated. Execution of the program then continues with the statement that follows _program statement_.

As an example of its use, the following program sets up a `while` loop, which merely counts from 1 to 5.

### Program 5.6

Click here to view code image

```
// This program introduces the while statement

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int count = 1;

        while ( count <= 5 ) {
            NSLog (@"%i", count);
            ++count;
        }
    }

    return 0;
}
```

### Program 5.6 Output

```
1
2
3
4
5
```

The program initially sets the value of `count` to 1; execution of the `while` loop then begins. Because the value of `count` is less than or equal to 5, the statement that immediately follows is executed. The braces define both the `NSLog` statement and the statement that increments `count` as the body of the `while` loop. From the output of the program, you can see that this loop is executed five times or until the value of `count` reaches 5.

You might have realized from this program that you could have readily accomplished the same task by using a `for` statement. In fact, a `for` statement can always be translated into an equivalent `while` statement, and vice versa. For example, the general `for` statement

Click here to view code image

```
for ( init_expression; loop_condition; loop_expression )
    program statement
```

can be equivalently expressed in the form of a `while` statement, like so:

```
init_expression;
while ( loop_condition )
{
    program statement
    loop_expression;
}
```

When you become familiar with the use of the `while` statement, you will gain a better feel for when it seems more logical to use a `while` statement and when you should use a `for` statement. In general, a loop executed a predetermined number of times is a prime candidate for implementation as a `for` statement. Also, if the initial expression, looping expression, and looping condition all involve the same variable, the `for` statement is probably the right choice.

The next program provides another example of the use of the `while` statement. The program computes the greatest common divisor of two integer values. The greatest common divisor (we abbreviate it hereafter as gcd) of two integers is the largest integer value that evenly divides the two integers. For example, the gcd of 10 and 15 is 5 because 5 is the largest integer that evenly divides both 10 and 15.

A procedure, or algorithm, that can be followed to arrive at the gcd of two arbitrary integers is based on a procedure originally developed by Euclid around 300 B.C.E. It can be stated as follows:

- Problem: Find the greatest common divisor of two non-negative integers u and v.
- Step 1: If v equals 0, then we are done and the gcd is equal to u.
- Step 2: Calculate temp = u % v, u = v, v = temp and go back to step 1.

Don't concern yourself with the details of how the previous algorithm works; just take it on faith. We are more concerned here with developing a program to find the greatest common divisor than in performing an analysis of how the algorithm works.

After expressing the solution to the problem of finding the greatest common divisor in terms of an algorithm, developing the computer program becomes a much simpler task. An analysis of the steps of the algorithm reveals that step 2 is repetitively executed as long as the value of v is not equal to 0. This realization leads to the natural implementation of this algorithm in Objective-C with the use of a `while` statement.

Program 5.7 finds the gcd of two nonnegative integer values typed in by the user.
