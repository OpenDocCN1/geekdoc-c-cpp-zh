integer $N$ and generates the $N^{\text{th}}$ Fibonacci number. Your `main` function should handle user input and pass that data to a function called `Fib` that takes an integer value $N$ as input and returns the $N^{\text{th}}$ Fibonacci number.

+   5. You are working on a project that requires climate data for a location. The maximum daily change in barometric pressure is one aspect of climate that your company deals. You have a file (`barometric.dat`) containing hourly barometer readings taken over the course of a year. Each line of the file contains the readings for a single day, separated by blanks. Each reading is expressed in inches of mercury, so it is a decimal number ranging from approximately 28.00 to 32.00. For each line of data, you need to determine the maximum and minimum readings, and output the difference between those readings to file `differences.dat`. Each output value should appear on a separate line of the file. Once the file has been read, the program should output the greatest and least differences for the year on `cout`. Develop the program using functional decomposition, and use proper style and documentation in your code. Your program should make appropriate use of value-returning functions in solving this problem.

+   6. Extend the program in Problem 5 so that it also outputs the maximum and minimum barometric readings for each day on file `differences.dat`, and then outputs the maximum and minimum readings for the year on `cout` at the end of the run.

+   7. You're working for a lumber company, and your employer would like a program that calculates the cost of lumber for an order. The company sells pine, fir, cedar, maple, and oak lumber. Lumber is priced by board feet. One board foot equals one square foot, one inch thick. The price per board foot is given in the following table:

| Wood | Price |
| :--- | :--- |
| Pine | 0.89 |
| Fir | 1.09 |
| Cedar | 2.26 |
| Maple | 4.50 |
| Oak | 3.10 |

The lumber is sold in different dimensions (specified in inches of width and height, and feet of length) that need to be converted to board feet. For example, a $2 \times 4 \times 8$ piece is 2 inches wide, 4 inches high, and 8 feet long, and is equivalent to 5.333 board feet. An entry from the user will be in the form of a letter and four integer numbers. The integers are the numbers of pieces, width, height, and length. The letter will be one of P, F, C, M, O (corresponding to the five kinds of wood) or T, meaning total. When the letter is T, there are no integers following it on the line. The program should print out the price for each entry, and print the total after T is entered. Here is an example run:

![](bbox=[0.25, 0.79, 0.98, 0.93])