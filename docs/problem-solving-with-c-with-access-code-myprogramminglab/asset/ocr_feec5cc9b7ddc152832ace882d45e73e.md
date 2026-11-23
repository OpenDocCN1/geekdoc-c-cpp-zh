# DISPLAY 11.1 Equality Function (part 2 of 3)

```
41 bach_birthday.output();
42
43 if (equal(today, bach_birthday))
44 cout << "Happy Birthday Johann Sebastian!\n";
45 else
46 cout << "Happy Unbirthday Johann Sebastian!\n";
47 return 0;
48 }
49
50 bool equal(DayOfYear date1, DayOfYear date2)
51 {
52 return ( date1.get_month() == date2.get_month() &&
53 date1.get_day() == date2.get_day() );
54 }
55
56 DayOfYear::DayOfYear(int the_month, int the_day)
57 : month(the_month), day(the_day)
58 {
59 check_date();
60 }
61
62 int DayOfYear::get_month()
63 {
64 return month;
65 }
66
67 int DayOfYear::get_day()
68 {
69 return day;
70 }
71
72 //Uses iostream:
73 void DayOfYear::input( )
74 {
75 cout << "Enter the month as a number: ";
76 cin >> month;
77 cout << "Enter the day of the month: ";
78 cin >> day;
79 }
80
81 //Uses iostream:
82 void DayOfYear::output( )
83 {
84 cout << "month = " << month
85 << ", day = " << day << endl;
86 }
```

> Omitted function and constructor definitions are as in Chapter 10. Self-Test Exercises 14 and 24, but those details are not needed for what we are doing here.