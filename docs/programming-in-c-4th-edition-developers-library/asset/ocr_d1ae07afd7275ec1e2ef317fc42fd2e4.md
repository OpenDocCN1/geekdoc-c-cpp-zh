```
leapYearFlag = false; // Not a leap year

return leapYearFlag;
}
```

```
int main (void)
{
    struct date dateUpdate (struct date today);
    struct date thisDay, nextDay;

    printf ("Enter today's date (mm dd yyyy): ");
    scanf ("%i%i%i", &thisDay.month, &thisDay.day,
           &thisDay.year);

    nextDay = dateUpdate (thisDay);

    printf ("Tomorrow's date is
   %i/%i/%.2i.\n",nextDay.month,
   nextDay.day, nextDay.year % 100);

    return 0;
}
```

Program 8.4 Output

[Click here to view code image]()

```
Enter today's date (mm dd yyyy): 2 28 2016
Tomorrow's date is 2/29/16.
```

Program 8.4 Output (Rerun)

[Click here to view code image]()

```
Enter today's date (mm dd yyyy): 2 22 2015
Tomorrow's date is 2/23/15.
```

Inside main(), the statement

[Click here to view code image]()

```
next_date = dateUpdate (thisDay);
```

illustrates the ability to pass a structure to a function and to return one as well.
The dateUpdate() function has the appropriate declaration to indicate that
the function returns a value of type struct date. Inside the function is the
same code that was included in the main() routine of Program 8.3. The
functions numberOfDays() and isLeapYear() remain unchanged from