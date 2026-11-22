# Program 10.10 To Illustrate Initialization of a Structure Containing Another Structure

```
#include <iostream.h>
#include <iomanip.h>
struct date
{
int day, month, year;
};
struct emp
{
int empno;
char name[20];
date doj;
float salary;
};
int main(void)
{
emp e1 = {123, "Raghav", 12,04,1998, 13450};
emp e2 = {124, "Madhav", (12,05,1999), 23450};
cout << setw(6) << e1.empno << setw(12) << e1.name << setw(9) << e1.salary;
cout << " " << e1.doj.day << "/" << e1.doj.month << "/" << e1.doj.year <<
"\n";
cout << setw(6) << e2.empno << setw(12) << e2.name << setw(9) << e2.salary;
cout << " " << e2.doj.day << "/" << e2.doj.month << "/" << e2.doj.year <<
"\n";
return 0;
}
```

# Input-Output :

123 Raghav 13450 12/4/1998
124 Madhav 23450 12/5/1999

# Explanation

In Program 10.10, a structure with the tag name date is defined with three members day, month and year, all of int type. Any variable of type date would thus represent a date. Another structure with tag name emp is defined with the members empno (int), name (array of char), doj (structure date) and salary (float). Any variable of emp type would thus denote the details of an employee, which include empno, name, date of joining and salary. While initializing a variable of emp type the members of date may be listed one after the other separated by commas as in the following statement:
emp e1 = (123, "Raghav", 12,04,1998, 13450);
or the members of date type can be enclosed within a pair of braces as in the statement:
emp e2 = (124, "Madhav", (12,05,1999), 23450);