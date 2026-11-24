
- 7
- 11
- 13
- 17
- 19
- 23
- 29
- 31
- 37
- 41
- 43
- 47

Many methods in the system libraries either return a value of type `BOOL` or take one or more arguments of this type. You’ll see examples of these later in the text.

## The Conditional Operator

Perhaps the most unusual operator in the Objective-C language is one called the _conditional_ operator. Unlike all other operators in Objective-C—which are either unary or binary operators—the conditional operator is a _ternary_ operator; that is, it takes three operands. The two symbols used to denote this operator are the question mark (`?`) and the colon (`:`). The first operand is placed before the `?`, the second between the `?` and the `:`, and the third after the `:`.

The general format of the conditional expression is shown here:

Click here to view code image

```
condition ? expression1 : expression2
```

In this syntax, `condition` is an expression, usually a relational expression, that the Objective-C system evaluates first whenever it encounters the conditional operator. If the result of the evaluation of `condition` is true (that is, nonzero), `expression1` is evaluated and the result of the operation becomes the result of the operation. If `condition` evaluates false (that is, zero), `expression2` is evaluated and its result becomes the result of the operation.

A conditional expression is often used to assign one of two values to a variable, depending on some condition. For example, suppose you have an integer variable `x` and another integer variable `s`. If you want to assign –1 to `s` if `x` is less than 0, and the value of x² to `s` otherwise, you can write the following statement:

```
s = ( x < 0 ) ? -1 : x * x;
```

The condition `x < 0` is first tested when the previous statement is executed. Parentheses are generally placed around the condition expression to aid in the statement’s readability. This is usually not required, though, because the precedence of the conditional operator is very low (lower, in fact, than all other operators but the assignment operators and the comma operator).

If the value of `x` is less than zero, the expression immediately following the `?` is evaluated. This expression is simply the constant integer value –1, which is assigned to the variable `s` if `x` is less than zero.

If the value of `x` is not less than zero, the expression immediately following the `:` is evaluated and assigned to `s`. So, if `x` is greater than or equal to zero, the value of `x * x`, or x², is assigned to `s`.

As another example of the conditional operator, the following statement assigns to the variable max_value the maximum of a and b:

Click here to view code image

```
max_value = ( a > b ) ? a : b;
```

If the expression after the : (the “else” part) consists of another conditional operator, you can achieve the effects of an else if clause. For example, the sign function implemented in Program 6.6 can be written in one program line using two conditional operators, as follows:

Click here to view code image

```
sign = ( number < 0 ) ? -1 : (( number == 0 ) ? 0 : 1);
```

If number is less than zero, sign is assigned the value -1; if number is equal to zero, sign is assigned the value 0; otherwise, it is assigned the value 1. The parentheses around the “else” part of the previous expression are actually unnecessary. This is because the conditional operator associates from right to left, meaning that multiple uses of this operator in a single expression, such as in

```
e1 ? e2 : e3 ? e4 : e5
```

group from right to left and therefore are evaluated as follows:

```
e1 ? e2 : ( e3 ? e4 : e5 )
```

Conditional expressions don’t have to be used on the right side of an assignment; they can be used in any situation in which expressions can be used. This means you can display the sign of the variable number without first assigning it to a variable using an NSLog statement, as shown here:

Click here to view code image

```
NSLog(@"Sign = %i", ( number < 0 ) ? -1 : ( number == 0 ) ? 0 : 1);
```

A non-ANSI extension to the syntax of the conditional operator, which is supported by Xcode, is shown here:

```
condition ? expression
```

In this syntax, condition is evaluated, and if true, then the value of the operation is condition. If condition is false, then the value of the operation is expression.

Logically, this syntax is identical to the following:

Click here to view code image

```
condition ? condition : expression
```

However, in the former case condition will only be evaluated once, whereas in the latter case it could be evaluated twice.

Here’s how you could set the value of result to index if it were nonzero, or to -1 otherwise:

```
result = index ? -1;
```

The conditional operator is very handy when writing preprocessor macros in Objective-C. You can see this in detail in Chapter 12, “The Preprocessor.”

## Exercises

- 1. Write a program that asks the user to type in two integer values. Test these two numbers to determine whether the first is evenly divisible by the second and then display an appropriate message at the terminal.

- 2. Program 6.8A displays the value in the accumulator even if an invalid operator is entered or division by zero is attempted. Fix that problem.

- 3. Modify the print method from the Fraction class so that whole numbers are displayed as such (so the fraction 5/1 should display as simply 5). Also modify the method to display fractions with a numerator of 0 as simply zero.

- 4. Write a program that acts as a simple printing calculator. The program should allow the user to type in expressions of the following form:

```
number operator
```

The program should recognize the following operators:

```
+ - * / S E
```

The S operator tells the program to set the accumulator to the typed-in number, and the E operator tells the program that execution is to end. The arithmetic operations are performed on the contents of the accumulator, with the number that was keyed in acting as the second operand.

The following is a sample run showing how the program should operate:

Click here to view code image

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
/ 2            Divide by 2
= 5.000000     Contents of Accumulator
55 -           Subtract 55
- 50.000000
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
= 401.000000
End of Calculations.
```

Make sure that the program detects division by zero and also checks for unknown operators. Use the Calculator class developed in Program 6.8 for performing your calculations. Note: Remember to use a space character in your scanf format string (for example, "%f %c") to skip whitespace characters in the input.

- 5. We developed Program 5.9 to reverse the digits of an integer typed in from the terminal. However, this program does not function well if you type in a negative number. Find out what happens in such a case, and then modify the program so that negative numbers are correctly handled. By this, we mean that if the number -8645 were typed in, for example, the output of the program should be 5468-.

- 6. Write a program that takes an integer keyed in from the terminal and extracts and displays each digit of the integer in English. So if the user types in 932, the program should display the following:

```
nine
three
two
```

(Remember to display zero if the user types in just 0.) Note: This exercise is a hard one!

- 7. Program 6.10 has several inefficiencies. One inefficiency results from checking even numbers. Because any even number greater than 2 obviously cannot be prime, the program could simply skip all even numbers as possible primes and as possible divisors. The inner for loop is also inefficient because the value of p is always divided by all values of d from 2 through p-1. You can avoid this inefficiency if you add a test for the value of isPrime in the conditions of the for loop. In this manner, you can set up the for loop to continue as long as no divisor is found and the value of d is less than p. Modify Program 6.10 to incorporate these two changes; then run the program to verify its operation.
