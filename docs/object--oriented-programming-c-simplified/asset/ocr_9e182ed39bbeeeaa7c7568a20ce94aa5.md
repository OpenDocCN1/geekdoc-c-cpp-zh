```
employee e1, e2;

e1.input(10000.275,"Hari");
e2.input(11000.0,"Ravi");
e1.comp_sal(e2);

getch( );
}
OUTPUT :
Ravi 's salary is higher than Hari 's salary
```

EXPLANATION : The declaration void comp_sal ( employee temp ) ; tells the compiler that comp_sal is a function which takes an object of class employee type and returns nothing. The function compares the salary of two employee's. In the main object e1 calls the function comp_sal and passes object e2 as argument. The object e2 is passed call by value and all data members of e2 is copied to object temp. In the function salary is compared and result is displayed.

```
/* PROG 6.31 DEMO OF PASSING OBJECT AS ARGUMENT VER 3 */
#include < iostream.h >
#include < string.h >
#include < conio.h >
class time
{
int hours;
int minutes;
int secs;
public :
void input_time(int hh, int mm, int ss)
{
hours=hh;
minutes = mm;
secs = ss;
}
void comp_time(time);
};
```