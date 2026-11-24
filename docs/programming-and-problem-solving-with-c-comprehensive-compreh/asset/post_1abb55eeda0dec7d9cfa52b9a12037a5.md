
## Programming Warm-Up Exercises

- 15. What is wrong with the following function?

```cpp
void Power (int& x, int& y, int& result)
{
    result = 1;
    while (y > 0)
    {
        result = result * x;
        y--;
    }
}
```

- 16. A local variable can be referenced anywhere within the block in which it is declared. True or false?

- 17. Functions can be called from other functions in addition to main. True or false?

- 18. What would be the precondition for a function that reads a file of integers and returns their mean?

- 1. Write the heading for a void function called Max that has three int parameters: num1, num2, and greatest. The first two parameters receive data from the caller, and greatest returns a value. Document the data flow of the parameters with appropriate comments.

- 2. Write the function prototype for the function in Exercise 1.

- 3. Write the function definition of the function in Exercise 1 so that it returns the greatest of the two input parameters.

- 4. Write the heading for a void function called GetLeast that takes an ifstream parameter called infile as an input parameter that is changed, and that has an int parameter called lowest that returns a value. Document the data flow of the parameters with appropriate comments.

- 5. Write the function prototype for the function in Exercise 4.

- 6. Write the function definition for the function in Exercise 4 so that it reads all of infile as a series of int values and returns the lowest integer input from infile.

- 7. Add comments to the function definition you wrote in Exercise 6 that state its precondition and postcondition.

- 8. Write the heading for a function called Reverse that takes two string parameters. In the second parameter, the function returns a string that is the character-by-character reverse of the string in the first parameter. The parameters are called **original** and **lanigiro**. Document the data flow of the parameters with appropriate comments.

- 9. Write the function prototype for the function in Exercise 8.

- 10. Write the function definition for the function in Exercise 8.

- 11. Add comments to the function definition you wrote in Exercise 10 that state its precondition and postcondition.

- 12. Write a void function called **LowerCount** that reads a line from **cin**, and that returns an **int (count)** containing the number of lowercase letters in the line. In Appendix C, you will find the description of function **islower**, which returns **true** if its **char** parameter is a lowercase character. Document the data flow of the parameters with appropriate comments.

- 13. Add comments to the function definition you wrote in Exercise 12 that state its precondition and postcondition.

- 14. Write a void function called **GetNonemptyLine** that takes an **ifstream (infile)** as an In/out parameter, and that reads lines from the file until it finds a line that contains characters. It should then return the line via a **string** parameter called **line**. Document the data flow of the parameters with appropriate comments.

- 15. Write a void function called **SkipToEmptyLine** that takes an **ifstream (infile)** as an In/out parameter, and that reads lines from the file until it finds a line that contains no characters. It should then return the number of lines skipped via an **int** parameter called **skipped**. Document the data flow of the parameters with appropriate comments.

- 16. Write a void function called **TimeAdd** that takes parameters representing two times in days, hours, and minutes, and then adds those parameters to get a new time. Each part of the time is an **int**. Hours range from 0 to 23, while minutes range from 0 to 59. There is no limit on the range of days. We assume that the time to be added is positive. The values in the parameters representing the first time are replaced by the result of adding the two times. Here is an example call in which 3 days, 17 hours, and 49 minutes is added to 12 days, 22 hours, and 14 minutes:

```
days = 12;
hours = 22;
minutes = 14;
TimeAdd(days, hours, minutes, 3, 17, 49)
```

After the call, the values in the variables are as follows:

```
days = 16
hours = 16
minutes = 3
```

- 17. Extend function TimeAdd in Exercise 16 to include seconds.

- 18. Write a void function called SeasonPrint that takes int parameters representing a month and a day and that outputs to cout the name of the season. For the purposes of this exercise, spring begins on March 21, summer begins June 21, fall begins September 21, and winter begins December 21. Note that the year begins and ends during winter. The function can assume that the values in the month and day parameters have been validated before it is called.

## Programming Problems

- 1. Write a C++ program that computes student grades for an assignment as a percentage given each student's score and the total points. The final score should be rounded up to the nearest whole value using the ceil function in the <cmath> header file. You should also display the floating-point result up to 5 decimal places. You should have a function to print the last name of the student and another function to compute and print the percentage as well as “Excellent” if the grade is greater than 90, “Well Done” if the grade is greater than 80, “Good” if the grade is greater than 70, “Need Improvement” if the grade is greater than or equal to 60, and “Fail” if the grade is less than 50. The main function is responsible for reading the input file and passing the appropriate arguments to your functions. Here is an example of what the input file might look like:

```
Weems 50 60
Dale 51 60
Richards 57 60
Smith 36 60
Tomlin 44 60
Bird 45 60
..
```

The output of your program should look like this:

```
Weems 83% .83333 Well Done
Dale 85% .85000 Well Done
Richards 95% .95000 Excellent
Smith 60% .60000 Need Improvement
Tomlin 73% .73333 Good
Bird 75% .75000 Good
..
```

- 2. ROT13 (rotate by 13 places) is a simple letter substitution cipher that is an instance of a Caesar cipher developed in ancient Rome and used by Julius Caesar who used it in his private correspondence. ROT13 replaces a letter with the letter 13 letters after it in the alphabet. The following table demonstrates the translation in ROT13:

| A | ↔ | N |
|---|---|---|
| B | ↔ | O |
| C | ↔ | P |
| D | ↔ | Q |
| E | ↔ | R |
| F | ↔ | S |
| G | ↔ | T |
| H | ↔ | U |
| I | ↔ | V |
| J | ↔ | W |
| K | ↔ | X |
| L | ↔ | Y |
| M | ↔ | Z |

Thus, the translation of the word JULIUS using ROT13 would be WHYVHF. Write a C++ program that asks the user for the name of an input file and translates the contents of that input file using ROT13. Your main function should be responsible for reading the input file and coordinating calls to a function named Rot13 that will do the translation for each character and WriteTranslatedChar that will write the translated character to a secondary file. The Rot13 function should be defined with a reference parameter that will be the initial character as input and the translated character as output. The second function named WriteTranslatedChar will have two parameters, the translated character and a reference to an ifstream data type for a secondary file named “output.rot13”, and write that translated character to this file.

- 3. In mathematics, the Fibonacci numbers are the series of numbers that exhibit the following pattern:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

In mathematical notation the sequence \(F_n\) of Fibonacci numbers is defined by the following recurrence relation: \(F_n = F_{n-1} + F_{n-2}\)

With the initial values of \(F_0 = 0\) and \(F_1 = 1\). Thus, the next number in the series is the sum of the previous two numbers. Write a program that asks the user for a positive integer N and generates the Nth Fibonacci number. Your main function should handle user input and pass that data to a function called Fib that takes an integer value N as input and a reference parameter that is assigned the Nth Fibonacci number.

- 4. Consider the following maze:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_536_0.png)

The maze begins in S and ends at E. We represent the current position in the maze using two integer variables named posX and posY. The starting location (S) is thus represented as posX = 0 and posY = 0. Movement through the maze is defined by the following rules:

- 1. MoveRight(spaces): posY = posY + spaces
- 2. MoveLeft(spaces): posY = posY - spaces
- 3. MoveDown(spaces): posX = posX + spaces
- 4. MoveUp(spaces): posX = posX - spaces

Define functions for each of the above rules such that each function has an integer reference parameter. Use these function declarations to write a C++ program that defines posX and posY, initialized to 0, and the corresponding calls to your functions that will correctly move your position in the maze from S to E ending at posX = 0, posY = 11. Print out the value of posX and posY after each function call.

- 5. Rewrite the program from Programming Problem 3 of Chapter 6 using functions. The program is to print a bar chart of the hourly temperatures for
