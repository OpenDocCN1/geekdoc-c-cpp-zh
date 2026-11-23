Write a program that takes a value $x$ as input and outputs this sum for $n$ taken to be each of the values 1 to 100. The program should also output $e^x$ calculated using the predefined function exp. The function exp is a predefined function such that exp(x) returns an approximation to the value $e^x$. The function exp is in the library with the header file cmath. Your program should repeat the calculation for new values of $x$ until the user says she or he is through.

Use variables of type double to store the factorials or you are likely to produce integer overflow (or arrange the calculation to avoid any direct calculation of factorials). 100 lines of output might not fit comfortably on your screen. Output the 100 output values in a format that will fit all 100 values on the screen. For example, you might output 10 lines with 10 values on each line.

8. The factorial of a positive integer n can be calculated using the following formula:

Factorial of n = n x (n - 1) x (n - 2) x (n - 3) . . . x (n - (n - 2)) x (n - (n - 1)).

For example, the factorial of 4 is 4 x 3 x 2 x 1 = 24. Write a C++ program to calculate the factorial of any positive integer. The program takes a positive integer n whose factorial needs to be found and outputs the factorial of the number. Include a loop that allows the user to repeat this calculation for new values until the user says he or she wants to end the program.

9. The following problem is sometimes called “The Monty Hall Game Show Problem.” You are a contestant on a game show and have won a shot at the grand prize. Before you are three closed doors. Behind one door is a brand new car. Behind the other two doors are consolation prizes. The location of the prizes is randomly selected. The game show host asks you to select a door, and you pick one. However, before revealing the contents behind your door, the game show host reveals one of the other doors with a consolation prize. At this point, the game show host asks if you would like to stick with your original choice or switch your choice to the other closed door. What choice should you make to optimize your chances of winning the car? Does it matter whether you stick with your original choice or switch doors?

![](bbox=[0.79, 0.5, 0.91, 0.55])

Write a simulation program to solve the game show problem. Your program should make 10,000 simulated runs through the problem, randomly selecting locations for the prize, and then counting the number of times the car was won when sticking with the original choice, and counting the number of times the car was won when switching doors. Output the estimated probability of winning for both strategies. Be sure that your program exactly simulates the process of selecting the door, revealing one, and then switching. Do not make assumptions about the actual solution (for example, simply assuming that there is a 1/3 or 1/2 chance of getting the prize).

Appendix 4 gives library functions for generating random numbers. A more detailed description is provided in Chapter 4.