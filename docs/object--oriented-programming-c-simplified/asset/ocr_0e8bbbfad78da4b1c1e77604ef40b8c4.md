EXPLANATION : The class Emp stores information about employee. It has just two data members ename and sal. Through function input we take employee name and salary directly in data member's ename and sal. The use of cin.ignore( ) flushes the input buffer. This is equivalent to fflush(stdin) in C. In the main we create an array of Emp object by the name earr of size 5. Through for loop and input function we take data for all the 4 object elements of array earr and later display them using for and show.

```
/* PROG 6.36 STUDENTS MERIT LIST */
#include <iostream.h>
#include <conio.h>
#define S 4
class student
{
char sname[15];
int m1, m2, m3;
float per;
public :
void input( );
void show( );
float getper( );
};
void student :: input( )
{
cout << "ENTER THE NAME OF STUDENT" << endl;
cin.getline(sname,15);
cout << "ENTER THE MARKS IN THREE SUBJECTS" << endl;
cin >> m1 >> m2 >> m3;
per = (m1 + m2 + m3)/3.0;
cin.ignore( );
}
void student :: show( )
{
cout << sname << " " << per << endl;
}
float student :: getper( )
{
```