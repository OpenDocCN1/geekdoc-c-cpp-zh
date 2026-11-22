# Chapter 5 Selection

# 5.1 Introduction

The common thing shared by all the programs written so far is that in each of the programs, all the statements from the first statement till the last statement get executed without fail in a serial manner. That is, one after the other. This kind of execution of statements in a program is called sequential execution.

As we proceed towards the real programming world, we do realize that the circumstances which can not be implemented using only sequential execution are in plenty. These programming circumstances require selecting some statements for execution if some condition is satisfied; skipping the block of statements if the condition is not satisfied. Thereby resulting in a change in the order of execution of statements. To be precise, selection of some statements for execution depends on whether a condition is true or false. This kind of execution of statements is called conditional execution or selection.

For instance, suppose we have to write a program to find whether a number n is divisible by 5 or not. The program written for this purpose will have the statement r = n % 5. We know that % is to get the remainder after division of one number by another. Here, the value of r determines whether n is evenly divisible by 5 or not. The program should thus check the value of r. If it finds that r takes 0, it should display that n is divisible by 5. If it takes a non-zero value, the program should display that the number is not divisible by 5. As seen, there is decision-making involved in the program.

C++ provides built-in decision-making structures to implement conditional execution in the form of if statement and its variations, switch statement and conditional operator. Let us now try to follow the syntax of each of these and illustrate each of these with example programs.

# 5.2 The simple if Statement

The syntax of if statement in its simplest form is as follows:

```
if (test-expression)
{
    statements;
}
```