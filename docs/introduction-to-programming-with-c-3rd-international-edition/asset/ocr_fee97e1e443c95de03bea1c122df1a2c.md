# *6.6 (Display patterns) Write a function to display a pattern as follows:

```
*****************
*****************
*****************
...
```

The function header is

```
void displayPattern(int n)
```

# *6.7 (Financial application: compute the future investment value) Write a function that computes future investment value at a given interest rate for a specified number of years. The future investment is determined using the formula in Programming Exercise 2.23.

Use the following function header:

```
double futureInvestmentValue(
double investmentAmount, double monthlyInterestRate, int years)
```

For example, futureInvestmentValue(10000, 0.05/12, 5) returns 12833.59.

Write a test program that prompts the user to enter the investment amount (e.g., 1000) and the interest rate (e.g., 9%) and prints a table that displays future value for the years from 1 to 30, as shown below:

![](bbox=[0.1, 0.48, 0.73, 0.64])

# 6.8 (Conversions between Millimeters and Inches) Write the following two functions:

```
// Convert from millimeters to inches
double millimetersToInches(double millimeters)
// Convert from inches to millimeters
double inchesToMillimeters(double inches)
```

The formula for the conversion is

```
millimeter = 0.39 * inches
```

Write a test program that invokes these functions to display the following tables:

| Millimeters | Inches | | Inches | Millimeters |
|---|---|---|---|---|
| 2 | 0.078 | | 1 | 55.574 |
| 4 | 0.156 | | 2 | 81.967 |
| ... | | | | |
| 98 | 3.822 | | 49 | 1256.41 |
| 100 | 3.900 | | 50 | 1282.05 |