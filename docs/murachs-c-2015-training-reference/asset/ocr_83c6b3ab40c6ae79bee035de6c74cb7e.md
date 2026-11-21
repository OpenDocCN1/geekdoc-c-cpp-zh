# DateTime properties for getting the current date and time

| Property | Description |
|---|---|
| Now | Returns the current date and time. |
| Today | Returns the current date. |

# Statements that get the current date and time

```
```csharp
DateTime currentDateTime = DateTime.Now; // 1/30/2016 4:24:59 AM
DateTime currentDate = DateTime.Today; // 1/30/2016 12:00:00 AM
```
```

# DateTime methods for formatting a date or time

| Method | Description |
|---|---|
| ToLongDateString() | Converts the DateTime value to a string that includes the name for the day of the week, the name for the month, the day of the month, and the year. |
| ToShortDateString() | Converts the DateTime value to a string that includes the numbers for the month, day, and year. |
| ToLongTimeString() | Converts the DateTime value to a string that includes the hours, minutes, and seconds. |
| ToShortTimeString() | Converts the DateTime value to a string that includes the hours and minutes. |

# Statements that format dates and times

```
```csharp
string longDate = currentDateTime.ToLongDateString(); // Saturday, January 30, 2016
string shortDate = currentDateTime.ToShortDateString(); // 1/30/2016
string longTime = currentDateTime.ToLongTimeString(); // 4:24:59 AM
string ShortTime = currentDateTime.ToShortTimeString(); // 4:24 AM
```
```

# Description

+   - The Now and Today properties are static properties of the DateTime structure.
+   - The format that’s used for a date or time depends on your computer’s regional settings.