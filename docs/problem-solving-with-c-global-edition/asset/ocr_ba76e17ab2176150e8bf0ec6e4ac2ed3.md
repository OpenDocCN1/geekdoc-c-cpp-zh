# DISPLAY 10.4 Class with Private Members (part 2 of 2)

```
42 cin >> month;
43 cout << "Enter the day of the month: ";
44 cin >> day;
45 check_date();
46 }
47
48 void DayOfYear::output( )
49 <The rest of the definition of DayOfYear::output is
50 given in Display 10.3.>
51
52 void DayOfYear::set(int new_month, int new_day)
53 {
54 month = new_month;
55 day = new_day;
56 check_date();
57 }
58
59 void DayOfYear::check_date( )
60 if ((month < 1) || (month > 12) || (day < 1) || (day > 31))
61 {
62 cout << "Illegal date. Aborting program.\n";
63 exit(1);
64 }
65
66 int DayOfYear::get_month( )
67 {
68 return month;
69 }
70
71 int DayOfYear::get_day( )
72 {
73 return day;
74 }
```

Private members may be used in member function definitions (but not elsewhere).

A better definition of the member function input would ask the user to reenter a date if the user enters an incorrect date.

The member function check_date does not check for all illegal dates, but it would be easy to make the check complete by making it longer. See Self-Test Exercise 14.

The function exit is discussed in Chapter 6. It ends the program.

# Sample Dialogue

```
Enter today's date:
Enter the month as a number: 3
Enter the day of the month: 21
Today's date is month = 3, day = 21
J. S. Bach's birthday is month = 3, day = 21
Happy Birthday Johann Sebastian!
```