
## The syntax for creating a DateTime value

```
DateTime variableName = new DateTime(year, month, day [, hour, minute, second[, millisecond]]);
```

## How to create a DateTime value using the Parse method

```
DateTime variableName = DateTime.Parse(string);
```

## How to create a DateTime value using the TryParse method

```
DateTime variableName;
DateTime.TryParse(string, out variableName);
```

## Statements that create DateTime values

```
DateTime startDate = new DateTime(2013, 01, 30); // 1/30/2013 12:00 AM
DateTime startDateAndTime = new DateTime(2013, 1, 30, 14, 15, 0); // 1/30/2013 2:15 PM
DateTime startDate = DateTime.Parse("01/30/2013"); // 1/30/2013 12:00 AM
DateTime startDateAndTime = DateTime.Parse("Jan 30, 2013 2:15 PM"); // 1/30/2013 2:15 PM
DateTime invoiceDate = DateTime.Parse(txtInvoiceDate.Text);
DateTime invoiceDate;
DateTime.TryParse(txtInvoiceDate.Text, out invoiceDate);
```

## Valid date formats

01/30/2013
1/30/13
01-01-2013
1-1-13
Jan 30-01-01
Jan 30 2013
January 30, 2013

## Valid time formats

2:15 PM
14:15
02:15:30 AM

## Description

- You can use the DateTime structure of the .NET Framework to create and work with dates and times.
- To create a DateTime value, you can use the new keyword and then specify the date and time values you want to use to create the date.
- You can also use the static Parse or TryParse method of the DateTime structure to create a DateTime value from a string.
- If you omit the time specification when you create a DateTime value, the time is set to 12:00 AM. You can also omit the date specification when you create a DateTime value using the Parse or TryParse method. Then, the date is set to the current date.
- A date is stored as a 64-bit signed integer that represents the number of ticks (100 nanosecond units) that have elapsed since 12:00 AM, January 1, 0001.

## How to get the current date and time

Figure 9-2 presents two static properties of the DateTime structure that you can use to get the current date and time. If you use the Now property, both the date and time are returned. If you use the Today property, only the date is returned, and the time is set to 12:00:00 AM. The first two statements in this figure illustrate how this works.

## How to format DateTime values

To format dates and times, you can use the four methods of the DateTime structure that are shown in figure 9-2. Note, however, that these formats may vary somewhat from the formats that are used on your system. The exact formats depend on your computer's regional settings. If these methods don't provide the format you need, you can use the formatting techniques you'll learn about later in this chapter to format the date and time the way you want them.

### DateTime properties for getting the current date and time

| Property | Description |
|---|---|
| Now | Returns the current date and time. |
| Today | Returns the current date. |

### Statements that get the current date and time

```
DateTime currentDateTime = DateTime.Now;    // 1/30/2013 4:24:59 AM
DateTime currentDate = DateTime.Today;    // 1/30/2013 12:00:00 AM
```

### DateTime methods for formatting a date or time

| Method | Description |
|---|---|
| ToLongDateString() | Converts the DateTime value to a string that includes the name for the day of the week, the name for the month, the day of the month, and the year. |
| ToShortDateString() | Converts the DateTime value to a string that includes the numbers for the month, day, and year. |
| ToLongTimeString() | Converts the DateTime value to a string that includes the hours, minutes, and seconds. |
| ToShortTimeString() | Converts the DateTime value to a string that includes the hours and minutes. |

### Statements that format dates and times

```
string longDate =
    currentDateTime.ToLongDateString();    // Wednesday, January 30, 2013
string shortDate =
    currentDateTime.ToShortDateString();    // 1/30/2013
string longTime =
    currentDateTime.ToLongTimeString();    // 4:24:59 AM
string shortTime =
    currentDateTime.ToShortTimeString();    // 4:24 AM
```

### Description

- The Now and Today properties are static properties of the DateTime structure.
- The format that’s used for a date or time depends on your computer’s regional settings.

## How to get information about dates and times

The DateTime structure provides a variety of properties and methods for getting information about dates and times. These properties and methods are listed in figure 9-3, and the statements presented here show how to work with most of them.

The first statement uses the Now property to get the current date and time. Then, the second statement uses the Month property to get the month of that date, the third statement uses the Hour property to get the hour of that time, and the fourth statement uses the DayOfYear property to get an int value from 1 to 366 that represents the day of the year.

The next two statements show how to use the two methods for getting information about a date. Since both of these methods are static, they’re accessed through the DateTime structure. The first method, DaysInMonth, returns the number of days in a given month and year. In this example, since 2013 isn’t a leap year, there are 28 days in February. However, if you specified 2012, which is a leap year, there would be 29 days in February. The second method, IsLeapYear, returns a true or false value that indicates whether the specified year is a leap year.

The last code example in this figure shows how to use the DayOfWeek property. Note that this property returns a member of the DayOfWeek enumeration. In this case, the first statement gets the day of the week for the current date. Then, an if statement checks if the current date is a Saturday or a Sunday. If so, a string variable named message is set to “Weekend”. Otherwise, it’s set to “Weekday”.

### Properties and methods for working with dates and times

| Property | Description |
|---|---|
| Date | Returns the DateTime value with the time portion set to 12:00:00 AM. |
| Month | Returns an integer for the month portion of the DateTime value. |
| Day | Returns an integer for the day portion of the DateTime value. |
| Year | Returns an integer for the year portion of the DateTime value. |
| Hour | Returns an integer for the hour portion of the DateTime value. |
| Minute | Returns an integer for the minute portion of the DateTime value. |
| Second | Returns an integer for the second portion of the DateTime value. |
| TimeOfDay | Returns a TimeSpan value that represents the amount of time that has elapsed since 12:00:00 AM. For more information about the TimeSpan structure, see figure 9-4. |
| DayOfWeek | Returns a member of the DayOfWeek enumeration that represents the day of the week of a DateTime value. |
| DayOfYear | Returns an integer for the numeric day of the year. |
| Method | Description |
| DaysInMonth(year, month) | Returns the number of days in a specified month and year. |
| IsLeapYear(year) | Returns a Boolean value that indicates whether or not a specified year is a leap year. |

### Statements that get information about a date or time

```
DateTime currentDateTime = DateTime.Now; // 1/30/2013 10:26:35 AM
int month = currentDateTime.Month; // 1
int hour = currentDateTime.Hour; // 10
int dayOfYear = currentDateTime.DayOfYear; // 30
int daysInMonth = DateTime.DaysInMonth(2013, 2); // 28
bool isLeapYear = DateTime.IsLeapYear(2013); // false
```

### Code that uses the DayOfWeek property and enumeration

```
DayOfWeek dayOfWeek = currentDateTime.DayOfWeek;
string message = "";
if (dayOfWeek == DayOfWeek.Saturday ||
    dayOfWeek == DayOfWeek.Sunday)
{
    message = "Weekend";
}
else
    message = "Weekday";
```

## How to perform operations on dates and times

Figure 9-4 presents some of the methods of the DateTime structure that you can use to perform operations on dates and times. Most of these methods let you add a specific number of intervals, like hours, days, or months, to a DateTime value. However, you can use the Add method to add a TimeSpan value to a date, and you can use the Subtract method to determine the time span between two dates, which is often required in business applications.

Like DateTime values, TimeSpan values are based on a structure defined by the .NET Framework. TimeSpan values also hold a number of ticks, just like DateTime values. However, a TimeSpan value represents a time interval. In contrast, a DateTime value represents a specific point in time.

The first group of statements in this figure shows how some of the Add methods work. For example, the second statement shows how to add two months to a DateTime value, and the third statement shows how to add 60 days. Similarly, the fourth statement shows how to add 30 minutes, and the fifth statement shows how to add 12 hours.

The second group of statements shows how you can use a TimeSpan variable to determine the number of days between two DateTime values. Here, the first statement retrieves the current date, and the second statement assigns a date to another DateTime variable. Next, the third statement uses the Subtract method to subtract the two date values and assign the result to a TimeSpan variable, which represents the number of days, hours, minutes, and seconds between the two dates. Finally, the last statement uses the Days property of the TimeSpan structure to extract the number of days from the TimeSpan value. This is one of several properties of this structure that let you extract the data from a TimeSpan value.

In addition to the properties and methods provided by the DateTime structure for working with dates, you can use some of the standard operators to work with dates. For instance, the third example in this figure shows how to use the subtraction operator to calculate the time between two dates instead of using the Subtract method. The last example shows that you can also use DateTime values in a conditional expression. Here, the conditional expression tests if one DateTime value is greater than another.
