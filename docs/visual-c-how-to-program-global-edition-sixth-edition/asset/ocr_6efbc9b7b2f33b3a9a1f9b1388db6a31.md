```
16 Year = year; // could validate year
17 Day = day; // validates day
18 Console.WriteLine("Date object constructor for date {this}");
19 }
20
21 // property that gets and sets the month
22 public int Month
23 {
24 get
25 {
26 return month;
27 }
28 private set // make writing inaccessible outside the class
29 {
30 if (value < 0 || value > 12) // validate month
31 {
32 throw new ArgumentOutOfRangeException(
33 nameof(value), value, $"{nameof(Month)} must be 1-12");
34 }
35
36 month = value;
37 }
38 }
39
40 // property that gets and sets the day
41 public int Day
42 {
43 get
44 {
45 return day;
46 }
47 private set // make writing inaccessible outside the class
48 {
49 int[] daysPerMonth =
50 { 0, 31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31 };
51 // check if day in range for month
52 if (value < 0 || value > daysPerMonth[Month])
53 {
54 throw new ArgumentOutOfRangeException(nameof(value), value,
55 $"{nameof(Day)} out of range for current month/year");
56 }
57
58 // check for leap year
59 if (Month == 2 && value == 29 && // Feb 29 &
60 !(Year % 400 == 0 || (Year % 4 == 0 && Year % 100 != 0)))
61 {
62 throw new ArgumentOutOfRangeException(nameof(value), value,
63 $"{nameof(Day)} out of range for current month/year");
64 }
65
66 day = value;
67 }
68 }
```

Fig. 10.7 | Date class declaration. (Part 2 of 3.)