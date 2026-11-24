
Some programmers prefer to put the `++` or `--` after the variable name, as in `n++` or `bean_counter--`. This is a matter of personal preference for the example shown in the `for` statement. However, as you'll learn in Chapter 10, "Pointers," the pre- or post-nature of the operator does come into play when used in more complex expressions.

## Aligning Output

One slightly disturbing thing that you might have noticed in Program 4.3's output is the fact that the 10th triangular number does not quite line up under the previous triangular numbers. This is because the number 10 takes up two print positions, whereas the previous values of n, 1 through 9, took up only one print position. Therefore, the value 55 is effectively "pushed over" one extra position in the display. This minor annoyance can be corrected if you substitute the following `printf()` statement in place of the corresponding statement from Program 4.3.

Click here to view code image

```
printf ("%2i\n", n, triangularNumber);
```

To verify that this change does the trick, here is the output from the modified program (we'll call it Program 4.3A).

## Program 4.3A Output

| n | Sum from 1 to n |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

The primary change made to the `printf()` statement was the inclusion of a field width specification. The characters `%2i` tell the `printf()` routine that not only do you want to display the value of an integer at that particular point, but you also want the size of the integer to be displayed to take up two columns in the display. Any integer that would normally take up less than two columns (that is, the integers 0 through 9) are displayed with a leading space. This is known as _right justification_.

Thus, by using a field width specification of %2i, you guarantee that at least two columns are used for displaying the value of n and, therefore, you ensure that the values of triangularNumber are lined up.

If the value that is to be displayed requires more columns than are specified by the field width, `printf()` simply ignores the field width specification and uses as many columns as are necessary to display the value.

Field width specifications can also be used for displaying values other than integers. You will see some examples of this in programs that are coming up shortly.

### Program Input

**Program 4.2** calculates the 200th triangular number—and nothing more. If you want to calculate the 50th or the 100th triangular number instead, you have to go back and change the program so that the `for` loop is executed the correct number of times. You also have to change the `printf()` statement to display the correct message.

An easier solution might be if you could somehow have the program ask which triangular number you want to calculate. Then, after you provide your answer, the program could calculate the desired triangular number for you. Such a solution can be effected in C by using a routine called `scanf()`. The `scanf()` routine is very similar in concept to the `printf()` routine. Whereas the `printf()` routine is used to display values at the terminal, the `scanf()` routine enables you to type values _into_ the program. **Program 4.4** asks the user which triangular number should be calculated, proceeds to calculate that number, and then displays the results.

## Program 4.4 Asking the User for Input

Click here to view code image

```c
#include <stdio.h>

int main (void)
{
   int n, number, triangularNumber;

   printf ("What triangular number do you want? ");
   scanf ("%i", &number);

   triangularNumber = 0;

   for ( n = 1; n <= number; ++n )
      triangularNumber += n;

   printf ("Triangular number %i is %i\n", number,
          triangularNumber);
   return 0;
}
```

In Program 4.4 output, the number typed in by the user (100) is set in bold type to distinguish it from the output displayed by the program.

## Program 4.4 Output

Click here to view code image

```
What triangular number do you want? 100
Triangular number 100 is 5050
```

According to the output, the number 100 was typed in by the user. The program then proceeded to calculate the 100th triangular number and displayed the result of 5050 at the terminal. The user could have instead typed in the number 10, or 30, if he desired to calculate those particular triangular numbers.

The first printf() statement in Program 4.4 is used to prompt the user to type in a number. Of course, it is always nice to remind the user what it is you want entered. After the message is printed, the scanf() routine is called. The first argument to scanf() is the format string and is very similar to the format string used by printf(). In this case, the format string doesn't tell the system what types of values are to be displayed but rather what types of values are to be read in from the terminal. Like printf(), the %i characters are used to specify an integer value.

The second argument to the scanf() routine specifies where the value that is typed in by the user is to be stored. The & character before the variable number is necessary in this case. Don't worry about its function here, though. Chapter 10 discusses this character, which is actually an operator, in great detail. Always remember to put the leading & in front of the variable name in the scanf() function call. If you forget, it causes unpredictable results and might cause your program to terminate abnormally.

Given the preceding discussion, you can now see that the scanf() call from Program 4.4 specifies that an integer value is to be read from the terminal and stored in the variable number. This value represents the particular triangular number that the user wants to calculate.

After this number has been typed in (and the “Return” or “Enter” key on the keyboard pressed to signal that typing of the number is completed), the program then proceeds to calculate the requested triangular number. This is done in the same way as in Program 4.2 —the only difference being that instead of using 200 as the limit, number is used.

## Note

Pressing the Enter key on a keyboard with a numeric keypad may not cause the number you enter to be sent to the program. Use the Return key on your keyboard instead.

After the desired triangular number has been calculated, the results are displayed, and execution of the program is then complete.

## Nested for Loops

Program 4.4 gives the user the flexibility to have the program calculate any triangular number that is desired. However, if the user has a list of five triangular numbers to be calculated, she can simply execute the program five times, each time typing in the next triangular number from the list to be calculated.

Another way to accomplish this same goal, and a far more interesting method as far as learning about C is concerned, is to have the program handle the situation. This can best be accomplished by inserting a loop in the program to simply repeat the entire series of calculations five times. You know by now that the for statement can be used to set up such a loop. Program 4.5 and its associated output illustrate this technique.

## Program 4.5 Using Nested for Loops

Click here to view code image

```c
#include <stdio.h>

int main (void)
{
    int n, number, triangularNumber, counter;

    for ( counter = 1; counter <= 5; ++counter ) {
        printf ("What triangular number do you want? ");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        printf ("Triangular number %i is %i\n", number,
               triangularNumber);
    }
    return 0;
}
```

## Program 4.5 Output

Click here to view code image

```
What triangular number do you want? 12
Triangular number 12 is 78

What triangular number do you want? 25
Triangular number 25 is 325

What triangular number do you want? 50
Triangular number 50 is 1275

What triangular number do you want? 75
Triangular number 75 is 2850

What triangular number do you want? 83
Triangular number 83 is 3486
```

The program consists of two levels of for statements. The outermost for statement

Click here to view code image

```
for ( counter = 1; counter <= 5; ++counter )
```

specifies that the program loop is to be executed precisely five times. This can be seen because the value of counter is initially set to 1 and is incremented by 1 until it is no longer less than or equal to 5 (in other words, until it reaches 6).

Unlike the previous program examples, the variable counter is not used anywhere else within the program. Its function is solely as a loop counter in the for statement. Nevertheless, because it is a variable, it must be declared in the program.

The program loop actually consists of all the remaining program statements, as indicated by the braces. It might be easier for you to comprehend the way this program operates if you conceptualize it as follows:

Click here to view code image

```
For 5 times
{
    Get the number from the user.
```
