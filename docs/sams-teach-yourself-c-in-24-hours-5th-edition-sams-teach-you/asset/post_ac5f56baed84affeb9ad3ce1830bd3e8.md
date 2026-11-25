
Overloading makes it possible to create a function that performs a similar task on different types of data without creating unique names for each function. If your program needs to average two numbers expressed in different formats, it could have functions named averageInts(), averageDoubles(), and averageFloats().

To simplify, an overloaded function called average() could be used with these prototypes:

```
int average(int, int);
long average(long, long);
float average(float, float);
```

You just pass in the right data when calling average() and the proper function is called.

## Inline Functions

When you define a function, the C++ compiler creates just one set of instructions in memory. Execution of the program jumps to those instructions when the function is called and jumps back after the function returns to the next line in the calling function. If the program calls the function 10 times, it jumps to the same set of instructions each time. There is only one copy of the instructions that make up the function, not 10 copies.

Some performance overhead is required to jump in and out of functions. When a function consists of a small number of statements, you can gain some efficiency if the program avoids making the jumps. The program runs faster if the function call can be avoided.

If a C++ function is declared with the keyword inline, the compiler does not create a real function. Instead, it copies the code from the inline function directly into the place where the function was called. It is just as if you had written the statements of the function right there.

If an inline function is called 10 times, the inline code is copied all 10 times. The tiny improvement in speed could be swamped by the increase in size of the executable program.

> The inline keyword is a hint to the compiler that you would like the function to be inlined. The compiler is free to ignore the hint and make a real function call. Current compilers do a terrific job on their own of making C++ code execute quickly, so there’s often little to be gained from declaring a function inline.

![](img/59b3c6cc5fde16af3a03983a4790e2b1_87_0.png)

The inline keyword is used in the function prototype:

```
inline int double(int);
```

The function itself does not change:

```
int double(int target)
{
    return 2 * target;
}
```

## Summary

Functions are the workhorses of a C++ program. Every task a program performs is represented by a function. When that task can be broken down into smaller tasks, each of those can be a function, as well.

All functions should be declared using function prototypes, which are statements that identify the function's name, the order and data type of parameters, and the data type that it returns.

The functions in this hour's programs are named like commands: findArea(), convert(), and average(). Functions are commands. You're telling the computer to find an area, convert a value, and average two numbers.

Each function that you write in a program is a discrete task. The more specific the task, the shorter the function will be.

Function overloading makes it possible to use the same function name on several related functions. The data type and number of parameters to the function are used to differentiate between them. The C++ compiler figures out which function to execute based on these differences.

## Q&A

Q. Why not make all variables global?

A. Although this used to be common, as programs became more complex it became extremely difficult to find bugs in programs with globally accessible variables. The reason is because data could be misused in any part of the program. To minimize the chance of error and make debugging easier, data should be kept in as local a scope as possible.

Q. Why aren't changes to the value of function parameters reflected in the calling function?

A. Parameters passed to a function are passed by value. That means that the parameter received by the function is actually a copy of the original value, even if it shares the same variable name. You learn how to pass a changeable parameter to a function when you begin working with pointers and references in Hour 10.

Q. What happens if I have the following two functions?

```
int findArea(int width, int length = 1);
int findArea(int size);
```

Will these overload? There are a different number of parameters, but the first one has a default value.

A. The declarations will compile, but calling the findArea() with one parameter will cause a compile-time error about “ambiguity between findArea(int, int) and findArea(int).”

Q. Why doesn’t anyone ever use a No. 1 pencil?

A. Pencils are produced according to a grading system that rates them based on how soft the lead is, which dictates the darkness of the mark it produces. The softer the lead, the darker the mark.

The grades of pencils sold in the United States are No. 1, 2, 2.5, 3, and 4.

The No. 1 produces the darkest mark, but the soft lead breaks more easily and requires sharpening more often. The No. 4 has the hardest lead and produces the faintest mark.

No. 2, by striking a balance between lead softness and mark darkness, is so popular that most people aren’t aware of any others exist.

The others can be found at art supply stores, though they may use another grading system entirely that uses “B” for the softest leads and “H” for the hardest. The range goes “9B,” “8B,” “7B” on down to a middle value of “B,” then goes from “H” to “2H,” “3H,” “4H” up to a maximum of “9H.”

Also, pencil leads aren’t made of lead. They’re graphite.

Who knew pencils were so complicated? If you need to take notes while you figure all of this out, use a No. 2 pencil.

## Workshop

Now that you’ve had the chance to see functions, you can answer a few questions and do a couple of exercises to firm up your knowledge of function prototypes and function parameters.

## Quiz

- 1. What happens when a variable is a parameter received by a called function?
  - A. A copy of the variable is passed to the function.
  - B. The actual variable is passed to the function.
  - C. A compiler error occurs.

- 2. When three overloaded functions have the same name, how does C++ know which one to call?
  - A. The function's return types are different.
  - B. The functions parameters are different.
  - C. The order of the function from top to bottom.

- 3. How many values can a return statement return?
  - A. One
  - B. One or more
  - C. None or one

## Answers

1. A. A copy is made of the variable, which is called passing by value. Any changes to the variable within the function do not affect the original variable.

2. B. Overloaded functions must have parameters of different types or a different number of parameters. The compiler uses this difference to determine which function to call. The return type of the functions does not matter.

3. C. A function can return no more than one value, although the function can have several return statements to return that value. When a function does not return any value, the void data type indicates this fact.

## Activities

- 1. Write a program that converts a temperature from Celsius to Fahrenheit. The formula to do this is to multiply the Celsius temperature by 9, divide the result by 5, and then add 32.

- 2. Write a program that can calculate the average of two integers, two long integers or two floating-point values using an overloaded function named average().

To see solutions to these activities, visit this book's website at http://cplusplus.com/cadenhead.org.

This page intentionally left blank

## HOUR 6

## Controlling the Flow of a Program

### What You'll Learn in This Hour:

- What loops are and how they are used
- How to build various loops
- Using switch-case for complex conditional tests

### Looping

One of the things that a computer excels at is doing the same thing over and over again. Software doesn't get tired.

Many programming tasks are accomplished by doing the same thing either a fixed number of times or until a specific condition is met. A block of code that's executed more than once in a row in a program is called a loop. Each pass through the loop is called an iteration.

These terms will come in handy as you learn during this hour about while loops, do-while loops, and for loops.

### while Loops

A while loop causes a program to repeat a group of statements as long a starting condition remains true. The while keyword is followed by an expression in parentheses. If the expression is true, the statements inside the loop block are executed. They are executed repeatedly until the expression is false.
