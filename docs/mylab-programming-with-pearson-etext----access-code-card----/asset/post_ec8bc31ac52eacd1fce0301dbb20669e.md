
- The || (logical OR, p. 181) operator ensures that either or both of two conditions are true.
- An expression containing && or || operators evaluates only until the truth or falsehood of the expression is known. This performance feature for the evaluation of logical AND and logical OR expressions is called short-circuit evaluation (p. 182).
- The ! (logical NOT, also called logical negation; p. 182) operator enables a programmer to “reverse” the meaning of a condition. The unary logical negation operator is placed before a condition to choose a path of execution if the original condition (without the logical negation operator) is false. In most cases, you can avoid using logical negation by expressing the condition with an appropriate relational or equality operator.
- When used as a condition, any nonzero value implicitly converts to true; zero (0) implicitly converts to false.
- By default, bool values true and false are displayed by cout as 1 and 0, respectively. Stream manipulator boolalpha (p. 183) specifies that the value of each bool expression should be displayed as either the word “true” or the word “false.”

## Section 5.9 Confusing the Equality (==) and Assignment (=) Operators

- Any expression that produces a value can be used in the decision portion of any control statement. If the value of the expression is zero, it’s treated as false, and if the value is nonzero, it’s treated as true.
- An assignment produces a value—namely, the value assigned to the variable on the left side of the assignment operator.

## Section 5.10 Structured Programming Summary

- Any form of control can be expressed in terms of sequence, selection and repetition statements, and these can be combined in only two ways—stacking and nesting.

## Self-Review Exercises

### 5.1 State whether the following are true or false. If the answer is false, explain why.

- a) The default case is required in the switch selection statement.
- b) The break statement is required in the default case of a switch selection statement to exit the switch properly.
- c) The expression ( x > y && a < b ) is true if either the expression x > y is true or the expression a < b is true.
- d) An expression containing the || operator is true if either or both of its operands are true.

### 5.2 Write a C++ statement or a set of C++ statements to accomplish each of the following:

- a) Sum the odd integers between 1 and 99 using a for statement. Use the unsigned int variables sum and count.
- b) Print the value 333.546372 in a 15-character field with precisions of 1, 2 and 3. Print each number on the same line. Left-justify each number in its field. What three values print?
- c) Calculate the value of 2.5 raised to the power 3 using function pow. Print the result with a precision of 2 in a field width of 10 positions. What prints?
- d) Print the integers from 1 to 20 using a while loop and the unsigned int counter variable x. Print only 5 integers per line. [Hint: When x % 5 is 0, print a newline character; otherwise, print a tab character.]
- e) Repeat Exercise 5.2(d) using a for statement.

## Answers to Self-Review Exercises

### 5.1

- a) False. The default case is optional. Nevertheless, it's considered good software engineering to always provide a default case.
- b) False. The break statement is used to exit the switch statement. The break statement is not required when the default case is the last case. Nor will the break statement be required if having control proceed with the next case makes sense.
- c) False. When using the && operator, both of the relational expressions must be true for the entire expression to be true.
- d) True.

### 5.2

- a)
```cpp
unsigned int sum = 0;
for ( unsigned int count = 1; count <= 99; count += 2 )
    sum += count;
```

- b)
```cpp
cout << fixed << left
    << setprecision( 1 ) << setw( 15 ) << 333.546372
    << setprecision( 2 ) << setw( 15 ) << 333.546372
    << setprecision( 3 ) << setw( 15 ) << 333.546372
    << endl;
```
Output is:
333.5 333.55 333.546

- c)
```cpp
cout << fixed << setprecision( 2 ) << setw( 10 ) << pow( 2.5, 3 ) << endl;
```
Output is:
15.63

- d)
```cpp
unsigned int x = 1;
while ( x <= 20 )
{
    if ( x % 5 == 0 )
        cout << x << endl;
    else
        cout << x << '\t';
    ++x;
}
```

- e)
```cpp
for ( unsigned int x = 1; x <= 20; ++x )
{
    if ( x % 5 == 0 )
        cout << x << endl;
    else
        cout << x << '\t';
}
```

### 5.3

- a) Error: The semicolon after the while header causes an infinite loop.
  Correction: Replace the semicolon by a {, or remove both the ; and the }.

- b) Error: Using a floating-point number to control a repetition statement.
  Correction: Use an unsigned int and perform the proper calculation to get the values you desire.
  for ( unsigned int y = 1; y == 10; ++y )
     cout << ( static_cast< double >( y ) / 10 ) << endl;

- c) Error: Missing break statement in the first case.
  Correction: Add a break statement at the end of the first case. This is not an error if you want the statement of case 2: to execute every time the case 1: statement executes.

- d) Error: Improper relational operator used in the loop-continuation condition.
  Correction: Use <= rather than <, or change 10 to 11.

## Exercises

### 5.4

(Find the Code Error) Find the error(s), if any, in each of the following:

- a)
```
for ( unsigned int x = 100, x >= 1; ++x )
   cout << x << endl;
```

- b) The following code should print whether integer value is odd or even:
```
switch ( value % 2 )
{
   case 0:
      cout << "Even integer" << endl;
   case 1:
      cout << "Odd integer" << endl;
}
```

- c) The following code should output the odd integers from 19 to 1:
```
for ( unsigned int x = 19; x >= 1; x += 2 )
   cout << x << endl;
```

- d) The following code should output the even integers from 2 to 100:
```
unsigned int counter = 2;
do
{
   cout << counter << endl;
   counter += 2;
} while ( counter < 100 );
```

### 5.5 (Summing Integers) Write a program that uses a for statement to sum a sequence of integers. Assume that the first integer read specifies the number of values remaining to be entered. Your program should read only one value per input statement. A typical input sequence might be

5 100 200 300 400 500

where the 5 indicates that the subsequent 5 values are to be summed.

### 5.6 (Averaging Integers) Write a program that uses a for statement to calculate the average of several integers. Assume the last value read is the sentinel 9999. For example, the sequence 10 8 11 7 9 9999 indicates that the program should calculate the average of all the values preceding 9999.

### 5.7 (What Does This Program Do?)

```
1 // Exercise 5.7: ex05_07.cpp
2 // What does this program do?
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 unsigned int x; // declare x
10 unsigned int y; // declare y
11
12 // prompt user for input
13 cout << "Enter two integers in the range 1-20: ";
14 cin >> x >> y; // read values for x and y
15
16 for ( unsigned int i = 1; i <= y; ++i ) // count from 1 to y
17 {
18 for ( unsigned int j = 1; j <= x; ++j ) // count from 1 to x
19 cout << '*'; // output
20 // end inner for
21 } // end outer for
22 } // end main
```

### 5.8 (Find the Smallest Integer) Write a program that uses a for statement to find the smallest of several integers. Assume that the first value read specifies the number of values remaining.

### 5.9 (Product of Odd Integers) Write a program that uses a statement to calculate and print the product of the odd integers from 1 to 15.

### 5.10 (Factorials) The factorial function is used frequently in probability problems. Using the definition of factorial in Exercise 4.34, write a program that uses a for statement to evaluate the factorials of the integers from 1 to 5. Print the results in tabular format. What difficulty might prevent you from calculating the factorial of 200?

### 5.11 (Compound Interest) Modify the compound interest program of Section 5.4 to repeat its steps for interest rates 5%, 6%, 7%, 8%, 9% and 10%. Use a for statement to vary the interest rate.

### 5.12 (Drawing Patterns with Nested for Loops) Write a program that uses statements to print the following patterns separately, one below the other. Use for loops to generate the patterns. All asterisks (*) should be printed by a single statement of the form cout << '*'; (this causes the asterisks to print side by side). [Hint: The last two patterns require that each line begin with an appropriate number of blanks. Extra credit: Combine your code from the four separate problems into a single program that prints all four patterns side by side by making clever use of nested for loops.]
