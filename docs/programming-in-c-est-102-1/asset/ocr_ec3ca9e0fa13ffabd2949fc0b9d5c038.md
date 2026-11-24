Enter Student DOB year: 1983
Student name is Sam
Roll number of Sam is 10
Date of Birth of Sam is 5-7-1983

# Example 21: In case Dateofbirth structure is defined separately outside Student structure

```
#include<stdio.h>
struct Dateofbirth
{
    int date;
    int month;
    int year;
};
struct Student
{
    char name[10];
    int roll;
    struct Dateofbirth dob;
};
void display(struct Student st);
int main()
{
    struct Student s;
    printf("\nEnter Student record:\n");
    printf("\nStudent name:\t");
    scanf("%s", s.name);
    printf("\nEnter Student rollno:\t");
    scanf("%d", &s.roll);
    printf("\nEnter Student DOB date:\t");
    scanf("%d", &s.dob.date);
    printf("\nEnter Student DOB month:\t");
    scanf("%d", &s.dob.month);
    printf("\nEnter Student DOB year:\t");
    scanf("%d", &s.dob.year);
```