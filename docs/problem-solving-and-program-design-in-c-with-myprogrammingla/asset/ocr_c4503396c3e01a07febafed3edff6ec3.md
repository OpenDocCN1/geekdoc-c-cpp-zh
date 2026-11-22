Total purchases		$122.00
Student's discount (20%)	24.40
Discounted total		97.60
Sales tax (5%)		4.88
Total			$102.48

Total purchases		$ 24.90
Sales tax (5%)		1.25
Total			$ 26.15

Note: to display a % sign, place two % signs in the format string:
printf("%d%s", SALES_TAX);

+   2. Write a program that calculates the user's body mass index (BMI) and categorize it as underweight, normal, overweight, or obese, based on the following table from the United States Centers for Disease Control:

| BMI | Weight Status |
| --- | --- |
| Below 18.5 | Underweight |
| 18.5–24.9 | Normal |
| 25.0–29.9 | Overweight |
| 30.0 and above | Obese |

To calculate BMI based on weight in pounds (wt_lb) and height in inches (ht_in), use this formula (rounded to tenths):

```
703 × wt_lb
-----------
  ht_in^2
```

+   3. Review the “C in Focus” article entitled “The UNIX Connection” on 221–222. Then write a C program that demonstrates C’s short-circuit evaluation of the && and || operators. Include two user-defined functions, fun1 and fun2. Function fun1 should prompt the user to enter “T” for true or “F” for false. If the user input is “T” fun1 should return 1; otherwise it should return 0. Function fun2 should simply display “fun2 executed” and then return 1. Function main should include two conditional statements: one that displays “Test of && complete” if the && of function calls to fun1 and fun2 is true. The second conditional statement should display “Test of || complete” if the || of function calls to fun1 and fun2 is true (of course, this display will occur on every run since fun2 always returns 1). Before the first conditional statement, display “testing &&”, and before the second, “Testing ||”. Then test your program four times with inputs of T, T, F, T, and F, F. Predict the output of each run before running it to verify your understanding of the short-circuit evaluation of these two operators.