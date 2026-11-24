+   7. Rewrite the void function described in Programming Warm-Up Exercises 4 and 6 in Chapter 8 as a value-returning function. The function, which is called GetLeast, takes an ifstream parameter called inFile as an input parameter that is changed. It returns an int value that is the lowest value read from the file.

+   8. Rewrite the void function called Reverse that is described in Programming Warm-Up Exercises 8 and 10 in Chapter 8 as a value-returning function. It should take a string parameter as input. The function returns a string that is the character-by-character reverse of the string in the parameter. The parameter is called original.

+   9. Rewrite the void function called LowerCount that is described in Programming Warm-Up Exercise 12 of Chapter 8 as a value-returning function. The function reads a line from cin, and returns an int containing the number of lowercase letters in the line. In Appendix C, you will find the description of function islower, which returns true if its char parameter is a lowercase character.

+   10. Write a value-returning float function called SquareKm that takes two float parameters, length and width, and outputs a return value that is in square kilometers. The parameters are the length and width of an area in miles. The conversion factor for kilometers to miles is 1.6.

+   11. Write a value-returning bool function called Exhausted that takes an int parameter called filmRolls. The function keeps track of how many prints have been processed by the chemistry in a photo-processing machine. When the total number of prints exceeds 1000, it returns true. Each time the function is called, the value in the parameter is added to the total. When the total exceeds 1000, the variable containing the total is reset to zero before the function returns, under the assumption that the exhausted chemistry will be replaced before more prints are processed.

+   12. Write a value-returning string function called MonthAbbrev that takes an int value as a parameter. The parameter, month, represents the number of the month. The function returns a string containing the three-letter abbreviation for the corresponding month number. Assume that the month number is in the range of 1 to 12.

+   13. Modify the function in Exercise 12 to handle month numbers that are not in the valid range by returning the string “Inv”.

+   14. Write a value-returning float function called RunningAvg that takes a float variable, value, as its input and returns the running average of all the values that have been passed to the function since the program first called it.

# Programming Problems

+   1. Write a C++ program that defines value-returning functions for the arithmetic integer binary operations plus, minus, multiply, and divide. You should also write a value-returning function for the unary operation negate. Use your function declarations to compute the following as a single expression:

```
−((5−4)*(8/2)+7)
```

Your main function should not declare a single variable, but it should print as output the result of computing this expression. Your implementation is correct if your output yields the value –11.