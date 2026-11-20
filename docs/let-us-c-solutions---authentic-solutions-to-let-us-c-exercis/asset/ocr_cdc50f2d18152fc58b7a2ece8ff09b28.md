```
float x = 1.1 ;
while ( x == 1.1 )
{
printf( "%f\n", x ) ;
x = x - 0.1 ;
}
return 0 ;
}
```

Output:

No output. Since a **float** variable is compared with **double** constant, condition will not be satisfied.

# [B] Attempt the following questions:

+   (a) Write a program to print all the ASCII values and their equivalent characters using a **while** loop. The ASCII values vary from 0 to 255.

Program:

```
/* Print ASCII values and their corresponding characters */
# include <stdio.h>
int main()
{
int i = 0 ;
while ( i <= 255 )
{
printf ( "%d %c\n", i, i ) ;
i++ ;
}
return 0 ;
}
```

+   (b) Write a program to print out all Armstrong numbers between 1 and 500. If sum of cubes of each digit of the number is equal to the number itself, then the number is called an Armstrong number. For example, 153 = ( 1 * 1 * 1 ) + ( 5 * 5 * 5 ) + ( 3 * 3 * 3 ).