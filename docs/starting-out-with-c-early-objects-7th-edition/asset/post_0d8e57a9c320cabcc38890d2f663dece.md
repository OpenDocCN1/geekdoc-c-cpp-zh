
number of students in the class, then reads in that many names. Once all the names have been read in it reports which student would be at the front of the line and which one would be at the end of the line. You may assume that no two students have the same name.

Input Validation: Do not accept a number less than 1 or greater than 25 for the number of students.

## 14. Rate of Inflation

The annual rate of inflation is the rate at which prices increase in value. For example, if the annual rate of inflation is 3%, then in one year it will cost $1030 to buy the goods that could have been purchased for $1000 today. Put another way, a year from now $1000 will only buy 1/1.03 * $1000, or $970.87, worth of goods. Two years from now $1000 will only buy 1/1.03 * $970.87, or $942.59 worth of goods. Write a program that calculates how much $1000 will be worth after inflation and then reports how much $1000 today will be worth each year for the next 10 years.

Input Validation: Do not accept an inflation rate less than 1% or greater than 15%.

## 15. Population

Write a program that will predict the size of a population of organisms. The program should ask the user for the starting number of organisms, their average daily population increase (as a percentage of current population), and the number of days they will multiply. A loop should display the size of the population for each day.

Input Validation: Do not accept a number less than two for the starting size of the population. Do not accept a negative number for average daily population increase. Do not accept a number less than one for the number of days they will multiply.

## 16. Math Tutor

This program started in Chapter 3 and was modified in Chapter 4. Starting with the version described in Chapter 4, modify the program again so it displays a menu allowing the user to select an addition, subtraction, multiplication, or division problem. Finally, after the user selects the type of problem, the program should present the user with the problem. After the user has finished the math problem, the program should display the menu again. This process is repeated until the user chooses to quit the program.

Input Validation: If the user selects an item not on the menu, display an error message and display the menu again.

## 17. Hotel Suites Occupancy

Write a program that calculates the occupancy rate of the 120 suites (10 per floor) located on the top 6 floors of a 15-story luxury hotel. These are floors 10–12 and 14–16 because, like many hotels, there is no 13th floor. Solve the problem by using a single loop that loops once for each floor between 10 and 16, and, on each iteration, asks the user to input the number of suites that are occupied on that floor. After all iterations, the program should display how many suites the hotel has, how many of them are occupied, and what percentage of them are occupied.

Input Validation: Do not accept a value less than 0 or more than 20 for the number of suites occupied on a given floor.

## 18. Rectangle Display

Write a program that asks the user for two positive integers between 2 and 10 to use for the length and width of a rectangle. If the numbers are different, the larger of the two numbers should be used for the length and the smaller for the width. The program should then display a rectangle of this size on the screen using the character X. For example, if the user enters either 2 or 5 for X, the program should display the following: xxxxx xxxxx

## 19. Diamond Display

Write a program that uses nested loops to display the diamond pattern shown below.

```
   *
  ***
 *****
*******
 *****
  ***
   *
```

## 20. Triangle Display

Write a program that uses nested loops to display the triangle pattern shown below.

```
*
**
***
****
*****
```

## 21. Arrowhead Display

Write a program that uses nested loops to display the arrowhead pattern shown below.

```
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```

## 22. Sales Bar Chart

Write a program that asks the user to enter today's sales rounded to the nearest $100 for each of three stores. The program should then display a bar graph comparing each store's sales. Create each bar in the graph by displaying a row of asterisks. Each asterisk should represent $100 of sales.

Here is an example of the program's output. User input is shown in bold.

```
Enter today's sales for store 1: 1000[Enter]
Enter today's sales for store 2: 1200[Enter]
Enter today's sales for store 3: 1800[Enter]

DAILY SALES
************************************
Store 1: **********
Store 2: ************
Store 3: ********************
```

Input Validation: Do not accept sales figures less than $0.00.

## 23. Population Bar Chart

Write a program that produces a bar chart showing the population growth of Prairieville, a small town in the Midwest, at 20 year intervals during the past 100 years. The program should read in the population figures (in thousands) for the years 1900, 1920, 1940, 1960, 1980, and 2000 from a file. For each year it should display the date and a bar consisting of one asterisk for each 1000 people. The data can be found in the People.dat file.

Here is an example of how the chart might begin:

PRAIRIEVILLE POPULATION GROWTH

## 24. Payroll Report

Write a program that displays a weekly payroll report. A loop in the program should ask the user for the employee number, gross pay, state tax, federal tax, and FICA withholdings. The loop will terminate when 0 is entered for the employee number. After the data is entered, the program should display totals for gross pay, state tax, federal tax, FICA withholdings, and net pay.

Input Validation: Do not accept negative numbers for any of the items entered. If the state tax + federal tax + FICA withholdings for any employee is greater than gross pay, print an error message and ask the user to reenter the data for that employee.

## 25. Savings Account Balance

Write a program that calculates the balance of a savings account at the end of a three-month period. It should ask the user for the starting balance and the annual interest rate. A loop should then iterate once for every month in the period, performing the following:

- A) Ask the user for the total amount deposited into the account during that month. Do not accept negative numbers. This amount should be added to the balance.
- B) Ask the user for the total amount withdrawn from the account during that month. Do not accept negative numbers or numbers greater than the balance after the deposits for the month have been added in.
- C) Calculate the interest for that month. The monthly interest rate is the annual interest rate divided by 12. Multiply the monthly interest rate by the average of that month's starting and ending balance to get the interest amount for the month. This amount should be added to the balance.

After the last iteration, the program should display a final report that includes the following information:

- starting balance at the beginning of the three-month period.
- total deposits made during the three months.
- total withdrawals made during the three months.
- total interest posted to the account during the three months.
- final balance.

## 26. Using Files—Student Line Up

Modify the Student Line Up program described in Programming Challenge 13 so that it gets the names from a data file. Names should be read in until there is no more data to read. Data to test your program can be found in the LineUp.dat file.

## 27. Using Files—Savings Account Balance Modification

Modify the Savings Account Balance program described in Programming Challenge 25 so that it writes the final report to a file. After the program runs, print the file to hand in to your instructor.

## CHAPTER 6 Functions

### TOPICS

- 6.1 Modular Programming
- 6.2 Defining and Calling Functions
- 6.3 Function Prototypes
- 6.4 Sending Data Into a Function
- 6.5 Passing Data by Value
- 6.6 The return Statement
- 6.7 Returning a Value from a Function
- 6.8 Returning a Boolean Value
- 6.9 Using Functions in a Menu-Driven Program
- 6.10 Local and Global Variables
- 6.11 Static Local Variables
- 6.12 Default Arguments
- 6.13 Using Reference Variables as Parameters
- 6.14 Overloading Functions
- 6.15 The exit() Function
- 6.16 Stubs and Drivers
- 6.17 Little Lotto Case Study
- 6.18 Trying It All Together: Glowing Jack-o'-lantern
