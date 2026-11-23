# DISPLAY 11.1 Equality Function (part 1 of 3)

```
1 //Program to demonstrate the function equal. The class DayOfYear
2 //is the same as in Self-Test Exercises 23-24 in Chapter 10.
3 #include <iostream>
4 using namespace std;
5
6 class DayOfYear
7 {
8 public:
9 DayOfYear(int the_month, int the_day);
10 //Precondition: the_month and the_day form a
11 //possible date. Initializes the date according
12 //to the arguments.
13 DayOfYear();
14 //Initializes the date to January first.
15 void input();
16 void output();
17 int get_month();
18 //Returns the month, 1 for January, 2 for February, etc.
19 int get_day();
20 //Returns the day of the month.
21 private:
22 void check_date();
23 int month;
24 int day;
25 };
26 bool equal(DayOfYear date1, DayOfYear date2);
27 //Precondition: date1 and date2 have values.
28 //Returns true if date1 and date2 represent the same date;
29 //otherwise, returns false.
30
31 int main()
32 {
33 DayOfYear today, bach_birthday(3, 21);
34
35 cout << "Enter today's date:\n";
36 today.input();
37 cout << "Today's date is ";
38 today.output();
39
40 cout << "J. S. Bach's birthday is ";
```