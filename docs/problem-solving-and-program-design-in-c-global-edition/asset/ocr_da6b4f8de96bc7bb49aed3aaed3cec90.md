This chapter begins your study of statements that control the flow of program execution. You will learn to use if and switch statements to select one statement group to execute from many alternatives. First, the chapter discusses conditions and logical expressions because the if statement relies on them. The case studies in this chapter emphasize reusing solutions to prior problems to speed up the problem-solving process. You will also learn how to trace an algorithm or program to verify that it does what you expect.

# 4.1 Control Structures

control structure
a combination of
individual instructions
integrated into a single logical unit
with one entry point
and one exit point

Control structures control the flow of execution in a program or function. The C control structures enable you to combine individual instructions into a single logical unit with one entry point and one exit point. Instructions are organized into three kinds of control structures to control execution flow: sequence, selection, and repetition. Until now we have been using only sequential flow. A compound statement, written as a group of statements bracketed by { and }, is used to specify sequential flow.

compound statement
a group of statements
bracketed by { and }
that are executed
sequentially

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

selection control structure
a control structure that chooses
among alternative
program statements

This chapter describes the C control structures for selection, and Chapter 5 covers the control structures for repetition. Some problem solutions require steps with two or more alternative courses of action. A selection control structure chooses which alternative to execute.