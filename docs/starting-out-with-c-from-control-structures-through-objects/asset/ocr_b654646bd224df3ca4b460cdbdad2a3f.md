```
7 protected:
8 int day;
9 int month;
10 int year;
11 public:
12 // Default constructor
13 Date( int d, int m, int y)
14 { day = 1; month = 1; year = 1900; }
15
16 // Constructor
17 Date( int d, int m, int y )
18 { day = d; month = m; year = y; }
19
20 // Accessors
21 int getDay() const
22 { return day; }
23
24 int getMonth() const
25 { return month; }
26
27 int getYear() const
28 { return year; }
29 };
30 #endif
```

# Contents of Time.h

```
1 // Specification file for the Time class
2 #ifndef TIME_H
3 #define TIME_H
4
5 class Time
6 {
7 protected:
8 int hour;
9 int min;
10 int sec;
11
12 public:
13 // Default constructor
14 Time()
15 { hour = 0; min = 0; sec = 0; }
16
17 // Constructor
18 Time( int h, int m, int s )
19 { hour = h; min = m; sec = s; }
20
21 // Accessor functions
22 int getHour() const
23 { return hour; }
```