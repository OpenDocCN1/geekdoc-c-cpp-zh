
## Exercise 8-2 Use a rectangular array

This exercise will guide you through the process of adding a rectangular array to the Future Value application. This array will store the values for each calculation that's performed.

### Open the Future Value application

- 1. Open the Future Value application that's in the C:\C++ 2008\Chapter 08\FutureValue directory.

### Use a rectangular array to store future value calculations

- 2. Declare class variables for a row counter and a rectangular array of strings that provides for 10 rows and 4 columns.

- 3. Add code that stores the values for each calculation in the next row of the array when the user clicks the Calculate button. Store the monthly investment and future value in currency format, and store the interest rate in percent format.

- 4. Add code to display the elements in the array in a message box when the user clicks the Exit button. Use tab characters to format the message box so it looks like this:

![](img/d01353d46586237b3644ce924377c2d1_255_0.png)

- 5. Test the program by making up to 10 future value calculations. When you've got this working right, close the solution.

## How to work with dates and strings

In chapter 4, you learned some basic skills for working with strings. In this chapter, you'll learn more about working with strings, and you'll learn how to work with dates. Because you'll use dates and strings in many of the applications you develop, you'll want to be sure you know how to use the skills presented in this chapter.

- How to work with dates and times ......... 240
- How to create a DateTime value ............ 240
- How to get the current date and time ...... 242
- How to format DateTime values ............. 242
- How to get information about dates and times ... 244
- How to perform operations on dates and times ... 246
- How to work with strings .................... 248
- The properties and methods of the String class ... 248
- Code examples that work with strings ........ 250
- More code examples that work with strings .... 252
- Two methods for validating user entries ..... 254
- How to use the StringBuilder class .......... 256
- How to format numbers, dates, and times ..... 258
- How to format numbers ....................... 258
- How to format dates and times ............... 260
- Perspective ............................... 262

## How to work with dates and times

To work with dates and times in C++, you use the DateTime structure. As you'll see, this structure provides a variety of properties and methods for getting information about dates and times, formatting DateTime values, and performing operations on dates and times.

### How to create a DateTime value

Figure 9-1 presents two ways that you can create a DateTime value. First, you can create a DateTime value from the DateTime structure. This is different from the way you create other built-in value types. That's because C++ doesn't provide a keyword for working with this structure like it does for the other value types.

When you create a DateTime value, you must always specify the year, month, and day. In addition, you can optionally specify the time in hours, minutes, seconds, and milliseconds. If you don't specify the time, it's set to 12:00 AM. This is illustrated by the first two statements in this figure.

You can also create a DateTime value using the static Parse method of the DateTime structure. When you use the Parse method, you specify the date and time as a string as illustrated by the third, fourth, and fifth statements in this figure. Here, the third statement specifies just a date. Because of that, the time portion of the DateTime value is set to 12:00 AM. The fourth statement specifies both a date and time. The fifth statement illustrates that you can create a DateTime value from a property or variable that contains a date/time string. In this case, a DateTime value is created from the Text property of a text box.

When you use the Parse method to create a DateTime value, the date and time you specify must be in a valid format. Some of the most common formats are listed in this figure. Later in this chapter, you'll learn more about the acceptable date and time formats.

Although the statements in this figure indicate the DateTime values that are created, you should realize that these aren't the actual values that are stored in the variables. Instead, they show what happens when a DateTime value is converted to a string. The date and time are actually stored as the number of ticks (100 nanosecond units) that have elapsed since 12:00:00 AM, January 1, 0001. That makes it easy to perform arithmetic operations on dates and times, as you'll see later in this chapter.

### The syntax for creating a DateTime value

```
DateTime variableName = DateTime(year, month, day
[, hour, minute, second[, millisecond]]);
```

### Another way to create a DateTime value

```
DateTime variableName = DateTime::Parse(string);
```

### Statements that create DateTime values

```
DateTime startDate = DateTime(2009, 01, 30); // 1/30/2009 12:00 AM
DateTime startDateAndTime =
DateTime(2009, 1, 30, 14, 15, 0); // 1/30/2009 2:15 PM

DateTime startDate = DateTime::Parse("01/30/09"); // 1/30/2009 12:00 AM
DateTime startDateAndTime
= DateTime::Parse("Jan 30, 2009 2:15 PM"); // 1/30/2009 2:15 PM
DateTime invoiceDate = DateTime::Parse(txtInvoiceDate->Text);
```

### Valid date formats

- 01/30/2009
- 1/30/09
- 01-01-2009
- 1-1-09
- 2009-01-01
- Jan 30 2009
- January 30, 2009

### Valid time formats

- 2:15 PM
- 14:15
- 02:15:30 AM

### Description

- You can use the DateTime structure of the .NET Framework to create and work with dates and times.
- To create a DateTime value, you specify the date and time values you want to use to create the date.
- You can also use the static Parse method of the DateTime structure to create a DateTime value from a string.
- If you omit the time specification when you create a DateTime value, the time is set to 12:00 AM. You can also omit the date specification when you create a DateTime value using the Parse method. Then, the date is set to the current date.
- If the Parse method can’t preserve the string you specify, a format exception occurs.
- A date and time is stored as a 64-bit signed integer that represents the number of ticks (100 nanosecond units) that have elapsed since 12:00 AM, January 1, 0001.

### How to get the current date and time

Figure 9-2 presents two static properties of the DateTime structure that you can use to get the current date and time. If you use the Now property, both the date and time are returned. If you use the Today property, only the date is returned, and the time is set to 12:00:00 AM. The first two statements in this figure illustrate how this works.

### How to format DateTime values

To format dates and times, you can use the four methods of the DateTime structure that are shown in figure 9-2. Note, however, that these formats may vary somewhat from the formats that are used on your system. The exact formats depend on your computer’s regional settings. If these methods don’t provide the format you need, you can use the formatting techniques you’ll learn about later in this chapter to format the date and time the way you want them.

### DateTime properties for getting the current date and time

| Property | Description |
|---|---|
| Now | Returns the current date and time. |
| Today | Returns the current date. |

### Statements that get the current date and time

```
DateTime currentDateTime = DateTime.Now; // 1/30/2009 4:24:59 AM
DateTime currentDate = DateTime.Today; // 1/30/2009 12:00:00 AM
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
String^ longDate = currentDateTime.ToLongDateString(); // Friday, January 30, 2009
String^ shortDate = currentDateTime.ToShortDateString(); // 1/30/2009
String^ longTime = currentDateTime.ToLongTimeString(); // 4:24:59 AM
String^ shortTime = currentDateTime.ToShortTimeString(); // 4:24 AM
```

### Description

- The Now and Today properties are static properties of the DateTime structure.
- The format that's used for a date or time depends on your computer's regional settings.
