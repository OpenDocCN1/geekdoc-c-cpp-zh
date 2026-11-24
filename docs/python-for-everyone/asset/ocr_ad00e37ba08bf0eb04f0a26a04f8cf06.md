![](bbox=[0.0, 0.0, 0.38, 0.21])

A function packages a computation consisting of multiple steps into a form that can be easily understood and reused. (The person in the image to the left is in the middle of executing the function “make two cups of espresso.”) In this chapter, you will learn how to design and implement your own functions. Using the process of stepwise refinement, you will be able to break up complex tasks into sets of cooperating functions.

# 5.1 Functions as Black Boxes

A function is a named sequence of instructions.

A **function** is a sequence of instructions with a name. You have already encountered several functions. For example, the round function, which was introduced in Chapter 2, contains instructions to round a floating-point value to a specified number of decimal places.

You **call** a function in order to execute its instructions. For example, consider the following program statement:

```
price = round(6.8275, 2) # Sets result to 6.83
```

By using the expression round(6.8275, 2), your program calls the round function, asking it to round 6.8275 to two decimal digits. The instructions of the round function execute and compute the result. The round function **returns** its result back to where the function was called and your program resumes execution (see Figure 1).

Arguments are supplied when a function is called.

When another function calls the round function, it provides “inputs”, such as the values 6.8275 and 2 in the call round(6.8275, 2). These values are called the **arguments** of the function call. Note that they are not necessarily inputs provided by a human user. They are simply the values for which we want the function to compute a result. The “output” that the round function computes is called the **return value**.

The return value is the result that the function computes.

Functions can receive multiple arguments, but they return only one value. It is also possible to have functions with no arguments. An example is the random function that requires no argument to produce a random number.

![](bbox=[0.42, 0.66, 0.72, 0.9])

**Figure 1** Execution Flow of a Function Call