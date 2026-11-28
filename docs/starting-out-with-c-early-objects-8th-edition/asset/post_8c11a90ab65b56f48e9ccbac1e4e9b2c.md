
## 4. Monkey Business

A local zoo wants to keep track of how many pounds of food each of its three monkeys eats each day during a typical week. Write a program that stores this information in a two-dimensional 3 × 7 array, where each row represents a different monkey and each column represents a different day of the week. The program should first have the user input the data for each monkey. Then it should create a report that includes the following information:

- Average amount of food eaten per day by the whole family of monkeys.
- The least amount of food eaten during the week by any one monkey.
- The greatest amount of food eaten during the week by any one monkey.

## 5. Rain or Shine

An amateur meteorologist wants to keep track of weather conditions during the past year’s three month summer season and has designated each day as either rainy (‘R’), cloudy (‘C’), or sunny (‘S’). Write a program that stores this information in a 3 × 30 array of characters, where the row indicates the month (0 = June, 1 = July, 2 = August) and the column indicates the day of the month. Note that data is not being collected for the 31st of any month. The program should begin by reading the weather data in from a file. Then it should create a report that displays for each month and for the whole three-month period, how many days were rainy, how many were cloudy, and how many were sunny. It should also report which of the three months had the largest number of rainy days. Data for the program can be found in the RainOrShine.dat file.

## 6. Lottery

Write a program that simulates a lottery. The program should have an array of 5 integers named winningDigits, with a randomly generated number in the range of 0 through 9 for each element in the array. The program should ask the user to enter 5 digits and should store them in a second integer array named player. The program must compare the corresponding elements in the two arrays and count how many digits match. For example, the following shows the winningDigits array and the Player array with sample numbers stored in each. There are two matching digits, elements 2 and 4.

| WinningDigits | 7 | 4 | 9 | 1 | 3 |
|---|---|---|---|---|---|
| player | 4 | 2 | 9 | 7 | 3 |

Once the user has entered a set of numbers, the program should display the winning digits and the player’s digits and tell how many digits matched.

## 7. Rainfall Statistics

Write a modular program that analyzes a year’s worth of rainfall data. In addition to main, the program should have a getData function that accepts the total rainfall for each of 12 months from the user and stores it in a double array. It should also have four value-returning functions that compute and return to main the totalRainfall, averageRainfall, driestMonth, and wettestMonth. These last two functions return the number of the month with the lowest and highest rainfall amounts, not the amount of rain that fell those months. Notice that this month number can be used to obtain the amount of rain that fell those months. This information should be used either by main or by a displayReport function called by main to print a summary rainfall report similar to the following:

```
2010 Rain Report for Neversnows County
Total rainfall: 23.19 inches
Average monthly rainfall: 1.93 inches
The least rain fell in January with 0.24 inches.
The most rain fell in April with 4.29 inches.
```

## 8. Chips and Salsa Version 2

Revise Programming Challenge 3 to use an array of Product objects instead of two parallel arrays. The Product class will need member variables to hold a product name and a quantity.

## 9. Stats Class and Rainfall Statistics

Create a Stats class whose member data includes an array capable of storing 30 double data values, and whose member functions include total, average, lowest, and highest functions for returning information about the data to the client program. These are general versions of the same functions you created for Programming Challenge 7, but now they belong to the Stats class, not the application program. In addition to these functions, the Stats class should have a Boolean storeValue function that accepts a double value from the client program and stores it in the array. It is the job of this function to keep track of how many values are currently in the array, so it will know where to put the next value it receives and will know how many values there are to process when it is carrying out its other functions. It is also the job of this function to make sure that no more than 30 values are accepted. If the storeValue function is able to successfully store the value sent to it, it should return true to the client program. However, if the client program tries to store a thirty-first value, the function should not store the value and should return false to the client program.

The client program should create and use a Stats object to carry out the same rainfall analysis requested by Programming Challenge 7. Notice that the Stats object does no I/O. All input and output is done by the client program.

## 10. Stats Class and Track Statistics

Write a client program that uses the Stats class you created for Programming Challenge 9 to store and analyze “best” 100-yard dash times for each of the 15 runners on a track team. As in Programming Challenge 8, all I/O is done by the client program. In addition to main, the client program should have two other functions: a getData function to accept input from the user and send it to the Stats object and a createReport function that creates and displays a report similar to the one shown here,

```
Tulsa Tigers Track Team
Average 100 yard-dash time: 11.16 seconds
Slowest runner: Jack 13.09 seconds
Fastest runner: Will 10.82 seconds
```

## 11. Character Converter Class

Create a `CharConverter` class that performs various operations on strings. It should have the following two public member functions to start with. Your instructor may ask you to add additional functions to the class.

- The `uppercase` member function accepts a string and returns a copy of it with all lowercase letters converted to uppercase. If a character is already uppercase, or is not a letter, it should be left alone.
- The `properwords` member function accepts a string of words separated by spaces and returns a copy of it with the first letter of each word converted to uppercase.

Write a simple program that uses the class. It should prompt the user to input a string. Then it should call the `properwords` function and display the resulting string. Finally, it should call the `uppercase` function and display this resulting string. The program should loop to allow additional strings to be converted and displayed until the user chooses to quit.

## 12. Driver's License Exam

The State Department of Motor Vehicles (DMV) has asked you to write a program that grades the written portion of the driver's license exam, which has 20 multiple choice questions. Here are the correct answers:

| 1. B | 5. C | 9. C | 13. D | 17. C |
|---|---|---|---|---|
| 2. D | 6. A | 10. D | 14. A | 18. B |
| 3. A | 7. B | 11. B | 15. D | 19. D |
| 4. A | 8. A | 12. C | 16. C | 20. A |

To do this you should create a `TestGrader` class. The class will have an `answers` array of 20 characters, which holds the correct test answers. It will have two public member functions that enable user programs to interact with the class: `setKey` and `grade`. The `setKey` function receives a 20-character string holding the correct answers and copies this information into its `answers` array. The `grade` function receives a 20-character array holding the test taker's answers and compares each of their answers to the correct one. An applicant must correctly answer 15 or more of the 20 questions to pass the exam. After “grading” the exam, the grade function should create and return to the user a string that includes the following information:

- a message indicating whether the applicant passed or failed the exam
- the number of right answers and the number of wrong answers
- a list of the question numbers for all incorrectly answered questions.

The client program that creates and uses a `TestGrader` object should first make a single call to `setKey`, passing it a string containing the 20 correct answers. Once this is done it should allow a test taker’s 20 answers to be entered, making sure only answers of A–D are accepted, and store them in a 20-character array. Then it should call the `grade` function to grade the exam and should display the string the function returns. The program should loop to allow additional tests to be entered and graded until the user indicates a desire to quit.
