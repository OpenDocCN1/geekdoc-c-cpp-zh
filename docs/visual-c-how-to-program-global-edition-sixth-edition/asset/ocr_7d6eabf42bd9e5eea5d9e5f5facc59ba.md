to determine whether the student deserves an A in the course because of an outstanding performance on the final exam. The if statement then considers the combined condition

```
(semesterAverage > 90) || (finalExam >= 90)
```

and awards the student an A if either or both of the simple conditions are true. The only time the message “Student grade is A” is not displayed is when both of the simple conditions are false. Figure 6.16 is a truth table for operator conditional OR (||). Operator && has a higher precedence than operator ||. Both operators associate from left to right.

| expression1 | expression2 | expression1 || expression2 |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | true |

Fig. 6.16 || (conditional OR) operator truth table.

# 6.11.3 Short-Circuit Evaluation of Complex Conditions

The parts of an expression containing && or || operators are evaluated only until it’s known whether the condition is true or false. Thus, evaluation of the expression

```
(gender == 'F') && (age > 65)
```

stops immediately if gender is not equal to 'F' (i.e., at that point, it’s certain that the entire expression is false) and continues only if gender is equal to 'F' (i.e., the entire expression could still be true if the condition age > 65 is true). This feature of conditional AND and conditional OR expressions is called short-circuit evaluation.

# Common Programming Error 6.6

In expressions using operator &&, a condition—known as the dependent condition—may require another condition to be true for the evaluation of the dependent condition to be meaningful. In this case, the dependent condition should be placed after the other one, or an error might occur. For example, in the expression (i = 0) && (10 / i == 2), the second condition must appear after the first condition, or a divide-by-zero error might occur.

# 6.11.4 Boolean Logical AND (&) and Boolean Logical OR (|) Operators

The boolean logical AND (&) and boolean logical inclusive OR (|) operators work identically to the && (conditional AND) and || (conditional OR) operators, with one exception—the boolean logical operators always evaluate both of their operands (i.e., they do not perform short-circuit evaluation). Therefore, the expression

```
(gender == 'F') & (age > 65)
```

evaluates age >= 65 regardless of whether gender is equal to 'F'. This is useful if the right operand of the & operator has a required side effect—such as a modification of a variable’s value. For example, the expression