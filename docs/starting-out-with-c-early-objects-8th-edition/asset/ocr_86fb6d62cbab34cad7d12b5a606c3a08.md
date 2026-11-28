# Figure 6-1

This program has one long, complex function containing all of the statements necessary to solve a problem.

```
int main()
{
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
    statement;
}
```

In this program the problem has been divided into smaller problems, each handled by a separate function.

![](bbox=[0.512, 0.206, 0.842, 0.468])

Another reason to write functions is that they simplify programs. If a specific task is performed in several places in a program, a function can be written once to perform that task, and then be executed anytime it is needed. This benefit of using functions is known as code reuse because you are writing the code to perform a task once and then reusing it each time you need to perform the task.

# 6.2 Defining and Calling Functions

**CONCEPT:** A function call is a statement that causes a function to execute. A function definition contains the statements that make up the function.

When creating a function, you must write its definition. All function definitions have the following parts:

+   - **Name**: Every function must have a name. In general, the same rules that apply to variable names also apply to function names.
+   - **Parameter list**: The program module that calls a function can send data to it. The parameter list is the list of variables that hold the values being passed to the function. If no values are being passed to the function, its parameter list is empty.
+   - **Body**: The body of a function is the set of statements that carry out the task the function is performing. These statements are enclosed in a set of braces.