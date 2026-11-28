
The indentation in the code is for convenience only; it does not affect the grouping of statements. The topic of formatting code for easier management and understanding is addressed in Section 6.2.

### 1.5.5 Flow Control

Normally, loop iterations must be run to completion. When the bottom of a loop is reached, control is returned either to the top of the loop or to the statement immediately following the loop, depending on the result of evaluating the loop conditional. There are two flow control statements that change the way an iteration through a loop is executed: continue and break. The continue statement returns control to the beginning of the loop, testing the loop conditional to start the next iteration. In effect, it skips the rest of the current iteration and starts the next one. The break statement terminates the loop and immediately proceeds to the next line of code following the loop. The following code demonstrates flow control:

```
#include <stdio.h>

int main()
{
    int     i,x;

    x=0;
    for (i=0; i<5; i++)
    {
        if (i%2 == 0)
            continue;
        x=x-i;
        if (i%4 == 0)
            break;
        printf("%d\n",x);
    }
}
```

Executing this code produces the following output:

```
-1
-4
```

Out of the five iterations in the loop, only two reach the printf() statement. The fourth iteration ends in the break statement, which terminates the loop, so that the fifth iteration never runs. Beginning students of C may be discouraged from using these flow control statements. The alternative is to use conditionals to control flow inside loops. The advantage of using control flow statements is that it simplifies (reduces) the number of program blocks, which usually simplifies the indentation that goes along with multiple program blocks.

There are also two control flow statements that are programwide: exit and goto. The exit statement immediately terminates the program. It is useful for handling unwanted situations, such as when a user inputs data outside an allowed range. The goto statement jumps program execution to the named line of code. In general, its use is discouraged. Unlike the other flow control statements, it can have complex consequences that can outweigh its benefits.

## Questions and Exercises

- 1. System software on a Unix system performs the same basic services as system software on a Microsoft Windows system. However, there are some fundamental differences in how the system software is designed and developed. Describe at least two.

- 2. Briefly describe two operations that a debugger can perform (i.e., commands that you can give to a debugger).

- 3. Why must a program specifically be compiled for debugging to be able to execute that program in a debugger? What two things does the compiler do to assist a debugger?

- 4. Describe two ways a text editor can assist with writing program code (as opposed to writing generic text using a word processor).

- 5. A Unix system typically has many programs that can be run from its graphical user interface (menus). For the system you are using, pick five programs and identify the actual filename that is being executed. Use a shell to type the name of the program at the prompt to start the program instead of starting it from the menu. Read the man page for the program and discover what options can be given to the program at startup.

- 6. For the text editor of your choice, identify what keystroke or menu option it provides in order to display the line number of the current cursor location. Also identify how to jump the cursor to a given line.

- 7. Debug the following code by compiling it and executing it within a debugger. At which line of code does the program crash? Why does it crash there?

```
/* This code has a compile-time error, and at
** least one run-time error. */
#include <stdio.h>
#include <math.h>
main(int argc, char *argv[])
{
    int n,i;
    int d2,count;
    double d1;
    while (1)
    {
    printf("Enter a number (0 to quit): ");
    scanf("%d",&n);
    if (n == 0)
    break;
    count=0;
    for (i=0; i<n; i++)
    {
    d1=(double)n/(double)i;
    d2=n/i;
    if (fabs(d1-(double)d2) < 0.00001)
    count++;
    }
    if (count == 2)
    printf("%d is prime\n",n);
    else
    printf("%d is not prime\n",n);
    }
}
```

- 8. Write a program that prompts the user for a positive integer and then reports the closest integer having a whole number square root. For example, if the user enters 8, then the program reports 9. If the user enters 18, then the program reports 16. The program should work for any number having one to seven digits.

- 9. Write a program that prompts the user for a positive integer and then computes the sum of all the digits of the number. For example, if the user enters 2784, then the program reports 21. If the user enters 59, then the program reports 14. The program should work for any number having one to ten digits.

- 10. You are tasked with writing a program that manages contact information for a group of people. The program should save the first name, last name, and telephone number for up to 12 people. The program should have options to add a person, delete a person, update the information for a person, and display all information for all current entries. How could you go about breaking up the programming work into a set of subproblems that could be implemented separately? Describe the subproblems, the order in which you would work on them, and any testing you would do for each subproblem before proceeding to the next.

- 11. The following program compiles and executes but does not do what its designer intended. The program is supposed to allow a user to enter five integers, sorting the list from smallest to largest each time a new number is entered. However, when tested on a simple sequence, the program fails to sort correctly.

Use a debugger to track down what is going wrong. Set a breakpoint at line 14 (w=n[i];). Use the display command to view the value for the variable n, which shows the current list of numbers, and the variables s and i, which show the indices of the two numbers about to be swapped. Use the continue command to pause the program at the same point (line 14) after one number has been entered, after two numbers have been entered, and after three numbers have been entered. By that point you should see the problem. Is it a bug or a program design flaw?

```
#include <stdio.h>
main()
{
    int n[5],s,i,j,w;
    for (i=0; i<5; i++)
    {
    printf("Enter any integer: ");
    scanf("%d",&n[i]);
    s=0;    /* find index of smallest */
    for (j=1; j<5; j++)
        if (n[j] < n[s])
            s=j;
    w=n[i];   /* swap smallest with current */
    n[i]=n[s];
    n[s]=w;
    }
    for (i=0; i<5; i++)
        printf("%d\n",n[i]);
}
```

## Bits, Bytes, and Data Types

In theory, a variable is an abstract concept. It is a placeholder for a value used in some computation. In implementation, a variable occupies a fixed storage. It is important to understand how variables differ in storage because this affects how different variables can be used in different computations. It promotes efficiency in programming by utilizing the correct data types, and hence the correct amount of memory (using 64-bit variables to store whole numbers between 1 and 100 is a waste of space). It promotes correct coding of arithmetic operations (coding floating point computations on whole numbers is a waste of time). It leads to a better understanding of bitwise operations, which are critical for many computing algorithms, such as in graphics. Finally, a proper understanding of memory helps in program design and debugging, especially when more complex data types are used, such as arrays and pointers. This chapter, and the following two chapters, all develop an understanding of C data types based upon an understanding of the actual memory they occupy.

### 2.1 • Bit Models

In C, what is the difference between an `int` and a `float`? The simple answer is that one stores whole numbers, whereas the other stores real numbers. But how? Or, how about some tougher questions: How does a `double` store higher-precision numbers compared to a `float`? Does it double the numerical range of possible values, or double the precision, or something else? How do the qualifiers `short` or `unsigned` change the way a value is stored? In order to answer these questions, we have to understand the bit models that underlie the data types.
