
18. Redo Programming Project 16 drawing a line graph. The first line should begin at the height representing the first budget category value and end at the height representing the second budget category value; the second line should begin at the height representing the second budget category value and end at the height representing the third budget category value; and so on.

## Selection Structures: if and switch Statements

### CHAPTER OBJECTIVES

- To become familiar with the three kinds of control structures: sequence, selection, and repetition
- To understand compound statements
- To learn how to compare numbers and characters
- To learn how to use the relational, equality, and logical operators to write expressions that are true or false
- To learn how to write selection statements that choose between two alternatives in a program using the if statement
- To learn how to implement decisions in algorithms using the if statement
- To understand how to select among more than two alternatives by nesting if statements
- To learn how to use the switch statement as another technique for selecting among multiple alternatives

This chapter begins your study of statements that control the flow of program execution. You will learn to use if and switch statements to select one statement group to execute from many alternatives. First, the chapter discusses conditions and logical expressions because the if statement relies on them. The case studies in this chapter emphasize reusing solutions to prior problems to speed up the problem-solving process. You will also learn how to trace an algorithm or program to verify that it does what you expect.

### 4.1 Control Structures

**control structure** a combination of individual instructions integrated into a single logical unit with one entry point and one exit point

Control structures control the flow of execution in a program or function. The C control structures enable you to combine individual instructions into a single logical unit with one entry point and one exit point. Instructions are organized into three kinds of control structures to control execution flow: sequence, selection, and repetition. Until now we have been using only sequential flow. A compound statement, written as a group of statements bracketed by { and }, is used to specify sequential flow.

**compound statement** a group of statements bracketed by { and } that are executed sequentially

```
{
 statement1;
 statement2;
 .
 .
 .
 statementn;
}
```

Control flows from statement1 to statement2, and so on. You have been using compound statements all along—a function body consists of a single compound statement.

**selection control structure** a control structure that chooses among alternative program statements

This chapter describes the C control structures for selection, and Chapter 5 covers the control structures for repetition. Some problem solutions require steps with two or more alternative courses of action. A selection control structure chooses which alternative to execute.

### 4.2 Conditions

A program chooses among alternative statements by testing the value of key variables. For example, one indicator of the health of a person’s heart is the resting heart rate. Generally, a resting rate of 75 beats per minute or less indicates a healthy heart, but a resting heart rate over 75 indicates a potential problem. A program that gets a person’s resting heart rate as data should compare that value to 75 and display a warning message if the rate is over 75.

If `rest_heart_rate` is a type `int` variable, the expression

```
rest_heart_rate > 75
```

performs the necessary comparison and evaluates to 1 (true) when `rest_heart_rate` is over 75; the expression evaluates to 0 (false) if `rest_heart_rate` is not greater than 75. Such an expression is called a **condition** because it establishes a criterion for either executing or skipping a group of statements.

> condition an expression that is either false (represented by 0) or true (usually represented by 1)

#### Relational and Equality Operators

Most conditions that we use to perform comparisons will have one of these forms:

- variable relational-operator variable
- variable relational-operator constant
- variable equality-operator variable
- variable equality-operator constant

**TABLE 4.1 Relational and Equality Operators**

| Operator | Meaning | Type |
|---|---|---|
| `<` | less than | relational |
| `>` | greater than | relational |
| `<=` | less than or equal to | relational |
| `>=` | greater than or equal to | relational |
| `==` | equal to | equality |
| `!=` | not equal to | equality |

EXAMPLE 4.1 Table 4.2 shows some sample conditions in C. Each condition is evaluated assuming these variable and constant macro values:

| x | power | MAX_POW | y | item | MIN_ITEM | mom_or_dad | num | SENTINEL |
|---|---|---|---|---|---|---|---|---|
| -5 | 1024 | 1024 | 7 | 1.5 | -999.0 | 'M' | 999 | 999 |

| Operator | Condition | English Meaning | Value |
|---|---|---|---|
| <= | x <= 0 | x less than or equal to 0 | 1 (true) |
| < | power < MAX_POW | power less than MAX_POW | 0 (false) |
| >= | x >= y | x greater than or equal to y | 0 (false) |
| > | item > MIN_ITEM | item greater than MIN_ITEM | 1 (true) |
| == | mom_or_dad == 'M' | mom_or_dad equal to 'M' | 1 (true) |
| != | num != SENTINEL | num not equal to SENTINEL | 0 (false) |

#### Logical Operators

With the three logical operators—&& (and), || (or), ! (not)—we can form more complicated conditions or **logical expressions**. Examples of logical expressions formed with these operators are

```
salary < MIN_SALARY || dependents > 5
temperature > 90.0 && humidity > 0.90
n >= 0 && n <= 100
0 <= n && n <= 100
```

logical expression an expression that uses one or more of the logical operators && (and), || (or), ! (not)

The first logical expression determines whether an employee is eligible for special scholarship funds. It evaluates to 1 (true) if **either** the condition
salary < MIN_SALARY
or the condition
dependents > 5
is true.

The second logical expression describes an unbearable summer day, with temperature and humidity both in the nineties. The expression evaluates to true only when **both** conditions are true. The last two expressions are equivalent and evaluate to true if n lies between 0 and 100 inclusive.

**logical complement (negation)** the complement of a condition has the value 1 (true) when the condition's value is 0 (false), the complement of a condition has the value 0 (false) when the condition's value is nonzero (true)

The third logical operator, ! (not), has a single operand and yields the logical complement, or negation, of its operand (that is, if the variable positive is nonzero (true), !positive is 0 (false) and vice versa). The logical expression

```
! ( 0 <= n && n <= 100 )
```

is the complement of the last expression in the list above. It evaluates to 1 (true) when n does not lie between 0 and 100 inclusive.

Table 4.3 shows that the && operator (and) yields a true result only when both its operands are true. Table 4.4 shows that the || operator (or) yields a false result only when both its operands are false. Table 4.5 shows the ! operator (not).

Tables 4.3 through 4.5 show that the result is always 0 or 1 when C evaluates a logical expression. However, C accepts any nonzero value as a representation of true. For now, we will always use the integer 1 when we need the value true, but knowing how C really views logical expressions will help you understand why some common mistakes that you may make will not be seen by the C compiler as syntax errors.

| operand1 | operand2 | operand1 && operand2 |
|---|---|---|
| nonzero (true) | nonzero (true) | 1 (true) |
| nonzero (true) | 0 (false) | 0 (false) |
| 0 (false) | nonzero (true) | 0 (false) |
| 0 (false) | 0 (false) | 0 (false) |

| operand1 | operand2 | operand1 || operand2 |
|---|---|---|
| nonzero (true) | nonzero (true) | 1 (true) |
| nonzero (true) | 0 (false) | 1 (true) |
| 0 (false) | nonzero (true) | 1 (true) |
| 0 (false) | 0 (false) | 0 (false) |

| operand1 | !operand1 |
|---|---|
| nonzero (true) | 0 (false) |
| 0 (false) | 1 (true) |
