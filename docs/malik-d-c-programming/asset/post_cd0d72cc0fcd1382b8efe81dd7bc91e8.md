
- g. Test whether the year is a leap year.

- h. Return the number of days in the month. For example, if the date is 3-12-2017, the number of days to be returned is 31 because there are 31 days in March.

- i. Return the number of days passed in the year. For example, if the date is 3-18-2017, the number of days passed in the year is 77. Note that the number of days returned also includes the current day.

- j. Return the number of days remaining in the year. For example, if the date is 3-18-2017, the number of days remaining in the year is 288.

- k. Calculate the new date by adding a fixed number of days to the date. For example, if the date is 3-18-2017 and the days to be added are 25, the new date is 4-12-2017.

- 7. Write the definitions of the functions to implement the operations defined for the class dateType in Programming Exercise 6.

- 8. The class dateType defined in Programming Exercise 6 prints the date in the numerical form. Some applications might require the date to be printed in another form, such as March 24, 2017. Derive the class extDateType so that the date can be printed in either form.

Add a member variable to the class extDateType so that the month can also be stored in string form. Add a member function to output the month in the string format, followed by the year—for example, in the form March 2017.

Write the definitions of the functions to implement the operations for the class extDateType.

- 9. Using the classes extDateType (Programming Exercise 8) and dayType (Chapter 10, Programming Exercise 5), design the class calendarType so that, given the month and the year, we can print the calendar for that month. To print a monthly calendar, you must know the first day of the month and the number of days in that month. Thus, you must store the first day of the month, which is of the form dayType, and the month and the year of the calendar. Clearly, the month and the year can be stored in an object of the form extDateType by setting the day component of the date to 1 and the month and year as specified by the user. Thus, the class calendarType has two member variables: an object of the type dayType and an object of the type extDateType.

Design the class calendarType so that the program can print a calendar for any month starting January 1, 1500. Note that the day for January 1 of the year 1500 is a Monday. To calculate the first day of a month, you can add the appropriate days to Monday of January 1, 1500.

For the class calendarType, include the following operations:

- a. Determine the first day of the month for which the calendar will be printed. Call this operation firstDayOfMonth.
- b. Set the month.
- c. Set the year.
- d. Return the month.
- e. Return the year.
- f. Print the calendar for the particular month.
- g. Add the appropriate constructors to initialize the member variables.

- 10. a. Write the definitions of the member functions of the class calendarType (designed in Programming Exercise 9) to implement the operations of the class calendarType.
- b. Write a test program to print the calendar for either a particular month or a particular year. For example, the calendar for September 2017 is:

September 2017

| Sun | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|
| | | | | | 1 | 2 |
| 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| 17 | 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 | 30 |

- 11. In this exercise, you will design various classes and write a program to computize the billing system of a hospital.
- a. Design the class doctorType, inherited from the class personType, defined in Chapter 10, with an additional data member to store a doctor's specialty. Add appropriate constructors and member functions to initialize, access, and manipulate the data members.
- b. Design the class billType with data members to store a patient's ID and a patient's hospital charges, such as pharmacy charges for medicine, doctor's fee, and room charges. Add appropriate constructors and member functions to initialize, access, and manipulate the data members.
- c. Design the class patientType, inherited from the class personType, defined in Chapter 10, with additional data members to store a patient's ID, age, date of birth, attending physician's name, the date when the patient was admitted in the hospital, and the date when the patient was discharged from the hospital. (Use the class dateType to store the date of birth, admit date, discharge date, and the class doctorType to store the attending physician's name.) Add appropriate constructors and member functions to initialize, access, and manipulate the data members.

Write a program to test your classes.

- 12. In the Programming Example Grade Report, in the definitions of the classes `courseType` and `studentType`, the accessor functions are not made constants; that is, they are not defined with the reserved word `const` at the end of their headings. Redefine these classes so that all of the accessor functions are constant functions. Accordingly, modify the definitions of the accessor functions and rerun the program.

  - a. Define the class `bankAccount` to store a bank customer's account number and balance. Suppose that account number is of type `int`, and balance is of type `double`. Your class should, at least, provide the following operations: set the account number, retrieve the account number, retrieve the balance, deposit and withdraw money, and print account information. Add appropriate constructors.

  - b. Every bank offers a checking account. Derive the class `checkingAccount` from the class `bankAccount` (designed in part (a)). This class inherits members to store the account number and the balance from the base class. A customer with a checking account typically receives interest, maintains a minimum balance, and pays service charges if the balance falls below the minimum balance. Add member variables to store this additional information. In addition to the operations inherited from the base class, this class should provide the following operations: set interest rate, retrieve interest rate, set minimum balance, retrieve minimum balance, set service charges, retrieve service charges, post interest, verify if the balance is less than the minimum balance, write a check, withdraw (override the method of the base class), and print account information. Add appropriate constructors.

  - c. Every bank offers a savings account. Derive the class `savingsAccount` from the class `bankAccount` (designed in part (a)). This class inherits members to store the account number and the balance from the base class. A customer with a savings account typically receives interest, makes deposits, and withdraws money. In addition to the operations inherited from the base class, this class should provide the following operations: set interest rate, retrieve interest rate, post interest, withdraw (override the method of the base class), and print account information. Add appropriate constructors.

  - d. Write a program to test your classes designed in parts (b) and (c).

- 14. Write the definitions of the functions of the class `primeFactorization` (Example 11-4) and write a program that uses this class to output the prime factorization of an integer.

## POINTERS, CLASSES, VIRTUAL FUNCTIONS, ABSTRACT CLASSES, AND LISTS

### IN THIS CHAPTER, YOU WILL:

- 1. Learn about the pointer data type and pointer variables
- 2. Explore how to declare and manipulate pointer variables
- 3. Learn about the address of operator and the dereferencing operator
- 4. Learn how pointers work with classes and structs
- 5. Discover dynamic variables
- 6. Explore how to use the new and delete operators to manipulate dynamic variables
- 7. Learn about pointer arithmetic
- 8. Learn how to work with dynamic arrays
- 9. Become familiar with the limitations of range-based for loops with dynamic arrays
- 10. Explore how pointers work with functions as parameters and functions as return values
- 11. Become familiar with the shallow and deep copies of data
- 12. Discover the peculiarities of classes with pointer member variables
- 13. Learn about virtual functions
- 14. Become familiar with abstract classes
- 15. Learn about array-based lists and the basic operations on them
- 16. Examine the relationship between the address of operator and classes
