One way to determine the value of $e$ is by finding a limit:

$$e = \lim_{n \to \infty} (1 + \frac{1}{n})^n$$

As the value of $n$ increases toward infinity, the result of this expression approaches the value of $e$.

An approximation for the exponential function can be found using what is called a Maclaurin series:

$$e^x \approx 1 + \frac{x^1}{1!} + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$$

We will write a program to investigate the value of $e$ and the exponential function. It will be menu-driven. The menu options will be:

+   - Print an explanation of $e$.\n- Prompt the user for a value of $n$, and then find an approximate value for $e$ using the expression $(1 + 1/n)^n$.\n- Prompt the user for a value for $x$. Print the value of exp(x) using the built-in function. Find an approximate value for $e^x$ using the Maclaurin series just given.\n- Exit the program.

The algorithm for the script main program follows:

+   - Call a function *option* to display the menu and return the user's choice.\n- Loop until the user chooses to exit the program. If the user has not chosen to exit, the action of the loop is to:\n  - Depending on the user's choice, do one of the following:\n    - Call a function *explain* to print an explanation of $e$.\n    - Call a function *limit* that will prompt the user for $n$ and calculate an approximate value for $e$.\n    - Prompt the user for $x$ and call a function *expfn* that will print both an approximate value for $e^x$ and the value of the built-in exp(x). Note that because any value for $x$ is acceptable, the program does not need to error-check this value.\n  - Call the function *option* to display the menu and return the user's choice again.

The algorithm for the *option* function follows:

+   - Use the **menu** function to display the four choices.\n- Error-check (an error would occur if the user clicks on the “X” on the menu box rather than pushing one of the four buttons) by looping to display the menu until the user pushes one of the buttons.\n- Return the integer value corresponding to the button push.