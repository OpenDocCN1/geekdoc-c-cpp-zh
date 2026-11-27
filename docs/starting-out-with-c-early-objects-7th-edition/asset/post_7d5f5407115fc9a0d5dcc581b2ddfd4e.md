
arrays.

- 4. The ______ search algorithm requires that the array's contents be sorted.

- 5. The average number of comparisons performed by linear search to find an item in an array of N elements is ______.

- 6. The maximum number of comparisons performed by linear search to find an item in an array of N elements is ______.

- 7. A linear search will find the value it is looking for with just one comparison if that value is stored in the ______ of the array.

- 8. A binary search will find the value it is looking for with just one comparison if that value is stored in the ______ array element.

- 9. In a binary search, after three comparisons have been made, only ______ of the array will be left to search.

- 10. The maximum number of comparisons that a binary search function will make when searching for a value in a 2,000-element array is ______.

- 11. If an array is sorted in ______ order, the values are stored from lowest to highest.

- 12. If an array is sorted in ______ order, the values are stored from highest to lowest.

- 13. Bubble sort places ______ number(s) in place on each pass through the data.

- 14. Selection sort places ______ number(s) in place on each pass through the data.

- 15. To sort N numbers, bubble sort continues making passes through the array until

- 16. To sort N numbers, selection sort makes passes through the data.

- 17. Why is selection sort more efficient than bubble sort on large arrays?

- 18. Which sort, bubble sort or selection sort, would require fewer passes to sort a set of data that is already in the desired order?

- 19. Complete the following table by calculating the average and maximum number of comparisons the linear search will perform, and the maximum number of comparisons the binary search will perform.

| Array Size -> | 50 Elements | 100 Elements | 10,000 Elements | 100,000 Elements | 10,000,000 Elements |
|---|---|---|---|---|---|
| Linear Search (Average Comparisons) | | | | | |
| Linear Search (Maximum Comparisons) | | | | | |
| Binary Search (Maximum Comparisons) | | | | | |

## Algorithm Workbench

- 20. Assume that `expArray` and `expID` are two parallel arrays of size `numExp` that hold employee data. Write a pseudocode algorithm that searches `expArray` for a particular employee ID number (using any sort you wish), such that the two arrays remain parallel. That is, after sorting, for all indexes in the arrays, `expArray[Index]` must still be the name of the employee whose ID is in `expID[Index]`.

- 21. Assume an array of structures is in order by the customerID field of the record, where customer IDs go from 101 to 500.
  - A) Write the most efficient pseudocode algorithm you can to find the record with a specific customerID if every single customer ID from 101 to 500 is used and the array has 400 entries.
  - B) Write the most efficient pseudocode algorithm you can to find a record with a customer ID near the end of the IDs, say 494. If not every single customer ID in the range of 101 to 500 is used and the array size is only 300.

## Soft Skills

Deciding how to organize and access data is an important part of designing a program. You are already familiar with many structures and techniques that allow you to organize data. These include one-dimensional arrays, vectors, multidimensional arrays, parallel arrays, structures, classes, arrays of structures, and arrays of class objects. You are also now familiar with some techniques for arranging (i.e., sorting) items and for locating (i.e., searching for) data items.

- 22. Team up with two to three other students and jointly decide how you would organize, order, and locate the data used in the following application. Be prepared to present your group's design to the rest of the class.

The program to be developed is a menu-driven program that will keep track of parking tickets issued by the village that is hiring you. When a ticket is issued the program must be able to accept and store the following information: ticket number, officer number, vehicle license plate state and number, location, violation code (this indicates which parking law was violated), and date and time parking law was violated, and date and time written. The program must store information on the amount of the fine associated with each violation code. When a ticket is paid the program must be able to accept and store the information that it has been paid, the amount of the payment, and the date the payment was received. The program must be able to accept inquiries such as displaying the entire ticket record when a ticket number is entered. The program must also be able to produce the following reports:

- A list of all tickets issued on a specific date, ordered by ticket number
- A list of all tickets for which payment was made on a specific date and the total amount of money collected on that day
- A report of all tickets issued in a one-month period, ordered by officer number, with a count of how many tickets each officer wrote
- A report of all tickets that have not yet been paid or for which payment received was less than the fine amount due, ordered by vehicle license number

## Programming Challenges

These programming challenges can all be written either with or without the use of classes. Your instructor will tell you which approach you should use.

- 1. Charge Account Validation

```
Write a program that lets the user enter a charge account number. The program should determine if the number is valid by checking for it in the following list:

5688845 4520125 7895122 8777541 8451277 1302850
8080152 4562555 5552012 5050552 7825877 1250255
1005231 6545231 3852085 7576651 7881200 4581002
```

Initialize a one-dimensional array with the values. Then use a simple linear search to locate the number entered by the user. If the user enters a number that is in the array, the program should display a message saying the number is valid. If the user enters a number not in the array, the program should display a message indicating that it is invalid.

- 2. Lottery Winners

![](img/c9f24889fd2f47832bbfd58a740f2229_997_0.png)

### Solving the Lottery Winners Problem

A lottery ticket buyer purchases ten tickets a week, always playing the same ten five-digit “lucky” combinations. Write a program that initializes an array with these numbers and then lets the player enter this week’s winning five-digit number. The program should perform a linear search through the list of the player’s numbers and report whether or not one of the tickets is a winner this week. Here are the numbers:

13579 26791 26792 33445 55555
62483 77777 79422 85647 93121

- 3. Lottery Winners Modification

Modify the program you wrote for Programming Challenge 2 (Lottery Winners) so it performs a binary search instead of a linear search.

- 4. Annual Rainfall Report

### Exercise

Write a program that displays the name of each month in a year and its rainfall amount, sorted in order of rainfall from highest to lowest. The program should use an array of structures, where each structure holds the name of a month and its rainfall amount. Use a constructor to set the name of the month and the rainfall amount by calling an overloaded function to input the rainfall amounts, to sort the data, and to display the data.

- 5. Hit the Slopes

Write a program that can be used by a ski resort to keep track of local snow conditions for one week. It should have a seven-element array of structures, which each structure holds a date and total snow inches for that day. The date should be a structure that holds the month, day, and year. The program should have the user input the name of the month, the starting and ending date of the seven-day period being measured, and then the seven base snow depths. The program should then sort the data in ascending order by snow depth and display the results. Here is a sample report.

```
Snow Report: December 22 - 28
Date        Depth
12/22       42.5
12/23       42.2
12/24       41.1
12/25       41.1
12/26       41.1
12/27       41.1
12/28       41.1
```

- 6. String Selection Sort

Modify the selectionSort function presented in this chapter so it sorts an array of strings instead of an array of ints. Test the function with a driver program. Use Program 7-9 as a skeleton to
