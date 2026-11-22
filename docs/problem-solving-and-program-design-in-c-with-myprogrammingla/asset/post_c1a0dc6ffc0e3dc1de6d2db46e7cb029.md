
```
line(200, 75, 300, 100);
pieslice(200, 75, 245, 295, 100);
line(200, 150, 100, 250);
line(200, 150, 300, 250);
bar(50, 250, 350, 300);
```

- 3. Write statements to add two windows to the second floor of the house in Fig. 3.30.
- 4. Modify the program in Fig. 3.34 so that it draws the house in the center of the screen and with the same relative size regardless of the actual palette dimensions.

## Programming

- 1. Write the statements to draw a tennis racket in the appropriate place in the figure for Self-Check Exercise 2. At the end of a thin bar, draw a circle and fill it with a green crosshatch pattern.

- 2. Write a graphics program that draws a rocket ship consisting of a triangle (the cone) on top of a rectangle (the body). Draw a pair of intersecting lines under the rectangle. Fill the cone with a blue hatch pattern and the body with a red solid pattern.

- 3. Write a program that draws a pair of nested rectangles at the center of the screen, filling the inner rectangle in red and the outer rectangle in white. The outer rectangle should have a width 1/4 of the X-dimension and a height 1/4 of the Y-dimension of the screen. The height and width of the inner rectangle should be half that of the outer rectangle.

- 4. Write a program that draws a male and a female stick figure side-by-side.

## 3.7 Common Programming Errors

Remember to use a `#include` preprocessor directive for every standard library from which you are using functions. Place prototypes for your own function subprograms in the source file preceding the `main` function; place the actual function definitions after the `main` function.

Syntax or run-time errors may occur when you use functions. The acronym **not** summarizes the requirements for argument list correspondence. Provide the required number of arguments and make sure the order of arguments is correct. Make sure that each function argument is the correct type or that conversion to the correct type will lose no information. For user-defined functions, verify that each argument list is correct by comparing it to the formal parameter list in the function heading or prototype.

Also, be careful in using functions that are undefined on some range of values. For example, if the argument for function `sqrt`, `log`, or `log10` is negative, a run-time error will occur.

## Chapter Review

- 1. Develop your program solutions from existing information. Use the system documentation derived from applying the software development method as the initial framework for the program.
  - Edit the data requirements to obtain the main function declarations.
  - Use the refined algorithm as the starting point for the executable statements in the main function.
- 2. If a new problem is an extension of a previous one, modify the previous program rather than starting from scratch.
- 3. Use C's library functions to simplify mathematical computations through the reuse of code that has already been written and tested. Write a function call (consisting of the function name and arguments) to activate a library function. After the function executes, the function result is substituted for the function call.
- 4. Use a structure chart to show subordinate relationships between subproblems.
- 5. Utilize modular programming by writing separate function subprograms to implement the different subproblems in a structure chart. Ideally, your main function will consist of a sequence of function call statements that activate the function subprograms.
- 6. You can write functions without arguments and results to display a list of instructions to a program user or to draw a diagram on the screen. Use a function call consisting of the function name followed by an empty pair of parentheses () to activate such a function.
- 7. Write functions that have input arguments and that return a single result to perform computations similar to those performed by library functions. When you call such a function, each actual argument value is assigned to its corresponding formal parameter.
- 8. Place prototypes (similar to function headings) for each function subprogram before the main function, and place the function definitions after the main function in a source file. Use (void) to indicate that a function has no parameters.

## NEW C CONSTRUCTS

| Construct | Effect |
| :--- | :--- |
| Function Prototype (void function without arguments)<br>`void star_line(void);` | Describes star_line as a function with no result and no arguments |
| Function Prototype (function with arguments and a result)<br>`double ave(int n, double sum);` | Describes ave as a function with a type double result and two arguments, one type int and one type double |
| Function Call Statement (void function without arguments)<br>`star_line();` | Calls function star_line and causes it to begin execution |
| Function Call (function with arguments and a result)<br>`money = ave(num_kids, funds);` | Calls function ave to compute a result that is stored in money |
| Function Definition (void function without arguments)<br>`void star_line(void)<br>{<br> printf("*\n*\n*\n*\n");<br>}` | Defines star_line as a function that prints a vertical line of four asterisks |
| Function Definition (function with arguments and a result)<br>`/*<br> * Returns the quotient of<br> * its 2 arguments.<br> * Pre: sum and n are<br> * defined, sum >= 0,<br> * n > 0.<br> * Post: result is sum / n<br> */<br>double ave(int n, double sum)<br>{<br> return (sum / n);<br>}` | Defines ave as a function that returns the result of dividing its second argument by its first argument |

## Quick-Check Exercises

- 1. Developing a program from its documentation means that every statement in the program has a comment. True or false?
- 2. A conversion of type double to type int will result in the loss of any fractional part. True or false?

- 3. Write this expression as a C assignment statement using functions exp, log, and pow:
x = e^(w+log n) + r^2

- 4. What is the purpose of a function argument?

- 5. Each function is executed in the order in which it is defined in the source file.
True or false?

- 6. How is a function in a C program executed?

- 7. What is a formal parameter?

- 8. Explain how a structure chart differs from an algorithm.

- 9. What does the following function print?
void
shape(void)
{
    printf("####\n");
    printf("####\n");
    printf("####\n");
    printf("####\n");
}

- 10. What does the following main function do?
int
main(void)
{
    shape();
    shape();
    shape();
    shape();
    return (0);
}

- 11. What will happen if an actual argument that contains the addition of two type double variables is passed to a type int formal parameter? What will happen if it is passed to a type double formal parameter?

## Answers to Quick-Check Exercises

- 1. False
- 2. True
- 3. x = exp(w + log(n)) + pow(r, 2);
- 4. A function argument is used to pass information into a function.
- 5. False
- 6. It is called into execution by a function call, that is, the function name followed by its arguments in parentheses.
- 7. A formal parameter is used in a function definition to represent a corresponding actual argument.

- 8. A structure chart shows the subordinate relationships between subproblems; an algorithm lists the sequence in which subproblem solutions are carried out.
- 9. It prints a square of hash marks.
- 10. It displays four squares of hash marks on top of each other.
- 11. In the first case, there will be a loss of precision. In the second case, there will be no loss of precision.

## Review Questions

- 1. Define top-down design and structure charts.
- 2. What is a function prototype?
- 3. When is a function executed, and where should a function prototype and function definition appear in a source program?
- 4. What are three advantages of using functions?
- 5. Is the use of functions a more efficient use of the programmer's time or the computer's time? Explain your answer.
- 6. Write a program that prompts the user for the radius in degrees of a circle and makes use of the pow function to compute the area of the circle. Use the value of pi as 3.14.
- 7. Write a program that draws a square made of a triple border of hash marks. Use two functions: square_sides and square_lines.
- 8. Draw a structure chart for the program described in Review Question 7.
- 9. Write the prototype for a function called script that has three input parameters. The first parameter will be the number of spaces to display at the beginning of a line. The second parameter will be the character to display after the spaces, and the third parameter will be the number of times to display the second parameter on the same line.

## Programming Projects

- 1. You have saved $500 to use as a down payment on a car. Before beginning your car shopping, you decide to write a program to help you figure out what your monthly payment will be, given the car's purchase price, the monthly interest rate, and the time period over which you will pay back the loan. The formula for calculating your payment is

payment = \frac{iP}{1 - (1 + i)^{-n}}

where
P = principal (the amount you borrow)
i = monthly interest rate (1/12 of the annual rate)
n = total number of payments
