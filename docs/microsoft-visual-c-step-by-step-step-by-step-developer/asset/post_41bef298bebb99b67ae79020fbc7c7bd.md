
The Boolean expression, firstDate == secondDate, should be true because both firstDate and secondDate are set to the current date. But in fact, only the less-than operator and the greater-than-or-equal-to operator seem to be working correctly.

- 5. Return to Visual Studio 2022. On the Debug menu, select Stop Debugging.
- 6. Display the code for the MainPage.xaml.cs file in the Code and Text Editor window.
- 7. Locate the compareClick method, which should look like this:

```csharp
private void compareClick(object sender, RoutedEventArgs e)
{
    int diff = dateCompare(firstDate.Date.LocalDateTime, secondDate.Date.LocalDateTime);
    info.Text = "";
    show("FirstDate == secondDate", diff == 0);
    show("FirstDate <= secondDate", diff <= 0);
    show("FirstDate < secondDate", diff < 0);
    show("FirstDate >= secondDate", diff >= 0);
    show("FirstDate > secondDate", diff > 0);
    show("FirstDate != secondDate", diff != 0);
}
```

This method runs whenever the user selects the Compare button on the form. The expressions firstDate.Date.LocalDateTime and secondDate.Date.LocalDateTime hold DateTime values; they represent the dates displayed in the firstDate and secondDate controls on the form elsewhere in the application. The DateTime data type is just another data type, like int or float, except it contains sub-elements with which you can access the individual pieces of a date, such as the year, month, or day.

The compareClick method passes the two DateTime values to the dateCompare method. The purpose of this method is to compare dates and return the int value 0 if they are the same, –1 if the first date is less than the second, and +1 if the first date is greater than the second. A date is considered greater than another date if it follows it chronologically. You’ll examine the dateCompare method in the next step.

The show method displays the results of the comparison in the info box in the lower half of the form.

- 8. Locate the dateCompare method, which should look like this:

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    // TO DO
    return 42;
}
```

This method currently returns the same value whenever it is called rather than 0, 1, or +1, regardless of the values of its parameters. This explains why the application is not working as expected. You must implement the logic in this method to compare two dates correctly.

- 9. Remove the // TO DO comment and the return statement from the dateCompare method.

- 10. Add the following statements shown in bold to the body of the dateCompare method:

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    int result = 0;

    if (leftHandSide.Year < rightHandSide.Year)
    {
        result = -1;
    }
    else if (leftHandSide.Year > rightHandSide.Year)
    {
        result = 1;
    }
}
```

> Note: Don't try to build the application yet. The dateCompare method is not complete, and the build will fail.

If the expression leftHandSide.Year < rightHandSide.Year is true, the date in leftHandSide must be earlier than the date in rightHandSide, so the program sets the result variable to -1. Otherwise, if the expression leftHandSide.Year > rightHandSide.Year is true, the date in leftHandSide must be later than the date in rightHandSide, and the program sets the result variable to 1.

If the expression leftHandSide.Year < rightHandSide.Year is false and the expression leftHandSide.Year > rightHandSide.Year is also false, the Year property of both dates must be the same, so the program needs to compare the months in each date.

- 11. Add the following statements shown in bold to the body of the dateCompare method. Type them immediately after the code you entered in the preceding step:

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...
    else if (leftHandSide.Month < rightHandSide.Month)
    {
        result = -1;
    }
    else if (leftHandSide.Month > rightHandSide.Month)
    {
        result = 1;
    }
}
```

These statements compare months following a logic similar to that used to compare years in the preceding step.

If the expression leftHandSide.Month < rightHandSide.Month is false and the expression leftHandSide.Month > rightHandSide.Month is also false, the Month property of both dates must be the same, so the program finally needs to compare the days in each date.

- 12. Add the following statements shown in bold to the body of the dateCompare method after the code you entered in the preceding two steps. Also, remove the return 42 statement that you added earlier:

```csharp
private int dateCompare(DateTime leftHandSide, DateTime rightHandSide)
{
    ...
    else if (leftHandSide.Day < rightHandSide.Day)
    {
        result = -1;
    }
    else if (leftHandSide.Day > rightHandSide.Day)
    {
        result = 1;
    }
    else
    {
        result = 0;
    }
    return result;
}
```

You should recognize the form of this logic by now.

If leftHandSide.Day < rightHandSide.Day and leftHandSide.Day > rightHandSide.Day both are false, the value in the Day properties in both variables must be the same. The Month values and the Year values must also be identical, respectively, for the program logic to have reached this point. Therefore, the two dates must be the same, so the program sets the value of result to 0.

The final statement returns the value stored in the result variable.

- 13. On the Debug menu, select Start Debugging to rebuild and run the application.
- 14. Select Compare.

The following text appears in the box:

```
firstDate == secondDate : True
firstDate <= secondDate : False
firstDate < secondDate : False
firstDate <= secondDate : True
firstDate > secondDate : False
```

These are the correct results for identical dates.

- 15. Select the DatePicker control to select a later date for the second date (select the tick at the bottom of the control to confirm the selection). Then select Compare.

![](img/9e8943a8ec32fe260d556824a524bdf0_154_0.png)

The following text appears in the box:

```
firstDate == secondDate: False
firstDate <= secondDate: True
firstDate < secondDate: True
firstDate >= secondDate: False
firstDate > secondDate: False
firstDate != secondDate: False
```

Again, these are the correct results when the first date is earlier than the second date.

- 16. Test some other dates and verify that the results are as you would expect.
- 17. Return to Visual Studio 2022 and stop debugging when you have finished.

## Comparing dates in real-world applications

Now that you have seen how to use a rather long and complicated series of if and else statements, I should mention that this is not the technique you would employ to compare dates in a real-world application. If you look at the dateCompare method from the preceding exercise, you'll see that the two parameters, leftHandSide and rightHandSide, are DateTime values. The logic you have written compares only the date part of these parameters, but they also contain a time element that you have not considered (or displayed). For two DateTime values to be considered equal, they should have not only the same date but also the same time. Comparing dates and times is such a common operation that the DateTime type actually has a built-in method called Compare for doing just that: it compares two DateTime arguments and returns a value that indicates whether the first argument is less than the second. If so, the result will be negative; if not, the result will be positive. If both arguments represent the same date and time, the result will be 0.

## Using switch statements

Sometimes when you write a cascading if statement, each of the if statements look similar because they all evaluate an identical expression. The only difference is that each if compares the result of the expression with a different value.

For example, consider the following block of code that uses an if statement to examine the value in the day variable and determine which day of the week it is:

```
if (day == 0)
{
    dayName = "Sunday";
}
else if (day == 1)
{
    dayName = "Monday";
}
else if (day == 2)
{
    dayName = "Tuesday";
}
else if (day == 3)
{
    ...
}
else
{
    dayName = "Unknown";
}
```

Often in these situations, you can rewrite the cascading if statement as a switch statement to make your program more efficient and more readable.

## Understanding switch statement syntax

The syntax of a switch statement is as follows (switch, case, and default are keywords):

```
switch ( controllingExpression )
{
    case constantExpression :
        statements
        break;
    case constantExpression :
        statements
        break;
    ...
    default :
        statements
        break;
}
```

The controllingExpression, which must be enclosed in parentheses, is evaluated once. Control then jumps to the block of code identified by the constantExpression, whose value is equal to the result of the controllingExpression. (The constantExpression identifier is also called a case label.)
