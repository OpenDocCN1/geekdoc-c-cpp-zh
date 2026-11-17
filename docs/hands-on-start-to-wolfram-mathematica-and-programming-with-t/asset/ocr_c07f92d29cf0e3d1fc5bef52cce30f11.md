A date object represents a date and is formatted in a special way. Dates can also be represented by and output as lists, with year, month, day, hour, minute and second values specified individually.

```
DateList[DateObject[{2016, 7, 15}]]
```

```
{2016, 7, 15, 0, 0, 0}
```

Special functions for working with dates and times do not require explicit use of the **Quantity** function. For example, to add 7 days to the current day, **DatePlus** assumes that the appropriate unit is days.

```
DatePlus[Today, 7]
```

Sat 3 Sep 2016

However, **Quantity** can also be used with the **DatePlus** function if desired.

```
DatePlus[Today, Quantity[7, "days"]]
```

Sat 3 Sep 2016

```
DatePlus[Today, Quantity[4, "weeks"]]
```

Sat 24 Sep 2016

A useful date-computation function is **DayName**, which returns the day of the week for a certain date. The following example adds 5 months to the current day and outputs the day of the week for the resulting date.

```
DayName[DatePlus[Today, Quantity[5, "months"]]]
```

```
Friday
```