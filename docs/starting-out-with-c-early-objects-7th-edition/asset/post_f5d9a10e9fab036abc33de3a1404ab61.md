
## 6.1 Modular Programming

CONCEPT: A program may be broken up into a set of manageable functions, or modules. This is called modular programming.

A function is a collection of statements that performs a specific task. So far you have used functions in two ways: 1) you have created function called main in every program you've written, and 2) you have called library functions such as pow and sqrt. In this chapter you will learn how to create your own functions that can be used like library functions.

Functions are commonly used to break a problem down into small manageable pieces, or modules. Instead of writing one long function that contains all of the instructions necessary to solve a problem, several smaller functions can be written, with each one solving a specific part of the problem. These small functions can then be executed in the desired order to solve the problem. This approach is called top-down program design. It can be used to solve large problems by dividing them into several smaller problems that are more easily solved.

Figure 6-1 illustrates this idea by comparing two programs, one that uses a single module containing all of the statements necessary to solve a problem, and another that divides the problem into a set of smaller problems, each handled by a separate function.

Figure 6-1

This program has one long, complex function containing all of the statements necessary to solve a problem.

```
void main(void)
{
    int i;
    for(i = 0; i < 10; i++)
    {
        printf("Hello\n");
    }
}
```

In this program the problem has been divided into smaller problems, each handled by a separate function.

![](img/c9f24889fd2f47832bbfd58a740f2229_522_0.png)

Another reason to write functions is that they simplify programs. If a specific task is performed in several places in a program, a function can be written once to perform that task, and then be executed anytime it is needed. This benefit of using functions is known as code reuse because you are writing the code to perform a task once and then reusing it each time you need to perform the task.

## 6.2 Defining and Calling Functions

CONCEPT: A function call is a statement that causes a function to execute. A function definition contains the statements that make up the function.

When creating a function, you must write its definition. All function definitions have the following parts:

![](img/c9f24889fd2f47832bbfd58a740f2229_523_0.png)

### Defining and Calling Functions

- **Name** Every function must have a name. In general, the same rules that apply to variable names also apply to function names.

- **Parameter list** The program module that calls a function can send data to it. The parameter list is the list of variables that hold the values being passed to the function. If no values are being passed to the function, its parameter list is empty.

- **Body** The body of a function is the set of statements that carry out the task the function is performing. These statements are enclosed in a set of braces.

- **Return type** A function can send a value back to the program module that called it. The return type is the data type of the value being sent back.

Figure 6-2 shows the definition of a simple function with the various parts labeled. Notice that the function's return type is actually listed first.

Figure 6-2

![](img/c9f24889fd2f47832bbfd58a740f2229_524_0.png)

The line in the definition that reads `int main()` is called the function header.

## Void Functions

You already know that a function can return a value. The `main` function in all of the programs you have seen in this book is declared to return an `int` value to the operating system. The `return 0;` statement causes the value 0 to be returned when the `main` function finishes executing.

It isn't necessary for all functions to return a value, however. Some functions simply perform one or more statements and then return. In C++ these are called `void` functions. The `displayMessage` function shown here is an example:

```
void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}
```

The function's name is `displayMessage`. This name is descriptive, as function names should be. It gives an indication of what the function does. It displays a message. Notice the function's return type is `void`. This means the function does not send back a value when it has finished executing and returns to the part of the program that invoked it. Because no value is being sent back, there is nothing to replace the function statement in the source code. When finished executing and the right brace that ends the function is encountered, the program automatically returns.

## Calling a Function

A function is executed when it is called. Function calls, like all statements, are executed automatically when a program starts, but all other functions must be executed by a function call statement. When a function is called, the program branches to that function and executes the statements in its body. Let's look at Program 6-1, which contains two functions: main and displayMessage.

### Program 6-1

```
// This program has two functions: main and displayMessage.
#include <iostream>
using namespace std;

//**************************************************
// Function definition for displayMessage. *
// This function displays a greeting. *
//**************************************************

void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}

//**************************************************
// Function main *
//**************************************************

int main()
{
    cout << "Hello from main.\n";
    displayMessage(); // Call to displayMessage
    cout << "Back in function main again.\n";
    return 0;
}
```

```
Program Output
Hello from main.
Hello from the function displayMessage.
Back in function main again.
```

The function displayMessage is called by the following statement in line 20:
displayMessage();

This statement is the function call. It is simply the name of the function followed by a set of parentheses and a semicolon. Let's compare this with the function header:

```
Function Header --------------> void displayMessage()
Function Call ----------------> displayMessage();
```

The function header is part of the function definition. It declares the function's return type, name, and parameter list. It must not be terminated with a semicolon because the definition of the function's body follows it.

The function call is a statement that executes the function, so it is terminated with a semicolon like all C++ statements. Notice that the function call does not list the data type used. If the program is not passing data into the function, the parentheses are left empty.

NOTE: Later in this chapter you will see how data can be passed into a function by being listed inside the parentheses.

Even though the program starts executing at main, the function displayMessage is defined first. This is because before a function can be called, the compiler must know certain things about it. It must know the function's name, its return type, and the number and types of parameters it accepts. One way to ensure the compiler will know this information is to place the function definition before all calls to that function. (Later you will see an alternative and preferred method of accomplishing this.)

> NOTE: You should always document your functions by writing comments that describe what they do. These comments should appear just before the function definition.

Notice how Program 6-1 flows. It starts, of course, in function main. When the call to displayMessage is encountered, the program branches to that function and performs its statements. Once displayMessage has finished executing, the program branches back to function main and resumes with the line that follows the function call. This is illustrated in Figure 6-3.

### Figure 6-3

![](img/c9f24889fd2f47832bbfd58a740f2229_527_0.png)

Function call statements may be used in control structures such as loops, if statements, and switch statements. Program 6-2 places the displayMessage function call inside a loop.

### Program 6-2
