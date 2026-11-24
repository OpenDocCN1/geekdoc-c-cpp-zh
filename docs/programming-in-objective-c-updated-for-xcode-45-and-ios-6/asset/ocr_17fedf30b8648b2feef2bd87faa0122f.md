# Program 13.6 Output

Today's date is 9/25/09.

The first statement inside main defines the structure called date to consist of three integer members, called month, day, and year. In the second statement, the variable today is declared to be of type struct date. So the first statement simply defines what a date structure looks like to the Objective-C compiler and causes no storage to be reserved inside the computer. The second statement declares a variable to be of type struct date and, therefore, does reserve memory for storing the three integer members of the structure variable today.

After the assignments, an appropriate NSLog call displays the values contained inside the structure. The reminder of today.year divided by 100 is calculated before being passed to the NSLog function so that just 04 digits of the year. The %.2f format characters in the NSLog call specify a minimum of two characters to be displayed, thus forcing the display of the leading zero for the year.

When it comes to the evaluation of expressions, structure members follow the same rules as ordinary variables in the Objective-C language. Division of an integer structure member by another integer is performed as an integer division, as shown here:

```
century = today.year / 100 + 1;
```

Suppose you wanted to write a simple program that accepted today's date as input and displayed tomorrow's date to the user. At first glance, this seems a perfectly simple task to perform. You can ask the user to enter today's date and then calculate tomorrow's date by a series of statements, like so:

```
tomorrow.month = today.month;
tomorrow.day = today.day + 1;
tomorrow.year = today.year;
```

Of course, the previous statements would work fine for most dates, but the following two cases would not be properly handled:

+   * If today's date fell at the end of a month
+   * If today's date fell at the end of a year (that is, if today's date were December 31)

One way to easily determine whether today's date falls at the end of a month is to set up an array of integers that corresponds to the number of days in each month. A lookup inside the array for a particular month then gives the number of days in that month (see Program 13.7).

# Program 13.7

```
// Program to determine tomorrow's date
```

```
#import <Foundation/Foundation.h>
```

```
struct date
```

```
{
```