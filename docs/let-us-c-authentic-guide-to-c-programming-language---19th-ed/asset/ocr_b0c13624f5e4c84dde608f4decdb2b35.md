In this program, the do-while loop would keep getting executed till the user continues to answer y. The moment user answers n, the loop terminates, since the condition ( another == 'y' ) fails. Note that this loop ensures that statements within it are executed at least once.

Though it is simpler to program such a requirement using a do-while loop, the same functionality, if required, can also be accomplished using for and while loops. You can try doing this as an exercise.

You must be wondering why have we used the function fflush( ). The reason to get rid of a peculiarity of scanf( ). After supplying a number when we hit the Enter key, scanf( ) assigns the number to variable num and keeps the Enter key unread in the keyboard buffer. So when it's time to supply y or n for the question 'Want to enter another number (y/n)', scanf( ) will read the Enter key from the buffer thinking that user has entered the Enter key. To avoid this problem, we use the function fflush( ). It removes or flushes out' any data remaining in the buffer. The argument to fflush( ) must be the buffer which we want to flush out. Here we have used 'stdin', which means buffer related with standard input device, i.e., keyboard.

# P</> Programs

# Problem 6.1

Write a program to print all prime numbers from 1 to 300.

# Program

```
/* Generate all prime numbers from 1 to 300 */
#include <stdio.h>
int main()
{
int i, n = 1 ;
printf( "\nPrime numbers between 1 and 300 are :\n" );
for ( n = 1 ; n < 300 ; n++ )
{
i = 2 ;
for ( i = 2 ; i < n ; i++ )
{
if ( n % i == 0 )
break ;
}
```