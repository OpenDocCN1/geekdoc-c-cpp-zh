less than or equal to the final value, finish. If so, it executes the body of the loop, and then cycles back to the DO statement. Every time the ENDDO statement is encountered, the index is automatically increased by the step. Thus the index acts as a counter. Then, when the index is greater than the final value (finish), the computer automatically exits the loop and transfers control to the line following the ENDDO statement. Note that for nearly all computer languages, including those of Excel and MATLAB, if the step is omitted, the computer assumes it is equal to 1.2

The numerical algorithms outlined in the following pages will be developed exclusively from the structures outlined in Figs. 2.2 through 2.6. The following example illustrates the basic approach by developing an algorithm to determine the roots for the quadratic formula.

# EXAMPLE 2.1 Algorithm for Roots of a Quadratic

Problem Statement. The roots of a quadratic equation

ax² + bx + c = 0

can be determined with the quadratic formula,

x₁ = (-b ± √(b² - 4ac)) / 2a
x₂ = ... (E2.1.1)

Develop an algorithm that does the following:

+   Step 1: Prompts the user for the coefficients, a, b, and c.
+   Step 2: Implements the quadratic formula, guarding against all eventualities (for example, avoiding division by zero and allowing for complex roots).
+   Step 3: Displays the solution, that is, the values for x.
+   Step 4: Allows the user the option to return to step 1 and repeat the process.

Solution. We will use a top-down approach to develop our algorithm. That is, we will successively refine the algorithm rather than trying to work out all the details the first time around.

To do this, let us assume for the present that the quadratic formula is foolproof regardless of the values of the coefficients (obviously not true, but good enough for now). A structured algorithm to implement the scheme is

```
DO
   INPUT a, b, c
   r1 = (-b + SQRT(b**2 - 4ac))/(2a)
   r2 = (-b - SQRT(b**2 - 4ac))/(2a)
   DISPLAY r1, r2
   DISPLAY 'Try again? Answer yes or no'
   INPUT response
   IF response = 'no' EXIT
ENDDO
```