
## Key Terms

- Boolean expression 92
- bool data type 92
- Boolean value 92
- break statement 119
- conditional operator 113
- dangling else ambiguity 101
- debugging 124
- fall-through behavior 119
- flowchart 94
- operator associativity 123
- operator precedence 122
- selection statement 92
- short-circuit operator 113
- ternary operator 122

## CHAPTER SUMMARY

- 1. A **bool** type variable can store a **true** or **false** value.
- 2. Internally, C++ uses 1 to represent **true** and 0 for **false**.
- 3. If you display a **bool** value to the console, 1 is displayed if the value is **true** and 0 if the value is **false**.
- 4. In C++, you can assign a numeric value to a **bool** variable. Any nonzero value evaluates to **true** and zero value evaluates to **false**.
- 5. The relational operators (<, <=, ==, !=, >, >=) yield a Boolean value.
- 6. The equality testing operator is two equal signs (==), not a single equal sign (=). The latter symbol is for assignment.
- 7. **Selection statements** are used for programming with alternative courses of actions. There are several types of selection statements: **if** statements, two-way **if-else** statements, nested **if** statements, multi-way **if-else** statements, **switch** statements, and conditional expressions.
- 8. The various **if** statements all make control decisions based on a **Boolean expression**. Based on the **true** or **false** evaluation of the expression, these statements take one of two possible courses.
- 9. The Boolean operators &&, ||, and ! operate with Boolean values and variables.
- 10. When evaluating p1 && p2, C++ first evaluates p1 and then evaluates p2 if p1 is **true**; if p1 is **false**, it does not evaluate p2. When evaluating p1 || p2, C++ first evaluates p1 and then evaluates p2 if p1 is **false**; if p1 is **true**, it does not evaluate p2. Therefore, && is referred to as the **conditional** or **short-circuit AND** operator, and || is referred to as the **conditional** or **short-circuit OR** operator.
- 11. The **switch** statement makes control decisions based on a switch expression.
- 12. The keyword **break** is optional in a **switch** statement, but it is normally used at the end of each case in order to skip the remainder of the **switch** statement. If the **break** statement is not present, the next **case** statement will be executed.
- 13. The operators in expressions are evaluated in the order determined by the rules of parentheses, **operator precedence**, and **operator associativity**.
- 14. Parentheses can be used to force the order of evaluation to occur in any sequence.
- 15. Operators with higher precedence are evaluated earlier. For operators of the same precedence, their associativity determines the order of evaluation.
- 16. All binary operators except assignment operators are left-associative; assignment operators are right-associative.

## Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

## PROGRAMMING EXERCISES

> Note
> For each exercise, carefully analyze the problem requirements and design strategies for solving the problem before coding.

> Note
> Before you ask for help, read and understand the program, and trace it using several representative inputs by hand or by using an IDE debugger. You learn how to program by debugging your mistakes.

## Sections 3.3-3.8

### 3.1 (Algebra: solve quadratic equations)

The two roots of a quadratic equation $ax^2 + bx + c = 0$ can be obtained using the following formula:

$r_1 = \frac{-b + \sqrt{b^2 - 4ac}}{2a}$ and $r_2 = \frac{-b - \sqrt{b^2 - 4ac}}{2a}$

$b^2 - 4ac$ is called the discriminant of the quadratic equation. If it is positive, the equation has two real roots. If it is zero, the equation has one root. If it is negative, the equation has no real roots.

Write a program that prompts the user to enter values for $a$, $b$, and $c$ and displays the result based on the discriminant. If the discriminant is positive, display two roots. If the discriminant is 0, display one root. Otherwise, display "The equation has no real roots."

Note that you can use pow(x, 0.5) to compute $\sqrt{x}$. Here are some sample runs.

```
Enter a, b, c: 1.0 3 1 [Enter]
The roots are -0.381966 and -2.61803
```

```
Enter a, b, c: 1 2.0 1 [Enter]
The root is -1
```

```
Enter a, b, c: 1 2 3 [Enter]
The equation has no real roots
```

### 3.2 (Check numbers)

Write a program that prompts the user to enter two integers and checks whether the first number is divisible by the second. Here is a sample run:

![](img/ee1edca5e149dc7b6a059a942086b278_131_0.png)

![](img/ee1edca5e149dc7b6a059a942086b278_131_1.png)

### 3.3 (Algebra: solve 2 x 2 linear equations)

You can use Cramer's rule to solve the following 2 x 2 system of linear equation:

ax + by = e      x = (ed - bf) / (ad - bc)      y = (af - ec) / (ad - bc)
cx + dy = f

Write a program that prompts the user to enter a, b, c, d, e, and f, and displays the result. If ad - bc is 0, report that "The equation has no solution."

![](img/ee1edca5e149dc7b6a059a942086b278_131_2.png)

![](img/ee1edca5e149dc7b6a059a942086b278_131_3.png)

### 3.4 (Check the speed)

Write a program that prompts the user to enter the speed of a vehicle. If speed is less than 20, display too slow; if speed is greater than 80, display too fast; otherwise, display just right.

### 3.5 (Find future dates)

Write a program that prompts the user to enter an integer for today's day of the week (Sunday is 0, Monday is 1, ..., and Saturday is 6). Also, prompt the user to enter the number of days after today for a future day and display the future day of the week. Here is a sample run:

![](img/ee1edca5e149dc7b6a059a942086b278_131_4.png)

![](img/ee1edca5e149dc7b6a059a942086b278_131_5.png)

### 3.6 (Health application: BMI)

Revise Listing 3.2, ComputeAndInterpretBMI.cpp, to let the user enter weight, feet, and inches. For example, if a person is 5 feet, 10 inches, you will enter 5 for feet and 10 for inches. Here is a sample run:

```
Enter weight in pounds: 140
Enter feet: 5
Enter inches: 10
BMI is 20.087702275404553
Normal
```

![](img/ee1edca5e149dc7b6a059a942086b278_132_0.png)

### 3.7 (Sort three integers)

Write a program that prompts the user to enter three integers and display the integers in non-decreasing order.

### 3.8 (Comparing Integers)

Write a program that prompts the user to enter the edges of a triangle and compares them. If all edges are equal, display Equilateral Triangle; if only two edges are equal, display Isosceles Triangle and if none of the edges are equal, display Scalene Triangle.

## Sections 3.9-3.16

### 3.9 (Display the day and remaining hours)

Write a program that prompts the user to enter the day number of a week and hours passed, and displays the day and remaining hours. For example, if the user entered day number 1 and hours passed 20, the program should display Today is Sunday and Remaining Hours: 4. If the user entered day number 7 and hours passed 2, the program should display Today is Saturday and Remaining Hours: 22.

### 3.10 (Game: Multiplication quiz)

Listing 3.4, SubtractionQuiz.cpp, randomly generates a subtraction question. Revise the program to randomly generate a multiplication question with two integers less than 50.

### 3.11 (Loan Interest Rates)

A bank uses the following function to calculate the rate of interest (in percentage) for a particular loan amount (in lakhs of dollars).

\( r(a) = \begin{cases} 15, & \text{if } 0.1 < a \le 1 \\ 13.5, & \text{if } 1 < a \le 5 \\ 12.5, & \text{if } 5 < a \le 10 \\ 11.0, & \text{if } 10 < a \le 50 \end{cases} \)

Write a program that prompts the user to enter the amount of the loan and displays the rate of interest. If the amount is less than $10,000 or more than $500,000, display a message "Loan cannot be provided."

### 3.12 (Game: Even or Odd)

Write a program that lets the user guess whether a randomly generated integer would be even or odd. The program randomly generates an integer and divides it by 2. The integer is even if the remainder is 0, otherwise odd. The program prompts the user to enter a guess and reports whether the guess is correct or incorrect.

### 3.13 (Financial application: compute taxes)

Listing 3.3, ComputeTax.cpp, gives the source code to compute taxes for single filers. Complete Listing 3.3 to give the complete source code.

### 3.14 (Game: Prediction)

Write a program that generates a random two-digit integer. The program prompts the user to predict the generated number by entering a two-digit integer, and then determines the accuracy of the user's prediction according to the following rules:

If the user's prediction matches the generated number exactly, the accuracy is 100%. If one digit in the user's predicted number matches a digit in the generated number, the accuracy is 50%. If none of the digits in user's predicted number matches with the generated number, the accuracy is 0%.

### 3.15 (Game: scissor, rock, paper)

Write a program that plays the popular scissor, rock, paper game. (A scissor can cut a paper, a rock can knock a scissor, and a paper can
