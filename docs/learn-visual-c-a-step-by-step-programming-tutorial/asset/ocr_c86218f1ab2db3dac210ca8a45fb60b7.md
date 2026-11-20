Many times, you want to know the difference between two dates and/or times, that is, determine some time span. The Visual C# TimeSpan data type does just that – it allows you to find the difference between any two DateTime variables. The syntax is simple. To compute the difference between two DateTime variables (dateTime1 and dateTime2), use: TimeSpan diff = dateTime1 – dateTime2;

The computed difference will be in the format:

```
days.hours:minutes:seconds
```

The Days, Hours, Minutes or Seconds property of the diff variable will provide each component of the time span. Note we used this in the Stopwatch application in Class 1.

As an example, let's use today's date (myToday) and the example date (myDateTime, my birthday) to see how long I've been alive. First, compute the difference between the two dates: DateTime myToday = DateTime.Today;

```
DateTime myDateTime = new DateTime(1950, 7, 19);
TimeSpan diff = myToday – myDateTime;
```

Then, if we examine:

```
diff.ToString()
```

the result is:

```
19922.15:39:43.9750720
```

The tells me I've been alive 19922 days, 15 hours, 39 minutes, and 43.975 seconds. Looks like I should be getting ready to celebrate my 20,000 days birthday!!

We have only introduced the DateTime and TimeSpan data types. You will find them very useful as you progress in your programming studies. Do some research on your own to determine how best to use dates and times in applications you build.

Important: Recall Visual C# is an object-oriented language. The DateTime type is the first object we have encountered (besides the button, label and text box objects used in Class 1). We will see many more in this course. Note to get a DateTime type, we followed two steps. We first declared a variable (object) to be from the DateTime class using the standard statement: DateTime myDateTime;

We then constructed the DateTime object using the new keyword and a constructor statement: myDateTime = new DateTime(year, month, day);

(Actually, we combined the declaration and construction into one line of code, but you can see what's going on). Once constructed, we see the date has properties (day, month, year) and methods. These new terms will become very familiar as you progress in these notes.