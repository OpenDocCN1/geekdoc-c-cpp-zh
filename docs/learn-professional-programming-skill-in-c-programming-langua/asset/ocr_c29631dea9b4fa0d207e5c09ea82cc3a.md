```
//now to find second greater number
if(a > sgreater && a > c && a < fgreater)
Sgreater = a;
else
if(c > sgreater && c > a && c < fgreater)
Sgreater =c;
cout<<"First greater number ="<<fgreater<<"\n";
cout<<"Second greater number ="<<sgreater;
getch();
return 0;
}
```

# Program # 6

Write a program that assigns grades to a student according to the following format by using the nested if-else statement.
If marks are equal or greater than 80% then grade will be A'
If marks are equal or greater than 70% and less than 80% then grade will be A
If marks are equal or greater than 60% and less than 70% then grade will be B
If marks are equal or greater than 50% and less than 60% then grade will be C
If marks are equal or greater than 40% and less than 50% then grade will be D
If marks are equal or greater than 33% and less than 40% then grade will be E
If marks are below 33% then grade will be f.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std
int main()
{
int marks;
char grade;
cout<<"Enter marks of student =";
```