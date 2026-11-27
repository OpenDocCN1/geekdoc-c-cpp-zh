
The course grade should then be stored in the grade member of each structure. Once all this data is calculated, a table should be displayed on the screen listing each student's name, ID number, average test score, and course grade.

Input Validation: Be sure all the data for each student is entered. Do not accept negative numbers for any test score.

## 13. Drink Machine Simulator

Write a program that simulates a soft drink machine. The program should use a structure that stores the following data:

- Drink Name
- Drink Cost
- Number of Drinks in Machine

The program should create an array of five structures. The elements should be initialized with the following data:

| Drink Name | Cost | Number in Machine |
| :--- | :--- | :--- |
| Cola | .75 | 20 |
| Root Beer | .75 | 20 |
| Lemon-Lime | .75 | 20 |
| Grape Soda | .80 | 20 |
| Cream Soda | .80 | 20 |

Each time the program runs, it should enter a loop that performs the following steps: A list of drinks is displayed on the screen. The user should be allowed to either quit the program or pick a drink. If the user selects a drink, he or she will next enter the amount of money that is to be inserted into the drink machine. The program should display the amount of change that would be returned and subtract one from the number of that drink left in the machine. If the user selects a drink that has sold out, a message should be displayed. The loop then repeats. When the user chooses to quit the program it should display the total amount of money the machine earned.

Input Validation: When the user enters an amount of money, do not accept negative values, or values greater than $1.00.

## 14. Inventory Bins

Write a program that simulates inventory bins in a warehouse. Each bin holds a number of the same type of parts. The program should use a structure that keeps the following data:

- Description of the part kept in the bin
- Number of parts in the bin

The program should have an array of 10 bins, initialized with the following data:

| Part Description | Number of Parts in the Bin |
| :--- | :--- |
| Valve | 10 |
| Bearing | 5 |
| Bushing | 15 |
| Coupling | 21 |
| Flange | 7 |
| Gear | 5 |
| Gear Housing | 5 |
| Vacuum Gripper | 25 |
| Cable | 18 |
| Rod | 12 |

The program should have the following functions:

**AddParts:** a function that increases a specific bin's part count by a specified number.
**RemoveParts:** a function that decreases a specific bin's part count by a specified number.

When the program runs, it should repeat a loop that performs the following steps: The user should see a list of what each bin holds and how many parts are in each bin. The user can choose to either quit the program or select a bin. When a bin is selected, the user can either add parts to it or remove parts from it. The loop then repeats, showing the updated bin data on the screen.

*Input Validation: No bin can hold more than 30 parts, so don't let the user add more than a bin can hold. Also, don't accept negative values for the number of parts being added or removed.*

## 15. Multipurpose Payroll

Write a program that calculates pay for either an hourly paid worker or a salaried worker. Hourly paid workers are paid their hourly pay rate times the number of hours worked. Salaried workers are paid their regular salary plus any bonus they may have earned. The program should declare two structures for the following data:

- **Hourly Paid:**
- HoursWorked
- HourlyRate

- **Salaried:**
- Salary
- Bonus

The program should also declare a union with two members. Each member should be a structure variable: one for the hourly paid worker and another for the salaried worker.

The program should ask the user whether he or she is calculating the pay for an hourly paid worker or a salaried worker. Regardless of which the user selects, the appropriate members of the union will be used to store the data that will be used to calculate the pay.

Input Validation: Do not accept negative numbers. Do not accept values greater than 80 for HoursWorked.

This page intentionally left blank

## CHAPTER 12 Advanced File Operations

| 12.1 File Operations | 12.6 Focus on Software Engineering: Working with Multiple Files |
| :--- | :--- |
| 12.2 File Output Formatting | 12.7 Binary Files |
| 12.3 Passing File Stream Objects to Functions | 12.8 Creating Records with Structures |
| 12.4 More Detailed Error Testing | 12.9 Random-Access Files |
| 12.5 Member Functions for Reading and Writing Files | 12.10 Opening a File for Both Input and Output |

### 12.1 File Operations

> **CONCEPT:** A file is a collection of data that is usually stored on a computer's disk. Data can be saved to files and then later reused.

Almost all real-world programs use files to store and retrieve data. Here are a few examples of familiar software packages that use files extensively.

- **Word Processors:** Word processing programs are used to write letters, memos, reports, and other documents. The documents are then saved in files so they can be edited and reprinted.
- **Database Management Systems:** DBMSs are used to create and maintain databases. Databases are files that contain large collections of data, such as payroll records, inventories, sales statistics, and customer records.
- **Spreadsheets:** Spreadsheet programs are used to work with numerical data. Numbers and mathematical formulas can be inserted into the rows and columns of the spreadsheet. The spreadsheet can then be saved to a file for later use.
- **Compilers:** Compilers translate the source code of a program, which is saved in a file, into an executable file. Throughout the previous chapters of this book you have created many C++ source files and compiled them to executable files.

Chapter 3 introduced you to file operations using the ifstream and ofstream data types. You saw how to open a file for input with an ifstream object, and how to open a file for output with an ofstream object. That chapter also explained that the stream extraction operator (>>) may be used with an ifstream object to read data from a file, and that the stream insertion operator (<<) may be used with an ofstream object to write data to a file. Chapter 4 discussed how to test for errors when a file is opened, and Chapter 5 explained how to detect whether the end of a file has been encountered. That chapter also demonstrated techniques for using loops with files.

Chapters 3, 4, and 5 provided enough information for you to write programs that perform simple file operations. This chapter covers more advanced file operations, and focuses primarily on the fstream data type. As a review, Table 12-1 compares the ifstream, ofstream, and fstream data types. All of these data types require the fstream header file.

| Data Type | Description |
| :--- | :--- |
| ifstream | Input File Stream. This data type can be used only to read data from files into memory. |
| ofstream | Output File Stream. This data type can be used to create files and write data to them. |
| fstream | File Stream. This data type can be used to create files, write data to them, and read data from them. |

### Using the fstream Data Type

You define an fstream object just as you define objects of other data types. The following statement defines an fstream object named dataFile.

```
fstream dataFile;
```

As with ifstream and ofstream objects, you use an fstream object's open function to open a file. An fstream object's open function requires two arguments, however. The first argument is a string containing the name of the file. The second argument is a file access flag that indicates the mode in which you wish to open the file. Here is an example.

```
dataFile.open("info.txt", ios::out);
```

The first argument in this function call is the name of the file, info.txt. The second argument is the file access flag ios::out. This tells C++ to open the file in output mode. Output mode allows data to be written to a file. The following statement uses the ios::in access flag to open a file in input mode, which allows data to be read from the file.

```
dataFile.open("info.txt", ios::in);
```

There are many file access flags, as listed in Table 12-2.
