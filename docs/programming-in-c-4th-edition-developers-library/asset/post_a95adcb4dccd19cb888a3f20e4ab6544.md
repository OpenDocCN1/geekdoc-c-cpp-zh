
```c
century = today.year / 100 + 1;
```

```c
tomorrow.month = today.month;
tomorrow.day  = today.day + 1;
tomorrow.year = today.year;
```

```c
int daysPerMonth[12] = { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
```

```c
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
                                   31, 31, 30, 31, 30, 31 };

    printf ("Enter today's date (mm dd yyyy): ");
    scanf ("%i%i%i", &today.month, &today.day, &today.year);

    if ( today.day != daysPerMonth[today.month - 1] ) {
        tomorrow.day = today.day + 1;
        tomorrow.month = today.month;
        tomorrow.year = today.year;
    }
    else if ( today.month == 12 ) {    // end of year
        tomorrow.day = 1;
        tomorrow.month = 1;
        tomorrow.year = today.year + 1;
    }
    else {                             // end of month
        tomorrow.day = 1;
        tomorrow.month = today.month + 1;
        tomorrow.year = today.year;
    }

    printf ("Tomorrow's date is %i/%i/%.2i.\n", tomorrow.month,
           tomorrow.day, tomorrow.year % 100);

    return 0;
}
```

Enter today's date (mm dd yyyy): 12 17 2013
Tomorrow's date is 12/18/13.

Enter today's date (mm dd yyyy): 12 31 2014
Tomorrow's date is 1/1/15.

Enter today's date (mm dd yyyy): 2 28 2012
Tomorrow's date is 3/1/12.

```c
// Program to determine tomorrow's date

#include <stdio.h>
#include <stdlib.h>

struct date
{
    int month;
    int day;
    int year;
};

int main (void)
{
    struct date today, tomorrow;
    int numberOfDays (struct date d);

    printf ("Enter today's date (mm dd yyyy) : ");
    scanf ("%i%i%i", &today.month, &today.day, &today.year);

    if ( today.day != numberOfDays (today) ) {
        tomorrow.day = today.day + 1;
        tomorrow.month = today.month;
        tomorrow.year = today.year;
    }
    else if ( today.month == 12 ) {   // end of year
        tomorrow.day = 1;
        tomorrow.month = 1;
        tomorrow.year = today.year + 1;
    }
    else {    // end of month
        tomorrow.day = 1;
        tomorrow.month = today.month + 1;
        tomorrow.year = today.year;
    }

    printf ( "Tomorrow's date is %i/%i/%.2i.\n",tomorrow.month,
         tomorrow.day, tomorrow.year % 100 );

    return 0;
}
```

// Function to find the number of days in a month

```c
int numberOfDays (struct date d)
{
    int days;
    bool isLeapYear (struct date d);
    const int daysPerMonth[12] =
    { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

    if ( isLeapYear (d) == true && d.month == 2 )
        days = 29;
    else
        days = daysPerMonth[d.month - 1];

    return days;
}
```

// Function to determine if it's a leap year

```c
bool isLeapYear (struct date d)
{
    bool leapYearFlag;

    if ( ( d.year % 4 == 0 && d.year % 100 != 0 ) ||
         d.year % 400 == 0 )
        leapYearFlag = true;    // It's a leap year
    else
        leapYearFlag = false;   // Not a leap year

    return leapYearFlag;
}
```

Enter today's date (mm dd yyyy): 2 28 2016
Tomorrow's date is 2/29/16.

Enter today's date (mm dd yyyy): 2 28 2014
Tomorrow's date is 3/1/14.

```c
int numberOfDays (struct date d);
```

```c
if ( today.day != numberOfDays (today) )
```

```c
int numberOfDays (struct date d)
```

```c
if ( isLeapYear ( d ) == true && d.month == 2 )
```

```c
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
    struct date tomorrow;
    int numberOfDays (struct date d);

    if ( today.day != numberOfDays (today) ) {
        tomorrow.day = today.day + 1;
        tomorrow.month = today.month;
        tomorrow.year = today.year;
    }
    else if ( today.month == 12 ) { // end of year
        tomorrow.day = 1;
        tomorrow.month = 1;
        tomorrow.year = today.year + 1;
    }
    else {
        tomorrow.day = 1; // end of month
        tomorrow.month = today.month + 1;
        tomorrow.year = today.year;
    }
    return tomorrow;
}
```

// Function to find the number of days in a month

```c
int numberOfDays (struct date d)
{
    int days;
    bool isLeapYear (struct date d);
    const int daysPerMonth[12] =
    { 31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };

    if ( isLeapYear (d) && d.month == 2 )
        days = 29;
    else
        days = daysPerMonth[d.month - 1];

    return days;
}
```

// Function to determine if it's a leap year

```c
bool isLeapYear (struct date d)
{
    bool leapYearFlag;

    if ( (d.year % 4 == 0 && d.year % 100 != 0) ||
         d.year % 400 == 0 )
        leapYearFlag = true; // It's a leap year
    else
        leapYearFlag = false; // Not a leap year

    return leapYearFlag;
}
```

```c
int main (void)
{
    struct date dateUpdate (struct date today);
    struct date thisDay, nextDay;

    printf ("Enter today's date (mm dd yyyy) : ");
    scanf ("%i%i%i", &thisDay.month, &thisDay.day,
            &thisDay.year);

    nextDay = dateUpdate (thisDay);

    printf ("Tomorrow's date is %i/%i/%.2i.\n",nextDay.month,
            nextDay.day, nextDay.year % 100);

    return 0;
}
```

Enter today's date (mm dd yyyy) : 2 28 2016
Tomorrow's date is 2/29/16.

Enter today's date (mm dd yyyy) : 2 22 2015
Tomorrow's date is 2/23/15.

```c
next_date = dateUpdate (thisDay);
```

// Program to update the time by one second

```c
#include <stdio.h>

struct time
{
   int hour;
   int minutes;
   int seconds;
};

int main (void)
{
   struct time timeUpdate (struct time now);
   struct time currentTime, nextTime;

   printf ("Enter the time (hh:mm:ss) ");
   scanf ("%i:%i:%i", &currentTime.hour,
          &currentTime.minutes, &currentTime.seconds);

   nextTime = timeUpdate (currentTime);

   printf ("Updated time is %.2i:%.2i:%.2i\n", nextTime.hour,
          nextTime.minutes, nextTime.seconds );

   return 0;
}

// Function to update the time by one second

struct time timeUpdate (struct time now)
{
   ++now.seconds;

   if ( now.seconds == 60 ) {  // next minute
      now.seconds = 0;
      ++now.minutes;

      if ( now.minutes == 60 ) {  // next hour
         now.minutes = 0;
         ++now.hour;

         if ( now.hour == 24 )  // midnight
            now.hour = 0;
      }
   }

   return now;
}
```

Enter the time (hh:mm:ss): 12:23:55
Updated time is 12:23:56

Enter the time (hh:mm:ss): 16:12:59
Updated time is 16:13:00

Enter the time (hh:mm:ss): 23:59:59
Updated time is 00:00:00

```c
struct date today = { 7, 2, 2015 };
```

```c
struct time this_time = { 3, 29, 55 };
```

```c
struct time time1 = { 12, 10 };
```

```c
struct time time1 = { .hour = 12, .minutes = 10 };
```

```c
struct date today = { .year = 2015 };
```

```c
today = (struct date) { 9, 25, 2015 };
```

```c
today = (struct date) { .month = 9, .day = 25, .year = 2015 };
```

```c
// Function to calculate tomorrow's date - using compound literals

struct date dateUpdate (struct date today)
{
    struct date tomorrow;
    int numberOfDays (struct date d);

    if ( today.day != numberOfDays (today) )
        tomorrow = (struct date) { today.month, today.day + 1, today.year };
    else if ( today.month == 12 )     // end of year
        tomorrow = (struct date) { 1, 1, today.year + 1 };
    else                              // end of month
        tomorrow = (struct date) { today.month + 1, 1, today.year };

    return tomorrow;
}
```

```c
nextDay = dateUpdate ((struct date) { 5, 11, 2004 } );
```

```c
struct time experiments[10];
```
