
| Mathematical Formula | C Expression |
|---|---|
| 1. $b^2 - 4ac$ | `b * b - 4 * a * c` |
| 2. $a + b - c$ | `a + b - c` |
| 3. $\frac{a+b}{c+d}$ | `(a + b) / (c + d)` |
| 4. $\frac{1}{1+x^2}$ | `1 / (1 + x * x)` |
| 5. $a \times -(b+c)$ | `a * -(b + c)` |

In C, however, the numerator and denominator are placed on the same line. Consequently, parentheses are often needed to separate the numerator from the denominator and to indicate clearly the order of evaluation of the operators in the expression. The above formula would be written in C as

```
m = (y - b) / (x - a);
```

Table 2.13 shows several mathematical formulas rewritten in C.

The points illustrated in these examples can be summarized as follows:

- Always specify multiplication explicitly by using the operator * where needed (formulas 1 and 4).
- Use parentheses when required to control the order of operator evaluation (formulas 3 and 4).
- Two arithmetic operators can be written in succession if the second is a unary operator (formula 5).

## Numerical Inaccuracies

One of the problems in processing data of type `double` is that sometimes an error occurs in representing real numbers. Just as certain fractions cannot be represented exactly in the decimal number system (e.g., the fraction 1/3 is 0.333333 ... ), so some fractions cannot be represented exactly as binary numbers in the mantissa of the type `double` format. The **representational error** (sometimes called _round-off error_) will depend on the number of bits used in the mantissa: the more bits, the smaller the error.

representational error an error due to coding a real number as a finite number of binary digits

cancellation error an error resulting from applying an arithmetic operation to operands of vastly different magnitudes, effect of smaller operand is lost

Errors may occur when manipulating very large and very small real numbers. When you add a large number and a small number, the larger number may "cancel out" the smaller number, resulting in a **cancellation error**. If it is much larger than y, then x + y may have the same value as x (for example, 1000.0 + 0.0000001234 is equal to 1000.0 on some computers).

arithmetic underflow an error in which a very small computational result is represented as zero

arithmetic overflow an error that is an attempt to represent a computational result that is too large

If two very small numbers are multiplied, the result may be too small to be represented accurately, so it will be represented as zero. This phenomenon is called arithmetic underflow. Similarly, if two very large numbers are multiplied, the result may be too large to be represented. This phenomenon, called arithmetic overflow, is handled in different ways by different C compilers. (Arithmetic overflow can occur when processing very large integer values as well.)

## CASE STUDY Supermarket Coin Processor

### PROBLEM

You are drafting software for the machines placed at the front of supermarkets to convert change to personalized credit slips. In this draft, the user will manually enter the number of each kind of coin in the collection, but in the final version, these counts will be provided by code that interfaces with the counting devices in the machine.

### ANALYSIS

To solve this problem, you need to get the customer's initials to use in personalizing the credit slip along with the count of each type of coin (dollars, quarters, dimes, nickels, and pennies). From the counts, you can determine the total value of the coins in cents. Once you have that figure, you can do an integer division using 100 as the divisor to get the dollar value; the remainder of this division will be the leftover change. In the data requirements, list the total value in cents (total_cents) as a program variable, because it is needed as part of the computation process but is not a required problem output.

### DATA REQUIREMENTS

#### Problem Inputs

```
char first, middle, last /* a customer's initials */
int dollars /* number of dollars */
int quarters /* number of quarters */
int dimes /* number of dimes */
int nickels /* number of nickels */
int pennies /* number of pennies */
```

#### Problem Outputs

```
int total_dollars    /* total dollar value */
int change           /* leftover change    */
```

#### Additional Program Variables

```
int total_cents      /* total value in cents */
```

### DESIGN

#### INITIAL ALGORITHM

- 1. Get and display the customer's initials.
- 2. Get the count of each kind of coin.
- 3. Compute the total value in cents.
- 4. Find the value in dollars and change.
- 5. Display the value in dollars and change.

Steps 3 and 4 may need refinement. Their refinements are:

#### Step 3 Refinement

- 3.1 Find the equivalent value of each kind of coin in pennies and add these values.

#### Step 4 Refinement

- 4.1 total_dollars is the integer quotient of total_cents and 100.
- 4.2 change is the integer remainder of total_cents and 100.

### IMPLEMENTATION

The program is shown in Fig. 2.13. The statements

```
scanf( "%c%c%c", &first, &middle, &last );
printf( "\n%c%c%c, please enter your coin information.\n",
        first, middle, last );
```

copy three data characters into first, middle, and last and display those characters as part of the instructions to the customer.

The statement

```
total_cents = 100 * dollars + 25 * quarters + 10 * dimes +
              5 * nickels + pennies;
```

implements algorithm step 3.1. The statements

```
total_dollars = total_cents / 100;
change = total_cents % 100;
```

implement steps 4.1 and 4.2. The last call to printf displays the results.

### FIGURE 2.13 Supermarket Coin Value Program

```
/*
 * Determines the value of a collection of coins.
 */
#include <stdio.h>
int
main(void)
{
   char first, middle, last; /* input - 3 initials */
   int pennies, nickels; /* input - count of each coin type */
   int dimes, quarters; /* input - count of each coin type */
   int dollars; /* input - count of each coin type */
   int change; /* output - change amount */
   int total_dollars; /* output - dollar amount */
   int total_cents; /* total cents */

   /* Get and display the customer's initials. */
   printf("Type in your 3 initials and press return>");
   scanf("%c%c%c", &first, &middle, &last);
   printf("\n\n%c%c%c, please enter your coin information.\n",
          first, middle, last);

   /* Get the count of each kind of coin. */
   printf("Number of $ coins > ");
   scanf("%d", &dollars);
   printf("Number of quarters > ");
   scanf("%d", &quarters);
   printf("Number of dimes > ");
   scanf("%d", &dimes);
   printf("Number of nickels > ");
   scanf("%d", &nickels);
   printf("Number of pennies > ");
   scanf("%d", &pennies);

   /* Compute the total value in cents. */
   total_cents = 100 * dollars + 25 * quarters + 10 * dimes +
                  5 * nickels + pennies;

   /* Find the value in dollars and change. */
   total_dollars = total_cents / 100;
   change = total_cents % 100;

   /* Display the credit slip with value in dollars and change. */
   printf("\n\n%c%c%c Coin Credit\nDollars: %d\nChange: %d cents\n",
          first, middle, last, total_dollars, change);

   return (0);
}
```

```
Type in your 3 initials and press return> JRH
JRH, please enter your coin information.
Number of $ coins > 2
Number of quarters > 14
Number of dimes > 12
Number of nickels > 25
Number of pennies > 131
JRH Coin Credit
Dollars: 9
Change: 26 cents
```

### TESTING

To test this program, try running it with a combination of coins that yield an exact dollar amount with no leftover change. For example, 1 dollar, 8 quarters, 0 dimes, 35 nickels, and 25 pennies should yield a value of 5 dollars and 0 cents. Then increase and decrease the quantity of pennies by 1 (26 and 24 pennies) to make sure that these cases are also handled properly.

## EXERCISES FOR SECTION 2.5

### Self-Check

- 1. a. Evaluate the following expressions with 7 and 22 as operands.
  - 22 / 7   7 / 22   22 % 7   7 % 22
  - Repeat this exercise for the following pairs of integers:
  - b. 15, 16
  - c. 3, 23
  - d. -3, 16
