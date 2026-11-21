# QUICK QUESTION!

It is important that the number of arguments in the call to a function must be the same as the number of input arguments in the function header, even if that number is zero. Also, if a function returns more than one value, it is important to "capture" all values by having an equivalent number of variables in a vector on the left side of an assignment statement. Although it is not an error if there aren't enough variables, some of the values returned will be lost. The following question is posed to highlight this.

```
function [outa, outb] = qgl(x, y, z)
```

which of the following proposed calls to this function would be valid?

```
a) [ var1 var2] = qgl( a, b, c) ;
```

```
b) answer = qgl( 3, y, q1) ;
```

```
c) { a b } = myfun( x, y, z) ;
```

```
d) [ outa outb] = qgl( x, z) ;
```

**Answer:** The first proposed function call, (a), is valid. There are three arguments that are passed to the three input arguments in the function header, the name of the function is `qgl`, and there are two variables in the assignment statement to store the two values returned from the function. Function call (b) is valid, although only the first value returned from the function would be stored in `answer`; the second value would be lost. Function call (c) is invalid because the name of the function is given incorrectly. Function call (d) is invalid because only two input arguments are passed to the function, but there are three input arguments in the function header.

# 6.2 MATLAB PROGRAM ORGANIZATION

A MATLAB program typically consists of a script that calls functions to do the actual work.

# 6.2.1 Modular programs

A *modular program* is a program in which the solution is broken down into modules, and each is implemented as a function. The script that calls these functions is typically called the *main program*.

To demonstrate the concept, we will use the very simple example of calculating the area of a circle. In Section 6.3 a much longer and more realistic example will be given. For this example, there are three steps in the algorithm to calculate the area of a circle:

+   - Get the input (the radius)
+   - Calculate the area
+   - Display the results

In a modular program, there would be one main script that calls three separate functions to accomplish these tasks:

+   - A function to prompt the user and read in the radius
+   - A function to calculate and return the area of the circle
+   - A function to display the results