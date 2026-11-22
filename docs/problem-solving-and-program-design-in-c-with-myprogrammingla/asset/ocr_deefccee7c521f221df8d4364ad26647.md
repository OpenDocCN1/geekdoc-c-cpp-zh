# EXERCISES FOR SECTION 3.3

# Self-Check

+   1. In which phase of the software-development method do you apply top-down design to break the problem into suitable subproblems?
+   2. Draw the structure chart for the problem of drawing the house shown in Fig. 3.9.

# 3.4 Functions Without Arguments

One way that programmers implement top-down design in their programs is by defining their own functions. Often, a programmer will write one function subprogram for each subproblem in the structure chart. In this section, we show how to use and define your own functions, focusing on simple functions that have no arguments and return no value.

As an example of top-down design with functions, you could use the main function in Fig. 3.11 to draw the stick figure of a person. In Fig. 3.11, the three algorithm steps are coded as calls to three function subprograms. For example, the statement

```
draw_circle();
```

calls a function (draw_circle) that implements the algorithm step Draw a circle.

We call function draw_circle just like we call function printf. The empty parentheses after the function name indicate that draw_circle requires no arguments.

| | |
|---|---|
| **Function Call Statement (Function Without Arguments)** | |
| SYNTAX: | fname(); |
| EXAMPLE: | draw_circle(); |
| INTERPRETATION: | The function fname is called. After fname has finished execution, the program statement that follows the function call will be executed. |

# Function Prototypes

Just like other identifiers in C, a function must be declared before it can be referenced. One way to declare a function is to insert a function prototype before the