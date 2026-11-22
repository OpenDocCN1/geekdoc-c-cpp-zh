# FIGURE 6.15 Program to Perform Arithmetic Operations on Common Fractions

```
/*
 * Adds, subtracts, multiplies and divides common fractions, displaying
 * results in reduced form.
 */
#include <stdio.h>
#include <stdlib.h> /* provides function abs */
/* Function prototypes */
void scan_fraction(int *nump, int *denom);
char get_operator(void);
void add_fractions(int n1, int d1, int n2, int d2,
                   int *n_ansp, int *d_ansp);
void multiply_fractions(int n1, int d1, int n2, int d2,
                        int *n_ansp, int *d_ansp);
int find_gcd (int n1, int n2);
void reduce_fraction(int *nump, int *denom);
void print_fraction(int num, int denom);
int
main(void)
{
   int n1, d1; /* numerator, denominator of first fraction */
   int n2, d2; /* numerator, denominator of second fraction */
   char op; /* arithmetic operator + - * or /
   char again; /* y or n depending on user's desire to continue
   int n_ans, d_ans; /* numerator, denominator of answer
   /* While the user wants to continue, gets and solves arithmetic
   problems with common fractions
   do
   { /* Gets a fraction problem
   scan_fraction(&n1, &d1);
   op = get_operator();
```