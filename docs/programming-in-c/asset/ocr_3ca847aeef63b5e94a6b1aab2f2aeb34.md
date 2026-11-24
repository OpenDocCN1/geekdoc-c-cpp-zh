```
m=n
n=m%n
```

See the clarity in the above function.

We can easily observe that by using recursion, even the number of steps in the program has gone down. But it requires a little skill to convert the program into a recursive function. The program implementing the above algorithm is given below:

```
//Example E13x4
#include<stdio.h>
int main ()
{
int m, n;
int gcd (int m, int n);
printf ("Enter 2 integers\\n");
scanf ("%d %d", &m, &n);
printf ("GCD of %d and %d=%d\\n", m, n, gcd(m, n)) ;
}
int gcd(int m, int n)
{
if (n==0) return m;
else
return (gcd(n, m%n)) ;
}
```

The program was executed twice and the result of the program is given below:

```
First Time
Enter 2 integers
12 256
GCD of 12 and 256=4
Second Time
Enter 2 integers
1225 625
GCD of 1225 and 625=25
```

We can even enter the first number to be lower than the second number as executed during the first time. The program works all right in such cases also, because in the first iteration the numbers get reversed, namely the first number is larger than the second number. Thus, recursion is quite suitable for solving this problem.

# CASE STUDY: Recursive Quick Sort

Quick sort is also based on exchanges, but not between adjacent elements. Here, exchanges are performed over large distances to make it faster. The algorithm for quick sort is given below:

```
Sort (L, R, array)
{
i = L, j = R
x = array [(L+R)/2 + 1]
```