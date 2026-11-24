
if ( today.month == 1 && today.day == 1 )
    printf ("Happy New Year!!!\n");

Program 8.1 incorporates the preceding discussions into an actual C program.

## Program 8.1 Illustrating a Structure

Click here to view code image

```
// Program to illustrate a structure

#include <stdio.h>

int main (void)
{
    struct date
    {
        int month;
        int day;
        int year;
    };

    struct date today;

    today.month = 9;
    today.day = 25;
    today.year = 2015;

    printf ("Today's date is %i/%i/%.2i.\n", today.month,
    today.day,
    today.year % 100);

    return 0;
}
```

## Program 8.1 Output

Today's date is 9/25/15.

The first statement inside main() defines the structure called date to consist of three integer members called month, day, and year. In the second statement, the variable today is declared to be of type struct date. The first statement simply defines what a date structure looks like to the C compiler and causes no storage to be reserved inside the computer. The second statement declares a variable to be of type struct date and, therefore, does cause memory to be reserved for storing the three integer values of the variable today. Be certain you understand the difference between defining a structure and declaring variables of the particular structure type.

After `today` has been declared, the program then proceeds to assign values to each of the three members of `today`, as depicted in Figure 8.1.

```
today.month = 9;
today.day = 25;
today.year = 2015;
```

![](img/53cbcce157d8fbfeb3d05bfec667ca97_204_0.png)

Figure 8.1 Assigning values to a structure variable.

After the assignments have been made, the values contained inside the structure are displayed by an appropriate `printf()` call. The remainder of `today.year` divided by 100 is calculated prior to being passed to the `printf()` function so that just 15 is displayed for the year. Recall that the format characters `%.2i` are used to specify that two integer digits are to be displayed with zero fill. This ensures that you would see the proper display for the last two digits of the year if you had a year ending between 01 and 09.

## Using Structures in Expressions

When it comes to the evaluation of expressions, structure members follow the same rules as ordinary variables do in the C language. So division of an integer structure member by another integer is performed as an integer division, as in

```
century = today.year / 100 + 1;
```

Suppose you want to write a simple program that accepts today's date as input and displays tomorrow's date to the user. Now, at first glance, this seems a perfectly simple task to perform. You can ask the user to enter today's date and then proceed to calculate tomorrow's date by a series of statements, such as

```
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

Of course, the preceding statements work just fine for the majority of dates, but the following two cases are not properly handled:

- If today's date falls at the end of a month.
- If today's date falls at the end of a year (that is, if today's date is December 31).

One way to determine easily if today's date falls at the end of a month is to set up an array of integers that corresponds to the number of days in each month. A lookup inside the array for a particular month then gives the number of days in that month. So the statement

```
int daysPerMonth[12] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
```

defines an array called daysPerMonth containing 12 integer elements. For each month i, the value contained in daysPerMonth[i - 1] corresponds to the number of days in that particular month. Therefore, the number of days in April, which is the fourth month of the year, is given by daysPerMonth[3], which is equal to 30. (You could define the array to contain 13 elements, with daysPerMonth[i] corresponding to the number of days in month i. Access into the array could then be made directly based on the month number, rather than on the month number minus 1. The decision of whether to use 12 or 13 elements in this case is strictly a matter of personal preference.)

If it is determined that today's date falls at the end of the month, you can calculate tomorrow's date by simply adding 1 to the month number and setting the value of the day equal to 1.

To solve the second problem mentioned earlier, you must determine if today's date is at the end of a month and if the month is 12. If this is the case, then tomorrow's day and month must be set equal to 1 and the year appropriately incremented by 1.

Program 8.2 asks the user to enter today's date, calculates tomorrow's date, and displays the results.

## Program 8.2 Determining Tomorrow's Date

Click here to view code image

```
// Program to determine tomorrow's date

#include <stdio.h>

int main (void)
{
    struct date
    {
        int month;
        int day;
        int year;
    };
    struct date today, tomorrow;
    const int daysPerMonth[12] = { 31, 28, 31, 30, 31, 30,
    31, 31, 30, 31, 30, 31
    };

    printf ("Enter today's date (mm dd yyyy): ");
    scanf ("%i%i%i", &today.month, &today.day,
    &today.year);

    if ( today.day != daysPerMonth[today.month - 1] ) {
    tomorrow.day = today.day + 1;
    tomorrow.month = today.month;
    tomorrow.year = today.year;
    }
    else if ( today.month == 12 ) { // end of year
    tomorrow.day = 1;
    tomorrow.month = 1;
    tomorrow.year = today.year + 1;
    }
    else { // end of month
    tomorrow.day = 1;
    tomorrow.month = today.month + 1;
    tomorrow.year = today.year;
    }

    printf ("Tomorrow's date is %i/%i/%.2i.\n",
    tomorrow.month,
    tomorrow.day, tomorrow.year % 100);

    return 0;
}
```

## Program 8.2 Output

Click here to view code image

Enter today's date (mm dd yyyy): 12 17 2013
Tomorrow's date is 12/18/13.

## Program 8.2 Output (Rerun)

Click here to view code image

Enter today's date (mm dd yyyy): 12 31 2014
Tomorrow's date is 1/1/15.

Enter today's date (mm dd yyyy): 2 28 2012
Tomorrow's date is 3/1/12.

If you look at the program's output, you quickly notice that there seems to be a mistake somewhere: The day after February 28, 2012 is listed as March 1, 2012 and *not* as February 29, 2012. The program forgot about leap years! You fix this problem in the following section. First, you need to analyze the program and its logic.

After the date structure is defined, two variables of type `struct date`, `today` and `tomorrow`, are declared. The program then asks the user to enter today's date. The three integer values that are entered are stored into `today.month`, `today.day`, and `today.year`, respectively. Next, a test is made to determine if the day is at the end of the month, by comparing `today.day` to `daysPerMonth[today.month - 1]`. If it is not the end of the month, tomorrow's date is calculated by simply adding 1 to the day and setting tomorrow's month and year equal to today's month and year.

If today's date does fall at the end of the month, another test is made to determine if it is the end of the year. If the month equals 12, meaning that today's date is December 31, tomorrow's date is set equal to January 1 of the next year. If the month does not equal 12, tomorrow's date is set to the first day of the following month (of the same year).

After tomorrow's date has been calculated, the values are displayed to the user with an appropriate `printf()` statement call, and program execution is complete.

## Functions and Structures

Now, you can return to the problem that was discovered in the previous program. Your program thinks that February always has 28 days, so naturally when you ask it for the day after February 28, it always displays March 1 as the answer. You need to make a special test for the case of a leap year. If the year is a leap year, and the month is February, the number of days in that month is 29. Otherwise, the normal lookup inside the `daysPerMonth` array can be made.

A good way to incorporate the required changes into Program 8.2 is to develop a function called `numberOfDays()` to determine the number of days in a month. The function would perform the leap year test and the lookup inside the `daysPerMonth` array as required. Inside the `main()` routine, all that has to be changed is the `if` statement, which compares the value of `today.day` to
