
have reformulated our definition in these terms, it becomes a relatively straightforward task to translate it into a program statement as follows:

Click here to view code image

```c
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    printf( "It's a leap year.\n");
```

The parentheses around the subexpression

```c
rem_4 == 0 && rem_100 != 0
```

are not required because that is how the expression will be evaluated anyway. If you add a few statements in front of this test to declare your variables and to enable the user to key in the year from the terminal, you end up with a program that determines if a year is a leap year, as shown in Program 5.5.

## Program 5.5 Determining if a Year Is a Leap Year

Click here to view code image

```c
// Program to determine if a year is a leap year
#include <stdio.h>
int main (void)
{
    int year, rem_4, rem_100, rem_400;
    printf ("Enter the year to be tested: ");
    scanf ("%i", &year);
    rem_4 = year % 4;
    rem_100 = year % 100;
    rem_400 = year % 400;
    if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
        printf ("It's a leap year.\n");
    else
        printf ("Nope, it's not a leap year.\n");
    return 0;
}
```

## Program 5.5 Output

Click here to view code image

```
Enter the year to be tested: 1955
Nope, it's not a leap year.
```

## Program 5.5 Output (Rerun)

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_0.png)

```
Enter the year to be tested: 2000
It's a leap year.
```

## Program 5.5 Output (Second Rerun)

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_1.png)

```
Enter the year to be tested: 1800
Nope, it's not a leap year.
```

The previous examples show a year that was not a leap year because it wasn't evenly divisible by 4 (1955), a year that was a leap year because it was evenly divisible by 400 (2000), and a year that wasn't a leap year because it was evenly divisible by 100 but not by 400 (1800). To complete the run of test cases, you should also try a year that is evenly divisible by 4 but not by 100. This is left as an exercise for you.

As mentioned previously, C gives you a tremendous amount of flexibility in forming expressions. For instance, in the preceding program, you did not have to calculate the intermediate results rem_4, rem_100, and rem_400—you could have performed the calculation directly inside the if statement as follows:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_2.png)

```c
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

The use of blank spaces to set off the various operators still makes the preceding expression readable. If you decide to ignore adding blanks and remove the unnecessary set of parentheses, you end up with an expression that looks like this:

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_3.png)

```c
if(year%4==0&&year%100!=0||year%400==0)
```

This expression is perfectly valid and (believe it or not) executes identically to the expression shown immediately prior. Obviously, those extra blanks go a long way toward aiding understanding of complex expressions.

## Nested if Statements

In the general format of the if statement, remember that if the result of evaluating the expression inside the parentheses is TRUE, the statement that immediately follows is executed. It is perfectly valid that this program statement be another if statement, as in the following statement:

Click here to view code image

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ( "Your Move\n" );
```

If the value of gameIsOver is 0, the following statement is executed, which is another if statement. This if statement compares the value of playerToMove against YOU. If the two values are equal, the message “Your Move” is displayed at the terminal. Therefore, the printf statement is executed only if gameIsOver equals 0 and playerToMove equals YOU. In fact, this statement could have been equivalently formulated using compound relationals as follows:

Click here to view code image

```c
if ( gameIsOver == 0 && playerToMove == YOU )
    printf ( "Your Move\n" );
```

A more practical example of “nested” if statements is if you added an else clause to the previous example, as follows:

Click here to view code image

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ( "Your Move\n" );
    else
        printf ( "My Move\n" );
```

Execution of this statement proceeds as described previously. However, if gameIsOver equals 0 and the value of playerToMove is not equal to YOU, then the else clause is executed. This displays the message “My Move” at the terminal. If gameIsOver does not equal 0, the entire if statement that follows, including its associated else clause, is skipped.

Notice how the else clause is associated with the if statement that tests the value of playerToMove, and not with the if statement that tests the value of gameIsOver. The general rule is that an else clause is always associated with the last if statement that does not contain an else.

You can go one step further and add an else clause to the outermost if statement in the preceding example. This else clause is executed if the value of gameIsOver is not 0.

Click here to view code image

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
    else
        printf ("My Move\n");
else
    printf ("The game is over\n");
```

The proper use of indentation goes a long way toward aiding your understanding of the logic of complex statements.

Of course, even if you use indentation to indicate the way you think a statement will be interpreted in the C language, it might not always coincide with the way that the compiler actually interprets the statement. For instance, removing the first else clause from the previous example

Click here to view code image

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
else
    printf ("The game is over\n");
```

does not result in the statement being interpreted as indicated by its format. Instead, this statement is interpreted as

Click here to view code image

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
else
    printf ("The game is over\n");
```

because the else clause is associated with the last un-elsed if. You can use braces to force a different association in those cases in which an innermost if does not contain an else, but an outer if does. The braces have the effect of “closing off” the if statement. Thus,

Click here to view code image

```c
if ( gameIsOver == 0 ) {
    if ( playerToMove == YOU )
        printf ("Your Move\n");
}
else
    printf ("The game is over\n");
```

achieves the desired effect, with the message “The game is over” being displayed if the value of gameIsOver is not 0.

## The else if Construct

You've seen how the `else` statement comes into play when you have a test against two possible conditions—either the number is even, else it is odd; either the year is a leap year, else it is not. However, programming decisions that you have to make are not always so black-and-white. Consider the task of writing a program that displays -1 if a number typed in by a user is less than zero, 0 if the number typed in is equal to zero, and 1 if the number is greater than zero. (This is actually an implementation of what is commonly called the `sign` function.) Obviously, you must make three tests in this case—to determine if the number that is keyed in is negative, zero, or positive. Our simple `if-else` construct does not work. Of course, in this case, you could always resort to three separate `if` statements, but this solution does not always work in general —especially if the tests that are made are not mutually exclusive.

You can handle the situation just described by adding an `if` statement to your `else` clause. Because the statement that followed an `else` can be any valid C program statement, it seems logical that it can be another `if`. Thus, in the general case, you could write

```
if ( expression 1 )
    program statement 1
else
    if ( expression 2 )
        program statement 2
    else
        program statement 3
```

which effectively extends the `if` statement from a two-valued logic decision to a three-valued logic decision. You can continue to add `if` statements to the `else` clauses, in the manner just shown, to effectively extend the decision to an `n`-valued logic decision.

The preceding construct is so frequently used that it is generally referred to as an `else if` construct and is usually formatted differently from that shown previously as

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

This latter method of formatting improves the readability of the statement and makes it clearer that a three-way decision is being made.

Program 5.6 illustrates the use of the `else if` construct by implementing the `sign` function discussed earlier.
