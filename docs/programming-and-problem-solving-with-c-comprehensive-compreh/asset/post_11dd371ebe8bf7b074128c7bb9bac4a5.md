
### 17. What's wrong with the following function?

```
void Maximum (int a, int b, int& max)
{
    if (a > b)
        max = a;

    else
        max = b;
    return max;
}
```

### 18. Using a reference parameter in a value-returning function makes which kind of programming error more likely?

## Programming Warm-Up Exercises

- 1. The following program is written in a very poor style that uses global variables instead of parameters and arguments, resulting in unwanted side effects. Rewrite it using good style.

```
#include <iostream>
using namespace std;
int Power ();
int pow;
int x;
int result;
int main ()
{
    cout << "Enter power: ";
    cin >> pow;
    cout << "Enter value to be raised to power: ";
    cin >> x;
    cout << Power(x, pow);
}
int Power()
{
    result = 1;
    while (pow > 0)
    {
        result = result * x;
        pow--;
    }
    return result;
}
```

- 2. Write the heading for a **bool** function **Equals** that has two value **float** parameters, **x** and **y**.

- 3. Write the function prototype for the function in Exercise 2.

- 4. Write the body for the function in Exercise 2 that compares **x** and **y**, returning **true** if their difference is less than 0.00000001, and **false** otherwise.

- 5. Write the heading and function prototype for a **float** function called **ConeVolume** that takes two value **float** parameters, radius and height.

- 6. Write the body for the function heading in Exercise 5. The body computes the volume of a cone using the following formula:

$\frac{1}{3} \pi \times \text{radius}^2 \times \text{height}$

- 7. Rewrite the void function described in Programming Warm-Up Exercises 4 and 6 in **Chapter 8** as a value-returning function. The function, which is called GetLeast, takes an ifstream parameter called infile as an input parameter that is changed. It returns an int value that is the lowest value read from the file.

- 8. Rewrite the void function called Reverse that is described in Programming Warm-Up Exercises 8 and 10 in Chapter 8 as a value-returning function. It should take a string parameter as input. The function returns a string that is the character-by-character reverse of the string in the parameter. The parameter is called original.

- 9. Rewrite the void function called LowerCount that is described in Programming Warm-Up Exercise 12 of Chapter 8 as a value-returning function. The function reads a line from cin, and returns an int containing the number of lowercase letters in the line. In Appendix C, you will find the description of function islower, which returns true if its char parameter is a lowercase character.

- 10. Write a value-returning float function called SquareKm that takes two float parameters, length and width, and outputs a return value that is in square kilometers. The parameters are the length and width of an area in miles. The conversion factor for kilometers to miles is 1.6.

- 11. Write a value-returning bool function called Exhausted that takes an int parameter called filmRolls. The function keeps track of how many prints have been processed by the chemistry in a photo-processing machine. When the total number of prints exceeds 1000, it returns true. Each time the function is called, the value in the parameter is added to the total. When the total exceeds 1000, the variable containing the total is reset to zero before the function returns, under the assumption that the exhausted chemistry will be replaced before more prints are processed.

- 12. Write a value-returning string function called MonthAbbrev that takes an int value as a parameter. The parameter, month, represents the number of the month. The function returns a string containing the three-letter abbreviation for the corresponding month number. Assume that the month number is in the range of 1 to 12.

- 13. Modify the function in Exercise 12 to handle month numbers that are not in the valid range by returning the string "Inv".

- 14. Write a value-returning float function called RunningAvg that takes a float variable, value, as its input and returns the running average of all the values that have been passed to the function since the program first called it.

## Programming Problems

- 1. Write a C++ program that defines value-returning functions for the arithmetic integer binary operations plus, minus, multiply, and divide. You should also write a value returning function for the unary operation negate. Use your function declarations to compute the following as a single expression:

```
-(((5-4)*(8/2))+7)
```

Your main function should not declare a single variable, but it should print as output the result of computing this expression. Your implementation is correct if your output yields the value –11.

- 2. Use your function declarations in Problem 1 to define two additional integer functions for power and factorial. Use your new function declarations to compute as a single expression the following:

```
(5! + 4!)^3
```

Your main function should not declare a single variable but it should print as output the result of computing this expression. Your implementation is correct if your output yields the value 2985984.

- 3. ROT13 (rotate by 13 places) is a simple letter substitution cipher that is an instance of a Caesar cipher developed in ancient Rome and used by Julius Caesar who used it in his private correspondence. ROT13 replaces a letter with the letter 13 letters after it in the alphabet. The following table demonstrates the translation in ROT13:

| Letter | ROT13 |
|--------|-------|
| A | N |
| B | O |
| C | P |
| D | Q |
| E | R |
| F | S |
| G | T |
| H | U |
| I | V |
| J | W |
| K | X |
| L | Y |
| M | Z |

Thus, the translation of the word JULIUS using ROT13 would be WHYVHF. Write a C++ program that asks the user for the name of an input file and translates the contents of that input file using ROT13. Your **main** function should be responsible for reading the input file and coordinating calls to a value returning function named **Rot13** that will do the translation for each character and **WriteTranslatedChar** that will write the translated character to a secondary file. The **Rot13** function takes as input the character to be translated and returns the translated character. The second function named **WriteTranslatedChar** will have two parameters, the translated character and a reference to an ifstream data type for a secondary file named “output.rot13”, and write that translated character to this file.

- 4. In mathematics, the Fibonacci numbers are the series of numbers that exhibit the following pattern:

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, ...

In mathematical notation the sequence F_n of Fibonacci numbers is defined by the following recurrence relation:

```
F_n = F_{n-1} + F_{n-2}
```

With the initial values of F_0 = 0 and F_1 = 1. Thus, the next number in the series is the sum of the previous two numbers. Write a program that asks the user for a positive integer N and generates the Nth Fibonacci number. Your main function should handle user input and pass that data to a function called Fib that takes an integer value N as input and returns the Nth Fibonacci number.

- 5. You are working on a project that requires climate data for a location. The maximum daily change in barometric pressure is one aspect of climate that your company needs. You have a file (barometric.dat) containing hourly barometer readings taken over the course of a year. Each line of the file contains the readings for a single day, separated by blanks. Each reading is expressed in inches of mercury, so it is a decimal number ranging from approximately 28.00 to 32.00. For each line of data, you need to determine the maximum and minimum readings, and output the difference between those readings to file differences.dat. Each output value should appear on a separate line of the file. Once the file has been read, the program should output the greatest and least differences for the year on cout. Develop the program using functional decomposition, and use proper style and
