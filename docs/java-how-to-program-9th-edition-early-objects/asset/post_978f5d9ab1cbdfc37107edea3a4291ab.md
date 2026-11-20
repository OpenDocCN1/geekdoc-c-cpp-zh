
## 5.7 break and continue Statements

In addition to selection and repetition statements, Java provides statements break and continue (presented in this section and Appendix O) to alter the flow of control. The preceding section showed how break can be used to terminate a switch statement’s execution. This section discusses how to use break in repetition statements.

### break Statement

The break statement, when executed in a while, for, do...while or switch, causes immediate exit from that statement. Execution continues with the first statement after the control statement. Common uses of the break statement are to escape early from a loop or to skip the remainder of a switch (as in Fig. 5.9). Figure 5.12 demonstrates a break statement exiting a for.

```
1 // Fig. 5.12: BreakTest.java
2 // break statement exiting a for statement.
3
4 public class BreakTest
5 {
6    public static void main( String[] args )
7    {
8       int count; // control variable also used after loop terminates
9
10      for ( count = 1; count <= 10; count++ ) // loop 10 times
11      {
12         if ( count == 5 ) // if count is 5,
13            break; // terminate loop
14
15         System.out.printf( "%d ", count );
16      } // end for
17
18      System.out.printf( "\nBroke out of loop at count = %d\n", count );
19   } // end class BreakTest
```

```
1 2 3 4
Broke out of loop at count = 5
```

Fig. 5.12 | break statement exiting a for statement.

When the if statement nested at lines 11–12 in the for statement (lines 9–15) detects that count is 5, the break statement at line 12 executes. This terminates the for statement, and the program proceeds to line 17 (immediately after the for statement), which displays a message indicating the value of the control variable when the loop terminated. The loop fully executes its body only four times instead of 10.

### continue Statement

The continue statement, when executed in a while, for or do...while, skips the remaining statements in the loop body and proceeds with the next iteration of the loop. In while and do...while statements, the program evaluates the loop-continuation test immediately after the continue statement executes. In a for statement, the increment expression executes, then the program evaluates the loop-continuation test.

```
1 // Fig. 5.13: ContinueTest.java
2 // continue statement terminating an iteration of a for statement.
3
4 public class ContinueTest
5 {
6    public static void main( String[] args )
7    {
8       for ( int count = 1; count <= 10; count++ ) // loop 10 times
9       {
10          if ( count == 5 ) // if count is 5,
11             continue; // skip remaining code in loop
12          System.out.printf( "%d ", count );
13       } // end for
14
15       System.out.printf( "\n%s\n", "Used continue to skip printing 5" );
16    } // end main
17 } // end class ContinueTest
```

```
1 2 3 4 6 7 8 9 10
Used continue to skip printing 5
```

Fig. 5.13 | continue statement terminating an iteration of a for statement.

Figure 5.13 uses continue to skip the statement at line 12 when the nested if (line 9) determines that count's value is 5. When the continue statement executes, program control continues with the increment of the control variable in the for statement (line 7).

In Section 5.3, we stated that while could be used in most cases in place of for. This is not true when the increment expression in the while follows a continue statement. In this case, the increment does not execute before the program evaluates the repetition-continuation condition, so the while does not execute in the same manner as the for.

> **Software Engineering Observation 5.4**
> Some programmers feel that break and continue violate structured programming. Since the same effects are achievable with structured programming techniques, these programmers do not use break or continue.

> **Software Engineering Observation 5.5**
> There's a tension between achieving quality software engineering and achieving the best-performing software. Sometimes one of these goals is achieved at the expense of the other. For all but the most performance-intensive situations, apply the following rule of thumb: First, make your code simple and correct; then make it fast and small, but only if necessary.

## 5.8 Logical Operators

The if, if...else, while, do...while and for statements each require a condition to determine how to continue a program's flow of control. So far, we've studied only simple conditions, such as count < 10, number != sentinelValue and total > 1000. Simple conditions are expressed in terms of the relational operators >, <, >= and <= and the equality operators == and !=, and each expression tests only one condition. To test multiple conditions in the process of making a decision, we performed these tests in separate statements or in nested if or if...else statements. Sometimes control statements require more complex conditions to determine a program's flow of control.

Java's logical operators enable you to form more complex conditions by combining simple conditions. The logical operators are && (conditional AND), || (conditional OR), & (boolean logical AND), | (boolean logical inclusive OR), ^ (boolean logical exclusive OR) and ! (logical NOT). [Note: The && and || operators are also bitwise operators when they're applied to integral operands. We discuss the bitwise operators in Appendix N.]

### Conditional AND (&&) Operator

Suppose we wish to ensure at some point in a program that two conditions are both true before we choose a certain path of execution. In this case, we can use the && (conditional AND) operator, as follows:

```
if ( gender == FEMALE && age >= 65 )
```

```
++seniorFemales;
```

This if statement contains two simple conditions. The condition gender == FEMALE compares variable gender to the constant FEMALE to determine whether a person is female. The condition age > 65 might be evaluated to determine whether a person is a senior citizen. The if statement considers the combined condition

```
gender == FEMALE && age > 65
```

which is true if and only if both simple conditions are true. In this case, the if statement's body increments seniorFemales by 1. If either or both of the simple conditions are false, the program skips the increment. Some programmers find that the preceding combined condition is more readable when redundant parentheses are added, as in:

```
( gender == FEMALE ) && ( age >= 65 )
```

The table in Fig. 5.14 summarizes the && operator. The table shows all four possible combinations of false and true values for expression1 and expression2. Such tables are called truth tables. Java evaluates to false or true all expressions that include relational operators, equality operators or logical operators.

| expression1 | expression2 | expression1 && expression2 |
|---|---|---|
| false | false | false |
| false | true | false |
| true | false | false |
| true | true | true |

Fig. 5.14 | && (conditional AND) operator truth table.

### Conditional OR (||) Operator

Now suppose we wish to ensure that either or both of two conditions are true before we choose a certain path of execution. In this case, we use the || (conditional OR) operator, as in the following program segment:

```
if ( ( semesterAverage >= 90 ) || ( finalExam >= 90 ) )
```

```
System.out.println( "Student grade is A" );
```

This statement also contains two simple conditions. The condition semesterAverage >= 90 evaluates to determine whether the student deserves an A in the course because of a solid performance throughout the semester. The condition finalExam >= 90 evaluates to determine whether the student deserves an A in the course because of an outstanding performance on the final exam. The if statement then considers the combined condition

```
`( semesterAverage > 90 ) || ( finalExam >= 90 )`
```

and awards the student an A if either or both of the simple conditions are true. The only time the message “Student grade is A” is not printed is when both of the simple conditions are false. Figure 5.15 is a truth table for operator conditional OR (||). Operator && has a higher precedence than operator ||. Both operators associate from left to right.

| expression1 | expression2 | expression1 \|\| expression2 |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | true |

Fig. 5.15 | || (conditional OR) operator truth table.

### Short-Circuit Evaluation of Complex Conditions

The parts of an expression containing && or || operators are evaluated only until it’s known whether the condition is true or false. Thus, evaluation of the expression

```
`( gender == FEMALE ) && ( age >= 65 )`
```

stops immediately if gender is not equal to FEMALE (i.e., the entire expression is false) and continues if gender is equal to FEMALE (i.e., the entire expression could still be true if the condition age >= 65 is true). This feature of conditional AND and conditional OR expressions is called short-circuit evaluation.

> **Common Programming Error 5.7**
> In expressions using operator &&, a condition—we’ll call this the dependent condition—may require another condition to be true for the evaluation of the dependent condition to be meaningful. In this case, the dependent condition should be placed after the other condition, or an error might occur. For example, in the expression ( i != 0 ) && ( 10 / i == 2 ), the second condition must appear after the first condition, or a divide-by-zero error might occur.

### Boolean Logical AND (&&) and Boolean Logical Inclusive OR (||) Operators

The boolean logical AND (&&) and boolean logical inclusive OR (||) operators are identical to the && and || operators, except that the && and || operators always evaluate both of their operands, (i.e., they do not perform short-circuit evaluation). So, the expression

```
`( gender == 1 ) && ( age >= 65 )`
```

evaluates age >= 65 regardless of whether gender is equal to 1. This is useful if the right operand of the boolean logical AND or boolean logical inclusive OR operator has a required side effect—a modification of a variable’s value. For example, the expression
