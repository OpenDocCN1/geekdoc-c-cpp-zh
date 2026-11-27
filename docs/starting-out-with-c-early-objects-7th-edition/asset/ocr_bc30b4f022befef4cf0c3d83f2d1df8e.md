# 6.1 Modular Programming

CONCEPT: A program may be broken up into a set of manageable functions, or modules. This is called modular programming.

A function is a collection of statements that performs a specific task. So far you have used functions in two ways: 1) you have created function called main in every program you've written, and 2) you have called library functions such as pow and sqrt. In this chapter you will learn how to create your own functions that can be used like library functions.

Functions are commonly used to break a problem down into small manageable pieces, or modules. Instead of writing one long function that contains all of the instructions necessary to solve a problem, several smaller functions can be written, with each one solving a specific part of the problem. These small functions can then be executed in the desired order to solve the problem. This approach is called top-down program design. It can be used to solve large problems by dividing them into several smaller problems that are more easily solved.

Figure 6-1 illustrates this idea by comparing two programs, one that uses a single module containing all of the statements necessary to solve a problem, and another that divides the problem into a set of smaller problems, each handled by a separate function.

Figure 6-1