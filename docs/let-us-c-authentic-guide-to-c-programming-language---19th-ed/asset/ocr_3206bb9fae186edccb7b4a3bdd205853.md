The programs in the last chapter showed how instructions in a program can be repeated using a **while** loop. This chapter explores the other two loops—**for** and **do-while**. There is more to looping than just repeating instructions. For example, what if we wish to terminate the loop abruptly, or skip some instructions as the loop executes, or repeat something infinite times, unknown number of times or only once. All these scenarios are handled in this chapter.

# The for Loop

The **for** loop allows us to specify three things about the loop in a single line:

+   (a) Setting a loop counter to an initial value.
+   (b) Testing the loop counter to determine whether its value has reached the number of repetitions desired.
+   (c) Increasing the value of loop counter each time the body of the loop has been executed.

The general form of **for** loop is as follows:

```
```
for ( initialize counter ; test counter ; increment counter )
{
    do this ;
    and this ;
}
```
```

Let us now write the simple interest program using **for**. Compare this program with the one that we wrote using **while** in Chapter 5.

```
```
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main( )
{
    int p, n, count ;
    float r, si ;
    for ( count = 1 ; count <= 3 ; count = count + 1 )
    {
        printf ( "Enter values of p, n, and r " ) ;
        scanf ( "%d %d %f", &p, &n, &r ) ;
        si = p * n * r / 100 ;
        printf ( "Simple Interest = Rs.%f\\n", si ) ;
    }
}
```
```