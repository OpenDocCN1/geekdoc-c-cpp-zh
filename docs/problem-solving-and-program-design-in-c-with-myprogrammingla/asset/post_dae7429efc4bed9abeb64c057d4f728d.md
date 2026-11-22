
A trace of fact = factorial(3); is shown in Fig. 9.11. The value returned from the original call, factorial(3), is 6, and this value is assigned to fact. Be careful when using the factorial function, as its value increases very rapidly and could lead to an integer overflow error (e.g., 8! is 40,320).

Although the recursive implementation of function factorial follows naturally from its definition, we saw in Chapter 5 that this function can also be implemented easily using iteration. The iterative version we developed in that chapter is shown in Fig. 9.12.

Note that the iterative version contains a loop as its major control structure, whereas the recursive version contains an if statement. In the iterative version, the variable product is the target of repeated assignments, each of which brings its value closer to the result value. Compare this use of product to the purpose of the local variable ans in the recursive version. Variable ans holds the answer to the subproblem that is the reason for the current call to the function.

FIGURE 9.12 Iterative Function Factorial

![](img/944e01ebbdc28f505e9d5f582696b394_557_0.png)

```c
/*
 * Computes n!
 * Pre: n is greater than or equal to zero
 */
int
factorial(int n)
{
    int i,
        product = 1;   /* local variables */

    /* Compute the product n x (n-1) x (n-2) x . . . x 2 x 1 */
    for (i = n; i > 1; --i) {
        product = product * i;
    }

    /* Return function result */
    return (product);
}
```

EXAMPLE 9.5

The Fibonacci numbers are a sequence of numbers that have many varied uses. They were originally intended to model the growth of a rabbit colony. Although we will not go into the details of the model here, the Fibonacci sequence 1, 1, 2, 3, 5, 8, 13, 21, 34, ... certainly seems to increase rapidly enough. The fifteenth number in the sequence is 610 (that’s a lot of rabbits!). The Fibonacci sequence is defined as

- Fibonacci₁ is 1
- Fibonacci₂ is 1
- Fibonacciₙ is Fibonacciₙ₋₂ + Fibonacciₙ₋₁, for n > 2

Verify for yourself that the sequence of numbers just shown is correct.

A recursive function that computes the nth Fibonacci number is shown in Fig. 9.13. Although easy to write, this version of fibonacci is not very efficient because each recursive step generates two calls to function fibonacci, and these calls duplicate many computations. Programming Exercise 2 at the end of this section describes an efficient (though more complicated) recursive algorithm for computing Fibonacci numbers.

FIGURE 9.13 Recursive Function fibonacci

```c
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

EXAMPLE 9.6

In a programming exercise for Section 6.5, we presented an iterative algorithm for finding the greatest common divisor of two integers. Euclid's algorithm for finding the gcd can be defined recursively as shown. You recall that the *greatest common divisor* of two integers is the largest integer that divides them both evenly.

- gcd(m,n) is n if n divides m evenly
- gcd(m,n) is gcd(n, remainder of m divided by n) otherwise

This algorithm states that the gcd is n if n divides m evenly. If n does not divide m with a zero remainder, the answer is obtained by finding the gcd of n and the remainder of m divided by n. One of the elegant features of this definition is that it does not matter whether m or n is the larger number. If m is greater than n, the computation seems to proceed more directly to a solution; if it is not, the first application of the recursive step has the effect of exchanging m and n. This exchange is a result of the fact that when m is less than n, the remainder of m divided by n is m. The declaration and use of a recursive gcd function is shown in Fig. 9.14.

FIGURE 9.14 Program Using Recursive Function gcd

```c
1. /*
2. * Displays the greatest common divisor of two integers
3. */
4. 
5. #include <stdio.h>
6. 
7. /*
8. * Finds the greatest common divisor of m and n
9. * Pre: m and n are both > 0
10. */
11. int gcd(int m, int n)
12. {
13. int ans;
14. if (m % n == 0)
15. ans = n;
16. else
17. ans = gcd(n, m % n);
18. return (ans);
19. }
20. int main(void)
21. {
22. int n1, n2;
23. printf("Enter two positive integers separated by a space> ");
24. scanf("%d%d", &n1, &n2);
25. printf("Their greatest common divisor is %d\n", gcd(n1, n2));
26. return (0);
27. }
28. Enter two positive integers separated by a space> 24 84
29. Their greatest common divisor is 12
```

## EXERCISES FOR SECTION 9.3

### Self-Check

- 1. Complete the following recursive function that calculates the value of a number (base) raised to a power. Assume that power is a nonnegative integer.

```cpp
int power_raiser(int base, int power)
{
   int ans;
   if (power == ______)
      ans = ______;
   else
      ans = ______ * ______;
   return (ans);
}
```

- 2. What is the output of the following program? What does function string compute when called with a positive integer?

```cpp
#include <stdio.h>
int string(int n);
int main(void)
{
   printf("%d\n", string(7));
}
int string(int n)
{
   int ans;
   if (n == 1)
      ans = 0;
   else
      ans = 1 + string(n / 2);
   return (ans);
}
```

- 3. Explain what would happen if the terminating condition for function fibonacci were just (n == 1).

### Programming

- 1. Write a recursive function find_sum that calculates the sum of successive integers starting at 1 and ending at n (i.e., find_sum(n) = (1 + 2 + ... + (n - 1) + n).

- 2. Write a recursive function `fast_fib` to compute a pair of Fibonacci numbers, F(n + 1) and F(n). Function `fast_fib` should make only one recursive call.

```
Algorithm
if n is 1
    The pair to send back is 1, 1.
else
    Use fast_fib to compute F(n) and F(n - 1).
    The pair to send back is [F(n) + F(n - 1)], F(n).
```

## 9.4 Recursive Functions with Array and String Parameters

In this section, we will examine two problems and will implement recursive functions to solve them. Both problems involve processing of some type of array.

### CASE STUDY Finding Capital Letters in a String

### PROBLEM

Form a string containing all the capital letters found in another string.

### ANALYSIS

Just as in the problem of counting occurrences of a particular letter in a string, recursion will allow us to solve this problem by simply working out what to do with the string's first letter and then combining this processing with a recursive call handling the rest of the string. For instance, if the string in question were "Franklin Delano Roosevelt", finding capital letters in "ranklin Delano Roosevelt" would give us the string "DR". It is a simple matter to combine this string with the capital 'F' to form the full result. Of course, the simplest string in which to look for *anything* is the empty string, so checking for this simple case gives us the necessary terminating condition.

### DATA REQUIREMENTS

Problem Input
char *str    /* a string from which to extract capital letters */

Problem Output
char *caps   /* the capital letters from str */

FIGURE 9.15 Recursive Function to Extract Capital Letters from a String

```c
/*
 * Forms a string containing all the capital letters found in the input
 * parameter str.
 * Pre: caps has sufficient space to store all caps in str plus the null
 * char
 */
/* find_caps(char *caps,       output - string of all caps found in str     */
/*         const char *str)    input - string from which to extract caps   */
{
   char restcaps[STRSIZE]; /* caps from reststr */

   if (str[0] == '\0')
      caps[0] = '\0'; /* no letters in str => no caps in str         */
   else
      if (isupper(str[0]))
         sprintf(caps, "%c%s", str[0], find_caps(restcaps, &str[1]));
      else
         find_caps(caps, &str[1]);

      return (caps);
}
```

### DESIGN

### Algorithm

- 1. if str is the empty string
  - 2. Store empty string in caps (a string with no letters has no capitals).
  - else
  - 3. if initial letter of str is a capital letter
  - 4. Store in caps this letter and the capital letters from the rest of str.
  - else
  - 5. Store in caps the capital letters from the rest of str.

Function find_caps in Fig. 9.15 implements the recursive algorithm.

### TESTING

Given this #define directive and declaration,

```c
#define STRSIZ 50
...
char caps[STRSIZ];
```
