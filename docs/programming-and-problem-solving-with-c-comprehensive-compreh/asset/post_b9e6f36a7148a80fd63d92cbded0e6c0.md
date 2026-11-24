
day of the year. The number of the day of the week can be computed as follows: (start day + day of year - 1) % 7

The program should output an error message if the numbers entered are not in the required ranges. The prompt and the error message should make it clear to the user how the numbers must be entered. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly.

- 7. Use functional decomposition to write a C++ program that takes a number in the range of 1 to 365 as input. The number represents the day of the year. The program then outputs the name of the month (assume the year is not a leap year). You can do this by comparing the day of the year to the number of days in the year that precede the start of each month. For example, 59 days precede March, which has 31 days. So, if the day of the year is in the range of 60 through 91, then your program would output March. The program should output an error message if the number entered is not in the required range. The prompt and the error message should make it clear to the user how the number must be entered. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly.

- 8. Use functional decomposition to write a C++ program that takes as input three numbers representing the number of pins knocked down by a bowler in three throws. The rules of bowling are that if the first throw is a strike (all 10 pins knocked down), then the score is equal to those 10 points plus the number knocked down in the next two throws. Thus the maximum score (three strikes) is 30. If the first throw knocks down fewer than 10 pins, but the second throw knocks down the remainder of the 10 pins (a spare), then the score is those 10 points plus the number of pins knocked down on the third throw. If the first two throws fail to knock down all of the pins (a blow), then the score is just the total number of pins knocked down in the first two throws. Your program should output the computed score, and also should check for erroneous input. For example, a throw may be in the range of 0 through 10 points, and the total of the first two throws must be less than or equal to 10, except when the first throw is a strike. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly, and the error messages should be informative.

- 9. Use functional decomposition to write a C++ program that computes a dance competition score. There are four judges who mark the dancers in the range of 0 to 10, and the overall score is the average of the three highest scores (the lowest score is excluded). Your program should output an error message, instead of the average, if any of the scores are not in the correct range. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly, and the error message should indicate clearly which score was invalid.

- 10. Use functional decomposition to write a C++ program that determines the median of three input numbers. The median is the middle number when the three numbers are arranged in order by size. However, the user can input the values in any order, so your program must determine which value is between the other two. For example, if the user enters 41.52 27.18 96.03, then the program would output:

The median of 41.52, 27.18, and 96.03 is 41.52.

Once you have the three-number case working, extend the program to handle five numbers. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly.

## Case Study Follow-Up

- 1. How might you go about choosing values for **weight** and **height** so that the BMI values of 20, 25, and 30 are tested?
- 2. Change the program so that the BMI is rounded. Choose appropriate cases to test the end conditions. Implement your test plan.
- 3. Change the program so that it takes metric values for the weight and height. Go on the Internet to find the correct formula.
- 4. Change the original program so that the height is entered in feet and inches. Prompt for and enter them separately.
- 5. A negative input value for **weight** or **height** was considered an error condition in the BMI program. Are there other values for **weight** or **height** that should be considered error conditions? Explain.

- 1. The word Boolean is a tribute to George Boole, a nineteenth-century English mathematician who described a system of logic using variables with just two values: true and false. (See the “May We Introduce” feature on page 212.)
- 2. The expression is syntactically legal in C++ but results in a pointer comparison, not a string comparison. Pointers are not discussed until Chapter 10.
- 3. In Boolean algebra, the pattern is formalized by a theorem called DeMorgan’s law.

## 6 Looping

### Knowledge Goals
- To understand the flow of control in a loop.
- To understand the differences between count-controlled, event-controlled, and flag-controlled loops.
- To understand counting and summing operations within a loop.
- To know how to choose the correct type of loop for a given problem.

### Skill Goals
- To be able to:
  - Construct syntactically correct While loops.
  - Construct count-controlled, event-controlled, and flag-controlled loops using a While statement.
  - Use the end-of-file condition to control the input of data.
  - Construct counting and summing loops with a While statement.
  - Construct nested While loops.
  - Choose data sets that test a looping program comprehensively.

In Chapter 5, we said that the flow of control in a program can differ from the physical order of the statements. The _physical order_ is the order in which the statements appear in a program; the order in which we want the statements to be executed is called the _logical order_.

The If statement is one way of making the logical order differ from the physical order. Looping control structures are another. A **loop** executes the same statement (simple or compound) over and over, as long as a condition or set of conditions is satisfied.

Loop A control structure that causes a statement or group of statements to be executed repeatedly.

In this chapter, we discuss different kinds of loops and explore how they are constructed using the While statement. We also discuss nested loops (loops that contain other loops) and introduce a notation for comparing the amount of work done by different algorithms.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_350_0.png)

### 6.1 The While Statement

The While statement, like the If statement, tests a condition. Here is the syntax template for the While statement:

### WhileStatement

```
while ( Expression )
Statement
```

Here is an example of one:

```
while (inputVal != 25)
cin >> inputVal;
```

The While statement is a looping control structure. The statement to be executed each time through the loop is called the body of the loop. In the preceding example, the body of the loop is the input statement that reads in a value for inputVal. This While statement says to execute the body repeatedly as long as the input value does not equal 25. The While statement is completed (hence, the loop stops) when inputVal equals 25. The effect of this loop, then, is to consume and ignore all the values in the input stream until the number 25 is read.

Just like the condition in an If statement, the condition in a While statement can be an expression of any simple data type. Nearly always, it is a logical (Boolean) expression; if not, its value is implicitly coerced to type bool (recall that a zero value is coerced to false, and any nonzero value is coerced to true). The While statement says, “If the value of the expression is true, execute the body and then go back and test the expression again. If the expression’s value is false, skip the body.” The loop body is thus executed over and over as long as the expression is true when it is tested. When the expression is false, the program skips the body and execution continues at the statement immediately following the loop. Of course, if the expression is false initially, the body is never executed. FIGURE 6.1 shows the flow of control of the While statement, where Statement1 is the body of the loop and Statement2 is the statement following the loop.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_351_0.png)

FIGURE 6.1 While Statement Flow of Control

The body of a loop can be a compound statement (block), which allows us to execute any group of statements repeatedly. Most often we use While loops in the following form:

```
while (Expression)
```
