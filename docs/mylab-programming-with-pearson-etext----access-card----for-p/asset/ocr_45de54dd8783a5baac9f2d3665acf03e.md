The rest of the program is basically more of the same sort of output. Consider the next three nonblank lines:

```
cout << "If you have ";
cout << "number_of_pods";
cout << " pea pods\n";
```

These are just three more output statements that work basically the same as the previous statements that begin with cout. The only thing that is new is the second of these three statements, which says to output the variable number_of_pods. When a variable is output, it is the value of the variable that is output. So this statement causes a 10 to be output. (Remember that in this sample run of the program, the variable number_of_pods was set to 10 by the user who ran the program.) Thus, the output produced by these three lines is:

If you have 10 pea pods Thus, the output produced by these three lines is:

Notice that the output is all on one line. A new line is not begun until the special instruction \n is sent to output.

The rest of the program contains nothing new, and if you understand what we have discussed so far, you should be able to understand the rest of the program.

# PITFALL Using the Wrong Slash in \n

When you use a \n in a cout statement be sure that you use the backslash, which is written \\. If you make a mistake and use / rather than \n, the compiler will not give you an error message. Your program will run, but the output will look peculiar.

# PROGRAMMING TIP Input and Output Syntax

If you think of cin as a name for the keyboard or input device and think of cout as a name for the screen or the output device, then it is easy to remember the direction of the arrows >> and <<. They point in the direction that data moves. For example, consider the statement:

```
cin >> number_of_pods;
```

In the above statement, data moves from the keyboard to the variable number_of_pods, and so the arrow points from cin to the variable.

On the other hand, consider the output statement:

```
cout << number_of_pods;
```

In this statement the data moves from the variable number_of_pods to the screen, so the arrow points from the variable number_of_pods to cout.