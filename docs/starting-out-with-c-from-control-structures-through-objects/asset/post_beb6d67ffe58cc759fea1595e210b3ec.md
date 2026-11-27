
Demonstrate the function in a program that asks the user to enter the necessary data and displays the amount of the profit or loss.

## 20. Multiple Stock Sales

Use the function that you wrote for Programming Challenge 19 (Stock Profit) in a program that calculates the total profit or loss from the sale of multiple stocks. The program should ask the user for the number of stock sales, and the necessary data for each stock sale. It should accumulate the profit or loss for each stock sale and then display the total.

## 21. isPrime Function

A prime number is a number that is only evenly divisible by itself and 1. For example, the number 5 is prime because it can only be evenly divided by 1 and 5. The number 6, however, is not prime because it can be divided evenly by 1, 2, 3, and 6.

Write the function name isPrime, which takes an integer as an argument and returns true if the argument is a prime number, or false otherwise. Demonstrate the function in a complete program.

> TIP: Recall that the % operator divides one number by another, and returns the remainder of the division. In an expression such as num1 % num2, the % operator will return 0 if num1 is evenly divisible by num2.

## 22. Prime Number List

Use the isPrime function that you wrote in Programming Challenge 21 in a program that stores a list of all the prime numbers from 1 through 100 in a file.

## 23. Rock, Paper, Scissors Game

Write a program that lets the user play the game of Rock, Paper, Scissors against the computer. The program should work as follows.

- 1. When the program begins, a random number in the range of 1 through 3 is generated. If the number is 1, then the computer has chosen rock. If the number is 2, then the computer has chosen paper. If the number is 3, then the computer has chosen scissors. (Don't display the computer's choice yet.)
- 2. The user enters his or her choice of “rock”, “paper”, or “scissors” at the keyboard. (You can use a menu if you prefer.)
- 3. The computer's choice is displayed.
- 4. A winner is selected according to the following rules:

- If one player chooses rock and the other player chooses scissors, then rock wins. (The rock smashes the scissors.)
- If one player chooses scissors and the other player chooses paper, then scissors wins. (Scissors cuts paper.)
- If one player chooses paper and the other player chooses rock, then paper wins. (Paper wraps rock.)
- If both players make the same choice, the game must be played again to determine the winner.

Be sure to divide the program into functions that perform each major task.

## Group Project

## 24. Travel Expenses

This program should be designed and written by a team of students. Here are some suggestions:

- One student should design function main(), which will call the other functions in the program. The remainder of the functions will be designed by other members of the team.
- The requirements of the program should be analyzed so each student is given about the same work load.
- The parameters and return types of each function should be decided in advance.
- Stubs and drivers should be used to test and debug the program.
- The program can be implemented as a multifile program, or all the functions can be cut and pasted into the main file.

Here is the assignment: Write a program that calculates and displays the total travel expenses of a businessperson on a trip. The program should have functions that ask for and return the following:

- The total number of days spent on the trip
- The time of departure on the first day of the trip, and the time of arrival back home on the last day of the trip
- The amount of any round-trip airfare
- The amount of any car rentals
- Miles driven, if a private vehicle was used. Calculate the vehicle expense as $0.27 per mile driven
- Parking fees (The company allows up to $6 per day. Anything in excess of this must be paid by the employee.)
- Taxi fees, if a taxi was used anytime during the trip (The company allows up to $10 per day, for each day a taxi was used. Anything in excess of this must be paid by the employee.)
- Conference or seminar registration fees
- Hotel expenses (The company allows up to $90 per night for lodging. Anything in excess of this must be paid by the employee.)
- The amount of each meal eaten. On the first day of the trip, breakfast is allowed as an expense if the time of departure is before 7 a.m. Lunch is allowed if the time of departure is before 12 noon. Dinner is allowed on the first day if the time of departure is before 6 p.m. On the last day of the trip, breakfast is allowed if the time of arrival is after 8 a.m. Lunch is allowed if the time of arrival is after 1 p.m. Dinner is allowed on the last day if the time of arrival is after 7 p.m. The program should only ask for the amounts of allowable meals. (The company allows up to $9 for breakfast, $12 for lunch, and $16 for dinner. Anything in excess of this must be paid by the employee.)

The program should calculate and display the total expenses incurred by the businessperson, the total allowable expenses for the trip, the excess that must be reimbursed by the businessperson, if any, and the amount saved by the businessperson if the expenses were under the total allowed.

Input Validation: Do not accept negative numbers for any dollar amount or for miles driven in a private vehicle. Do not accept numbers less than 1 for the number of days. Only accept valid times for the time of departure and the time of arrival.

| 7.1 Arrays Hold Multiple Values | 7.9 Arrays with Three or More Dimensions |
| --- | --- |
| 7.2 Accessing Array Elements | 7.10 Focus on Problem Solving and Program Design: A Case Study |
| 7.3 No Bounds Checking in C++ | 7.11 If You Plan to Continue in Computer Science: Introduction to the STL vector |
| 7.4 Array Initialization | |
| 7.5 Processing Array Contents | |
| 7.6 Focus on Software Engineering: Using Parallel Arrays | |
| 7.7 Arrays as Function Arguments | |
| 7.8 Two-Dimensional Arrays | |

## Arrays Hold Multiple Values

**CONCEPT:** An array allows you to store and work with multiple values of the same data type.

The variables you have worked with so far are designed to hold only one value at a time. Each of the variable definitions in Figure 7-1 causes only enough memory to be reserved to hold one value of the specified data type.

An array works like a variable that can store a group of values, all of the same type. The values are stored together in consecutive memory locations. Here is a definition of an array of integers:

```
int days[6];
```

### Figure 7-1

```
int count;             Enough memory for 1 int
                          [12314]
float price;           Enough memory for 1 float
                          [56.981]
char letter;           Enough memory for 1 char
                          [A]
```

The name of this array is days. The number inside the brackets is the array's size declarator. It indicates the number of elements, or values, the array can hold. The days array can store six elements, each one an integer. This is depicted in Figure 7-2.

### Figure 7-2

```
days array: enough memory for six int values

Element 0   Element 1   Element 2   Element 3   Element 4   Element 5
```

An array's size declarator must be a constant integer expression with a value greater than zero. It can be either a literal, as in the previous example, or a named constant, as shown in the following:

```
const int NUM_DAYS = 6;
int days[NUM_DAYS];
```

Arrays of any data type can be defined. The following are all valid array definitions:

```
float temperatures[100]; // Array of 100 floats
string names[10];        // Array of 10 string objects
long units[50];          // Array of 50 long integers
double sizes[1200];      // Array of 1200 doubles
```

## Memory Requirements of Arrays

The amount of memory used by an array depends on the array's data type and the number of elements. The hours array, defined here, is an array of six shorts.

```
short hours[6];
```

On a typical PC, a short uses two bytes of memory, so the hours array would occupy 12 bytes. This is shown in Figure 7-3.
