
## EXAMPLE 4.5

The following assignment statements assign values to two type int variables, in_range and is_letter. Variable in_range gets 1 (true) if the value of n is between -10 and 10 excluding the endpoints; is_letter gets 1 (true) if ch is an uppercase or a lowercase letter.

```c
in_range = (n > -10 && n < 10);
is_letter = ('A' <= ch && ch <= 'Z') ||
('a' <= ch && ch <= 'z');
```

The expression in the first assignment statement is true if n satisfies both the conditions listed (n is greater than -10 and n is less than 10); otherwise, the expression is false.

The expression in the second assignment statement uses the logical operators &&, ||. The subexpression before || is true if ch is an uppercase letter; the subexpression after || is true if ch is a lowercase letter. Consequently, is_letter gets 1 (true) if either subexpression is true (that is, ch is a letter); otherwise, is_letter gets 0 (false). You can delete the parentheses without affecting the order of operator evaluation, since && has higher precedence than ||.

## EXAMPLE 4.6

The statement below assigns the value 1 (true) to even (type int) if n is an even number:

```c
even = (n % 2 == 0);
```

Because all even numbers are divisible by 2, the remainder of n divided by 2 (n % 2 in C) is 0 when n is an even number. The expression in parentheses compares the remainder to 0, so its value is 1 (true) when the remainder is 0 and its value is 0 (false) when the remainder is nonzero.

## Complementing a Condition

You have seen how to complement a logical expression by preceding it with the symbol !. You can also complement a simple condition by just changing its operator.

## EXAMPLE 4.7

Two forms of the complement of the condition `item == SENT` are `! (item == SENT)` and `item != SENT`.

The form on the right is obtained by changing the equality operator (that is, changing `==` to `!=`).

Usually, changing the equality or relational operator to complement a simple condition is easy to do. The relational operator <= should be changed to >, < should be changed to >=, and so on. Use the ! operator with more complicated expressions.

## EXAMPLE 4.8

The condition

```c
status == 'S' && age > 25
```

is true for a single person over 25. The complement of this condition is

```c
!(status == 'S' && age > 25)
```

### DeMorgan's Theorem

DeMorgan's theorem gives us a way of simplifying the logical expression above. DeMorgan's theorem states

- The complement of expr1 && expr2 is written as comp1 || comp2, where comp1 is the complement of expr1, and comp2 is the complement of expr2.
- The complement of expr1 || expr2 is written as comp1 && comp2, where comp1 is the complement of expr1, and comp2 is the complement of expr2.

Using DeMorgan's theorem, we can write the complement of

```c
age > 25 && (status == 'S' || status == 'D')
```

as

```c
age <= 25 || (status != 'S' && status != 'D')
```

The original condition is true for anyone who is over 25, and is either single or divorced. The complement would be true for anyone who is 25 or younger, or for anyone who is currently married.

## EXERCISES FOR SECTION 4.2

### Self-Check

- 1. Assuming x is 15.0 and y is 25.0, what are the values of the following conditions?

```c
x != y
x < x
x >= y - x
x == y + x - y
```

- 2. Evaluate each of the following expressions if a is 6, b is 9, c is 14, and flag is 1. Which parts of these expressions are not evaluated due to short-circuit evaluation?
  - a. c == a + b || !flag
  - b. a != 7 && flag || c >= 6
  - c. !(b <= 12) && a % 2 == 0
  - d. !(a > 5) || c < a + b

- 3. Step-by-step evaluation of expression 4 in Example 4.2.
- 4. Complement each expression in Exercise 2. Use DeMorgan's theorem if applicable.
- 5. What value is assigned to the type int variable ans in this statement if the value of p is 100 and q is 50?
  `ans = (p > 95) + (q < 95);`

This statement is not shown as an example of a reasonable assignment statement, rather, it is a sample of a statement that makes little sense to the reader. The statement is still legal and executable in C, however, because C uses integers to represent the logical values true and false.

### Programming

- 1. Write an expression to test for each of the following relationships.
  - a. age is from 18 to 21 inclusive.
  - b. water is less than 1.5 and also greater than 0.1.
  - c. year is divisible by 4. (Hint. Use %.)
  - d. speed is not greater than 55.
  - e. y is greater than x and less than z.
  - f. w is either equal to 6 or not greater than 3.

- 2. Write assignment statements for the following:
  - a. Assign a value of 0 to between if n is less than -k or greater than +k; otherwise, assign a value 1.
  - b. Assign a value of 1 to divisor if digit is a divisor of num; otherwise, assign a value of 0.
  - c. Assign a value of 1 to lowercase if ch is a lowercase letter; otherwise, assign a value of 0.

## 4.3 The if Statement

You now know how to write a C expression that is the equivalent of a question such as “Is resting heart rate more than 75 beats per minute?” Next, we need to investigate a way to use the value of the expression to select a course of action. In C, the if statement is the primary selection control structure.

### if Statement with Two Alternatives

The if statement

```c
if (rest_heart_rate > 75)
    printf("Keep up your exercise program!\n");
else
    printf("Your heart is doing well!\n");
```

selects one of the two calls to printf. It selects the statement following the parenthesized condition if the condition evaluates to 1 (true) (that is, if rest_heart_rate is greater than 75), or it selects the statement following else if the condition evaluates to 0 (false) (if rest_heart_rate is not greater than 75).

flowchart a diagram that shows the step-by-step execution of a control structure

Figure 4.4a is a flowchart of the preceding if statement. A flowchart is a diagram that uses boxes and arrows to show the step-by-step execution of a control structure. A diamond-shaped box in a flowchart represents a decision. There is always one path into a decision and there are two paths out (labeled true and false). A rectangular box represents an assignment statement or a process.

Figure 4.4a shows that the condition (rest_heart_rate > 75) is evaluated first. If the condition is true, program control follows the arrow labeled true, and the display statement on the right is executed. If the condition is false, program control follows the arrow labeled false, and the display statement on the left is executed.

Figure 4.5 shows a program that uses this if statement.

### FIGURE 4.4 Flowcharts of if Statements with (a) Two Alternatives and (b) One Alternative

![](img/e2e5ec857f54673e4aa2136a3f11f564_206_0.png)

### FIGURE 4.5 Program Using an if Statement for Selection

```c
/* Displays message about heart rate. */
#include <stdio.h>

int main(void)
{
   int pulse;         /* resting pulse rate for 10 secs */
   int rest_heart_rate; /* resting heart rate for 1 minute */

   /* Enter your resting pulse rate */
   printf("Take your resting pulse for 10 seconds.\n");
   printf("Enter your pulse rate and press return> ");
   scanf("%d", &pulse);

   /* Calculate resting heart rate for minute */
   rest_heart_rate = pulse * 6;
   printf("Your resting heart rate is %d.\n", rest_heart_rate);

   /* Display message based on resting heart rate */
   if (rest_heart_rate > 75)
      printf("Keep up your exercise program!\n");
   else
      printf("Your heart is doing well!\n");

   return (0);
}
```

### Sample Run 1
Take your resting pulse for 10 seconds.
Enter your pulse rate and press return> 13
Your resting heart rate is 78.
Keep up your exercise program!

### Sample Run 2
Take your resting pulse for 10 seconds.
Enter your pulse rate and press return> 9
Your resting heart rate is 54.
Your heart is doing well!

### if Statement with One Alternative

The if statement in the last section has two alternatives but executes only one for a given value of rest_heart_rate. You also can write if statements with a single alternative that executes only when the condition is true.

The if statement diagrammed in Fig. 4.4b

```c
/* Multiply Product by a nonzero x */
if (x != 0.0)
    product = product * x;
```

has one alternative, which is executed only when x is not zero. It causes product to be multiplied by x and the new value to be saved in product, replacing the old value. If x is zero, the multiplication is not performed.

### A Comparison of One and Two Alternative if Statements

### EXAMPLE 4.9

The if statement below has two alternatives.

```c
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
else
    printf("Frigate\n");
```

It displays either Cruiser or Frigate, depending on the character stored in the type char variable csr_or_frgt.

### EXAMPLE 4.10

The if statement that follows has one alternative; it displays the message Cruiser only when csr_or_frgt has the value 'C'. Regardless of whether Cruiser is displayed or not, the message Combat ship is displayed.

```c
if (csr_or_frgt == 'C')
    printf("Cruiser\n");
printf("Combat ship\n");
```

### EXAMPLE 4.11

The program fragment

```c
if csr_or_frgt == 'C'        /* error - missing parentheses */
    printf("Cruiser\n");
printf("Combat ship\n");
```

is an incorrect version of the if statement in Example 4.10. The missing parentheses around the condition is a syntax error that will be detected (and possibly corrected) by the compiler.
