you can assume that the isLeapYear() function returns true if it is a leap year and returns false if it is not a leap year. This is directly in line with our discussions of Boolean variables in Chapter 5, “Making Decisions.” Recall that the standard header file <stdbool.h> defines the values bool, true, and false for you, which is why this file is included at the begining of Program 8.3.

An interesting point to be made about the previous if statement concerns the choice of the function name isLeapYear(). This name makes the if statement extremely readable and implies that the function is returning some kind of yes/no answer.

Getting back to the program, if the determination is made that it is February of a leap year, the value of the variable days is set to 29; otherwise, the value of days is found by indexing the daysPerMonth array with the appropriate month. The value of days is then returned to the main() routine, where execution is continued as in Program 8.2.

The isLeapYear() function is straightforward enough—it simply tests the year contained in the date structure given as its argument and returns true if it is a leap year and false if it is not.

As an exercise in producing a better-structured program, take the entire process of determining tomorrow’s date and relegate it to a separate function. You can call the new function dateUpdate() and have it take as its argument today’s date. The function then calculates tomorrow’s date and returns the new date back to us. Program 8.4 illustrates how this can be done in C.

# Program 8.4 Revising the Program to Determine Tomorrow’s Date, Version 2

Click here to view code image

```
// Program to determine tomorrow's date

#include <stdio.h>
#include <stdbool.h>

struct date
{
    int month;
    int day;
    int year;
};

// Function to calculate tomorrow's date

struct date dateUpdate (struct date today)
{
```