
```
break;
sum = sum + number;
}
cout << "Sum of " << j-1 << " numbers in set-number" << i
<< "= " << sum << endl;
}
return 0;
}
```

## Input-Output

Enter five numbers for set-number1
1
2
3
-4
Sum of 3 numbers in set-number1 = 6
Enter five numbers for set-number2
1
2
3
4
-5
Sum of 4 numbers in set-number2 = 10

## Explanation

In Program 6.13, number, i, j and sum are declared to be variables of int type. The program is to accept two sets of numbers, each set consisting of maximum five numbers and find the sum of +ve numbers in each set before a -ve number is entered. It is important to note that the problem calls for nesting of two loops. The outer loop for selecting each set and the inner loop for enabling us to accept the elements of the set selected by the outer loop. The variables i and j act as the control variables of the outer loop and the inner loop respectively. The variable number is to collect each number of a set and sum to collect the sum of +ve numbers in the sets before a -ve number is entered.
Initially, the outer loop control variable i takes 1 representing the first set. The inner loop control variable j then ranges from 1 to 5 enabling us to accept up to five numbers of the first set and find the sum of the numbers. Importantly, within the inner loop, break statement is enclosed. It gets executed when the number entered is negative. So once a -ve number is entered for the set, the inner loop is prematurely exited. In which case, the variable sum would collect the sum of fewer than intended five numbers of the set. This is repeated even for the second set also.
Since break statement is enclosed within the inner loop, we notice that it causes the premature exit of the inner loop only.

## The continue statement in nested loops:

We have also understood the working of the continue statement in relation to a single loop. Many programming circumstances call for its usage even when the loops are nested. It is important to note that the continue statement also affects only the loop in which it is enclosed.

## continue statement enclosed in inner loop:

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        if (test-expression3)
            continue;
        statements-2;
    }
    statements-1;
}
```

## continue statement enclosed in outer loop:

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        statements-2;
    }
    if (test-expression3)
        continue;
}
statements;
```

## Program 6.14 To Illustrate continue Statement in the Case of Nested Loops

```
#include <iostream.h>
int main(void)
{
    int number, i, j, sum, count;
    for(i = 1; i <= 2; i++)
    {
        sum = 0;
        count = 0;
        cout << "Enter five numbers for set-number" << i << endl;
        for(j = 1; j <= 5; j++)
        {
            cin >> number;
            if (number < 0)
                continue;
            count++;
            sum = sum + number;
        }
        cout << "sum of " << count << " +ve numbers in set-number"
        << i << " = " << sum << endl;
    }
    return 0;
}
```

## Input-Output

Enter five numbers for set-number1
1
2
3
-4
5

sum of +ve numbers in set-number1 = 11

Enter five numbers for set-number2
1
2
-3
-4
5

sum of +ve numbers in set-number2 = 8

## Explanation

In Program 6.14, number, i, j and sum are declared to be variables of int type. The program is to accept two sets of numbers, each set consisting of maximum five numbers and find the sum of only +ve numbers in each set ignoring –ve numbers, if any. As in the case of the Program 6.13, the problem calls for nesting of two loops: the outer loop for selecting each set and the inner loop for enabling us to accept the elements of the set selected by the outer loop. The variables i and j act as the control variables of the outer loop and the inner loop respectively. The variable number is to collect each number of a set and the variable sum collects the sum of only +ve numbers in the sets ignoring –ve numbers, if any. Initially, the outer loop control variable i takes 1 representing the first set. The inner loop control variable j then ranges from 1 to 5 enabling us to accept up to five numbers of the first set and find the sum of the positive numbers. Importantly, within the inner loop, continue statement is enclosed. It gets executed when the number entered is negative. So once a –ve number is entered for the set, the statements following it in the inner loop are skipped and the control goes back to the beginning of the inner loop itself. The variable sum would collect the sum of fewer than intended five numbers of the set in case negative numbers are entered. This is repeated for the remaining four sets also. Since continue statement is enclosed within the inner loop, we notice that it affects the inner loop only.

## SUMMARY

- Repeated execution of a block of statements is called looping or iteration.
- Initialization, condition and updation are the three components required to construct a valid loop. More importantly, all of the three things should have at least one variable in common.
- C++ provides three looping structures, namely for loop, while loop and do-while loop.
- for loop and while loop are pre-tested loops, whereas do-while loop is the post-tested loop.
- In the case of `do-while` loop, the statements in the body of the loop are guaranteed to get executed once, which is not guaranteed in the former looping structures.
- When we know the number of iterations in advance for loop is preferable because of its simple structure.
- Loops can be nested, i.e. one loop can be used within the other. In this case, the inner loop completes for each value of the outer loop variable. In essence, nested loops implement repetition of execution of statements.
- The `break` statement when used within a loop causes the premature exit of the loop. More importantly, it should be associated with an `if` statement.
- The `continue` statement when used in a loop causes the skipping of the statements, which follow it for some iterations and the loop completes. The `continue` statement should also be associated with an `if` statement.

## REVIEW QUESTIONS

- 6.1 What is the need for looping?
- 6.2 Differentiate between selection and looping.
- 6.3 How do you construct a loop with the help of `if` and `goto` statements?
- 6.4 Mention the three necessary things required to construct a loop.
- 6.5 What will be the output of the following program:

```
int main(void)
{
    int i;
    for(i = 1; i < 10; i--)
    {
        cout << i;
        return 0;
    }
}
```

- 6.6 Explain `for` loop with its syntax.
- 6.7 Explain `while` loop with its syntax.
- 6.8 Explain `do-while` loop.
- 6.9 Differentiate between `while` loop and `do-while` loop.
- 6.10 Why do we need to nest loops?
- 6.11 Differentiate between `break` and `continue` statements.

## True or False Questions

- 6.1 Initialization, condition and updation all the three are a must to construct a loop.
- 6.2 A test-expression is always associated with a loop.
- 6.3 Absence of the updation statement leads to infinite loop.
- 6.4 `while` loop executes at least once.
- 6.5 `for` loop is a post-tested looping structure.
- 6.6 Do-while loop does not execute the block even once.
- 6.7 for loop can be nested within while loop.
- 6.8 break statement causes the premature exit of the loop in which it is enclosed.
- 6.9 continue statement can be used only within a loop.
- 6.10 for (i = 0; i < 9; i++).
  ```
  {
      continue;
  }
  ```
  is a valid statement.
- 6.11 Both break and continue statements should be associated with an if statement.
- 6.12 continue statement also terminates a loop prematurely.

## PROGRAMMING EXERCISES

- 6.1 Write a program to find the factorial of a number.
  Example
  Input = 4, Output = 24
- 6.2 Write a program to find whether a number is an Armstrong number or not.
  (A number is said to be an Armstrong number if the sum of the cubes of the digits of the number is equal to the number itself. Example: 153 = 1^3 + 5^3 + 3^3 = 1 + 125 + 27).
- 6.3 Write a program to find the sum of the digits of a multiple digit integer.
  Example Input = 2345, Output = 14
- 6.4 Write a program to generate all the integers in the range m and n divisible by the integer d.
- 6.5 Write a program to generate all the divisors of an integer n.
- 6.6 Write a program to find the number of occurrences of a digit in a number.
- 6.7 Write a program to reverse a given integer.
  Example Input = 2345, Output = 5432
- 6.8 Write a program to find the sum of the sequence:
  1 - 1/2 + 1/3 - 1/4 + ...
- 6.9 Write a program to find the sum of the sequence:
  1/3 + 3/7 + 5/11 + 7/15 + ...
- 6.10 Write a program to evaluate the sine series:
  sin(x) = x - x^3/3! + x^5/5! - x^7/7! + x^9/9! - ...
