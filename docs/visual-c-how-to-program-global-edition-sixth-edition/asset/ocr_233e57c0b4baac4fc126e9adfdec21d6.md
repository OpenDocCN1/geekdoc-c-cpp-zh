```
else
{
   Console.WriteLine($"{counter * 10:D2}-{counter * 10 + 9:D2}: ");
}

// display bar of asterisks
for (var stars = 0; stars < array[counter]; ++stars)
{
   Console.Write("*");
}

Console.WriteLine(); // start a new line of output
}
}
}
```

```
Grade distribution:
00-09:
10-19:
20-29:
30-39:
40-49:
50-59:
60-69: *
70-79: **
80-89: ****
90-99: ***
100: *
```

Fig. 8.7 | Bar chart displaying app. (Part 2 of 2).

The app reads the numbers from the array and graphs the information as a bar chart. Each grade range is followed by a bar of asterisks indicating the number of grades in that range. To label each bar, lines 17–24 display a grade range (e.g., “70–79: ”) based on the current value of counter. When counter is 10, line 19 displays “ 100” to align the colon with the other bar labels. When counter is not 10, line 23 uses the string-interpolation expressions

```
{counter * 10:D2}
```

and

```
{counter * 10 + 9:D2}
```

to format the label of the grade range. The format specifier D indicates that the value should be formatted as an integer, and the number after the D indicates how many digits this formatted integer must contain. The 2 indicates that values with fewer than two digits should begin with a leading 0.

The nested for statement (lines 27–30) displays the bars. Note the loop-continuation condition at line 27 (stars < array[counter]). Each time the app reaches the inner for, the loop counts from 0 up to one less than array[counter], thus using a value in array to determine the number of asterisks to display. In this example, array[0]–array[5] contain 0s because no students received a grade below 60. Thus, the app displays no asterisks next to the first six grade ranges.