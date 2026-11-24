
## Programming Warm-Up Exercises

- 1. Write a Switch statement that outputs the day of the week to **cout** according to the **int** value in **day** that ranges from 0 to 6, with 0 being Sunday.

- 2. Extend the Switch statement in Exercise 1 so that it outputs "Error" if the value in **day** is not in the range of 0 through 6.

- 3. Write a For loop that outputs the days of the week, each on a separate line, starting on Saturday and working backward to Sunday.

- 4. Change the For loop in Exercise 3 so that it outputs the days of the week in forward order, starting on Wednesday and going through Tuesday.

- 5. Write a Do-While loop that prompts for and inputs a user entry of "Y" or "N". If the user fails to enter a correct value, the loop outputs an error message and then repeats the request for the user to enter the value.

- 6. Write a code segment that adds up the positive integers, starting at 1, until the sum equals or exceeds a value read from the keyboard, and then prints the last integer added to the sum. Use a Do-While loop to do the summing.

- 7. Write a nested For loop that prints out a multiplication table for the integers 1 through 10.

- 8. Write a nested For loop that prints a filled right triangle of stars, one star on the first line, two on the next, and so on, up to the tenth line having ten stars.

- 9. Rewrite the nested loop in Exercise 8 with Do-While loops.

- 10. Rewrite the nested loop in Exercise 8 with While loops.

- 11. Write a code segment, using For loops, that prints a hollow rectangle of stars whose width and height are specified by two values read from the keyboard. The top and bottom of the rectangle is a solid row of stars, each row between the top and bottom consists of a star, then width - 2 spaces, and another star.

- 12. Write a nested For loop that outputs the hours and minutes in the period from 3:15 to 7:30.

- 13. Extend the loop in Exercise 12 to also output seconds.

- 14. How many lines do the loops in Exercises 12 and 13 output?

- 15. Write assignment expression statements that do the following:
    - a. Add 7 to the variable **days**
    - b. Multiply the value in variable **radius** by 6.2831853
    - c. Subtract 40 from variable **workHours**
    - d. Divide variable **average** by variable **count**

- 16. Write an expression whose result is the number of bits in a value of type long.

- 17. Use the C++ precedence rules to remove any unnecessary parentheses from the following expressions:
    - a. ((a * b)) + (c * d)
    - b. (a * b) / (c * d)
    - c. ((a + b) / (c / (d + e)) * f)
    - d. (((a + b) / (c + d)) * (e + f))
    - e. ((-a + b) <= (c * d)) && ((a + b) >= (c - d))

## Programming Problems

- 1. Programming Problem 3 in Chapter 5 asked you to write a program that takes a letter as input and outputs the corresponding word in the International Civil Aviation Organization Alphabet. Extend the program so that it inputs a string and outputs the series of ICAO words that would be used to spell it out. For example: Enter string: program Phonetic version is: Papa Romeo Oscar Golf Romeo Alpha Mike

Write the program so that it determines the word corresponding to a specified letter using a Switch statement instead of an If structure. For ease of reference, the ICAO alphabet is repeated here:

| A | Alpha |
| B | Bravo |
| C | Charlie |
| D | Delta |
| E | Echo |
| F | Foxtrot |
| G | Golf |
| H | Hotel |
| I | India |
| J | Juliet |
| K | Kilo |
| L | Lima |
| M | Mike |
| N | November |
| O | Oscar |
| P | Papa |
| Q | Quebec |
| R | Romeo |
| S | Sierra |
| T | Tango |
| U | Uniform |
| V | Victor |
| W | Whiskey |
| X | X-ray |
| Y | Yankee |
| Z | Zulu |

Be sure to use proper formatting and appropriate comments in your code. Provide appropriate prompts to the user. The output should be clearly labeled and neatly formatted.

- 2. Programming Problem 4 in Chapter 5 asked you write a C++ program that asks the user to enter his or her weight and the name of a planet. The program was then to output how much the user would weigh on that planet. Rewrite that program so that the selection of the factor to use in computing the weight is made with a Switch statement instead of an If structure.

For ease of reference, the information of the original problem is repeated here. The following table gives the factor by which the weight must be multiplied for each planet. The program should output an error message if the user doesn't type a correct planet name. The prompt and the error message should make it clear to the user how a planet name must be entered. Be sure to use proper formatting and appropriate comments in your code. The output should be clearly labeled and neatly formatted.

| Planet | Factor |
|---|---|
| Mercury | 0.4155 |
| Venus | 0.8975 |
| Earth | 1.0 |
| Moon | 0.166 |
| Mars | 0.3507 |
| Jupiter | 2.5374 |
| Saturn | 1.0677 |
| Uranus | 0.8947 |
| Neptune | 1.1794 |
| Pluto | 0.0899 |

- 3. You are working for a company that has traveling salespeople. The salespeople call in their sales to a fulfillment desk, where the sales are all entered into a file. Each sale is recorded as one line on the file sales.dat as a salesperson ID number, an item number, and a quantity, with all three items separated by blanks. There are 10 salespeople, with IDs of 1 through 10. The company sells eight different products, with IDs of 7 through 14 (some older products have been discontinued). The unit prices of the products are given here:

| Product Number | Unit Price |
|---|---|
| 7 | 345.00 |
| 8 | 853.00 |
| 9 | 471.00 |
| 10 | 933.00 |
| 11 | 721.00 |
| 12 | 663.00 |
| 13 | 507.00 |
| 14 | 259.00 |

You have been asked to write a program that reads in the sales file, and generates a separate file for each salesperson containing just that individual's sales. Each line from the sales file is copied to the appropriate salesperson file (salespers1.dat through salespers10.dat), with the salesperson ID omitted. The total for the sale (quantity times unit price) is appended to the record. At the end of processing, the total sales for each salesperson should be output with informative labels to cout. Use functional decomposition to design the program. Be sure that the program handles invalid ID numbers. If a salesperson ID is invalid, write an error message to cout. If a product number is invalid, write the error message to the salesperson's file and don't compute a total for that sale. There should be ample opportunity to use Switch statements and value-returning functions in this application.

- 4. Write a number-guessing game in which the computer selects a random number in the range of 0 to 100, and users get a maximum of 20 attempts to guess it. At the end of each game, users should be told whether they won or lost, and then be asked whether they want to play again. When the user quits, the program should output the total number of wins and losses. To make the game more interesting, the program should vary the wording of the messages that it outputs for winning, for losing, and for asking for another game. Create as many as 10 different messages for each of these cases, and use random numbers to choose among them. See Appendix C.7 for information on the C++ random-number generator functions. This application should provide a good opportunity for you to use a Do-While statement and Switch statements. Use functional decomposition to solve the problem, write your C++ code using good style and documenting comments, and have fun to the question is “no.” You should be able to code this easily using a Do-While statement.

## Case Study Follow-Up

- 1. Which changes would be necessary in the RichUncle program if uppercase letters and lowercase were to be counted as members of the same category?

- 2. You decide that you are interested in counting the number of words in the text. How might you estimate this number?

- 3. Given that you can calculate the number of words in the text, how can you calculate the average word length?

- 4. Can you think of any other characteristics of a person’s writing style that you might be able to measure?

- 1. The rule we give for type coercion is a simplified version of the rule found in the C++ language definition. The complete rule has more to say about unsigned types, which we rarely use in this book.
