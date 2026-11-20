
- It is not necessary that a loop counter must only be an int. It can even be a float.

```
# include <stdio.h>
int main()
{
	float a = 10.0;
	while ( a <= 10.5 )
	{
		printf ( "Raindrops on roses..." );
		printf ( "...and whiskers on kittens\n" );
		a = a + 0.1;
	}
	return 0;
}
```

- Even floating point loop counters can be decremented. Once again, the increment and decrement could be by any value, not necessarily 1.

- What will be the output of the following program:

```
# include <stdio.h>
int main()
{
	int i = 1;
	while ( i <= 10 );
	{
		printf ( "%d\n", i );
		i = i + 1;
	}
	return 0;
}
```

This is an indefinite loop, and it doesn't give any output at all. The reason is, we have carelessly given a ; after the **while**. It would make the loop work like this...

```
while ( i <= 10 )
;
{
	printf ( "%d\n", i );
	i = i + 1;
}
```

Since the value of `i` is not getting incremented, the control would keep rotating within the loop, eternally. Note that enclosing `printf()` and `i = i + 1` within a pair of braces is not an error. In fact we can put a pair of braces around any individual statement or set of statements without affecting the execution of the program.

## More Operators

There are several operators that are frequently used with `while`. To illustrate their usage, let us consider a problem wherein numbers from 1 to 10 are to be printed on the screen. The program for performing this task can be written using `while` in following different ways:

```
(a) # include <stdio.h>
int main( )
{
    int i = 1 ;
    while ( i <= 10 )
    {
        printf ( "%d\n", i ) ;
        i = i + 1 ;
    }
    return 0 ;
}
```

This is the most straight-forward way of printing numbers from 1 to 10.

```
(b) # include <stdio.h>
int main( )
{
    int i = 1 ;
    while ( i <= 10 )
    {
        printf ( "%d\n", i ) ;
        i++ ;
    }
    return 0 ;
}
```

Note that the increment operator ++ increments the value of i by 1, every time the statement ++ gets executed. Similarly, to reduce the value of a variable by 1, a decrement operator -- is also available.

However, never use n+++ to increment the value of n by 2, since there doesn't exist an operator +++ in C.

```
(c) # include <stdio.h>
int main()
{
    int i = 1 ;
    while ( i <= 10 )
    {
        printf ( "%d\n", i ) ;
        i += 1 ;
    }
    return 0 ;
}
```

Note that += is a compound assignment operator. It increments the value of i by 1. Similarly, j = j + 10 can also be written as j += 10. Other compound assignment operators are -=, *=, /= and %=.

```
(d) # include <stdio.h>
int main()
{
    int i = 0 ;
    while ( i++ < 10 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

In the statement while ( i++ < 10 ), first the comparison of value of i with 10 is performed, and then the incrementation of i takes place. Since the incrementation of i happens after the comparison, here the ++ operator is called a post-incrementation operator. When the control reaches printf( ), i has already been incremented, hence i must be initialized to 0, not 1.

```
(e) # include <stdio.h>
int main()
{
    int i = 0;
    while ( ++i < 10 )
        printf( "%d\n", i );
    return 0;
}
```

In the statement while ( ++i < 10 ), first incrementation of i takes place, then the comparison of value of i with 10 is performed. Since the incrementation of i happens before the comparison, here the ++ operator is called a pre-incrementation operator.

## Summary

- (a) The three type of loops available in C are for, while, and do-while.
- (b) In a while loop there are three distinct steps of initialization, testing and incrementation of loop counter.
- (c) The loop counter can be incremented or decremented by any suitable step value.
- (d) There are two forms of ++ operator—pre-increment and post-increment.
- (e) There are two forms of -- operator—pre-decrement and post-decrement.

## Exercise

[A] What will be the output of the following programs:

```
(a) # include <stdio.h>
int main( )
{
    int i = 1 ;
    while ( i <= 10 ) ;
    {
        printf( "%d\n", i ) ;
        i++ ;
    }
    return 0 ;
}
```

```
(b) # include <stdio.h>
int main( )
{
 int x = 4, y, z;
 y = -x;
 z = x--;
 printf ( "%%d %%d %%d\n", x, y, z );
 return 0;
}
```

- (c) # include <stdio.h>
int main()
{
    int x = 4, y = 3, z;
    z = x-- - y;
    printf ( "%%d %%d %%d\n", x, y, z );
    return 0;
}

- (d) # include <stdio.h>
int main()
{
    while ( 'a' < 'b' )
    printf ( "malayalam is a palindrome\n" );
    return 0;
}

- (e) # include <stdio.h>
int main()
{
    int i ;
    while ( i = 10 )
    {
    printf ( "%d\n", i );
    i = i + 1 ;
    }
    return 0;
}

- (f) # include <stdio.h>
int main()
{
    float x = 1.1 ;
    while ( x == 1.1 )
    {
    printf ( "%f\n", x ) ;
    x = x - 0.1 ;
    }
    return 0 ;
}
```

## [B] Attempt the following:

- (a) Write a program to calculate overtime pay of 10 employees. Overtime is paid at the rate of Rs. 12.00 per hour for every hour worked above 40 hours. Assume that employees do not work for fractional part of an hour.
- (b) Write a program to find the factorial value of any number entered through the keyboard.
- (c) Two numbers are entered through the keyboard. Write a program to find the value of one number raised to the power of another.
- (d) Write a program to print all the ASCII values and their equivalent characters using a while loop. The ASCII values vary from 0 to 255.
- (e) Write a program to print out all Armstrong numbers between 1 and 500. If sum of cubes of each digit of the number is equal to the number itself, then the number is called an Armstrong number. For example, 153 = ( 1 * 1 * 1 ) + ( 5 * 5 * 5 ) + ( 3 * 3 * 3 ).
- (f) Write a program for a matchstick game being played between the computer and a user. Your program should ensure that the computer always wins. Rules for the game are as follows:
  - There are 21 matchsticks.
  - The computer asks the player to pick 1, 2, 3, or 4 matchsticks.
  - After the person picks, the computer does its picking.
  - Whoever is forced to pick up the last matchstick loses the game.
- (g) Write a program to enter numbers till the user wants. At the end it should display the count of positive, negative and zeros entered.
- (h) Write a program to receive an integer and find its octal equivalent.
- (i) (Hint: To obtain octal equivalent of an integer, divide it continuously by 8 till dividend doesn't become zero, then write the remainders obtained in reverse direction.)
- (i) Write a program to find the range of a set of numbers entered through the keyboard. Range is the difference between the smallest and biggest number in the list.

## 6 More Complex Repetitions

- The for Loop
  - Nesting of Loops
  - Multiple Initializations in the for Loop
- The break Statement
- The continue Statement
- The do-while Loop
- The Odd Loop
- Summary
- Exercise

![](img/ba4d03fb54edbb0717add6d6c33d7c02_115_0.png)

## 6 More Complex Repetitions

- The for Loop
  - Nesting of Loops
  - Multiple Initializations in the for Loop
- The break Statement
  - The continue Statement
- The do-while Loop
- The Odd Loop
- Summary
- Exercise

The programs that we have developed so far used either a sequential or a decision control instruction. In the first one, the calculations were carried out in a fixed order; while in the second, an appropriate set of instructions were executed depending upon the outcome of the condition(s) being tested.

### The for Loop

Perhaps one reason why few programmers use while is that they are too busy using the for, which is probably the most popular looping instruction. The for allows us to specify three things about a loop in a single line:

- (a) Setting a loop counter to an initial value.
- (b) Testing the loop counter to determine whether its value has reached the number of repetitions desired.
- (c) Increasing the value of loop counter each time the body of the loop has been executed.

The general form of for statement is as under:

```
for ( initialize counter ; test counter ; increment counter )
{
    do this ;
    and this ;
    and this ;
}
```

Let us now write down the simple interest program using for. Compare this program with the one that we wrote using while. The flowchart is also given in Figure 6.1 for a better understanding.
