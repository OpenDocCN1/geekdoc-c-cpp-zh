The initialization and increment expressions can be comma-separated lists that enable you to use multiple initialization expressions or multiple increment expressions. For example, although this is discouraged, you could merge the for statement's body in lines 9-11 of Fig. 5.5 into the increment portion of the header for using a comma as follows:

```
for (int number = 2; number <= 20; total += number, number += 2) {
// : // empty statement
}
```

> Good Programming Practice 5.1
> For readability limit the size of control-statement headers to a single line if possible.

# 5.4.2 Application: Compound-Interest Calculations

Next, let's use the for statement to compute compound interest. Consider the following problem:

> A person invests $1,000 in a savings account yielding 5% interest. Assuming that all the interest is left on deposit, calculate and print the amount of money in the account at the end of each year for 10 years. Use the following formula to determine the amounts:
> a = p (1 + r)^n
> where
> p is the original amount invested (i.e., the principal)
> r is the annual interest rate (e.g., use 0.05 for 5%)
> n is the number of years
> a is the amount on deposit at the end of the nth year.

The solution to this problem (Fig. 5.6) involves a loop that performs the indicated calculation for each of the 10 years the money remains on deposit. Lines 6, 7 and 15 in main declare double variables principal, rate and amount. Lines 6–7 initialize principal to 1000.0 and rate to 0.05. Line 15 initializes amount to the result of the compound-interest calculation. Java treats floating-point constants like 1000.0 and 0.05 as type double. Similarly, Java treats whole-number constants like 7 and -22 as type int.

```
// Fig. 5.6: Interest.java
// Compound-interest calculations with for.
public class Interest {
public static void main(String[] args) {
double principal = 1000.0; // initial amount before interest
double rate = 0.05; // interest rate
// display headers
System.out.printf("%s%20s\n", "Year", "Amount on deposit");
```