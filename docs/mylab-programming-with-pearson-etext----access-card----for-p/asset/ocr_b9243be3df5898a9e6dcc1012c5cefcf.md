# DISPLAY 15.6 Implementation for the Derived Class HourlyEmployee (part 1 of 2)

```
1 //This is the file: hourlyemployee.cpp
2 //This is the implementation for the class HourlyEmployee.
3 //The interface for the class HourlyEmployee is in
4 //the header file hourlyemployee.h.
5 #include <string>
6 #include <iostream>
7 #include "hourlyemployee.h"
8 using namespace std;
9
10 namespace employeessavitch
11 {
12 HourlyEmployee::HourlyEmployee( ) : Employee( ), wage_rate(0), hours(0)
13 {
14 //deliberately empty
15 }
16 HourlyEmployee::HourlyEmployee(string the_name, string the_number,
17 double the_wage_rate, double the_hours)
18 : Employee(the_name, the_number), wage_rate(the_wage_rate), hours(the_hours)
19 {
20 //deliberately empty
21 }
22 void HourlyEmployee::set_rate(double new_wage_rate)
23 {
24 wage_rate = new_wage_rate;
25 }
26 double HourlyEmployee::get_rate( ) const
27 {
28 return wage_rate;
29 }
30 void HourlyEmployee::set_hours(double hours_worked)
31 {
32 hours = hours_worked;
33 }
34 double HourlyEmployee::get_hours( ) const
35 {
36 return hours;
37 }
```