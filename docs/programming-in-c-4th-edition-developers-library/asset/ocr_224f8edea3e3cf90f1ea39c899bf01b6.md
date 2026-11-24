known as _right justification_.

Thus, by using a field width specification of %2i, you guarantee that at least two columns are used for displaying the value of n and, therefore, you ensure that the values of triangularNumber are lined up.

If the value that is to be displayed requires more columns than are specified by the field width, `printf()` simply ignores the field width specification and uses as many columns as are necessary to display the value.

Field width specifications can also be used for displaying values other than integers. You will see some examples of this in programs that are coming up shortly.

# # Program Input

**Program 4.2** calculates the 200th triangular number—and nothing more. If you want to calculate the 50th or the 100th triangular number instead, you have to go back and change the program so that the `for` loop is executed the correct number of times. You also have to change the `printf()` statement to display the correct message.

An easier solution might be if you could somehow have the program ask which triangular number you want to calculate. Then, after you provide your answer, the program could calculate the desired triangular number for you. Such a solution can be effected in C by using a routine called `scanf()`. The `scanf()` routine is very similar in concept to the `printf` routine. Whereas the `printf()` routine is used to display values at the terminal, the `scanf()` routine enables you to type values _into_ the program. **Program 4.4** asks the user which triangular number should be calculated, proceeds to calculate that number, and then displays the results.

Program 4.4 Asking the User for Input

Click here to view code image

```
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
}
```
```