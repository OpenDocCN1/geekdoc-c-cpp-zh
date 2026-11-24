# Exercises

+   1. Write a program that asks the user to type in two integer values. Test these two numbers to determine whether the first is evenly divisible by the second and then display an appropriate message at the terminal.

+   2. Program 6.8A displays the value of the accumulator even if an invalid operator is entered or division by zero is attempted. Fix that problem.

+   3. Modify the print method from the Fraction class so that whole numbers are displayed as such (so the fraction 5/1 should display as simply 5). Also modify the method to display fractions with a numerator of 0 as simply zero.

+   4. Write a program that acts as a simple printing calculator. The program should allow the user to type in expressions of the following form: number operator The program should recognize the following operators: + - * / S E

The s operator tells the program to set the accumulator to the typed-in number, and the E operator tells the program that execution is to end. The arithmetic operations are performed on the contents of the accumulator, with the number that was keyed in acting as the second operand. The following is a sample run showing how the program should operate:

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
2 /            Divide by 2
= 5.000000     Contents of Accumulator
55 -           Subtract 55
= -50.000000
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
401.000000
End of Calculations.
```

Make sure that the program detects division by 0 and also checks for unknown operators. Use the calculator class developed in Program 6.8 for performing your calculations. Note: Remember to use a space character in your scanf format string (e.g., "%f %c") to skip whitespace characters in the input.

+   5. We developed Program 5.9 to reverse the digits of an integer typed in from the terminal. However, this program does not function well if you type in a negative