Assume that there are not more than 450 students in the college.

+   (1) Write a function to print names of all students who joined in a particular year.
+   (2) Write a function to print the data of a student whose roll number is received by the function.

Program:

```
/* create structure to hold student data */
include <stdio.h>
struct stud
{
int r_n; /* Roll Number */
char name[20]; /* Name */
char dep[15]; /* Department */
char course[10]; /* Course */
int yoj; /* Year Of Joining */
};
struct stud s[450]; /* array of structure */
void setstudentdata();
void display();
void nameaccyear (int);
void dataaccrollno (int);
int main()
{
int i, r;
int y;
printf ("\nEnter the data for each Student:\n");
/* Initialize the values for the students structure */
setstudentdata();
```