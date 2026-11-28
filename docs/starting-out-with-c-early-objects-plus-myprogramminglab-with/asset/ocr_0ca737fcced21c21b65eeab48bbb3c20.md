# Programming Challenges

These programming challenges can all be written either with or without the use of classes. Your instructor will tell you which approach you should use.

# 1. Charge Account Validation

Write a program that lets the user enter a charge account number. The program should determine if the number is valid by checking for it in the following list:

| 5658845 | 4520125 | 7895122 | 8777541 | 8451277 | 1302850 |
| 8080152 | 4562555 | 5552012 | 5050552 | 7825877 | 1250255 |
| 1005231 | 6545231 | 3852085 | 7576651 | 7881200 | 4581002 |

Initialize a one-dimensional array with these values. Then use a simple linear search to locate the number entered by the user. If the user enters a number that is in the array, the program should display a message saying the number is valid. If the user enters a number not in the array, the program should display a message indicating it is invalid.

# 2. Lottery Winners

A lottery ticket buyer purchases ten tickets a week, always playing the same ten five-digit “lucky” combinations. Write a program that initializes an array with these numbers and then lets the player enter this week’s winning five-digit number. The program should perform a linear search through the list of the player’s numbers and report whether or not one of the tickets is a winner this week. Here are the numbers:

![](bbox=[0.062, 0.415, 0.156, 0.522])

| 13579 | 26791 | 26792 | 33445 | 55555 |
| 62483 | 77777 | 79422 | 85647 | 93121 |

# 3. Lottery Winners Modification

Modify the program you wrote for Programming Challenge 2 (Lottery Winners) so it performs a binary search instead of a linear search.

# 4. Annual Rainfall Report

Write a program that displays the name of each month in a year and its rainfall amount, sorted in order of rainfall from highest to lowest. The program should use an array of structures, where each structure holds the name of a month and its rainfall amount. Use a constructor to set the month names. Make the program modular by calling on different functions to input the rainfall amounts, to sort the data, and to display the data.

# 5. Hit the Slopes

Write a program that can be used by a ski resort to keep track of local snow conditions for one week. It should have a seven-element array of structures, where each structure holds a date and the number of inches of snow in the base on that date. The program should have the user input the name of the month, the starting and ending date of the seven-day period being measured, and then the seven base snow depths. The program should then sort the data in ascending order by base depth and display the results. Here is a sample report.