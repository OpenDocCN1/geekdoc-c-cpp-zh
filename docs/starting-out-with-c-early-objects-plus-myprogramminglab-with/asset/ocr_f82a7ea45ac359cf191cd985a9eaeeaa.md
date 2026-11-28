# # CHAPTER 6 Functions

+   6.1 Modular Programming
+   6.2 Defining and Calling Functions
+   6.3 Function Prototypes
+   6.4 Sending Data into a Function
+   6.5 Passing Data by Value
+   6.6 The return Statement
+   6.7 Returning a Value from a Function
+   6.8 Returning a Boolean Value
+   6.9 Using Functions in a Menu-Driven Program
+   6.10 Local and Global Variables
+   6.11 Static Local Variables
+   6.12 Default Arguments
+   6.13 Using Reference Variables as Parameters
+   6.14 Overloading Functions
+   6.15 The exit() Function
+   6.16 Stubs and Drivers
+   6.17 Little Lotto Case Study
+   6.18 Tying It All Together: Glowing Jack-o-lantern

# ## 6.1 Modular Programming

> > CONCEPT: A program may be broken up into a set of manageable functions, or modules. This is called modular programming.

A function is a collection of statements that performs a specific task. So far you have used functions in two ways: 1) you have created a function called main in every program you've written, and 2) you have called library functions such as pow and sqrt. In this chapter you will learn how to create your own functions that can be used like library functions.

Functions are commonly used to break a problem down into small manageable pieces, or modules. Instead of writing one long problem that contains all the statements necessary to solve a problem, several smaller functions can be written, with each one solving a specific part of the problem. These small functions can then be executed in the desired order to solve the problem. This approach is sometimes called divide and conquer because a large problem is divided into several smaller problems that are more easily solved. Figure 6-1 illustrates this idea by comparing two programs, one that uses a single module containing all of the statements necessary to solve a problem, and another that divides a problem into a set of smaller problems, each handled by a separate function.