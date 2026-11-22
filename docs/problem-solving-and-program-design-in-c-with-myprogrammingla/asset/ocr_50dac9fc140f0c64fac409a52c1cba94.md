# FIGURE 9.13 Recursive Function fibonacci

```
/*
 * Computes the nth Fibonacci number
 * Pre: n > 0
 */
int
fibonacci( int n )
{
   int ans;

   if ( n == 1 || n == 2 )
      ans = 1;
   else
      ans = fibonacci( n - 2 ) + fibonacci( n - 1 );

   return ( ans );
}
```

# EXAMPLE 9.6

In a programming exercise for Section 6.5, we presented an iterative algorithm for finding the greatest common divisor of two integers. Euclid's algorithm for finding the gcd can be defined recursively as shown. You recall that the *greatest common divisor* of two integers is the largest integer that divides them both evenly.

+   - gcd(m,n) is n if n divides m evenly
+   - gcd(m,n) is gcd(n, remainder of m divided by n) otherwise

This algorithm states that the gcd is n if n divides m evenly. If n does not divide m with a zero remainder, the answer is obtained by finding the gcd of n and the remainder of m divided by n. One of the elegant features of this definition is that it does not matter whether m or n is the larger number. If m is greater than n, the computation seems to proceed more directly to a solution; if it is not, the first application of the recursive step has the effect of exchanging m and n. This exchange is a result of the fact that when m is less than n, the remainder of m divided by n is m. The declaration and use of a recursive gcd function is shown in Fig. 9.14.