
- 4. Change the original program so that the height is entered in feet and inches. Prompt for and enter them separately.

- 5. A negative input value for weight or height was considered an error condition in the BMI program. Are there other values for weight or height that should be considered error conditions? Explain.

## 6 Looping

- To understand the flow of control in a loop.
- To understand the differences between count-controlled, event-controlled, and flag-controlled loops.
- To understand counting and summing operations within a loop.
- To know how to choose the correct type of loop for a given problem.

- **To be able to:**
  - Construct syntactically correct While loops.
  - Construct count-controlled, event-controlled, and flag-controlled loops using a While statement.
  - Use the end-of-file condition to control the input of data.
  - Construct counting and summing loops with a While statement.
  - Construct nested While loops.
  - Choose data sets that test a looping program comprehensively.

Loop: A control structure that causes a statement or group of statements to be executed repeatedly.

In Chapter 5, we said that the flow of control in a program can differ from the physical order of the statements. The physical order is the order in which the statements appear in a program; the order in which we want the statements to be executed is called the logical order. The If statement is one way of making the logical order differ from the physical order. Looping control structures are another. A loop executes the same statement (simple or compound) over and over, as long as a condition or set of conditions is satisfied. In this chapter, we discuss different kinds of loops and explore how they are constructed using the While statement. We also discuss nested loops (loops that contain other loops) and introduce a notation for comparing the amount of work done by different algorithms.

![](img/2f70687b46b1c97cd2f65c31b526af4b_275_0.png)

### 6.1 The While Statement

The While statement, like the If statement, tests a condition. Here is the syntax template for the While statement:

```
While Statement
while ( Expression ) Statement
```

Here is an example of one:

```
while (inputVal != 25)
cin >> inputVal;
```

The While statement is a looping control structure. The statement to be executed each time through the loop is called the body of the loop. In the preceding example, the body of the loop is the input statement that reads in a value for inputVal. This While statement says to execute the body repeatedly as long as the input value does not equal 25. While the statement is completed (hence, the loop stops) when inputVal equals 25. The effect of this loop, then, is to consume and ignore all the values in the input stream until the number 25 is read.

Just like the condition in an If statement, the condition in a While statement can be an expression of any simple data type. Nearly always, it is a logical (Boolean) expression; if not, its value is implicitly coerced to type bool (recall that a zero value is coerced to false, and any nonzero value is coerced to true). The While statement says, “If the value of the expression is true, execute the body and then go back and test the expression again. If the

![](img/2f70687b46b1c97cd2f65c31b526af4b_276_0.png)

### FIGURE 6.1 While Statement Flow of Control

expression's value is false, skip the body.” The loop body is thus executed over and over as long as the expression is true when it is tested. When the expression is false, the program skips the body and execution continues at the statement immediately following the loop. Of course, if the expression is false initially, the body is never executed. FIGURE 6.1 shows the flow of control of the While statement, where Statement1 is the body of the loop and Statement2 is the statement following the loop.

The body of a loop can be a compound statement (block), which allows us to execute any group of statements repeatedly. Most often we use While loops in the following form:

```
while ( Expression )
{
.
.
.
}
```

In this structure, if the expression is true, the entire sequence of statements in the block is executed, and then the expression is checked again. If it is still true, the statements are executed again. The cycle continues until the expression becomes false.

Although in some ways the If and While statements are alike, some fundamental differences distinguish them (see FIGURE 6.2). In the If structure, Statement1 is either skipped or executed exactly once. In the While structure, Statement1 can be skipped, executed once, or executed over and over. The If is used to choose a course of action; the While is used to repeat a course of action.

![](img/2f70687b46b1c97cd2f65c31b526af4b_276_1.png)

### FIGURE 6.2 A Comparison of If and While

- 6.1.1 What is the name of the looping control structure studied in this section? (p. 250)
- 6.1.2 What is the data type of the condition expression used in a While statement? (p. 251)
- 6.1.3 What if the condition expression used in a While statement does not have type bool? (p. 251)
- 6.1.4 An if statement is used to choose a course of action whereas the While statement is used to repeat a course of action. (p. 251)

### 6.2 Phases of Loop Execution

The body of a loop is executed in several phases:

- **Loop entry**: The point at which the flow of control reaches the first statement inside a loop.
- **Iteration**: An individual pass through, or repetition of, the body of a loop.
- **Loop test**: The point at which the While expression is evaluated and the decision is made either to begin a new iteration or to skip to the statement immediately following the loop.
- **Loop exit**: The point at which the repetition of the loop body ends and control passes to the first statement following the loop.
- **Termination condition**: The condition that causes a loop to be exited.

- The moment that the flow of control reaches the first statement inside the loop body is the loop entry.
- Each time the body of a loop is executed, a pass is made through the loop. This pass is called an iteration.
- Before each iteration, control is transferred to the loop test at the beginning of the loop.
- When the last iteration is complete and the flow of control has passed to the first statement following the loop, the program has exited the loop. The condition that causes a loop to be exited is the termination condition. In the case of a While loop, the termination condition is that the While expression becomes false.

Notice that the loop exit occurs at only one point: when the loop test is performed. Even though the termination condition may become satisfied midway through the execution of the loop, the current iteration is completed before the computer checks the While expression again.

The concept of looping is fundamental to programming. In this chapter, we spend some time looking at typical kinds of loops and ways of implementing them with the While statement. These looping situations come up again and again when you are analyzing problems and designing algorithms.

- 6.2.1 What are the four phases of loop execution? (p. 252)

### 6.3 Loops Using the While Statement

- **Count-controlled loop**: A loop that executes a specified number of times.
- **Event-controlled loop**: A loop that terminates when something happens inside the loop body to signal that the loop should be exited.

In solving problems, you will come across two major types of loops: count-controlled loops, which repeat a specified number of times, and event-controlled loops, which repeat until something happens within the loop.

If you are making an angel food cake and the recipe reads, “Beat the mixture 300 strokes,” you are executing a count-controlled loop. If you are making a pie crust and the recipe reads, “Cut with a pastry blender until the mixture resembles coarse meal,” you are executing an event-controlled loop. You don’t know ahead of time the exact number of loop iterations.
