```
// Program to generate the first 15 Fibonacci numbers
#include <stdio.h>

int main (void)
{
    int Fibonacci[15], i;

    Fibonacci[0] = 0;     // by definition
    Fibonacci[1] = 1;     // ditto

    for ( i = 2;  i < 15;  ++i )
        Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

    for ( i = 0;  i < 15;  ++i )
        printf ("%i\n", Fibonacci[i]);

    return 0;
}
```

# Program 6.3 Output

```
0
1
1
2
3
5
8
13
21
34
55
89
144
233
377
```

The first two Fibonacci numbers, called F0 and F1, are defined to be 0 and 1, respectively. Thereafter, each successive Fibonacci number Fi is defined to be the sum of the two preceding Fibonacci numbers Fi-2 and Fi-1. So F2 is calculated by adding together the values of F0 and F1. In the preceding program, this corresponds directly to calculating Fibonacci [2] by adding the values Fibonacci [0] and Fibonacci [1]. This calculation is performed inside the for loop, which calculates the values of F2 through F14 (or, equivalently, Fibonacci [2] through Fibonacci [14]).