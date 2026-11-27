
## 6. Lottery

Write a program that simulates a lottery. The program should have an array of 5 integers named winningDigits, with a randomly generated number in the range of 0 through 9 for each element in the array. The program should ask the user to enter 5 digits and should store them in a second integer array named player. The program must compare the corresponding elements in the two arrays and keep a count of the digits that match. The following shows the program output with example input and the following array with sample numbers stored in each. There are two matching digits, elements 2 and 4.

| MatchingDigits | 7 | 4 | 9 | 1 | 3 |
|---|---|---|---|---|---|
| player | 4 | 2 | 9 | 7 | 3 |

Once the user has entered a set of numbers, the program should display the winning digits and the player's digits and tell how many digits matched.

Input validation: Do not accept player inputs less than 0 or greater than 9.

## 7. Rainfall Statistics

Write a modular program that analyzes a year's worth of rainfall data. In addition to main, the program should have a getData function that accepts the total rainfall for each of 12 months from the user, and stores it in a double array. It should also have four value-returning functions that compute and return to main the totalRainfall, averageRainfall, driestMonth, and wettestMonth. These last two functions return the number of the month with the lowest and highest rainfall amounts, not the amount of rain that fell those months. Notice that this month number can be used to obtain the amount of rain that fell those months. This information should be used either by main or by a displayRainfall function called by main to print a summary rainfall report similar to the following:

```
2011 Rain Report for Fremont County
Total rainfall: 33.19 inches
Average monthly rainfall: 2.76 inches
The most rain fell in January with 4.24 inches.
The least rain fell in April with 4.29 inches.
```

Input validation: Do not accept rainfall amounts less than 0.

## 8. State Class and Rainfall Statistics

Create a state class whose member data includes an array capable of storing 30 double data values, and whose member functions include total, average, lowest, and highest functions for rainfall. This program should use the client program. These are generated versions of the client functions you created for Programming Challenge 7, but now they belong to the state class, not the application program. In addition to these functions, the state class should have a Boolean isValid function that accepts a double value from main and returns true if the value is in the range of valid data values to store. It is the job of this function to keep track of how many values are currently in the array, so it will know where to put the next value it receives and will know how many values there are to process. It will also carry out any input validation that is necessary. If the calling function fails to ensure that no more than 30 values are accepted. If the storeValue function is able to successfully store the value sent to it, it should return true to the client program. However, if the client program tries to store a thirty-first value, the function should not store the value and should return false to the client program.

The client program should create and use a state object to carry out the same rainfall analysis requested by Programming Challenge 7. Notice that the state object does no I/O. All input and output is done by the client program.

## 9. State Class and Track Statistics

Write a client program that uses the state class you created for Programming Challenge 8 to store and analyze "best" 100-yard dash times for each of the 15 runners on a track team. As in Programming Challenge 8, all I/O is done by the client program. In addition to main, the client program should have two other functions: a function to accept input from the user and validate it, and a function that creates and displays a report similar to the one shown here.

| Item | Details |
|---|---|
| 100-Yard Dash Team | |
| Average yards-time: 11.14 seconds | |
| Slowest runner: Jill 23.29 seconds | |
| Fastest runner: Bill 20.49 seconds | |

Input validation: Do not accept times less than 0.

## 10. Character Converter Class

Create a charConverter class that performs various operations on strings. It should have the following two public member functions:

- The upcase member function accepts a string object and returns the string with all lowercase letters converted to uppercase. If a character is already uppercase, or is not a letter, it should be left alone.

- The propercase member function accepts a string object consisting of words separated by spaces and returns it with the first letter of each word converted to uppercase.

Write a simple program that uses the class. It should prompt the user to input a string, display it, call one or the other of the class functions to convert it, then display the converted string. The program should loop to allow additional strings to be converted and displayed until the user chooses to quit.

## 11. Driver's License Exam

The State Department of Motor Vehicles (DMV) has asked you to write a program that grades the written portion of the driver's license exam, which has 20 multiple choice questions. Here are the correct answers:

| A | B | C | D | E |
|---|---|---|---|---|
| 2-D | 6-B | 10-D | 14-A | 18-C |
| 3-A | 7-B | 11-B | 15-A | 19-B |
| 4-A | 8-A | 12-C | 16-C | 20-A |

To do this, you should create a testGrader class. The class will have an array of 20 characters, which holds the correct test answers. It will have two public member functions that enable user programs to interact with the class: setkey and grade. The setkey function receives a 20-character string holding the correct answers, and copies this information into its answers array. The grade function receives a 20-character array holding the test taker's answers and compares each of their answers to the correct one. After 'grading' the exam, the function should display a message indicating whether the applicant passed or failed the exam. An applicant must correctly answer 15 of the 20 questions to pass the exam. The function should then display the total number of correctly answered questions, the total number of incorrectly answered questions, and a list of the question numbers for all incorrectly answered questions.

The client program that creates and uses a TestGrader object should first make a single call to setKey, passing a string containing the 20 correct answers. Once this is done, it should allow a test taker’s 20 answers to be entered one at a time in a 20-character array, and then call the grade function to grade the exam. The program should loop to allow additional tests to be entered and graded until the user indicates a desire to quit.

Input Validation: Only accept the letters A,B,C, and D for the test answers.

## 12. Array of Payroll Objects

Design a Payroll class that has data members for an employee’s hourly pay rate and number of hours worked. The class should have an array of seven Employee objects. The program should read the number of hours each employee worked and their hourly pay rate from a file and call class functions to store this information in the appropriate objects. It should then call a class function, once for each object, to return the employee’s gross pay. Store this information in a file. Sample data to test this program can be found in the payroll.dat file.

## 13. Drink Machine Simulator

Create a class that simulates and manages a soft drink machine. Information on each drink type should be stored in a structure that has data members to hold the drink name, the drink price, and the number of drinks of that type currently in the machine.

The class should have an array of five of these structures, initialized with the following data.

| Drink Name | Cost | Number in Machine |
|---|---|---|
| Cola | .75 | 20 |
| Root Beer | .75 | 20 |
| Orange Soda | .75 | 20 |
| Grape Soda | .75 | 20 |
| Bottled water | 1.00 | 20 |

The class should have two public member functions, `displayChoices` (which displays a menu of drink names and prices) and `buyDrink` (which handles a sale). The class should also have at least two private member functions, `inputMoney`, which is called by `buyDrink` to accept, validate, and accumulate money input, and `dispenseProduct`, which is called by the destructor to report how many of each drink type remain in the machine at the end of the day and how much money was collected. You may want to use additional functions to make the program more modular.

The client program that uses the class should have a main program loop which allows the user to keep making drink purchases until the patron wishes to quit the program. If the patron selects a drink, the `buyDrink` class member function is called to handle the actual sale. This function should be passed the patron's drink choice. Here is what the `buyDrink` function should do:

- The patron selects a drink.
- If the patron no longer wishes to make the purchase, return all input money.
- If the machine is out of the requested soda,
