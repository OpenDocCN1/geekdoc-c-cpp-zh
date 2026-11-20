Our function here serves only to record the fact that it was called. If you build and execute it, you get this output:

```
This is the 1st time I have been called
This is the 2nd time I have been called
This is the 3rd time I have been called
This is the 4th time I have been called
This is the 5th time I have been called
```

# How It Works

You initialize the static variable count with 0 and increment it in the first output statement in the function. Because the increment operator is prefixed, the incremented value is displayed by the output statement. It will be 1 on the first call, 2 on the second, and so on. Because count is static, it continues to exist and retain its value from one call of the function to the next.

The remainder of the function is concerned with working out when “st”, “nd”, “rd”, or “th” should be appended to the value of count that is displayed. It’s surprisingly irregular.

Note the return statement. Because the return type of the function is void, to include a value would cause a compiler error. You don’t actually need to put a return statement in this particular case, because running off the closing brace for the body of the function is equivalent to executing a return statement without a value. The program would compile and run without error even if you didn’t include the return.

# RECURSIVE FUNCTION CALLS

When a function contains a call to itself, it’s referred to as a recursive function. A recursive function call can also be indirect, where a function func1 calls a function func2, which, in turn, calls func1.

Recursion may seem to be a recipe for an indefinite loop, and if you aren’t careful, it certainly can be. An indefinite loop will lock up your machine and require Ctrl+Alt+Del to end the program, which is always a nuisance. A prerequisite for avoiding an infinite loop is that the function contains some means of stopping the process.

Unless you have come across the technique before, the sort of things to which recursion may be applied may not be obvious. In physics and mathematics, there are many things that can be thought of as involving recursion. A simple example is the factorial of an integer, which, for a given integer N, is the product 1 × 2 × 3 ... × N. This is very often the example given to show recursion in operation. Recursion can also be applied to the analysis of programs during the compilation process; however, you will look at something even simpler.

# TRY IT OUT A Recursive Function

At the start of this chapter (see Ex5_01.cpp), you produced a function to compute the integral power of a value; that is, to compute x^n. This is equivalent to x multiplied by itself n times. You can implement this as a recursive function as an elementary illustration of recursion in action. You can also improve the implementation of the function to deal with negative index values, where x^-n is equivalent to 1/x^n.